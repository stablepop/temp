# temp
// Parent class
class School {
    String schoolName = "Green Valley Public School";
    String[] classes = {"Class 1", "Class 2", "Class 3", "Class 4"};

    void schoolInfo() {
        System.out.println("School Name: " + schoolName);
        System.out.println("Available Classes:");
        for (String c : classes) {
            System.out.println(" - " + c);
        }
    }
}

// Child class
class Teacher extends School {
    void study(String className) {
        System.out.println("Teacher is teaching in: " + className);
    }
}

// Main class to create Student object
public class Main {
    public static void main(String[] args) {
        // Student object (we just use it to call methods)
        Teacher student = new Teacher();

        // Show school information
        student.schoolInfo();

        // Show teacher studying (teaching) in a class
        student.study("Class 2");
        student.study("Class 4");
    }
}
