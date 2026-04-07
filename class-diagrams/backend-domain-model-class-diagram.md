## Backend Domain Model Class Diagram
```mermaid
  classDiagram
  direction LR

  class Term {
    +id
    +name
    +start_date
    +end_date
  }

  class Course {
    +id
    +term_id
    +name
    +active
  }

  class Classes {
    +id
    +course_id
    +room_id
    +start_time
    +end_time
  }

  class Room {
    +id
    +name
    +camera_connection
  }

  class User {
    +id
    +first_name
    +last_name
    +role
    +active
  }

  class StudentCourse {
    +id
    +student_id
    +course_id
    +status
  }

  class TeacherScheduledClass {
    +id
    +teacher_id
    +class_id
    +role
  }

  class AttendanceSession {
    +id
    +class_id
    +teacher_id
    +room_id
    +start_time
    +end_time
  }

  class AttendanceRecord {
    +id
    +session_id
    +student_id
    +status
    +face_recognized
  }

  class RecognitionHistory {
    +id
    +attendance_session_id
    +user_id
    +confidence
    +recognized
  }

  Course "*" --> "1" Term : term_id
  Classes "*" --> "1" Course : course_id
  Classes "*" --> "1" Room : room_id
  StudentCourse "*" --> "1" User : student_id
  StudentCourse "*" --> "1" Course : course_id
  TeacherScheduledClass "*" --> "1" User : teacher_id
  TeacherScheduledClass "*" --> "1" Classes : class_id
  AttendanceSession "*" --> "1" Classes : class_id
  AttendanceSession "*" --> "1" User : teacher_id
  AttendanceSession "*" --> "1" Room : room_id
  AttendanceSession "1" --> "*" AttendanceRecord : records
  AttendanceSession "1" --> "*" RecognitionHistory : recognition
  AttendanceRecord "*" --> "1" User : student_id
  RecognitionHistory "*" --> "0..1" User : user_id
```