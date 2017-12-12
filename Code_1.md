This is the code to get information from the buttons, to know if they are pressed or not.

```java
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
}
```

