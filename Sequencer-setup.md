![Sequencer mode setup](https://github.com/jrcurtis/subsequencely/raw/master/documentation/images/sequencer_setup.png)

In sequencer setup mode, you can access settings global to the sequencer, mostly related to timing! 

There are two sliders: a green one on top for tempo and a blue one underneath for swing. Tempo can always be entered by tapping the click button, but the tempo slider is useful for accessing some common values. Each pad is split up into 15 values, with the smallest one (a light press of the leftmost pad) being 60 BPM. This allows you to enter 90 BPM by hitting the second pad with maximum velocity, or 120 by hitting the fourth pad.

The swing slider is really good, and can’t be accessed anywhere else in the program. It’s a bipolar slider, with the zero point on the fourth pad, which represents 50%, or straight timing. To the right you have the values 58%, 66%, 75%, and 83%, and to the left, 42%, 33%, and 25%. These values may not be exact, and behavior may become strange at the extreme values. Beware.

##Blinky tempo indicator

There are also some checkboxes. On the left, right below the sliders there are two checkboxes for enabling visual tempo indicators. The bottom one makes the click button flash in time to the bpm, and the the top one turns the top row of buttons into a playhead indicator for the current master sequence (the topmost track currently playing). If there is no master sequence, the position indicator will not be active, but the blink indicator always flashes with the global tempo.

##MIDI/Clock

All the way on the bottom left is a checkbox to switch between the USB MIDI port (red) and the DIN port (green). This is the port that all messages will be sent on. Notes, CC, and clock get sent using this port.

Right of that is the send MIDI clock checkbox. When this is on, a clock signal will be sent in time with the current BPM.

And to the right of that are two more checkboxes, which govern receiving MIDI clock. The bottom one enables external MIDI clock, and the top one selects between listening on USB (red) or DIN (green) ports. With external MIDI clock enabled, the sequencer will only step forward on receiving a clock signal, so even if you press play on a sequence, it will not actually step forward without a clock signal being received.

Note that using swing with external clock enabled may be unreliable, as swing can cause notes to fall between the clock ticks, which means that the internal clock must be used to fill in the gaps. For the most accurate timing when using external clock leave swing at 50%, and every step will fall in line with the clock signal.