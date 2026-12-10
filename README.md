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

#include <iostream>
using namespace std;

int main()
{
    float voltage, current;
    float power, energy, bill;
    float hours, rate = 6.0;

    cout << "SMART METER SYSTEM" << endl;

    cout << "Enter Voltage (V): ";
    cin >> voltage;

    cout << "Enter Current (A): ";
    cin >> current;

    cout << "Enter Usage Hours: ";
    cin >> hours;

    // Calculate power
    power = voltage * current;

    // Calculate energy in kWh
    energy = (power * hours) / 1000;

    // Calculate electricity bill
    bill = energy * rate;

    cout << "\n--- SMART METER READING ---" << endl;

    cout << "Voltage = " << voltage << " V" << endl;
    cout << "Current = " << current << " A" << endl;
    cout << "Power = " << power << " W" << endl;
    cout << "Energy = " << energy << " kWh" << endl;
    cout << "Electricity Bill = Rs. " << bill << endl;

#include <iostream>
#include <vector>
#include <cmath>
#include <iomanip>
#include <string>
using namespace std;

class SmartEnergyMeter {
private:
    vector<double> units;
    double rate;

public:
    SmartEnergyMeter() {
        rate = 6.50;  // Electricity rate per unit
    }

    // Enter daily electricity consumption
    void inputReadings() {
        int n;

        cout << "\nEnter number of days (5 to 30): ";
        cin >> n;

        if (n < 5 || n > 30) {
            cout << "Please enter between 5 and 30 days.\n";
            return;
        }

        units.clear();

        for (int i = 0; i < n; i++) {
            double reading;

            cout << "Enter electricity units for Day "
                 << i + 1 << ": ";
            cin >> reading;

            if (reading < 0) {
                cout << "Invalid reading. Enter again.\n";
                i--;
                continue;
            }

            units.push_back(reading);
        }

        cout << "\nReadings saved successfully!\n";
    }

    // Calculate total electricity consumption
    double totalUnits() {
        double total = 0;

        for (double u : units) {
            total += u;
        }

        return total;
    }

    // Calculate electricity bill
    void calculateBill() {
        if (units.empty()) {
            cout << "\nPlease enter readings first.\n";
            return;
        }

        double total = totalUnits();
        double bill = total * rate;

        cout << "\n------ ELECTRICITY BILL ------\n";
        cout << "Total Units: " << total << " kWh\n";
        cout << "Rate per Unit: Rs. " << rate << "\n";
        cout << "Total Bill: Rs. "
             << bill << "\n";
    }

    // AI-based prediction using Linear Regression
    void predictConsumption() {
        int n = units.size();

        if (n < 2) {
            cout << "\nEnter at least 2 readings.\n";
            return;
        }

        double sumX = 0, sumY = 0;
        double sumXY = 0, sumX2 = 0;

        for (int i = 0; i < n; i++) {
            double x = i + 1;
            double y = units[i];

            sumX += x;
            sumY += y;
            sumXY += x * y;
            sumX2 += x * x;
        }

        double denominator =
            n * sumX2 - sumX * sumX;

        if (denominator == 0) {
            cout << "Prediction not possible.\n";
            return;
        }

        double slope =
            (n * sumXY - sumX * sumY) / denominator;

        double intercept =
            (sumY - slope * sumX) / n;

        double prediction =
            intercept + slope * (n + 1);

        if (prediction < 0)
            prediction = 0;

        cout << "\n------ AI PREDICTION ------\n";

        cout << "Predicted consumption for next day: "
             << fixed << setprecision(2)
             << prediction << " kWh\n";

        cout << "Predicted electricity cost: Rs. "
             << prediction * rate << "\n";
    }

    // Detect abnormal energy consumption
    void detectAnomaly() {
        int n = units.size();

        if (n < 2) {
            cout << "\nEnter at least 2 readings.\n";
            return;
        }

        double sum = 0;

        for (double u : units)
            sum += u;

        double mean = sum / n;

        double variance = 0;

        for (double u : units) {
            variance += (u - mean) * (u - mean);
        }

        variance /= n;

        double standardDeviation = sqrt(variance);

        double threshold = mean + 2 * standardDeviation;

        cout << "\n------ ANOMALY DETECTION ------\n";

        cout << "Average consumption: "
             << mean << " kWh\n";

        cout << "Abnormal usage threshold: "
             << threshold << " kWh\n";

        bool found = false;

        for (int i = 0; i < n; i++) {
            if (units[i] > threshold) {
                cout << "ALERT! High consumption on Day "
                     << i + 1 << ": "
                     << units[i] << " kWh\n";

                found = true;
            }
        }

        if (!found) {
            cout << "No abnormal consumption detected.\n";
        }
    }

    // Display complete energy report
    void displayReport() {
        if (units.empty()) {
            cout << "\nPlease enter readings first.\n";
            return;
        }

        cout << "\n====== ENERGY REPORT ======\n";

        for (int i = 0; i < units.size(); i++) {
            cout << "Day " << i + 1 << ": "
                 << units[i] << " kWh\n";
        }

        cout << "---------------------------\n";
        cout << "Total Consumption: "
             << totalUnits() << " kWh\n";

        cout << "Average Daily Usage: "
             << totalUnits() / units.size()
             << " kWh\n";

        cout << "Estimated Bill: Rs. "
             << totalUnits() * rate << "\n";
    }
};

int main() {
    SmartEnergyMeter meter;
    int choice;

    do {
        cout << "\n================================\n";
        cout << " AI-BASED SMART ENERGY METER\n";
        cout << "================================\n";

        cout << "1. Enter Electricity Readings\n";
        cout << "2. Calculate Electricity Bill\n";
        cout << "3. AI Energy Prediction\n";
        cout << "4. Detect Abnormal Consumption\n";
        cout << "5. Display Energy Report\n";
        cout << "6. Exit\n";

        cout << "\nEnter your choice: ";
        cin >> choice;

        switch (choice) {
            case 1:
                meter.inputReadings();
                break;

            case 2:
                meter.calculateBill();
                break;

            case 3:
                meter.predictConsumption();
                break;

            case 4:
                meter.detectAnomaly();
                break;

            case 5:
                meter.displayReport();
                break;

            case 6:
                cout << "\nThank you for using Smart Energy Meter!\n";
                break;

            default:
                cout << "\nInvalid choice! Try again.\n";
        }

    } while (choice != 6);

    return 0;
}

    return 0;
}
