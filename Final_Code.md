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