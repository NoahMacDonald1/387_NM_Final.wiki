My project uses 5 buttons, and one Servo motor. 4 of them are inputs for the pattern lock, and the last is the reset code button. All 5 buttons are in input pullup mode in my code, meaning they read as logic high until they are pressed. The servo is a non-continuous microservo.

### The Pattern Lock
As I mentioned above, 4 of my buttons are used in my box's main feature, a pattern lock. In my code, each of the buttons is matched with a value, 1-4. These values are stored in an array in the order they're entered. After 6 numbers have been entered, the code compares the input code with the stored correct code. If the pattern is correct, the box opens (see "The Servo"). If incorrect, the box will not open, and will reset to allow another attempt.

