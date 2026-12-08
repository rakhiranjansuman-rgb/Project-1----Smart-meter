# Project-1----Smart-meter
 Measures electricity consumption: Records how much electrical energy is consumed in kilowatt-hours (kWh).  Automatic meter reading: Sends electricity consumption data automatically to the electricity company. Real-time monitoring: Allows consumers to monitor their electricity usage. 

print (RAKHI)

#include <PZEM004Tv30.h>

PZEM004Tv30 pzem(Serial2, 16, 17);

void setup() {
  Serial.begin(115200);
  Serial.println("Smart Energy Meter");
}

void loop() {
  float voltage = pzem.voltage();
  float current = pzem.current();
  float power = pzem.power();
  float energy = pzem.energy();

  if (isnan(voltage) || isnan(current)) {
    Serial.println("Sensor Error!");
  } else {
    Serial.print("Voltage: ");
    Serial.print(voltage);
    Serial.println(" V");

    Serial.print("Current: ");
    Serial.print(current);
    Serial.println(" A");

    Serial.print("Power: ");
    Serial.print(power);
    Serial.println(" W");

    Serial.print("Energy: ");
    Serial.print(energy);
    Serial.println(" kWh");
  }

  Serial.println("------------------");
  delay(2000);
}


#include <PZEM004Tv30.h>
#include <SoftwareSerial.h>

// Create serial communication
SoftwareSerial mySerial(10, 11);

// Initialize PZEM sensor
PZEM004Tv30 pzem(mySerial);

void setup()
{
    Serial.begin(9600);

    Serial.println("SMART ENERGY METER");
    Serial.println("------------------");
}

void loop()
{
    // Read electrical parameters
    float voltage = pzem.voltage();
    float current = pzem.current();
    float power = pzem.power();
    float energy = pzem.energy();
    float frequency = pzem.frequency();
    float pf = pzem.pf();

    // Display readings
    if (isnan(voltage) || isnan(current))
    {
        Serial.println("Sensor Error!");
    }
    else
    {
        Serial.print("Voltage: ");
        Serial.print(voltage);
        Serial.println(" V");

        Serial.print("Current: ");
        Serial.print(current);
        Serial.println(" A");

        Serial.print("Power: ");
        Serial.print(power);
        Serial.println(" W");

        Serial.print("Energy: ");
        Serial.print(energy);
        Serial.println(" kWh");

        Serial.print("Frequency: ");
        Serial.print(frequency);
        Serial.println(" Hz");

        Serial.print("Power Factor: ");
        Serial.println(pf);
    }

    Serial.println("------------------");

    delay(2000);
}
#include <iostream>
using namespace std;

int main()
{
    cout << "Hello World";
    return 0;
}
