# 🗳️ High School Student Voting System

A secure and user-friendly web application designed to facilitate **student elections in high schools**. The system ensures fairness, ease of use, and proper authentication through student ID verification.  

---

## 🚀 Features

1. **Student Authentication**  
   - Students log in using their **student ID number**, which is validated against an `SQLite3` database.  
   - Prevents unauthorized access.  

2. **Voting for Positions**  
   - Students are presented with a **list of available voting positions**.  
   - The interface uses a **progress bar** (instead of a dropdown list) to display positions, making the process clear and engaging.  

3. **Candidate Selection**  
   - When a student selects a position, the **candidates for that position** are dynamically fetched from the `SQLite3` database.  
   - Each candidate is displayed with their **name and profile picture (400x400 px, centered)** for easy identification.  

4. **Sequential Voting Flow**  
   - After completing the vote for one position, the system automatically moves the student to the **next position** until all votes are cast.  

5. **One Vote per Student**  
   - Each student is allowed to vote **only once**.  
   - The system records voting activity in the database to prevent duplicate submissions.  

6. **Personalized Voting Screen**  
   - Displays the **student’s name and student ID** at the top of the voting screen, confirming the logged-in voter.  

7. **Admin Management Panel**  
   - Admins can:  
     - **Add candidates** with names, positions, and profile pictures.  
     - Manage student records (import/export student IDs).  
     - View results in real time.  

---

## 🛠️ Tech Stack

- **Backend:** Python (Flask/Django) or Node.js (Express)  
- **Database:** SQLite3  
- **Frontend:** HTML, CSS, JavaScript (with Bootstrap/React optional)  
- **Authentication:** Student ID validation against database  

---

## 📂 Project Structure (Example with Flask)

```
student-voting-app/
│── app.py                 # Main application file
│── models.py              # Database models
│── static/                # CSS, JS, and images
│   ├── css/
│   ├── js/
│   └── uploads/           # Candidate pictures (400x400px)
│── templates/             # HTML templates
│   ├── login.html
│   ├── vote.html
│   ├── results.html
│   └── admin.html
│── database/
│   └── voting_system.db   # SQLite3 database
│── README.md              # Project documentation
│── requirements.txt       # Dependencies
```

---

## ⚙️ Database Schema

### Students Table
| Column       | Type    | Description                |
|--------------|---------|----------------------------|
| id           | INTEGER | Primary Key (auto-increment) |
| student_id   | TEXT    | Unique student ID          |
| name         | TEXT    | Student full name          |
| has_voted    | BOOLEAN | Track if student has voted |

### Positions Table
| Column       | Type    | Description          |
|--------------|---------|----------------------|
| id           | INTEGER | Primary Key          |
| position     | TEXT    | e.g., "School President" |

### Candidates Table
| Column       | Type    | Description               |
|--------------|---------|---------------------------|
| id           | INTEGER | Primary Key               |
| name         | TEXT    | Candidate’s full name     |
| position_id  | INTEGER | Foreign key (Positions)   |
| photo        | TEXT    | Path to candidate picture |

### Votes Table
| Column       | Type    | Description               |
|--------------|---------|---------------------------|
| id           | INTEGER | Primary Key               |
| student_id   | TEXT    | Foreign key (Students)    |
| candidate_id | INTEGER | Foreign key (Candidates)  |

---

## ▶️ Installation & Setup

1. **Clone Repository**  
   ```bash
   git clone https://github.com/yourusername/student-voting-app.git
   cd student-voting-app
   ```

2. **Install Dependencies**  
   ```bash
   pip install -r requirements.txt
   ```

3. **Initialize Database**  
   ```bash
   python app.py init_db
   ```

4. **Run the Application**  
   ```bash
   python app.py
   ```
   Visit `http://127.0.0.1:5000/` in your browser.

---

## 🖼️ Candidate Picture Guidelines

- Size: **400x400 pixels**  
- Format: `.jpg` or `.png`  
- Centered display in the voting screen  

---

## 🔒 Security Features

- Each student can only vote **once**.  
- Votes are securely stored in `SQLite3`.  
- Admin access protected with authentication.  

---

## 📊 Future Enhancements

- Export results to CSV/PDF.  
- Add mobile-friendly UI.  
- Support biometric login (optional for future).  
- Implement role-based access control.  

---

## 👨‍💻 Author

Developed by **Kwame Adobaw Junior** – Fullstack Developer  
