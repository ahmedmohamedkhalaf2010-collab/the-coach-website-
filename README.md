<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>THE COACH — Mathematics Academy LMS</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- html2pdf.js for Direct Parent Report PDF Export -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>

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
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #0d0c12; }
        ::-webkit-scrollbar-thumb { background: #272536; border-radius: 999px; }
        ::-webkit-scrollbar-thumb:hover { background: #8b84f7; }
    </style>
</head>
<body class="min-h-screen flex antialiased selection:bg-amber-500/30 selection:text-amber-200">

    <!-- Toast Container -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-[95] flex flex-col gap-2.5 pointer-events-none"></div>

    <!-- ==================== ACCESS GATE (BLOCKS ALL ACCESS UNTIL APPROVED LOGIN) ==================== -->
    <div id="access-gate-overlay" class="fixed inset-0 z-[60] bg-obsidian/98 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto">
        <div class="glass-card rounded-3xl max-w-md w-full p-6 sm:p-8 border border-amber-500/20 text-center space-y-6">
            <div class="w-14 h-14 mx-auto rounded-2xl bg-gold-gradient flex items-center justify-center text-obsidian font-extrabold text-2xl shadow-lg shadow-amber-500/20">
                ∑
            </div>

            <div id="gate-unauthenticated-view" class="space-y-4">
                <div>
                    <span class="text-[10px] font-mono uppercase tracking-widest text-amber-400">RESTRICTED ACADEMY PORTAL</span>
                    <h2 class="text-2xl font-extrabold text-white mt-1">THE COACH</h2>
                    <p class="text-xs sm:text-sm text-zinc-400 mt-1.5">
                        Sign in with an approved account to access sessions, sheets, homework, quizzes, and progress tracking.
                    </p>
                </div>

                <div class="space-y-2.5 pt-1">
                    <button onclick="openAuthModal('login')" class="w-full py-3 rounded-xl bg-gold-gradient text-obsidian font-bold text-sm shadow-lg shadow-amber-500/15">
                        Sign In
                    </button>
                    <button onclick="openAuthModal('signup')" class="w-full py-3 rounded-xl bg-white/[0.06] hover:bg-white/[0.12] text-white font-semibold text-sm border border-white/10">
                        Create Student / Coach Account
                    </button>
                    <button onclick="openForgotPasswordModal()" class="w-full py-2 text-xs text-amber-400 hover:underline font-medium">
                        Forgot Password?
                    </button>
                </div>
            </div>

            <div id="gate-pending-view" class="hidden space-y-4">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/15 border border-amber-500/30 text-amber-300 text-xs font-mono">
                    PENDING APPROVAL
                </div>
                <div>
                    <h2 class="text-xl font-extrabold text-white">Account Awaiting Coach Approval</h2>
                    <p id="gate-pending-details" class="text-xs sm:text-sm text-zinc-400 mt-2 leading-relaxed"></p>
                </div>
                <div class="p-3.5 rounded-2xl bg-obsidian border border-white/[0.07] text-xs text-zinc-300">
                    Access to all academy materials remains locked until your Coach accepts your account.
                </div>
                <button onclick="logoutUser()" class="w-full py-2.5 rounded-xl bg-white/[0.07] hover:bg-white/[0.12] text-white font-semibold text-xs">
                    Sign Out / Switch Account
                </button>
            </div>
        </div>
    </div>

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

        <!-- Navigation Menu -->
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
                <span>Sessions Log</span>
            </button>

            <!-- COACH ONLY: STUDENTS DIRECTORY & SCHOOLS -->
            <button onclick="switchTab('students')" data-tab="students" class="teacher-only side-nav-btn w-full flex items-center justify-between px-4 py-2.5 rounded-full text-sm text-zinc-400 hover:text-zinc-100 hover:bg-white/[0.04] transition-all">
                <span class="flex items-center gap-3.5">
                    <i data-lucide="users" class="w-4 h-4 shrink-0 text-amber-400"></i>
                    <span>Students</span>
                </span>
                <span id="badge-students" class="text-[11px] font-mono text-amber-400">0</span>
            </button>

            <button onclick="switchTab('reports')" data-tab="reports" class="side-nav-btn w-full flex items-center justify-between px-4 py-2.5 rounded-full text-sm text-zinc-400 hover:text-zinc-100 hover:bg-white/[0.04] transition-all">
                <span class="flex items-center gap-3.5">
                    <i data-lucide="file-bar-chart" class="w-4 h-4 shrink-0"></i>
                    <span>Reports & Issues</span>
                </span>
                <span id="badge-reports" class="text-[11px] font-mono opacity-75">0</span>
            </button>
        </nav>

        <!-- Sidebar Bottom Profile & Coach Admin Controls -->
        <div class="p-3.5 border-t border-white/[0.06] space-y-2 shrink-0">
            <div id="sidebar-account-card" class="p-2.5 rounded-2xl bg-white/[0.03] border border-white/[0.06] flex items-center justify-between gap-2">
                <div class="min-w-0">
                    <div id="sidebar-user-name" class="text-xs font-bold text-white truncate">Not Signed In</div>
                    <div id="sidebar-user-role" class="text-[10px] font-mono text-zinc-400 truncate">Sign in required</div>
                </div>
                <button onclick="openProfileModal()" class="px-2.5 py-1.5 rounded-lg bg-amber-500/15 text-amber-300 hover:bg-amber-500/25 text-[11px] font-semibold shrink-0">
                    Profile
                </button>
            </div>

            <button onclick="openForgotPasswordModal()" class="w-full py-1.5 px-3 rounded-xl bg-white/[0.03] hover:bg-white/[0.07] text-[11px] text-zinc-300 flex items-center justify-center gap-1.5 transition">
                <i data-lucide="key-round" class="w-3.5 h-3.5 text-amber-400"></i> Reset Password
            </button>

            <div class="teacher-only flex items-center gap-2">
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
    <div id="main-workspace" class="flex-1 lg:pl-64 flex flex-col min-w-0">

        <!-- Top Utility Header -->
        <header class="sticky top-0 z-30 h-16 bg-obsidian/85 backdrop-blur-xl border-b border-white/[0.06] px-4 sm:px-8 flex items-center justify-between gap-3">
            <div class="flex items-center gap-3 min-w-0">
                <button onclick="toggleMobileSidebar(true)" class="lg:hidden p-2 rounded-xl bg-white/[0.05] text-zinc-300 hover:text-white">
                    <i data-lucide="menu" class="w-5 h-5"></i>
                </button>
                <h1 id="page-title" class="text-base sm:text-lg font-bold text-white tracking-tight truncate">Dashboard</h1>
            </div>

            <!-- Right Controls -->
            <div class="flex items-center gap-2 shrink-0">
                <div id="coach-school-switcher-wrap" class="hidden"></div>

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
                <div id="announcement-banner-wrap"></div>

                <div class="glass-card rounded-3xl p-6 sm:p-8 flex flex-col md:flex-row md:items-center justify-between gap-6 border border-white/[0.07]">
                    <div class="space-y-2">
                        <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/10 border border-amber-500/25 text-amber-400 text-xs font-mono">
                            THE COACH • MATHEMATICS MASTERY
                        </span>
                        <h2 id="dash-welcome-heading" class="text-2xl sm:text-3xl font-extrabold text-white">Welcome to THE COACH Academy.</h2>
                        <p id="dash-welcome-sub" class="text-sm text-zinc-400 max-w-2xl">
                            Access live sessions, recorded explanations, classified sheets, homework submissions, and interactive quizzes.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2.5 shrink-0">
                        <button onclick="openCreateModal('announcement')" class="teacher-only px-4 py-2.5 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-500/30 text-amber-300 font-bold text-xs sm:text-sm flex items-center gap-2 transition">
                            <i data-lucide="megaphone" class="w-4 h-4"></i> Post Announcement
                        </button>
                        <button onclick="switchTab('students')" class="teacher-only px-4 py-2.5 rounded-xl bg-periwinkle/20 hover:bg-periwinkle/30 border border-periwinkle/30 text-periwinkle font-bold text-xs sm:text-sm flex items-center gap-2 transition">
                            <i data-lucide="users" class="w-4 h-4"></i> Manage Students & PDF
                        </button>
                        <button onclick="switchTab('homework')" class="px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs sm:text-sm flex items-center gap-2 shadow-lg shadow-amber-500/15">
                            <i data-lucide="book-check" class="w-4 h-4"></i> Homework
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
                            <div class="text-xs text-zinc-400">Interactive & Link Quizzes</div>
                            <div id="dash-count-quizzes" class="text-lg font-bold text-white mt-0.5">0 Available</div>
                        </div>
                        <i data-lucide="arrow-right" class="w-4 h-4 text-zinc-500"></i>
                    </div>
                    <div onclick="switchTab('exams')" class="glass-card rounded-2xl p-5 flex items-center justify-between cursor-pointer hover:border-white/15 transition">
                        <div>
                            <div class="text-xs text-zinc-400">Graded Exams</div>
                            <div id="dash-count-exams" class="text-lg font-bold text-white mt-0.5">0 Records</div>
                        </div>
                        <i data-lucide="arrow-right" class="w-4 h-4 text-zinc-500"></i>
                    </div>
                    <div onclick="switchTab('reports')" class="glass-card rounded-2xl p-5 flex items-center justify-between cursor-pointer hover:border-white/15 transition">
                        <div>
                            <div class="text-xs text-zinc-400">Approvals, Reports & Issues</div>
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
                        <p class="text-xs text-zinc-400">Join scheduled Zoom / Google Meet math sessions.</p>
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
                        <p class="text-xs text-zinc-400">Watch recorded lessons inside the built-in player with live Coach watch tracking.</p>
                    </div>
                    <button onclick="openCreateModal('recording')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2 self-start">
                        <i data-lucide="plus" class="w-4 h-4"></i> Add Recording
                    </button>
                </div>

                <!-- COACH ONLY: RECORDING WATCH ACTIVITY LOG -->
                <div id="coach-watch-analytics-box" class="teacher-only glass-card rounded-3xl p-6 border border-amber-500/25 space-y-4">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                        <div>
                            <span class="text-[10px] font-mono uppercase tracking-widest text-amber-400 font-bold">COACH EXCLUSIVE ANALYTICS</span>
                            <h3 class="text-base font-bold text-white">Student Session Watch Activity (Live & Completed %)</h3>
                        </div>
                        <span id="watch-log-count-pill" class="px-3 py-1 rounded-full bg-amber-500/15 text-amber-300 font-mono text-xs self-start">0 Views</span>
                    </div>
                    <div id="list-coach-watch-logs"></div>
                </div>

                <div id="list-recordings" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5"></div>
            </section>

            <!-- 4. DOCUMENTS & SHEETS -->
            <section id="sec-documents" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Documents & Sheets</h2>
                        <p class="text-xs text-zinc-400">Download classified past-paper sheets, summaries, and mark schemes.</p>
                    </div>
                    <button onclick="openCreateModal('document')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2 self-start">
                        <i data-lucide="plus" class="w-4 h-4"></i> Add Document / Sheet
                    </button>
                </div>
                <div id="list-documents" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5"></div>
            </section>

            <!-- 5. HOMEWORK -->
            <section id="sec-homework" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Homework</h2>
                        <p class="text-xs text-zinc-400">Download homework sheets, submit solutions (+10 Leaderboard pts automatically!), and view your graded feedback.</p>
                    </div>
                    <button onclick="openCreateModal('homework')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2 self-start">
                        <i data-lucide="plus" class="w-4 h-4"></i> Create Homework
                    </button>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
                    <div class="lg:col-span-7 space-y-4">
                        <div id="list-homework" class="space-y-4"></div>
                    </div>

                    <div class="lg:col-span-5 glass-card rounded-3xl p-6 border border-white/[0.08]">
                        <div class="flex items-center justify-between mb-1">
                            <h3 class="font-bold text-white text-base">Submit Homework</h3>
                            <span class="px-2 py-0.5 rounded-full bg-amber-500/15 text-amber-300 font-mono text-[10px]">+10 Leaderboard Pts</span>
                        </div>
                        <p class="text-xs text-zinc-400 mb-4">Upload your PDF/Image solution (max 2MB) or paste a Google Drive link.</p>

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
                                <label class="block text-xs text-zinc-300 mb-1">Attach Solution File (PDF / Image up to 2MB)</label>
                                <input type="file" id="sub-hw-file" accept=".pdf,.png,.jpg,.jpeg" class="w-full text-xs text-zinc-400 file:mr-3 file:py-2 file:px-3.5 file:rounded-xl file:border-0 file:text-xs file:font-semibold file:bg-white/10 file:text-white hover:file:bg-white/15 cursor-pointer">
                            </div>
                            <div>
                                <label class="block text-xs text-zinc-300 mb-1">Drive Link / Solution Notes</label>
                                <textarea id="sub-hw-link" rows="2" placeholder="Paste Google Drive link or write notes..." class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white focus:outline-none focus:border-periwinkle"></textarea>
                            </div>
                            <button type="submit" class="w-full py-2.5 rounded-xl sidebar-pill-active text-sm font-semibold transition">
                                Submit Homework (+10 Pts)
                            </button>
                        </form>
                    </div>
                </div>

                <div class="glass-card rounded-3xl p-6 space-y-4">
                    <div class="flex items-center justify-between">
                        <h3 class="font-bold text-white text-base">Submissions & Grades</h3>
                        <span class="text-[11px] font-mono text-zinc-400">Private per student</span>
                    </div>
                    <div id="list-submissions" class="space-y-3"></div>
                </div>
            </section>

            <!-- 6. QUIZZES -->
            <section id="sec-quizzes" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Quizzes</h2>
                        <p class="text-xs text-zinc-400">Take auto-graded MCQ quizzes directly on the platform or open external forms.</p>
                    </div>
                    <div class="flex flex-wrap gap-2">
                        <button onclick="openQuizBuilderModal()" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2">
                            <i data-lucide="sparkles" class="w-4 h-4"></i> Build Interactive MCQ Quiz
                        </button>
                        <button onclick="openCreateModal('quiz')" class="teacher-only px-4 py-2.5 rounded-xl bg-white/[0.08] hover:bg-white/[0.12] text-white font-semibold text-xs flex items-center gap-2">
                            <i data-lucide="link" class="w-4 h-4 text-periwinkle"></i> Add External Link Quiz
                        </button>
                    </div>
                </div>
                <div id="list-quizzes" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5"></div>
            </section>

            <!-- 7. EXAMS -->
            <section id="sec-exams" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Exams & Auto-Calculated Grades</h2>
                        <p class="text-xs text-zinc-400">Dynamic IGCSE grade boundaries (A*, A, B, C, D, U) calculated automatically.</p>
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

                <div id="list-exams" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5"></div>

                <div class="glass-card rounded-3xl p-6 space-y-4">
                    <div>
                        <h3 class="font-bold text-white text-base">Graded Exam Results</h3>
                        <p class="text-xs text-zinc-400">Students see their own exam scores; Coaches see the entire cohort.</p>
                    </div>
                    <div id="list-exam-results"></div>
                </div>
            </section>

            <!-- 8. PERFORMANCE -->
            <section id="sec-performance" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Performance Tracker</h2>
                        <p class="text-xs text-zinc-400">Continuous assessment history across quizzes, homework, and mocks.</p>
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
                        <p class="text-xs text-zinc-400">Top-performing students ranked by total points earned (Homework, Quizzes & Coach Awards).</p>
                    </div>
                    <button onclick="openCreateModal('leaderboard')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2 self-start">
                        <i data-lucide="plus" class="w-4 h-4"></i> Award / Add Points
                    </button>
                </div>
                <div id="list-leaderboard" class="glass-card rounded-3xl p-6"></div>
            </section>

            <!-- 10. SESSION LOG -->
            <section id="sec-session" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Sessions Log</h2>
                        <p class="text-xs text-zinc-400">Syllabus topics covered in each session and attendance notes.</p>
                    </div>
                    <button onclick="openCreateModal('session')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2 self-start">
                        <i data-lucide="plus" class="w-4 h-4"></i> Log Session
                    </button>
                </div>
                <div id="list-session" class="grid grid-cols-1 md:grid-cols-2 gap-5"></div>
            </section>

            <!-- 11. STUDENTS DIRECTORY, SCHOOLS & PARENT PDF GENERATOR (COACH ONLY) -->
            <section id="sec-students" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Students & Schools Management (Coach Only)</h2>
                        <p class="text-xs text-zinc-400">View all students & pending approvals with their school, remove students or schools, and export full Parent PDF reports.</p>
                    </div>
                    <div class="flex flex-wrap gap-2">
                        <input id="students-search-input" oninput="renderAll()" type="text" placeholder="Search student or school..." class="px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-xs text-white focus:outline-none focus:border-amber-400">
                    </div>
                </div>

                <div class="glass-card rounded-3xl p-6 space-y-4 border border-amber-500/20">
                    <div class="flex items-center justify-between">
                        <h3 class="font-bold text-amber-300 text-base flex items-center gap-2">
                            <i data-lucide="clock" class="w-4 h-4"></i> Pending Students (Waiting Approval)
                        </h3>
                        <span id="pending-students-count-pill" class="px-2.5 py-0.5 rounded-full bg-amber-500/15 text-amber-300 font-mono text-xs">0</span>
                    </div>
                    <div id="list-pending-students" class="space-y-3"></div>
                </div>

                <div class="glass-card rounded-3xl p-6 space-y-4">
                    <div class="flex items-center justify-between">
                        <h3 class="font-bold text-white text-base flex items-center gap-2">
                            <i data-lucide="users" class="w-4 h-4 text-periwinkle"></i> All Enrolled Students
                        </h3>
                        <span id="all-students-count-pill" class="px-2.5 py-0.5 rounded-full bg-white/10 text-zinc-300 font-mono text-xs">0</span>
                    </div>
                    <div id="list-all-students" class="space-y-3"></div>
                </div>

                <div class="glass-card rounded-3xl p-6 space-y-4 border border-rose-500/15">
                    <div>
                        <h3 class="font-bold text-white text-base flex items-center gap-2">
                            <i data-lucide="building-2" class="w-4 h-4 text-rose-400"></i> Registered Schools
                        </h3>
                        <p class="text-xs text-zinc-400 mt-0.5">Delete a school if you no longer teach there (removes the school from registration dropdowns).</p>
                    </div>
                    <div id="list-registered-schools" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3"></div>
                </div>
            </section>

            <!-- 12. REPORTS & REPORTED ISSUES -->
            <section id="sec-reports" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-white">Reports & Reported Issues</h2>
                        <p class="text-xs text-zinc-400">Progress reports, pending approvals, and student-submitted issues.</p>
                    </div>
                    <div class="flex gap-2">
                        <button onclick="openIssueModal()" class="px-4 py-2.5 rounded-xl bg-rose-500/15 hover:bg-rose-500/25 text-rose-300 border border-rose-500/30 font-semibold text-xs flex items-center gap-1.5">
                            <i data-lucide="flag" class="w-3.5 h-3.5"></i> Report an Issue
                        </button>
                        <button onclick="openCreateModal('report')" class="teacher-only px-4 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-2">
                            <i data-lucide="plus" class="w-4 h-4"></i> Create Student Report
                        </button>
                    </div>
                </div>

                <div class="glass-card rounded-3xl p-6 space-y-4">
                    <h3 class="font-bold text-white text-base flex items-center gap-2">
                        <i data-lucide="alert-circle" class="w-4 h-4 text-rose-400"></i> Approvals & Reported Issues
                    </h3>
                    <div id="list-issues" class="space-y-3"></div>
                </div>

                <div id="list-reports" class="grid grid-cols-1 md:grid-cols-2 gap-5"></div>
            </section>

        </main>
    </div>

    <!-- ==================== BUILT-IN RECORDING VIDEO PLAYER MODAL ==================== -->
    <div id="recording-player-modal" class="fixed inset-0 z-[75] hidden items-center justify-center p-4 bg-black/85 backdrop-blur-sm">
        <div class="glass-card rounded-3xl max-w-4xl w-full p-5 sm:p-6 border border-white/10 relative max-h-[92vh] overflow-y-auto space-y-4">
            <div class="flex items-start justify-between gap-3">
                <div>
                    <span id="player-rec-topic" class="text-[10px] font-mono uppercase tracking-widest text-periwinkle">RECORDED SESSION</span>
                    <h3 id="player-rec-title" class="text-lg font-bold text-white mt-0.5">Session Video</h3>
                </div>
                <button onclick="closeRecordingPlayer()" class="w-8 h-8 rounded-xl bg-white/5 text-zinc-400 hover:text-white flex items-center justify-center shrink-0">
                    <i data-lucide="x" class="w-4 h-4"></i>
                </button>
            </div>

            <div id="player-video-stage" class="w-full aspect-video rounded-2xl bg-black overflow-hidden border border-white/10 flex items-center justify-center"></div>

            <div class="p-4 rounded-2xl bg-obsidian border border-white/[0.08] flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div class="space-y-1 flex-1">
                    <div class="flex items-center justify-between text-xs">
                        <span class="text-zinc-300 font-semibold">Your Session Watch Progress:</span>
                        <span id="player-pct-label" class="font-mono font-bold text-amber-400">0%</span>
                    </div>
                    <input id="player-pct-slider" type="range" min="0" max="100" value="0" oninput="manualUpdateWatchPercent(this.value)" class="w-full accent-amber-400 cursor-pointer">
                    <p class="text-[11px] text-zinc-400">Progress updates automatically while watching or by dragging the slider above.</p>
                </div>
                <div class="flex items-center gap-2 shrink-0">
                    <button onclick="manualUpdateWatchPercent(100)" class="px-3.5 py-2 rounded-xl bg-emerald-500/20 hover:bg-emerald-500/30 border border-emerald-500/30 text-emerald-300 text-xs font-bold">
                        ✓ Complete (100%)
                    </button>
                    <a id="player-external-fallback" href="#" target="_blank" rel="noopener" class="px-3 py-2 rounded-xl bg-white/[0.06] hover:bg-white/[0.12] text-zinc-300 text-xs font-semibold flex items-center gap-1">
                        <i data-lucide="external-link" class="w-3.5 h-3.5"></i> External Link
                    </a>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== PROFILE & COACH ADMIN MODAL ==================== -->
    <div id="profile-modal" class="fixed inset-0 z-[70] hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="glass-card rounded-3xl max-w-md w-full p-6 border border-white/10 relative max-h-[90vh] overflow-y-auto space-y-5">
            <button onclick="closeProfileModal()" class="absolute top-5 right-5 w-8 h-8 rounded-xl bg-white/5 text-zinc-400 hover:text-white flex items-center justify-center">
                <i data-lucide="x" class="w-4 h-4"></i>
            </button>

            <div>
                <span class="text-[10px] font-mono uppercase tracking-widest text-amber-400">ACCOUNT & PROFILE SETTINGS</span>
                <h3 class="text-xl font-extrabold text-white mt-1">My Profile</h3>
            </div>

            <div id="profile-details-card" class="p-4 rounded-2xl bg-obsidian border border-white/10 space-y-1.5 text-xs"></div>

            <div class="grid grid-cols-2 gap-2.5">
                <button onclick="closeProfileModal(); openAuthModal('login');" class="py-2.5 rounded-xl bg-white/[0.06] hover:bg-white/[0.12] text-white font-semibold text-xs">
                    Switch Account
                </button>
                <button id="btn-logout-profile" onclick="logoutUser(); closeProfileModal();" class="py-2.5 rounded-xl bg-white/[0.06] hover:bg-white/[0.12] text-zinc-300 font-semibold text-xs">
                    Sign Out
                </button>
            </div>

            <div id="profile-delete-wrap" class="pt-3 border-t border-white/10 space-y-2 hidden">
                <p class="text-[11px] text-zinc-400">Need to remove your current account permanently?</p>
                <button onclick="deleteOwnAccount()" class="w-full py-2.5 rounded-xl bg-rose-500/15 hover:bg-rose-500/25 border border-rose-500/30 text-rose-300 font-bold text-xs flex items-center justify-center gap-1.5">
                    <i data-lucide="trash-2" class="w-3.5 h-3.5"></i> Delete My Account Permanently
                </button>
            </div>

            <div id="coach-profile-admin-wrap" class="pt-3 border-t border-amber-500/20 space-y-3 hidden">
                <div class="flex items-center justify-between">
                    <span class="text-xs font-bold text-amber-400 flex items-center gap-1.5">
                        <i data-lucide="shield-check" class="w-4 h-4"></i> Coach Admin Vault
                    </span>
                    <span class="text-[10px] font-mono text-zinc-400">Master Pass Required</span>
                </div>
                <p class="text-[11px] text-zinc-400">
                    Use the special Coach Admin password to add a new Coach/Student account directly or add a new school.
                </p>

                <div class="space-y-2.5 p-3.5 rounded-2xl bg-obsidian border border-amber-500/25">
                    <input id="admin-vault-pass" type="password" placeholder="Enter Admin Password" class="w-full px-3 py-2 rounded-xl bg-sidebar border border-amber-500/30 text-xs text-white font-mono">
                    <select id="admin-vault-role" class="w-full px-3 py-2 rounded-xl bg-sidebar border border-white/10 text-xs text-white">
                        <option value="coach">Add New Coach Account + School</option>
                        <option value="student">Add Approved Student Account</option>
                    </select>
                    <input id="admin-vault-name" type="text" placeholder="Full Name" class="w-full px-3 py-2 rounded-xl bg-sidebar border border-white/10 text-xs text-white">
                    <input id="admin-vault-email" type="email" placeholder="Email Address" class="w-full px-3 py-2 rounded-xl bg-sidebar border border-white/10 text-xs text-white">
                    <input id="admin-vault-school" type="text" placeholder="School Name" class="w-full px-3 py-2 rounded-xl bg-sidebar border border-white/10 text-xs text-white">
                    <input id="admin-vault-userpass" type="password" placeholder="Account Login Password (min 6 chars)" class="w-full px-3 py-2 rounded-xl bg-sidebar border border-white/10 text-xs text-white">
                    <button type="button" onclick="adminCreateAccountFromProfile()" class="w-full py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs">
                        Verify & Add Account / School
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== PARENT PDF REPORT PREVIEW MODAL ==================== -->
    <div id="parent-pdf-modal" class="fixed inset-0 z-[75] hidden items-center justify-center p-4 bg-black/85 backdrop-blur-sm">
        <div class="glass-card rounded-3xl max-w-3xl w-full p-6 border border-white/10 relative max-h-[92vh] overflow-y-auto space-y-4">
            <div class="flex items-center justify-between gap-3 border-b border-white/10 pb-3">
                <div>
                    <span class="text-[10px] font-mono uppercase tracking-widest text-amber-400">PARENT PROGRESS REPORT</span>
                    <h3 id="pdf-modal-student-title" class="text-lg font-bold text-white">Student Report Preview</h3>
                </div>
                <div class="flex items-center gap-2">
                    <button onclick="downloadParentReportPDF()" class="px-4 py-2 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center gap-1.5 shadow-lg shadow-amber-500/20">
                        <i data-lucide="file-down" class="w-4 h-4"></i> Download PDF for Parent
                    </button>
                    <button onclick="closeParentPdfModal()" class="w-8 h-8 rounded-xl bg-white/5 text-zinc-400 hover:text-white flex items-center justify-center">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>
            </div>

            <div class="bg-zinc-900/60 p-3 sm:p-5 rounded-2xl overflow-x-auto">
                <div id="parent-pdf-printable-area" class="bg-white text-zinc-900 p-8 rounded-xl shadow-xl max-w-2xl mx-auto font-sans"></div>
            </div>
        </div>
    </div>

    <!-- ==================== UNIVERSAL CREATE MODAL ==================== -->
    <div id="create-modal" class="fixed inset-0 z-[70] hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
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

    <!-- ==================== INTERACTIVE QUIZ BUILDER MODAL (COACH) ==================== -->
    <div id="quiz-builder-modal" class="fixed inset-0 z-[70] hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="glass-card rounded-3xl max-w-2xl w-full p-6 border border-white/10 relative max-h-[90vh] overflow-y-auto space-y-4">
            <button onclick="closeQuizBuilderModal()" class="absolute top-5 right-5 w-8 h-8 rounded-xl bg-white/5 text-zinc-400 hover:text-white flex items-center justify-center">
                <i data-lucide="x" class="w-4 h-4"></i>
            </button>
            <div>
                <span class="text-[10px] font-mono uppercase tracking-widest text-amber-400">AUTO-GRADED ASSESSMENT</span>
                <h3 class="text-lg font-bold text-white">Build Interactive MCQ Quiz</h3>
            </div>
            <form onsubmit="saveInteractiveQuiz(event)" class="space-y-4">
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                    <input id="qb-title" required placeholder="Quiz Title (e.g., Differentiation Q1)" class="px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input id="qb-topic" required placeholder="Topic (e.g., Calculus)" class="px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input id="qb-duration" required placeholder="Time (e.g., 15 mins)" class="px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                </div>

                <div id="qb-questions-container" class="space-y-3"></div>

                <button type="button" onclick="addQuizQuestionRow()" class="w-full py-2 rounded-xl border border-dashed border-amber-500/40 text-amber-300 text-xs font-semibold hover:bg-amber-500/10">
                    + Add Another Question
                </button>

                <div class="flex gap-2.5 pt-2">
                    <button type="button" onclick="closeQuizBuilderModal()" class="flex-1 py-2.5 rounded-xl bg-white/5 text-xs font-semibold text-zinc-300">Cancel</button>
                    <button type="submit" class="flex-1 py-2.5 rounded-xl bg-gold-gradient text-obsidian text-xs font-bold">Publish Quiz</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ==================== TAKE INTERACTIVE QUIZ MODAL (STUDENT) ==================== -->
    <div id="take-quiz-modal" class="fixed inset-0 z-[70] hidden items-center justify-center p-4 bg-black/85 backdrop-blur-sm">
        <div class="glass-card rounded-3xl max-w-2xl w-full p-6 border border-white/10 relative max-h-[90vh] overflow-y-auto space-y-4">
            <button onclick="closeTakeQuizModal()" class="absolute top-5 right-5 w-8 h-8 rounded-xl bg-white/5 text-zinc-400 hover:text-white flex items-center justify-center">
                <i data-lucide="x" class="w-4 h-4"></i>
            </button>
            <div id="take-quiz-header"></div>
            <form id="take-quiz-form" onsubmit="submitInteractiveQuiz(event)" class="space-y-4"></form>
        </div>
    </div>

    <!-- ==================== AUTH MODAL ==================== -->
    <div id="auth-modal" class="fixed inset-0 z-[80] hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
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

            <form id="auth-signup-form" onsubmit="handleSignup(event)" class="space-y-3.5 hidden">
                <div>
                    <label class="block text-xs text-zinc-300 mb-1">Full Name / الاسم الكامل</label>
                    <input id="signup-name" type="text" required placeholder="Your full name" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                </div>
                <div>
                    <label class="block text-xs text-zinc-300 mb-1">Email Address / البريد الإلكتروني</label>
                    <input id="signup-email" type="email" required placeholder="you@example.com" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                </div>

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

                <div id="signup-coach-school-wrap" class="hidden">
                    <label class="block text-xs text-amber-300 mb-1">School Name / اكتب اسم المدرسة (للـ Coach)</label>
                    <input id="signup-coach-school" type="text" placeholder="e.g., The Royal College International School" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-amber-500/30 text-sm text-white">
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

    <!-- ==================== FORGOT PASSWORD MODAL ==================== -->
    <div id="forgot-modal" class="fixed inset-0 z-[80] hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="glass-card rounded-3xl max-w-md w-full p-6 border border-white/10 relative max-h-[90vh] overflow-y-auto space-y-4">
            <button onclick="closeForgotPasswordModal()" class="absolute top-5 right-5 w-8 h-8 rounded-xl bg-white/5 text-zinc-400 hover:text-white flex items-center justify-center">
                <i data-lucide="x" class="w-4 h-4"></i>
            </button>
            <div>
                <span class="text-[10px] font-mono uppercase tracking-widest text-amber-400">SENDER: thecoachigcse@gmail.com</span>
                <h3 class="text-lg font-extrabold text-white mt-1">Forgot Password</h3>
                <p class="text-xs text-zinc-400 mt-1">Enter your account email to dispatch a password reset code from <strong class="text-white">thecoachigcse@gmail.com</strong>.</p>
            </div>

            <form id="forgot-request-form" onsubmit="sendResetEmailFromCoach(event)" class="space-y-3">
                <div>
                    <label class="block text-xs text-zinc-300 mb-1">Account Email</label>
                    <input id="reset-email-input" type="email" required placeholder="student@example.com" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                </div>
                <button type="submit" class="w-full py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs sm:text-sm">
                    Send Reset Email
                </button>
            </form>

            <div id="reset-confirm-box" class="hidden pt-3 border-t border-white/10 space-y-3">
                <div id="reset-email-preview" class="p-3 rounded-2xl bg-obsidian border border-amber-500/25 text-xs text-zinc-300 font-mono space-y-1"></div>
                <form onsubmit="completePasswordReset(event)" class="space-y-2.5">
                    <input id="reset-token-input" type="text" required placeholder="Enter Reset Code" class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white font-mono">
                    <input id="reset-new-pass-input" type="password" required minlength="6" placeholder="New Password (min 6 chars)" class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <button type="submit" class="w-full py-2 rounded-xl sidebar-pill-active text-xs font-semibold">
                        Update Password Now
                    </button>
                </form>
            </div>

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
    <div id="issue-modal" class="fixed inset-0 z-[70] hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="glass-card rounded-3xl max-w-md w-full p-6 border border-white/10 relative space-y-4">
            <button onclick="closeIssueModal()" class="absolute top-5 right-5 w-8 h-8 rounded-xl bg-white/5 text-zinc-400 hover:text-white flex items-center justify-center">
                <i data-lucide="x" class="w-4 h-4"></i>
            </button>
            <div>
                <h3 class="text-lg font-bold text-white">Report an Issue</h3>
                <p class="text-xs text-zinc-400 mt-1">Flag an exam score, homework grade, link, or technical issue for the Coach.</p>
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
                    Submit Issue to Coach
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

        window.syncToFirebaseRealtime = function(sharedPayload) {
            skipNextRemoteSync = true;
            const sanitized = JSON.parse(JSON.stringify(sharedPayload || {}));
            delete sanitized.currentUser;
            set(academyRef, sanitized).catch((err) => {
                skipNextRemoteSync = false;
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
        const STORAGE_KEY = 'the_coach_math_academy_v5';
        const SESSION_KEY = 'the_coach_active_session_v1';
        const COACH_SENDER_EMAIL = 'thecoachigcse@gmail.com';
        const COACH_ACCESS_CODE = '200867';
        const COACH_ADMIN_VAULT_CODE = '200869';
        const HW_SUBMISSION_POINTS = 10;

        let coachVerifiedForSignup = false;
        let activeQuizBeingTaken = null;
        let activePdfStudentName = '';
        let activePlayerRecording = null;
        let watchTrackerTimer = null;
        let watchElapsedSeconds = 0;
        let watchBasePercent = 5;

        const defaultData = {
            currentUser: null,
            schools: [],
            users: [],
            pendingResets: {},
            settings: {
                emailjsService: '',
                emailjsTemplate: '',
                emailjsKey: '',
                relayWebhook: '',
                teacherCode: COACH_ACCESS_CODE
            },
            announcements: [],
            watchedRecordings: {},
            watchLogs: [],
            live: [],
            recordings: [],
            documents: [],
            homework: [],
            submissions: [],
            quizzes: [],
            exams: [],
            examResults: [],
            performance: [],
            leaderboard: [],
            session: [],
            reports: [],
            issues: []
        };

        function readStoredSessionUser() {
            try {
                const raw = sessionStorage.getItem(SESSION_KEY) || localStorage.getItem(SESSION_KEY);
                return raw ? JSON.parse(raw) : null;
            } catch (_) {
                return null;
            }
        }

        function writeStoredSessionUser(userObj) {
            try {
                if (userObj) {
                    const serialized = JSON.stringify(userObj);
                    sessionStorage.setItem(SESSION_KEY, serialized);
                    localStorage.setItem(SESSION_KEY, serialized);
                } else {
                    sessionStorage.removeItem(SESSION_KEY);
                    localStorage.removeItem(SESSION_KEY);
                }
            } catch (_) {}
        }

        function resolveCurrentUserFromUsers(sessionUser, usersList) {
            if (!sessionUser || !sessionUser.id) return null;
            const found = (usersList || []).find(u => u.id === sessionUser.id);
            if (!found) return null;
            return {
                id: found.id,
                name: found.name,
                email: found.email,
                role: found.role,
                school: found.school || '',
                status: found.status || 'approved'
            };
        }

        function normalizeAcademyPayload(parsed) {
            const base = structuredClone(defaultData);
            const merged = {
                ...base,
                ...(parsed || {}),
                settings: { ...base.settings, ...((parsed && parsed.settings) || {}) }
            };
            const arrayKeys = [
                'schools', 'users', 'announcements', 'watchLogs', 'live', 'recordings', 'documents',
                'homework', 'submissions', 'quizzes', 'exams', 'examResults',
                'performance', 'leaderboard', 'session', 'reports', 'issues'
            ];
            arrayKeys.forEach((k) => {
                if (!Array.isArray(merged[k])) {
                    merged[k] = merged[k] && typeof merged[k] === 'object' ? Object.values(merged[k]) : [];
                }
            });
            if (!merged.pendingResets || typeof merged.pendingResets !== 'object') merged.pendingResets = {};
            if (!merged.watchedRecordings || typeof merged.watchedRecordings !== 'object') merged.watchedRecordings = {};

            const candidateSession = readStoredSessionUser() || parsed?.currentUser || null;
            merged.currentUser = resolveCurrentUserFromUsers(candidateSession, merged.users);
            writeStoredSessionUser(merged.currentUser);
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
            db = normalizeAcademyPayload(remoteVal);
            recalculateAllExamGrades();
            try { localStorage.setItem(STORAGE_KEY, JSON.stringify(db)); } catch (_) {}
            renderAll();
        };

        function saveData() {
            writeStoredSessionUser(db.currentUser);
            try { localStorage.setItem(STORAGE_KEY, JSON.stringify(db)); } catch (_) {}
            if (typeof window.syncToFirebaseRealtime === 'function') {
                window.syncToFirebaseRealtime(db);
            }
            renderAll();
        }

        // ==================== ACCESS CONTROL HELPERS ====================
        function isApprovedUser() {
            if (!db.currentUser) return false;
            if (db.currentUser.role === 'student' && db.currentUser.status !== 'approved') {
                return false;
            }
            return true;
        }

        function isTeacher() {
            return Boolean(
                db.currentUser &&
                (db.currentUser.role === 'teacher' || db.currentUser.role === 'coach') &&
                db.currentUser.status !== 'pending'
            );
        }

        function enforceAccessGate() {
            const gate = document.getElementById('access-gate-overlay');
            const unauthView = document.getElementById('gate-unauthenticated-view');
            const pendingView = document.getElementById('gate-pending-view');
            const pendingDetails = document.getElementById('gate-pending-details');
            const workspace = document.getElementById('main-workspace');
            const sidebar = document.getElementById('left-sidebar');

            if (!db.currentUser) {
                gate.classList.remove('hidden');
                gate.classList.add('flex');
                unauthView.classList.remove('hidden');
                pendingView.classList.add('hidden');
                workspace.classList.add('pointer-events-none', 'select-none', 'blur-sm');
                sidebar.classList.add('pointer-events-none', 'select-none', 'blur-sm');
                return false;
            }

            if (db.currentUser.role === 'student' && db.currentUser.status !== 'approved') {
                gate.classList.remove('hidden');
                gate.classList.add('flex');
                unauthView.classList.add('hidden');
                pendingView.classList.remove('hidden');
                pendingDetails.textContent = `Hi ${db.currentUser.name}, your account for ${db.currentUser.school || 'your school'} is currently pending Coach approval.`;
                workspace.classList.add('pointer-events-none', 'select-none', 'blur-sm');
                sidebar.classList.add('pointer-events-none', 'select-none', 'blur-sm');
                return false;
            }

            gate.classList.add('hidden');
            gate.classList.remove('flex');
            workspace.classList.remove('pointer-events-none', 'select-none', 'blur-sm');
            sidebar.classList.remove('pointer-events-none', 'select-none', 'blur-sm');
            return true;
        }

        function fileToBase64(file) {
            return new Promise((resolve, reject) => {
                if (file.size > 2.2 * 1024 * 1024) {
                    reject(new Error('File is larger than 2MB. Please upload to Google Drive and paste the link instead.'));
                    return;
                }
                const reader = new FileReader();
                reader.onload = () => resolve(reader.result);
                reader.onerror = (err) => reject(err);
                reader.readAsDataURL(file);
            });
        }

        function getActiveSchool() {
            if (!isApprovedUser()) return '';
            return db.currentUser?.school || '';
        }

        function switchCoachActiveSchool(newSchool) {
            if (!isTeacher() || !db.currentUser) return;
            db.currentUser.school = newSchool;
            const userObj = db.users.find(u => u.id === db.currentUser.id);
            if (userObj) userObj.school = newSchool;
            saveData();
            showToast(`Switched active workspace to ${newSchool}`);
        }

        function registerSchoolIfNeeded(schoolName) {
            const clean = (schoolName || '').trim();
            if (!clean) return '';
            const exists = db.schools.some(s => s.toLowerCase() === clean.toLowerCase());
            if (!exists) db.schools.push(clean);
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

        // ==================== RECORDING PLAYER & LIVE COACH WATCH TRACKER ====================
        function parseDurationToSeconds(durStr) {
            if (!durStr) return 1800;
            const str = String(durStr).toLowerCase();
            let total = 0;
            const hMatch = str.match(/(\d+)\s*h/);
            const mMatch = str.match(/(\d+)\s*m/);
            const sMatch = str.match(/(\d+)\s*s/);
            if (hMatch) total += parseInt(hMatch[1], 10) * 3600;
            if (mMatch) total += parseInt(mMatch[1], 10) * 60;
            if (sMatch) total += parseInt(sMatch[1], 10);
            if (total === 0) {
                const num = parseInt(str, 10);
                if (!isNaN(num)) total = num * 60;
            }
            return total > 0 ? total : 1800;
        }

        function getYouTubeEmbedUrl(url) {
            if (!url) return null;
            const ytMatch = url.match(/(?:youtube\.com\/(?:watch\?v=|embed\/|shorts\/)|youtu\.be\/)([a-zA-Z0-9_-]{11})/);
            if (ytMatch && ytMatch[1]) {
                return `https://www.youtube.com/embed/${ytMatch[1]}?autoplay=1&rel=0`;
            }
            const driveMatch = url.match(/drive\.google\.com\/file\/d\/([a-zA-Z0-9_-]+)/);
            if (driveMatch && driveMatch[1]) {
                return `https://drive.google.com/file/d/${driveMatch[1]}/preview`;
            }
            return null;
        }

        function formatDateTimeNow() {
            const d = new Date();
            return d.toLocaleDateString() + ' ' + d.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
        }

        function upsertStudentWatchLog(rec, pctOverride = null, isClosed = false) {
            if (!isApprovedUser() || isTeacher()) return;
            const studentId = db.currentUser.id;
            const studentName = db.currentUser.name;
            const studentEmail = db.currentUser.email;
            const school = getActiveSchool();
            const nowStr = formatDateTimeNow();

            let existing = db.watchLogs.find(l => l.studentId === studentId && l.recId === rec.id);
            if (!existing) {
                existing = {
                    id: 'wlog-' + Date.now() + '-' + Math.random().toString(36).slice(2, 5),
                    school,
                    studentId,
                    studentName,
                    studentEmail,
                    recId: rec.id,
                    recTitle: rec.title,
                    percentage: pctOverride !== null ? Math.min(100, Math.max(0, Math.round(pctOverride))) : 5,
                    startedAt: nowStr,
                    lastUpdatedAt: nowStr,
                    status: isClosed ? 'Paused / Left' : 'Watching Now'
                };
                db.watchLogs.unshift(existing);
            } else {
                if (pctOverride !== null) {
                    existing.percentage = Math.max(existing.percentage || 0, Math.min(100, Math.round(pctOverride)));
                }
                existing.lastUpdatedAt = nowStr;
                if (existing.percentage >= 100) {
                    existing.status = 'Completed';
                } else {
                    existing.status = isClosed ? 'Paused / Left' : 'Watching Now';
                }
            }

            if (existing.percentage >= 90) {
                if (!Array.isArray(db.watchedRecordings[studentId])) db.watchedRecordings[studentId] = [];
                if (!db.watchedRecordings[studentId].includes(rec.id)) {
                    db.watchedRecordings[studentId].push(rec.id);
                }
            }

            saveData();
        }

        function openRecordingPlayer(recId) {
            if (!isApprovedUser()) return;
            const rec = db.recordings.find(r => r.id === recId);
            if (!rec) return;
            activePlayerRecording = rec;
            watchElapsedSeconds = 0;

            document.getElementById('player-rec-topic').textContent = `${rec.topic} • ${rec.duration || 'Recorded Session'}`;
            document.getElementById('player-rec-title').textContent = rec.title;
            document.getElementById('player-external-fallback').href = rec.url;

            const stage = document.getElementById('player-video-stage');
            const embedUrl = getYouTubeEmbedUrl(rec.url);
            const isDirectVideo = /\.(mp4|webm|ogg)(\?.*)?$/i.test(rec.url || '');

            if (embedUrl) {
                stage.innerHTML = `<iframe src="${escapeHTML(embedUrl)}" class="w-full h-full border-0" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen></iframe>`;
            } else if (isDirectVideo) {
                stage.innerHTML = `<video id="native-rec-video" src="${escapeHTML(rec.url)}" controls autoplay class="w-full h-full"></video>`;
                setTimeout(() => {
                    const vid = document.getElementById('native-rec-video');
                    if (vid) {
                        vid.ontimeupdate = () => {
                            if (vid.duration > 0) {
                                const realPct = Math.round((vid.currentTime / vid.duration) * 100);
                                updatePlayerSliderUI(realPct);
                                upsertStudentWatchLog(rec, realPct, false);
                            }
                        };
                    }
                }, 100);
            } else {
                stage.innerHTML = `
                    <div class="p-6 text-center space-y-3">
                        <p class="text-sm text-zinc-300">Click below to open the recording video in a new window while keeping this tracker open:</p>
                        <a href="${escapeHTML(rec.url)}" target="_blank" rel="noopener" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs">
                            <i data-lucide="play" class="w-4 h-4"></i> Launch Video Stream
                        </a>
                    </div>
                `;
            }

            let initialPct = 5;
            if (!isTeacher()) {
                const prev = db.watchLogs.find(l => l.studentId === db.currentUser.id && l.recId === rec.id);
                if (prev && prev.percentage > 5) initialPct = prev.percentage;
                watchBasePercent = initialPct;
                upsertStudentWatchLog(rec, initialPct, false);
            }
            updatePlayerSliderUI(initialPct);

            if (watchTrackerTimer) clearInterval(watchTrackerTimer);
            const totalDurationSec = parseDurationToSeconds(rec.duration);
            watchTrackerTimer = setInterval(() => {
                if (!activePlayerRecording || !isApprovedUser() || isTeacher()) return;
                watchElapsedSeconds += 5;
                const elapsedPct = Math.round((watchElapsedSeconds / totalDurationSec) * 100);
                const computedPct = Math.min(100, Math.max(Number(document.getElementById('player-pct-slider')?.value || watchBasePercent), watchBasePercent + elapsedPct));
                updatePlayerSliderUI(computedPct);
                upsertStudentWatchLog(rec, computedPct, false);
            }, 5000);

            const m = document.getElementById('recording-player-modal');
            m.classList.remove('hidden');
            m.classList.add('flex');
            lucide.createIcons();
        }

        function updatePlayerSliderUI(pct) {
            const safePct = Math.min(100, Math.max(0, Number(pct) || 0));
            const slider = document.getElementById('player-pct-slider');
            const label = document.getElementById('player-pct-label');
            if (slider) slider.value = safePct;
            if (label) label.textContent = `${safePct}%`;
        }

        function manualUpdateWatchPercent(val) {
            if (!isApprovedUser()) return;
            const pct = Math.min(100, Math.max(0, Number(val) || 0));
            watchBasePercent = pct;
            watchElapsedSeconds = 0;
            updatePlayerSliderUI(pct);
            if (activePlayerRecording && !isTeacher()) {
                upsertStudentWatchLog(activePlayerRecording, pct, false);
                if (pct === 100) showToast('Session marked 100% completed!');
            }
        }

        function closeRecordingPlayer() {
            if (watchTrackerTimer) {
                clearInterval(watchTrackerTimer);
                watchTrackerTimer = null;
            }
            if (activePlayerRecording && isApprovedUser() && !isTeacher()) {
                const sliderVal = Number(document.getElementById('player-pct-slider')?.value || 5);
                upsertStudentWatchLog(activePlayerRecording, sliderVal, true);
            }
            activePlayerRecording = null;
            document.getElementById('player-video-stage').innerHTML = '';
            document.getElementById('recording-player-modal').classList.add('hidden');
            document.getElementById('recording-player-modal').classList.remove('flex');
        }

        function toggleRecordingWatched(recId) {
            if (!isApprovedUser()) return;
            const uid = db.currentUser.id;
            const rec = db.recordings.find(r => r.id === recId);
            if (!Array.isArray(db.watchedRecordings[uid])) db.watchedRecordings[uid] = [];
            const idx = db.watchedRecordings[uid].indexOf(recId);
            if (idx === -1) {
                db.watchedRecordings[uid].push(recId);
                if (rec && !isTeacher()) upsertStudentWatchLog(rec, 100, true);
                showToast('Marked as Watched (100%)!');
            } else {
                db.watchedRecordings[uid].splice(idx, 1);
                showToast('Unmarked.');
            }
            saveData();
        }

        // ==================== PROFILE MODAL & ADMIN VAULT ====================
        function openProfileModal() {
            if (!db.currentUser) {
                openAuthModal('login');
                return;
            }
            const card = document.getElementById('profile-details-card');
            const delWrap = document.getElementById('profile-delete-wrap');
            const adminWrap = document.getElementById('coach-profile-admin-wrap');

            const isCoachUser = isTeacher();
            card.innerHTML = `
                <div class="flex items-center justify-between">
                    <span class="text-zinc-400">Name:</span>
                    <span class="font-bold text-white">${escapeHTML(db.currentUser.name)}</span>
                </div>
                <div class="flex items-center justify-between">
                    <span class="text-zinc-400">Email:</span>
                    <span class="font-mono text-zinc-200">${escapeHTML(db.currentUser.email)}</span>
                </div>
                <div class="flex items-center justify-between">
                    <span class="text-zinc-400">Role:</span>
                    <span class="font-mono font-bold ${isCoachUser ? 'text-amber-400' : 'text-periwinkle'}">${isCoachUser ? 'Coach / Admin' : 'Student'}</span>
                </div>
                <div class="flex items-center justify-between">
                    <span class="text-zinc-400">School:</span>
                    <span class="font-semibold text-white">${escapeHTML(db.currentUser.school || 'Not Assigned')}</span>
                </div>
            `;

            delWrap.classList.remove('hidden');
            if (isCoachUser) {
                adminWrap.classList.remove('hidden');
            } else {
                adminWrap.classList.add('hidden');
            }

            const m = document.getElementById('profile-modal');
            m.classList.remove('hidden');
            m.classList.add('flex');
            lucide.createIcons();
        }

        function closeProfileModal() {
            document.getElementById('profile-modal').classList.add('hidden');
            document.getElementById('profile-modal').classList.remove('flex');
        }

        function deleteOwnAccount() {
            if (!db.currentUser) return;
            const confirmDel = confirm(`Are you sure you want to permanently delete your account (${db.currentUser.email})?`);
            if (!confirmDel) return;

            const uid = db.currentUser.id;
            db.users = db.users.filter(u => u.id !== uid);
            db.currentUser = null;
            saveData();
            closeProfileModal();
            showToast('Your account has been permanently deleted.');
        }

        function adminCreateAccountFromProfile() {
            if (!isTeacher()) return;
            const passInput = (document.getElementById('admin-vault-pass')?.value || '').trim();
            if (passInput !== COACH_ADMIN_VAULT_CODE) {
                showToast('Wrong Coach Admin Password! Access denied.');
                return;
            }

            const role = document.getElementById('admin-vault-role').value;
            const name = document.getElementById('admin-vault-name').value.trim();
            const email = document.getElementById('admin-vault-email').value.trim().toLowerCase();
            const rawSchool = document.getElementById('admin-vault-school').value.trim();
            const userPass = document.getElementById('admin-vault-userpass').value;

            if (!name || !email || !rawSchool || userPass.length < 6) {
                showToast('Please fill all fields (password must be at least 6 characters).');
                return;
            }
            if (db.users.some(u => u.email === email)) {
                showToast('An account with this email already exists.');
                return;
            }

            const school = registerSchoolIfNeeded(rawSchool);
            const newAcc = {
                id: 'usr-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
                name,
                email,
                role: role === 'coach' ? 'coach' : 'student',
                school,
                status: 'approved',
                password: userPass
            };
            db.users.push(newAcc);

            document.getElementById('admin-vault-pass').value = '';
            document.getElementById('admin-vault-name').value = '';
            document.getElementById('admin-vault-email').value = '';
            document.getElementById('admin-vault-school').value = '';
            document.getElementById('admin-vault-userpass').value = '';

            saveData();
            closeProfileModal();
            showToast(`${role === 'coach' ? 'Coach' : 'Approved Student'} account created for ${school}!`);
        }

        // ==================== COACH STUDENTS & SCHOOLS MANAGEMENT + PARENT PDF ====================
        function removeStudentById(userId) {
            if (!isTeacher()) return;
            const u = db.users.find(item => item.id === userId);
            if (!u) return;
            if (!confirm(`Remove student "${u.name}" (${u.school})?`)) return;
            db.users = db.users.filter(item => item.id !== userId);
            saveData();
            showToast(`Student ${u.name} removed.`);
        }

        function removeSchoolFromButton(btn) {
            if (!isTeacher()) return;
            const schoolName = decodeURIComponent(btn.dataset.school || '');
            if (!schoolName) return;
            if (!confirm(`Delete school "${schoolName}" from THE COACH system?`)) return;
            db.schools = db.schools.filter(s => s.toLowerCase() !== schoolName.toLowerCase());
            if (db.currentUser && (db.currentUser.school || '').toLowerCase() === schoolName.toLowerCase()) {
                db.currentUser.school = db.schools[0] || '';
            }
            saveData();
            showToast(`School "${schoolName}" deleted.`);
        }

        function openParentReportFromButton(btn) {
            const studentName = decodeURIComponent(btn.dataset.name || '');
            const studentEmail = decodeURIComponent(btn.dataset.email || '');
            const studentSchool = decodeURIComponent(btn.dataset.school || '');
            openParentReportPDF(studentName, studentEmail, studentSchool);
        }

        function openParentReportPDF(studentName, studentEmail, studentSchool) {
            if (!isTeacher()) return;
            activePdfStudentName = studentName;
            document.getElementById('pdf-modal-student-title').textContent = `Parent Report — ${studentName}`;

            const sNameLower = studentName.toLowerCase();
            const sSchoolLower = (studentSchool || '').toLowerCase();

            const studentExams = db.examResults.filter(r => (r.student || '').toLowerCase() === sNameLower && (!sSchoolLower || (r.school || '').toLowerCase() === sSchoolLower));
            const studentPerf = db.performance.filter(p => (p.student || '').toLowerCase() === sNameLower && (!sSchoolLower || (p.school || '').toLowerCase() === sSchoolLower));
            const studentHwSubs = db.submissions.filter(s => (s.studentName || '').toLowerCase() === sNameLower && (!sSchoolLower || (s.school || '').toLowerCase() === sSchoolLower));
            const studentWatches = db.watchLogs.filter(w => (w.studentName || '').toLowerCase() === sNameLower && (!sSchoolLower || (w.school || '').toLowerCase() === sSchoolLower));
            const totalSchoolHw = db.homework.filter(h => !sSchoolLower || (h.school || '').toLowerCase() === sSchoolLower).length;
            const studentReports = db.reports.filter(rep => (rep.student || '').toLowerCase() === sNameLower && (!sSchoolLower || (rep.school || '').toLowerCase() === sSchoolLower));
            const lbEntry = db.leaderboard.find(l => (l.student || '').toLowerCase() === sNameLower && (!sSchoolLower || (l.school || '').toLowerCase() === sSchoolLower));

            const sortedLB = [...db.leaderboard]
                .filter(l => !sSchoolLower || (l.school || '').toLowerCase() === sSchoolLower)
                .sort((a, b) => Number(b.points) - Number(a.points));
            const rankIdx = sortedLB.findIndex(l => (l.student || '').toLowerCase() === sNameLower);
            const rankStr = rankIdx !== -1 ? `#${rankIdx + 1} of ${sortedLB.length}` : 'Unranked';
            const pointsStr = lbEntry ? `${lbEntry.points} pts` : '0 pts';

            const allPcts = [
                ...studentExams.map(e => Number(e.percentage) || 0),
                ...studentPerf.map(p => (Number(p.score) / Number(p.total)) * 100 || 0)
            ];
            const avgPct = allPcts.length ? Math.round((allPcts.reduce((a, b) => a + b, 0) / allPcts.length) * 10) / 10 + '%' : 'N/A';

            const printable = document.getElementById('parent-pdf-printable-area');
            printable.innerHTML = `
                <div style="border-bottom: 3px solid #D97706; padding-bottom: 16px; margin-bottom: 20px; display: flex; justify-content: space-between; align-items: center;">
                    <div>
                        <div style="font-size: 11px; font-weight: 700; color: #D97706; letter-spacing: 1.5px; text-transform: uppercase;">THE COACH • MATHEMATICS ACADEMY</div>
                        <h1 style="font-size: 22px; font-weight: 800; color: #0d0c12; margin: 4px 0 0 0;">Official Student Progress Report</h1>
                    </div>
                    <div style="text-align: right; font-size: 11px; color: #52525b;">
                        <div><strong>Date Issued:</strong> ${new Date().toLocaleDateString()}</div>
                        <div><strong>Coach:</strong> ${escapeHTML(db.currentUser?.name || 'THE COACH')}</div>
                    </div>
                </div>

                <div style="background: #f8fafc; border: 1px solid #e2e8f0; border-radius: 10px; padding: 14px; margin-bottom: 20px; display: grid; grid-template-columns: 1fr 1fr; gap: 10px; font-size: 12px;">
                    <div><span style="color: #64748b;">Student Name:</span> <strong style="color: #0f172a;">${escapeHTML(studentName)}</strong></div>
                    <div><span style="color: #64748b;">School:</span> <strong style="color: #0f172a;">${escapeHTML(studentSchool || 'N/A')}</strong></div>
                    <div><span style="color: #64748b;">Student Email:</span> <span style="color: #334155;">${escapeHTML(studentEmail || 'N/A')}</span></div>
                    <div><span style="color: #64748b;">Overall Average:</span> <strong style="color: #D97706;">${avgPct}</strong></div>
                    <div><span style="color: #64748b;">Homework Completed:</span> <strong>${studentHwSubs.length} / ${totalSchoolHw} Tasks</strong></div>
                    <div><span style="color: #64748b;">Cohort Rank & Points:</span> <strong>${rankStr} (${pointsStr})</strong></div>
                </div>

                <h2 style="font-size: 14px; font-weight: 700; color: #0f172a; margin: 16px 0 8px 0; border-left: 4px solid #F59E0B; padding-left: 8px;">1. Major Exam Results & IGCSE Grades</h2>
                ${studentExams.length === 0
                    ? `<p style="font-size: 12px; color: #64748b; margin-bottom: 14px;">No major exam results recorded yet.</p>`
                    : `<table style="width: 100%; border-collapse: collapse; font-size: 12px; margin-bottom: 16px;">
                        <thead>
                            <tr style="background: #0d0c12; color: #ffffff; text-align: left;">
                                <th style="padding: 8px;">Exam Title</th>
                                <th style="padding: 8px;">Score</th>
                                <th style="padding: 8px;">Percentage</th>
                                <th style="padding: 8px;">Grade</th>
                            </tr>
                        </thead>
                        <tbody>
                            ${studentExams.map(ex => `
                                <tr style="border-bottom: 1px solid #e2e8f0;">
                                    <td style="padding: 8px; font-weight: 600;">${escapeHTML(ex.examTitle)}</td>
                                    <td style="padding: 8px;">${escapeHTML(ex.score)} / ${escapeHTML(ex.total)}</td>
                                    <td style="padding: 8px;">${ex.percentage}%</td>
                                    <td style="padding: 8px; font-weight: 800; color: #D97706;">${escapeHTML(ex.autoGrade)}</td>
                                </tr>
                            `).join('')}
                        </tbody>
                       </table>`
                }

                <h2 style="font-size: 14px; font-weight: 700; color: #0f172a; margin: 16px 0 8px 0; border-left: 4px solid #6366f1; padding-left: 8px;">2. Quizzes & Continuous Assessments</h2>
                ${studentPerf.length === 0
                    ? `<p style="font-size: 12px; color: #64748b; margin-bottom: 14px;">No quizzes or continuous assessment records yet.</p>`
                    : `<table style="width: 100%; border-collapse: collapse; font-size: 12px; margin-bottom: 16px;">
                        <thead>
                            <tr style="background: #f1f5f9; color: #0f172a; text-align: left;">
                                <th style="padding: 8px;">Assessment</th>
                                <th style="padding: 8px;">Score</th>
                                <th style="padding: 8px;">Percentage</th>
                            </tr>
                        </thead>
                        <tbody>
                            ${studentPerf.map(p => {
                                const pct = Math.round((Number(p.score) / Number(p.total)) * 100) || 0;
                                return `
                                <tr style="border-bottom: 1px solid #e2e8f0;">
                                    <td style="padding: 8px;">${escapeHTML(p.assessment)}</td>
                                    <td style="padding: 8px;">${escapeHTML(p.score)} / ${escapeHTML(p.total)}</td>
                                    <td style="padding: 8px; font-weight: 600;">${pct}%</td>
                                </tr>`;
                            }).join('')}
                        </tbody>
                       </table>`
                }

                <h2 style="font-size: 14px; font-weight: 700; color: #0f172a; margin: 16px 0 8px 0; border-left: 4px solid #10b981; padding-left: 8px;">3. Homework Submissions & Grades</h2>
                ${studentHwSubs.length === 0
                    ? `<p style="font-size: 12px; color: #64748b; margin-bottom: 14px;">No homework submissions recorded yet.</p>`
                    : `<table style="width: 100%; border-collapse: collapse; font-size: 12px; margin-bottom: 16px;">
                        <thead>
                            <tr style="background: #f1f5f9; color: #0f172a; text-align: left;">
                                <th style="padding: 8px;">Homework Task</th>
                                <th style="padding: 8px;">Submitted At</th>
                                <th style="padding: 8px;">Grade</th>
                                <th style="padding: 8px;">Coach Note</th>
                            </tr>
                        </thead>
                        <tbody>
                            ${studentHwSubs.map(sub => `
                                <tr style="border-bottom: 1px solid #e2e8f0;">
                                    <td style="padding: 8px; font-weight: 600;">${escapeHTML(sub.hwTitle)}</td>
                                    <td style="padding: 8px;">${escapeHTML(sub.submittedAt)}</td>
                                    <td style="padding: 8px; font-weight: 700;">${escapeHTML(sub.adjustedGrade || 'Pending')}</td>
                                    <td style="padding: 8px;">${escapeHTML(sub.teacherFeedback || '-')}</td>
                                </tr>
                            `).join('')}
                        </tbody>
                       </table>`
                }

                <h2 style="font-size: 14px; font-weight: 700; color: #0f172a; margin: 16px 0 8px 0; border-left: 4px solid #8b5cf6; padding-left: 8px;">4. Recorded Lectures Watch Activity</h2>
                ${studentWatches.length === 0
                    ? `<p style="font-size: 12px; color: #64748b; margin-bottom: 14px;">No recorded sessions watched yet.</p>`
                    : `<table style="width: 100%; border-collapse: collapse; font-size: 12px; margin-bottom: 16px;">
                        <thead>
                            <tr style="background: #f1f5f9; color: #0f172a; text-align: left;">
                                <th style="padding: 8px;">Session Title</th>
                                <th style="padding: 8px;">Watched %</th>
                                <th style="padding: 8px;">Last Activity</th>
                            </tr>
                        </thead>
                        <tbody>
                            ${studentWatches.map(w => `
                                <tr style="border-bottom: 1px solid #e2e8f0;">
                                    <td style="padding: 8px; font-weight: 600;">${escapeHTML(w.recTitle)}</td>
                                    <td style="padding: 8px; font-weight: 700; color: #D97706;">${w.percentage}%</td>
                                    <td style="padding: 8px;">${escapeHTML(w.lastUpdatedAt)}</td>
                                </tr>
                            `).join('')}
                        </tbody>
                       </table>`
                }

                <h2 style="font-size: 14px; font-weight: 700; color: #0f172a; margin: 16px 0 8px 0; border-left: 4px solid #f43f5e; padding-left: 8px;">5. Coach Remarks & Evaluation</h2>
                ${studentReports.length === 0
                    ? `<p style="font-size: 12px; color: #334155; background: #fffbeb; padding: 10px; border-radius: 8px; border: 1px solid #fde68a;">Consistent effort in Mathematics. Keep practicing classified past papers and reviewing marked homework feedback.</p>`
                    : studentReports.map(rep => `
                        <div style="background: #f8fafc; border: 1px solid #e2e8f0; border-radius: 8px; padding: 10px; margin-bottom: 8px; font-size: 12px;">
                            <div style="font-weight: 700; color: #0f172a;">${escapeHTML(rep.title)} <span style="font-weight: 400; color: #64748b;">(${escapeHTML(rep.date)})</span></div>
                            <p style="margin: 4px 0 0 0; color: #334155;">${escapeHTML(rep.notes)}</p>
                        </div>
                    `).join('')
                }

                <div style="margin-top: 24px; padding-top: 12px; border-top: 1px solid #cbd5e1; display: flex; justify-content: space-between; font-size: 11px; color: #64748b;">
                    <span>Generated by THE COACH Mathematics Academy</span>
                    <span>Contact: ${COACH_SENDER_EMAIL}</span>
                </div>
            `;

            const m = document.getElementById('parent-pdf-modal');
            m.classList.remove('hidden');
            m.classList.add('flex');
            lucide.createIcons();
        }

        function closeParentPdfModal() {
            document.getElementById('parent-pdf-modal').classList.add('hidden');
            document.getElementById('parent-pdf-modal').classList.remove('flex');
        }

        function downloadParentReportPDF() {
            const element = document.getElementById('parent-pdf-printable-area');
            const safeName = (activePdfStudentName || 'Student').replace(/[^a-zA-Z0-9_-]/g, '_');
            const opt = {
                margin: 0.4,
                filename: `THE_COACH_Parent_Report_${safeName}.pdf`,
                image: { type: 'jpeg', quality: 0.98 },
                html2canvas: { scale: 2, useCORS: true },
                jsPDF: { unit: 'in', format: 'a4', orientation: 'portrait' }
            };

            if (typeof html2pdf !== 'undefined') {
                html2pdf().set(opt).from(element).save();
                showToast(`Downloading Parent PDF for ${activePdfStudentName}...`);
            } else {
                window.print();
            }
        }

        // ==================== AUTHENTICATION ====================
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
            if (badge) badge.innerHTML = 'Mode: <strong class="text-periwinkle">Student Account</strong>';
            if (coachBtn) coachBtn.textContent = 'Are you a coach? (هل أنت Coach؟)';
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
            if (!box.classList.contains('hidden') && input) input.focus();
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
                showToast('Coach verification successful!');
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
                    name, email, role: 'coach', school, status: 'approved', password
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
                showToast('Please select a school first.');
                return;
            }

            const pendingStudent = {
                id: 'usr-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
                name, email, role: 'student', school: selectedSchool, status: 'pending', password
            };

            db.users.push(pendingStudent);
            db.currentUser = {
                id: pendingStudent.id, name: pendingStudent.name, email: pendingStudent.email,
                role: 'student', school: selectedSchool, status: 'pending'
            };
            resetCoachSignupState();
            saveData();
            closeAuthModal();
            showToast(`Account requested for ${selectedSchool}! Waiting for Coach approval.`);
        }

        function approveStudentAccount(userId) {
            if (!isTeacher()) return;
            const u = db.users.find(item => item.id === userId);
            if (!u) return;
            u.status = 'approved';
            saveData();
            showToast(`${u.name} (${u.school}) approved!`);
        }

        function rejectStudentAccount(userId) {
            if (!isTeacher()) return;
            const u = db.users.find(item => item.id === userId);
            if (!u) return;
            db.users = db.users.filter(item => item.id !== userId);
            if (db.currentUser && db.currentUser.id === userId) db.currentUser = null;
            saveData();
            showToast('Student request declined and removed.');
        }

        function handleLogin(e) {
            e.preventDefault();
            const email = document.getElementById('login-email').value.trim().toLowerCase();
            const password = document.getElementById('login-password').value;

            const user = db.users.find(u => u.email === email && u.password === password);
            if (!user) {
                showToast('Invalid email or password.');
                return;
            }

            db.currentUser = {
                id: user.id, name: user.name, email: user.email,
                role: user.role, school: user.school || '', status: user.status || 'approved'
            };

            if (user.role === 'student' && user.status === 'pending') {
                saveData();
                closeAuthModal();
                showToast(`Account pending Coach approval for ${user.school}. Access locked.`);
                return;
            }

            if (user.role === 'student') {
                const subNameInput = document.getElementById('sub-student-name');
                if (subNameInput) subNameInput.value = user.name;
            }
            saveData();
            closeAuthModal();
            showToast(`Welcome back, ${user.name}!`);
        }

        function logoutUser() {
            if (watchTrackerTimer) {
                clearInterval(watchTrackerTimer);
                watchTrackerTimer = null;
            }
            activePlayerRecording = null;
            db.currentUser = null;
            activeTab = 'dashboard';
            saveData();
            showToast('Signed out.');
        }

        // ==================== FORGOT PASSWORD ====================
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
            document.getElementById('forgot-modal').classList.add('hidden');
            document.getElementById('forgot-modal').classList.remove('flex');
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
            db.pendingResets[email] = { code, createdAt: new Date().toLocaleTimeString() };
            saveData();

            let sentToGmail = false;
            let statusMsg = `Configure EmailJS or Backend Mailer Webhook below so the code is sent directly to ${email}'s Gmail inbox.`;

            if (db.settings.relayWebhook) {
                try {
                    const res = await fetch(db.settings.relayWebhook, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({ from_email: COACH_SENDER_EMAIL, to_email: email, reset_code: code, subject: 'THE COACH Password Reset Code' })
                    });
                    if (res.ok) { sentToGmail = true; statusMsg = `Reset code sent to ${email} via mail relay.`; }
                } catch (_) { statusMsg = `Could not reach mail relay webhook.`; }
            } else if (db.settings.emailjsService && db.settings.emailjsTemplate && db.settings.emailjsKey) {
                try {
                    const res = await fetch('https://api.emailjs.com/api/v1.0/email/send', {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({
                            service_id: db.settings.emailjsService,
                            template_id: db.settings.emailjsTemplate,
                            user_id: db.settings.emailjsKey,
                            template_params: { from_email: COACH_SENDER_EMAIL, to_email: email, reset_code: code }
                        })
                    });
                    if (res.ok) { sentToGmail = true; statusMsg = `Reset code sent to ${email} via EmailJS.`; }
                } catch (_) { statusMsg = `EmailJS request failed.`; }
            }

            const confirmBox = document.getElementById('reset-confirm-box');
            document.getElementById('reset-email-preview').innerHTML = `
                <div><span class="text-zinc-400">From:</span> <span class="text-amber-300">${COACH_SENDER_EMAIL}</span></div>
                <div><span class="text-zinc-400">Recipient:</span> <span class="text-white">${escapeHTML(email)}</span></div>
                <div class="text-[11px] ${sentToGmail ? 'text-emerald-400' : 'text-amber-300'} pt-1">${escapeHTML(statusMsg)}</div>
            `;
            document.getElementById('reset-token-input').value = '';
            confirmBox.classList.remove('hidden');
        }

        function completePasswordReset(e) {
            e.preventDefault();
            const email = document.getElementById('reset-email-input').value.trim().toLowerCase();
            const code = document.getElementById('reset-token-input').value.trim();
            const newPass = document.getElementById('reset-new-pass-input').value;

            const pending = db.pendingResets[email];
            if (!pending || pending.code !== code) {
                showToast('Invalid reset code.');
                return;
            }
            const userIdx = db.users.findIndex(u => u.email === email);
            if (userIdx === -1) { showToast('No account found with this email.'); return; }
            db.users[userIdx].password = newPass;
            delete db.pendingResets[email];
            saveData();
            closeForgotPasswordModal();
            showToast('Password updated! Please sign in.');
            openAuthModal('login');
        }

        // ==================== SIDEBAR & NAVIGATION ====================
        function switchTab(tab) {
            if (!isApprovedUser()) {
                enforceAccessGate();
                return;
            }
            if (tab === 'students' && !isTeacher()) {
                showToast('Students management is available for Coaches only.');
                return;
            }
            activeTab = tab;
            document.querySelectorAll('.tab-section').forEach(el => el.classList.add('hidden'));
            const target = document.getElementById(`sec-${tab}`);
            if (target) target.classList.remove('hidden');

            const titles = {
                dashboard: 'Dashboard', live: 'Live Sessions', recordings: 'Recordings',
                documents: 'Documents & Sheets', homework: 'Homework', quizzes: 'Quizzes',
                exams: 'Exams', performance: 'Performance', leaderboard: 'Leaderboard',
                session: 'Sessions Log', students: 'Students & Schools', reports: 'Reports & Issues'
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
            if (!isApprovedUser()) return;
            const sidebar = document.getElementById('left-sidebar');
            const backdrop = document.getElementById('sidebar-backdrop');
            if (open) { sidebar.classList.remove('-translate-x-full'); backdrop.classList.remove('hidden'); }
            else { sidebar.classList.add('-translate-x-full'); backdrop.classList.add('hidden'); }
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
            const dashHeading = document.getElementById('dash-welcome-heading');
            const dashSub = document.getElementById('dash-welcome-sub');
            const schoolSwitcherWrap = document.getElementById('coach-school-switcher-wrap');

            if (db.currentUser) {
                const isCoachUser = db.currentUser.role === 'coach' || db.currentUser.role === 'teacher';
                nameEl.textContent = db.currentUser.name;
                roleEl.textContent = `${isCoachUser ? 'Coach' : 'Student'} • ${db.currentUser.school || 'No School'}`;
                dashHeading.textContent = `Welcome back, ${db.currentUser.name.split(' ')[0]}.`;
                dashSub.textContent = isCoachUser
                    ? `Managing ${db.currentUser.school || 'your academy'} — publish sheets, grade homework, monitor session watch %, and generate Parent PDF reports.`
                    : `Enrolled at ${db.currentUser.school} — stay on top of live classes, homework deadlines (+10 pts each), and quiz rankings.`;

                if (isCoachUser && db.schools.length > 0) {
                    schoolSwitcherWrap.classList.remove('hidden');
                    schoolSwitcherWrap.innerHTML = `
                        <select onchange="switchCoachActiveSchool(this.value)" title="Switch Active School" class="px-2.5 py-1.5 rounded-xl bg-sidebar border border-amber-500/30 text-xs font-mono text-amber-300 focus:outline-none">
                            ${db.schools.map(s => `<option value="${escapeHTML(s)}" ${s.toLowerCase() === (db.currentUser.school || '').toLowerCase() ? 'selected' : ''}>${escapeHTML(s)}</option>`).join('')}
                        </select>
                    `;
                } else {
                    schoolSwitcherWrap.classList.add('hidden');
                }

                authHeader.innerHTML = `
                    <button onclick="openProfileModal()" class="px-3 py-1.5 rounded-xl bg-white/[0.05] hover:bg-white/[0.1] text-xs font-semibold text-zinc-200 flex items-center gap-1.5">
                        <i data-lucide="user-cog" class="w-3.5 h-3.5 text-amber-400"></i> Profile
                    </button>
                    <button onclick="logoutUser()" class="px-3 py-1.5 rounded-xl bg-white/[0.06] hover:bg-white/[0.12] text-xs font-semibold text-zinc-200">
                        Sign Out
                    </button>
                `;
            } else {
                nameEl.textContent = 'Not Signed In';
                roleEl.textContent = 'Sign in required';
                dashHeading.textContent = 'Welcome to THE COACH Academy.';
                schoolSwitcherWrap.classList.add('hidden');
                authHeader.innerHTML = `
                    <button onclick="openAuthModal('login')" class="px-3.5 py-1.5 rounded-xl bg-gold-gradient text-obsidian text-xs font-bold">
                        Sign In / Sign Up
                    </button>
                `;
            }
        }

        // ==================== INTERACTIVE QUIZ BUILDER & PLAYER ====================
        function openQuizBuilderModal() {
            if (!isTeacher()) return;
            document.getElementById('qb-title').value = '';
            document.getElementById('qb-topic').value = '';
            document.getElementById('qb-duration').value = '15 mins';
            const container = document.getElementById('qb-questions-container');
            container.innerHTML = '';
            addQuizQuestionRow();
            const m = document.getElementById('quiz-builder-modal');
            m.classList.remove('hidden');
            m.classList.add('flex');
        }

        function closeQuizBuilderModal() {
            document.getElementById('quiz-builder-modal').classList.add('hidden');
            document.getElementById('quiz-builder-modal').classList.remove('flex');
        }

        function addQuizQuestionRow() {
            const container = document.getElementById('qb-questions-container');
            const qNum = container.children.length + 1;
            const div = document.createElement('div');
            div.className = 'qb-q-block p-4 rounded-2xl bg-obsidian border border-white/10 space-y-2.5';
            div.innerHTML = `
                <div class="flex items-center justify-between">
                    <span class="text-xs font-mono text-amber-400 font-bold">Question ${qNum}</span>
                    ${qNum > 1 ? `<button type="button" onclick="this.closest('.qb-q-block').remove()" class="text-xs text-rose-400 hover:underline">Remove</button>` : ''}
                </div>
                <input type="text" class="qb-prompt w-full px-3 py-2 rounded-xl bg-sidebar border border-white/10 text-xs text-white" required placeholder="Type question prompt (e.g., Differentiate y = 3x^2 + 5x)">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                    <input type="text" class="qb-opt-0 px-3 py-1.5 rounded-lg bg-sidebar border border-white/10 text-xs text-white" required placeholder="Option A">
                    <input type="text" class="qb-opt-1 px-3 py-1.5 rounded-lg bg-sidebar border border-white/10 text-xs text-white" required placeholder="Option B">
                    <input type="text" class="qb-opt-2 px-3 py-1.5 rounded-lg bg-sidebar border border-white/10 text-xs text-white" required placeholder="Option C">
                    <input type="text" class="qb-opt-3 px-3 py-1.5 rounded-lg bg-sidebar border border-white/10 text-xs text-white" required placeholder="Option D">
                </div>
                <div class="flex items-center gap-2 pt-1">
                    <label class="text-[11px] text-zinc-400">Correct Answer:</label>
                    <select class="qb-correct px-2.5 py-1 rounded-lg bg-sidebar border border-amber-500/30 text-xs text-amber-300 font-semibold">
                        <option value="0">Option A</option>
                        <option value="1">Option B</option>
                        <option value="2">Option C</option>
                        <option value="3">Option D</option>
                    </select>
                </div>
            `;
            container.appendChild(div);
        }

        function saveInteractiveQuiz(e) {
            e.preventDefault();
            if (!isTeacher()) return;
            const activeSchool = getActiveSchool();
            const title = document.getElementById('qb-title').value.trim();
            const topic = document.getElementById('qb-topic').value.trim();
            const duration = document.getElementById('qb-duration').value.trim();

            const blocks = document.querySelectorAll('.qb-q-block');
            const questions = Array.from(blocks).map(b => ({
                prompt: b.querySelector('.qb-prompt').value.trim(),
                options: [
                    b.querySelector('.qb-opt-0').value.trim(),
                    b.querySelector('.qb-opt-1').value.trim(),
                    b.querySelector('.qb-opt-2').value.trim(),
                    b.querySelector('.qb-opt-3').value.trim()
                ],
                correctIndex: Number(b.querySelector('.qb-correct').value)
            }));

            db.quizzes.unshift({
                id: 'quiz-' + Date.now(),
                school: activeSchool,
                quizType: 'interactive',
                title,
                topic,
                duration,
                marks: questions.length,
                questions
            });

            saveData();
            closeQuizBuilderModal();
            showToast('Interactive Auto-Graded Quiz published!');
        }

        function openTakeQuizModal(quizId) {
            if (!isApprovedUser()) {
                enforceAccessGate();
                return;
            }
            const quiz = db.quizzes.find(q => q.id === quizId);
            if (!quiz || !Array.isArray(quiz.questions)) return;
            activeQuizBeingTaken = quiz;

            document.getElementById('take-quiz-header').innerHTML = `
                <span class="text-[10px] font-mono uppercase tracking-widest text-periwinkle">${escapeHTML(quiz.topic)} • ${escapeHTML(quiz.duration)}</span>
                <h3 class="text-lg font-bold text-white">${escapeHTML(quiz.title)}</h3>
                <p class="text-xs text-zinc-400">Answer all ${quiz.questions.length} questions. Your score is graded automatically and added to your Performance & Leaderboard.</p>
            `;

            const form = document.getElementById('take-quiz-form');
            form.innerHTML = quiz.questions.map((q, idx) => `
                <div class="p-4 rounded-2xl bg-obsidian border border-white/10 space-y-2.5">
                    <div class="text-sm font-semibold text-white"><span class="text-amber-400 font-mono mr-1.5">Q${idx + 1}.</span> ${escapeHTML(q.prompt)}</div>
                    <div class="space-y-1.5">
                        ${q.options.map((opt, optIdx) => `
                            <label class="flex items-center gap-2.5 p-2.5 rounded-xl bg-sidebar/70 hover:bg-white/[0.06] border border-white/[0.05] cursor-pointer text-xs text-zinc-200">
                                <input type="radio" name="ans-${idx}" value="${optIdx}" required class="accent-amber-400">
                                <span>${escapeHTML(opt)}</span>
                            </label>
                        `).join('')}
                    </div>
                </div>
            `).join('') + `
                <button type="submit" class="w-full py-3 rounded-xl bg-gold-gradient text-obsidian font-bold text-sm">
                    Submit Answers & See Score
                </button>
            `;

            const m = document.getElementById('take-quiz-modal');
            m.classList.remove('hidden');
            m.classList.add('flex');
        }

        function closeTakeQuizModal() {
            document.getElementById('take-quiz-modal').classList.add('hidden');
            document.getElementById('take-quiz-modal').classList.remove('flex');
            activeQuizBeingTaken = null;
        }

        function addPointsToLeaderboard(schoolName, studentName, ptsToAdd) {
            if (!schoolName || !studentName || !ptsToAdd) return;
            const existingLB = db.leaderboard.find(s =>
                (s.school || '').toLowerCase() === schoolName.toLowerCase() &&
                (s.student || '').toLowerCase() === studentName.toLowerCase()
            );
            if (existingLB) {
                existingLB.points = Number(existingLB.points || 0) + Number(ptsToAdd);
            } else {
                db.leaderboard.push({
                    id: 'lb-' + Date.now() + '-' + Math.random().toString(36).slice(2, 5),
                    school: schoolName,
                    student: studentName,
                    points: Number(ptsToAdd)
                });
            }
        }

        function submitInteractiveQuiz(e) {
            e.preventDefault();
            if (!activeQuizBeingTaken || !isApprovedUser()) return;
            const quiz = activeQuizBeingTaken;
            let score = 0;

            quiz.questions.forEach((q, idx) => {
                const selected = document.querySelector(`input[name="ans-${idx}"]:checked`);
                if (selected && Number(selected.value) === Number(q.correctIndex)) {
                    score++;
                }
            });

            const total = quiz.questions.length;
            const activeSchool = getActiveSchool();
            const studentName = db.currentUser.name;

            db.performance.unshift({
                id: 'perf-' + Date.now(),
                school: activeSchool,
                student: studentName,
                assessment: `Quiz: ${quiz.title}`,
                score,
                total
            });

            const earnedPts = score * 10;
            addPointsToLeaderboard(activeSchool, studentName, earnedPts);

            saveData();
            closeTakeQuizModal();
            showToast(`You scored ${score} / ${total}! (+${earnedPts} Leaderboard pts)`);
        }

        // ==================== AUTOMATIC EXAM GRADE CALCULATION ====================
        function calculateLetterGrade(pct, allPercentages = []) {
            const avg = allPercentages.length
                ? allPercentages.reduce((a, b) => a + b, 0) / allPercentages.length
                : 75;
            const topCut = avg >= 82 ? 92 : 90;
            const aCut = avg >= 82 ? 82 : 80;
            if (pct >= topCut) return 'A*';
            if (pct >= aCut) return 'A';
            if (pct >= 70) return 'B';
            if (pct >= 60) return 'C';
            if (pct >= 50) return 'D';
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
                return { ...r, percentage: pct, autoGrade: calculateLetterGrade(pct, cohort) };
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
            if (!isTeacher()) return;
            db[collection] = db[collection].filter(item => item.id !== id);
            if (collection === 'examResults') recalculateAllExamGrades();
            saveData();
            showToast('Deleted.');
        }

        // ==================== RENDERING ALL SECTIONS ====================
        function renderAll() {
            const hasAccess = enforceAccessGate();
            applyRolePermissionsUI();
            populateSchoolDropdowns();

            if (!hasAccess) {
                lucide.createIcons();
                return;
            }

            if (activeTab === 'students' && !isTeacher()) {
                activeTab = 'dashboard';
            }
            switchTab(activeTab);

            const activeSchool = getActiveSchool();
            const teacherMode = isTeacher();
            const currentStudentName = (db.currentUser?.name || '').toLowerCase();

            const matchesSchool = (item) => {
                if (!activeSchool) return false;
                return (item.school || '').toLowerCase() === activeSchool.toLowerCase();
            };

            const schoolAnnouncements = db.announcements.filter(matchesSchool);
            const schoolLive = db.live.filter(matchesSchool);
            const schoolRecordings = db.recordings.filter(matchesSchool);
            const schoolDocuments = db.documents.filter(matchesSchool);
            const schoolHomework = db.homework.filter(matchesSchool);
            const schoolQuizzes = db.quizzes.filter(matchesSchool);
            const schoolExams = db.exams.filter(matchesSchool);
            const schoolLeaderboard = db.leaderboard.filter(matchesSchool);
            const schoolSession = db.session.filter(matchesSchool);
            const schoolWatchLogs = db.watchLogs.filter(matchesSchool);

            const schoolSubmissions = db.submissions.filter(item => matchesSchool(item) && (teacherMode || (item.studentName || '').toLowerCase() === currentStudentName));
            const schoolExamResults = db.examResults.filter(item => matchesSchool(item) && (teacherMode || (item.student || '').toLowerCase() === currentStudentName));
            const schoolPerformance = db.performance.filter(item => matchesSchool(item) && (teacherMode || (item.student || '').toLowerCase() === currentStudentName));
            const schoolReports = db.reports.filter(item => matchesSchool(item) && (teacherMode || (item.student || '').toLowerCase() === currentStudentName));
            const schoolIssues = db.issues.filter(item => matchesSchool(item) && (teacherMode || (item.reporter || '').toLowerCase() === currentStudentName));

            const allStudentsGlobal = db.users.filter(u => u.role === 'student');
            const pendingStudentsGlobal = allStudentsGlobal.filter(u => u.status === 'pending');
            const approvedStudentsGlobal = allStudentsGlobal.filter(u => u.status !== 'pending');

            // Badges & Counters
            document.getElementById('badge-live').textContent = schoolLive.length;
            document.getElementById('badge-recordings').textContent = schoolRecordings.length;
            document.getElementById('badge-documents').textContent = schoolDocuments.length;
            document.getElementById('badge-homework').textContent = schoolHomework.length;
            document.getElementById('badge-quizzes').textContent = schoolQuizzes.length;
            document.getElementById('badge-exams').textContent = schoolExams.length;
            document.getElementById('badge-students').textContent = allStudentsGlobal.length;
            document.getElementById('badge-reports').textContent = schoolReports.length + schoolIssues.length + pendingStudentsGlobal.length;

            document.getElementById('dash-count-live').textContent = schoolLive.length;
            document.getElementById('dash-count-recordings').textContent = schoolRecordings.length;
            document.getElementById('dash-count-documents').textContent = schoolDocuments.length;
            document.getElementById('dash-count-homework').textContent = schoolHomework.length;
            document.getElementById('dash-count-quizzes').textContent = `${schoolQuizzes.length} Available`;
            document.getElementById('dash-count-exams').textContent = `${schoolExamResults.length} Records`;
            document.getElementById('dash-count-reports').textContent = `${schoolReports.length + schoolIssues.length + pendingStudentsGlobal.length} Items`;

            // 0. Announcements Banner
            const annWrap = document.getElementById('announcement-banner-wrap');
            if (schoolAnnouncements.length > 0) {
                const latest = schoolAnnouncements[0];
                annWrap.innerHTML = `
                    <div class="p-4 rounded-2xl bg-amber-500/10 border border-amber-500/30 flex items-start justify-between gap-4">
                        <div class="flex items-start gap-3">
                            <div class="p-2 rounded-xl bg-amber-500/20 text-amber-400 shrink-0 mt-0.5">
                                <i data-lucide="megaphone" class="w-4 h-4"></i>
                            </div>
                            <div>
                                <div class="flex items-center gap-2">
                                    <span class="text-[10px] font-mono uppercase tracking-wider text-amber-400 font-bold">Coach Announcement</span>
                                    <span class="text-[10px] text-zinc-400">• ${escapeHTML(latest.createdAt)}</span>
                                </div>
                                <h4 class="text-sm font-bold text-white mt-0.5">${escapeHTML(latest.title)}</h4>
                                <p class="text-xs text-zinc-300 mt-0.5">${escapeHTML(latest.message)}</p>
                            </div>
                        </div>
                        ${deleteBtnHTML('announcements', latest.id)}
                    </div>
                `;
            } else {
                annWrap.innerHTML = '';
            }

            // 1. Live Sessions
            const liveEl = document.getElementById('list-live');
            liveEl.innerHTML = schoolLive.length === 0
                ? emptyStateHTML('radio', 'No Live Sessions Yet', `No live sessions scheduled for ${activeSchool}.`, 'live')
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

            // 2. Recordings & Coach Exclusive Watch Analytics
            if (teacherMode) {
                const pill = document.getElementById('watch-log-count-pill');
                if (pill) pill.textContent = `${schoolWatchLogs.length} Student Views`;
                const watchLogsEl = document.getElementById('list-coach-watch-logs');
                if (watchLogsEl) {
                    watchLogsEl.innerHTML = schoolWatchLogs.length === 0
                        ? `<p class="text-xs text-zinc-500">No students have watched a recording in ${escapeHTML(activeSchool)} yet.</p>`
                        : `<div class="overflow-x-auto">
                            <table class="w-full text-left text-xs">
                                <thead class="text-zinc-400 border-b border-white/10">
                                    <tr>
                                        <th class="pb-3 font-medium">Student</th>
                                        <th class="pb-3 font-medium">Session Watched</th>
                                        <th class="pb-3 font-medium">Watched %</th>
                                        <th class="pb-3 font-medium">Started At</th>
                                        <th class="pb-3 font-medium">Last Active / Status</th>
                                        <th class="pb-3 text-right"></th>
                                    </tr>
                                </thead>
                                <tbody class="divide-y divide-white/[0.06]">
                                    ${schoolWatchLogs.map(log => {
                                        const isLiveNow = log.status === 'Watching Now';
                                        const isDone = log.percentage >= 100 || log.status === 'Completed';
                                        return `
                                        <tr>
                                            <td class="py-3">
                                                <div class="font-bold text-white">${escapeHTML(log.studentName)}</div>
                                                <div class="text-[11px] font-mono text-zinc-400">${escapeHTML(log.studentEmail || '')}</div>
                                            </td>
                                            <td class="py-3 font-medium text-zinc-200">${escapeHTML(log.recTitle)}</td>
                                            <td class="py-3">
                                                <div class="flex items-center gap-2">
                                                    <div class="w-20 h-2 rounded-full bg-white/10 overflow-hidden">
                                                        <div class="h-full ${isDone ? 'bg-emerald-400' : 'bg-amber-400'}" style="width: ${log.percentage}%"></div>
                                                    </div>
                                                    <span class="font-mono font-bold ${isDone ? 'text-emerald-400' : 'text-amber-300'}">${log.percentage}%</span>
                                                </div>
                                            </td>
                                            <td class="py-3 font-mono text-zinc-300">${escapeHTML(log.startedAt)}</td>
                                            <td class="py-3">
                                                <div class="font-mono text-zinc-300">${escapeHTML(log.lastUpdatedAt)}</div>
                                                <span class="inline-block mt-0.5 px-2 py-0.5 rounded text-[10px] font-mono ${isLiveNow ? 'bg-emerald-500/20 text-emerald-300 animate-pulse' : (isDone ? 'bg-periwinkle/20 text-periwinkle' : 'bg-white/10 text-zinc-400')}">
                                                    ${escapeHTML(log.status)}
                                                </span>
                                            </td>
                                            <td class="py-3 text-right">${deleteBtnHTML('watchLogs', log.id)}</td>
                                        </tr>`;
                                    }).join('')}
                                </tbody>
                            </table>
                           </div>`;
                }
            }

            const watchedList = db.currentUser ? (db.watchedRecordings[db.currentUser.id] || []) : [];
            const recEl = document.getElementById('list-recordings');
            recEl.innerHTML = schoolRecordings.length === 0
                ? emptyStateHTML('play-circle', 'No Recordings Added', `No recordings uploaded for ${activeSchool}.`, 'recording')
                : schoolRecordings.map(item => {
                    const isWatched = watchedList.includes(item.id);
                    const myLog = db.currentUser ? db.watchLogs.find(l => l.studentId === db.currentUser.id && l.recId === item.id) : null;
                    const myPct = myLog ? myLog.percentage : (isWatched ? 100 : 0);

                    return `
                    <div class="glass-card rounded-2xl p-5 flex flex-col justify-between space-y-4 ${isWatched || myPct >= 100 ? 'border-emerald-500/30' : ''}">
                        <div>
                            <div class="flex items-center justify-between gap-2 mb-2">
                                <span class="px-2.5 py-0.5 rounded-md text-[11px] font-mono bg-periwinkle/15 text-periwinkle">${escapeHTML(item.topic)}</span>
                                <div class="flex items-center gap-1.5">
                                    <button onclick="toggleRecordingWatched('${item.id}')" class="px-2 py-1 rounded-lg text-[10px] font-mono ${isWatched || myPct >= 100 ? 'bg-emerald-500/20 text-emerald-300' : 'bg-white/5 text-zinc-400 hover:text-white'}">
                                        ${isWatched || myPct >= 100 ? '✓ Watched (100%)' : (myPct > 0 ? `${myPct}% Watched` : 'Mark Watched')}
                                    </button>
                                    ${deleteBtnHTML('recordings', item.id)}
                                </div>
                            </div>
                            <h3 class="font-bold text-white text-base">${escapeHTML(item.title)}</h3>
                            <p class="text-xs text-zinc-400 mt-1">${escapeHTML(item.duration || 'Full Lecture')}</p>
                        </div>
                        <button onclick="openRecordingPlayer('${item.id}')" class="w-full py-2.5 rounded-xl sidebar-pill-active text-xs flex items-center justify-center gap-2">
                            <i data-lucide="play" class="w-3.5 h-3.5"></i> Watch Session
                        </button>
                    </div>`;
                }).join('');

            // 3. Documents & Sheets
            const docEl = document.getElementById('list-documents');
            docEl.innerHTML = schoolDocuments.length === 0
                ? emptyStateHTML('file-spreadsheet', 'No Sheets or Documents', `No sheets uploaded for ${activeSchool}.`, 'document')
                : schoolDocuments.map(item => `
                    <div class="glass-card rounded-2xl p-5 flex flex-col justify-between space-y-4">
                        <div>
                            <div class="flex items-center justify-between gap-2 mb-2">
                                <span class="px-2.5 py-0.5 rounded-md text-[11px] font-mono bg-emerald-500/15 text-emerald-400">${escapeHTML(item.topic)}</span>
                                ${deleteBtnHTML('documents', item.id)}
                            </div>
                            <h3 class="font-bold text-white text-base">${escapeHTML(item.title)}</h3>
                            <p class="text-xs text-zinc-400 mt-1">${escapeHTML(item.notes || 'Study Sheet / Classified')}</p>
                        </div>
                        <a href="${escapeHTML(item.url)}" download="${escapeHTML(item.fileName || 'sheet')}" target="_blank" rel="noopener" class="w-full py-2.5 rounded-xl bg-white/[0.07] hover:bg-white/[0.12] text-white font-semibold text-xs flex items-center justify-center gap-2 transition">
                            <i data-lucide="download" class="w-3.5 h-3.5 text-amber-400"></i> ${escapeHTML(item.fileName || 'Open / Download')}
                        </a>
                    </div>
                `).join('');

            // 4. Homework
            const hwEl = document.getElementById('list-homework');
            hwEl.innerHTML = schoolHomework.length === 0
                ? emptyStateHTML('book-check', 'No Homework Assigned', `No homework for ${activeSchool} yet.`, 'homework')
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
                                    <i data-lucide="paperclip" class="w-3.5 h-3.5"></i> Download Sheet: ${escapeHTML(item.fileName || 'Homework File')}
                                </a>
                            </div>
                        ` : ''}
                    </div>
                `).join('');

            const hwSelect = document.getElementById('sub-hw-select');
            hwSelect.innerHTML = schoolHomework.length === 0
                ? `<option value="">No homework available yet</option>`
                : schoolHomework.map(h => `<option value="${escapeHTML(h.id)}">${escapeHTML(h.title)}</option>`).join('');

            const subEl = document.getElementById('list-submissions');
            subEl.innerHTML = schoolSubmissions.length === 0
                ? `<p class="text-xs text-zinc-500">No homework submissions to display.</p>`
                : schoolSubmissions.map(sub => {
                    const displayGrade = sub.adjustedGrade || 'Pending Grade';
                    const fileLinkHTML = sub.fileDataUrl
                        ? `<a href="${escapeHTML(sub.fileDataUrl)}" download="${escapeHTML(sub.attachment)}" class="text-amber-300 underline font-mono">${escapeHTML(sub.attachment)} (Download)</a>`
                        : `<span class="text-periwinkle font-mono">${escapeHTML(sub.attachment)}</span>`;

                    return `
                    <div class="p-4 rounded-2xl bg-obsidian border border-white/[0.06] flex flex-col lg:flex-row lg:items-center justify-between gap-4">
                        <div class="space-y-1">
                            <div class="text-sm font-bold text-white">
                                ${escapeHTML(sub.studentName)}
                                <span class="text-xs font-normal text-zinc-400">• ${escapeHTML(sub.hwTitle)}</span>
                            </div>
                            <div class="text-xs text-zinc-400">
                                Submission: ${fileLinkHTML} • ${escapeHTML(sub.submittedAt)}
                            </div>
                            ${sub.notes ? `<div class="text-xs text-zinc-300">Notes: ${escapeHTML(sub.notes)}</div>` : ''}
                            ${sub.teacherFeedback ? `<div class="text-xs text-emerald-400 font-medium pt-0.5">Coach Feedback: ${escapeHTML(sub.teacherFeedback)}</div>` : ''}
                        </div>
                        <div class="flex items-center gap-2 shrink-0">
                            <span class="px-3 py-1.5 rounded-xl bg-white/[0.06] font-mono text-xs font-bold text-white">
                                Grade: ${escapeHTML(displayGrade)}
                            </span>
                            ${teacherMode ? `
                                <button onclick="adjustHomeworkGrade('${escapeHTML(sub.id)}')" class="px-3 py-1.5 rounded-xl bg-gold-gradient text-obsidian text-xs font-bold">
                                    Grade / Feedback
                                </button>
                            ` : ''}
                            ${deleteBtnHTML('submissions', sub.id)}
                        </div>
                    </div>`;
                }).join('');

            // 5. Quizzes
            const quizEl = document.getElementById('list-quizzes');
            quizEl.innerHTML = schoolQuizzes.length === 0
                ? emptyStateHTML('file-question', 'No Quizzes Created', `No quizzes available for ${activeSchool}.`, 'quiz')
                : schoolQuizzes.map(item => {
                    const isInteractive = item.quizType === 'interactive';
                    return `
                    <div class="glass-card rounded-2xl p-5 flex flex-col justify-between space-y-4">
                        <div>
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-[11px] font-mono ${isInteractive ? 'text-amber-400' : 'text-periwinkle'}">
                                    ${isInteractive ? 'AUTO-GRADED MCQ' : 'EXTERNAL LINK'} • ${escapeHTML(item.duration)} • ${escapeHTML(item.marks)} Marks
                                </span>
                                ${deleteBtnHTML('quizzes', item.id)}
                            </div>
                            <h3 class="font-bold text-white text-base">${escapeHTML(item.title)}</h3>
                            <p class="text-xs text-zinc-400 mt-1">${escapeHTML(item.topic)}</p>
                        </div>
                        ${isInteractive
                            ? `<button onclick="openTakeQuizModal('${escapeHTML(item.id)}')" class="w-full py-2.5 rounded-xl bg-gold-gradient text-obsidian font-bold text-xs flex items-center justify-center gap-2">
                                    <i data-lucide="play-circle" class="w-4 h-4"></i> Start Interactive Quiz
                               </button>`
                            : `<a href="${escapeHTML(item.url)}" target="_blank" rel="noopener" class="w-full py-2.5 rounded-xl sidebar-pill-active text-xs flex items-center justify-center gap-2">
                                    Open Quiz Form
                               </a>`
                        }
                    </div>`;
                }).join('');

            // 6. Exams
            const examEl = document.getElementById('list-exams');
            examEl.innerHTML = schoolExams.length === 0
                ? emptyStateHTML('files', 'No Exams Scheduled', `No exams scheduled for ${activeSchool}.`, 'exam')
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
                ? `<div class="text-center py-6 text-xs text-zinc-500">No graded exam results to display.</div>`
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
                ? `<div class="text-center py-8 text-xs text-zinc-500">No performance records logged yet.</div>`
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
                ? emptyStateHTML('book-open', 'No Sessions Logged', `No sessions logged for ${activeSchool}.`, 'session')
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

            // 10. STUDENTS & SCHOOLS MANAGEMENT (COACH ONLY)
            const searchQ = (document.getElementById('students-search-input')?.value || '').trim().toLowerCase();
            const matchesSearch = (st) => !searchQ || (st.name || '').toLowerCase().includes(searchQ) || (st.school || '').toLowerCase().includes(searchQ) || (st.email || '').toLowerCase().includes(searchQ);

            const filteredPending = pendingStudentsGlobal.filter(matchesSearch);
            const filteredApproved = approvedStudentsGlobal.filter(matchesSearch);

            const pendingPill = document.getElementById('pending-students-count-pill');
            const allPill = document.getElementById('all-students-count-pill');
            if (pendingPill) pendingPill.textContent = filteredPending.length;
            if (allPill) allPill.textContent = filteredApproved.length;

            const pendingEl = document.getElementById('list-pending-students');
            if (pendingEl) {
                pendingEl.innerHTML = filteredPending.length === 0
                    ? `<p class="text-xs text-zinc-500">No pending student registrations.</p>`
                    : filteredPending.map(st => `
                        <div class="p-4 rounded-2xl bg-obsidian border border-amber-500/25 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                            <div class="space-y-1">
                                <div class="flex flex-wrap items-center gap-2">
                                    <span class="text-sm font-bold text-white">${escapeHTML(st.name)}</span>
                                    <span class="px-2.5 py-0.5 rounded-full text-[11px] font-mono bg-amber-500/15 text-amber-300 border border-amber-500/30">
                                        🏫 ${escapeHTML(st.school || 'No School')}
                                    </span>
                                </div>
                                <div class="text-xs text-zinc-400 font-mono">${escapeHTML(st.email)}</div>
                            </div>
                            <div class="flex items-center gap-2 shrink-0">
                                <button onclick="approveStudentAccount('${escapeHTML(st.id)}')" class="px-3.5 py-1.5 rounded-xl bg-emerald-500 text-obsidian text-xs font-bold">
                                    Approve
                                </button>
                                <button onclick="rejectStudentAccount('${escapeHTML(st.id)}')" class="px-3.5 py-1.5 rounded-xl bg-rose-500/15 hover:bg-rose-500/25 text-rose-300 text-xs font-semibold">
                                    Decline & Remove
                                </button>
                            </div>
                        </div>
                    `).join('');
            }

            const allStudentsEl = document.getElementById('list-all-students');
            if (allStudentsEl) {
                allStudentsEl.innerHTML = filteredApproved.length === 0
                    ? `<p class="text-xs text-zinc-500">No enrolled students found.</p>`
                    : filteredApproved.map(st => `
                        <div class="p-4 rounded-2xl bg-obsidian border border-white/[0.07] flex flex-col lg:flex-row lg:items-center justify-between gap-3">
                            <div class="space-y-1">
                                <div class="flex flex-wrap items-center gap-2">
                                    <span class="text-sm font-bold text-white">${escapeHTML(st.name)}</span>
                                    <span class="px-2.5 py-0.5 rounded-full text-[11px] font-mono bg-periwinkle/15 text-periwinkle border border-periwinkle/30">
                                        🏫 ${escapeHTML(st.school || 'No School')}
                                    </span>
                                    <span class="px-2 py-0.5 rounded-full text-[10px] font-mono bg-emerald-500/15 text-emerald-400">Approved</span>
                                </div>
                                <div class="text-xs text-zinc-400 font-mono">${escapeHTML(st.email)}</div>
                            </div>
                            <div class="flex flex-wrap items-center gap-2 shrink-0">
                                <button
                                    data-name="${encodeURIComponent(st.name || '')}"
                                    data-email="${encodeURIComponent(st.email || '')}"
                                    data-school="${encodeURIComponent(st.school || '')}"
                                    onclick="openParentReportFromButton(this)"
                                    class="px-3.5 py-2 rounded-xl bg-gold-gradient text-obsidian text-xs font-bold flex items-center gap-1.5 shadow-md shadow-amber-500/15">
                                    <i data-lucide="file-text" class="w-3.5 h-3.5"></i> Export Parent PDF
                                </button>
                                <button onclick="removeStudentById('${escapeHTML(st.id)}')" class="px-3 py-2 rounded-xl bg-rose-500/15 hover:bg-rose-500/25 text-rose-300 text-xs font-semibold flex items-center gap-1">
                                    <i data-lucide="trash-2" class="w-3.5 h-3.5"></i> Remove
                                </button>
                            </div>
                        </div>
                    `).join('');
            }

            const schoolsEl = document.getElementById('list-registered-schools');
            if (schoolsEl) {
                schoolsEl.innerHTML = db.schools.length === 0
                    ? `<p class="col-span-full text-xs text-zinc-500">No schools registered yet.</p>`
                    : db.schools.map(sch => {
                        const count = allStudentsGlobal.filter(u => (u.school || '').toLowerCase() === sch.toLowerCase()).length;
                        return `
                        <div class="p-3.5 rounded-2xl bg-obsidian border border-white/[0.08] flex items-center justify-between gap-2">
                            <div class="min-w-0">
                                <div class="text-xs font-bold text-white truncate">${escapeHTML(sch)}</div>
                                <div class="text-[11px] font-mono text-zinc-400">${count} Student(s)</div>
                            </div>
                            <button
                                data-school="${encodeURIComponent(sch)}"
                                onclick="removeSchoolFromButton(this)"
                                title="Delete School"
                                class="px-2.5 py-1.5 rounded-lg bg-rose-500/15 hover:bg-rose-500/25 text-rose-300 text-[11px] font-semibold shrink-0 flex items-center gap-1">
                                <i data-lucide="trash-2" class="w-3 h-3"></i> Delete
                            </button>
                        </div>`;
                    }).join('');
            }

            // 11. Approvals, Issues & Reports
            const issuesEl = document.getElementById('list-issues');
            const approvalCardsHTML = teacherMode ? pendingStudentsGlobal.map(st => `
                <div class="p-4 rounded-2xl bg-obsidian border border-amber-500/30 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="space-y-0.5">
                        <span class="px-2 py-0.5 rounded text-[10px] font-mono bg-amber-500/15 text-amber-300">Pending Student Approval • ${escapeHTML(st.school)}</span>
                        <div class="text-sm font-bold text-white">${escapeHTML(st.name)}</div>
                        <div class="text-xs text-zinc-400">${escapeHTML(st.email)}</div>
                    </div>
                    <div class="flex items-center gap-2 shrink-0">
                        <button onclick="approveStudentAccount('${escapeHTML(st.id)}')" class="px-3 py-1.5 rounded-xl bg-emerald-500 text-obsidian text-xs font-bold">Approve</button>
                        <button onclick="rejectStudentAccount('${escapeHTML(st.id)}')" class="px-3 py-1.5 rounded-xl bg-rose-500/15 text-rose-300 text-xs font-semibold">Decline</button>
                    </div>
                </div>
            `).join('') : '';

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
                        ${teacherMode ? `
                            <button onclick="toggleIssueStatus('${escapeHTML(iss.id)}')" class="px-3 py-1.5 rounded-xl bg-white/[0.08] hover:bg-white/[0.14] text-xs font-semibold text-white">
                                ${iss.status === 'Resolved' ? 'Reopen' : 'Resolve'}
                            </button>
                        ` : ''}
                        ${deleteBtnHTML('issues', iss.id)}
                    </div>
                </div>
            `).join('');

            issuesEl.innerHTML = (approvalCardsHTML + issueCardsHTML) || `<p class="text-xs text-zinc-500">No pending approvals or reported issues.</p>`;

            const repEl = document.getElementById('list-reports');
            repEl.innerHTML = schoolReports.length === 0
                ? emptyStateHTML('file-bar-chart', 'No Progress Reports Yet', `No reports available yet for ${activeSchool}.`, 'report')
                : schoolReports.map(item => `
                    <div class="glass-card rounded-2xl p-5 space-y-2">
                        <div class="flex items-center justify-between">
                            <span class="text-[11px] font-mono text-amber-400">${escapeHTML(item.student)} • ${escapeHTML(item.date)}</span>
                            <div class="flex items-center gap-1.5">
                                ${teacherMode ? `
                                    <button
                                        data-name="${encodeURIComponent(item.student || '')}"
                                        data-email=""
                                        data-school="${encodeURIComponent(activeSchool)}"
                                        onclick="openParentReportFromButton(this)"
                                        class="px-2 py-1 rounded-lg bg-amber-500/15 text-amber-300 text-[10px] font-bold">PDF</button>
                                ` : ''}
                                ${deleteBtnHTML('reports', item.id)}
                            </div>
                        </div>
                        <h3 class="font-bold text-white text-base">${escapeHTML(item.title)}</h3>
                        <p class="text-xs text-zinc-300 leading-relaxed">${escapeHTML(item.notes)}</p>
                    </div>
                `).join('');

            lucide.createIcons();
        }

        // ==================== UNIVERSAL CREATE MODAL ====================
        const modalConfigs = {
            announcement: {
                title: 'Post School Announcement',
                fields: `
                    <input name="title" required placeholder="Announcement Headline (e.g., Mock Exam Friday)" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <textarea name="message" rows="3" required placeholder="Write message for all students..." class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white"></textarea>
                `
            },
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
                    <input name="url" type="url" required placeholder="Video Link (YouTube / Google Drive / MP4)" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                `
            },
            document: {
                title: 'Add Document / Sheet',
                fields: `
                    <input name="title" required placeholder="Sheet Title" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="topic" required placeholder="Topic / Category" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="url" type="url" placeholder="Google Drive / PDF Link (Recommended for large files)" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <div>
                        <label class="block text-[11px] text-zinc-400 mb-1">Or upload file directly (up to 2MB):</label>
                        <input name="file" type="file" accept=".pdf,.doc,.docx,.png,.jpg,.jpeg" class="w-full text-xs text-zinc-400">
                    </div>
                    <input name="notes" placeholder="Description / Mark Scheme notes" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                `
            },
            homework: {
                title: 'Create Homework',
                fields: `
                    <input name="title" required placeholder="Homework Title" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="topic" required placeholder="Topic" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="dueDate" required placeholder="Due Date" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="maxScore" type="number" required placeholder="Max Marks (e.g., 20)" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <div>
                        <label class="block text-xs text-amber-300 mb-1">Upload Homework File (up to 2MB)</label>
                        <input name="hwFile" type="file" accept=".pdf,.png,.jpg,.jpeg,.doc,.docx" class="w-full text-xs text-zinc-400 file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:bg-white/10 file:text-white">
                    </div>
                    <input name="fileLink" type="url" placeholder="Or Google Drive Homework Link (optional)" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <textarea name="instructions" rows="2" placeholder="Instructions or page numbers" class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white"></textarea>
                `
            },
            quiz: {
                title: 'Add External Link Quiz',
                fields: `
                    <input name="title" required placeholder="Quiz Title" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="topic" required placeholder="Topic" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="duration" required placeholder="Duration" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="marks" type="number" required placeholder="Total Marks" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="url" type="url" required placeholder="Google Form / Quiz URL" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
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
                    <input name="student" required placeholder="Student Full Name" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="examTitle" required placeholder="Exam Title" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="score" type="number" step="0.5" required placeholder="Student Score" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="total" type="number" required placeholder="Exam Total Marks" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                `
            },
            performance: {
                title: 'Record Student Grade',
                fields: `
                    <input name="student" required placeholder="Student Full Name" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="assessment" required placeholder="Quiz / Exam / Homework Name" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="score" type="number" required placeholder="Score Achieved" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="total" type="number" required placeholder="Out of Total Marks" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                `
            },
            leaderboard: {
                title: 'Add / Award Student Points',
                fields: `
                    <input name="student" required placeholder="Student Full Name" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="points" type="number" required placeholder="Points to Add (e.g., 50)" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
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
                    <input name="student" required placeholder="Student Full Name" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <input name="title" required placeholder="Report Title" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
                    <textarea name="notes" rows="3" required placeholder="Coach evaluation & recommendations" class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white"></textarea>
                `
            }
        };

        function openCreateModal(type) {
            if (!isTeacher()) {
                showToast('Only Coach accounts can publish content.');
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
            document.getElementById('create-modal').classList.add('hidden');
            document.getElementById('create-modal').classList.remove('flex');
            currentModalType = null;
        }

        async function handleCreateSubmit(e) {
            e.preventDefault();
            if (!isTeacher()) return;

            const activeSchool = getActiveSchool();
            if (!activeSchool) {
                showToast('Please select or add a school first.');
                return;
            }

            const form = e.target;
            const formData = new FormData(form);
            const entry = { id: 'id-' + Date.now(), school: activeSchool };

            try {
                for (const [key, value] of formData.entries()) {
                    if (value instanceof File) {
                        if (value.size > 0) {
                            const b64 = await fileToBase64(value);
                            if (key === 'hwFile') {
                                entry.fileName = value.name;
                                entry.fileUrl = b64;
                            } else {
                                entry.fileName = value.name;
                                entry.url = b64;
                            }
                        }
                    } else {
                        entry[key] = value.trim();
                    }
                }
            } catch (err) {
                showToast(err.message);
                return;
            }

            if (currentModalType === 'homework' && !entry.fileUrl && entry.fileLink) {
                entry.fileUrl = entry.fileLink;
                entry.fileName = entry.fileName || 'Attached Homework Resource';
            }

            if (currentModalType === 'report' || currentModalType === 'announcement') {
                entry.createdAt = new Date().toLocaleDateString();
                entry.date = entry.createdAt;
            }

            if (currentModalType === 'quiz') {
                entry.quizType = 'link';
            }

            if (currentModalType === 'exam_result') {
                db.examResults.unshift(entry);
                recalculateAllExamGrades();
                saveData();
                closeCreateModal();
                showToast('Exam score added and grades recalculated!');
                return;
            }

            const mapToCollection = {
                announcement: 'announcements',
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
                    addPointsToLeaderboard(activeSchool, entry.student, Number(entry.points) || 0);
                } else {
                    db[col].unshift(entry);
                }
                saveData();
                showToast(`Published for ${activeSchool}!`);
            }
            closeCreateModal();
        }

        // ==================== HOMEWORK SUBMISSION & GRADE ADJUSTMENT ====================
        async function submitStudentHomework(e) {
            e.preventDefault();
            if (!isApprovedUser()) {
                enforceAccessGate();
                return;
            }
            const activeSchool = getActiveSchool();
            if (!activeSchool) {
                showToast('Please sign in first.');
                return;
            }
            const hwId = document.getElementById('sub-hw-select').value;
            const hwObj = db.homework.find(h => h.id === hwId);
            if (!hwObj) {
                showToast('No homework selected.');
                return;
            }

            const studentName = document.getElementById('sub-student-name').value.trim();
            const fileInput = document.getElementById('sub-hw-file');
            const notes = document.getElementById('sub-hw-link').value.trim();

            let fileDataUrl = '';
            let attachment = notes || 'Submitted solution';

            if (fileInput.files[0]) {
                try {
                    fileDataUrl = await fileToBase64(fileInput.files[0]);
                    attachment = fileInput.files[0].name;
                } catch (err) {
                    showToast(err.message);
                    return;
                }
            }

            const alreadySubmitted = db.submissions.some(s =>
                (s.school || '').toLowerCase() === activeSchool.toLowerCase() &&
                s.hwId === hwId &&
                (s.studentName || '').toLowerCase() === studentName.toLowerCase()
            );

            db.submissions.unshift({
                id: 'sub-' + Date.now(),
                school: activeSchool,
                hwId,
                hwTitle: hwObj.title,
                studentName,
                attachment,
                fileDataUrl,
                notes,
                submittedAt: new Date().toLocaleString(),
                adjustedGrade: '',
                teacherFeedback: ''
            });

            let awardedMsg = '';
            if (!alreadySubmitted) {
                addPointsToLeaderboard(activeSchool, studentName, HW_SUBMISSION_POINTS);
                awardedMsg = ` (+${HW_SUBMISSION_POINTS} Leaderboard pts added automatically!)`;
            }

            e.target.reset();
            if (db.currentUser && db.currentUser.role === 'student') {
                document.getElementById('sub-student-name').value = db.currentUser.name;
            }
            saveData();
            showToast(`Homework submitted successfully!${awardedMsg}`);
        }

        function adjustHomeworkGrade(subId) {
            if (!isTeacher()) return;
            const sub = db.submissions.find(s => s.id === subId);
            if (!sub) return;

            const box = document.createElement('div');
            box.className = 'fixed inset-0 z-[85] flex items-center justify-center p-4 bg-black/80 backdrop-blur-sm';
            box.innerHTML = `
                <div class="glass-card rounded-2xl max-w-sm w-full p-5 border border-white/10 space-y-3">
                    <h4 class="text-sm font-bold text-white">Grade Homework — ${escapeHTML(sub.studentName)}</h4>
                    <input id="adj-grade-input" type="text" value="${escapeHTML(sub.adjustedGrade || '')}" placeholder="e.g., 19 / 20" class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white font-mono">
                    <input id="adj-note-input" type="text" value="${escapeHTML(sub.teacherFeedback || '')}" placeholder="Coach feedback / note" class="w-full px-3.5 py-2 rounded-xl bg-obsidian border border-white/10 text-sm text-white">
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
            if (!isApprovedUser()) {
                enforceAccessGate();
                return;
            }
            const m = document.getElementById('issue-modal');
            if (db.currentUser) document.getElementById('issue-reporter').value = db.currentUser.name;
            m.classList.remove('hidden');
            m.classList.add('flex');
        }

        function closeIssueModal() {
            document.getElementById('issue-modal').classList.add('hidden');
            document.getElementById('issue-modal').classList.remove('flex');
        }

        function submitIssueReport(e) {
            e.preventDefault();
            if (!isApprovedUser()) return;
            const activeSchool = getActiveSchool();
            if (!activeSchool) {
                showToast('Please sign in first.');
                return;
            }
            db.issues.unshift({
                id: 'iss-' + Date.now(),
                school: activeSchool,
                reporter: document.getElementById('issue-reporter').value.trim(),
                category: document.getElementById('issue-category').value,
                subject: document.getElementById('issue-subject').value.trim(),
                details: document.getElementById('issue-details').value.trim(),
                status: 'Open',
                createdAt: new Date().toLocaleString()
            });
            e.target.reset();
            saveData();
            closeIssueModal();
            showToast(`Issue sent to ${activeSchool} Coach.`);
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
            if (!isTeacher()) return;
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
            if (!isTeacher()) return;
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function (evt) {
                try {
                    db = normalizeAcademyPayload(JSON.parse(evt.target.result));
                    recalculateAllExamGrades();
                    saveData();
                    showToast('Backup restored!');
                } catch (err) { showToast('Invalid JSON file.'); }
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
            setTimeout(() => el.remove(), 3200);
        }

        window.onload = function () {
            recalculateAllExamGrades();
            populateSchoolDropdowns();
            renderAll();
        };
    </script>
</body>
</html>
