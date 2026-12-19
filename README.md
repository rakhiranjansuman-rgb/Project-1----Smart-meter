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

#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    float voltage, current;
    float power, energy;
    float hours, bill;
    float rate = 6.0;

    cout << "================================\n";
    cout << "     SMART ENERGY METER\n";
    cout << "================================\n";

    cout << "Enter Voltage (V): ";
    cin >> voltage;

    cout << "Enter Current (A): ";
    cin >> current;

    cout << "Enter Usage Time (Hours): ";
    cin >> hours;

    // Calculate electrical power
    power = voltage * current;

    // Calculate energy in kWh
    energy = (power * hours) / 1000;

    // Calculate electricity bill
    bill = energy * rate;

    cout << fixed << setprecision(2);

    cout << "\n===== METER READING =====\n";
    cout << "Voltage: " << voltage << " V\n";
    cout << "Current: " << current << " A\n";
    cout << "Power: " << power << " W\n";
    cout << "Energy: " << energy << " kWh\n";
    cout << "Rate: Rs. " << rate << " per unit\n";
    cout << "Total Bill: Rs. " << bill << "\n";

    cout << "=========================\n";

    return 0;
}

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
  
#include <iostream>
#include <vector>
#include <cmath>
#include <iomanip>
#include <algorithm>

using namespace std;

class SmartEnergyMeter {

private:
    vector<double> readings;
    double rate = 6.50;

public:

    // 1. Enter electricity readings
    void enterReadings() {

        int n;

        cout << "\nEnter number of days (5-30): ";
        cin >> n;

        if (n < 5 || n > 30) {
            cout << "Invalid number of days!\n";
            return;
        }

        readings.clear();

        for (int i = 0; i < n; i++) {

            double unit;

            cout << "Enter units for Day "
                 << i + 1 << ": ";

            cin >> unit;

            if (cin.fail() || unit < 0) {
                cout << "Invalid input!\n";
                cin.clear();
                cin.ignore(10000, '\n');
                i--;
                continue;
            }

            readings.push_back(unit);
        }

        cout << "\nReadings stored successfully!\n";
    }

    // 2. Calculate total energy
    double calculateTotal() {

        double total = 0;

        for (double x : readings) {
            total += x;
        }

        return total;
    }

    // 3. Calculate electricity bill
    void calculateBill() {

        if (readings.empty()) {
            cout << "\nEnter readings first!\n";
            return;
        }

        double total = calculateTotal();
        double bill = total * rate;

        cout << "\n===== ELECTRICITY BILL =====\n";

        cout << "Total Units: "
             << total << " kWh\n";

        cout << "Rate per Unit: Rs. "
             << rate << "\n";

        cout << "Total Bill: Rs. "
             << bill << "\n";
    }

    // 4. AI prediction using Linear Regression
    void predictEnergy() {

        int n = readings.size();

        if (n < 2) {
            cout << "\nAt least 2 readings required!\n";
            return;
        }

        double sx = 0, sy = 0;
        double sxy = 0, sx2 = 0;

        for (int i = 0; i < n; i++) {

            double x = i + 1;
            double y = readings[i];

            sx += x;
            sy += y;
            sxy += x * y;
            sx2 += x * x;
        }

        double denominator =
            n * sx2 - sx * sx;

        if (denominator == 0) {
            cout << "Prediction not possible!\n";
            return;
        }

        double slope =
            (n * sxy - sx * sy) / denominator;

        double intercept =
            (sy - slope * sx) / n;

        double prediction =
            intercept + slope * (n + 1);

        prediction = max(0.0, prediction);

        cout << "\n===== AI ENERGY PREDICTION =====\n";

        cout << fixed << setprecision(2);

        cout << "Predicted next-day usage: "
             << prediction << " kWh\n";

        cout << "Estimated next-day cost: Rs. "
             << prediction * rate << "\n";
    }

    // 5. Abnormal consumption detection
    void detectAbnormalUsage() {

        int n = readings.size();

        if (n < 2) {
            cout << "\nEnter at least 2 readings!\n";
            return;
        }

        double mean = calculateTotal() / n;

        double variance = 0;

        for (double x : readings) {
            variance += pow(x - mean, 2);
        }

        variance /= n;

        double sd = sqrt(variance);

        double threshold = mean + 2 * sd;

        cout << "\n===== ABNORMAL USAGE DETECTION =====\n";

        cout << "Average Usage: "
             << mean << " kWh\n";

        cout << "Detection Threshold: "
             << threshold << " kWh\n";

        bool abnormal = false;

        for (int i = 0; i < n; i++) {

            if (readings[i] > threshold) {

                cout << "ALERT! High consumption on Day "
                     << i + 1 << ": "
                     << readings[i] << " kWh\n";

                abnormal = true;
            }
        }

        if (!abnormal) {
            cout << "No abnormal usage detected.\n";
        }
    }

    // 6. Energy saving suggestions
    void energySuggestions() {

        if (readings.empty()) {
            cout << "\nEnter readings first!\n";
            return;
        }

        double average =
            calculateTotal() / readings.size();

        cout << "\n===== ENERGY SAVING SUGGESTIONS =====\n";

        if (average > 10) {

            cout << "1. Reduce unnecessary electricity usage.\n";
            cout << "2. Switch off unused appliances.\n";
            cout << "3. Use energy-efficient LED lights.\n";

        } else {

            cout << "1. Continue monitoring electricity usage.\n";
            cout << "2. Switch off unused appliances.\n";
            cout << "3. Maintain energy-efficient habits.\n";
        }
    }

    // 7. Display complete report
    void displayReport() {

        if (readings.empty()) {
            cout << "\nEnter readings first!\n";
            return;
        }

        cout << "\n===== ENERGY CONSUMPTION REPORT =====\n";

        for (int i = 0; i < readings.size(); i++) {

            cout << "Day " << i + 1
                 << " : " << readings[i]
                 << " kWh\n";
        }

        cout << "----------------------------------\n";

        cout << "Total Energy: "
             << calculateTotal() << " kWh\n";

        cout << "Average Energy: "
             << calculateTotal() / readings.size()
             << " kWh\n";

        cout << "Estimated Bill: Rs. "
             << calculateTotal() * rate << "\n";
    }
};

// MAIN FUNCTION
int main() {

    SmartEnergyMeter meter;

    int choice;

    do {

        cout << "\n====================================\n";
        cout << "     AI BASED SMART ENERGY METER\n";
        cout << "====================================\n";

        cout << "1. Enter Electricity Readings\n";
        cout << "2. Calculate Electricity Bill\n";
        cout << "3. AI Energy Prediction\n";
        cout << "4. Detect Abnormal Consumption\n";
        cout << "5. Energy Saving Suggestions\n";
        cout << "6. Display Energy Report\n";
        cout << "7. Exit\n";

        cout << "\nEnter Your Choice: ";

        if (!(cin >> choice)) {
            cout << "Invalid input! Enter a number.\n";
            cin.clear();
            cin.ignore(10000, '\n');
            continue;
        }

        switch (choice) {

            case 1:
                meter.enterReadings();
                break;

            case 2:
                meter.calculateBill();
                break;

            case 3:
                meter.predictEnergy();
                break;

            case 4:
                meter.detectAbnormalUsage();
                break;

            case 5:
                meter.energySuggestions();
                break;

            case 6:
                meter.displayReport();
                break;

            case 7:
                cout << "\nThank you!\n";
                break;

            default:
                cout << "\nInvalid choice!\n";
        }

    } while (choice != 7);

    return 0;
}

#include <iostream>
using namespace std;

int main() {
    float voltage, current, power;
    float energy, bill;

    cout << "AI Based Smart Energy Meter" << endl;

    cout << "Enter Voltage: ";
    cin >> voltage;

    cout << "Enter Current: ";
    cin >> current;

    power = voltage * current;

    cout << "Power = " << power << " Watts" << endl;

    cout << "Enter Energy in kWh: ";
    cin >> energy;

    bill = energy * 6.50;

    cout << "Energy Consumption = "
         << energy << " kWh" << endl;

    cout << "Electricity Bill = Rs. "
         << bill << endl;

    if (power > 1000) {
        cout << "Warning: High Power Usage!";
    }

    return 0;
}

#include <PZEM004Tv30.h>
#include <SoftwareSerial.h>
#include <LiquidCrystal_I2C.h>

// PZEM sensor connections
SoftwareSerial pzemSerial(10, 11);
PZEM004Tv30 pzem(pzemSerial);

// LCD address
LiquidCrystal_I2C lcd(0x27, 16, 2);

// Electricity rate per unit
float rate = 6.50;

void setup()
{
  Serial.begin(9600);

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("SMART ENERGY");
  lcd.setCursor(0, 1);
  lcd.print("METER PROJECT");

  delay(2000);
  lcd.clear();
}

void loop()
{
  float voltage = pzem.voltage();
  float current = pzem.current();
  float power = pzem.power();
  float energy = pzem.energy();

  // Check sensor readings
  if (isnan(voltage) || isnan(current) ||
      isnan(power) || isnan(energy))
  {
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Sensor Error");
    Serial.println("Unable to read sensor");
    delay(2000);
    return;
  }

  // Calculate electricity bill
  float bill = energy * rate;

  // Display voltage and current
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("V:");
  lcd.print(voltage, 1);

  lcd.setCursor(9, 0);
  lcd.print("I:");
  lcd.print(current, 2);

  // Display power
  lcd.setCursor(0, 1);
  lcd.print("Power:");
  lcd.print(power, 0);
  lcd.print("W");

  delay(2500);

  // Display energy
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Unit:");
  lcd.print(energy, 3);
  lcd.print("kWh");

  // Display bill
  lcd.setCursor(0, 1);
  lcd.print("Bill:Rs ");
  lcd.print(bill, 2);

  // Serial monitor output
  Serial.println("SMART ENERGY METER");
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

  Serial.print("Electricity Bill: Rs ");
  Serial.println(bill);

#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <PZEM004Tv30.h>
#include <SoftwareSerial.h>

// LCD address and dimensions
LiquidCrystal_I2C lcd(0x27, 16, 2);

// PZEM communication pins
SoftwareSerial pzemSerial(10, 11);
PZEM004Tv30 pzem(pzemSerial);

void setup() {
  Serial.begin(9600);

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("SMART ENERGY");
  lcd.setCursor(0, 1);
  lcd.print("METER PROJECT");

  delay(2000);
  lcd.clear();
}

void loop() {

  float voltage = pzem.voltage();
  float current = pzem.current();
  float power = pzem.power();
  float energy = pzem.energy();
  float frequency = pzem.frequency();
  float pf = pzem.pf();

  if (isnan(voltage) || isnan(current)) {
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Sensor Error");
    Serial.println("PZEM connection error");
    delay(2000);
    return;
  }

  // Display voltage and current
  lcd.setCursor(0, 0);
  lcd.print("V:");
  lcd.print(voltage, 1);
  lcd.print(" I:");
  lcd.print(current, 2);
  lcd.print(" ");

  // Display power
  lcd.setCursor(0, 1);
  lcd.print("Power:");
  lcd.print(power, 1);
  lcd.print("W ");

  // Serial monitor output
  Serial.println("SMART ENERGY METER");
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

  Serial.println("------------------");

  delay(2000);
}

  Serial.println("-------------------");

  delay(2500);
}
