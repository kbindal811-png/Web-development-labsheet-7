# Web-development-labsheet-7
Minor projects 1 (student portfolio)
index.html ( home page ) 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Khushi Bindal | Portfolio</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <header>
    <nav>
      <h1>Khushi Bindal</h1>
      <ul class="nav-links">
        <li><a href="index.html">Home</a></li>
        <li><a href="about.html">About</a></li>
        <li><a href="skills.html">Skills</a></li>
        <li><a href="projects.html">Projects</a></li>
        <li><a href="contact.html">Contact</a></li>
      </ul>
    </nav>
  </header>

  <section class="home">
    <div class="intro">
      <h2>Hello, I'm <span>Khushi Bindal</span></h2>
      <p>Machine Learning & Data Science Enthusiast | MCA Student at COER University</p>
      <button onclick="showAlert()">Know More</button>
    </div>
  </section>

  <footer>
    <p>© 2026 Khushi Bindal</p>
  </footer>

  <script src="js/script.js"></script>
</body>
</html>

about.html
<section class="about">
  <h2>About Me</h2>
  <p>I’m pursuing an MCA at COER University, passionate about Python, Machine Learning, and Web Development. I enjoy building projects that combine data analysis and intelligent systems.</p>
</section>

skills.html
<section class="skills">
  <h2>Technical Skills</h2>
  <ul>
    <li>Python (Advanced), C++ (Intermediate), JavaScript (Basic)</li>
    <li>Frameworks: Flask, HTML, CSS</li>
    <li>Machine Learning, NLP, Data Visualization</li>
    <li>Tools: Jupyter Notebook, Git, MySQL</li>
  </ul>
</section>

projects.html
<section class="projects">
  <h2>Projects</h2>
  <div class="project">
    <h3>Library Management System</h3>
    <p>Developed using Flask and MySQL for efficient record management and automation.</p>
  </div>

  <div class="project">
    <h3>Driver Drowsiness Detection</h3>
    <p>Used OpenCV to alert drivers when signs of fatigue are detected.</p>
  </div>

  <div class="project">
    <h3>Online Cloth Donation System</h3>
    <p>Web platform connecting donors with people in need using Flask and MySQL.</p>
  </div>
</section>

contact.html
<section class="contact">
  <h2>Contact Me</h2>
  <form onsubmit="return validateForm()">
    <label>Name:</label>
    <input type="text" id="name" required>
    <label>Email:</label>
    <input type="email" id="email" required>
    <label>Message:</label>
    <textarea id="message" required></textarea>
    <button type="submit">Send</button>
  </form>
</section>

style.css
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
  background: #f9f9f9;
}

header {
  background: #2b2d42;
  color: white;
  padding: 10px 20px;
}

.nav-links {
  list-style: none;
  display: flex;
  gap: 15px;
}

.nav-links a {
  color: white;
  text-decoration: none;
}

section {
  padding: 40px 20px;
}

button {
  background: #8d99ae;
  border: none;
  padding: 10px 15px;
  color: white;
  cursor: pointer;
}

button:hover {
  background: #ef233c;
}

script.js
function showAlert() {
  alert("Welcome to Khushi Bindal’s Portfolio!");
}

function validateForm() {
  const name = document.getElementById("name").value;
  const email = document.getElementById("email").value;
  const message = document.getElementById("message").value;

  if (name === "" || email === "" || message === "") {
    alert("All fields are required!");
    return false;
  } else {
    alert("Message sent successfully!");
    return true;
  }
}



minor project 2 ( student information management webpage)
index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Student Information Management</title>
  <link rel="stylesheet" href="style.css" />
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Mono:wght@300;400;500&display=swap" rel="stylesheet"/>
</head>
<body>

  <div class="bg-grid"></div>

  <header class="site-header">
    <div class="header-inner">
      <div class="logo-mark">SIM</div>
      <h1 class="site-title">Student Information Management</h1>
    </div>
  </header>

  <main class="main-content">

    <section class="card form-card">
      <div class="card-label">01 — Input</div>
      <h2 class="card-title">Add Student Record</h2>

      <form id="studentForm" novalidate>
        <div class="form-grid">

          <div class="field-group">
            <label for="studentName">Full Name</label>
            <input type="text" id="studentName" placeholder="e.g. Khushi Bindal" autocomplete="off"/>
            <span class="error-msg" id="nameError">Name is required.</span>
          </div>

          <div class="field-group">
            <label for="rollNo">Roll Number</label>
            <input type="text" id="rollNo" placeholder="e.g. MCA2025001" autocomplete="off"/>
            <span class="error-msg" id="rollError">Roll number is required.</span>
          </div>

          <div class="field-group">
            <label for="course">Course</label>
            <input type="text" id="course" placeholder="e.g. MCA, BCA, B.Tech" autocomplete="off"/>
            <span class="error-msg" id="courseError">Course is required.</span>
          </div>

          <div class="field-group">
            <label for="email">Email Address</label>
            <input type="email" id="email" placeholder="e.g. student@example.com" autocomplete="off"/>
            <span class="error-msg" id="emailError">Enter a valid email address.</span>
          </div>

        </div>

        <div class="form-actions">
          <button type="submit" class="btn btn-primary" id="submitBtn">
            <span class="btn-icon">+</span> Add Student
          </button>
          <button type="button" class="btn btn-secondary" id="resetBtn">
            ↺ Reset Form
          </button>
        </div>
      </form>
    </section>

    <section class="card table-card" id="tableSection">
      <div class="card-label">02 — Records</div>
      <div class="table-header-row">
        <h2 class="card-title">Student Records</h2>
        <span class="record-count" id="recordCount">0 entries</span>
      </div>

      <div class="table-wrapper">
        <table id="studentTable">
          <thead>
            <tr>
              <th>#</th>
              <th>Name</th>
              <th>Roll No.</th>
              <th>Course</th>
              <th>Email</th>
              <th>Action</th>
            </tr>
          </thead>
          <tbody id="tableBody"></tbody>
        </table>

        <div class="empty-state" id="emptyState">
          <div class="empty-icon">📋</div>
          <p>No student records yet.<br/>Fill the form above to get started.</p>
        </div>
      </div>
    </section>

  </main>

  <footer class="site-footer">
    <p>Minor Project – 2 &nbsp;|&nbsp; Khushi Bindal &nbsp;|&nbsp; MCA 2025 &nbsp;|&nbsp; COER University</p>
  </footer>

  <div class="toast" id="toast"></div>

  <script src="script.js"></script>
</body>
</html>

style.css
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --bg:          #0d0e10;
  --surface:     #141618;
  --surface-2:   #1c1e22;
  --border:      #2a2d33;
  --border-hi:   #3e4249;
  --accent:      #f5a623;
  --accent-dim:  #c47f0f;
  --accent-glow: rgba(245,166,35,0.18);
  --text-hi:     #f0f1f3;
  --text-mid:    #9aa0ac;
  --text-lo:     #5a6072;
  --danger:      #e8524a;
  --success:     #3ecf8e;
  --font-display: 'Syne', sans-serif;
  --font-mono:    'DM Mono', monospace;
  --radius:       6px;
  --trans:        0.22s ease;
}

html { font-size: 16px; scroll-behavior: smooth; }

body {
  background: var(--bg);
  color: var(--text-hi);
  font-family: var(--font-display);
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  overflow-x: hidden;
}

.bg-grid {
  position: fixed;
  inset: 0;
  background-image:
    linear-gradient(var(--border) 1px, transparent 1px),
    linear-gradient(90deg, var(--border) 1px, transparent 1px);
  background-size: 48px 48px;
  opacity: 0.35;
  pointer-events: none;
  z-index: 0;
}

.site-header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(13,14,16,0.85);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
  padding: 0 2rem;
}

.header-inner {
  max-width: 1100px;
  margin: 0 auto;
  height: 64px;
  display: flex;
  align-items: center;
  gap: 1rem;
}

.logo-mark {
  width: 40px; height: 40px;
  background: var(--accent);
  color: #000;
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 0.75rem;
  letter-spacing: 0.08em;
  display: grid;
  place-items: center;
  border-radius: 4px;
  flex-shrink: 0;
}

.site-title {
  font-size: 1.05rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  color: var(--text-hi);
}

.main-content {
  flex: 1;
  max-width: 1100px;
  width: 100%;
  margin: 0 auto;
  padding: 2.5rem 1.5rem 3rem;
  display: flex;
  flex-direction: column;
  gap: 2rem;
  position: relative;
  z-index: 1;
}

.card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 2rem 2.25rem;
  animation: slideUp 0.5s ease both;
}

.table-card { animation-delay: 0.1s; }

@keyframes slideUp {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

.card-label {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  letter-spacing: 0.12em;
  color: var(--accent);
  text-transform: uppercase;
  margin-bottom: 0.5rem;
}

.card-title {
  font-size: 1.4rem;
  font-weight: 800;
  color: var(--text-hi);
  margin-bottom: 1.75rem;
  letter-spacing: -0.01em;
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.25rem 1.5rem;
}

@media (max-width: 640px) {
  .form-grid { grid-template-columns: 1fr; }
}

.field-group {
  display: flex;
  flex-direction: column;
  gap: 0.45rem;
}

.field-group label {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  font-weight: 500;
  color: var(--text-mid);
  letter-spacing: 0.1em;
  text-transform: uppercase;
}

.field-group input {
  background: var(--surface-2);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 0.7rem 1rem;
  font-family: var(--font-mono);
  font-size: 0.88rem;
  color: var(--text-hi);
  outline: none;
  transition: border-color var(--trans), box-shadow var(--trans);
}

.field-group input::placeholder { color: var(--text-lo); }

.field-group input:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px var(--accent-glow);
}

.field-group input.invalid {
  border-color: var(--danger);
  box-shadow: 0 0 0 3px rgba(232,82,74,0.18);
}

.error-msg {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  color: var(--danger);
  display: none;
}

.error-msg.visible { display: block; }

.form-actions {
  display: flex;
  gap: 1rem;
  margin-top: 1.75rem;
  flex-wrap: wrap;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.7rem 1.6rem;
  font-family: var(--font-display);
  font-size: 0.9rem;
  font-weight: 700;
  letter-spacing: 0.03em;
  border-radius: var(--radius);
  border: none;
  cursor: pointer;
  transition: transform var(--trans), box-shadow var(--trans), background var(--trans);
}

.btn:active { transform: scale(0.97); }

.btn-primary { background: var(--accent); color: #000; }
.btn-primary:hover { background: #fbb73a; box-shadow: 0 4px 20px var(--accent-glow); }

.btn-icon { font-size: 1.1rem; font-weight: 900; line-height: 1; }

.btn-secondary {
  background: var(--surface-2);
  color: var(--text-mid);
  border: 1px solid var(--border);
}
.btn-secondary:hover { color: var(--text-hi); border-color: var(--border-hi); }

.table-header-row {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  margin-bottom: 1.75rem;
  flex-wrap: wrap;
  gap: 0.5rem;
}
.table-header-row .card-title { margin-bottom: 0; }

.record-count {
  font-family: var(--font-mono);
  font-size: 0.75rem;
  color: var(--text-lo);
  background: var(--surface-2);
  border: 1px solid var(--border);
  padding: 0.25rem 0.75rem;
  border-radius: 999px;
}

.table-wrapper { overflow-x: auto; }

table { width: 100%; border-collapse: collapse; font-size: 0.88rem; }

thead tr { border-bottom: 1px solid var(--border); }

thead th {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  font-weight: 500;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--text-lo);
  padding: 0.6rem 0.9rem;
  text-align: left;
  white-space: nowrap;
}

tbody tr {
  border-bottom: 1px solid var(--border);
  transition: background var(--trans);
  animation: rowIn 0.3s ease both;
}

@keyframes rowIn {
  from { opacity: 0; transform: translateX(-8px); }
  to   { opacity: 1; transform: translateX(0); }
}

tbody tr:hover { background: var(--surface-2); }
tbody tr:last-child { border-bottom: none; }

tbody td { padding: 0.85rem 0.9rem; color: var(--text-hi); vertical-align: middle; }
tbody td:first-child { font-family: var(--font-mono); font-size: 0.75rem; color: var(--text-lo); }
tbody td.td-roll, tbody td.td-email { font-family: var(--font-mono); font-size: 0.8rem; color: var(--text-mid); }
tbody td.td-name { font-weight: 700; }

.course-badge {
  display: inline-block;
  background: var(--accent-glow);
  color: var(--accent);
  border: 1px solid rgba(245,166,35,0.3);
  border-radius: 4px;
  padding: 0.15rem 0.55rem;
  font-family: var(--font-mono);
  font-size: 0.72rem;
  font-weight: 500;
  letter-spacing: 0.06em;
}

.btn-delete {
  background: none;
  border: 1px solid var(--border);
  color: var(--text-lo);
  font-size: 0.75rem;
  padding: 0.3rem 0.7rem;
  border-radius: 4px;
  cursor: pointer;
  font-family: var(--font-mono);
  transition: all var(--trans);
  white-space: nowrap;
}
.btn-delete:hover { background: rgba(232,82,74,0.12); color: var(--danger); border-color: var(--danger); }

.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
  padding: 3.5rem 1rem;
  color: var(--text-lo);
  font-size: 0.88rem;
  line-height: 1.7;
  text-align: center;
}
.empty-icon { font-size: 2rem; }
.empty-state.hidden { display: none; }

.toast {
  position: fixed;
  bottom: 1.5rem;
  right: 1.5rem;
  background: var(--success);
  color: #000;
  font-family: var(--font-mono);
  font-size: 0.82rem;
  font-weight: 500;
  padding: 0.65rem 1.25rem;
  border-radius: var(--radius);
  z-index: 999;
  opacity: 0;
  transform: translateY(10px);
  pointer-events: none;
  transition: opacity 0.25s ease, transform 0.25s ease;
}
.toast.show { opacity: 1; transform: translateY(0); }

.site-footer {
  text-align: center;
  padding: 1.5rem 1rem;
  font-family: var(--font-mono);
  font-size: 0.7rem;
  color: var(--text-lo);
  border-top: 1px solid var(--border);
  position: relative;
  z-index: 1;
}

script.js
"use strict";

let students = [];
let nextId   = 1;

const form        = document.getElementById("studentForm");
const resetBtn    = document.getElementById("resetBtn");
const tableBody   = document.getElementById("tableBody");
const emptyState  = document.getElementById("emptyState");
const recordCount = document.getElementById("recordCount");
const toast       = document.getElementById("toast");

const nameInput   = document.getElementById("studentName");
const rollInput   = document.getElementById("rollNo");
const courseInput = document.getElementById("course");
const emailInput  = document.getElementById("email");

const nameError   = document.getElementById("nameError");
const rollError   = document.getElementById("rollError");
const courseError = document.getElementById("courseError");
const emailError  = document.getElementById("emailError");

function isValidEmail(email) {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.trim());
}

function showError(input, errorEl) {
  input.classList.add("invalid");
  errorEl.classList.add("visible");
}

function clearError(input, errorEl) {
  input.classList.remove("invalid");
  errorEl.classList.remove("visible");
}

function validateForm() {
  let valid = true;

  if (nameInput.value.trim() === "") {
    showError(nameInput, nameError);
    nameError.textContent = "Name is required.";
    valid = false;
  } else {
    clearError(nameInput, nameError);
  }

  if (rollInput.value.trim() === "") {
    showError(rollInput, rollError);
    rollError.textContent = "Roll number is required.";
    valid = false;
  } else {
    clearError(rollInput, rollError);
  }

  if (courseInput.value.trim() === "") {
    showError(courseInput, courseError);
    courseError.textContent = "Course is required.";
    valid = false;
  } else {
    clearError(courseInput, courseError);
  }

  const emailVal = emailInput.value.trim();
  if (emailVal === "") {
    showError(emailInput, emailError);
    emailError.textContent = "Email is required.";
    valid = false;
  } else if (!isValidEmail(emailVal)) {
    showError(emailInput, emailError);
    emailError.textContent = "Enter a valid email address.";
    valid = false;
  } else {
    clearError(emailInput, emailError);
  }

  return valid;
}

nameInput.addEventListener("input",   () => clearError(nameInput,   nameError));
rollInput.addEventListener("input",   () => clearError(rollInput,   rollError));
courseInput.addEventListener("input", () => clearError(courseInput, courseError));
emailInput.addEventListener("input",  () => clearError(emailInput,  emailError));

let toastTimer = null;

function showToast(message) {
  toast.textContent = message;
  toast.classList.add("show");
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => toast.classList.remove("show"), 2400);
}

function escapeHTML(str) {
  return str
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&#039;");
}

function renderTable() {
  tableBody.innerHTML = "";

  if (students.length === 0) {
    emptyState.classList.remove("hidden");
    recordCount.textContent = "0 entries";
    return;
  }

  emptyState.classList.add("hidden");
  recordCount.textContent = `${students.length} ${students.length === 1 ? "entry" : "entries"}`;

  students.forEach((student, index) => {
    const tr = document.createElement("tr");
    tr.dataset.id = student.id;
    tr.innerHTML = `
      <td>${index + 1}</td>
      <td class="td-name">${escapeHTML(student.name)}</td>
      <td class="td-roll">${escapeHTML(student.roll)}</td>
      <td><span class="course-badge">${escapeHTML(student.course)}</span></td>
      <td class="td-email">${escapeHTML(student.email)}</td>
      <td>
        <button class="btn-delete" data-id="${student.id}">✕ Delete</button>
      </td>
    `;
    tableBody.appendChild(tr);
  });
}

form.addEventListener("submit", function (e) {
  e.preventDefault();
  if (!validateForm()) return;

  const student = {
    id:     nextId++,
    name:   nameInput.value.trim(),
    roll:   rollInput.value.trim(),
    course: courseInput.value.trim(),
    email:  emailInput.value.trim(),
  };

  students.push(student);
  renderTable();
  showToast(`✓ "${student.name}" added successfully!`);
  form.reset();
  document.getElementById("tableSection").scrollIntoView({ behavior: "smooth", block: "start" });
});

resetBtn.addEventListener("click", function () {
  form.reset();
  [nameInput, rollInput, courseInput, emailInput].forEach(inp => inp.classList.remove("invalid"));
  [nameError, rollError, courseError, emailError].forEach(err => err.classList.remove("visible"));
  showToast("Form has been reset.");
});

tableBody.addEventListener("click", function (e) {
  const btn = e.target.closest(".btn-delete");
  if (!btn) return;

  const id = parseInt(btn.dataset.id, 10);
  const student = students.find(s => s.id === id);
  if (!student) return;

  const row = tableBody.querySelector(`tr[data-id="${id}"]`);
  if (row) {
    row.style.transition = "opacity 0.25s ease, transform 0.25s ease";
    row.style.opacity    = "0";
    row.style.transform  = "translateX(12px)";
    setTimeout(() => {
      students = students.filter(s => s.id !== id);
      renderTable();
      showToast(`Deleted record for "${student.name}".`);
    }, 250);
  }
});

renderTable();

