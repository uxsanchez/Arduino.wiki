The tricky thing in our code was mixing both codes at the same time, arduino code and processing code. First, the arduino code has to be loaded, and then, when this is ready, play the processing code. At first it was not easy, but we finally got it. This is the final complete code:

# ARDUINO CODE
```java
int fsrPin = 0;     // the FSR sensor and 10K pulldown are connected to a0
int fsrReading;     // the analog reading from the FSR resistor divider

void setup() {
  // initialize the serial communication:
  Serial.begin(9600);

  pinMode(13, INPUT_PULLUP);  // game button 1
  pinMode(12, INPUT_PULLUP);  // game button 2
  pinMode(11, INPUT_PULLUP);  // game button 3
  pinMode(10, INPUT_PULLUP);  // game button 4
  pinMode(6, INPUT_PULLUP);   // start game button
}

void loop() {
  // read if the button is pressed (so it can start the game), if this happens print B.
  if (digitalRead(6) == LOW) {
    Serial.println('B');
    delay(1000);
  }
  // read if the four buttons are pressed at the same time, if this happens print H.
  else if ((digitalRead(13) == LOW) && (digitalRead (12) == LOW) && (digitalRead (11) == LOW) && (digitalRead (10) == LOW)) {
    Serial.println('H');
    delay(1000);
  }
  else {

    fsrReading = analogRead(fsrPin);  // read how much pressure the person sitting on it is making

    // read if the pressure is higger than 200, print P
    if (fsrReading > 200) {
      Serial.println('P');
      delay(1000);
    }
  }
}
```
# PROCESSING CODE
```java
import ddf.minim.*;          // import library called minim to reproduce the sound
import processing.video.*;   // import library called processing video to reproduce the videos
import processing.serial.*;  // import the information got from the arduino

Serial myPort;        // The serial port

PFont cronoFont;      // declaring the font for the chrono
PImage                // declaring the images we are going to use for the beginning
  loading, 
  ready;

int timePlayer = 300; // declare the time is going to be counting the chrono, 5 minutes

// Video
Movie 
  myMovie1, 
  myMovie2, 
  myMovie3;

// Sound
Minim minim;
AudioPlayer sound;


color  // declare the different colours used
  white = color(255), 
  black = color(0), 
  orange = color (239, 127, 26), 
  red = color (255, 0, 0);

color colorGround = white; // declare the background colour

String t = "";  // text

boolean // declare the booleans used to make the code work
  isStart = false, // to know if the game has started or not
  endPresentation = false, // to know if the video of the presentation has finished or not
  isDiscounting = false, // to know if the chrono has started with the countdown or not
  isOut = false, // to know if they can get out or not
  isGameOver = false, // to know if the chrono has finished or not, so if it is game over or not
  showVideo = false;         // to know if a video is going to be played or not

// Timer class
Timer 
  crono = new Timer(), 
  startCrono = new Timer();


void setup () {  

  size(1360, 768);

  // window adjustable in size
  surface.setResizable(true);
  // background colour
  background(white);

  // as the processing needs some time to load the videos, while the videos are loaded this image
  loading = loadImage("Desktop/SCAPEROOM/loading.png");
  image(loading, (width - loading.width)/2, (height - loading.height)/2);

  // font for the game
  cronoFont = createFont("Eurostile", 1, true);
  textFont(cronoFont);
  textAlign(CENTER, CENTER);

  // load the sound file
  minim = new Minim(this);
  sound = minim.loadFile("Desktop/SCAPEROOM/Effect.aiff");

  // load the video files
  myMovie1 = new Movie(this, "Desktop/SCAPEROOM/VIDEOPRESENTATION.mp4");
  myMovie2 = new Movie(this, "Desktop/SCAPEROOM/VIDEOGAMEOVER.mp4");
  myMovie3 = new Movie(this, "Desktop/SCAPEROOM/VIDEOWELLDONE.mp4");  
  // as the processing needs some time to load the videos, to know when the videos are loaded this image
  ready = loadImage("Desktop/SCAPEROOM/ready.png");

  // list all the available serial ports
  println(Serial.list());

  // I know that the third port in the serial list on my Mac is always my
  // arduino, so I open Serial.list()[2].
  myPort = new Serial(this, Serial.list()[2], 9600);

  // don't generate a serialEvent() unless you get a newline character:
  myPort.bufferUntil('\n');
}

// to be able to play the videos
void movieEvent(Movie m) {
  m.read();
}

void draw () {

  background(colorGround);
  noStroke();

  if (!isStart) {
    // videos loaded, game prepared
    image(ready, (width - ready.width)/2, (height - ready.height)/2);
  }

  // show the videos
  if (showVideo) {
    if (!endPresentation) {
      image(myMovie1, 0, 0, width, height);
    }
    if (isGameOver) {
      image(myMovie2, 0, 0, width, height);
    }
    if (isOut) {
      image(myMovie3, 0, 0, width, height);
    }
  }


  textSize(height/4);
  fill(white);
  text(t, width/2, (height/4)*3);

  // if the presentation video has finished
  if (endPresentation) {
    crono.update();
  } else {
    // if the game and the video presentation has started
    if (isStart) {
      startCrono.update();
      // if has end the time of the video presetation
      if (startCrono.isFinished()) {
        startCrono.pause ();
        endPresentation = true;  
        showVideo = false;
        isDiscounting = true;
        crono.reset();
        crono.setting(timePlayer);
      }
    }
  }

  // if the time of the chrono is discounting
  if (isDiscounting) {
    showCrono(5, height/4);
  }

  // if has finished the time of the game
  if (crono.isFinished()) {
    crono.pause();
    isGameOver = true;
    showVideo = true;
    myMovie2.play();
    t = "GAME OVER";
  }

  // if they have got finished the game
  if (isOut) {
    crono.pause();
    t = "WELL DONE";
  }
}

String textCrono() {  
  String r = nf(crono.minutes(), 2)+":"+nf(crono.seconds(), 2);
  return r;
}


// the chrono is shown
// tblink is the time is has to be taken away to be put on in red and intermittent
// s is the size of the font

void showCrono(int tblink, int s) {

  boolean blink = false;
  // flicker time (mSeg)
  int timeBlink = 250; 

  textSize(s);

  if (crono.minutes() == 0 && crono.seconds() <= tblink) {
    blink = true;
  }

  if (blink && !isOut) {
    // chrono intermittent
    if ((millis()/timeBlink) % 2 == 0) {
      fill(red);
      text(textCrono(), width/2, height/2);
    }
  } else {
    // fixed chrono
    fill(black);
    text(textCrono(), width/2, height/2);
  }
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

 // Timer class, countdown timer
 // Starts, udaptates the counter and resets the countdown
 // Returns the seconds and the minutes elapsed
 
class Timer {  
  int 
    count = 0, 
    timerStart = 0; 
  int 
    tics = 0, 
    seconds, 
    minutes;  
  boolean
    stopped = true, 
    finished = false;

  Timer() {
  }

  void setting( int c ) {
    count = (c+1) * 1000;
  }

  void update() {  
    if (!stopped) {
      tics = (count + timerStart) - millis();  
      seconds = tics / 1000;
      minutes = seconds / 60;
      seconds = seconds % 60;
      minutes = minutes % 60; 
      if ( tics < 0 )
        finished = true;
      else
        finished = false;
    }
  }

  void pause() { 
    stopped = true;
  }

  boolean isFinished() {
    if ( finished ) 
      return true;
    else 
    return false;
  }


  void reset() {
    stopped = false;
    timerStart = millis();
  }

  int seconds() { 
    return seconds;
  }
  int minutes() { 
    return minutes;
  }
} 
```