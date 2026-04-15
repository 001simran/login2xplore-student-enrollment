# Student Enrollment System (JPDB)

A premium, high-performance web application for managing student enrollment records, built using **JsonPowerDB** for real-time data persistence and a modern, responsive UI.

## 🚀 Overview

This project is a complete Student Enrollment Form that integrates with **JsonPowerDB (JPDB)** via its high-performance REST APIs. It allows users to seamlessly save, update, and retrieve student data with zero database configuration on the client side.

### Why JsonPowerDB?
- **Real-time Engine:** Extremely fast data retrieval and storage.
- **Schema-less:** Flexible data modeling without the overhead of traditional SQL.
- **Serverless Integration:** Directly interact with the database from the frontend using the `jpdb-commons.js` library.
- **Multi-mode:** Supports both Relational and Document-oriented data.

## ✨ Key Features

- **Dynamic State Management:** 
  - Automatically detects if a Roll Number already exists in the database.
  - Switches between "Save" and "Update" modes based on record existence.
- **Robust Validation:**
  - Prevents empty submissions with real-time field validation.
  - Primary key (Roll No) validation triggers automated data fetching.
- **Modern UI/UX:**
  - Built with **Glassmorphism** aesthetics.
  - Integrated with **Bootstrap 4.5** and **Font Awesome**.
  - Custom animations and smooth transitions for a premium "app-like" feel.
- **JPDB Operations:**
  - `GET_BY_KEY`: For checking roll number existence.
  - `PUT`: For saving new student records.
  - `UPDATE`: For modified existing records.

## 🖼️ Illustrations

### 1. Student Enrollment Form (Blank)
![Form Blank](screenshots/form_blank.png)

### 2. Existing Record Detection (Update Mode)
![Form Filled](screenshots/form_filled.png)

### 3. Data Persistence Confirmation
![Save Success](screenshots/save_success.png)

### 4. JsonPowerDB Dashboard (Data View)
![Database View](screenshots/database_view.png)

## 🛠️ Technology Stack

- **Frontend:** HTML5, CSS3, JavaScript
- **Libraries:** 
  - [jQuery](https://jquery.com/) (AJAX & DOM Manipulation)
  - [Bootstrap 4.5](https://getbootstrap.com/) (Grid System & Components)
  - [jpdb-commons.js](https://login2explore.com/jpdb/resources/js/0.0.3/jpdb-commons.js) (JPDB Helper Library)
- **Database:** [JsonPowerDB](https://login2explore.com/) (v0.0.3)

## 📖 How to Use

1. **Initialization:** On page load, only the "Roll Number" field is enabled. Complete form reset is handled by the `resetForm()` function.
2. **Checking Existence:** Enter a Roll Number and click away (onBlur).
   - If the student is **New**, fields are unlocked and the **Save** button is enabled.
   - If the student **Exists**, data is fetched automatically, and the **Update** button is enabled.
3. **Data Operations:**
   - Click **Save** to persist a new record.
   - Click **Update** to modify existing records.
   - Click **Reset** at any time to clear the form and start over.

## ⚙️ Configuration

To use your own JPDB instance, update the constants in the script section of `index.html`:

```javascript
const connToken = "YOUR_CONNECTION_TOKEN";
const dbName = "SCHOOL-DB";
const relName = "STUDENT-TABLE";
```

## 📅 Release History

- **v1.0.0 (2026-04-15):** 
  - Initial Release.
  - Implemented Student Enrollment Form with full CRUD capabilities.
  - Integrated JsonPowerDB for high-speed data persistence.
  - Added modern glassmorphic design and responsive layout.

---

*Developed as part of the Login2Explore Project Assignment.*
