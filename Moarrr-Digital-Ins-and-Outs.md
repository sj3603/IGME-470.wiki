# Moar Digital Ins and Outs
What I have is pretty simple expansion on what was done in class. It's a basic button and switch combo, where-in the button determines if the lights are on or off, and the switch is used to choose which color LED the user desires to have on, the blue LED or the red LED. I wanted to have both lights go on originally, with the button deciding their intensity, but I didn't know how to change the power output to the lights so I had to settle for switching between them.

![Completed Board](https://media.discordapp.net/attachments/819355127998709802/842189637333417984/PXL_20210513_000040940.jpg?width=901&height=676)
### [Demonstration Video](https://youtu.be/G2OnmkBTkoo)

## Arduino Code
```c
// constants won't change. They're used here to set pin numbers:
const int buttonPin = 9;     // the number of the pushbutton pin
const int switchPin = 15;
const int ledPin =  14;// the number of the LED pin
const int ledPin2 = 7;

// variables will change:
int buttonState = 0;         // variable for reading the pushbutton status
int switchState = 0;

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
  pinMode(ledPin2, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);
  pinMode(switchPin, INPUT);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);
  switchState = digitalRead(switchPin);

  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonState == HIGH){
    if (switchState == LOW){
      digitalWrite(ledPin, HIGH);
      digitalWrite(ledPin2, LOW);
    }
    else
    {
      digitalWrite(ledPin, LOW);
      digitalWrite(ledPin2, HIGH);
    }
  }
  else{
    digitalWrite(ledPin, LOW);
    digitalWrite(ledPin2, LOW);
  }
}
```