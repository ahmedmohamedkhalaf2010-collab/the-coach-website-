<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>THE COACH — Academic Portal</title>
  <style>
    :root {
      --bg: #07090c;
      --bg-elevated: #0d1117;
      --surface: #121720;
      --surface-2: #181f2b;
      --text: #f5f7fa;
      --muted: #9aa4b2;
      --border: rgba(212, 175, 55, 0.24);
      --border-subtle: #232b38;
      --gold: #d4af37;
      --gold-hover: #e5c158;
      --gold-soft: rgba(212, 175, 55, 0.14);
      --gold-text: #090b0e;
      --success: #22c55e;
      --warning: #f59e0b;
      --danger: #ef4444;
      --shadow: 0 18px 45px rgba(0, 0, 0, 0.45);
    }

    [data-theme="light"] {
      --bg: #f4f6f9;
      --bg-elevated: #ffffff;
      --surface: #ffffff;
      --surface-2: #eef2f6;
      --text: #0f172a;
      --muted: #526071;
      --border: rgba(180, 138, 20, 0.28);
      --border-subtle: #dde3ec;
      --gold: #b88b14;
      --gold-hover: #9c740c;
      --gold-soft: rgba(184, 139, 20, 0.12);
      --gold-text: #ffffff;
      --success: #16a34a;
      --warning: #d97706;
      --danger: #dc2626;
      --shadow: 0 14px 32px rgba(15, 23, 42, 0.08);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Inter", system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      min-height: 100vh;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      transition: background-color 0.25s ease, color 0.25s ease;
    }

    button, input, select, textarea {
      font-family: inherit;
    }

    .topbar {
      position: sticky;
      top: 0;
      z-index: 40;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 14px 24px;
      background: var(--bg-elevated);
      border-bottom: 1px solid var(--border);
      backdrop-filter: blur(10px);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 800;
      letter-spacing: 0.08em;
      font-size: 1.1rem;
    }

    .brand-badge {
      width: 34px;
      height: 34px;
      border-radius: 9px;
      display: grid;
      place-items: center;
      background: var(--gold-soft);
      border: 1px solid var(--border);
      color: var(--gold);
      font-weight: 900;
      font-size: 0.95rem;
    }

    .brand span.accent {
      color: var(--gold);
    }

    .topbar-actions {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 9px 14px;
      border-radius: 9px;
      border: 1px solid var(--border-subtle);
      background: var(--surface);
      color: var(--text);
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .btn:hover {
      border-color: var(--gold);
    }

    .btn-gold {
      background: var(--gold);
      color: var(--gold-text);
      border-color: var(--gold);
    }

    .btn-gold:hover {
      background: var(--gold-hover);
      border-color: var(--gold-hover);
    }

    .btn-danger {
      background: transparent;
      color: var(--danger);
      border-color: rgba(239, 68, 68, 0.35);
    }

    .btn-sm {
      padding: 6px 11px;
      font-size: 0.8rem;
      border-radius: 7px;
    }

    #auth-gate {
      min-height: calc(100vh - 63px);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px 16px;
      background: radial-gradient(circle at top, var(--gold-soft), transparent 55%);
    }

    .auth-card {
      width: 100%;
      max-width: 450px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 28px;
      box-shadow: var(--shadow);
    }

    .auth-header {
      margin-bottom: 20px;
    }

    .auth-header .eyebrow {
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: var(--gold);
      font-weight: 700;
      margin-bottom: 6px;
    }

    .auth-header h1 {
      font-size: 1.55rem;
      margin-bottom: 4px;
    }

    .auth-header p {
      color: var(--muted);
      font-size: 0.88rem;
    }

    .auth-tabs {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
      background: var(--bg);
      padding: 5px;
      border-radius: 10px;
      border: 1px solid var(--border-subtle);
      margin-bottom: 20px;
    }

    .auth-tab {
      padding: 8px 6px;
      border: none;
      border-radius: 7px;
      background: transparent;
      color: var(--muted);
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
    }

    .auth-tab.active {
      background: var(--gold);
      color: var(--gold-text);
    }

    .form-group {
      margin-bottom: 14px;
    }

    .form-group label {
      display: block;
      font-size: 0.82rem;
      color: var(--muted);
      margin-bottom: 6px;
      font-weight: 500;
    }

    .form-control {
      width: 100%;
      padding: 10px 12px;
      border-radius: 9px;
      border: 1px solid var(--border-subtle);
      background: var(--bg);
      color: var(--text);
      font-size: 0.92rem;
      outline: none;
    }

    .form-control:focus {
      border-color: var(--gold);
    }

    .auth-submit {
      width: 100%;
      padding: 11px;
      margin-top: 6px;
      font-size: 0.94rem;
    }

    .feedback {
      margin-top: 14px;
      padding: 10px 12px;
      border-radius: 9px;
      font-size: 0.84rem;
      display: none;
    }

    .feedback.error {
      display: block;
      background: rgba(239, 68, 68, 0.12);
      border: 1px solid rgba(239, 68, 68, 0.35);
      color: var(--danger);
    }

    .feedback.success {
      display: block;
      background: rgba(34, 197, 94, 0.12);
      border: 1px solid rgba(34, 197, 94, 0.35);
      color: var(--success);
    }

    .feedback.warning {
      display: block;
      background: rgba(245, 158, 11, 0.12);
      border: 1px solid rgba(245, 158, 11, 0.35);
      color: var(--warning);
    }

    #portal-shell {
      display: none;
      max-width: 1180px;
      margin: 0 auto;
      padding: 24px 20px 50px;
    }

    .welcome-banner {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 22px 24px;
      margin-bottom: 22px;
      box-shadow: var(--shadow);
    }

    .welcome-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 8px;
    }

    .pill {
      display: inline-flex;
      align-items: center;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.76rem;
      font-weight: 600;
      background: var(--gold-soft);
      color: var(--gold);
      border: 1px solid var(--border);
    }

    .pill.muted {
      background: var(--surface-2);
      color: var(--muted);
      border-color: var(--border-subtle);
    }

    .nav-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 22px;
    }

    .nav-pill {
      padding: 9px 16px;
      border-radius: 10px;
      border: 1px solid var(--border-subtle);
      background: var(--surface);
      color: var(--muted);
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
    }

    .nav-pill.active {
      background: var(--gold);
      color: var(--gold-text);
      border-color: var(--gold);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 18px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      padding: 20px;
      box-shadow: var(--shadow);
    }

    .card h3 {
      font-size: 1.05rem;
      margin-bottom: 12px;
    }

    .list-stack {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .item-box {
      padding: 14px;
      border-radius: 11px;
      background: var(--bg);
      border: 1px solid var(--border-subtle);
    }

    .item-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 6px;
    }

    .item-title {
      font-weight: 700;
      font-size: 0.95rem;
    }

    .item-sub {
      color: var(--muted);
      font-size: 0.84rem;
    }

    .badge-status {
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 0.72rem;
      font-weight: 700;
      text-transform: uppercase;
    }

    .badge-status.approved {
      background: rgba(34, 197, 94, 0.15);
      color: var(--success);
    }

    .badge-status.pending {
      background: rgba(245, 158, 11, 0.15);
      color: var(--warning);
    }

    .badge-status.rejected {
      background: rgba(239, 68, 68, 0.15);
      color: var(--danger);
    }

    .section-view {
      display: none;
    }

    .section-view.active {
      display: block;
    }

    .row-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 10px;
    }

    .empty-state {
      color: var(--muted);
      font-size: 0.88rem;
      padding: 12px 0;
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="brand">
      <div class="brand-badge">TC</div>
      <div>THE <span class="accent">COACH</span></div>
    </div>

    <div class="topbar-actions">
      <button id="theme-toggle-btn" class="btn btn-sm" type="button">Light Mode</button>
      <button id="logout-btn" class="btn btn-danger btn-sm" type="button" style="display: none;">Sign Out</button>
    </div>
  </header>

  <section id="auth-gate" aria-label="Authentication Gate">
    <div class="auth-card">
      <div class="auth-header">
        <div class="eyebrow">IGCSE & A-Level Portal</div>
        <h1>THE COACH</h1>
        <p>Restricted access. Sign in with your registered Gmail account to continue.</p>
      </div>

      <div class="auth-tabs" role="tablist">
        <button id="tab-login" class="auth-tab active" data-auth-tab="login" type="button">Sign In</button>
        <button id="tab-register" class="auth-tab" data-auth-tab="register" type="button">Register</button>
        <button id="tab-reset" class="auth-tab" data-auth-tab="reset" type="button">Forgot Password</button>
      </div>

      <form id="login-form" novalidate>
        <div class="form-group">
          <label for="login-email">Gmail Address (@gmail.com)</label>
          <input id="login-email" class="form-control" type="email" placeholder="student@gmail.com" required />
        </div>
        <div class="form-group">
          <label for="login-password">Password</label>
          <input id="login-password" class="form-control" type="password" placeholder="Enter your password" required />
        </div>
        <button class="btn btn-gold auth-submit" type="submit">Sign In</button>
      </form>

      <form id="register-form" novalidate style="display: none;">
        <div class="form-group">
          <label for="reg-name">Full Name</label>
          <input id="reg-name" class="form-control" type="text" placeholder="Ahmed Mohamed" required />
        </div>
        <div class="form-group">
          <label for="reg-school">School Name</label>
          <input id="reg-school" class="form-control" type="text" placeholder="Royal College International School" required />
        </div>
        <div class="form-group">
          <label for="reg-grade">Grade / Track</label>
          <select id="reg-grade" class="form-control" required>
            <option value="" selected disabled>Select Grade / Track</option>
            <option value="Grade 10 - IGCSE">Grade 10 - IGCSE</option>
            <option value="Grade 11 - IGCSE / AS">Grade 11 - IGCSE / AS</option>
            <option value="Grade 12 - A-Level">Grade 12 - A-Level</option>
          </select>
        </div>
        <div class="form-group">
          <label for="reg-coach">Coach</label>
          <select id="reg-coach" class="form-control" required>
            <option value="" selected disabled>Select Coach</option>
            <option value="Coach - IGCSE Math">Coach - IGCSE Math</option>
            <option value="Coach - A-Level Math">Coach - A-Level Math</option>
            <option value="Coach - Pure & Mechanics">Coach - Pure & Mechanics</option>
          </select>
        </div>
        <div class="form-group">
          <label for="reg-email">Gmail Address (@gmail.com only)</label>
          <input id="reg-email" class="form-control" type="email" placeholder="name@gmail.com" required />
        </div>
        <div class="form-group">
          <label for="reg-password">Password</label>
          <input id="reg-password" class="form-control" type="password" value="200867" required />
        </div>
        <div class="form-group">
          <label for="reg-confirm-password">Confirm Password</label>
          <input id="reg-confirm-password" class="form-control" type="password" placeholder="Re-enter password" required />
        </div>
        <button class="btn btn-gold auth-submit" type="submit">Request Account</button>
      </form>

      <form id="reset-form" novalidate style="display: none;">
        <div class="form-group">
          <label for="reset-email">Registered Gmail Address (@gmail.com)</label>
          <input id="reset-email" class="form-control" type="email" placeholder="name@gmail.com" required />
        </div>
        <button class="btn btn-gold auth-submit" type="submit">Send Reset Link</button>
      </form>

      <div id="auth-feedback" class="feedback"></div>
    </div>
  </section>

  <main id="portal-shell">
    <div class="welcome-banner">
      <div>
        <h2 id="welcome-title">Welcome back</h2>
        <div class="welcome-meta">
          <span id="meta-email" class="pill muted"></span>
          <span id="meta-school" class="pill muted"></span>
          <span id="meta-coach" class="pill muted"></span>
          <span id="meta-role" class="pill"></span>
        </div>
      </div>
    </div>

    <nav class="nav-pills" id="portal-nav">
      <button class="nav-pill active" data-view="lessons-view" type="button">Recorded Lessons</button>
      <button class="nav-pill" data-view="sessions-view" type="button">Live Sessions</button>
      <button class="nav-pill" data-view="homework-view" type="button">Homework & Grades</button>
      <button class="nav-pill" id="admin-nav-btn" data-view="admin-view" type="button" style="display: none;">Admin Console</button>
    </nav>

    <section id="lessons-view" class="section-view active">
      <div class="grid-2">
        <div class="card">
          <h3>Recorded Lessons</h3>
          <div id="lessons-list" class="list-stack"></div>
        </div>
        <div class="card" id="add-lesson-card" style="display: none;">
          <h3>Publish Recorded Lesson</h3>
          <form id="add-lesson-form">
            <div class="form-group">
              <label for="lesson-title">Lesson Title</label>
              <input id="lesson-title" class="form-control" type="text" placeholder="Differentiation — Chain Rule" required />
            </div>
            <div class="form-group">
              <label for="lesson-topic">Topic / Syllabus</label>
              <input id="lesson-topic" class="form-control" type="text" placeholder="A-Level Pure Math 3" required />
            </div>
            <div class="form-group">
              <label for="lesson-url">Video / Resource Link</label>
              <input id="lesson-url" class="form-control" type="url" placeholder="https://..." required />
            </div>
            <button class="btn btn-gold" type="submit">Add Lesson</button>
          </form>
        </div>
      </div>
    </section>

    <section id="sessions-view" class="section-view">
      <div class="grid-2">
        <div class="card">
          <h3>Upcoming Live Sessions</h3>
          <div id="sessions-list" class="list-stack"></div>
        </div>
        <div class="card" id="add-session-card" style="display: none;">
          <h3>Schedule Live Session</h3>
          <form id="add-session-form">
            <div class="form-group">
              <label for="session-title">Session Title</label>
              <input id="session-title" class="form-control" type="text" placeholder="Past Paper Revision — Mechanics" required />
            </div>
            <div class="form-group">
              <label for="session-time">Date & Time</label>
              <input id="session-time" class="form-control" type="datetime-local" required />
            </div>
            <div class="form-group">
              <label for="session-link">Meeting Link</label>
              <input id="session-link" class="form-control" type="url" placeholder="https://meet.google.com/..." required />
            </div>
            <button class="btn btn-gold" type="submit">Schedule Session</button>
          </form>
        </div>
      </div>
    </section>

    <section id="homework-view" class="section-view">
      <div class="grid-2">
        <div class="card">
          <h3>Assignments & Submissions</h3>
          <div id="homework-list" class="list-stack"></div>
        </div>
        <div class="card">
          <h3>Submit Homework</h3>
          <form id="submit-hw-form">
            <div class="form-group">
              <label for="hw-title">Assignment Title</label>
              <input id="hw-title" class="form-control" type="text" placeholder="Integration Worksheet 04" required />
            </div>
            <div class="form-group">
              <label for="hw-notes">Answer / Drive or Link Notes</label>
              <textarea id="hw-notes" class="form-control" rows="3" placeholder="Paste your solution summary or link..." required></textarea>
            </div>
            <button class="btn btn-gold" type="submit">Submit Homework</button>
          </form>
        </div>
      </div>
    </section>

    <section id="admin-view" class="section-view">
      <div class="card">
        <h3>Student & User Approval Queue</h3>
        <div id="users-approval-list" class="list-stack"></div>
      </div>
    </section>
  </main>

  <!-- Immediate UI & Validation Script (No external dependencies) -->
  <script>
    (function () {
      const DEFAULT_PASS = "200867";
      const GMAIL_REGEX = /^[a-zA-Z0-9._%+-]+@gmail\.com$/i;

      const themeBtn = document.getElementById("theme-toggle-btn");
      const feedbackEl = document.getElementById("auth-feedback");
      const tabs = Array.from(document.querySelectorAll(".auth-tab"));
      const forms = {
        login: document.getElementById("login-form"),
        register: document.getElementById("register-form"),
        reset: document.getElementById("reset-form")
      };

      function applyTheme(theme) {
        document.documentElement.setAttribute("data-theme", theme);
        try { localStorage.setItem("the_coach_theme", theme); } catch (_) {}
        themeBtn.textContent = theme === "dark" ? "Light Mode" : "Dark Mode";
      }

      let savedTheme = "dark";
      try { savedTheme = localStorage.getItem("the_coach_theme") || "dark"; } catch (_) {}
      applyTheme(savedTheme);

      themeBtn.addEventListener("click", function () {
        const current = document.documentElement.getAttribute("data-theme");
        applyTheme(current === "dark" ? "light" : "dark");
      });

      window.__showAuthFeedback = function (msg, type) {
        feedbackEl.textContent = msg;
        feedbackEl.className = "feedback " + (type || "error");
      };

      window.__clearAuthFeedback = function () {
        feedbackEl.textContent = "";
        feedbackEl.className = "feedback";
      };

      function switchAuthTab(target) {
        window.__clearAuthFeedback();
        tabs.forEach(function (t) {
          t.classList.toggle("active", t.getAttribute("data-auth-tab") === target);
        });
        Object.keys(forms).forEach(function (key) {
          forms[key].style.display = key === target ? "block" : "none";
        });
        if (target === "register") {
          const passInput = document.getElementById("reg-password");
          if (passInput && !passInput.value) passInput.value = DEFAULT_PASS;
        }
      }

      tabs.forEach(function (tab) {
        tab.addEventListener("click", function () {
          switchAuthTab(tab.getAttribute("data-auth-tab"));
        });
      });

      window.__validateLogin = function (email, password) {
        if (!email || !password) {
          return "All fields are required. Please do not leave any field empty.";
        }
        if (!GMAIL_REGEX.test(email)) {
          return "Only @gmail.com email addresses are allowed.";
        }
        return null;
      };

      window.__validateRegister = function (data) {
        if (!data.name || !data.school || !data.grade || !data.coach || !data.email || !data.password || !data.confirmPassword) {
          return "Please fill out every single field. No field can be left empty.";
        }
        if (!GMAIL_REGEX.test(data.email)) {
          return "Email must be a valid @gmail.com address.";
        }
        if (data.password.length < 6) {
          return "Password must be at least 6 characters long.";
        }
        if (data.password !== data.confirmPassword) {
          return "Password and Confirm Password do not match.";
        }
        return null;
      };

      window.__validateReset = function (email) {
        if (!email) {
          return "Please enter your Gmail address. It cannot be empty.";
        }
        if (!GMAIL_REGEX.test(email)) {
          return "Only @gmail.com email addresses are allowed.";
        }
        return null;
      };

      document.querySelectorAll(".nav-pill").forEach(function (btn) {
        btn.addEventListener("click", function () {
          document.querySelectorAll(".nav-pill").forEach(function (b) { b.classList.remove("active"); });
          btn.classList.add("active");
          const viewId = btn.getAttribute("data-view");
          document.querySelectorAll(".section-view").forEach(function (sec) {
            sec.classList.toggle("active", sec.id === viewId);
          });
        });
      });
    })();
  </script>

  <!-- Firebase Module -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
    import {
      getAuth,
      signInWithEmailAndPassword,
      createUserWithEmailAndPassword,
      sendPasswordResetEmail,
      onAuthStateChanged,
      signOut
    } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
    import {
      getDatabase,
      ref,
      set,
      get,
      push,
      update,
      onValue
    } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-database.js";

    const firebaseConfig = {
      apiKey: "YOUR_API_KEY",
      authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
      databaseURL: "https://YOUR_PROJECT_ID-default-rtdb.firebaseio.com",
      projectId: "YOUR_PROJECT_ID",
      storageBucket: "YOUR_PROJECT_ID.appspot.com",
      messagingSenderId: "YOUR_SENDER_ID",
      appId: "YOUR_APP_ID"
    };

    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);
    const db = getDatabase(app);

    const ROOT_PATH = "the_coach_academy";
    const DEFAULT_PASS = "200867";

    const authGate = document.getElementById("auth-gate");
    const portalShell = document.getElementById("portal-shell");
    const logoutBtn = document.getElementById("logout-btn");

    let currentProfile = null;
    let portalListenersInitialized = false;

    function lockPortal() {
      currentProfile = null;
      portalShell.style.display = "none";
      logoutBtn.style.display = "none";
      authGate.style.display = "flex";
    }

    function unlockPortal(profile, user) {
      currentProfile = profile;
      authGate.style.display = "none";
      portalShell.style.display = "block";
      logoutBtn.style.display = "inline-flex";
      window.__clearAuthFeedback();

      document.getElementById("welcome-title").textContent = `Welcome, ${profile.name || "Member"}`;
      document.getElementById("meta-email").textContent = user.email;
      document.getElementById("meta-school").textContent = profile.school || "IGCSE / A-Level";
      document.getElementById("meta-coach").textContent = profile.coach || "Coach";
      document.getElementById("meta-role").textContent = (profile.role || "student").toUpperCase();

      const isStaff = profile.role === "admin" || profile.role === "teacher";
      document.getElementById("admin-nav-btn").style.display = isStaff ? "inline-flex" : "none";
      document.getElementById("add-lesson-card").style.display = isStaff ? "block" : "none";
      document.getElementById("add-session-card").style.display = isStaff ? "block" : "none";

      if (!portalListenersInitialized) {
        initPortalData(isStaff);
        portalListenersInitialized = true;
      }
    }

    onAuthStateChanged(auth, async (user) => {
      if (!user) {
        lockPortal();
        return;
      }

      try {
        const snap = await get(ref(db, `${ROOT_PATH}/users/${user.uid}`));
        if (!snap.exists()) {
          await signOut(auth);
          lockPortal();
          window.__showAuthFeedback("No profile found for this account. Please register first.", "error");
          return;
        }

        const profile = snap.val();
        if (profile.status !== "approved") {
          await signOut(auth);
          lockPortal();
          window.__showAuthFeedback(
            `Your account status is currently "${profile.status || "pending"}". Access is locked until approved.`,
            "warning"
          );
          return;
        }

        unlockPortal(profile, user);
      } catch (err) {
        await signOut(auth);
        lockPortal();
        window.__showAuthFeedback("Unable to verify account access right now.", "error");
      }
    });

    document.getElementById("login-form").addEventListener("submit", async (e) => {
      e.preventDefault();
      window.__clearAuthFeedback();

      const email = document.getElementById("login-email").value.trim().toLowerCase();
      const password = document.getElementById("login-password").value;

      const errMsg = window.__validateLogin(email, password);
      if (errMsg) {
        window.__showAuthFeedback(errMsg, "error");
        return;
      }

      try {
        await signInWithEmailAndPassword(auth, email, password);
      } catch (err) {
        window.__showAuthFeedback("Invalid Gmail address or password.", "error");
      }
    });

    document.getElementById("register-form").addEventListener("submit", async (e) => {
      e.preventDefault();
      window.__clearAuthFeedback();

      const data = {
        name: document.getElementById("reg-name").value.trim(),
        school: document.getElementById("reg-school").value.trim(),
        grade: document.getElementById("reg-grade").value.trim(),
        coach: document.getElementById("reg-coach").value.trim(),
        email: document.getElementById("reg-email").value.trim().toLowerCase(),
        password: document.getElementById("reg-password").value,
        confirmPassword: document.getElementById("reg-confirm-password").value
      };

      const errMsg = window.__validateRegister(data);
      if (errMsg) {
        window.__showAuthFeedback(errMsg, "error");
        return;
      }

      try {
        const cred = await createUserWithEmailAndPassword(auth, data.email, data.password);
        await set(ref(db, `${ROOT_PATH}/users/${cred.user.uid}`), {
          uid: cred.user.uid,
          name: data.name,
          school: data.school,
          grade: data.grade,
          coach: data.coach,
          email: data.email,
          role: "student",
          status: "pending",
          createdAt: Date.now()
        });

        await signOut(auth);
        e.target.reset();
        document.getElementById("reg-password").value = DEFAULT_PASS;
        window.__showAuthFeedback("Account request submitted! Waiting for approval before portal access is granted.", "warning");
      } catch (err) {
        window.__showAuthFeedback(err.message || "Could not create account.", "error");
      }
    });

    document.getElementById("reset-form").addEventListener("submit", async (e) => {
      e.preventDefault();
      window.__clearAuthFeedback();

      const email = document.getElementById("reset-email").value.trim().toLowerCase();
      const errMsg = window.__validateReset(email);
      if (errMsg) {
        window.__showAuthFeedback(errMsg, "error");
        return;
      }

      try {
        await sendPasswordResetEmail(auth, email);
        e.target.reset();
        window.__showAuthFeedback("Password reset link sent to your Gmail. Check Inbox or Spam.", "success");
      } catch (err) {
        window.__showAuthFeedback("Could not send reset email. Make sure the Gmail is registered.", "error");
      }
    });

    logoutBtn.addEventListener("click", async () => {
      await signOut(auth);
    });

    function initPortalData(isStaff) {
      const lessonsRef = ref(db, `${ROOT_PATH}/lessons`);
      onValue(lessonsRef, (snap) => {
        const listEl = document.getElementById("lessons-list");
        const data = snap.val();
        if (!data) {
          listEl.innerHTML = `<div class="empty-state">No recorded lessons added yet.</div>`;
          return;
        }
        listEl.innerHTML = Object.values(data)
          .reverse()
          .map((item) => `
            <div class="item-box">
              <div class="item-top">
                <div class="item-title">${escapeHtml(item.title)}</div>
                <span class="pill">${escapeHtml(item.topic || "Lesson")}</span>
              </div>
              <div class="row-actions">
                <a class="btn btn-gold btn-sm" href="${escapeAttr(item.url)}" target="_blank" rel="noopener noreferrer">Open Lesson</a>
              </div>
            </div>
          `)
          .join("");
      });

      document.getElementById("add-lesson-form").addEventListener("submit", async (e) => {
        e.preventDefault();
        if (!isStaff) return;
        const title = document.getElementById("lesson-title").value.trim();
        const topic = document.getElementById("lesson-topic").value.trim();
        const url = document.getElementById("lesson-url").value.trim();
        if (!title || !topic || !url) return;
        await push(lessonsRef, { title, topic, url, createdAt: Date.now() });
        e.target.reset();
      });

      const sessionsRef = ref(db, `${ROOT_PATH}/sessions`);
      onValue(sessionsRef, (snap) => {
        const listEl = document.getElementById("sessions-list");
        const data = snap.val();
        if (!data) {
          listEl.innerHTML = `<div class="empty-state">No live sessions scheduled yet.</div>`;
          return;
        }
        listEl.innerHTML = Object.values(data)
          .map((item) => `
            <div class="item-box">
              <div class="item-top">
                <div class="item-title">${escapeHtml(item.title)}</div>
                <span class="pill muted">${escapeHtml(item.time.replace("T", " "))}</span>
              </div>
              <div class="row-actions">
                <a class="btn btn-gold btn-sm" href="${escapeAttr(item.link)}" target="_blank" rel="noopener noreferrer">Join Session</a>
              </div>
            </div>
          `)
          .join("");
      });

      document.getElementById("add-session-form").addEventListener("submit", async (e) => {
        e.preventDefault();
        if (!isStaff) return;
        const title = document.getElementById("session-title").value.trim();
        const time = document.getElementById("session-time").value;
        const link = document.getElementById("session-link").value.trim();
        if (!title || !time || !link) return;
        await push(sessionsRef, { title, time, link, createdAt: Date.now() });
        e.target.reset();
      });

      const hwRef = ref(db, `${ROOT_PATH}/homework`);
      onValue(hwRef, (snap) => {
        const listEl = document.getElementById("homework-list");
        const data = snap.val();
        if (!data) {
          listEl.innerHTML = `<div class="empty-state">No homework submissions yet.</div>`;
          return;
        }
        const entries = Object.entries(data).reverse();
        listEl.innerHTML = entries
          .filter(([_, item]) => isStaff || item.studentUid === currentProfile?.uid)
          .map(([id, item]) => `
            <div class="item-box">
              <div class="item-top">
                <div class="item-title">${escapeHtml(item.title)}</div>
                <span class="pill">${item.grade ? `Grade: ${escapeHtml(item.grade)}` : "Pending Grade"}</span>
              </div>
              <div class="item-sub">By: ${escapeHtml(item.studentName || item.studentEmail || "Student")}</div>
              <p style="margin-top: 8px; font-size: 0.88rem;">${escapeHtml(item.notes)}</p>
              ${isStaff ? `
                <div class="row-actions">
                  <input class="form-control" style="max-width: 150px; padding: 6px 9px;" type="text" placeholder="Score / Grade" id="grade-input-${id}" value="${escapeAttr(item.grade || "")}" />
                  <button class="btn btn-gold btn-sm" onclick="window.__saveGrade('${id}')">Save Grade</button>
                </div>
              ` : ""}
            </div>
          `)
          .join("") || `<div class="empty-state">You have not submitted homework yet.</div>`;
      });

      window.__saveGrade = async (hwId) => {
        if (!isStaff) return;
        const val = document.getElementById(`grade-input-${hwId}`).value.trim();
        await update(ref(db, `${ROOT_PATH}/homework/${hwId}`), { grade: val });
      };

      document.getElementById("submit-hw-form").addEventListener("submit", async (e) => {
        e.preventDefault();
        const user = auth.currentUser;
        if (!user) return;
        const title = document.getElementById("hw-title").value.trim();
        const notes = document.getElementById("hw-notes").value.trim();
        if (!title || !notes) return;
        await push(hwRef, {
          title,
          notes,
          studentUid: user.uid,
          studentName: currentProfile?.name || "",
          studentEmail: user.email,
          grade: "",
          submittedAt: Date.now()
        });
        e.target.reset();
      });

      if (isStaff) {
        const usersRef = ref(db, `${ROOT_PATH}/users`);
        onValue(usersRef, (snap) => {
          const listEl = document.getElementById("users-approval-list");
          const data = snap.val();
          if (!data) {
            listEl.innerHTML = `<div class="empty-state">No registered users yet.</div>`;
            return;
          }
          listEl.innerHTML = Object.values(data)
            .map((u) => `
              <div class="item-box">
                <div class="item-top">
                  <div>
                    <div class="item-title">${escapeHtml(u.name || "Unnamed")} (${escapeHtml(u.role || "student")})</div>
                    <div class="item-sub">${escapeHtml(u.email)} — ${escapeHtml(u.school || "")} — ${escapeHtml(u.coach || "")} (${escapeHtml(u.grade || "")})</div>
                  </div>
                  <span class="badge-status ${escapeAttr(u.status || "pending")}">${escapeHtml(u.status || "pending")}</span>
                </div>
                <div class="row-actions">
                  <button class="btn btn-gold btn-sm" onclick="window.__setUserStatus('${u.uid}', 'approved')">Approve</button>
                  <button class="btn btn-danger btn-sm" onclick="window.__setUserStatus('${u.uid}', 'rejected')">Reject</button>
                </div>
              </div>
            `)
            .join("");
        });

        window.__setUserStatus = async (uid, status) => {
          await update(ref(db, `${ROOT_PATH}/users/${uid}`), { status });
        };
      }
    }

    function escapeHtml(str) {
      return String(str ?? "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function escapeAttr(str) {
      return escapeHtml(str).replace(/'/g, "&#39;");
    }
  </script>
</body>
</html>
