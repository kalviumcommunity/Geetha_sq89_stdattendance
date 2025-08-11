# School Attendance System
This is a 10-part code-along project to build a console-based school attendance system in Java.

## Session 1: Introduction and Orientation
- Verified Java and Git setup.
Verify Java JDK: java -version, javac -version.

Verify Git: git --version.
Ensure GitHub accounts are ready.

- Initialized Git repository for the project.
: mkdir AttendanceSystem, cd AttendanceSystem, git init. Main.java 

Create src/com/school (mkdir -p src/com/school or manual folder creation).


- Created basic project structure with `Main.java`.
 Create src/com/school/Main.java.

- Compiled and run the initial "Welcome" program.
### How to Run
1. Navigate to the project root directory (`AttendanceSystem`).
2. Compile: `javac src/com/school/Main.java`
3. Run: `java -cp src com.school.Main` 

- Pushed initial setup to a `part-01` branch on GitHub and created a PR.
git checkout -b part-01
git add .
git commit -m "feat: Initial project setup (Part 1)"
git remote add origin <your-repo-url.git>
git push -u origin part-01



 AttendanceSystem/
├── .git/
├── src/
│   └── com/
│       └── school/
│           └── Main.java
└── README.md





 AttendanceSystem/
├── .git/
├── src/
│   └── com/
│       └── school/
│           ├── Main.java
│           ├── Student.java   // New
│           └── Course.java    // New
└── README.md

git add .
git commit -m "feat: Define Student and Course classes with array usage (Part 2)"
git push -u origin part-02
Create PR on GitHub.

From project root: javac src/com/school/Student.java src/com/school/Course.java src/com/school/Main.java (or javac src/com/school/*.java).
Run: java -cp src com.school.Main
