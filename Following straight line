#include <LiquidCrystal.h>

LiquidCrystal lcd(8, 9, 4, 5, 6, 7);

const int IN1 = A1;   // left motors
const int IN2 = A2;
const int ENA = 2;
const int IN3 = A3;   // right motors
const int IN4 = A4;
const int ENB = A5;
 

void setup() { //set pin to output
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

//let motor rotate at maximum speed
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3,HIGH);
  digitalWrite(IN4, LOW);
  digitalWrite(ENB,HIGH);
  digitalWrite(ENA,HIGH);
}

void loop() {
  for (int i = 10; i >= 0; i--) {
    lcd.clear();
    // Line 1: Status
    lcd.setCursor(0, 0);
    lcd.print("Car is Running");
    
    // Line 2: Countdown Timer
    lcd.setCursor(0, 1);
    lcd.print("Time left: ");
    lcd.print(i);
    lcd.print("s  "); // Extra spaces to clear trailing digits
    
    delay(1000); // Wait 1 second for each countdown step
  }
  //stop
  digitalWrite(ENA, LOW);
  digitalWrite(ENB, LOW);
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);

  // 4. Update LCD to show Stopped
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Car Stopped!   ");
  lcd.setCursor(0, 1);
  lcd.print("Program End");

  // Lock the code here so the sequence only runs ONCE when powered on
  while (true) {
    // Do nothing forever
  }
}
