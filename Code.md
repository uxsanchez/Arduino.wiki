## FSR Sensor Arduino Code
We copied the code from Adafruit Learning System and then we transformed it to our needs. This is the result:
```java
int fsrPin = 0;     // the FSR and 10K pulldown are connected to a0
int fsrReading;     // the analog reading from the FSR resistor divider

void setup() {
  // initialize the serial communication:
  Serial.begin(9600);
}

void loop() {
 fsrReading = analogRead(fsrPin);  
 Serial.print("Analog reading = ");
  // Serial.print(fsrReading);     // the raw analog reading
 
  // We'll have a threshhold, qualitatively determined
  if (fsrReading > 200) {
    Serial.println('P');
    delay(1000);
  }
   else {
    Serial.println ('N');
    delay(1000);
    }
}
```
## Buttons Arduino Code
```java
void setup() {
  // initialize the serial communication:
  Serial.begin(9600);

  pinMode(3, INPUT_PULLUP);
  pinMode(4, INPUT_PULLUP);
  pinMode(5, INPUT_PULLUP);
  pinMode(6, INPUT_PULLUP);
}

void loop() {
  if ((digitalRead(3) == LOW)&&(digitalRead (4)== LOW)&&(digitalRead (5)== LOW)&&(digitalRead (6)== LOW)){
    Serial.println('H');
    delay(1000);
  }
}
``