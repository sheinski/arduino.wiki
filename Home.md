 за да използвате датчика MAX6675, ни трябва също така и библиотека за Arudino, която да го поддържа. Можеме да я изтеглиме от тук: https://github.com/adafruit/MAX6675-library

След като инсталирате библиотеката, можете да използваме следния код за тестване на връзката с датчика:

#include <Adafruit_MAX6675.h>

int ktcSO = 7; 
int ktcCS = 6; 
int ktcCLK = 5;

Adafruit_MAX6675 thermocouple(ktcCLK, ktcCS, ktcSO);

void setup() {
  Serial.begin(9600);
  while (!Serial) delay(1); //wait for serial port to connect
  Serial.println("MAX6675 test");
  //Initialize the MAX6675
  thermocouple.begin();
}

void loop() {
  //get the temperature in degrees Celsius
  double c = thermocouple.readCelsius();
  //print the temperature to serial monitor
  Serial.print("Temperature: ");
  Serial.print(c);
  Serial.println("C");
  delay(1000);
}
