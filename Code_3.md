This is the code for analyzing the information sent by the arduino. And then with each information what the processing has to do.

```java
import processing.serial.*;  // import the information got from the arduino
Serial myPort;        // The serial port

void setup () {  
  // list all the available serial ports
  println(Serial.list());

  // I know that the third port in the serial list on my Mac is always my
  // arduino, so I open Serial.list()[2].
  myPort = new Serial(this, Serial.list()[2], 9600);

  // don't generate a serialEvent() unless you get a newline character:
  myPort.bufferUntil('\n');
}

void serialEvent (Serial myPort) {
  // get the ASCII string:
  String inString = myPort.readStringUntil('\n');
  // if H is recived from the arduino, play the sound and put an orange background witha text
  if (inString.charAt(0) == 'H') {
    showVideo = false;
    colorGround = orange;
    sound.play();
    t = "READ 66";
  }
  // if B is recived from the arduino, play the video presentation and start the chrono
  if (inString.charAt(0) == 'B') {
    isStart = true;
    showVideo = true;
    myMovie1.play();
    startCrono.reset();
    startCrono.setting(int(myMovie1.duration()));
  }
  // if P is recived from the arduino, play the game over video and the sound
  if (inString.charAt(0) == 'P') {
    isGameOver = false;
    showVideo = true;
    isOut = true;
    sound.play();
    myMovie3.play();
    t = "";
  }
}
```