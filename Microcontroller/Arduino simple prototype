const int PIN_BUTTON = 3;
const int PIN_POT = A0;
const int PIN_BUZZER = 6;
const int PIN_R = 9;
const int PIN_G = 10;
const int PIN_B = 11;

enum State {
  STOPPED,
  RUNNING,
  PAUSED
};

State currentState = STOPPED;

unsigned long buttonPressTime = 0;
bool buttonWasPressed = false;

const unsigned long LONG_PRESS_TIME = 1000; // ms

void setup() {
  Serial.begin(9600);
  Serial.println("System starting...");
  
  pinMode(PIN_BUTTON, INPUT_PULLUP);
  pinMode(PIN_BUZZER, OUTPUT);

  pinMode(PIN_R, OUTPUT);
  pinMode(PIN_G, OUTPUT);
  pinMode(PIN_B, OUTPUT);

  setStoppedState();
  
  Serial.println("Controls:");
  Serial.println("- Short press: Toggle RUN/PAUSE");
  Serial.println("- Long press (>1.2s): STOP");
  Serial.println("==============================");
}

void loop() {
  handleButton();
  handleBuzzer();
  
  debugInfo();
}

void debugInfo() {
  static unsigned long lastDebugTime = 0;
  if (millis() - lastDebugTime > 1000) {
    lastDebugTime = millis();
    
    Serial.print("State: ");
    switch(currentState) {
      case STOPPED: Serial.print("STOPPED"); break;
      case RUNNING: Serial.print("RUNNING"); break;
      case PAUSED: Serial.print("PAUSED"); break;
    }
    
    Serial.print(" | Pot: ");
    Serial.println(analogRead(PIN_POT));
  }
}

void handleButton() {
  bool buttonPressed = !digitalRead(PIN_BUTTON);

  if (buttonPressed && !buttonWasPressed) {
    buttonWasPressed = true;
    buttonPressTime = millis();
    Serial.println("Button pressed down");
  }

  if (!buttonPressed && buttonWasPressed) {
    unsigned long pressDuration = millis() - buttonPressTime;
    buttonWasPressed = false;

    Serial.print("Button released after ");
    Serial.print(pressDuration);
    Serial.println(" ms");

    if (pressDuration >= LONG_PRESS_TIME) {
      Serial.println("-> LONG PRESS: STOPPING");
      setStoppedState();
    } else {
      Serial.println("-> SHORT PRESS: TOGGLING");
      toggleRunPause();
    }
  }
}

void toggleRunPause() {
  if (currentState == STOPPED || currentState == PAUSED) {
    setRunningState();
  } else if (currentState == RUNNING) {
    setPausedState();
  }
}

void setStoppedState() {
  currentState = STOPPED;
  setRGB(255, 0, 0);
  noTone(PIN_BUZZER);
  Serial.println("STATE: STOPPED (Red)");
}

void setRunningState() {
  currentState = RUNNING;
  setRGB(0, 255, 0);
  Serial.println("STATE: RUNNING (Green)");
}

void setPausedState() {
  currentState = PAUSED;
  setRGB(255, 255, 0);
  noTone(PIN_BUZZER);
  Serial.println("STATE: PAUSED (Yellow)");
}

void handleBuzzer() {
  if (currentState != RUNNING) {
    noTone(PIN_BUZZER);
    return;
  }

  int potValue = analogRead(PIN_POT);
  int frequency = map(potValue, 0, 1023, 150, 2000);
  
  if (potValue < 10 || potValue > 1013) {
    static bool warningShown = false;
    if (!warningShown) {
      Serial.println("WARNING: Check potentiometer connection!");
      warningShown = true;
    }
  }

  tone(PIN_BUZZER, frequency);
  
  static unsigned long lastFreqPrint = 0;
  if (millis() - lastFreqPrint > 2000) {
    lastFreqPrint = millis();
    Serial.print("Buzzer frequency: ");
    Serial.print(frequency);
    Serial.print(" Hz (Pot: ");
    Serial.print(potValue);
    Serial.println(")");
  }
}

void setRGB(int r, int g, int b) {
  analogWrite(PIN_R, r);
  analogWrite(PIN_G, g);
  analogWrite(PIN_B, b);
}
