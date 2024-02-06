2-op FM poly synth. Can be triggered with v8 & gate as a complete synth voice, or via i2c for full poly control.

## Params

loop
* yellow: LPG time. envelope time of the 'vactrol'. *down* is slower, *up* is faster. (big range!)
* white: LPG symmetry. skews shape of the 'vactrol'. *down* is faster attack (and default is almost at the minimum). *up* is a big lazy ramp up.

play
* yellow: FM envelope amount. Sets the amount of the amplitude envelope to control FM depth. works positive or negatively, and combines with FM Index
* white: FM index. Sets the static amount of FM modulation. Can be positive or negative and combines with FM envelope amount.
* Hint: works great with FM index & envelope set in opposing directions!

record
* yellow: Ramp. Sets the tilt of the oscillator. This means Sawtooth->Triangle->Ramp for triangle waves, or PWM for square waves, or something softer than triangles over sine waves. Interacts with FM when moving away from the centre.
* white: Curve. Sets the waveshape of the oscillator. Centre is triangle, down (negative) is squarewaves, up (positive) is sinewaves. You can sweep this parameter as a kind of 'harmonics' or control.

loop+play (white lights next to both)

* FM ratio (numerator). Change the ratio of the FM modulator to carrier. Quantized to integers. Has the effect of adding overtones up the harmonic series. Flick toggle Up/Down to step through integers, lights above Loop indicate intensity.

play+record (white lights next to both)

* FM ratio (denominator). Change the ratio of the FM modulator to carrier. Quantized to integers. Has the effect of adding undertones with the inverse harmonic series. Flick toggle Up/Down to step through integers, lights above Loop indicate intensity.

## CV

THIS and THAT can be freely assigned to any of 10 parameters, by holding record while inserting the jack. Each input is assigned separately and both have the same destination options. Choose the destination parameter with the buttons, then flick the toggle down to confirm your choice. If you don't want to change the assignment, just flick the toggle up to return.

Note how the CV mappings follow the param modification pretty closely

loop
* yellow: envelope speed.
* white: envelope symmetry. negative values make the attack sharper, positive values give long lazy swells
* yellow+white: envelope gate. receives a gate signal to articulate a new note. *pitch* CV is only captured while this gate is high.

play
* yellow: FM envelope amount. bipolar setting so it can counter-act the FM index amount. CV is added to the panel setting.
* white: FM index. sets the static amount of frequency modulation. bipolar setting so it can counter-act the FM envelope amount. CV is added to the panel setting.

record
* yellow: ramp. negative values create sawtooth waves, and positive create ramp waves. adds to the panel control. When *curve* is set to square it becomes PWM.
* white: curve. sweep through the curve settings. 0V is triangle, negative values fade to pulse waves, and positive values to sinewaves.
* yellow+white: pitch (v8). sets the pitch of notes triggered with *envelope gate*. 0V plays C3. once the *gate* goes low, *pitch* is ignored, so you can create polyphonic arpeggios by setting slow envelopes.

loop+play
* FM ratio (numerator). Change the ratio of the FM modulator to carrier. Quantized to integers. Has the effect of adding overtones up the harmonic series.

play+record
* FM ratio (denominator). Change the ratio of the FM modulator to carrier. Quantized to integers. Has the effect of adding undertones with the inverse harmonic series.

NB: numerator & denominator control are highly interactive with each other, and dependent on FM index and/or FM envelope amount being non-zero.

## IN jack

Similar to THIS and THAT, the IN jack is assignable to different parameters. As the jack is AC coupled you can't send static CV values, but you can apply audiorate modulation, LFOs and envelopes etc.

record
* yellow: Ramp modulation
* white: Curve modulation

loop
* yellow+white: Trigger. Pings the LPG on the rising edge of the input. Works well with triggers from sequencers or LFOs. Will happily go into low audiorate territory which can be great with a really fast arpeggio controlling Pitch.

## ii

W/Syn has an extensive ii implementation, allowing for many extended techniques not possible (nor practicable) via the front panel.

The following serves as a summary of the core programming interface ii hosts can use to control W/Syn. Each host may have different top-level implementation or formatting for these commands -- for example, Teletype uses `W/S.VEL` to address the `velocity` setter. See each hosts' docs for more information and expected formatting.

### setters

`velocity( voice, velocity )`  
  Strike the vactrol of <voice> at <velocity> (in volts).

***

`pitch( voice, pitch )`  
  Set <voice> to <pitch> (in volts-per-octave).

***

`play_voice( voice, pitch, velocity )`  
  Set <voice> to <pitch> (v8) and strike the vactrol at <velocity> (V).

***

`play_note( pitch, velocity )`  
  Dynamically assign a voice, set to <pitch> (v8), strike with <velocity> (V).

***

`ar_mode( is_ar )`  
  Set attack-release mode. In this mode, all notes are "plucked" and no "release" is required.
  - `0` is _off_
  - `1` is _on_

***

`curve( curve )`  
  Set the cross-fade between different waveforms.
  - `-5` is _square_
  - `0` is _triangle_
  - `5` is _sine_

***

`ramp( ramp )`  
  Set the waveform symmetry. Affects FM tone.
  - `-5` is _ramp-wave_
  - `0` is _triangle_
  - `5` is _sawtooth_

***

`fm_index( index )`  
  Set the amount of FM modulation.
  - `-5` is _negative_
  - `0` is _minimum_
  - `5` is _maximum_

***

`fm_env( amount )`  
  Set the amount of vactrol envelope applied to FM index.
  - `-5` is _minimum_
  - `5` is _maximum_

***

`fm_ratio( num, denominator )`  
  Set the ratio of the FM modulator to carrier as a ratio. Floating point values up to 20.0 supported.

***

`lpg_time( time )`  
  Set the vactrol time constant.
  - `-5` is _drones_
  - `0` is _vtl5c3_
  - `5` is _blits_

***

`lpg_symmetry( symmetry )`  
  Set the vactrol attack-release ratio.
  - `-5` is _fastest attack_
  - `5` is _long swells_

***

`voices( count )`  
  Set number of polyphonic voices to allocate.
  - `0` is _unison_

***

`patch( jack, param )`  
  Patch a hardware *jack* to a *param* destination.

* `jack` is either `1` or `2`, referring to THIS or THAT respectively
* `param` is an integer from `1` to `10` selecting the destination for CV received at the jack:
```
    1 = ramp
    2 = curve
    3 = fm_env
    4 = fm_index
    5 = lpg_time
    6 = lpg_symmetry
    7 = gate (ie create a note at current pitch)
    8 = pitch (volt-per-octave, only affects notes while gate is high)
    9 = fm_ratio (numerator)
    10 = fm_ratio (denominator)
```
This functionality is primarily designed for automating synth 'presets' where you want to map continuous signals into different destinations.

### getters

```lua
get('fm_ratio') -> ratio
```
