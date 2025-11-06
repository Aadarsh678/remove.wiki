student-crud/
 └── src/
     └── com/example/student/
         ├── model/
         │    └── Student.java
         ├── dao/
         │    ├── StudentDao.java
         │    └── StudentDaoImpl.java
         ├── service/
         │    ├── StudentService.java
         │    └── StudentServiceImpl.java
         └── main/
              └── MainApp.java
1️⃣ Student.java (Model Class)
Path: com/example/student/model/Student.java

java
Copy code
package com.example.student.model;

public class Student {
    private int id;
    private String name;
    private int age;
    private String course;

    public Student(int id, String name, int age, String course) {
        this.id = id;
        this.name = name;
        this.age = age;
        this.course = course;
    }

    // Getters & Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }

    public String getCourse() { return course; }
    public void setCourse(String course) { this.course = course; }

    @Override
    public String toString() {
        return "Student{" +
               "id=" + id +
               ", name='" + name + '\'' +
               ", age=" + age +
               ", course='" + course + '\'' +
               '}';
    }
}
2️⃣ StudentDao.java (Interface)
Path: com/example/student/dao/StudentDao.java

java
Copy code
package com.example.student.dao;

import com.example.student.model.Student;
import java.util.List;

public interface StudentDao {
    void addStudent(Student student);
    Student getStudentById(int id);
    List<Student> getAllStudents();
    void updateStudent(Student student);
    void deleteStudent(int id);
}
3️⃣ StudentDaoImpl.java (Implementation)
Path: com/example/student/dao/StudentDaoImpl.java

java
Copy code
package com.example.student.dao;

import com.example.student.model.Student;
import java.util.ArrayList;
import java.util.List;

public class StudentDaoImpl implements StudentDao {
    private List<Student> students = new ArrayList<>();

    @Override
    public void addStudent(Student student) {
        students.add(student);
    }

    @Override
    public Student getStudentById(int id) {
        return students.stream()
                       .filter(s -> s.getId() == id)
                       .findFirst()
                       .orElse(null);
    }

    @Override
    public List<Student> getAllStudents() {
        return students;
    }

    @Override
    public void updateStudent(Student student) {
        for (int i = 0; i < students.size(); i++) {
            if (students.get(i).getId() == student.getId()) {
                students.set(i, student);
                return;
            }
        }
    }

    @Override
    public void deleteStudent(int id) {
        students.removeIf(s -> s.getId() == id);
    }
}
4️⃣ StudentService.java (Service Interface)
Path: com/example/student/service/StudentService.java

java
Copy code
package com.example.student.service;

import com.example.student.model.Student;
import java.util.List;

public interface StudentService {
    void createStudent(Student student);
    Student readStudent(int id);
    List<Student> readAllStudents();
    void updateStudent(Student student);
    void deleteStudent(int id);
}
5️⃣ StudentServiceImpl.java (Service Implementation)
Path: com/example/student/service/StudentServiceImpl.java

java
Copy code
package com.example.student.service;

import com.example.student.dao.StudentDao;
import com.example.student.dao.StudentDaoImpl;
import com.example.student.model.Student;
import java.util.List;

public class StudentServiceImpl implements StudentService {
    private StudentDao studentDao = new StudentDaoImpl();

    @Override
    public void createStudent(Student student) {
        studentDao.addStudent(student);
    }

    @Override
    public Student readStudent(int id) {
        return studentDao.getStudentById(id);
    }

    @Override
    public List<Student> readAllStudents() {
        return studentDao.getAllStudents();
    }

    @Override
    public void updateStudent(Student student) {
        studentDao.updateStudent(student);
    }

    @Override
    public void deleteStudent(int id) {
        studentDao.deleteStudent(id);
    }
}
6️⃣ MainApp.java (Main Program)
Path: com/example/student/main/MainApp.java

java
Copy code
package com.example.student.main;

import com.example.student.model.Student;
import com.example.student.service.StudentService;
import com.example.student.service.StudentServiceImpl;

public class MainApp {
    public static void main(String[] args) {
        StudentService service = new StudentServiceImpl();

        // Create Students
        service.createStudent(new Student(1, "Adarsh", 21, "Computer Science"));
        service.createStudent(new Student(2, "Gautam", 22, "Information Tech"));

        // Read All
        System.out.println("All Students:");
        service.readAllStudents().forEach(System.out::println);

        // Update
        Student s1 = service.readStudent(1);
        s1.setCourse("Software Engineering");
        service.updateStudent(s1);

        System.out.println("\nAfter Update:");
        service.readAllStudents().forEach(System.out::println);

        // Delete
        service.deleteStudent(2);

        System.out.println("\nAfter Delete:");
        service.readAllStudents().forEach(System.out::println);
    }
}
✅ Output Example
bash
Copy code
All Students:
Student{id=1, name='Adarsh', age=21, course='Computer Science'}
Student{id=2, name='Gautam', age=22, course='Information Tech'}

After Update:
Student{id=1, name='Adarsh', age=21, course='Software Engineering'}
Student{id=2, name='Gautam', age=22, course='Information Tech'}

After Delete:
Student{id=1, name='Adarsh', age=21, course='Software Engineering'}