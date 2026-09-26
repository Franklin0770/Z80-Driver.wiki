# The technical side
This driver mainly runs on both Mega Drive's CPUs, the Motorola 68000 and the Zilog Z80. It uses buffering logic to keep playback mid-frame.

## 68k buffering and other logic
The main idea resides on the 68k buffering a frame worth of samples to Z80's RAM, so the latter can write them to DAC with precise timing, by also avoiding DMA conflicts. To circumvent hardware stalls and general instability, the Z80 ROM bank feature isn't used at all (there was an attempt to use this, in another branch).  
Sounds pretty standard, huh? The difference comes in the 68k buffering routine. Take a look at this example:
``` assembly
	move.b	(a5)+,(a6)	; output sample. 12

	move.l	(a0)+,d0	; get a long worth of samples
	movep.l d0,(0,a1)	; write it to Z80 RAM

	move.l	(a0)+,d0
	movep.l	d0,(8,a1)

	move.l	(a0)+,d0
	movep.l	d0,(16,a1)

	move.l	(a0)+,d0
	movep.l	d0,(24,a1)

	move.l	(a0)+,d0
	movep.l	d0,(32,a1)

	move.l	(a0)+,d0
	movep.l	d0,(40,a1)

	move.l	(a0)+,d0

	move.b	(a5)+,(a6)	; output sample. 12
	...
```
As you can see, not only the 68k takes cares of buffering, but also worries about DAC, because what happens when it goes into starvation? Not very listenable sounds get outputted. So, to keep PCM streaming alive, while the 68k does its calculations to buffer to Z80 RAM properly, it also constantly reminds itself to never miss a sample write.  
But how is it possible to achieve perfect synchronization timing between the 68k and Z80 different clocks when feeding to DAC? You don't, actually. Or at least you get as close as possible. If you divide the CPU clock by the sample rate, you'll find this:

```
68k_clock / sample_rate = 7,670454 Hz / 32000 Hz = 239.7016875 Hz ≃ 240 Hz
z80_clock / sample_rate = 3,579545 Hz / 32000 Hz = 111.86078125 Hz ≃ 112 Hz
```

The clock frequency (Hz) is basically CPU cycles so, as you may have noticed, the 68k should output a sample every 240 cycles, while the Z80 should do it every 112 cycles. The relative error is about 0.1244%, so it's pretty much perfect.  
The `movep.l` instruction is used to write samples in every even address, which is especially useful when it comes to mixing two audio streams together by either interpolating writes or by doing the average, without the need to use second register to point to another buffer. This is how the buffer in Z80 RAM is laid out while achieving DualPCM mode:
```
AA: first sound's byte	BB: second sound's byte

AA BB AA BB AA BB AA BB AA BB AA BB AA BB AA BB
AA BB AA BB AA BB AA BB AA BB AA BB AA BB AA BB
...
```
Indeed, we can achieve DualPCM in two different ways:

- By halving sample rate (to 15980 Hz), but keeping the bit-depth the same (to 8-bit). Interpolating samples are used (write AA and then BB to DAC);
- By halving the bit-depth (to 7-bit), but keeping the sample rate (to 31960 Hz). Averaging two samples ((AA + BB) << 2 then write the result to DAC).

These are all planned features of this driver, which lets you decide the way software mixing gets performed and where the quality loss occurs.

## The Z80 side
The Z80 backend contains a couple of loops for everything: a loop to write both DAC samples and FM commands at the same time, a loop to take care of SN commands (while still feeding DAC) and another one that centralizes in writing the number of samples the Z80 wrote to DAC, while also waiting for the next interrupt (and keep feeding DAC).  
Focusing on the interrupt routine itself, we'll see this:
``` assembly
Z80Init:
...
.routineAddress:
	jp	$	; get ready for handoff
```
At first, the Z80 will stay stuck for a moment (hence the $), because it's waiting for the 68k to stop it as soon as it receives the interrupt. Then, thanks to self-modifying code, the latter can decide where the Z80 shall jump next by writing to the address Z80Init.routineAddress+1 (the +1 is there to write to the jump address and not to the `jp` opcode) in little-endian format, based on what it's supposed to do. Should it only write FM commands? It'll jump to "FM only" loop. Should it write SN commands and keep DAC writes? It'll jump to "SN and DAC" loop, and so on. Simple and efficient.  
To restore the "infinite" loop, the Z80 will reset the address to $ at some point:
``` assembly
	; Make loop (basically placing $ next to JP)
	ld	hl,Z80Init.routineAddress		; 10
	ld	(Z80Init.routineAddress+1),hl	; 16
```
To stop playing a sound (because the audio ends), there's a special routine that keeps track of how many samples are left. The 68k writes the remaining samples to BC's initialization value, so the code knows how many times to loop:
``` assembly
Init_EndSound:
	ld	(hl),DAC_OUT
	exx
RemainingSamples:
	; The 68k writes the remaining samples here
	ld	bc,0000h
	exx
$$loop_endSound:
	ld	a,(bc)
	ld	(de),a
	rept 10
	nop
	endm
	inc	bc
	inc bc
	cp	0	; just for timing alignment
	cp	0
	exx
	dec	bc
	ld	a,b
	or	c	; check if BC is 0
	exx
	jp	nz,$$loop_endSound
```
Not much happens here, in fact the Z80 doesn't do anything else.

## Nice hardware tricks
### `movep.l` advantages
There's another reason why `movep.l` is used. As you may already know, the Z80 bus is only 8-bit wide, so we can't write words to it, only a byte at a time. This results in a huge waste of time as there could be less cycles spent to write each sample if done in longs. `movep.l` fixes this problem, because it's timed perfectly not to clash with the bus limitations. It's not as fast as using `move.l`, because a data register is needed in the middle of transfers, but it's better than nothing.
### Register pairs
The Z80 never uses IX nor IY registers in the following loop, as they are way too slow to bother writing to. Instead, to take care of both sound processing and DAC at the same time, it reserves regular registers for commands and the shadow ones for DAC, so then it's easy to process both things at the same time, by using `exx`.
### `ldi` gimmicks
Another thing the Z80 uses is the `ldi` instruction. It's extremely useful to quickly write to the YM2612 control port and aligning registers, while _also_ keeping track of the remaining loop iterations, with a single, unique opcode.
``` assembly
Init_DacAndFm:
	exx
FmIterations:
	ld	bc,0
	ld	de,YM2612.CTRL0
	ld	hl,CommandBuffer
	exx
$$loop_DacAndFm:
	ld	a,(bc)
; We have to change to DAC as late as possible, to make sure
; FM commands get written in time
	ld	(hl),DAC_OUT
	ld	(de),a
	exx		; switch register pair to "FM mode"
; LDI effectively writes to the control port,
; by also counting the loop iterations by using the
; parity flag. If parity is even it means BC has reached 0.
	ldi
; Now both DE and HL are automatically incremented thanks 
; to LDI. DE now points to the YM2612 data port, while HL 
; advances to the next buffer byte.
	ld	a,(hl)
	ld	(de),a
; Now we have to keep the P flag intact to loop properly, so
; incrementing 16-bit registers instead of 8-bit ones will do.
	dec	de
	inc	hl
	exx		; switch register pair to "DAC mode"
	nop
	nop
	nop
	nop
	inc	bc	; advance DAC buffer pointer
	inc	bc
	jp	pe,$$loop_DacAndFm	; checks if the P flag is 0
```
As you can see, `ldi` increments both DE and HL to point to the data port and to advance the buffer respectively. BC gets decremented to keep track of how many times the code should loop again, and until the parity flag is 1, BC doesn't reach 0. Between `ldi` and `jp pe` we shouldn't mess with the flags, this is why 16-bit pairs get incremented instead of single 8-bit registers, because, for instance, issuing `dec d` changes the parity flag, as opposed to `dec de`.  
Another reason why `ldi` is in use is because it's fast enough to make space to wait for the data write processing. The YM2612 is especially slow when it comes to data writes, so the loop tries to wait as much as possible before making the register bank switch to DAC out.

### Z80 Stack Pointer "abuse" (not being used anymore)
Basically, since the Z80 stack isn't used and it only gets the address pushed before the interrupt (because there's no `ret` to exit the routine), the driver repurposes this feature to display debug values. For instance, if you write 502h to the SP you'll find the pushed address before the interrupt triggered inside address 500h. Not exactly how stack should work by default, but if you _don't ever_ use `push`, `pop`, `call` or `ret`, you're good to go.  
You should also add 2 to the SP, since it decrements twice before writing the address and then it'll get re-incremented twice again.

### Faster Z80 RAM word read from 68k
Since we would need to shift the value like this to perform a proper word read from Z80 RAM (in little-endian format):
``` assembly
	lea Z80Address,a0
	move.b (a0),d0
	lsl.w	#8,d0
	move.b -(a0),d0
```
...we can simply do this instead, since we don't care if the lower byte of the word read gets garbage data:
``` assembly
	lea Z80Address+1,a0
	move.w (a0),d0
	move.b -(a0),d0
```
The only implication is that Z80Address needs to stay on an odd address, so then the word read won't result in an address error (since it was performed on an odd address).

### The `lea` trick
Since the immediate value of `addq` and `subq` to a register only ranges from 1-8, I created the `addaq` (and its equivalent `subaq`) macro, which translates in this:
``` assembly
addaq: macro v0,r0
	lea (v0,r0),r0
	endm
```
Since `lea` always takes 8 cycles (which is the same as `addq` and `subq`), we can load the address register to itself, but with an offset that ranges from $7FFF to -$7FFF. Since this opcode is bigger than `addq` and `subq`, if the immediate value is in the accepted range, we'd better use the latter instead.

## Webography
Some principles of this audio driver can be found here:  
https://plutiedev.com/  
https://segaretro.org/Category:Mega_Drive_technical_information  
http://preserve.mactech.com/articles/mactech/Vol.08/08.02/Efficient68000/index.html  
https://gendev.spritesmind.net/forum/viewtopic.php?t=386&sid=5c804d5497278e8f7628a1546048c2d0&start=705  