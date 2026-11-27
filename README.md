const int ldrPin = A0;
const int ledPins[] = {2, 3, 4, 5, 6, 7, 8, 9};

const int darkThreshold = 400;
const int brightThreshold = 500;
bool ledsOn = false;

void setup() {
  Serial.begin(9600);

  for (int pin : ledPins) {
    pinMode(pin, OUTPUT);
  }
}

void loop() {
  int lightLevel = analogRead(ldrPin);
  Serial.println(lightLevel);

  if (lightLevel < darkThreshold) {
    ledsOn = true;
  } else if (lightLevel > brightThreshold) {
    ledsOn = false;
  }

  for (int pin : ledPins) {
    digitalWrite(pin, ledsOn ? HIGH : LOW);
  }

  delay(100);
}
