# opp-session-5



#include <iostream>
#include <string>
using namespace std;

// Base class
class Room {
protected:
    int room_no;
    string guest;
    int nights;

public:
    Room(int r, string g, int n) {
        room_no = r;
        guest = g;
        nights = n;
    }

    void show() {
        cout << "Room No: " << room_no << endl;
        cout << "Guest: " << guest << endl;
        cout << "Nights: " << nights << endl;
    }

    // Task 1: Function overloading
    double bill(double rate) {
        return nights * rate;
    }

    double bill(double rate, double discount_percent) {
        double total = nights * rate;
        return total - (total * discount_percent / 100);
    }

    double bill(double rate, double discount_percent, double gst_percent) {
        double total = bill(rate, discount_percent);
        return total + (total * gst_percent / 100);
    }

    // Task 2: Virtual function
    virtual double tariff() {
        return 1000;
    }
};

// Standard Room
class StandardRoom : public Room {
    bool breakfast;

public:
    StandardRoom(int r, string g, int n, bool b)
        : Room(r, g, n) {
        breakfast = b;
    }

    double tariff() override {
        return 1500 + (breakfast ? 200 : 0);
    }
};

// Deluxe Room
class DeluxeRoom : public Room {
    double ac_charge;

public:
    DeluxeRoom(int r, string g, int n, double ac)
        : Room(r, g, n) {
        ac_charge = ac;
    }

    double tariff() override {
        return 2500 + ac_charge;
    }
};

// Suite Room
class SuiteRoom : public Room {
    bool has_lounge;

public:
    SuiteRoom(int r, string g, int n, bool lounge)
        : Room(r, g, n) {
        has_lounge = lounge;
    }

    double tariff() override {
        return 4000 + (has_lounge ? 500 : 0);
    }
};

int main() {

    // Task 1
    Room r1(101, "Ashu", 2);

    cout << "----- BILL DETAILS -----" << endl;
    cout << "Normal Bill: " << r1.bill(2000) << endl;
    cout << "Discount Bill: " << r1.bill(2000, 10) << endl;
    cout << "GST Bill: " << r1.bill(2000, 10, 12) << endl;

    // Task 2
    cout << "\n----- INDIVIDUAL TARIFF -----" << endl;

    StandardRoom s1(102, "A", 2, true);
    DeluxeRoom d1(103, "B", 2, 300);
    SuiteRoom su1(104, "C", 2, true);

    cout << "Room: " << r1.tariff() << endl;
    cout << "Standard: " << s1.tariff() << endl;
    cout << "Deluxe: " << d1.tariff() << endl;
    cout << "Suite: " << su1.tariff() << endl;

    // Task 3
    StandardRoom s2(105, "D", 2, false);
    DeluxeRoom d2(106, "E", 2, 500);
    SuiteRoom su2(107, "F", 2, false);

    Room* rooms[6] = {&s1, &s2, &d1, &d2, &su1, &su2};

    double total = 0;

    cout << "\n----- ALL ROOM TARIFFS -----" << endl;

    for (int i = 0; i < 6; i++) {
        double amount = rooms[i]->tariff();
        cout << "Room " << i + 1 << ": Rs. " << amount << endl;
        total += amount;
    }

    cout << "Total Daily Income: Rs. " << total << endl;

    return 0;
}
