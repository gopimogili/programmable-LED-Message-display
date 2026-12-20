# programmable-LED-Message-display
arduino based  programmable LED matrix message display using MAX7219

#include <LedControl.h>

// DIN, CLK, CS, number of modules
LedControl lc = LedControl(11, 13, 10, 4);

// Reverse horizontal pixel order
byte reverseBits(byte x) {
  byte y = 0;
  for (int i = 0; i < 8; i++) {
    y = (y << 1) | (x & 1);
    x >>= 1;
  }
  return y;
}

// Letter R
byte letterR[8] = {
  B01111100,
  B01000100,
  B01000100,
  B01111100,
  B01010000,
  B01001000,
  B01000100,
  B00000000
};

// Letter V
byte letterV[8] = {
  B01000100,
  B01000100,
  B01000100,
  B01000100,
  B00101000,
  B00101000,
  B00010000,
  B00000000
};

void displayLetter(int module, byte letter[]) {
  for (int row = 0; row < 8; row++) {
    lc.setRow(module, row, reverseBits(letter[row]));
  }
}

void setup() {
  for (int i = 0; i < 4; i++) {
    lc.shutdown(i, false);
    lc.setIntensity(i, 5);
    lc.clearDisplay(i);
  }
}

void loop() {
  // Display R V R
  displayLetter(0, letterR);
  displayLetter(1, letterV);
  displayLetter(2, letterR);

  lc.clearDisplay(3);

  delay(5000);
