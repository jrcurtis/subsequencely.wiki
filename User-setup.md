![User mode setup](https://github.com/jrcurtis/subsequencely/raw/master/documentation/images/user_setup.png)

User setup consists of 2 screens. The first one contains a bunch of checkboxes, and a bunch of number widgets. The first checkbox on the top left enables the checkbox row in user mode. The column of checkboxes to the right can enable the bipolar mode for the fader on each row. This is useful for values like panning, where it makes more sense to think of it as a negative/positive value.

On the right half of the screen are the number widgets for configuring the MIDI channel for each row. These work just like the ones in session setup mode.

![User mode setup second page](https://github.com/jrcurtis/subsequencely/raw/master/documentation/images/user_setup_shifted.png)

By pressing shift, you can access the second screen of settings for user mode, which is primarily for configuring the CC of each row. The checkbox-row checkbox from the first screen is also there, to remind you of how you have that row configured while you’re entering the CC. The checkbox row works a little differently from the others. Each pad on the checkbox row sends on a CC one greater than the one before, so you get a consecutive chunk of 8 CCs, since configuring them individually would be just too much.