# Hospital Management System (C Language)

A simple yet effective **Hospital Management System** built with C, designed to manage patient and doctor information efficiently.

## 📋 Features

### Patient Management
- ✅ Add new patients with name, age, and gender
- ✅ View all registered patients
- ✅ Store patient records in `patients.txt` file

### Doctor Management
- ✅ Add doctors with ID, name, specialization, contact, and availability
- ✅ View all registered doctors
- ✅ Store doctor records in `doctors.txt` file

### User-Friendly Menu
- ✅ Interactive command-line interface
- ✅ Easy navigation between different operations
- ✅ Graceful exit option

## 🛠️ Technology Stack

- **Language:** C
- **Data Storage:** Text files (patients.txt, doctors.txt)
- **Platform:** Windows/Linux/Mac (Cross-platform compatible)

## 📂 Project Structure

```
Hospital-managment-system/
├── project.c              # Main C source code
├── project.exe            # Compiled executable (Windows)
├── a.exe                  # Alternative compiled executable
├── patients.txt           # Patient records storage
├── doctors.txt            # Doctor records storage
└── README.md              # This file
```

## 🚀 Getting Started

### Prerequisites
- C compiler (GCC, Clang, or MSVC)
- Basic knowledge of C programming

### Compilation

**On Linux/Mac:**
```bash
gcc -o project project.c
./project
```

**On Windows (using GCC):**
```bash
gcc -o project.exe project.c
project.exe
```

**Or directly run the pre-compiled executable:**
```bash
./project.exe
```

## 📖 Usage

After running the program, you'll see an interactive menu:

```
Hospital Management System
1. Add Patient
2. View Patients
3. Add Doctor
4. View Doctors
5. Exit
Enter your choice:
```

### Example Workflow

1. **Add a Patient:**
   - Select option 1
   - Enter name, age, and gender
   - Data is automatically saved to `patients.txt`

2. **View Patients:**
   - Select option 2
   - All registered patients are displayed

3. **Add a Doctor:**
   - Select option 3
   - Enter doctor ID, name, specialization, contact, and availability
   - Data is saved to `doctors.txt`

4. **View Doctors:**
   - Select option 4
   - All registered doctors are displayed

## 💾 Data Storage

### Patient Data Format (patients.txt)
```
Name: [Patient Name], Age: [Age], Gender: [Gender]
```

### Doctor Data Format (doctors.txt)
```
ID: [ID], Name: [Name], Specialization: [Specialization], Contact: [Contact], Availability: [Availability]
```

## 🔧 Code Structure

### Data Structures

```c
struct patient {
    char name[100];
    int age;
    char gender[10];
};

struct doctor {
    int id;
    char name[50];
    char specialization[50];
    char contact[15];
    char availability[20];
};
```

### Key Functions

- `addpatient()` - Add new patient records
- `viewPatients()` - Display all patients
- `addDoctor()` - Add new doctor records
- `viewDoctors()` - Display all doctors
- `main()` - Main menu and program flow

## 📝 Code Highlights

### Patient Addition (Lines 20-59)
The `addpatient()` function:
- Collects patient information (name, age, gender)
- Validates gender input (male/female)
- Appends records to `patients.txt` file
- Displays success message

### Patient Viewing (Lines 62-82)
The `viewPatients()` function:
- Opens and reads `patients.txt`
- Displays all stored patient records
- Handles file not found scenarios

### Doctor Addition (Lines 85-119)
The `addDoctor()` function:
- Collects doctor information
- Stores specialization and availability details
- Appends records to `doctors.txt` file

### Main Menu (Lines 146-179)
The `main()` function:
- Infinite loop for continuous operation
- Switch-case for menu selection
- Options: Add/View Patients, Add/View Doctors, Exit

## 🔍 Code Explanation

```c
// Opening file in append mode (adds without overwriting)
file = fopen("patients.txt", "a");

// Writing to file
fprintf(file, "Name: %s, Age: %d, Gender: %s\n", p1.name, p1.age, p1.gender);

// Reading from file line by line
while (fgets(line, sizeof(line), file) != NULL) {
    printf("%s", line);
}
```

## 🎯 Program Flow

```
Start
  ↓
Display Menu
  ↓
User Choice
  ├→ 1: Add Patient → Save to patients.txt → Menu
  ├→ 2: View Patients → Read patients.txt → Menu
  ├→ 3: Add Doctor → Save to doctors.txt → Menu
  ├→ 4: View Doctors → Read doctors.txt → Menu
  └→ 5: Exit → End Program
```

## 📝 Future Enhancements

- [ ] Database integration (SQLite, MySQL)
- [ ] Search functionality for patients and doctors
- [ ] Appointment scheduling
- [ ] Edit and delete patient/doctor records
- [ ] Billing system
- [ ] Doctor assignment to patients
- [ ] Advanced data validation
- [ ] GUI interface (using GTK or Qt)
- [ ] User authentication
- [ ] Report generation

## ⚠️ Known Limitations

- Simple file-based storage (not suitable for large-scale systems)
- Limited input validation
- No encryption for data security
- Single-threaded operation
- No concurrent access handling
- Buffer overflow risks with fixed-size arrays

## 🐛 Potential Improvements

1. **Input Validation:** Add checks for empty inputs and valid age ranges
2. **Error Handling:** Better file operation error handling
3. **Data Structure:** Use dynamic memory allocation instead of fixed arrays
4. **Concurrency:** Handle multiple users accessing files simultaneously
5. **Security:** Add password protection for data access

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements!

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

**Sikandar Ali**  
GitHub: [@sikandarali64](https://github.com/sikandarali64)

## 📧 Contact

For questions or suggestions, feel free to reach out!

---

**Last Updated:** June 2026  
**Status:** Active Development  
**Repository:** https://github.com/sikandarali64/Hospital-managment-system
