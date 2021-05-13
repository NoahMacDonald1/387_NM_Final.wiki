My project uses 5 buttons, and one Servo motor. 4 of them are inputs for the pattern lock, and the last is the reset code button. All 5 buttons are in input pullup mode in my code, meaning they read as logic high until they are pressed. The servo is a non-continuous microservo.

### The Servo
![A servo motor wired to an Arduino](https://github.com/NoahMacDonald1/387_NM_Final/blob/main/images/just_the_servo.png)

The servo motor isn't anything special. It controls the lid of the box, opening it when the correct pass code is input.

## The Buttons
As I mentioned above, 4 of my buttons are used in my box's main feature, a pattern lock. In my code, each of the buttons is matched with a value, 1-4. These values are stored in an array in the order they're entered. After 6 numbers have been entered, the code compares the input code with the stored correct code. If the pattern is correct, the box opens. If incorrect, the box will not open, and will reset to allow another attempt.

![Buttons on a breadboard](https://github.com/NoahMacDonald1/387_NM_Final/blob/main/images/just_the_buttons.png)

In the picture above, the left 4 buttons are the pattern lock buttons, while the one on the right is the reset button.

## Resetting the Password
I built in the ability to change the password, and it is toggled by pressing the rightmost button on the breadboard. I'll cover it better in the "How To" page.