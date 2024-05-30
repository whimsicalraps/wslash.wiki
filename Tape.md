W/Tape takes the original W/ firmware and strips it back to the essentials. It's designed to operate as a virtual tape deck with a long record time (~3 hours per tape), for capturing performances and sonic vignettes. Full vari-speed control, even while recording, allows histories to be manipulated in a performative style.

The static 'cues' of v1 have been removed, instead opting for a simple live-looping style. This change has drastically simplified the user interface, and makes it far easier to know "what's going on" at a glance. (Some people really loved those cues, so we're planning on a 'vintage mode' which will emulate the cue system.)

The tape is now a giant loop of audio. ~3 hours continuously rolling. There is no longer a 'start' or 'end' of the tape, just a giant blank canvas to layer upon. *NB: 3 tapes (3 hours each) will be available with the 2.1 update.*

Recording is continuously variable between overdub & overwrite (from the front panel), so you can layer additively, or have the past gradually fade away with each pass.

## Playback

Playback is controlled with the 'play' button along with the toggle ('up' and 'down'). Playback can be in either direction, with varying speeds, and nudged around manually.

### Control
Toggle playback
* play: start/stop playback state (maintains speed & direction)

Change playback direction (works while stopped or playing)
* down+play: activate playback in reverse direction
* up+play: activate playback in forward direction

Change playback speed
* play+up: increase playback speed (double)
* play+down: decrease playback speed (halve)

Manual motion (stopped)
* up: fast-forward, accelerating the longer you hold (up to 2x)
* down: rewind, accelerating the longer you hold (up to 2x)

Manual motion (playing)
* up: momentarily push speed faster (up a perfect fifth)
* down: momentarily pull speed slower (down a perfect fourth)

### Display
The white play light indicates forward playback, pulsing relative to the playback speed
The yellow play light indicates reverse playback, pulsing relative to the playback speed

## Recording

Recording is a simple toggle on/off, though the 'style' of that recording can be modified. Do this by holding 'record' and either up(overwrite) or down(overdub). The yellow light above record will indicate the style chosen. As the brightness increases, the 'erase head' is more active, clearing more and more of past recordings. The erase level will also be shown above the toggle while 'record' is held.

### Control
Toggle recording
* record: enable/disable recording mode
* play: start/stop the recording

Set recording style
* record+up(hold): stronger erase head. set to max for overwrite
* record+down(hold): less erase. set to min for overdub

### Display

The white record light indicates whether record is engaged.
The yellow record light indicates the amount to reduce previous recordings.


## Looping

Looping is similar to many loop pedals and is oriented toward live usage. There are three states to looping: empty, capturing, playing. Press loop to set the start point and again to set the end point, automatically engaging the loop (and disabling recording). You can retrigger a playing loop to the start with a quick tap of loop. Cancel an active loop (or a capturing loop) by holding loop.

Looping is independent of Recording, so if you want to live-loop input, you'll need to have *record* active when setting the loop. In order to enable cleanly capturing a loop of sound, *record* will be disabled when defining the end of the loop. If you want to layer sounds *frippertronics*-style, you'll need to re-engage *record* after defining the loop end.

Loops can be scaled by holding loop and flicking up/down to double/halve the length of the loop. When dividing the loop in half, W/Tape will zoom into the half that contains the current playhead. Zooming out to a bigger loop will always push out the loop end.

### Control
Loop is empty
* loop: set the start point of a new loop -> *capturing*

Loop is capturing
* loop: set the end point of the loop, and disable recording -> *playing*
* loop(hold): cancel the start point -> *empty*

Loop is playing
* loop: retrigger the start of the loop
* loop(hold): clear the current loop -> *empty*

*NB: If you don't want recording to disable when you set the loop-end point, you can override it by attaching a CV to *record*.

Loop scaling
* loop+up: double length of the loop
* loop+down: halve length of the loop

*NB: when scaling, if you release the toggle before the loop button, the loop will retrigger when releasing loop. If you don't want to retrigger, release loop before releasing the toggle.*

### Display
*empty* both lights are off
*capturing* the yellow light will pulsate
*playing* the lights will fade yellow to white (or vice versa if playback reverses)

## Clearing the Tape

The audio tape from W/Tape can be completely erased via the launcher as well. Just 'clear the preset' with W/Tape selected (*record* button). There will be a momentary gap in sound, then you'll be returned to W/Tape with a totally clean slate for recording.

* Enter launcher (hold *record* + *play* + *loop*)
* Tap *record* 3 times quickly
* The white *record* light will pulse rapidly
* Hold the toggle *down* to clear the tape

## Levels

In addition to the live performance controls listed above there are additional parameters for configuring the tape machine. These are accessed by 'chording' two buttons and modifying via the toggle (which will display the current value):

* (loop+play) + (up/down): 'Monitor' level. Control the amount of signal at the IN jack to be passed to the OUT jack. Essentially a 'dry' level control
* (loop+record) + (up/down): 'Echo Mode'. See next section.


### Echo Mode

In normal usage, it is customary to playback the tape after first erasing old material. This means that when 'overwriting' the tape, you won't hear any (unrelated) sounds previously recorded over the tape. Indeed that is the desired behaviour when 'recording over' unwanted material.

In contrast, when setting up a tape loop or echo it is desired to hear the delayed sound before erasing & replacing it with new sound. To enable this feature, use Echo mode:

* (hold loop+record) + (up/down): change head-order, displayed above the toggle. yellow(down) is standard tape deck, white(up) is echo mode.

Note that in 'overdub' mode, this setting has no impact, as the erase head is effectively disabled.

When the recording-style is between 'overdub' and 'overwrite' modes, Echo Mode determines whether the *first* echo is at the erase-head level (normal mode), or full volume (echo mode).


## CV

THIS and THAT can be freely assigned to any of 6 parameters by holding *record* while inserting the cable. Each input is assigned separately and have the same destination options. Choose the destination parameter by pressing the 3 buttons, then press down to confirm your choice. If you don't want to change the assignment, just flick the toggle up to return.

loop
* yellow+white: allows clocked looping. Resets to the start of a playing loop.
To record a loop, triggered by CV:
1. Attach & assign your CV cable to *loop*
2. Tap *loop* to 'arm' loop recording. It will flash like a regular loop press
3. The first CV pulse after arming, sets the loop-start point (both *loop* lights will flash)
4. The next CV pulse will set the loop-end point and start looping (and disable recording).
5. Any subsequent CV pulses will reset to the start of the loop.

play
* yellow: tape speed (additive). when stopped it's fast-forward / rewind.
    when playing it adds to the current speed for vibrato and FM effects.
* white: tape speed (exponential multiply). when stopped has no effect.
    when playing shifts the tape speed, where 1-volt-per-(double speed).
    pitch shift a recording like a melody by using a sequencer.

record
* yellow+white: record level. At 0V no recording or erasing occurs. As the voltage fades up to 5V record level is increased to full, and the erase-strength reaches whatever the panel *erase strength* is set to.
  From 0V down into negative regions behaves the same as positive, except fades to the opposite erase-strength vs positive voltage. If your *erase strength* setting is set to *overdub*, negative voltages will approach *overwrite*.
    Use a 5V+ gate signal as a momentary record gate.


loop+play
* Monitor level. Adds the CV input to the monitor level setting. The volume control goes *through-zero* and up to 2x gain, so there's plenty of creative things to do without even touching the tape. Send in negative values to invert the input signal, or positive values to add gain to a signal. It handles audiorate reasonably well for balanced-modulation of the dry signal. Can be a nice way to do double-duty if W/Tape is just acting as a backing track.

play+record

* Input gain. Sets the gain level of the input signal before it enters the tape machine. Happens in parallel to *monitor* so they are independent of each other. Essentially a VCA right before the record head. When activated the 'default' level (0V) is zero gain, so attach a unipolar envelope to increase record level with CV, or a voltage offset to control the level directly.


## ii

W/Tape has an extensive ii implementation, allowing for many extended techniques not possible (nor practicable) via the front panel.

The following serves as a summary of the core programming interface ii hosts can use to control W/Tape. Each host may have different top-level implementation or formatting for these commands -- for example, Teletype uses `W/T.REC` to address the `record` setter. See each hosts' docs for more information and expected formatting.

### setters

`record( is_recording )`  
  Set recording state.
  - `1` is _on_
  - `0` is _off_

***

`play( is_playing )`  
  Set playback state.
  - `1` plays forward at 1x speed
  - `0` stops playback
  - `-1` plays backwards at 1x speed

***

`reverse()`  
  Reverse tape direction. No arguments.

***

`speed( rate/num, (optional)denominator )`  
  Set speed as a rate, or ratio. Negative values are reverse

***

`freq( v/8 )`  
  Set speed as a frequency style value, in terms of 1-volt-per-octave. Maintains reverse state.
  - `0` is equivalent to `speed(1)`

***

`erase_strength( level )`  
  Strength of erase head when recording. Think the opposite of feedback.
  - `0` is overdub
  - `1` is overwrite

***

`monitor_level( gain )`  
  Set the gain of the 'dry' path direct from IN to OUT.

***

`rec_level( gain )`  
  Set the gain of IN material recorded to tape.

***

`echo_mode( active )`  
  Sets 'destructive looping' effects.
  - `1` plays back before erasing
  - `0` (default) erases first

***

`loop_start()`  
  Set the current tape location as the beginning of a loop.

***

`loop_end()`  
  Set the current tape location as the loop end, and jump to start.

***

`loop_active( is_active )`  
  Set the state of looping. Deactivating does not erase loop start/end -- can recover old loops.
  - `1` activates looping
  - `0` deactivates looping

***

`loop_scale( scale )`
  Multiply or divide loop size by scale.
  - positive values: multiply loop size by value
  - negative values: divide loop size by value
  - `0` resets loop size to original window

***

`loop_next( direction )`
  Move loop brace forward/backward by length of loop.
  - positive values: move forward by one length
  - negative values: move backward by one length
  - `0` jumps to start of the current loop (eg. re-triggers)

***

`timestamp( seconds )`
  Move tape playback to an absolute location (in seconds).

***

`seek( seconds )`
  Move tape playback (by seconds) relative to the current location.

### getters

```lua
get('record') -> is_recording
get('play') -> is_playing
get('speed') -> rate
get('freq') -> v8
get('erase_strength') -> level
get('monitor_level') -> gain
get('rec_level') -> gain
get('echo_mode') -> is_active
get('loop_start') -> timestamp in S
get('loop_end') -> timestamp in S
get('loop_active') -> is_active
get('loop_scale') -> scale
get('timestamp') -> timestamp in S
```

Using a combination of local storage and the `timestamp` commands, your script can replicate the behavior of the cue system.

`loop_scale` and `loop_next` can be used for dynamic rhythmic looping with nested slicing & playback of the tape.

`speed` and `freq` can be used to modulate tape speed in musical ways, especially useful for treating recordings as samples to be re-pitched. `freq` is an easy way to have musical relationships of tones, while `speed` makes poly-rhythmic playback or just-intoned harmonies possible through ratiometric speed setting.

In a pinch, you can use a stream of ii commands to add additional CV control over W/Tape. Parameters like `rec_level` which are not available as CV destinations on panel, can thus be added.