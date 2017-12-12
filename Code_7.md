This is the code for relating the codes explained before and where the basic settings are written.

```java
PFont cronoFont;      // declaring the font for the chrono
PImage                // declaring the images we are going to use for the beginning
  loading, 
  ready;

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

void setup () {  

  size(1360, 768);

  // window adjustable in size
  surface.setResizable(true);
  // background colour
  background(white);

  // as the processing needs some time to load the videos, while the videos are loaded this image
  loading = loadImage("Desktop/SCAPEROOM/loading.png");
  image(loading, (width - loading.width)/2, (height - loading.height)/2);

  // as the processing needs some time to load the videos, to know when the videos are loaded this image
  ready = loadImage("Desktop/SCAPEROOM/ready.png");
}

void draw () {

  background(colorGround);
  noStroke();

  if (!isStart) {
    // videos loaded, game prepared
    image(ready, (width - ready.width)/2, (height - ready.height)/2);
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
```