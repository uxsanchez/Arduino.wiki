This is the code for the pressure sensor. We had to look in Adafruit for the code, and the modify it in the way we needed.

```java
int fsrPin = 0;     // the FSR sensor and 10K pulldown are connected to a0
int fsrReading;     // the analog reading from the FSR resistor divider

void loop() {

    fsrReading = analogRead(fsrPin);  // read how much pressure the person sitting on it is making

    // read if the pressure is higger than 200, print P
    if (fsrReading > 200) {
      Serial.println('P');
      delay(1000);
    }
  }
```