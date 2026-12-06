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
      text-decoration: none;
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

    .btn-danger:hover {
      background: rgba(239, 68, 68, 0.12);
    }

    .btn-sm {
      padding: 6px 11px;
      font-size: 0.8rem;
      border-radius: 7px;
    }

    .link-btn {
      background: none;
      border: none;
      color: var(--gold);
      font-size: 0.84rem;
      font-weight: 600;
      cursor: pointer;
      text-decoration: underline;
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
      max-width: 430px;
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
      font-size: 0.74rem;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: var(--gold);
      font-weight: 700;
      margin-bottom: 6px;
    }

    .auth-header h1 {
      font-size: 1.5rem;
      margin-bottom: 4px;
    }

    .auth-header p {
      color: var(--muted);
      font-size: 0.88rem;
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

    .row-actions-end {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: -4px;
      margin-bottom: 14px;
    }

    .auth-submit {
      width: 100%;
      padding: 11px;
      font-size: 0.94rem;
    }

    .auth-footer-switch {
      margin-top: 16px;
      padding-top: 14px;
      border-top: 1px solid var(--border-subtle);
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.84rem;
      color: var(--muted);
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

    @media (max-width: 600px) {
      .topbar {
        padding: 12px 14px;
      }
      .auth-card {
        padding: 20px;
      }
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

  <!-- STRICT LOGIN GATE -->
  <section id="auth-gate" aria-label="Authentication Gate">
    <div class="auth-card">
      <div class="auth-header">
        <div class="eyebrow">IGCSE & A-Level Portal</div>
        <h1 id="auth-title">Sign In</h1>
        <p id="auth-subtitle">Sign in to access your account.</p>
      </div>

      <!-- 1. Sign In Form -->
      <form id="login-form" novalidate>
        <div class="form-group">
          <label for="login-email">Email</label>
          <input id="login-email" class="form-control" type="email" placeholder="name@example.com" required />
        </div>
        <div class="form-group">
          <label for="login-password">Password</label>
          <input id="login-password" class="form-control" type="password" placeholder="Enter your password" required />
        </div>
        <div class="row-actions-end">
          <span></span>
          <button type="button" id="to-reset-btn" class="link-btn">Forgot Password?</button>
        </div>
        <button class="btn btn-gold auth-submit" type="submit">Log In</button>
        <div class="auth-footer-switch">
          <span>New student?</span>
          <button type="button" id="to-register-btn" class="link-btn">Create Account</button>
        </div>
      </form>

      <!-- 2. Register Form -->
      <form id="register-form" novalidate style="display: none;">
        <div class="form-group">
          <label for="reg-name">Full Name</label>
          <input id="reg-name" class="form-control" type="text" placeholder="Enter full name" required />
        </div>
        <div class="form-group">
          <label for="reg-school">School Name</label>
          <input id="reg-school" class="form-control" type="text" placeholder="Enter school name" required />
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
          <label for="reg-email">Email</label>
          <input id="reg-email" class="form-control" type="email" placeholder="name@example.com" required />
        </div>
        <div class="form-group">
          <label for="reg-password">Password (min. 6 chars)</label>
          <input id="reg-password" class="form-control" type="password" minlength="6" placeholder="Minimum 6 characters" required />
        </div>
        <div class="form-group">
          <label for="reg-confirm-password">Confirm Password</label>
          <input id="reg-confirm-password" class="form-control" type="password" minlength="6" placeholder="Re-enter password" required />
        </div>
        <div class="form-group">
          <label for="reg-coach-code">The Coach Code (Optional — for Coach access only)</label>
          <input id="reg-coach-code" class="form-control" type="password" placeholder="Enter coach code if you are The Coach" />
        </div>
        <button class="btn btn-gold auth-submit" type="submit">Request Account</button>
        <div class="auth-footer-switch">
          <span>Already registered?</span>
          <button type="button" id="reg-to-login-btn" class="link-btn">Back to Sign In</button>
        </div>
      </form>

      <!-- 3. Forgot Password Form -->
      <form id="reset-form" novalidate style="display: none;">
        <div class="form-group">
          <label for="reset-email">Email</label>
          <input id="reset-email" class="form-control" type="email" placeholder="Enter your registered email" required />
        </div>
        <button class="btn btn-gold auth-submit" type="submit">Send Reset Link</button>
        <div class="auth-footer-switch">
          <span>Remembered password?</span>
          <button type="button" id="reset-to-login-btn" class="link-btn">Back to Sign In</button>
        </div>
      </form>

      <div id="auth-feedback" class="feedback"></div>
    </div>
  </section>

  <!-- PROTECTED PORTAL (Strictly wiped and hidden until authenticated + approved) -->
  <main id="portal-shell"></main>

  <!-- Immediate Theme & Mode Switch Script -->
  <script>
    (function () {
      const themeBtn = document.getElementById("theme-toggle-btn");
      const feedbackEl = document.getElementById("auth-feedback");
      const authTitle = document.getElementById("auth-title");
      const authSubtitle = document.getElementById("auth-subtitle");

      const forms = {
        login: document.getElementById("login-form"),
        register: document.getElementById("register-form"),
        reset: document.getElementById("reset-form")
      };

      const headers = {
        login: { title: "Sign In", subtitle: "Sign in to access your account." },
        register: { title: "Create Account", subtitle: "Submit your details for account approval." },
        reset: { title: "Forgot Password", subtitle: "Enter your email to receive a password reset link." }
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

      window.__switchAuthMode = function (mode) {
        window.__clearAuthFeedback();
        Object.keys(forms).forEach(function (k) {
          forms[k].style.display = k === mode ? "block" : "none";
        });
        if (headers[mode]) {
          authTitle.textContent = headers[mode].title;
          authSubtitle.textContent = headers[mode].subtitle;
        }
      };

      document.getElementById("to-reset-btn").addEventListener("click", function () {
        window.__switchAuthMode("reset");
      });
      document.getElementById("to-register-btn").addEventListener("click", function () {
        window.__switchAuthMode("register");
      });
      document.getElementById("reg-to-login-btn").addEventListener("click", function () {
        window.__switchAuthMode("login");
      });
      document.getElementById("reset-to-login-btn").addEventListener("click", function () {
        window.__switchAuthMode("login");
      });
    })();
  </script>

  <!-- Firebase Auth & Realtime Database Logic -->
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
    const COACH_SECRET_CODE = "200867";

    const authGate = document.getElementById("auth-gate");
    const portalShell = document.getElementById("portal-shell");
    const logoutBtn = document.getElementById("logout-btn");

    let currentProfile = null;
    let activeUnsubscribers = [];

    function cleanupPortalListeners() {
      activeUnsubscribers.forEach((unsub) => {
        if (typeof unsub === "function") unsub();
      });
      activeUnsubscribers = [];
    }

    function lockPortalStrictly() {
      cleanupPortalListeners();
      currentProfile = null;
      portalShell.innerHTML = "";
      portalShell.style.display = "none";
      logoutBtn.style.display = "none";
      authGate.style.display = "flex";
    }

    function isCoachRole(role) {
      return role === "coach" || role === "admin" || role === "teacher";
    }

    function renderPortalMarkup(profile, user, isCoach) {
      portalShell.innerHTML = `
        <div class="welcome-banner">
          <div>
            <h2>Welcome, ${escapeHtml(profile.name || "Member")}</h2>
            <div class="welcome-meta">
              <span class="pill muted">${escapeHtml(user.email)}</span>
              <span class="pill muted">${escapeHtml(profile.school || "IGCSE / A-Level")}</span>
              <span class="pill muted">${escapeHtml(profile.grade || "")}</span>
              <span class="pill">${escapeHtml((profile.role || "student").toUpperCase())}</span>
            </div>
          </div>
        </div>

        <nav class="nav-pills" id="portal-nav">
          <button class="nav-pill active" data-view="lessons-view" type="button">Recorded Lessons</button>
          <button class="nav-pill" data-view="sessions-view" type="button">Live Sessions</button>
          <button class="nav-pill" data-view="homework-view" type="button">Homework & Grades</button>
          ${isCoach ? `<button class="nav-pill" data-view="admin-view" type="button">Coach Console</button>` : ""}
        </nav>

        <section id="lessons-view" class="section-view active">
          <div class="grid-2">
            <div class="card">
              <h3>Recorded Lessons</h3>
              <div id="lessons-list" class="list-stack"></div>
            </div>
            ${isCoach ? `
              <div class="card">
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
            ` : ""}
          </div>
        </section>

        <section id="sessions-view" class="section-view">
          <div class="grid-2">
            <div class="card">
              <h3>Upcoming Live Sessions</h3>
              <div id="sessions-list" class="list-stack"></div>
            </div>
            ${isCoach ? `
              <div class="card">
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
            ` : ""}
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

        ${isCoach ? `
          <section id="admin-view" class="section-view">
            <div class="card">
              <h3>Student Approval Queue</h3>
              <div id="users-approval-list" class="list-stack"></div>
            </div>
          </section>
        ` : ""}
      `;

      portalShell.querySelectorAll(".nav-pill").forEach((btn) => {
        btn.addEventListener("click", () => {
          portalShell.querySelectorAll(".nav-pill").forEach((b) => b.classList.remove("active"));
          btn.classList.add("active");
          const viewId = btn.getAttribute("data-view");
          portalShell.querySelectorAll(".section-view").forEach((sec) => {
            sec.classList.toggle("active", sec.id === viewId);
          });
        });
      });
    }

    function unlockPortal(profile, user) {
      cleanupPortalListeners();
      currentProfile = profile;
      const isCoach = isCoachRole(profile.role);

      authGate.style.display = "none";
      logoutBtn.style.display = "inline-flex";
      portalShell.style.display = "block";
      window.__clearAuthFeedback();

      renderPortalMarkup(profile, user, isCoach);
      bindPortalData(isCoach, user);
    }

    onAuthStateChanged(auth, async (user) => {
      if (!user) {
        lockPortalStrictly();
        return;
      }

      try {
        const snap = await get(ref(db, `${ROOT_PATH}/users/${user.uid}`));
        if (!snap.exists()) {
          await signOut(auth);
          lockPortalStrictly();
          window.__showAuthFeedback("No profile found for this account. Please create an account first.", "error");
          return;
        }

        const profile = snap.val();
        if (profile.status !== "approved") {
          await signOut(auth);
          lockPortalStrictly();
          window.__showAuthFeedback(
            `Your account is currently "${profile.status || "pending"}". Access remains locked until approved.`,
            "warning"
          );
          return;
        }

        unlockPortal(profile, user);
      } catch (_) {
        await signOut(auth);
        lockPortalStrictly();
        window.__showAuthFeedback("Could not verify account permissions.", "error");
      }
    });

    // Sign In
    document.getElementById("login-form").addEventListener("submit", async (e) => {
      e.preventDefault();
      window.__clearAuthFeedback();

      const email = document.getElementById("login-email").value.trim();
      const password = document.getElementById("login-password").value;

      if (!email || !password) {
        window.__showAuthFeedback("Please enter both email and password.", "error");
        return;
      }

      try {
        await signInWithEmailAndPassword(auth, email, password);
      } catch (_) {
        window.__showAuthFeedback("Invalid email or password.", "error");
      }
    });

    // Register: Coach if code === "200867", otherwise regular student
    document.getElementById("register-form").addEventListener("submit", async (e) => {
      e.preventDefault();
      window.__clearAuthFeedback();

      const name = document.getElementById("reg-name").value.trim();
      const school = document.getElementById("reg-school").value.trim();
      const grade = document.getElementById("reg-grade").value;
      const email = document.getElementById("reg-email").value.trim();
      const password = document.getElementById("reg-password").value;
      const confirmPassword = document.getElementById("reg-confirm-password").value;
      const coachCode = document.getElementById("reg-coach-code").value.trim();

      if (!name || !school || !grade || !email || !password || !confirmPassword) {
        window.__showAuthFeedback("Please fill out all required fields.", "error");
        return;
      }

      if (password.length < 6) {
        window.__showAuthFeedback("Password must be at least 6 characters.", "error");
        return;
      }

      if (password !== confirmPassword) {
        window.__showAuthFeedback("Passwords do not match.", "error");
        return;
      }

      const enteredCoachCode = coachCode.length > 0;
      const validCoachCode = coachCode === COACH_SECRET_CODE;
      const assignedRole = validCoachCode ? "coach" : "student";
      const assignedStatus = validCoachCode ? "approved" : "pending";

      try {
        const cred = await createUserWithEmailAndPassword(auth, email, password);
        await set(ref(db, `${ROOT_PATH}/users/${cred.user.uid}`), {
          uid: cred.user.uid,
          name,
          school,
          grade,
          email,
          role: assignedRole,
          status: assignedStatus,
          createdAt: Date.now()
        });

        e.target.reset();
        window.__switchAuthMode("login");

        if (validCoachCode) {
          window.__showAuthFeedback("Coach code verified! Registered as THE COACH.", "success");
        } else if (enteredCoachCode) {
          window.__showAuthFeedback(
            "Incorrect coach code — registered as a regular student instead. Waiting for approval before access.",
            "warning"
          );
        } else {
          window.__showAuthFeedback(
            "Registered as a regular student. Waiting for approval before signing in.",
            "warning"
          );
        }
      } catch (err) {
        window.__showAuthFeedback(err.message || "Could not register account.", "error");
      }
    });

    // Forgot Password
    document.getElementById("reset-form").addEventListener("submit", async (e) => {
      e.preventDefault();
      window.__clearAuthFeedback();

      const email = document.getElementById("reset-email").value.trim();
      if (!email) {
        window.__showAuthFeedback("Please enter your email address.", "error");
        return;
      }

      try {
        await sendPasswordResetEmail(auth, email);
        e.target.reset();
        window.__showAuthFeedback("Password reset link sent. Check your inbox or spam.", "success");
      } catch (_) {
        window.__showAuthFeedback("Could not send reset email.", "error");
      }
    });

    logoutBtn.addEventListener("click", async () => {
      await signOut(auth);
    });

    function bindPortalData(isCoach, user) {
      const lessonsRef = ref(db, `${ROOT_PATH}/lessons`);
      const unsubLessons = onValue(lessonsRef, (snap) => {
        const listEl = document.getElementById("lessons-list");
        if (!listEl) return;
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
      activeUnsubscribers.push(unsubLessons);

      const addLessonForm = document.getElementById("add-lesson-form");
      if (addLessonForm && isCoach) {
        addLessonForm.addEventListener("submit", async (e) => {
          e.preventDefault();
          const title = document.getElementById("lesson-title").value.trim();
          const topic = document.getElementById("lesson-topic").value.trim();
          const url = document.getElementById("lesson-url").value.trim();
          await push(lessonsRef, { title, topic, url, createdAt: Date.now() });
          e.target.reset();
        });
      }

      const sessionsRef = ref(db, `${ROOT_PATH}/sessions`);
      const unsubSessions = onValue(sessionsRef, (snap) => {
        const listEl = document.getElementById("sessions-list");
        if (!listEl) return;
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
      activeUnsubscribers.push(unsubSessions);

      const addSessionForm = document.getElementById("add-session-form");
      if (addSessionForm && isCoach) {
        addSessionForm.addEventListener("submit", async (e) => {
          e.preventDefault();
          const title = document.getElementById("session-title").value.trim();
          const time = document.getElementById("session-time").value;
          const link = document.getElementById("session-link").value.trim();
          await push(sessionsRef, { title, time, link, createdAt: Date.now() });
          e.target.reset();
        });
      }

      const hwRef = ref(db, `${ROOT_PATH}/homework`);
      const unsubHw = onValue(hwRef, (snap) => {
        const listEl = document.getElementById("homework-list");
        if (!listEl) return;
        const data = snap.val();
        if (!data) {
          listEl.innerHTML = `<div class="empty-state">No homework submissions yet.</div>`;
          return;
        }
        const rows = Object.entries(data)
          .reverse()
          .filter(([_, item]) => isCoach || item.studentUid === currentProfile?.uid)
          .map(([id, item]) => `
            <div class="item-box">
              <div class="item-top">
                <div class="item-title">${escapeHtml(item.title)}</div>
                <span class="pill">${item.grade ? `Grade: ${escapeHtml(item.grade)}` : "Pending Grade"}</span>
              </div>
              <div class="item-sub">By: ${escapeHtml(item.studentName || item.studentEmail || "Student")}</div>
              <p style="margin-top: 8px; font-size: 0.88rem;">${escapeHtml(item.notes)}</p>
              ${isCoach ? `
                <div class="row-actions">
                  <input class="form-control" style="max-width: 150px; padding: 6px 9px;" type="text" placeholder="Score / Grade" id="grade-input-${id}" value="${escapeAttr(item.grade || "")}" />
                  <button class="btn btn-gold btn-sm" data-save-grade="${id}" type="button">Save Grade</button>
                </div>
              ` : ""}
            </div>
          `)
          .join("");

        listEl.innerHTML = rows || `<div class="empty-state">You have not submitted homework yet.</div>`;

        listEl.querySelectorAll("[data-save-grade]").forEach((btn) => {
          btn.addEventListener("click", async () => {
            const hwId = btn.getAttribute("data-save-grade");
            const val = document.getElementById(`grade-input-${hwId}`).value.trim();
            await update(ref(db, `${ROOT_PATH}/homework/${hwId}`), { grade: val });
          });
        });
      });
      activeUnsubscribers.push(unsubHw);

      document.getElementById("submit-hw-form").addEventListener("submit", async (e) => {
        e.preventDefault();
        const title = document.getElementById("hw-title").value.trim();
        const notes = document.getElementById("hw-notes").value.trim();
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

      if (isCoach) {
        const usersRef = ref(db, `${ROOT_PATH}/users`);
        const unsubUsers = onValue(usersRef, (snap) => {
          const listEl = document.getElementById("users-approval-list");
          if (!listEl) return;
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
                    <div class="item-sub">${escapeHtml(u.email)} — ${escapeHtml(u.school || "")} (${escapeHtml(u.grade || "")})</div>
                  </div>
                  <span class="badge-status ${escapeAttr(u.status || "pending")}">${escapeHtml(u.status || "pending")}</span>
                </div>
                <div class="row-actions">
                  <button class="btn btn-gold btn-sm" data-user-status="${escapeAttr(u.uid)}" data-status="approved" type="button">Approve</button>
                  <button class="btn btn-danger btn-sm" data-user-status="${escapeAttr(u.uid)}" data-status="rejected" type="button">Reject</button>
                </div>
              </div>
            `)
            .join("");

          listEl.querySelectorAll("[data-user-status]").forEach((btn) => {
            btn.addEventListener("click", async () => {
              const uid = btn.getAttribute("data-user-status");
              const status = btn.getAttribute("data-status");
              await update(ref(db, `${ROOT_PATH}/users/${uid}`), { status });
            });
          });
        });
        activeUnsubscribers.push(unsubUsers);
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
