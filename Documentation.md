# PLAN OF APPROACH

* # Introduction

* # Problem statement

* # Objectives

* # Scope

* # Approach
## User Requirements
## Must Have
### Frontend R1: Course entry integration - Add a "Generate Quiz" button on the Moodle course page (link to React frontend page).
### Backend R2: Course entry integration - The external link must carry CourseID and User role/token. Backend validates and returns user permission and role for the course.

### Frontend R3: File upload and parsing - Teacher side: provide file upload component, support PPTX files. Show upload progress.
### Backend R4: File upload and parsing - Receive and save PPT file, return file_id.
### Backend R5: File upload and parsing - Use python-pptx to extract text from PPT.
### Backend R6: File upload and parsing - Use OCR to recognize text in PPT images and merge into extracted results.

### Backend R7: Question auto-generation - Backend calls GPT API, generate 10 questions JSON by default from extracted text.
### Frontend R8: Question auto-generation - Teacher UI allows setting question type ratio (single choice, multiple choice, true/false, fill-in). Send as parameter to backend.
### Backend R9: Question auto-generation - Adjust GPT prompt according to question type ratio, make sure distribution is correct.

### Frontend R10: Teacher editing & publishing - Show draft quiz list (card view), support preview.
### Frontend R11: Teacher editing & publishing - Teacher can edit question text, options, answers, and explanations.
### Frontend R12: Teacher editing & publishing - Teacher can add/delete questions and reorder them.
### Frontend R13: Teacher editing & publishing - Teacher can set option: show answers immediately after submission, or release later.
### Backend R14: Teacher editing & publishing - Save draft quiz (question JSON + metadata).
### Backend R15: Teacher editing & publishing - Support publishing a draft quiz as final, lock question version.

### Frontend R16: Student answering - Student UI shows questions, support single choice, multiple choice, true/false, fill-in.
### Frontend R17: Student answering - Student can modify answers before submitting. Submit button required.
### Backend R18: Student answering - Receive and save student answers, auto grade.
### Frontend R19: Student answering - After submission, show score and mistakes (if teacher allows immediate answers).
### Frontend R20: Student answering - If teacher delayed answers, student can see answers after refresh when released.

### Backend R21: Statistics - Save student scores and per-question results.
### Backend R22: Statistics - Aggregate class score distribution and question error rate.
### Frontend R23: Statistics - Teacher UI shows charts: class distribution and question error ranking.
### Backend R24: Statistics - Support group/class-based statistics.
### Frontend R25: Statistics - Teacher UI allows selecting group to view comparison.

### Frontend R26: Multi-language - All UI text supports English (default for MVP).
### Frontend R27: Multi-language - Prepare interface for language switch (future Dutch support).

### Should Have
### Frontend R28: Code and formula support - Teacher and student side both support code highlight.
### Frontend R29: Code and formula support - Support LaTeX formula rendering (MathJax).

### Backend R30: Question bank - Save published questions into question bank table, can be reused.
### Frontend R31: Question bank - Teacher can import questions from question bank when editing quiz.

### Frontend R32: Statistics visualization - Show error rate in bar chart.
### Frontend R33: Statistics visualization - Show score distribution in pie chart or bar chart.
### Frontend R34: Statistics visualization - Question detail view shows option distribution and average answering time.

### Frontend R35: Student experience - Support student to mark “review later” on questions.
### Frontend R36: Student experience - Support saving answer progress without submission.

### Could Have
### Backend R37: Advanced question types - Support short answer questions (store answers, no auto grading yet).
### Frontend R38: Advanced question types - Teacher can create short answer questions, student can submit text answers.
### Backend R39: Advanced question types - Support code questions (store code text, not executed).

### Backend R40: Export - Support export scores and statistics as CSV/Excel.
### Frontend R41: Export - Teacher UI provides export button.

### Backend R42: Generation strategy - Support per-section or per-slide question generation.
### Frontend R43: Generation strategy - Teacher UI allows setting question number and difficulty.

### Frontend R44: Multi-language - Add Dutch UI translation, support English/Dutch switch.

### Backend R45: Question bank extension - Support cross-course question bank (by department or university-wide).

* # Deliverables

* # Timeline

* # Risks and Mitigation

