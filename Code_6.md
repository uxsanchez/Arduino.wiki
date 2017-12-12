This is the code for the chrono.
```java
int timePlayer = 300; // declare the time is going to be counting the chrono, 5 minutes

void setup () {  
  // font for the game
  cronoFont = createFont("Eurostile", 1, true);
  textFont(cronoFont);
  textAlign(CENTER, CENTER);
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