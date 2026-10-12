/*
  Project: Team 12 - Automated Wall-Painting Machine
  Description: Controls geared DC motors for movement along the wall, 
               integrated with safety limit switches and emergency stops.
*/

// Pin Definitions
const int motorPin1 = 3;        // DC Motor Direction Pin 1
const int motorPin2 = 4;        // DC Motor Direction Pin 2
const int enablePin = 5;        // PWM Speed Control (Motor Driver)
const int limitSwitchStart = 6; // Start travel limit switch
const int limitSwitchEnd = 7;   // End of travel limit switch (stop at end of travel)
const int emergencyStop = 8;    // Accessible emergency stop button

void setup() {
  // Configure motor control pins
  pinMode(motorPin1, OUTPUT);
  pinMode(motorPin2, OUTPUT);
  pinMode(enablePin, OUTPUT);

  // Configure safety and limit switch pins with internal pull-ups
  pinMode(limitSwitchStart, INPUT_PULLUP);
  pinMode(limitSwitchEnd, INPUT_PULLUP);
  pinMode(emergencyStop, INPUT_PULLUP);
  
  Serial.begin(9600);
  Serial.println("Team 12 Wall-Painting Machine Initialized.");
}

void loop() {
  // 1. Check Emergency Stop (Highest Priority Constraint)
  if (digitalRead(emergencyStop) == LOW) {
    stopMachine();
    Serial.println("Safety Alert: Emergency Stop Engaged!");
    delay(100);
    return;
  }

  // 2. Check End of Travel Limit Switch
  if (digitalRead(limitSwitchEnd) == LOW) {
    stopMachine();
    Serial.println("Reached end of travel. Stopping operation safely.");
    return;
  }

  // 3. Normal Operating Mode: Drive mechanism along the wall
  moveForward(200); // Speed range: 0 to 255
}

// Function to move the painting mechanism forward
void moveForward(int speed) {
  digitalWrite(motorPin1, HIGH);
  digitalWrite(motorPin2, LOW);
  analogWrite(enablePin, speed);
}

// Function to halt all motion
void stopMachine() {
  digitalWrite(motorPin1, LOW);
  digitalWrite(motorPin2, LOW);
  analogWrite(enablePin, 0);
}