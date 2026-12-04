<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>THE COACH — Mathematics Academy</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        obsidian: '#0d0c12',
                        sidebar: '#13121a',
                        card: '#181722',
                        gold: {
                            300: '#FDE68A',
                            400: '#FBBF24',
                            500: '#F59E0B',
                            600: '#D97706',
                        },
                        periwinkle: '#8b84f7'
                    },
                    backgroundImage: {
                        'gold-gradient': 'linear-gradient(135deg, #FBBF24 0%, #D97706 100%)',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #0d0c12;
            color: #F4F4F5;
        }

        .glass-card {
            background: #181722;
            border: 1px solid rgba(255, 255, 255, 0.06);
            box-shadow: 0 8px 28px rgba(0, 0, 0, 0.35);
        }

        .sidebar-pill-active {
            background: linear-gradient(135deg, #8b84f7 0%, #736be6 100%);
            color: #ffffff !important;
            font-weight: 600;
            box-shadow: 0 4px 16px rgba(139, 132, 247, 0.28);
        }

        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #0d0c12;
        }
        ::-webkit-scrollbar-thumb {
            background: #272536;
            border-radius: 999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #8b84f7;
        }
    </style>
</head>
<body class="min-h-screen flex antialiased selection:bg-amber-500/30 selection:text-amber-200">

    <!-- Toast Container -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-[70] flex flex-col gap-2.5 pointer-events-none"></div>

    <!-- Mobile Backdrop -->
    <div id="sidebar-backdrop" onclick="toggleMobileSidebar(false)" class="fixed inset-0 z-40 bg-black/70 backdrop-blur-sm hidden lg:hidden"></div>

    <!-- ==================== FIXED LEFT SIDEBAR ==================== -->
    <aside id="left-sidebar" class="fixed inset-y-0 left-0 z-50 w-64 bg-sidebar border-r border-white/[0.06] flex flex-col transform -translate-x-full lg:translate-x-0 transition-transform duration-250 ease-out">
        <!-- Brand Header -->
        <div class="h-16 px-5 flex items-center justify-between border-b border-white/[0.06] shrink-0">
            <div class="flex items-center gap-3 cursor-pointer" onclick="switchTab('dashboard')">
                <div class="w-9 h-9 rounded-xl bg-gold-gradient flex items-center justify-center text-obsidian font-extrabold text-lg shadow-md shadow-amber-500/20">
                    ∑
                </div>
                <div>
                    <span class="font-extrabold tracking-wider text-sm text-white block leading-none">THE COACH</span>
                    <span class="text-[10px] font-mono text-amber-400/90 uppercase tracking-widest mt-1 block">Math Academy</span>
                </div>
            </div>
            <button onclick="toggleMobileSidebar(false)" class="lg:hidden p-1.5 rounded-lg text-zinc-400 hover:text-white">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
        </div>

        <!-- Navigation Menu (All 11 Items) -->
        <nav class="flex-1 overflow-y-auto px-3.5 py-4 space-y-1">
            <button onclick="switchTab('dashboard')" data-tab="dashboard" class="side-nav-btn w-full flex items-center gap-3.5 px-4 py-2.5 rounded-full text-sm text-zinc-400 hover:text-zinc-100 hover:bg-white/[0.04] transition-all">
                <i data-lucide="layout-grid" class="w-4 h-4 shrink-0"></i>
                <span>Dashboard</span>
            </button>

            <button onclick="switchTab('live')" data-tab="live" class="side-nav-btn w-full flex items-center justify-between px-4 py-2.5 rounded-full text-sm text-zinc-400 hover:text-zinc-100 hover:bg-white/[0.04] transition-all">
                <span class="flex items-center gap-3.5">
                    <i data-lucide="radio" class="w-4 h-4 shrink-0"></i>
                    <span>Live Sessions</span>
                </span>
                <span id="badge-live" class="text-[11px] font-mono opacity-75">0</span>
            </button>

            <button onclick="switchTab('recordings')" data-tab="recordings" class="side-nav-btn w-full flex items-center justify-between px-4 py-2.5 rounded-full text-sm text-zinc-400 hover:text-zinc-100 hover:bg-white/[0.04] transition-all">
                <span class="flex items-center gap-3.5">
                    <i data-lucide="play-circle" class="w-4 h-4 shrink-0"></i>
                    <span>Recordings</span>
                </span>
                <span id="badge-recordings" class="text-[11px] font-mono opacity-75">0</span>
            </button>

            <button onclick="switchTab('documents')" data-tab="documents" class="side-nav-btn w-full flex items-center justify-between px-4 py-2.5 rounded-full text-sm text-zinc-400 hover:text-zinc-100 hover:bg-white/[0.04] transition-all">
                <span class="flex items-center gap-3.5">
                    <i data-lucide="file-spreadsheet" class="w-4 h-4 shrink-0"></i>
                    <span>Documents & Sheets</span>
                </span>
                <span id="badge-documents" class="text-[11px] font-mono opacity-75">0</span>
            </button>

            <button onclick="switchTab('homework')" data-tab="homework" class="side-nav-btn w-full flex items-center justify-between px-4 py-2.5 rounded-full text-sm text-zinc-400 hover:text-zinc-100 hover:bg-white/[0.04] transition-all">
                <span class="flex items-center gap-3.5">
                    <i data-lucide="book-check" class="w-4 h-4 shrink-0"></i>
                    <span>Homework</span>
                </span>
                <span id="badge-homework" class="text-[11px] font-mono opacity-75">0</span>
            </button>

            <button onclick="switchTab('quizzes')" data-tab="quizzes" class="side-nav-btn w-full flex items-center justify-between px-4 py-2.5 rounded-full text-sm text-zinc-400 hover:text-zinc-100 hover:bg-white/[0.04] transition-all">
                <span class="flex items-center gap-3.5">
                    <i data-lucide="file-question" class="w-4 h-4 shrink-0"></i>
                    <span>Quizzes</span>
                </span>
                <span id="badge-quizzes" class="text-[11px] font-mono opacity-75">0</span>
            </button>

            <button onclick="switchTab('exams')" data-tab="exams" class="side-nav-btn w-full flex items-center justify-between px-4 py-2.5 rounded-full text-sm text-zinc-400 hover:text-zinc-100 hover:bg-white/[0.04] transition-all">
                <span class="flex items-center gap-3.5">
                    <i data-lucide="files" class="w-4 h-4 shrink-0"></i>
                    <span>Exams</span>
                </span>
                <span id="badge-exams" class="text-[11px] font-mono opacity-75">0</span>
            </button>

            <button onclick="switchTab('performance')" data-tab="performance" class="side-nav-btn w-full flex items-center gap-3.5 px-4 py-2.5 rounded-full text-sm text-zinc-400 hover:text-zinc-100 hover:bg-white/[0.04] transition-all">
                <i data-lucide="bar-chart-2" class="w-4 h-4 shrink-0"></i>
                <span>Performance</span>
            </button>

            <button onclick="switchTab('leaderboard')" data-tab="leaderboard" class="side-nav-btn w-full flex items-center gap-3.5 px-4 py-2.5 rounded-full text-sm text-zinc-400 hover:text-zinc-100 hover:bg-white/[0.04] transition-all">
                <i data-lucide="trophy" class="w-4 h-4 shrink-0"></i>
                <span>Leaderboard</span>
            </button>

            <button onclick="switchTab('session')" data-tab="session" class="side-nav-btn w-full flex items-center gap-3.5 px-4 py-2.5 rounded-full text-sm text-zinc-400 hover:text-zinc-100 hover:bg-white/[0.04] transition-all">
                <i data-lucide="book-open" class="w-4 h-4 shrink-0"></i>
                <span>Session</span>
            </button>

            <button onclick="switchTab('reports')" data-tab="reports" class="side-nav-btn w-full flex items-center justify-between px-4 py-2.5 rounded-full text-sm text-zinc-400 hover:text-zinc-100 hover:bg-white/[0.04] transition-all">
                <span class="flex items-center gap-3.5">
                    <i data-lucide="file-bar-chart" class="w-4 h-4 shrink-0"></i>
                    <span>Reports</span>
                </span>
                <span id="badge-reports" class="text-[11px] font-mono opacity-75">0</span>
            </button>
        </nav>

        <!-- Sidebar Bottom Account, Forgot Password & Backup Controls -->
        <div class="p-3.5 border-t border-white/[0.06] space-y-2 shrink-0">
            <div id="sidebar-account-card" class="p-2.5 rounded-2xl bg-white/[0.03] border border-white/[0.06] flex items-center justify-between gap-2">
                <div class="min-w-0">
                    <div id="sidebar-user-name" class="text-xs font-bold text-white truncate">Not Signed In</div>
                    <div id="sidebar-user-role" class="text-[10px] font-mono text-zinc-400 truncate">Guest / Sign in required</div>
                </div>
                <button onclick="openAuthModal('login')" class="px-2.5 py-1.5 rounded-lg bg-amber-500/15 text-amber-300 hover:bg-amber-500/25 text-[11px] font-semibold shrink-0">
                    Account
                </button>
            </div>

            <button onclick="openForgotPasswordModal()" class="w-full py-1.5 px-3 rounded-xl bg-white/[0.03] hover:bg-white/[0.07] text-[11px] text-zinc-300 flex items-center justify-center gap-1.5 transition">
                <i data-lucide="key-round" class="w-3.5 h-3.5 text-amber-400"></i> Forgot Password (thecoachigcse@gmail.com)
            </button>

            <div class="flex items-center gap-2">
                <button onclick="exportDataJSON()" title="Export Backup JSON" class="flex-1 py-2 px-2.5 rounded-xl bg-white/[0.04] hover:bg-white/[0.08] text-[11px] font-medium text-zinc-300 flex items-center justify-center gap-1.5 transition">
                    <i data-lucide="download" class="w-3.5 h-3.5 text-amber-400"></i> Backup
                </button>
                <label title="Restore Backup JSON" class="flex-1 py-2 px-2.5 rounded-xl bg-white/[0.04] hover:bg-white/[0.08] text-[11px] font-medium text-zinc-300 flex items-center justify-center gap-1.5 cursor-pointer transition">
                    <i data-lucide="upload" class="w-3.5 h-3.5 text-periwinkle"></i> Restore
                    <input type="file" accept=".json" onchange="importDataJSON(event)" class="hidden">
                </label>
            </div>
        </div>
    </aside>

    <!-- ==================== MAIN WORKSPACE AREA ==================== -->
    <div class="flex-1 lg:pl-64 flex flex-col min-w-0">

        <!-- Top Utility Header -->
        <header class="sticky top-0 z-30 h-16 bg-obsidian/85 backdrop-blur-xl border-b border-white/[0.06] px-4 sm:px-8 flex items-center justify-between gap-3">
            <div class="flex items-center gap-3 min-w-0">
                <button onclick="toggleMobileSidebar(true)" class="lg:hidden p-2 rounded-xl bg-white/[0.05] text-zinc-300 hover:text-white">
                    <i data-lucide="menu" class="w-5 h-5"></i>
                </button>
                <h1 id="page-title" class="text-base sm:text-lg font-bold text-white tracking-tight truncate">Dashboard</h1>
            </div>

            <!-- Right Controls: Report Issue + Account/Auth -->
            <div class="flex items-center gap-2 shrink-0">
                <button onclick="openIssueModal()" class="px-3 py-1.5 rounded-xl bg-rose-500/10 hover:bg-rose-500/20 border border-rose-500/25 text-rose-300 text-xs font-semibold flex items-center gap-1.5 transition">
                    <i data-lucide="flag" class="w-3.5 h-3.5"></i> <span class="hidden sm:inline">Report Issue</span>
                </button>

                <div id="header-auth-controls" class="flex items-center gap-2">
                    <button onclick="openAuthModal('login')" class="px-3.5 py-1.5 rounded-xl bg-gold-gradient text-obsidian text-xs font-bold">
                        Sign In / Sign Up
                    </button>
                </div>
            </div>
        </header>

        <!-- Dynamic Content Canvas -->
        <main class="flex-1 p-4 sm:p-8 max-w-7xl w-full mx-auto space-y-6">

            <!-- 1. DASHBOARD -->
            <section id="sec-dashboard" class="tab-section space-y-6">
                <div class="glass-card rounded-3xl p-6 sm:p-8 flex flex-col md:flex-row md:items-center justify-between gap-6 border border-white/[0.07]">
                    <div class="space-y-2">
                        <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/10 border border-amber-500/25 text-amber-400 text-xs font-mono">
                            THE COACH • MATHEMATICS MASTERY
                        </span>
                        <h2 class="text-2xl sm:text-3xl font-extrabold text-white">Welcome to THE COACH Academy.</h2>
                        <p class="text-sm text-zinc-400 max-w-2xl">
                            Coaches and teachers manage sessions, upload homework files, grade submissions, and publish auto-graded exams. Students get their own account, resources, and issue reporting.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2.5 shrink-0">
                        <button onclick="switchTab('homework')" class="px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs sm:text-sm flex items-center gap-2 shadow-lg shadow-amber-500/15">
                            <i data-lucide="book-check" class="w-4 h-4"></i> Homework
                        </button>
                        <button onclick="switchTab('live')" class="px-4 py-2.5 rounded-xl bg-white/[0.06] hover:bg-white/[0.1] text-white font-semibold text-xs sm:text-sm flex items-center gap-2 transition">
                            <i data-lucide="radio" class="w-4 h-4 text-periwinkle"></i> Live Sessions
                        </button>
                    </div>
                </div>

                <!-- Real-Time Counters -->
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
                    <div onclick="switchTab('live')" class="glass-card rounded-2xl p-5 cursor-pointer hover:border-amber-500/30 transition">
                        <div class="flex items-center justify-between text-zinc-400 text-xs mb-2">
                            <span>Live Sessions</span>
                            <i data-lucide="radio" class="w-4 h-4 text-amber-400"></i>
                        </div>
                        <div id="dash-count-live" class="text-2xl font-extrabold font-mono text-white">0</div>
                    </div>
                    <div onclick="switchTab('recordings')" class="glass-card rounded-2xl p-5 cursor-pointer hover:border-amber-500/30 transition">
                        <div class="flex items-center justify-between text-zinc-400 text-xs mb-2">
                            <span>Recordings</span>
                            <i data-lucide="play-circle" class="w-4 h-4 text-periwinkle"></i>
                        </div>
                        <div id="dash-count-recordings" class="text-2xl font-extrabold font-mono text-white">0</div>
                    </div>
                    <div onclick="switchTab('documents')" class="glass-card rounded-2xl p-5 cursor-pointer hover:border-amber-500/30 transition">
                        <div class="flex items-center justify-between text-zinc-400 text-xs mb-2">
                            <span>Sheets & Docs</span>
                            <i data-lucide="file-spreadsheet" class="w-4 h-4 text-emerald-400"></i>
                        </div>
                        <div id="dash-count-documents" class="text-2xl font-extrabold font-mono text-white">0</div>
                    </div>
                    <div onclick="switchTab('homework')" class="glass-card rounded-2xl p-5 cursor-pointer hover:border-amber-500/30 transition">
                        <div class="flex items-center justify-between text-zinc-400 text-xs mb-2">
                            <span>Homework Tasks</span>
                            <i data-lucide="book-check" class="w-4 h-4 text-rose-400"></i>
                        </div>
                        <div id="dash-count-homework" class="text-2xl font-extrabold font-mono text-white">0</div>
                    </div>
                </div>

                <!-- Quick Module Launchpad -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                    <div onclick="switchTab('quizzes')" class="glass-card rounded-2xl p-5 flex items-center justify-between cursor-pointer hover:border-white/15 transition">
                        <div>
                            <div class="text-xs text-zinc-400">Quizzes</div>
                            <div id="dash-count-quizzes" class="text-lg font-bold text-white mt-0.5">0 Created</div>
                        </div>
                        <i data-lucide="arrow-right" class="w-4 h-4 text-zinc-500"></i>
                    </div>
                    <div onclick="switchTab('exams')" class="glass-card rounded-2xl p-5 flex items-center justify-between cursor-pointer hover:border-white/15 transition">
                        <div>
                            <div class="text-xs text-zinc-400">Exams</div>
                            <div id="dash-count-exams" class="text-lg font-bold text-white mt-0.5">0 Graded</div>
                        </div>
                        <i data-lucide="arrow-right" class="w-4 h-4 text-zinc-500"></i>
                    </div>
                    <div onclick="switchTab('reports')" class="glass-card rounded-2xl p-5 flex items-center justify-between cursor-pointer hover:border-white/15 transition">
                        <div>
                            <div class="text-xs text-zinc-400">Reports & Issues</div>
                            <div id="dash-count-reports" class="text-lg font-bold text-white mt-0.5">0 Items</div>
                        </div>
                        <i data-lucide="arrow-right" class="w-4 h-4 text-zinc-500"></i>
                    </div>
                </div>
            </section>

            <!-- 2. LIVE SESSIONS -->
            <section id="sec-live" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Live Sessions</h2>
                        <p class="text-xs text-zinc-400">Schedule Zoom / Google Meet math lectures and share room links.</p>
                    </div>
                    <button onclick="openCreateModal('live')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2 self-start">
                        <i data-lucide="plus" class="w-4 h-4"></i> New Live Session
                    </button>
                </div>
                <div id="list-live" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5"></div>
            </section>

            <!-- 3. RECORDINGS -->
            <section id="sec-recordings" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Recordings</h2>
                        <p class="text-xs text-zinc-400">Add recorded lecture links (YouTube unlisted, Google Drive, Vimeo, or MP4).</p>
                    </div>
                    <button onclick="openCreateModal('recording')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2 self-start">
                        <i data-lucide="plus" class="w-4 h-4"></i> Add Recording
                    </button>
                </div>
                <div id="list-recordings" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5"></div>
            </section>

            <!-- 4. DOCUMENTS & SHEETS -->
            <section id="sec-documents" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Documents & Sheets</h2>
                        <p class="text-xs text-zinc-400">Upload PDFs, classified sheets, or Drive links for students to download.</p>
                    </div>
                    <button onclick="openCreateModal('document')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2 self-start">
                        <i data-lucide="plus" class="w-4 h-4"></i> Add Document / Sheet
                    </button>
                </div>
                <div id="list-documents" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5"></div>
            </section>

            <!-- 5. HOMEWORK, FILE UPLOAD & TEACHER GRADING -->
            <section id="sec-homework" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Homework</h2>
                        <p class="text-xs text-zinc-400">Teachers upload homework files & grade submissions; students submit work and view grades.</p>
                    </div>
                    <button onclick="openCreateModal('homework')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2 self-start">
                        <i data-lucide="plus" class="w-4 h-4"></i> Create Homework & Upload File
                    </button>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
                    <!-- Assignments Feed (7 cols) -->
                    <div class="lg:col-span-7 space-y-4">
                        <div id="list-homework" class="space-y-4"></div>
                    </div>

                    <!-- Student Homework Submit Box (5 cols) -->
                    <div class="lg:col-span-5 glass-card rounded-3xl p-6 border border-white/[0.08]">
                        <h3 class="font-bold text-white text-base mb-1">Submit Homework</h3>
                        <p class="text-xs text-zinc-400 mb-4">Attach your solution file or write your notes for teacher grading.</p>

                        <form id="hw-submit-form" onsubmit="submitStudentHomework(event)" class="space-y-3.5">
                            <div>
                                <label class="block text-xs text-zinc-300 mb-1">Student Name</label>
                                <input type="text" id="sub-student-name" required placeholder="Student full name" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white focus:outline-none focus:border-periwinkle">
                            </div>
                            <div>
                                <label class="block text-xs text-zinc-300 mb-1">Select Homework</label>
                                <select id="sub-hw-select" required class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white focus:outline-none focus:border-periwinkle"></select>
                            </div>
                            <div>
                                <label class="block text-xs text-zinc-300 mb-1">Attach Solution File (PDF / Image)</label>
                                <input type="file" id="sub-hw-file" accept=".pdf,.png,.jpg,.jpeg" class="w-full text-xs text-zinc-400 file:mr-3 file:py-2 file:px-3.5 file:rounded-xl file:border-0 file:text-xs file:font-semibold file:bg-white/10 file:text-white hover:file:bg-white/15 cursor-pointer">
                            </div>
                            <div>
                                <label class="block text-xs text-zinc-300 mb-1">Solution Notes / Link</label>
                                <textarea id="sub-hw-link" rows="2" placeholder="Write notes or paste link..." class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white focus:outline-none focus:border-periwinkle"></textarea>
                            </div>
                            <button type="submit" class="w-full py-2.5 rounded-xl sidebar-pill-active text-sm font-semibold transition">
                                Submit Homework
                            </button>
                        </form>
                    </div>
                </div>

                <!-- Submitted Homework Log with Teacher Grading -->
                <div class="glass-card rounded-3xl p-6 space-y-4">
                    <h3 class="font-bold text-white text-base">Student Submissions & Grades</h3>
                    <div id="list-submissions" class="space-y-3"></div>
                </div>
            </section>

            <!-- 6. QUIZZES -->
            <section id="sec-quizzes" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Quizzes</h2>
                        <p class="text-xs text-zinc-400">Timed topic quizzes, Google Forms links, or quick assessments.</p>
                    </div>
                    <button onclick="openCreateModal('quiz')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2 self-start">
                        <i data-lucide="plus" class="w-4 h-4"></i> Add Quiz
                    </button>
                </div>
                <div id="list-quizzes" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5"></div>
            </section>

            <!-- 7. EXAMS & AUTOMATIC GRADE CALCULATION -->
            <section id="sec-exams" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Exams & Auto-Calculated Grades</h2>
                        <p class="text-xs text-zinc-400">Upload/enter exam results to calculate percentages and letter grades (A*, A, B, C, D, U) automatically.</p>
                    </div>
                    <div class="flex flex-wrap gap-2">
                        <button onclick="openCreateModal('exam')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2">
                            <i data-lucide="plus" class="w-4 h-4"></i> Schedule / Upload Exam
                        </button>
                        <button onclick="openCreateModal('exam_result')" class="teacher-only px-4 py-2.5 rounded-xl bg-white/[0.08] hover:bg-white/[0.12] text-white font-semibold text-xs flex items-center gap-2">
                            <i data-lucide="calculator" class="w-4 h-4 text-amber-400"></i> Enter Student Exam Score
                        </button>
                    </div>
                </div>

                <!-- Scheduled / Uploaded Exams -->
                <div id="list-exams" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5"></div>

                <!-- Auto-Calculated Exam Grades Table -->
                <div class="glass-card rounded-3xl p-6 space-y-4">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                        <div>
                            <h3 class="font-bold text-white text-base">Graded Exam Results (Auto-Calculated Grades)</h3>
                            <p class="text-xs text-zinc-400">Grades dynamically adapt based on student scores and cohort performance.</p>
                        </div>
                    </div>
                    <div id="list-exam-results"></div>
                </div>
            </section>

            <!-- 8. PERFORMANCE -->
            <section id="sec-performance" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Performance</h2>
                        <p class="text-xs text-zinc-400">Track student scores across quizzes, homework, and mock exams.</p>
                    </div>
                    <button onclick="openCreateModal('performance')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2 self-start">
                        <i data-lucide="plus" class="w-4 h-4"></i> Record Grade
                    </button>
                </div>
                <div id="list-performance" class="glass-card rounded-3xl p-6"></div>
            </section>

            <!-- 9. LEADERBOARD -->
            <section id="sec-leaderboard" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Leaderboard</h2>
                        <p class="text-xs text-zinc-400">Rank top-performing students by total points earned.</p>
                    </div>
                    <button onclick="openCreateModal('leaderboard')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2 self-start">
                        <i data-lucide="plus" class="w-4 h-4"></i> Add Student Score
                    </button>
                </div>
                <div id="list-leaderboard" class="glass-card rounded-3xl p-6"></div>
            </section>

            <!-- 10. SESSION -->
            <section id="sec-session" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Session Log</h2>
                        <p class="text-xs text-zinc-400">Manage center/online study sessions, attendance, and topics covered.</p>
                    </div>
                    <button onclick="openCreateModal('session')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2 self-start">
                        <i data-lucide="plus" class="w-4 h-4"></i> Log Session
                    </button>
                </div>
                <div id="list-session" class="grid grid-cols-1 md:grid-cols-2 gap-5"></div>
            </section>

            <!-- 11. REPORTS & REPORTED ISSUES -->
            <section id="sec-reports" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Reports & Reported Issues</h2>
                        <p class="text-xs text-zinc-400">Progress reports, pending student approvals, and student-submitted issues.</p>
                    </div>
                    <div class="flex gap-2">
                        <button onclick="openIssueModal()" class="px-4 py-2.5 rounded-xl bg-rose-500/15 hover:bg-rose-500/25 text-rose-300 border border-rose-500/30 font-semibold text-xs flex items-center gap-1.5">
                            <i data-lucide="flag" class="w-3.5 h-3.5"></i> Report an Issue
                        </button>
                        <button onclick="openCreateModal('report')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2">
                            <i data-lucide="plus" class="w-4 h-4"></i> Create Report
                        </button>
                    </div>
                </div>

                <!-- Pending Student Approvals & Reported Issues Queue -->
                <div class="glass-card rounded-3xl p-6 space-y-4">
                    <h3 class="font-bold text-white text-base flex items-center gap-2">
                        <i data-lucide="alert-circle" class="w-4 h-4 text-rose-400"></i> Approvals & Reported Issues
                    </h3>
                    <div id="list-issues" class="space-y-3"></div>
                </div>

                <!-- Progress Reports -->
                <div id="list-reports" class="grid grid-cols-1 md:grid-cols-2 gap-5"></div>
            </section>

        </main>
    </div>

    <!-- ==================== UNIVERSAL CREATE MODAL ==================== -->
    <div id="create-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="glass-card rounded-3xl max-w-md w-full p-6 border border-white/10 relative max-h-[90vh] overflow-y-auto">
            <button onclick="closeCreateModal()" class="absolute top-5 right-5 w-8 h-8 rounded-xl bg-white/5 text-zinc-400 hover:text-white flex items-center justify-center">
                <i data-lucide="x" class="w-4 h-4"></i>
            </button>
            <h3 id="modal-title" class="text-lg font-bold text-white mb-4">Add Item</h3>
            <form id="modal-form" onsubmit="handleCreateSubmit(event)" class="space-y-3.5">
                <div id="modal-fields" class="space-y-3.5"></div>
                <div class="pt-2 flex gap-2.5">
                    <button type="button" onclick="closeCreateModal()" class="flex-1 py-2.5 rounded-xl bg-white/5 hover:bg-white/10 text-xs font-semibold text-zinc-300">Cancel</button>
                    <button type="submit" class="flex-1 py-2.5 rounded-xl bg-gold-gradient text-obsidian text-xs font-bold shadow-lg shadow-amber-500/15">Save & Publish</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ==================== AUTH MODAL (COACH vs STUDENT) ==================== -->
    <div id="auth-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="glass-card rounded-3xl max-w-md w-full p-6 border border-white/10 relative max-h-[90vh] overflow-y-auto space-y-5">
            <button onclick="closeAuthModal()" class="absolute top-5 right-5 w-8 h-8 rounded-xl bg-white/5 text-zinc-400 hover:text-white flex items-center justify-center">
                <i data-lucide="x" class="w-4 h-4"></i>
            </button>

            <div>
                <span class="text-[10px] font-mono uppercase tracking-widest text-amber-400">THE COACH ACCOUNT PORTAL</span>
                <h3 class="text-xl font-extrabold text-white mt-1">Sign In or Create Account</h3>
                <p class="text-xs text-zinc-400 mt-1">Coaches manage their school content and approve students; students select their school and await Coach approval.</p>
            </div>

            <div class="grid grid-cols-2 gap-2 p-1 rounded-xl bg-obsidian border border-white/10">
                <button type="button" id="auth-tab-login" onclick="switchAuthTab('login')" class="py-2 rounded-lg text-xs font-bold bg-amber-500 text-obsidian">Sign In</button>
                <button type="button" id="auth-tab-signup" onclick="switchAuthTab('signup')" class="py-2 rounded-lg text-xs font-semibold text-zinc-400 hover:text-white">Create Account</button>
            </div>

            <!-- Sign In Form -->
            <form id="auth-login-form" onsubmit="handleLogin(event)" class="space-y-3.5">
                <div>
                    <label class="block text-xs text-zinc-300 mb-1">Email Address</label>
                    <input id="login-email" type="email" required placeholder="you@example.com" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                </div>
                <div>
                    <label class="block text-xs text-zinc-300 mb-1">Password</label>
                    <input id="login-password" type="password" required placeholder="Enter password" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                </div>
                <div class="flex items-center justify-between text-xs">
                    <button type="button" onclick="closeAuthModal(); openForgotPasswordModal();" class="text-amber-400 hover:underline font-medium">
                        Forgot password?
                    </button>
                </div>
                <button type="submit" class="w-full py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs sm:text-sm">
                    Sign In
                </button>
            </form>

            <!-- Sign Up Form -->
            <form id="auth-signup-form" onsubmit="handleSignup(event)" class="space-y-3.5 hidden">
                <div>
                    <label class="block text-xs text-zinc-300 mb-1">Full Name / الاسم الكامل</label>
                    <input id="signup-name" type="text" required placeholder="Your full name" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                </div>
                <div>
                    <label class="block text-xs text-zinc-300 mb-1">Email Address / البريد الإلكتروني</label>
                    <input id="signup-email" type="email" required placeholder="you@example.com" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                </div>

                <!-- Coach Verification Toggle & Code Input -->
                <div class="p-3 rounded-2xl bg-obsidian border border-white/[0.07] space-y-2.5">
                    <div class="flex items-center justify-between gap-2">
                        <span id="signup-role-badge" class="text-xs font-mono text-zinc-300">
                            Mode: <strong class="text-periwinkle">Student Account</strong>
                        </span>
                        <button type="button" id="btn-are-you-coach" onclick="toggleCoachVerificationBox()" class="px-3 py-1.5 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-500/30 text-amber-300 text-xs font-bold transition">
                            Are you a coach? (هل أنت Coach؟)
                        </button>
                    </div>

                    <div id="coach-verify-box" class="hidden pt-2 border-t border-white/[0.06] space-y-2">
                        <label class="block text-xs text-amber-300">Enter Coach Password / كلمة سر الـ Coach</label>
                        <div class="flex gap-2">
                            <input id="signup-coach-password" type="password" placeholder="Enter coach code" class="flex-1 px-3 py-2 rounded-xl bg-sidebar border border-amber-500/30 text-sm text-white font-mono">
                            <button type="button" onclick="verifyCoachCode()" class="px-3.5 py-2 rounded-xl bg-gold-gradient text-obsidian text-xs font-bold shrink-0">
                                Verify
                            </button>
                        </div>
                        <p id="coach-verify-status" class="text-[11px] text-zinc-400">
                            Enter the Coach password to unlock Coach account creation.
                        </p>
                    </div>
                </div>

                <!-- Coach types school name; Student selects existing school -->
                <div id="signup-coach-school-wrap" class="hidden">
                    <label class="block text-xs text-amber-300 mb-1">School Name / اكتب اسم المدرسة (للـ Coach)</label>
                    <input id="signup-coach-school" type="text" placeholder="e.g., Cairo British School" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-amber-500/30 text-sm text-white">
                </div>

                <div id="signup-student-school-wrap">
                    <label class="block text-xs text-zinc-300 mb-1">Select School / اختر المدرسة</label>
                    <select id="signup-student-school" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                        <option value="">No schools added yet</option>
                    </select>
                    <p class="text-[11px] text-zinc-400 mt-1">
                        Account stays <strong class="text-amber-300">Pending Approval</strong> until a Coach of that school approves it.
                    </p>
                </div>

                <div>
                    <label class="block text-xs text-zinc-300 mb-1">Create Password / كلمة المرور</label>
                    <input id="signup-password" type="password" required minlength="6" placeholder="At least 6 characters" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                </div>
                <button type="submit" id="signup-submit-btn" class="w-full py-2.5 rounded-xl sidebar-pill-active text-sm font-semibold">
                    Request Student Account
                </button>
            </form>
        </div>
    </div>

    <!-- ==================== FORGOT PASSWORD MODAL (FROM thecoachigcse@gmail.com) ==================== -->
    <div id="forgot-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="glass-card rounded-3xl max-w-md w-full p-6 border border-white/10 relative max-h-[90vh] overflow-y-auto space-y-4">
            <button onclick="closeForgotPasswordModal()" class="absolute top-5 right-5 w-8 h-8 rounded-xl bg-white/5 text-zinc-400 hover:text-white flex items-center justify-center">
                <i data-lucide="x" class="w-4 h-4"></i>
            </button>
            <div>
                <span class="text-[10px] font-mono uppercase tracking-widest text-amber-400">SENDER: thecoachigcse@gmail.com</span>
                <h3 class="text-lg font-extrabold text-white mt-1">Forgot Password</h3>
                <p class="text-xs text-zinc-400 mt-1">Enter your account email to dispatch a password reset code directly to Gmail from <strong class="text-white">thecoachigcse@gmail.com</strong>.</p>
            </div>

            <form id="forgot-request-form" onsubmit="sendResetEmailFromCoach(event)" class="space-y-3">
                <div>
                    <label class="block text-xs text-zinc-300 mb-1">Account Email</label>
                    <input id="reset-email-input" type="email" required placeholder="student@example.com" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                </div>
                <button type="submit" class="w-full py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs sm:text-sm">
                    Send Reset Email to Gmail (from thecoachigcse@gmail.com)
                </button>
            </form>

            <!-- Reset Token Verification & New Password Step -->
            <div id="reset-confirm-box" class="hidden pt-3 border-t border-white/10 space-y-3">
                <div id="reset-email-preview" class="p-3 rounded-2xl bg-obsidian border border-amber-500/25 text-xs text-zinc-300 font-mono space-y-1"></div>
                <form onsubmit="completePasswordReset(event)" class="space-y-2.5">
                    <input id="reset-token-input" type="text" required placeholder="Enter Reset Code from Gmail" class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white font-mono">
                    <input id="reset-new-pass-input" type="password" required minlength="6" placeholder="New Password (min 6 chars)" class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <button type="submit" class="w-full py-2 rounded-xl sidebar-pill-active text-xs font-semibold">
                        Update Password Now
                    </button>
                </form>
            </div>

            <!-- Coach Email Gateway Settings (EmailJS / Backend Relay) -->
            <details class="pt-2 border-t border-white/10 text-xs">
                <summary class="cursor-pointer text-amber-300 font-semibold">Gmail Relay Settings (EmailJS / Webhook)</summary>
                <div class="mt-2.5 space-y-2">
                    <input id="cfg-emailjs-service" type="text" placeholder="EmailJS Service ID" class="w-full px-3 py-2 rounded-xl bg-obsidian border border-white/10 text-xs text-white font-mono">
                    <input id="cfg-emailjs-template" type="text" placeholder="EmailJS Template ID" class="w-full px-3 py-2 rounded-xl bg-obsidian border border-white/10 text-xs text-white font-mono">
                    <input id="cfg-emailjs-key" type="text" placeholder="EmailJS Public Key" class="w-full px-3 py-2 rounded-xl bg-obsidian border border-white/10 text-xs text-white font-mono">
                    <input id="cfg-relay-webhook" type="url" placeholder="Optional Backend Mailer Webhook URL" class="w-full px-3 py-2 rounded-xl bg-obsidian border border-white/10 text-xs text-white font-mono">
                    <button type="button" onclick="saveEmailGatewaySettings()" class="w-full py-2 rounded-xl bg-white/10 hover:bg-white/15 text-white font-semibold text-xs">
                        Save Mail Gateway Settings
                    </button>
                </div>
            </details>
        </div>
    </div>

    <!-- ==================== REPORT AN ISSUE MODAL ==================== -->
    <div id="issue-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="glass-card rounded-3xl max-w-md w-full p-6 border border-white/10 relative space-y-4">
            <button onclick="closeIssueModal()" class="absolute top-5 right-5 w-8 h-8 rounded-xl bg-white/5 text-zinc-400 hover:text-white flex items-center justify-center">
                <i data-lucide="x" class="w-4 h-4"></i>
            </button>
            <div>
                <h3 class="text-lg font-bold text-white">Report an Issue</h3>
                <p class="text-xs text-zinc-400 mt-1">Flag an exam score, homework grade, link, or technical issue for the teacher.</p>
            </div>
            <form onsubmit="submitIssueReport(event)" class="space-y-3">
                <input id="issue-reporter" type="text" required placeholder="Your Name" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                <select id="issue-category" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <option value="Exam Grade / Boundary">Exam Grade / Boundary</option>
                    <option value="Homework Grade / File">Homework Grade / File</option>
                    <option value="Live Session / Recording">Live Session / Recording</option>
                    <option value="Account / Other">Account / Other</option>
                </select>
                <input id="issue-subject" type="text" required placeholder="Subject / Exam or Sheet Name" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                <textarea id="issue-details" rows="3" required placeholder="Describe the issue clearly..." class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white"></textarea>
                <button type="submit" class="w-full py-2.5 rounded-xl bg-rose-500 text-white font-bold text-xs sm:text-sm">
                    Submit Issue to Teacher
                </button>
            </form>
        </div>
    </div>

    <!-- ==================== FIREBASE REALTIME DATABASE BRIDGE ==================== -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-app.js";
        import { getDatabase, ref, set, onValue } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-database.js";

        const firebaseConfig = {
            databaseURL: "https://the-coach-2d97a-default-rtdb.firebaseio.com/"
        };

        const app = initializeApp(firebaseConfig);
        const rtdb = getDatabase(app);
        const academyRef = ref(rtdb, 'the_coach_academy');

        let skipNextRemoteSync = false;

        window.syncToFirebaseRealtime = function(payload) {
            skipNextRemoteSync = true;
            const sanitized = JSON.parse(JSON.stringify(payload || {}));
            set(academyRef, sanitized).catch((err) => {
                console.error("Firebase Realtime sync error:", err);
            });
        };

        onValue(academyRef, (snapshot) => {
            if (skipNextRemoteSync) {
                skipNextRemoteSync = false;
                return;
            }
            const remoteVal = snapshot.val();
            if (remoteVal && typeof remoteVal === 'object' && typeof window.applyRemoteAcademyData === 'function') {
                window.applyRemoteAcademyData(remoteVal);
            }
        });
    </script>

    <!-- ==================== APPLICATION SCRIPT ==================== -->
    <script>
        const STORAGE_KEY = 'the_coach_math_academy_v2';
        const COACH_SENDER_EMAIL = 'thecoachigcse@gmail.com';
        const COACH_ACCESS_CODE = '200867';
        const DEFAULT_TEACHER_CODE = COACH_ACCESS_CODE;
        let coachVerifiedForSignup = false;

        // Clean Empty Initial State (Zero Fake Students, Exams, or Dummy Records)
        const defaultData = {
            currentUser: null, // { id, name, email, role: 'teacher' | 'coach' | 'student', school, status }
            schools: [], // School names created by coaches
            users: [], // { id, name, email, role, school, status: 'approved' | 'pending', password }
            pendingResets: {}, // email -> { code, createdAt }
            settings: {
                emailjsService: '',
                emailjsTemplate: '',
                emailjsKey: '',
                relayWebhook: '',
                teacherCode: DEFAULT_TEACHER_CODE
            },
            live: [],
            recordings: [],
            documents: [],
            homework: [], // { id, school, title, topic, dueDate, maxScore, instructions, fileName, fileUrl }
            submissions: [], // { id, school, hwId, hwTitle, studentName, attachment, notes, submittedAt, adjustedGrade, teacherFeedback }
            quizzes: [],
            exams: [],
            examResults: [], // { id, school, student, examTitle, score, total, percentage, autoGrade }
            performance: [],
            leaderboard: [],
            session: [],
            reports: [],
            issues: [] // { id, school, reporter, category, subject, details, status, createdAt }
        };

        function normalizeAcademyPayload(parsed) {
            const base = structuredClone(defaultData);
            const merged = {
                ...base,
                ...(parsed || {}),
                settings: { ...base.settings, ...((parsed && parsed.settings) || {}) }
            };
            const arrayKeys = [
                'schools', 'users', 'live', 'recordings', 'documents',
                'homework', 'submissions', 'quizzes', 'exams', 'examResults',
                'performance', 'leaderboard', 'session', 'reports', 'issues'
            ];
            arrayKeys.forEach((k) => {
                if (!Array.isArray(merged[k])) {
                    merged[k] = merged[k] && typeof merged[k] === 'object' ? Object.values(merged[k]) : [];
                }
            });
            if (!merged.pendingResets || typeof merged.pendingResets !== 'object') {
                merged.pendingResets = {};
            }
            return merged;
        }

        let db = loadData();
        let activeTab = 'dashboard';
        let currentModalType = null;

        function loadData() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (!raw) return structuredClone(defaultData);
                return normalizeAcademyPayload(JSON.parse(raw));
            } catch (e) {
                return structuredClone(defaultData);
            }
        }

        window.applyRemoteAcademyData = function(remoteVal) {
            const localSessionUser = db.currentUser;
            db = normalizeAcademyPayload(remoteVal);
            if (!db.currentUser && localSessionUser) {
                db.currentUser = localSessionUser;
            }
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(db));
            } catch (_) {}
            renderAll();
        };

        function saveData() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(db));
            } catch (_) {}
            if (typeof window.syncToFirebaseRealtime === 'function') {
                window.syncToFirebaseRealtime(db);
            }
            renderAll();
        }

        function isTeacher() {
            return db.currentUser && (db.currentUser.role === 'teacher' || db.currentUser.role === 'coach') && db.currentUser.status !== 'pending';
        }

        function getActiveSchool() {
            return db.currentUser?.school || '';
        }

        function registerSchoolIfNeeded(schoolName) {
            const clean = (schoolName || '').trim();
            if (!clean) return '';
            const exists = db.schools.some(s => s.toLowerCase() === clean.toLowerCase());
            if (!exists) {
                db.schools.push(clean);
            }
            return db.schools.find(s => s.toLowerCase() === clean.toLowerCase()) || clean;
        }

        function populateSchoolDropdowns() {
            const studentSel = document.getElementById('signup-student-school');
            if (studentSel) {
                if (!db.schools.length) {
                    studentSel.innerHTML = `<option value="">No schools added yet</option>`;
                } else {
                    studentSel.innerHTML = `<option value="">-- Choose your school --</option>` +
                        db.schools.map(s => `<option value="${escapeHTML(s)}">${escapeHTML(s)}</option>`).join('');
                }
            }
        }

        function syncSignupSchoolInputs() {
            const coachWrap = document.getElementById('signup-coach-school-wrap');
            const studentWrap = document.getElementById('signup-student-school-wrap');
            const submitBtn = document.getElementById('signup-submit-btn');
            populateSchoolDropdowns();

            if (coachVerifiedForSignup) {
                if (coachWrap) coachWrap.classList.remove('hidden');
                if (studentWrap) studentWrap.classList.add('hidden');
                if (submitBtn) submitBtn.textContent = 'Create Coach Account';
            } else {
                if (coachWrap) coachWrap.classList.add('hidden');
                if (studentWrap) studentWrap.classList.remove('hidden');
                if (submitBtn) submitBtn.textContent = 'Request Student Account';
            }
        }

        // ==================== AUTHENTICATION & FORGOT PASSWORD ====================
        function openAuthModal(mode = 'login') {
            switchAuthTab(mode);
            const m = document.getElementById('auth-modal');
            m.classList.remove('hidden');
            m.classList.add('flex');
        }

        function closeAuthModal() {
            const m = document.getElementById('auth-modal');
            m.classList.add('hidden');
            m.classList.remove('flex');
        }

        function switchAuthTab(mode) {
            const loginForm = document.getElementById('auth-login-form');
            const signupForm = document.getElementById('auth-signup-form');
            const tabLogin = document.getElementById('auth-tab-login');
            const tabSignup = document.getElementById('auth-tab-signup');

            if (mode === 'login') {
                loginForm.classList.remove('hidden');
                signupForm.classList.add('hidden');
                tabLogin.className = 'py-2 rounded-lg text-xs font-bold bg-amber-500 text-obsidian';
                tabSignup.className = 'py-2 rounded-lg text-xs font-semibold text-zinc-400 hover:text-white';
            } else {
                loginForm.classList.add('hidden');
                signupForm.classList.remove('hidden');
                tabSignup.className = 'py-2 rounded-lg text-xs font-bold sidebar-pill-active';
                tabLogin.className = 'py-2 rounded-lg text-xs font-semibold text-zinc-400 hover:text-white';
                resetCoachSignupState();
            }
        }

        function resetCoachSignupState() {
            coachVerifiedForSignup = false;
            const box = document.getElementById('coach-verify-box');
            const input = document.getElementById('signup-coach-password');
            const status = document.getElementById('coach-verify-status');
            const badge = document.getElementById('signup-role-badge');
            const coachBtn = document.getElementById('btn-are-you-coach');

            if (box) box.classList.add('hidden');
            if (input) input.value = '';
            if (status) {
                status.className = 'text-[11px] text-zinc-400';
                status.textContent = 'Enter the Coach password to unlock Coach account creation.';
            }
            if (badge) {
                badge.innerHTML = 'Mode: <strong class="text-periwinkle">Student Account</strong>';
            }
            if (coachBtn) {
                coachBtn.textContent = 'Are you a coach? (هل أنت Coach؟)';
            }
            syncSignupSchoolInputs();
        }

        function toggleCoachVerificationBox() {
            if (coachVerifiedForSignup) {
                resetCoachSignupState();
                showToast('Switched back to Student Account request.');
                return;
            }
            const box = document.getElementById('coach-verify-box');
            box.classList.toggle('hidden');
            const input = document.getElementById('signup-coach-password');
            if (!box.classList.contains('hidden') && input) {
                input.focus();
            }
        }

        function verifyCoachCode() {
            const input = document.getElementById('signup-coach-password');
            const status = document.getElementById('coach-verify-status');
            const badge = document.getElementById('signup-role-badge');
            const coachBtn = document.getElementById('btn-are-you-coach');

            const entered = (input?.value || '').trim();
            if (entered === COACH_ACCESS_CODE) {
                coachVerifiedForSignup = true;
                status.className = 'text-[11px] text-emerald-400 font-semibold';
                status.textContent = 'Verified! Write your school name below to create a Coach account.';
                badge.innerHTML = 'Mode: <strong class="text-amber-400">Coach Account (Unlocked)</strong>';
                coachBtn.textContent = 'Switch to Student';
                syncSignupSchoolInputs();
                showToast('Coach verification successful! Enter your school name.');
            } else {
                coachVerifiedForSignup = false;
                syncSignupSchoolInputs();
                status.className = 'text-[11px] text-rose-400 font-semibold';
                status.textContent = 'Wrong Coach password! Please try again.';
                showToast('Incorrect Coach password.');
            }
        }

        function handleSignup(e) {
            e.preventDefault();
            const name = document.getElementById('signup-name').value.trim();
            const email = document.getElementById('signup-email').value.trim().toLowerCase();
            const password = document.getElementById('signup-password').value;

            const coachInputVal = (document.getElementById('signup-coach-password')?.value || '').trim();
            const coachBoxOpen = !document.getElementById('coach-verify-box')?.classList.contains('hidden');
            if (!coachVerifiedForSignup && coachBoxOpen && coachInputVal.length > 0) {
                if (coachInputVal === COACH_ACCESS_CODE) {
                    coachVerifiedForSignup = true;
                    syncSignupSchoolInputs();
                } else {
                    const status = document.getElementById('coach-verify-status');
                    if (status) {
                        status.className = 'text-[11px] text-rose-400 font-semibold';
                        status.textContent = 'Wrong Coach password! Fix it or close Coach mode to request a Student account.';
                    }
                    showToast('Incorrect Coach password.');
                    return;
                }
            }

            if (db.users.some(u => u.email === email)) {
                showToast('An account with this email already exists.');
                return;
            }

            if (coachVerifiedForSignup) {
                const rawSchool = (document.getElementById('signup-coach-school')?.value || '').trim();
                if (!rawSchool) {
                    showToast('Please type the school name for your Coach account.');
                    return;
                }
                const school = registerSchoolIfNeeded(rawSchool);
                const newCoach = {
                    id: 'usr-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
                    name,
                    email,
                    role: 'coach',
                    school,
                    status: 'approved',
                    password
                };
                db.users.push(newCoach);
                db.currentUser = { id: newCoach.id, name: newCoach.name, email: newCoach.email, role: 'coach', school, status: 'approved' };
                resetCoachSignupState();
                saveData();
                closeAuthModal();
                showToast(`Coach account created for ${school}!`);
                return;
            }

            const selectedSchool = (document.getElementById('signup-student-school')?.value || '').trim();
            if (!selectedSchool) {
                showToast('Please select a school first. A Coach must add the school before students can select it.');
                return;
            }

            const pendingStudent = {
                id: 'usr-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
                name,
                email,
                role: 'student',
                school: selectedSchool,
                status: 'pending',
                password
            };

            db.users.push(pendingStudent);
            resetCoachSignupState();
            saveData();
            closeAuthModal();
            showToast(`Account requested for ${selectedSchool}! Waiting for a Coach of ${selectedSchool} to approve.`);
        }

        function approveStudentAccount(userId) {
            if (!isTeacher()) return;
            const u = db.users.find(item => item.id === userId);
            if (!u) return;
            if (u.school.toLowerCase() !== getActiveSchool().toLowerCase()) {
                showToast('You can only approve students for your own school.');
                return;
            }
            u.status = 'approved';
            saveData();
            showToast(`${u.name} approved for ${u.school}!`);
        }

        function rejectStudentAccount(userId) {
            if (!isTeacher()) return;
            const u = db.users.find(item => item.id === userId);
            if (!u) return;
            if (u.school.toLowerCase() !== getActiveSchool().toLowerCase()) {
                showToast('You can only manage students for your own school.');
                return;
            }
            db.users = db.users.filter(item => item.id !== userId);
            saveData();
            showToast('Student request removed.');
        }

        function handleLogin(e) {
            e.preventDefault();
            const email = document.getElementById('login-email').value.trim().toLowerCase();
            const password = document.getElementById('login-password').value;

            const user = db.users.find(u => u.email === email && u.password === password);
            if (!user) {
                showToast('Invalid email or password. Use Forgot Password if needed.');
                return;
            }

            if (user.role === 'student' && user.status === 'pending') {
                showToast(`Your account for ${user.school} is still pending approval by a Coach of that school.`);
                return;
            }

            db.currentUser = {
                id: user.id,
                name: user.name,
                email: user.email,
                role: user.role,
                school: user.school || '',
                status: user.status || 'approved'
            };
            if (user.role === 'student') {
                const subNameInput = document.getElementById('sub-student-name');
                if (subNameInput) subNameInput.value = user.name;
            }
            saveData();
            closeAuthModal();
            showToast(`Signed in as ${user.name} (${user.school || 'No School'})`);
        }

        function logoutUser() {
            db.currentUser = null;
            saveData();
            showToast('Signed out.');
        }

        function openForgotPasswordModal() {
            const m = document.getElementById('forgot-modal');
            document.getElementById('reset-confirm-box').classList.add('hidden');
            document.getElementById('cfg-emailjs-service').value = db.settings.emailjsService || '';
            document.getElementById('cfg-emailjs-template').value = db.settings.emailjsTemplate || '';
            document.getElementById('cfg-emailjs-key').value = db.settings.emailjsKey || '';
            document.getElementById('cfg-relay-webhook').value = db.settings.relayWebhook || '';
            m.classList.remove('hidden');
            m.classList.add('flex');
        }

        function closeForgotPasswordModal() {
            const m = document.getElementById('forgot-modal');
            m.classList.add('hidden');
            m.classList.remove('flex');
        }

        function saveEmailGatewaySettings() {
            db.settings.emailjsService = document.getElementById('cfg-emailjs-service').value.trim();
            db.settings.emailjsTemplate = document.getElementById('cfg-emailjs-template').value.trim();
            db.settings.emailjsKey = document.getElementById('cfg-emailjs-key').value.trim();
            db.settings.relayWebhook = document.getElementById('cfg-relay-webhook').value.trim();
            saveData();
            showToast('Gmail relay settings saved.');
        }

        async function sendResetEmailFromCoach(e) {
            e.preventDefault();
            const email = document.getElementById('reset-email-input').value.trim().toLowerCase();
            const code = String(Math.floor(100000 + Math.random() * 900000));

            db.pendingResets[email] = {
                code,
                createdAt: new Date().toLocaleTimeString()
            };
            saveData();

            let sentToGmail = false;
            let statusMsg = `Configure EmailJS or Backend Mailer Webhook below so the code is sent directly to ${email}'s Gmail inbox (never shown in-app).`;

            if (db.settings.relayWebhook) {
                try {
                    const res = await fetch(db.settings.relayWebhook, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({
                            from_email: COACH_SENDER_EMAIL,
                            to_email: email,
                            reset_code: code,
                            subject: 'THE COACH Password Reset Code'
                        })
                    });
                    if (res.ok) {
                        sentToGmail = true;
                        statusMsg = `Reset code sent to ${email} via mail relay from ${COACH_SENDER_EMAIL}. Check the recipient's Gmail inbox/spam.`;
                    }
                } catch (_) {
                    statusMsg = `Could not reach mail relay webhook. Check your webhook URL or EmailJS config.`;
                }
            } else if (db.settings.emailjsService && db.settings.emailjsTemplate && db.settings.emailjsKey) {
                try {
                    const res = await fetch('https://api.emailjs.com/api/v1.0/email/send', {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({
                            service_id: db.settings.emailjsService,
                            template_id: db.settings.emailjsTemplate,
                            user_id: db.settings.emailjsKey,
                            template_params: {
                                from_email: COACH_SENDER_EMAIL,
                                to_email: email,
                                reset_code: code
                            }
                        })
                    });
                    if (res.ok) {
                        sentToGmail = true;
                        statusMsg = `Reset code sent to ${email} from ${COACH_SENDER_EMAIL}. Check the recipient's Gmail inbox/spam.`;
                    }
                } catch (_) {
                    statusMsg = `EmailJS request failed. Verify Service ID, Template ID, and Public Key.`;
                }
            }

            const confirmBox = document.getElementById('reset-confirm-box');
            const previewEl = document.getElementById('reset-email-preview');
            previewEl.innerHTML = `
                <div><span class="text-zinc-400">From:</span> <span class="text-amber-300">${COACH_SENDER_EMAIL}</span></div>
                <div><span class="text-zinc-400">Recipient Gmail:</span> <span class="text-white">${escapeHTML(email)}</span></div>
                <div class="text-[11px] ${sentToGmail ? 'text-emerald-400' : 'text-amber-300'} pt-1">${escapeHTML(statusMsg)}</div>
            `;
            document.getElementById('reset-token-input').value = '';
            confirmBox.classList.remove('hidden');
            showToast(sentToGmail ? `Reset code sent to ${email}'s Gmail` : 'Configure Gmail relay to deliver code to Gmail');
        }

        function completePasswordReset(e) {
            e.preventDefault();
            const email = document.getElementById('reset-email-input').value.trim().toLowerCase();
            const code = document.getElementById('reset-token-input').value.trim();
            const newPass = document.getElementById('reset-new-pass-input').value;

            const pending = db.pendingResets[email];
            if (!pending || pending.code !== code) {
                showToast('Invalid reset code. Enter the code sent to Gmail.');
                return;
            }

            const userIdx = db.users.findIndex(u => u.email === email);
            if (userIdx === -1) {
                showToast('No account found with this email.');
                return;
            }
            db.users[userIdx].password = newPass;

            delete db.pendingResets[email];
            saveData();
            closeForgotPasswordModal();
            showToast('Password updated! You can now sign in with your new password.');
            openAuthModal('login');
        }

        // ==================== SIDEBAR & NAVIGATION ====================
        function switchTab(tab) {
            activeTab = tab;
            document.querySelectorAll('.tab-section').forEach(el => el.classList.add('hidden'));
            const target = document.getElementById(`sec-${tab}`);
            if (target) target.classList.remove('hidden');

            const titles = {
                dashboard: 'Dashboard',
                live: 'Live Sessions',
                recordings: 'Recordings',
                documents: 'Documents & Sheets',
                homework: 'Homework',
                quizzes: 'Quizzes',
                exams: 'Exams',
                performance: 'Performance',
                leaderboard: 'Leaderboard',
                session: 'Session',
                reports: 'Reports'
            };
            document.getElementById('page-title').textContent = titles[tab] || 'Dashboard';

            document.querySelectorAll('.side-nav-btn').forEach(btn => {
                if (btn.dataset.tab === tab) {
                    btn.classList.add('sidebar-pill-active');
                    btn.classList.remove('text-zinc-400', 'hover:bg-white/[0.04]');
                } else {
                    btn.classList.remove('sidebar-pill-active');
                    btn.classList.add('text-zinc-400', 'hover:bg-white/[0.04]');
                }
            });

            toggleMobileSidebar(false);
        }

        function toggleMobileSidebar(open) {
            const sidebar = document.getElementById('left-sidebar');
            const backdrop = document.getElementById('sidebar-backdrop');
            if (open) {
                sidebar.classList.remove('-translate-x-full');
                backdrop.classList.remove('hidden');
            } else {
                sidebar.classList.add('-translate-x-full');
                backdrop.classList.add('hidden');
            }
        }

        function applyRolePermissionsUI() {
            const teacher = isTeacher();
            document.querySelectorAll('.teacher-only').forEach(el => {
                if (teacher) el.classList.remove('hidden');
                else el.classList.add('hidden');
            });

            const nameEl = document.getElementById('sidebar-user-name');
            const roleEl = document.getElementById('sidebar-user-role');
            const authHeader = document.getElementById('header-auth-controls');

            if (db.currentUser) {
                const isCoachUser = db.currentUser.role === 'coach' || db.currentUser.role === 'teacher';
                nameEl.textContent = db.currentUser.name;
                roleEl.textContent = `${isCoachUser ? 'Coach' : 'Student'} • ${db.currentUser.school || 'No School'}`;
                authHeader.innerHTML = `
                    <span class="hidden md:inline text-xs font-mono text-amber-300">${escapeHTML(db.currentUser.school || '')}</span>
                    <button onclick="openAuthModal('login')" class="px-3 py-1.5 rounded-xl bg-white/[0.05] hover:bg-white/[0.1] text-xs font-semibold text-zinc-200">
                        Switch Account
                    </button>
                    <button onclick="logoutUser()" class="px-3 py-1.5 rounded-xl bg-white/[0.06] hover:bg-white/[0.12] text-xs font-semibold text-zinc-200">
                        Sign Out
                    </button>
                `;
            } else {
                nameEl.textContent = 'Not Signed In';
                roleEl.textContent = 'Sign in as Coach or Student';
                authHeader.innerHTML = `
                    <button onclick="openAuthModal('login')" class="px-3.5 py-1.5 rounded-xl bg-gold-gradient text-obsidian text-xs font-bold">
                        Sign In / Sign Up
                    </button>
                `;
            }
        }

        // ==================== AUTOMATIC EXAM GRADE CALCULATION ====================
        function calculateLetterGrade(pct, allPercentages = []) {
            const avg = allPercentages.length
                ? allPercentages.reduce((a, b) => a + b, 0) / allPercentages.length
                : 75;
            const topCut = avg >= 82 ? 92 : 90;
            const aCut = avg >= 82 ? 82 : 80;
            const bCut = 70;
            const cCut = 60;
            const dCut = 50;

            if (pct >= topCut) return 'A*';
            if (pct >= aCut) return 'A';
            if (pct >= bCut) return 'B';
            if (pct >= cCut) return 'C';
            if (pct >= dCut) return 'D';
            return 'U';
        }

        function recalculateAllExamGrades() {
            if (!db.examResults.length) return;
            const bySchool = {};
            db.examResults.forEach(r => {
                const key = (r.school || '').toLowerCase();
                if (!bySchool[key]) bySchool[key] = [];
                bySchool[key].push((Number(r.score) / Number(r.total)) * 100);
            });
            db.examResults = db.examResults.map(r => {
                const pct = Math.round(((Number(r.score) / Number(r.total)) * 100) * 10) / 10;
                const cohort = bySchool[(r.school || '').toLowerCase()] || [pct];
                return {
                    ...r,
                    percentage: pct,
                    autoGrade: calculateLetterGrade(pct, cohort)
                };
            });
        }

        // ==================== EMPTY STATE & DELETE HELPERS ====================
        function emptyStateHTML(icon, title, subtitle, modalType) {
            const addBtn = isTeacher() && modalType
                ? `<button onclick="openCreateModal('${modalType}')" class="mt-4 px-4 py-2 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs inline-flex items-center gap-1.5">
                        <i data-lucide="plus" class="w-4 h-4"></i> Add Now
                   </button>`
                : '';
            return `
                <div class="col-span-full glass-card rounded-3xl p-10 text-center flex flex-col items-center justify-center border border-dashed border-white/10">
                    <div class="w-12 h-12 rounded-2xl bg-white/[0.04] text-zinc-400 flex items-center justify-center mb-3">
                        <i data-lucide="${icon}" class="w-6 h-6"></i>
                    </div>
                    <h4 class="text-sm font-bold text-white">${title}</h4>
                    <p class="text-xs text-zinc-500 max-w-sm mt-1">${subtitle}</p>
                    ${addBtn}
                </div>
            `;
        }

        function deleteBtnHTML(collection, id) {
            if (!isTeacher()) return '';
            return `<button onclick="deleteItem('${collection}', '${id}')" title="Delete" class="p-1.5 rounded-lg bg-rose-500/10 text-rose-400 hover:bg-rose-500/20 transition">
                        <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                    </button>`;
        }

        function deleteItem(collection, id) {
            if (!isTeacher()) {
                showToast('Teacher account required.');
                return;
            }
            db[collection] = db[collection].filter(item => item.id !== id);
            if (collection === 'examResults') recalculateAllExamGrades();
            saveData();
            showToast('Item deleted.');
        }

        // ==================== RENDERING ALL SECTIONS ====================
        function renderAll() {
            applyRolePermissionsUI();
            populateSchoolDropdowns();

            const activeSchool = getActiveSchool();
            const matchesSchool = (item) => {
                if (!activeSchool) return false;
                return (item.school || '').toLowerCase() === activeSchool.toLowerCase();
            };

            const schoolLive = db.live.filter(matchesSchool);
            const schoolRecordings = db.recordings.filter(matchesSchool);
            const schoolDocuments = db.documents.filter(matchesSchool);
            const schoolHomework = db.homework.filter(matchesSchool);
            const schoolSubmissions = db.submissions.filter(matchesSchool);
            const schoolQuizzes = db.quizzes.filter(matchesSchool);
            const schoolExams = db.exams.filter(matchesSchool);
            const schoolExamResults = db.examResults.filter(matchesSchool);
            const schoolPerformance = db.performance.filter(matchesSchool);
            const schoolLeaderboard = db.leaderboard.filter(matchesSchool);
            const schoolSession = db.session.filter(matchesSchool);
            const schoolReports = db.reports.filter(matchesSchool);
            const schoolIssues = db.issues.filter(matchesSchool);
            const pendingSchoolStudents = isTeacher()
                ? db.users.filter(u => u.role === 'student' && u.status === 'pending' && (u.school || '').toLowerCase() === activeSchool.toLowerCase())
                : [];

            // Badges & Dashboard Counters
            document.getElementById('badge-live').textContent = schoolLive.length;
            document.getElementById('badge-recordings').textContent = schoolRecordings.length;
            document.getElementById('badge-documents').textContent = schoolDocuments.length;
            document.getElementById('badge-homework').textContent = schoolHomework.length;
            document.getElementById('badge-quizzes').textContent = schoolQuizzes.length;
            document.getElementById('badge-exams').textContent = schoolExams.length;
            document.getElementById('badge-reports').textContent = schoolReports.length + schoolIssues.length + pendingSchoolStudents.length;

            document.getElementById('dash-count-live').textContent = schoolLive.length;
            document.getElementById('dash-count-recordings').textContent = schoolRecordings.length;
            document.getElementById('dash-count-documents').textContent = schoolDocuments.length;
            document.getElementById('dash-count-homework').textContent = schoolHomework.length;
            document.getElementById('dash-count-quizzes').textContent = `${schoolQuizzes.length} Created`;
            document.getElementById('dash-count-exams').textContent = `${schoolExamResults.length} Graded`;
            document.getElementById('dash-count-reports').textContent = `${schoolReports.length + schoolIssues.length} Items`;

            // 1. Live Sessions
            const liveEl = document.getElementById('list-live');
            liveEl.innerHTML = schoolLive.length === 0
                ? emptyStateHTML('radio', 'No Live Sessions Yet', activeSchool ? `No live sessions for ${activeSchool} yet.` : 'Sign in to view your school live sessions.', 'live')
                : schoolLive.map(item => `
                    <div class="glass-card rounded-2xl p-5 flex flex-col justify-between space-y-4">
                        <div>
                            <div class="flex items-center justify-between gap-2 mb-2">
                                <span class="px-2.5 py-0.5 rounded-md text-[11px] font-mono bg-amber-500/15 text-amber-400">${escapeHTML(item.topic)}</span>
                                ${deleteBtnHTML('live', item.id)}
                            </div>
                            <h3 class="font-bold text-white text-base">${escapeHTML(item.title)}</h3>
                            <p class="text-xs text-zinc-400 mt-1">${escapeHTML(item.datetime)}</p>
                            ${item.passcode ? `<p class="text-xs font-mono text-zinc-400 mt-2">Passcode: <span class="text-white">${escapeHTML(item.passcode)}</span></p>` : ''}
                        </div>
                        <a href="${escapeHTML(item.url)}" target="_blank" rel="noopener" class="w-full py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center justify-center gap-2">
                            <i data-lucide="external-link" class="w-3.5 h-3.5"></i> Join Live Room
                        </a>
                    </div>
                `).join('');

            // 2. Recordings
            const recEl = document.getElementById('list-recordings');
            recEl.innerHTML = schoolRecordings.length === 0
                ? emptyStateHTML('play-circle', 'No Recordings Added', activeSchool ? `No recordings for ${activeSchool} yet.` : 'Sign in to view your school recordings.', 'recording')
                : schoolRecordings.map(item => `
                    <div class="glass-card rounded-2xl p-5 flex flex-col justify-between space-y-4">
                        <div>
                            <div class="flex items-center justify-between gap-2 mb-2">
                                <span class="px-2.5 py-0.5 rounded-md text-[11px] font-mono bg-periwinkle/15 text-periwinkle">${escapeHTML(item.topic)}</span>
                                ${deleteBtnHTML('recordings', item.id)}
                            </div>
                            <h3 class="font-bold text-white text-base">${escapeHTML(item.title)}</h3>
                            <p class="text-xs text-zinc-400 mt-1">${escapeHTML(item.duration || 'Full Lecture')}</p>
                        </div>
                        <a href="${escapeHTML(item.url)}" target="_blank" rel="noopener" class="w-full py-2.5 rounded-xl sidebar-pill-active text-xs flex items-center justify-center gap-2">
                            <i data-lucide="play" class="w-3.5 h-3.5"></i> Watch Recording
                        </a>
                    </div>
                `).join('');

            // 3. Documents & Sheets
            const docEl = document.getElementById('list-documents');
            docEl.innerHTML = schoolDocuments.length === 0
                ? emptyStateHTML('file-spreadsheet', 'No Sheets or Documents', activeSchool ? `No sheets or documents for ${activeSchool} yet.` : 'Sign in to view your school sheets.', 'document')
                : schoolDocuments.map(item => `
                    <div class="glass-card rounded-2xl p-5 flex flex-col justify-between space-y-4">
                        <div>
                            <div class="flex items-center justify-between gap-2 mb-2">
                                <span class="px-2.5 py-0.5 rounded-md text-[11px] font-mono bg-emerald-500/15 text-emerald-400">${escapeHTML(item.topic)}</span>
                                ${deleteBtnHTML('documents', item.id)}
                            </div>
                            <h3 class="font-bold text-white text-base">${escapeHTML(item.title)}</h3>
                            <p class="text-xs text-zinc-400 mt-1">${escapeHTML(item.notes || 'Study Sheet / Resource')}</p>
                        </div>
                        <a href="${escapeHTML(item.url)}" download="${escapeHTML(item.fileName || '')}" target="_blank" rel="noopener" class="w-full py-2.5 rounded-xl bg-white/[0.07] hover:bg-white/[0.12] text-white font-semibold text-xs flex items-center justify-center gap-2 transition">
                            <i data-lucide="download" class="w-3.5 h-3.5 text-amber-400"></i> ${escapeHTML(item.fileName || 'Open / Download')}
                        </a>
                    </div>
                `).join('');

            // 4. Homework Assignments (with Homework File Download/Preview)
            const hwEl = document.getElementById('list-homework');
            hwEl.innerHTML = schoolHomework.length === 0
                ? emptyStateHTML('book-check', 'No Homework Assigned', activeSchool ? `No homework for ${activeSchool} yet.` : 'Sign in to view your school homework.', 'homework')
                : schoolHomework.map(item => `
                    <div class="glass-card rounded-2xl p-5 space-y-2.5">
                        <div class="flex items-center justify-between gap-2">
                            <span class="text-[11px] font-mono text-amber-400">${escapeHTML(item.topic)} • ${escapeHTML(item.maxScore)} Marks</span>
                            ${deleteBtnHTML('homework', item.id)}
                        </div>
                        <h3 class="font-bold text-white text-base">${escapeHTML(item.title)}</h3>
                        <p class="text-xs text-zinc-400">Due: <strong class="text-zinc-200">${escapeHTML(item.dueDate)}</strong></p>
                        ${item.instructions ? `<p class="text-xs text-zinc-400">${escapeHTML(item.instructions)}</p>` : ''}
                        ${item.fileUrl ? `
                            <div class="pt-1">
                                <a href="${escapeHTML(item.fileUrl)}" download="${escapeHTML(item.fileName || 'homework_file')}" target="_blank" rel="noopener" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 text-amber-300 border border-amber-500/30 text-xs font-semibold">
                                    <i data-lucide="paperclip" class="w-3.5 h-3.5"></i> Homework File: ${escapeHTML(item.fileName || 'Download File')}
                                </a>
                            </div>
                        ` : ''}
                    </div>
                `).join('');

            // Populate Homework Select
            const hwSelect = document.getElementById('sub-hw-select');
            hwSelect.innerHTML = schoolHomework.length === 0
                ? `<option value="">No homework available yet</option>`
                : schoolHomework.map(h => `<option value="${h.id}">${escapeHTML(h.title)}</option>`).join('');

            // Submissions with Teacher Grading
            const subEl = document.getElementById('list-submissions');
            subEl.innerHTML = schoolSubmissions.length === 0
                ? `<p class="text-xs text-zinc-500">No student submissions yet for this school.</p>`
                : schoolSubmissions.map(sub => {
                    const displayGrade = sub.adjustedGrade || 'Pending Grade';
                    return `
                    <div class="p-4 rounded-2xl bg-obsidian border border-white/[0.06] flex flex-col lg:flex-row lg:items-center justify-between gap-4">
                        <div class="space-y-1">
                            <div class="text-sm font-bold text-white">
                                ${escapeHTML(sub.studentName)}
                                <span class="text-xs font-normal text-zinc-400">• ${escapeHTML(sub.hwTitle)}</span>
                            </div>
                            <div class="text-xs text-zinc-400">
                                File/Link: <span class="text-periwinkle font-mono">${escapeHTML(sub.attachment)}</span> • ${escapeHTML(sub.submittedAt)}
                            </div>
                            ${sub.notes ? `<div class="text-xs text-zinc-300">Notes: ${escapeHTML(sub.notes)}</div>` : ''}
                            ${sub.teacherFeedback ? `
                                <div class="text-xs text-emerald-400 font-medium pt-0.5">
                                    Coach Note: ${escapeHTML(sub.teacherFeedback)}
                                </div>
                            ` : ''}
                        </div>
                        <div class="flex items-center gap-2 shrink-0">
                            <span class="px-3 py-1.5 rounded-xl bg-white/[0.06] font-mono text-xs font-bold text-white">
                                Grade: ${escapeHTML(displayGrade)}
                            </span>
                            ${isTeacher() ? `
                                <button onclick="adjustHomeworkGrade('${sub.id}')" class="px-3 py-1.5 rounded-xl bg-gold-gradient text-obsidian text-xs font-bold">
                                    Set / Adjust Grade
                                </button>
                            ` : ''}
                            ${deleteBtnHTML('submissions', sub.id)}
                        </div>
                    </div>`;
                }).join('');

            // 5. Quizzes
            const quizEl = document.getElementById('list-quizzes');
            quizEl.innerHTML = schoolQuizzes.length === 0
                ? emptyStateHTML('file-question', 'No Quizzes Created', activeSchool ? `No quizzes for ${activeSchool} yet.` : 'Sign in to view your school quizzes.', 'quiz')
                : schoolQuizzes.map(item => `
                    <div class="glass-card rounded-2xl p-5 flex flex-col justify-between space-y-4">
                        <div>
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-[11px] font-mono text-periwinkle">${escapeHTML(item.duration)} • ${escapeHTML(item.marks)} Marks</span>
                                ${deleteBtnHTML('quizzes', item.id)}
                            </div>
                            <h3 class="font-bold text-white text-base">${escapeHTML(item.title)}</h3>
                            <p class="text-xs text-zinc-400 mt-1">${escapeHTML(item.topic)}</p>
                        </div>
                        <a href="${escapeHTML(item.url)}" target="_blank" rel="noopener" class="w-full py-2.5 rounded-xl sidebar-pill-active text-xs flex items-center justify-center gap-2">
                            Start Quiz
                        </a>
                    </div>
                `).join('');

            // 6. Exams & Auto-Calculated Grades
            const examEl = document.getElementById('list-exams');
            examEl.innerHTML = schoolExams.length === 0
                ? emptyStateHTML('files', 'No Exams Scheduled', activeSchool ? `No exams for ${activeSchool} yet.` : 'Sign in to view your school exams.', 'exam')
                : schoolExams.map(item => `
                    <div class="glass-card rounded-2xl p-5 flex flex-col justify-between space-y-4">
                        <div>
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-[11px] font-mono text-amber-400">${escapeHTML(item.date)}</span>
                                ${deleteBtnHTML('exams', item.id)}
                            </div>
                            <h3 class="font-bold text-white text-base">${escapeHTML(item.title)}</h3>
                            <p class="text-xs text-zinc-400 mt-1">${escapeHTML(item.duration)} • Total: ${escapeHTML(item.marks)} Marks</p>
                        </div>
                        ${item.url ? `<a href="${escapeHTML(item.url)}" target="_blank" rel="noopener" class="w-full py-2.5 rounded-xl bg-white/[0.07] hover:bg-white/[0.12] text-white font-semibold text-xs text-center">Open Exam Paper</a>` : ''}
                    </div>
                `).join('');

            const examResEl = document.getElementById('list-exam-results');
            examResEl.innerHTML = schoolExamResults.length === 0
                ? `<div class="text-center py-6 text-xs text-zinc-500">No graded exam results uploaded yet for this school.</div>`
                : `<div class="overflow-x-auto">
                    <table class="w-full text-left text-xs">
                        <thead class="text-zinc-400 border-b border-white/10">
                            <tr>
                                <th class="pb-3 font-medium">Student</th>
                                <th class="pb-3 font-medium">Exam</th>
                                <th class="pb-3 font-medium">Score</th>
                                <th class="pb-3 font-medium">Percentage</th>
                                <th class="pb-3 font-medium">Auto Grade</th>
                                <th class="pb-3 text-right"></th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-white/[0.06]">
                            ${schoolExamResults.map(r => `
                                <tr>
                                    <td class="py-3 font-semibold text-white">${escapeHTML(r.student)}</td>
                                    <td class="py-3 text-zinc-300">${escapeHTML(r.examTitle)}</td>
                                    <td class="py-3 font-mono text-amber-400">${escapeHTML(r.score)} / ${escapeHTML(r.total)}</td>
                                    <td class="py-3 font-mono text-zinc-200">${r.percentage}%</td>
                                    <td class="py-3">
                                        <span class="px-2.5 py-1 rounded-lg bg-amber-500/15 text-amber-300 border border-amber-500/30 font-mono font-bold">
                                            ${escapeHTML(r.autoGrade)}
                                        </span>
                                    </td>
                                    <td class="py-3 text-right">${deleteBtnHTML('examResults', r.id)}</td>
                                </tr>
                            `).join('')}
                        </tbody>
                    </table>
                   </div>`;

            // 7. Performance
            const perfEl = document.getElementById('list-performance');
            perfEl.innerHTML = schoolPerformance.length === 0
                ? `<div class="text-center py-8 text-xs text-zinc-500">No performance records logged yet for this school.</div>`
                : `<div class="overflow-x-auto">
                    <table class="w-full text-left text-xs">
                        <thead class="text-zinc-400 border-b border-white/10">
                            <tr>
                                <th class="pb-3 font-medium">Student</th>
                                <th class="pb-3 font-medium">Assessment</th>
                                <th class="pb-3 font-medium">Score</th>
                                <th class="pb-3 font-medium">Percentage</th>
                                <th class="pb-3 text-right"></th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-white/[0.06]">
                            ${schoolPerformance.map(p => {
                                const pct = Math.round((Number(p.score) / Number(p.total)) * 100) || 0;
                                return `
                                <tr>
                                    <td class="py-3 font-semibold text-white">${escapeHTML(p.student)}</td>
                                    <td class="py-3 text-zinc-300">${escapeHTML(p.assessment)}</td>
                                    <td class="py-3 font-mono text-amber-400">${escapeHTML(p.score)} / ${escapeHTML(p.total)}</td>
                                    <td class="py-3 font-mono text-emerald-400">${pct}%</td>
                                    <td class="py-3 text-right">${deleteBtnHTML('performance', p.id)}</td>
                                </tr>`;
                            }).join('')}
                        </tbody>
                    </table>
                   </div>`;

            // 8. Leaderboard
            const lbEl = document.getElementById('list-leaderboard');
            const sortedLB = [...schoolLeaderboard].sort((a, b) => Number(b.points) - Number(a.points));
            lbEl.innerHTML = sortedLB.length === 0
                ? `<div class="text-center py-8 text-xs text-zinc-500">Leaderboard is empty for this school.</div>`
                : `<div class="space-y-2.5">
                    ${sortedLB.map((s, idx) => `
                        <div class="p-3.5 rounded-2xl bg-obsidian border border-white/[0.06] flex items-center justify-between">
                            <div class="flex items-center gap-3">
                                <span class="w-7 h-7 rounded-full ${idx === 0 ? 'bg-gold-gradient text-obsidian font-extrabold' : 'bg-white/10 text-zinc-300 font-bold'} text-xs flex items-center justify-center">
                                    #${idx + 1}
                                </span>
                                <span class="font-semibold text-sm text-white">${escapeHTML(s.student)}</span>
                            </div>
                            <div class="flex items-center gap-3">
                                <span class="font-mono text-sm font-bold text-amber-400">${escapeHTML(s.points)} pts</span>
                                ${deleteBtnHTML('leaderboard', s.id)}
                            </div>
                        </div>
                    `).join('')}
                   </div>`;

            // 9. Session Log
            const sesEl = document.getElementById('list-session');
            sesEl.innerHTML = schoolSession.length === 0
                ? emptyStateHTML('book-open', 'No Sessions Logged', activeSchool ? `No sessions logged for ${activeSchool} yet.` : 'Sign in to view your school sessions.', 'session')
                : schoolSession.map(item => `
                    <div class="glass-card rounded-2xl p-5 space-y-2">
                        <div class="flex items-center justify-between">
                            <span class="text-[11px] font-mono text-periwinkle">${escapeHTML(item.date)}</span>
                            ${deleteBtnHTML('session', item.id)}
                        </div>
                        <h3 class="font-bold text-white text-base">${escapeHTML(item.title)}</h3>
                        <p class="text-xs text-zinc-400">${escapeHTML(item.summary)}</p>
                    </div>
                `).join('');

            // 10. Pending Student Approvals, Issues & Reports
            const issuesEl = document.getElementById('list-issues');
            const approvalCardsHTML = pendingSchoolStudents.map(st => `
                <div class="p-4 rounded-2xl bg-obsidian border border-amber-500/30 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="space-y-0.5">
                        <span class="px-2 py-0.5 rounded text-[10px] font-mono bg-amber-500/15 text-amber-300">Pending Student Approval • ${escapeHTML(st.school)}</span>
                        <div class="text-sm font-bold text-white">${escapeHTML(st.name)}</div>
                        <div class="text-xs text-zinc-400">${escapeHTML(st.email)}</div>
                    </div>
                    <div class="flex items-center gap-2 shrink-0">
                        <button onclick="approveStudentAccount('${st.id}')" class="px-3 py-1.5 rounded-xl bg-emerald-500 text-obsidian text-xs font-bold">
                            Approve
                        </button>
                        <button onclick="rejectStudentAccount('${st.id}')" class="px-3 py-1.5 rounded-xl bg-rose-500/15 text-rose-300 text-xs font-semibold">
                            Decline
                        </button>
                    </div>
                </div>
            `).join('');

            const issueCardsHTML = schoolIssues.map(iss => `
                <div class="p-4 rounded-2xl bg-obsidian border border-rose-500/20 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="space-y-1">
                        <div class="flex items-center gap-2">
                            <span class="px-2 py-0.5 rounded text-[10px] font-mono bg-rose-500/15 text-rose-300">${escapeHTML(iss.category)}</span>
                            <span class="text-xs text-zinc-400">${escapeHTML(iss.reporter)} • ${escapeHTML(iss.createdAt)}</span>
                        </div>
                        <div class="text-sm font-bold text-white">${escapeHTML(iss.subject)}</div>
                        <div class="text-xs text-zinc-300">${escapeHTML(iss.details)}</div>
                    </div>
                    <div class="flex items-center gap-2 shrink-0">
                        <span class="px-2.5 py-1 rounded-lg text-xs font-mono ${iss.status === 'Resolved' ? 'bg-emerald-500/15 text-emerald-300' : 'bg-amber-500/15 text-amber-300'}">
                            ${escapeHTML(iss.status)}
                        </span>
                        ${isTeacher() ? `
                            <button onclick="toggleIssueStatus('${iss.id}')" class="px-3 py-1.5 rounded-xl bg-white/[0.08] hover:bg-white/[0.14] text-xs font-semibold text-white">
                                ${iss.status === 'Resolved' ? 'Reopen' : 'Resolve'}
                            </button>
                        ` : ''}
                        ${deleteBtnHTML('issues', iss.id)}
                    </div>
                </div>
            `).join('');

            issuesEl.innerHTML = (approvalCardsHTML + issueCardsHTML) || `<p class="text-xs text-zinc-500">No pending approvals or reported issues for this school.</p>`;

            const repEl = document.getElementById('list-reports');
            repEl.innerHTML = schoolReports.length === 0
                ? emptyStateHTML('file-bar-chart', 'No Progress Reports Yet', activeSchool ? `No reports for ${activeSchool} yet.` : 'Sign in to view your school reports.', 'report')
                : schoolReports.map(item => `
                    <div class="glass-card rounded-2xl p-5 space-y-2">
                        <div class="flex items-center justify-between">
                            <span class="text-[11px] font-mono text-amber-400">${escapeHTML(item.student)} • ${escapeHTML(item.date)}</span>
                            ${deleteBtnHTML('reports', item.id)}
                        </div>
                        <h3 class="font-bold text-white text-base">${escapeHTML(item.title)}</h3>
                        <p class="text-xs text-zinc-300 leading-relaxed">${escapeHTML(item.notes)}</p>
                    </div>
                `).join('');

            lucide.createIcons();
        }

        // ==================== CREATE MODAL (TEACHER-PROTECTED) ====================
        const modalConfigs = {
            live: {
                title: 'New Live Session',
                fields: `
                    <input name="title" required placeholder="Session Title" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="topic" required placeholder="Topic / Branch" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="datetime" required placeholder="Date & Time" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="url" type="url" required placeholder="Zoom / Google Meet URL" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="passcode" placeholder="Meeting Passcode (optional)" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                `
            },
            recording: {
                title: 'Add Recording',
                fields: `
                    <input name="title" required placeholder="Recording Title" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="topic" required placeholder="Topic / Syllabus Unit" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="duration" placeholder="Duration (e.g., 1h 30m)" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="url" type="url" required placeholder="Video Link" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                `
            },
            document: {
                title: 'Add Document / Sheet',
                fields: `
                    <input name="title" required placeholder="Sheet Title" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="topic" required placeholder="Topic / Category" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="url" type="url" placeholder="PDF / Google Drive Link" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <div>
                        <label class="block text-[11px] text-zinc-400 mb-1">Or upload file:</label>
                        <input name="file" type="file" accept=".pdf,.doc,.docx,.png,.jpg,.jpeg" class="w-full text-xs text-zinc-400">
                    </div>
                    <input name="notes" placeholder="Description / Mark Scheme notes" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                `
            },
            homework: {
                title: 'Create Homework & Upload File',
                fields: `
                    <input name="title" required placeholder="Homework Title" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="topic" required placeholder="Topic" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="dueDate" required placeholder="Due Date" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="maxScore" type="number" required placeholder="Max Marks (e.g., 20)" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <div>
                        <label class="block text-xs text-amber-300 mb-1">Upload Homework File (PDF / Image / Doc)</label>
                        <input name="hwFile" type="file" accept=".pdf,.png,.jpg,.jpeg,.doc,.docx" class="w-full text-xs text-zinc-400 file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:bg-white/10 file:text-white">
                    </div>
                    <input name="fileLink" type="url" placeholder="Or Homework File Link (optional)" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <textarea name="instructions" rows="2" placeholder="Instructions or questions" class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white"></textarea>
                `
            },
            quiz: {
                title: 'Add Quiz',
                fields: `
                    <input name="title" required placeholder="Quiz Title" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="topic" required placeholder="Topic" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="duration" required placeholder="Duration" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="marks" type="number" required placeholder="Total Marks" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="url" type="url" required placeholder="Quiz Link" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                `
            },
            exam: {
                title: 'Schedule / Upload Exam',
                fields: `
                    <input name="title" required placeholder="Exam Title" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="date" required placeholder="Exam Date & Time" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="duration" required placeholder="Duration" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="marks" type="number" required placeholder="Total Marks" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="url" type="url" placeholder="Exam Paper Link (optional)" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                `
            },
            exam_result: {
                title: 'Enter Student Exam Score (Auto Grade)',
                fields: `
                    <input name="student" required placeholder="Student Name" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="examTitle" required placeholder="Exam Title" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="score" type="number" step="0.5" required placeholder="Student Score" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="total" type="number" required placeholder="Exam Total Marks" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                `
            },
            performance: {
                title: 'Record Student Grade',
                fields: `
                    <input name="student" required placeholder="Student Name" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="assessment" required placeholder="Quiz / Exam / Homework Name" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="score" type="number" required placeholder="Score Achieved" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="total" type="number" required placeholder="Out of Total Marks" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                `
            },
            leaderboard: {
                title: 'Add Student Points',
                fields: `
                    <input name="student" required placeholder="Student Name" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="points" type="number" required placeholder="Total Points" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                `
            },
            session: {
                title: 'Log Study Session',
                fields: `
                    <input name="title" required placeholder="Session Title / Group" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="date" required placeholder="Date" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <textarea name="summary" rows="3" required placeholder="Topics covered & attendance summary" class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white"></textarea>
                `
            },
            report: {
                title: 'Create Student Report',
                fields: `
                    <input name="student" required placeholder="Student Name" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="title" required placeholder="Report Title" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <textarea name="notes" rows="3" required placeholder="Coach evaluation & recommendations" class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white"></textarea>
                `
            }
        };

        function openCreateModal(type) {
            if (!isTeacher()) {
                showToast('Only Teacher/Coach accounts can add or publish content.');
                openAuthModal('login');
                return;
            }
            currentModalType = type;
            const cfg = modalConfigs[type];
            if (!cfg) return;
            document.getElementById('modal-title').textContent = cfg.title;
            document.getElementById('modal-fields').innerHTML = cfg.fields;
            const modal = document.getElementById('create-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeCreateModal() {
            const modal = document.getElementById('create-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            currentModalType = null;
        }

        function handleCreateSubmit(e) {
            e.preventDefault();
            if (!isTeacher()) return;

            const activeSchool = getActiveSchool();
            if (!activeSchool) {
                showToast('Please sign in with a Coach account assigned to a school.');
                return;
            }

            const form = e.target;
            const formData = new FormData(form);
            const entry = { id: 'id-' + Date.now(), school: activeSchool };

            for (const [key, value] of formData.entries()) {
                if (value instanceof File) {
                    if (value.size > 0) {
                        if (key === 'hwFile') {
                            entry.fileName = value.name;
                            entry.fileUrl = URL.createObjectURL(value);
                        } else {
                            entry.fileName = value.name;
                            entry.url = URL.createObjectURL(value);
                        }
                    }
                } else {
                    entry[key] = value.trim();
                }
            }

            if (currentModalType === 'homework' && !entry.fileUrl && entry.fileLink) {
                entry.fileUrl = entry.fileLink;
                entry.fileName = entry.fileName || 'Attached Homework Resource';
            }

            if (currentModalType === 'report') {
                entry.date = new Date().toLocaleDateString();
            }

            if (currentModalType === 'exam_result') {
                db.examResults.unshift(entry);
                recalculateAllExamGrades();
                saveData();
                closeCreateModal();
                showToast('Exam score added and grades recalculated automatically!');
                return;
            }

            const mapToCollection = {
                live: 'live',
                recording: 'recordings',
                document: 'documents',
                homework: 'homework',
                quiz: 'quizzes',
                exam: 'exams',
                performance: 'performance',
                leaderboard: 'leaderboard',
                session: 'session',
                report: 'reports'
            };

            const col = mapToCollection[currentModalType];
            if (col) {
                if (col === 'leaderboard') {
                    const existing = db.leaderboard.find(s => (s.school || '').toLowerCase() === activeSchool.toLowerCase() && s.student.toLowerCase() === entry.student.toLowerCase());
                    if (existing) {
                        existing.points = Number(existing.points) + Number(entry.points);
                    } else {
                        db.leaderboard.push({
                            id: entry.id,
                            school: activeSchool,
                            student: entry.student,
                            points: Number(entry.points) || 0
                        });
                    }
                } else {
                    db[col].unshift(entry);
                }
                saveData();
                showToast(`Saved & published for ${activeSchool}!`);
            }
            closeCreateModal();
        }

        // ==================== HOMEWORK SUBMISSION & TEACHER GRADE ADJUSTMENT ====================
        function submitStudentHomework(e) {
            e.preventDefault();
            const activeSchool = getActiveSchool();
            if (!activeSchool) {
                showToast('Please sign in with an approved student account first.');
                return;
            }
            const hwId = document.getElementById('sub-hw-select').value;
            const hwObj = db.homework.find(h => h.id === hwId);
            if (!hwObj) {
                showToast('No homework assignment available yet.');
                return;
            }

            const studentName = document.getElementById('sub-student-name').value.trim();
            const fileInput = document.getElementById('sub-hw-file');
            const notes = document.getElementById('sub-hw-link').value.trim();

            const attachment = fileInput.files[0]
                ? fileInput.files[0].name
                : (notes || 'Submitted solution');

            db.submissions.unshift({
                id: 'sub-' + Date.now(),
                school: activeSchool,
                hwId,
                hwTitle: hwObj.title,
                studentName,
                attachment,
                notes,
                submittedAt: new Date().toLocaleString(),
                adjustedGrade: '',
                teacherFeedback: ''
            });

            e.target.reset();
            if (db.currentUser && db.currentUser.role === 'student') {
                document.getElementById('sub-student-name').value = db.currentUser.name;
            }
            saveData();
            showToast('Homework submitted!');
        }

        function adjustHomeworkGrade(subId) {
            if (!isTeacher()) {
                showToast('Only coaches/teachers can set or adjust homework grades.');
                return;
            }
            const sub = db.submissions.find(s => s.id === subId);
            if (!sub) return;

            const box = document.createElement('div');
            box.className = 'fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-sm';
            box.innerHTML = `
                <div class="glass-card rounded-2xl max-w-sm w-full p-5 border border-white/10 space-y-3">
                    <h4 class="text-sm font-bold text-white">Set / Adjust Grade — ${escapeHTML(sub.studentName)}</h4>
                    <input id="adj-grade-input" type="text" value="${escapeHTML(sub.adjustedGrade || '')}" placeholder="e.g., 18 / 20" class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white font-mono">
                    <input id="adj-note-input" type="text" value="${escapeHTML(sub.teacherFeedback || '')}" placeholder="Coach feedback / note (optional)" class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <div class="flex gap-2">
                        <button id="adj-cancel" class="flex-1 py-2 rounded-xl bg-white/5 text-xs text-zinc-300">Cancel</button>
                        <button id="adj-save" class="flex-1 py-2 rounded-xl bg-gold-gradient text-obsidian text-xs font-bold">Save Grade</button>
                    </div>
                </div>
            `;
            document.body.appendChild(box);
            box.querySelector('#adj-cancel').onclick = () => box.remove();
            box.querySelector('#adj-save').onclick = () => {
                sub.adjustedGrade = box.querySelector('#adj-grade-input').value.trim();
                sub.teacherFeedback = box.querySelector('#adj-note-input').value.trim();
                box.remove();
                saveData();
                showToast('Homework grade saved!');
            };
        }

        // ==================== ISSUE REPORTING ====================
        function openIssueModal() {
            const m = document.getElementById('issue-modal');
            if (db.currentUser) {
                document.getElementById('issue-reporter').value = db.currentUser.name;
            }
            m.classList.remove('hidden');
            m.classList.add('flex');
        }

        function closeIssueModal() {
            const m = document.getElementById('issue-modal');
            m.classList.add('hidden');
            m.classList.remove('flex');
        }

        function submitIssueReport(e) {
            e.preventDefault();
            const activeSchool = getActiveSchool();
            if (!activeSchool) {
                showToast('Please sign in first so the issue is routed to your school.');
                return;
            }
            const reporter = document.getElementById('issue-reporter').value.trim();
            const category = document.getElementById('issue-category').value;
            const subject = document.getElementById('issue-subject').value.trim();
            const details = document.getElementById('issue-details').value.trim();

            db.issues.unshift({
                id: 'iss-' + Date.now(),
                school: activeSchool,
                reporter,
                category,
                subject,
                details,
                status: 'Open',
                createdAt: new Date().toLocaleString()
            });

            e.target.reset();
            saveData();
            closeIssueModal();
            showToast(`Issue reported to ${activeSchool} coach.`);
        }

        function toggleIssueStatus(id) {
            if (!isTeacher()) return;
            const iss = db.issues.find(i => i.id === id);
            if (!iss) return;
            iss.status = iss.status === 'Resolved' ? 'Open' : 'Resolved';
            saveData();
            showToast(`Issue marked as ${iss.status}.`);
        }

        // ==================== BACKUP & RESTORE ====================
        function exportDataJSON() {
            const blob = new Blob([JSON.stringify(db, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `THE_COACH_Backup_${new Date().toISOString().slice(0, 10)}.json`;
            a.click();
            URL.revokeObjectURL(url);
            showToast('Backup JSON downloaded.');
        }

        function importDataJSON(e) {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function (evt) {
                try {
                    const parsed = JSON.parse(evt.target.result);
                    db = normalizeAcademyPayload(parsed);
                    recalculateAllExamGrades();
                    saveData();
                    showToast('Backup restored successfully!');
                } catch (err) {
                    showToast('Invalid JSON backup file.');
                }
            };
            reader.readAsText(file);
        }

        function escapeHTML(str) {
            return String(str || '').replace(/[&<>"']/g, m => ({
                '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
            }[m]));
        }

        function showToast(msg) {
            const container = document.getElementById('toast-container');
            const el = document.createElement('div');
            el.className = 'pointer-events-auto px-4 py-2.5 rounded-xl bg-sidebar border border-amber-500/40 text-xs font-medium text-white shadow-xl flex items-center gap-2';
            el.innerHTML = `<span class="w-2 h-2 rounded-full bg-amber-400"></span><span>${escapeHTML(msg)}</span>`;
            container.appendChild(el);
            setTimeout(() => el.remove(), 3000);
        }

        window.onload = function () {
            populateSchoolDropdowns();
            switchTab('dashboard');
            renderAll();
        };
    </script>
</body>
</html>
