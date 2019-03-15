**Overview:** Working on your core muscles is one of the better ways to help stay slim. One of the best workouts for this is to do leg throwdowns with a partner. But if you do not have a partner or you just get bored or do not have a good form the best way to make it fun is to play a game. My idea is to make it into a game that randomly picks where your legs go and make sure they touch the ground.

Primary Components:

1 or 2 Arduino Microprocessors (depends on pin layout)
* 6 Multicolored LEDs (some colors will repeat)
* Buzzer
* Display
* load sensors

**Primary Functions:**

The game functions like a Simon says type game. A certain LED will light up and you must .
It's the users job to tilt the stability toward each LED in the correct randomly generated pattern. The gyroscope tilt readings for x, y, z will be correlated to each corner of the stability board corresponding to the appropriate corner/LED on the board.
The users score (how many patterns they have completed consecutively) will be displayed on some type of LCD or LED matrix display.
If the user gets the pattern wrong, a different buzzer tone will sound and the displayed scope will reset to 0 and the randomly generated LED light/buzzer pattern will start at 1 again and increment up 1 as the user achieves higher levels.
Start, Stop, and Reset button will be implemented as well.