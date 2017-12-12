This is the code to import the sound and make it work.

```java
import ddf.minim.*;          // import library called minim to reproduce the sound

// Sound
Minim minim;
AudioPlayer sound;

void setup () {  
  // load the sound file
  minim = new Minim(this);
  sound = minim.loadFile("Desktop/SCAPEROOM/Effect.aiff");
}
```