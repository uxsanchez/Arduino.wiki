This is the code to import the videos, play them and work with them.

```java
import processing.video.*;   // import library called processing video to reproduce the videos

// Video
Movie 
  myMovie1, 
  myMovie2, 
  myMovie3;

void setup () {  
 // load the video files
  myMovie1 = new Movie(this, "Desktop/SCAPEROOM/VIDEOPRESENTATION.mp4");
  myMovie2 = new Movie(this, "Desktop/SCAPEROOM/VIDEOGAMEOVER.mp4");
  myMovie3 = new Movie(this, "Desktop/SCAPEROOM/VIDEOWELLDONE.mp4"); 
}

// to be able to play the videos
void movieEvent(Movie m) {
  m.read();
}

void draw () { 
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
```