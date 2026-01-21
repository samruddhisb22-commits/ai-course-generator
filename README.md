# AI Course Generator using Prompt Engineering

This project is a prompt-engineered AI system designed to automatically generate structured, age-appropriate educational courses for students across multiple grade bands (Grades 1–10). It demonstrates a modular prompt pipeline that converts course metadata into production-ready JSON learning content.

---

## 📌 Project Overview

The AI Course Generator uses a two-stage prompt architecture:

1. **Course Description Prompt**  
   Generates structured course planning metadata such as learning structure, duration, skill type, and syllabus breakdown.

2. **Master Course Generation Prompt**  
   Converts the structured metadata into fully formatted raw JSON educational content containing learning modules and interactive learning units.

This pipeline ensures consistency, scalability, and pedagogical alignment across different grade groups and learning domains.

---

## ⚙️ System Workflow

User Input (Course Name, Grade Band, Age Group)
        ↓
Course Description Prompt
        ↓
Structured Course Metadata
        ↓
Master Course Prompt
        ↓
Final AI Generated Course Content (JSON)


---

## 📂 Folder Structure

ai-course-generator/
│
├── prompts/
│ ├── course_description_prompt.txt
│ └── master_course_prompt.txt
│
├── outputs/
│ ├── grade_1_4/
│ ├── grade_5_7/
│ └── grade_8_10/
│
├── docs/
│ └── project_overview.md
│
└── README.md


---

## 📁 Folder Explanation

### prompts/
Contains reusable prompt templates used to generate course metadata and structured educational content.

### outputs/
Contains sample AI-generated course outputs categorized by grade band and subject domain. Each folder includes:

- `course_description.json` — Generated course planning metadata  
- `generated_course_content.json` — Final structured course content  

### docs/
Contains project documentation and workflow explanation.

---

## 📊 Sample Generated Courses

This repository includes sample AI-generated courses for the following grade bands:

- **Grade 1–4** — Digital Literacy (Digital Explorers)  
- **Grade 5–7** — Financial Literacy (Money Sense)  
- **Grade 8–10** — Applied AI & Prompt Engineering (AI Explorers)  

Each example demonstrates curriculum structuring, pedagogical design, and interactive learning unit generation.

---

## 🧠 Key Features

- Modular prompt engineering pipeline  
- Dynamic multi-grade course generation  
- Structured JSON-based educational content  
- Curriculum-aligned learning progression  
- Interactive learning unit design (MCQs, matching, fact validation, concept blocks)  
- Pedagogical scaffolding (basic → intermediate → application level)

---

## 🛠 Skills & Technologies Used

- Prompt Engineering  
- Generative AI Content Design  
- JSON Data Structuring  
- Educational Curriculum Logic  
- Instructional Design Principles  
- EdTech Content Automation  

---

## 🎯 Use Cases

This system can be applied in:

- EdTech platforms  
- Curriculum automation tools  
- AI-powered learning platforms  
- Educational content pipelines  
- Skill development course generation  

---

## 👩‍💻 Author

**Samruddhi Bhilare**  
Computer Engineering Student | Prompt Engineering Intern  
Focused on AI-driven educational systems and scalable content automation.

---

## 📎 Note

This project demonstrates prompt engineering architecture and content generation logic. Outputs are sample educational structures generated for portfolio and learning purposes.
