![Playback mode](https://github.com/jrcurtis/subsequencely/raw/master/documentation/images/play_mode.png)

The playback submode is used to play, mute, solo, etc. the sequences you read about in sequencer mode. The reason it is called a submode is that the buttons it uses are always active in every mode, so these features are always immediately accessible.

The playback functions are accessed through the 8 play buttons along the right side of the pad grid, and four modifier buttons along the bottom left (record arm, track select, mute, and solo). By themselves the play buttons will start or stop a track, and they light up to indicate that they are currently playing. With the use of the modifiers more tasks can be performed.

Sequences have independent playheads. They are only synchronized to the nearest step (16th note), so each sequence can be at a different position. To help with lining up the sequences, you can hold shift while pressing a play button, and it will not start playing until the start of the master track’s next beat. The master track is NOT the same thing as the active track. The master track is the topmost track that is currently playing, and it is used as a reference by other tracks for when the start of a beat is.

Record arm is used to arm the sequencer for live recording. While this button is lit red, and the active track is playing, anything you play will be recorded.

Track select is used to set which track is currently “active”. The active track has special functionality in several modes, and is described in its own section below. This button always reflects the color of the active track. While holding this button, the play button of the active track will light green.

Mute is used to prevent a track from sounding, but allow it to keep playing to maintain its place in the sequence. If any tracks are currently muted, the mute button will be yellow, and muted tracks are indicated in yellow while this button is held down.

Solo is like the opposite of mute. If there is at least one soloed track, all the non soloed tracks are muted. When one or more tracks are soloed, the solo button turns blue. As usual, hold this down to see which tracks are soloed.

##Active Track

There is always one track out of the 8 available that is designated as the active track, and its purpose is different in different modes. The active track can be changed at any time by holding down the track select button and pressing one of the 8 play buttons. You can always tell which track is active because the track select button changes its color to match that of the track.

In notes mode, the active track is the one whose layout shows up on the pads. The note that gets played when you press a pad, or recorded when live recording is on, is determined by the active track’s layout, and when you play the pads, the midi channel that they send on is the active track’s midi channel (configurable in session setup mode). However, a track being active is independent from it being armed. You can have one track be active and another one be armed and only the armed one will be recorded into.

Another feature of the active track in notes mode is that when the active track is playing, the corresponding pads will light up when notes are played (assuming the layout hasn’t been transposed too far up or down, and the note hasn’t been removed from the current scale).

Notes setup uses the active track to determine which settings you are editing, since most of the settings there, like the control code and row offset, have a unique value for each track.

In sequencer mode, the active track is the one that is displayed and edited.