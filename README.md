# MERN Assignment 3 Projects

This folder contains two JavaScript projects organized in separate subfolders: a **Student Marks Manager** (array higher-order methods) and a **User Directory** webpage (Fetch API with `async`/`await` and DOM manipulation).

---

## 1. Student Marks Manager (`student-marks-manager/`)

### Simple Definition
A **JavaScript** program that manages student marks and computes class results using built-in **Array methods** (`forEach()`, `filter()`, `map()`, and `reduce()`).
- **`forEach()`**: Loops through each element to perform an action (such as displaying every student's marks).
- **`filter()`**: Creates a new array containing only elements that match a condition (marks `>= 40`).
- **`map()`**: Transforms every element in an array into a new array (adding `5` grace marks).
- **`reduce()`**: Combines all elements into a single value (calculating total marks to find the average).

### Folder Structure
```text
student-marks-manager/
├── marks.js
├── index.html
└── screenshots/
    └── output.png
```

### How to Run
- **In Terminal (Node.js):**
  ```bash
  cd student-marks-manager
  node marks.js
  ```
- **In Browser:** Open `student-marks-manager/index.html` in any modern web browser.

### Output Screenshot
![Student Marks Manager Output](student-marks-manager/screenshots/output.png)

---

## 2. User Directory — Fetch API (`fetch-users-app/`)

### Simple Definition
An interactive webpage that fetches user data asynchronously from `https://jsonplaceholder.typicode.com/users` using **`fetch()`**, **`async`/`await`**, and **`try`/`catch`** error handling, then renders each user's **name**, **email**, and **phone number** into HTML cards via **DOM manipulation**.

### Key Concepts Covered
- **Asynchronous Fetch (`getUsers()`):** Triggered when clicking the **Fetch Users** button.
- **Loading & Error States:** Displays `"Loading users..."` while fetching, and catches network or HTTP errors inside `try`/`catch` to display an error message on the page.
- **JSON Parsing & DOM Cards:** Converts the response with `response.json()` and dynamically builds `.user-card` elements inside `#users-container`.

### Folder Structure
```text
fetch-users-app/
├── index.html
├── style.css
├── script.js
└── screenshots/
    └── output.png
```

### How to Run
Open `fetch-users-app/index.html` in any modern web browser and click **Fetch Users**.

### Output Screenshot
![Fetch Users Webpage Output](fetch-users-app/screenshots/output.png)
