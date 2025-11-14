#include <iostream>
#include <vector>
#include <string>
#include <iomanip>  // for std::setprecision

using namespace std;

struct Course {
    string name;
    double credit;
    char grade;
    double gradePoint;
};

// Function to map grade letter to grade point
double getGradePoint(char grade) {
    switch (toupper(grade)) {
        case 'A': return 4.0;
        case 'B': return 3.0;
        case 'C': return 2.0;
        case 'D': return 1.0;
        case 'F': return 0.0;
        default: return -1.0; // invalid grade
    }
}

int main() {
    cout << "Welcome to CGPA Calculator\n";

    int numCourses;
    cout << "Enter the number of courses: ";
    cin >> numCourses;

    vector<Course> courses;
    double totalCredits = 0, totalGradePoints = 0;

    for (int i = 0; i < numCourses; ++i) {
        Course c;
        cout << "\nCourse " << i + 1 << ":\n";

        cout << "Course name: ";
        cin.ignore(); // clear input buffer
        getline(cin, c.name);

        cout << "Credit hours: ";
        cin >> c.credit;

        cout << "Grade (A-F): ";
        cin >> c.grade;

        c.gradePoint = getGradePoint(c.grade);

        if (c.gradePoint == -1.0) {
            cout << "Invalid grade entered! Please use A, B, C, D, or F.\n";
            return 0;
        }

        totalCredits += c.credit;
        totalGradePoints += c.gradePoint * c.credit;

        courses.push_back(c);
    }

    if (totalCredits == 0) {
        cout << "No credits entered.\n";
        return 0;
    }

    double cgpa = totalGradePoints / totalCredits;

    cout << "\n--- Individual Course Details ---\n";
    for (const auto &c : courses) {
        cout << "Course: " << c.name
             << ", Credit: " << c.credit
             << ", Grade: " << c.grade
             << ", Grade Point: " << c.gradePoint << endl;
    }

    cout << fixed << setprecision(2);
    cout << "\nTotal Credits: " << totalCredits;
    cout << "\nTotal Grade Points: " << totalGradePoints;
    cout << "\nCGPA: " << cgpa << endl;

    return 0;
}
