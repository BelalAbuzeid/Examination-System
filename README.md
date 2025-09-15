# 📝 Examination System  

This project was developed as part of my training at **ITI**, focusing on **Advanced SQL concepts** and applying them to build a real-world style system. The goal was to design and implement a **complete Examination System** that organizes and manages the entire exam lifecycle — from exam creation to student results.  

---

## 🔹 Project Overview  
The Examination System supports:  
- Exam creation by instructors  
- Automatic & manual question assignment  
- Student enrollment (normal & corrective exams)  
- Answer submission & scoring  
- Final results and percentages  

---

## 🔹 Key Features  
- **ERD & Schema Design** → Organized into three schemas: *Academic, Exam, Question*  
- **Database Implementation** → Tables created with bulk insert from CSV  
- **Advanced SQL Objects**:  
  - Stored Procedures for full exam workflow  
  - Triggers for corrective exam validation  
  - Views for simplified queries and reports  

---

## 🔹 Main Stored Procedures  
- `sp_CreateExam` → Create exams with full validation  
- `sp_AddExamQuestions` → Add questions manually or randomly  
- `sp_EnrollStudentsToExam` → Enroll students (normal & corrective exams)  
- `sp_AssignQuestionsToStudent` → Assign personalized questions to each student  
- `sp_SaveStudentAnswers` → Save answers & calculate scores  
- `sp_CalculateFinalResult` → Generate final results & percentages  
- `sp_ShowStudentExam` → Display exam questions with choices  

---

## 🔹 Extra Features  
- Validation at every step to ensure **data integrity**  
- Corrective Exam logic handled via **stored procedures & triggers** (`trg_Exam_Corrective_Check`)  
- Pre-built **Views** for easier querying:  
  - `vw_question_choice_answer`  
  - `vw_student_course`  
  - `vw_stud_crs_result`  


## 📂 Explore  
You can check out the full implementation, SQL scripts, and project details in this repository.  
