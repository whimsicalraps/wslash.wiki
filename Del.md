Something between a tape echo and BBD delay. Delay length (at regular 1x speed) can be set from 4 seconds down to 1ms. You can (dramatically) reduce the speed to stretch the '4second' loop up to 1 minute.

## Controls

loop
* yellow: Mix
* white: Freeze (toggle on/off)

play
* yellow: filter frequency. controls lowpass filter in feedback loop.
* white: modulation amount. positive is fast rate, negative is slow rate

record
* yellow: rate
* white: feedback

loop + play: tap-tempo, loop setting & max-time access
* tap the toggle *down* repetitively to set a tap tempo
* tap the toggle *down* then *up* to set a loop time directly (down is loop start, up is loop end)
* hold the toggle *down* to release the current loop, enabling the maximum delay time
nb: decrease 'rate' before setting very slow tap tempo or loops to enable times over 2seconds

play + record. zoom
* recursively zoom into the delay buffer by factors of two. Works great with a long delay time.


## CV

THIS and THAT can be freely assigned to any of 10 parameters, by holding *record* while inserting the jack. Each input is assigned separately and have the same destination options. Choose the destination parameter by pressing the 3 buttons, then flick the toggle *down* to confirm your choice. If you don't want to change the assignment, just flick the toggle *up* to return.

loop
* yellow: mix (-5,5)
* white: freeze (momentary gate). Positive edges flip the panel state. Set panel to freeze, then gates will punch-in to the loop. Set panel to unfreeze, for CV control of inifinite sustain.
* yellow + white: strike. trigger a pulse of noise into the delay line (for string & percussion synthesis)

play
* yellow: lowpass (-5,5). Sets the filter frequency cutoff in the feedback loop. Best used with very high feedback levels (even 100%). With the shortest delay times, it sets the timbre of 'string' synthesis, while with long 'loop' times, it can be *played* to carve away the existing tape material.
* white: modulation (-5,5). set the depth and speed of modulation. positive values use a fast vibrato speed, while negative values are slow sweeps. NB: modulation is linear, meaning the apparent depth will be greater at slower delay rates. Use it for chorus, vibrato, flanging or wow & flutter.

record
* yellow: rate (v8) for repitching the delay line in a musical way. Sample the input with *freeze* then play it with a sequencer.
* white: feedback (-5,5). -5V will have give a single repeat, while +5V (or above) will give infinite repeats for building sound-on-sound loops
* yellow + white: TODO <strike>decay time. set the feedback level in a rate sensitive manner. useful for striking the delay line</strike>


loop + play
* clock. lock the delay time to an incoming clock pulse. TODO <strike>tape-speed (panel control & cv) will multiply/divide this clock time</strike>. if the clock increases too far, W/Del will halve the buffer length to enable the faster speed. CURRENTLY: 4-clocks per 1-delay-time. 

play + record
* zoom. set the size of the delay buffer by dividing it in half, recursively. useful for multi-segment looping. positive values 'zoom in'.

## ii

W/Del has an extensive ii implementation, allowing for many extended techniques not possible (nor practicable) via the front panel.

The following serves as a summary of the core programming interface ii hosts can use to control W/Del. Each host may have different top-level implementation or formatting for these commands -- for example, Teletype uses `W/D.FBK` to address the `feedback` setter. See each hosts' docs for more information and expected formatting.

### setters

`feedback( level )`  
  Set amount of feedback from read head to write head.

***

`mix( fade )`  
  Set fade from dry to delayed signal.
  - `0` = dry signal
  - `1` = wet signal

***

`filter( cutoff )`  
  Set centre frequency of filter in feedback loop.

***

`freeze( is_active )`  
  Deactivate record head to freeze the current buffer.
  - `0` is _off_
  - `1` is _on_

***

`time( seconds )`  
  Set delay buffer length in seconds (measured by 1x rate).

***

`length( num, denominator )`  
  Set buffer loop size as a fraction of buffer time.

***

`position( num, denominator )`  
  Set loop location as a fraction of buffer time.

***

`cut( num, denominator )`
  Jump to loop location as a fraction of buffer time.

***

`rate( multiplier )`  
  Set direct multiplier of tape speed.

***

`freq( volts )`  
  Set tape speed as a frequency style value, in terms of 1-volt-per-octave.

***

`clock()`  
  Sends clock pulse for synchronization. No arguments.

***

`clock_ratio( mul, div )`
  Set clock pulses per buffer time.

***

`pluck( volume )`
  Pluck the delay line with noise at `volume`.

***

`mod_rate( rate )`
  Set the multiplier for the modulation rate.

***

`mod_amount( amount )`
  Set the amount of delay line modulation to be applied.

### getters

**NONE**

***

<details><summary>DOCS TODO</summary>

All the basics, but also 'pluck' for K-S style string synthesis.

Describe the different approaches for dealing with time/rate duality:
- L/P/C + Freq for mlr style chopping
- Time + Rate for fixed rythmic delays
- Clock + Rate/Freq for synced things
- Time(0) + Freq for K-S pitches

</details>