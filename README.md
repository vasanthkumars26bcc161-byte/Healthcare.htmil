<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tamil Nadu Multispecialty Outpatient Hospital • Accessible Queue System</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Standards-compliant QRCode generator for genuinely scannable QR codes -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Tamil:wght@400;500;600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-canvas: #FAF8F5;
      --bg-card: #FFFFFF;
      --border-subtle: #E2E8F0;
      --border-sand: #E6E0D6;
      --text-main: #1E293B;
      --text-muted: #475569;
      --accent-teal: #0F766E;
      --accent-teal-dark: #115E59;
      --accent-blue: #0284C7;
    }

    body {
      font-family: 'Plus Jakarta Sans', 'Noto Sans Tamil', system-ui, -apple-system, sans-serif;
      background-color: var(--bg-canvas);
      color: var(--text-main);
      transition: background-color 0.2s ease, color 0.2s ease;
    }

    /* A+ Large Text Mode */
    html.large-text {
      font-size: 18.5px;
    }

    /* High Contrast Accessible Mode */
    body.high-contrast {
      --bg-canvas: #FFFFFF;
      --bg-card: #FFFFFF;
      --border-subtle: #000000;
      --border-sand: #000000;
      --text-main: #000000;
      --text-muted: #111827;
      --accent-teal: #004D40;
      --accent-blue: #01579B;
      background-color: #FFFFFF !important;
      color: #000000 !important;
    }

    body.high-contrast .hc-card {
      border: 2.5px solid #000000 !important;
      box-shadow: none !important;
      background-color: #FFFFFF !important;
    }

    body.high-contrast .hc-btn-primary {
      background-color: #000000 !important;
      color: #FFFFFF !important;
      border: 2px solid #000000 !important;
    }

    /* Clean Light Phone Input Guarantee */
    input[type="tel"], input[type="text"], select {
      background-color: #FFFFFF !important;
      color: #1E293B !important;
    }

    /* QR Container Styling */
    .qr-wrapper {
      background: #FFFFFF;
      padding: 14px;
      border-radius: 14px;
      border: 2px solid #E2E8F0;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }
    .qr-wrapper img, .qr-wrapper canvas {
      display: block !important;
      image-rendering: pixelated;
    }

    @keyframes pulseSync {
      0%, 100% { transform: scale(1); opacity: 1; }
      50% { transform: scale(1.25); opacity: 0.7; }
    }
    .sync-dot {
      animation: pulseSync 2s infinite;
    }

    @media print {
      body * { visibility: hidden; }
      #printable-slip-area, #printable-slip-area * { visibility: visible; }
      #printable-slip-area {
        position: fixed;
        left: 0;
        top: 0;
        width: 100%;
        background: #FFFFFF !important;
        color: #000000 !important;
        padding: 20px;
      }
      .no-print { display: none !important; }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-teal-100 selection:text-teal-900">

  <!-- TOP UTILITY BAR: Accessibility + Helplines + Live Clock -->
  <div class="bg-slate-900 text-white text-xs sm:text-sm border-b border-slate-800 no-print">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 py-2 flex flex-wrap items-center justify-between gap-2">
      <!-- Accessibility Controls -->
      <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
        <button id="btn-lang" onclick="toggleLanguage()" class="px-3 py-1.5 rounded-lg bg-teal-600 hover:bg-teal-500 text-white font-bold tracking-wide transition flex items-center gap-1.5 shadow-sm cursor-pointer">
          <span>🌐</span>
          <span id="lbl-lang-btn">தமிழ் / English</span>
        </button>
        <button id="btn-large-text" onclick="toggleLargeText()" class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 font-semibold transition cursor-pointer">
          A+ <span data-i18n="largeText">Large Text</span>
        </button>
        <button id="btn-high-contrast" onclick="toggleHighContrast()" class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 font-semibold transition cursor-pointer">
          ◐ <span data-i18n="highContrast">High Contrast</span>
        </button>
      </div>

      <!-- Tamil Nadu Emergency & Support Helplines -->
      <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
        <a href="tel:104" class="px-2 py-1 rounded bg-emerald-900/80 hover:bg-emerald-800 border border-emerald-700 text-emerald-100 font-semibold flex items-center gap-1">
          📞 <span>104</span> <span class="hidden md:inline" data-i18n="hl104Short">Health</span>
        </a>
        <a href="tel:108" class="px-2 py-1 rounded bg-rose-900/80 hover:bg-rose-800 border border-rose-700 text-rose-100 font-semibold flex items-center gap-1">
          🚑 <span>108</span> <span class="hidden md:inline" data-i18n="hl108Short">Ambulance</span>
        </a>
        <a href="tel:1253" class="px-2 py-1 rounded bg-amber-900/80 hover:bg-amber-800 border border-amber-700 text-amber-100 font-semibold flex items-center gap-1">
          👴 <span>1253</span> <span class="hidden md:inline" data-i18n="hl1253Short">Senior Citizen</span>
        </a>
        <a href="tel:1098" class="px-2 py-1 rounded bg-sky-900/80 hover:bg-sky-800 border border-sky-700 text-sky-100 font-semibold flex items-center gap-1">
          🧒 <span>1098</span> <span class="hidden md:inline" data-i18n="hl1098Short">Childline</span>
        </a>
      </div>

      <!-- Live Real-Time Clock -->
      <div class="flex items-center gap-2 font-mono text-xs sm:text-sm bg-slate-800/90 px-3 py-1 rounded-lg border border-slate-700 text-teal-200">
        <span>🕒</span>
        <span id="live-clock">Saturday, December 5, 2026 • 06:00:00 PM</span>
      </div>
    </div>
  </div>

  <!-- HOSPITAL BRAND HEADER & SERVER SYNC MONITOR -->
  <header class="bg-white border-b border-[#E6E0D6] shadow-sm sticky top-0 z-30 no-print hc-card">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 py-3">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
        <!-- Brand & Address -->
        <div class="flex items-start sm:items-center gap-3 cursor-pointer" onclick="switchView('home')">
          <div class="w-12 h-12 rounded-2xl bg-teal-700 text-white flex items-center justify-center text-2xl font-extrabold shadow-sm shrink-0">
            🏥
          </div>
          <div>
            <div class="flex flex-wrap items-center gap-2">
              <h1 class="text-lg sm:text-xl font-extrabold text-slate-900 tracking-tight" data-i18n="hospitalName">
                Tamil Nadu Multispecialty Outpatient Hospital
              </h1>
              <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-100 text-emerald-900 border border-emerald-300">
                <span class="w-2 h-2 rounded-full bg-emerald-600"></span>
                <span data-i18n="opdStatus">OPD & Pharmacy Open</span>
              </span>
            </div>
            <p class="text-xs sm:text-sm text-slate-600 font-medium mt-0.5" data-i18n="hospitalAddress">
              Government Multispecialty Outpatient Hospital, Anna Salai, Chennai – 600002, Tamil Nadu
            </p>
          </div>
        </div>

        <!-- Live Hospital Totals + Multi-Terminal Server Sync Pill -->
        <div class="flex flex-wrap items-center gap-2 sm:gap-3">
          <!-- Seen & Waiting Pill -->
          <div class="flex items-center gap-2 bg-[#FAF8F5] border border-[#E6E0D6] px-3 py-1.5 rounded-xl text-xs sm:text-sm font-bold">
            <span class="text-emerald-800">✅ <span data-i18n="patientsSeen">Patients Seen</span>: <strong id="hdr-seen-count" class="text-base">14</strong></span>
            <span class="text-slate-300">|</span>
            <span class="text-amber-800">⏳ <span data-i18n="patientsWaiting">Patients Waiting</span>: <strong id="hdr-waiting-count" class="text-base">7</strong></span>
          </div>

          <!-- Server Sync Status Button -->
          <button onclick="openServerModal()" class="flex items-center gap-2 bg-sky-50 hover:bg-sky-100 border border-sky-200 text-sky-900 px-3 py-1.5 rounded-xl text-xs sm:text-sm font-bold transition cursor-pointer">
            <span class="w-2.5 h-2.5 rounded-full bg-emerald-500 sync-dot"></span>
            <span>🖥️ <span data-i18n="serverSyncLabel">Hospital Server Sync</span> • <strong id="hdr-terminal-count">6</strong> <span data-i18n="terminalsConnected">Terminals</span></span>
          </button>
        </div>
      </div>

      <!-- Navigation Bar -->
      <nav class="mt-3 pt-2.5 border-t border-slate-100 flex items-center gap-1.5 overflow-x-auto pb-1">
        <button onclick="switchView('home')" id="nav-home" class="nav-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition cursor-pointer bg-teal-700 text-white">
          🏠 <span data-i18n="navHome">Home Hub</span>
        </button>
        <button onclick="switchView('booking')" id="nav-booking" class="nav-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition cursor-pointer bg-slate-100 text-slate-700 hover:bg-slate-200">
          🎫 <span data-i18n="navBooking">Book Token & Departments</span>
        </button>
        <button onclick="switchView('elderly')" id="nav-elderly" class="nav-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition cursor-pointer bg-slate-100 text-slate-700 hover:bg-slate-200">
          👴 <span data-i18n="navElderly">Older Adults Mode</span>
        </button>
        <button onclick="switchView('kids')" id="nav-kids" class="nav-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition cursor-pointer bg-slate-100 text-slate-700 hover:bg-slate-200">
          🎒 <span data-i18n="navKids">School Kids Mode</span>
        </button>
        <button onclick="switchView('waiting')" id="nav-waiting" class="nav-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition cursor-pointer bg-slate-100 text-slate-700 hover:bg-slate-200">
          📺 <span data-i18n="navWaiting">Waiting Hall TV & Floor Guide</span>
        </button>
        <button onclick="switchView('pharmacy')" id="nav-pharmacy" class="nav-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition cursor-pointer bg-slate-100 text-slate-700 hover:bg-slate-200">
          💊 <span data-i18n="navPharmacy">Pharmacy & Billing</span>
        </button>
        <button onclick="switchView('doctors')" id="nav-doctors" class="nav-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition cursor-pointer bg-slate-100 text-slate-700 hover:bg-slate-200">
          🩺 <span data-i18n="navDoctors">Doctors, Staff & Setup</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- LIVE SYNC & VOICE TOAST BANNER -->
  <div id="global-toast-area" class="max-w-7xl mx-auto w-full px-3 sm:px-6 pt-3 space-y-2 no-print"></div>

  <!-- IMMEDIATE 1-SECOND IN-APP SMS ALERT CARD (Shown only after valid 10-digit phone is connected & triggered) -->
  <div id="sms-alert-container" class="max-w-4xl mx-auto w-full px-3 sm:px-6 pt-3 hidden no-print"></div>

  <!-- MAIN CONTENT CONTAINER -->
  <main class="flex-1 max-w-7xl mx-auto w-full px-3 sm:px-6 py-5 space-y-6">

    <!-- =========================================================
         VIEW 1: HOME PAGE HUB (Dedicated Landing Interface)
         ========================================================= -->
    <section id="view-home" class="space-y-6">
      <!-- Live Hospital Headcount, Availability & Queue Summary Banner -->
      <div class="bg-white rounded-2xl border border-[#E6E0D6] p-5 sm:p-6 shadow-sm hc-card">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 pb-4 border-b border-slate-100">
          <div>
            <span class="inline-block px-3 py-1 rounded-full bg-teal-50 text-teal-800 border border-teal-200 text-xs font-extrabold uppercase tracking-wider mb-1" data-i18n="homeBadge">
              Accessible Outpatient Portal • Tamil Nadu
            </span>
            <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900" data-i18n="homeWelcomeTitle">
              Simple, Voice-Guided Hospital Queue for Everyone
            </h2>
            <p class="text-sm text-slate-600 mt-1" data-i18n="homeWelcomeSub">
              Designed for older adults, school children, caregivers, doctors, and pharmacy staff with Tamil & English support.
            </p>
          </div>
          <div class="flex flex-wrap gap-2">
            <button onclick="openPhoneCheckInModal()" class="px-4 py-2.5 rounded-xl bg-sky-700 hover:bg-sky-800 text-white font-bold text-sm shadow-sm transition cursor-pointer flex items-center gap-2 hc-btn-primary">
              📱 <span data-i18n="phoneCheckInBtn">Phone Check-In / Submit Token</span>
            </button>
            <button onclick="openServerModal()" class="px-4 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 font-bold text-sm border border-slate-300 transition cursor-pointer flex items-center gap-2">
              🖥️ <span data-i18n="viewTerminalsBtn">Server & User ID Log</span>
            </button>
          </div>
        </div>

        <!-- 4 Live Hospital KPI Cards -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4 mt-4">
          <div class="rounded-xl bg-[#FAF8F5] border border-[#E6E0D6] p-4 hc-card">
            <div class="text-xs font-bold text-slate-500 uppercase" data-i18n="kpiDoctorsTitle">Doctors On Duty</div>
            <div class="mt-1 flex items-baseline justify-between">
              <span id="home-total-doctors" class="text-2xl sm:text-3xl font-extrabold text-teal-800">17</span>
              <span class="text-xs font-bold text-emerald-700 bg-emerald-100 px-2 py-0.5 rounded-full">
                <span id="home-avail-doctors">15</span> <span data-i18n="availableWord">Available</span>
              </span>
            </div>
            <div class="text-xs text-slate-600 mt-1">
              <span id="home-break-doctors">2</span> <span data-i18n="onBreakRoundWord">On Break / Ward Round</span>
            </div>
          </div>

          <div class="rounded-xl bg-[#FAF8F5] border border-[#E6E0D6] p-4 hc-card">
            <div class="text-xs font-bold text-slate-500 uppercase" data-i18n="kpiStaffTitle">Active Hospital Staff</div>
            <div class="mt-1 flex items-baseline justify-between">
              <span id="home-total-staff" class="text-2xl sm:text-3xl font-extrabold text-sky-800">28</span>
              <span class="text-xs font-bold text-sky-800 bg-sky-100 px-2 py-0.5 rounded-full" data-i18n="allCountersActive">
                All Counters Active
              </span>
            </div>
            <div class="text-xs text-slate-600 mt-1" data-i18n="kpiStaffSub">
              Front Desk, Nursing, Pharmacy & Attendants
            </div>
          </div>

          <div class="rounded-xl bg-[#FAF8F5] border border-[#E6E0D6] p-4 hc-card">
            <div class="text-xs font-bold text-slate-500 uppercase" data-i18n="kpiQueueTitle">OPD Queue Status</div>
            <div class="mt-1 flex items-baseline gap-3">
              <span class="text-lg sm:text-xl font-extrabold text-emerald-800">
                <span data-i18n="seenShort">Seen</span>: <span id="home-seen-count">14</span>
              </span>
              <span class="text-slate-300">|</span>
              <span class="text-lg sm:text-xl font-extrabold text-amber-800">
                <span data-i18n="waitingShort">Waiting</span>: <span id="home-waiting-count">7</span>
              </span>
            </div>
            <div class="text-xs text-slate-600 mt-1" data-i18n="kpiQueueSub">
              Live synced across all doctor rooms
            </div>
          </div>

          <div class="rounded-xl bg-[#FAF8F5] border border-[#E6E0D6] p-4 hc-card">
            <div class="text-xs font-bold text-slate-500 uppercase" data-i18n="kpiPharmacyTitle">Pre-Arrival Pharmacy</div>
            <div class="mt-1 flex items-baseline justify-between">
              <span id="home-pharm-count" class="text-2xl sm:text-3xl font-extrabold text-purple-800">3</span>
              <span class="text-xs font-bold text-purple-800 bg-purple-100 px-2 py-0.5 rounded-full" data-i18n="noPaperBillTag">
                No Paper Bill Needed
              </span>
            </div>
            <div class="text-xs text-slate-600 mt-1" data-i18n="kpiPharmacySub">
              Bills sent digitally before arrival
            </div>
          </div>
        </div>
      </div>

      <!-- Centered Heading with Accent Underline -->
      <div class="text-center pt-1">
        <h3 class="text-xl sm:text-2xl font-extrabold text-slate-900" data-i18n="chooseInterfaceHeading">
          Choose Your Hospital Interface
        </h3>
        <div class="w-20 h-1.5 bg-teal-600 mx-auto rounded-full mt-2"></div>
        <p class="text-xs sm:text-sm text-slate-600 mt-2" data-i18n="chooseInterfaceSub">
          Tap any card below to open its dedicated, easy-to-use workspace
        </p>
      </div>

      <!-- Stacked / Portal Cards for Each Interface -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <!-- Card 1: Book OPD Token & Departments -->
        <button onclick="switchView('booking')" class="text-left bg-white hover:bg-teal-50/40 rounded-2xl border-2 border-[#E6E0D6] hover:border-teal-600 p-5 shadow-sm transition flex items-start gap-4 cursor-pointer hc-card group">
          <div class="w-14 h-14 rounded-2xl bg-teal-100 text-teal-800 flex items-center justify-center text-3xl shrink-0 group-hover:scale-105 transition">
            🎫
          </div>
          <div class="flex-1">
            <div class="flex items-center justify-between gap-2">
              <h4 class="text-lg font-extrabold text-slate-900" data-i18n="cardBookingTitle">1. Book OPD Token & Departments</h4>
              <span class="text-teal-700 font-extrabold text-lg">→</span>
            </div>
            <p class="text-sm text-slate-600 mt-1" data-i18n="cardBookingDesc">
              Register new patients, pick from 17+ doctors & rooms, generate scannable QR slips, and connect 10-digit SMS alerts.
            </p>
          </div>
        </button>

        <!-- Card 2: Older Adults Mode -->
        <button onclick="switchView('elderly')" class="text-left bg-white hover:bg-amber-50/40 rounded-2xl border-2 border-[#E6E0D6] hover:border-amber-600 p-5 shadow-sm transition flex items-start gap-4 cursor-pointer hc-card group">
          <div class="w-14 h-14 rounded-2xl bg-amber-100 text-amber-900 flex items-center justify-center text-3xl shrink-0 group-hover:scale-105 transition">
            👴
          </div>
          <div class="flex-1">
            <div class="flex items-center justify-between gap-2">
              <h4 class="text-lg font-extrabold text-slate-900" data-i18n="cardElderlyTitle">2. Older Adults Mode (Comfort Lock)</h4>
              <span class="text-amber-800 font-extrabold text-lg">→</span>
            </div>
            <p class="text-sm text-slate-600 mt-1" data-i18n="cardElderlyDesc">
              Extra-large text, fixed room Comfort Lock guarantee, Tamil/English voice read-aloud, QR code pass, and pharmacy counter guidance.
            </p>
          </div>
        </button>

        <!-- Card 3: School Kids Mode -->
        <button onclick="switchView('kids')" class="text-left bg-white hover:bg-sky-50/40 rounded-2xl border-2 border-[#E6E0D6] hover:border-sky-600 p-5 shadow-sm transition flex items-start gap-4 cursor-pointer hc-card group">
          <div class="w-14 h-14 rounded-2xl bg-sky-100 text-sky-900 flex items-center justify-center text-3xl shrink-0 group-hover:scale-105 transition">
            🎒
          </div>
          <div class="flex-1">
            <div class="flex items-center justify-between gap-2">
              <h4 class="text-lg font-extrabold text-slate-900" data-i18n="cardKidsTitle">3. School Kids Mode & Star Rewards</h4>
              <span class="text-sky-800 font-extrabold text-lg">→</span>
            </div>
            <p class="text-sm text-slate-600 mt-1" data-i18n="cardKidsDesc">
              Kid-friendly picture steps, simple icons with minimal reading, and an interactive Star Counter while waiting for the doctor.
            </p>
          </div>
        </button>

        <!-- Card 4: Waiting Hall TV & Floor Guide -->
        <button onclick="switchView('waiting')" class="text-left bg-white hover:bg-indigo-50/40 rounded-2xl border-2 border-[#E6E0D6] hover:border-indigo-600 p-5 shadow-sm transition flex items-start gap-4 cursor-pointer hc-card group">
          <div class="w-14 h-14 rounded-2xl bg-indigo-100 text-indigo-900 flex items-center justify-center text-3xl shrink-0 group-hover:scale-105 transition">
            📺
          </div>
          <div class="flex-1">
            <div class="flex items-center justify-between gap-2">
              <h4 class="text-lg font-extrabold text-slate-900" data-i18n="cardWaitingTitle">4. Waiting Hall TV & Floor Guide</h4>
              <span class="text-indigo-800 font-extrabold text-lg">→</span>
            </div>
            <p class="text-sm text-slate-600 mt-1" data-i18n="cardWaitingDesc">
              Public waiting hall display showing Now Serving & Up Next tokens per room, Seen/Waiting counts, and wheelchair floor map.
            </p>
          </div>
        </button>

        <!-- Card 5: Pharmacy & Billing Counter -->
        <button onclick="switchView('pharmacy')" class="text-left bg-white hover:bg-purple-50/40 rounded-2xl border-2 border-[#E6E0D6] hover:border-purple-600 p-5 shadow-sm transition flex items-start gap-4 cursor-pointer hc-card group">
          <div class="w-14 h-14 rounded-2xl bg-purple-100 text-purple-900 flex items-center justify-center text-3xl shrink-0 group-hover:scale-105 transition">
            💊
          </div>
          <div class="flex-1">
            <div class="flex items-center justify-between gap-2">
              <h4 class="text-lg font-extrabold text-slate-900" data-i18n="cardPharmacyTitle">5. Hospital Pharmacy & Digital Bills</h4>
              <span class="text-purple-800 font-extrabold text-lg">→</span>
            </div>
            <p class="text-sm text-slate-600 mt-1" data-i18n="cardPharmacyDesc">
              Pre-arrival prescription bills sent directly from doctors, transparent ₹ medicine prices, CM Health Scheme free toggle, and pharmacy tokens.
            </p>
          </div>
        </button>

        <!-- Card 6: Doctors, Staff & Profile Setup -->
        <button onclick="switchView('doctors')" class="text-left bg-white hover:bg-emerald-50/40 rounded-2xl border-2 border-[#E6E0D6] hover:border-emerald-600 p-5 shadow-sm transition flex items-start gap-4 cursor-pointer hc-card group">
          <div class="w-14 h-14 rounded-2xl bg-emerald-100 text-emerald-900 flex items-center justify-center text-3xl shrink-0 group-hover:scale-105 transition">
            🩺
          </div>
          <div class="flex-1">
            <div class="flex items-center justify-between gap-2">
              <h4 class="text-lg font-extrabold text-slate-900" data-i18n="cardDoctorsTitle">6. Doctors, Staff & Profile Setup</h4>
              <span class="text-emerald-800 font-extrabold text-lg">→</span>
            </div>
            <p class="text-sm text-slate-600 mt-1" data-i18n="cardDoctorsDesc">
              Call Next Member live sync, route patients to Pharmacy/Lab, toggle doctor break status, create new doctor profiles, and manage staff duty.
            </p>
          </div>
        </button>
      </div>
    </section>

    <!-- =========================================================
         VIEW 2: BOOK OPD TOKEN & DEPARTMENTS DIRECTORY
         ========================================================= -->
    <section id="view-booking" class="hidden space-y-6">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <div>
          <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900" data-i18n="bookingHeaderTitle">
            Book OPD Token & Choose Specialist Department
          </h2>
          <p class="text-sm text-slate-600" data-i18n="bookingHeaderSub">
            Register a token, connect a 10-digit mobile number for instant SMS, or print a scannable QR slip.
          </p>
        </div>
        <button onclick="switchView('home')" class="px-3.5 py-2 rounded-xl bg-white border border-slate-300 text-slate-700 font-bold text-sm hover:bg-slate-50 cursor-pointer">
          ← <span data-i18n="backHome">Back to Home Hub</span>
        </button>
      </div>

      <!-- Two-Column Registration & Directory Layout -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <!-- LEFT COLUMN: Quick Token Registration Form (5 cols) -->
        <div class="lg:col-span-5 bg-white rounded-2xl border border-[#E6E0D6] p-5 sm:p-6 shadow-sm space-y-4 hc-card">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3">
            <h3 class="text-lg font-extrabold text-teal-900 flex items-center gap-2">
              <span>📝</span> <span data-i18n="regFormTitle">OPD Token Registration</span>
            </h3>
            <span class="text-xs font-mono font-bold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700">
              ID: USR-KIOSK-02
            </span>
          </div>

          <!-- Patient Name -->
          <div>
            <label class="block text-sm font-bold text-slate-800 mb-1" data-i18n="lblPatientName">Patient Name *</label>
            <input type="text" id="reg-name" placeholder="e.g., Selvi Amma or Aarav" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-200 outline-none text-base font-medium" />
          </div>

          <!-- Health Problem + Smart Auto-Suggest -->
          <div>
            <label class="block text-sm font-bold text-slate-800 mb-1" data-i18n="lblProblem">Health Problem / Chief Complaint *</label>
            <input type="text" id="reg-problem" oninput="handleProblemAutoSuggest()" placeholder="e.g., Knee pain, Fever, Eye checkup, Sugar" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-200 outline-none text-base font-medium" />
            <p id="auto-suggest-hint" class="text-xs text-teal-700 font-semibold mt-1 hidden"></p>
          </div>

          <!-- Patient Category -->
          <div>
            <label class="block text-sm font-bold text-slate-800 mb-1.5" data-i18n="lblCategory">Patient Category</label>
            <div class="grid grid-cols-3 gap-2">
              <button type="button" onclick="selectCategory('Older Adult')" id="cat-elderly" class="cat-btn py-2.5 px-2 rounded-xl border-2 border-teal-600 bg-teal-50 text-teal-900 font-bold text-xs sm:text-sm cursor-pointer">
                👴 <span data-i18n="catElderly">Older Adult</span>
              </button>
              <button type="button" onclick="selectCategory('School Kid')" id="cat-kid" class="cat-btn py-2.5 px-2 rounded-xl border-2 border-slate-200 bg-white text-slate-700 font-bold text-xs sm:text-sm cursor-pointer">
                🎒 <span data-i18n="catKid">School Kid</span>
              </button>
              <button type="button" onclick="selectCategory('General')" id="cat-general" class="cat-btn py-2.5 px-2 rounded-xl border-2 border-slate-200 bg-white text-slate-700 font-bold text-xs sm:text-sm cursor-pointer">
                🧑 <span data-i18n="catGeneral">General</span>
              </button>
            </div>
          </div>

          <!-- Department & Doctor Dropdown -->
          <div>
            <label class="block text-sm font-bold text-slate-800 mb-1" data-i18n="lblDeptDoctor">Select Department & Doctor (Room)</label>
            <select id="reg-doctor-select" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-teal-600 outline-none text-sm sm:text-base font-semibold"></select>
          </div>

          <!-- Toggles: Comfort Lock & Urgent Triage -->
          <div class="space-y-2.5 bg-[#FAF8F5] p-3.5 rounded-xl border border-[#E6E0D6]">
            <label class="flex items-start gap-2.5 cursor-pointer">
              <input type="checkbox" id="reg-comfort-lock" checked class="mt-1 w-5 h-5 accent-teal-700 rounded cursor-pointer" />
              <div>
                <span class="text-sm font-bold text-slate-900" data-i18n="lblComfortLockCheck">Enable Comfort Lock (Keep room fixed, do not shuffle)</span>
                <p class="text-xs text-slate-600" data-i18n="descComfortLockCheck">Recommended for Older Adults & Ortho patients.</p>
              </div>
            </label>

            <label class="flex items-start gap-2.5 cursor-pointer pt-1 border-t border-slate-200/80">
              <input type="checkbox" id="reg-urgent" class="mt-1 w-5 h-5 accent-rose-600 rounded cursor-pointer" />
              <div>
                <span class="text-sm font-bold text-rose-800" data-i18n="lblUrgentCheck">🚨 Urgent / Priority Triage Case</span>
                <p class="text-xs text-slate-600" data-i18n="descUrgentCheck">Places high fever, chest pain, or dizziness near front without breaking Comfort Lock.</p>
              </div>
            </label>
          </div>

          <!-- STRICT 10-DIGIT PHONE CONNECTION SECTION (Clean Light Surface, Blank by Default) -->
          <div class="rounded-xl border-2 border-sky-200 bg-sky-50/50 p-3.5 space-y-2.5">
            <div class="flex items-center justify-between">
              <label for="reg-phone" class="text-sm font-extrabold text-slate-900 flex items-center gap-1.5">
                📱 <span data-i18n="lblPhoneConnect">Patient Mobile Number (Optional SMS)</span>
              </label>
              <span id="phone-connected-badge" class="hidden px-2.5 py-0.5 rounded-full text-xs font-extrabold bg-emerald-100 text-emerald-900 border border-emerald-300">
                ✓ Phone Connected
              </span>
            </div>

            <div class="flex flex-col sm:flex-row gap-2">
              <div class="flex items-center bg-white border border-slate-300 rounded-xl px-3 py-2 flex-1 focus-within:border-sky-600 focus-within:ring-2 focus-within:ring-sky-200">
                <span class="text-slate-500 font-bold text-sm pr-2 border-r border-slate-200">+91</span>
                <input
                  type="tel"
                  id="reg-phone"
                  maxlength="10"
                  autocomplete="off"
                  oninput="handlePhoneInput(this)"
                  placeholder="Enter 10-digit mobile number"
                  class="w-full pl-2.5 text-base font-semibold bg-white text-slate-900 placeholder-slate-400 outline-none"
                />
              </div>
              <button type="button" onclick="connectAndVerifyPhone()" class="px-3.5 py-2.5 rounded-xl bg-sky-700 hover:bg-sky-800 text-white font-bold text-xs sm:text-sm whitespace-nowrap transition cursor-pointer hc-btn-primary">
                <span data-i18n="btnConnectPhone">Connect & Verify Phone</span>
              </button>
            </div>
            <p id="phone-validation-msg" class="text-xs font-semibold text-slate-600" data-i18n="phoneHelperNote">
              SMS alerts remain locked until a valid 10-digit mobile number is entered and connected.
            </p>

            <!-- Optional Caregiver / Companion SMS Toggle -->
            <div class="pt-2 border-t border-sky-200/70">
              <label class="flex items-center gap-2 cursor-pointer text-xs sm:text-sm font-bold text-slate-800">
                <input type="checkbox" id="reg-caregiver-toggle" onchange="toggleCaregiverFields()" class="w-4 h-4 accent-sky-700 rounded cursor-pointer" />
                <span data-i18n="lblCaregiverToggle">Also send live SMS alerts to Caregiver / Family Member</span>
              </label>
              <div id="caregiver-fields" class="hidden grid-cols-1 sm:grid-cols-2 gap-2 mt-2">
                <input type="text" id="reg-caregiver-name" placeholder="Caregiver Name (e.g., Son - Karthik)" class="px-3 py-2 rounded-lg border border-slate-300 text-sm bg-white text-slate-900" />
                <input type="tel" id="reg-caregiver-phone" maxlength="10" oninput="this.value=this.value.replace(/\D/g,'').slice(0,10)" placeholder="Caregiver 10-digit mobile" class="px-3 py-2 rounded-lg border border-slate-300 text-sm bg-white text-slate-900" />
              </div>
            </div>
          </div>

          <!-- Dual Token Delivery Action Buttons -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1">
            <button type="button" onclick="submitNewToken('slip')" class="py-3 px-4 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-extrabold text-sm shadow-sm transition cursor-pointer flex items-center justify-center gap-2 hc-btn-primary">
              🖨️ <span data-i18n="btnGenPrintSlip">Generate & Print Kiosk Slip</span>
            </button>
            <button type="button" onclick="submitNewToken('sms')" class="py-3 px-4 rounded-xl bg-sky-700 hover:bg-sky-800 text-white font-extrabold text-sm shadow-sm transition cursor-pointer flex items-center justify-center gap-2 hc-btn-primary">
              📲 <span data-i18n="btnSendSmsAlert">Send Online SMS Alert</span>
            </button>
          </div>
        </div>

        <!-- RIGHT COLUMN: Searchable Directory of All Outpatient Departments & Doctors (7 cols) -->
        <div class="lg:col-span-7 space-y-4">
          <div class="bg-white rounded-2xl border border-[#E6E0D6] p-4 sm:p-5 shadow-sm hc-card">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
              <div>
                <h3 class="text-lg font-extrabold text-slate-900" data-i18n="deptDirectoryTitle">
                  Outpatient Departments & Live Doctor Availability
                </h3>
                <p class="text-xs text-slate-600" data-i18n="deptDirectorySub">
                  Click "Select Dept" on any card to auto-fill the registration form on the left.
                </p>
              </div>
              <input type="text" id="dept-search" oninput="renderDepartmentsGrid()" placeholder="Search doctor, room, or problem..." class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm bg-white text-slate-900 w-full sm:w-64" />
            </div>

            <div id="departments-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3 max-h-[680px] overflow-y-auto pr-1"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         VIEW 3: OLDER ADULTS MODE (Dedicated Accessible Card)
         ========================================================= -->
    <section id="view-elderly" class="hidden space-y-5">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <div>
          <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900" data-i18n="elderlyViewTitle">
            👴 Older Adults Care View • Easy Read & Voice Guide
          </h2>
          <p class="text-sm text-slate-600" data-i18n="elderlyViewSub">
            Large lettering, fixed room Comfort Lock, and Tamil/English audio announcements.
          </p>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <label class="text-sm font-bold text-slate-700" data-i18n="selectTokenLabel">Select Patient Token:</label>
          <select id="elderly-token-select" onchange="selectActiveToken(this.value)" class="px-3.5 py-2 rounded-xl border-2 border-teal-600 bg-white font-extrabold text-sm sm:text-base"></select>
        </div>
      </div>

      <!-- Main Stacked Accessible Token Card -->
      <div id="elderly-token-card" class="bg-white rounded-3xl border-2 border-[#E6E0D6] p-6 sm:p-8 shadow-md space-y-6 hc-card"></div>

      <!-- Separate Stacked Action Cards (Portal Card Style) -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <button onclick="openSlipModal(state.activeTokenId)" class="bg-white hover:bg-teal-50/50 rounded-2xl border-2 border-[#E6E0D6] hover:border-teal-600 p-5 text-left shadow-sm transition cursor-pointer hc-card">
          <div class="text-2xl mb-1">🖨️</div>
          <div class="text-base font-extrabold text-slate-900" data-i18n="cardSlipActionTitle">Print Thermal Token Slip & QR</div>
          <p class="text-xs text-slate-600 mt-1" data-i18n="cardSlipActionDesc">View crisp scannable QR code, room number, and print receipt.</p>
        </button>

        <button onclick="triggerManualSmsForActiveToken()" class="bg-white hover:bg-sky-50/50 rounded-2xl border-2 border-[#E6E0D6] hover:border-sky-600 p-5 text-left shadow-sm transition cursor-pointer hc-card">
          <div class="text-2xl mb-1">📲</div>
          <div class="text-base font-extrabold text-slate-900" data-i18n="cardSmsActionTitle">Instant SMS Alert Status</div>
          <p class="text-xs text-slate-600 mt-1" data-i18n="cardSmsActionDesc">Send or preview live 10-digit mobile SMS update with hospital details.</p>
        </button>

        <button onclick="switchView('pharmacy')" class="bg-white hover:bg-purple-50/50 rounded-2xl border-2 border-[#E6E0D6] hover:border-purple-600 p-5 text-left shadow-sm transition cursor-pointer hc-card">
          <div class="text-2xl mb-1">💊</div>
          <div class="text-base font-extrabold text-slate-900" data-i18n="cardPharmActionTitle">Pharmacy Token & Medicine Bill</div>
          <p class="text-xs text-slate-600 mt-1" data-i18n="cardPharmActionDesc">Check pre-sent digital prescription bill — no paper handover needed.</p>
        </button>
      </div>
    </section>

    <!-- =========================================================
         VIEW 4: SCHOOL KIDS MODE (Kid-Safe Friendly Interface)
         ========================================================= -->
    <section id="view-kids" class="hidden space-y-5">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <div>
          <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900" data-i18n="kidsViewTitle">
            🎒 School Kids Friendly View & Star Counter
          </h2>
          <p class="text-sm text-slate-600" data-i18n="kidsViewSub">
            Simple picture steps and star rewards while waiting with your parent or teacher!
          </p>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <label class="text-sm font-bold text-slate-700" data-i18n="selectTokenLabel">Select Token:</label>
          <select id="kids-token-select" onchange="selectActiveToken(this.value)" class="px-3.5 py-2 rounded-xl border-2 border-sky-600 bg-white font-extrabold text-sm sm:text-base"></select>
        </div>
      </div>

      <div id="kids-token-card" class="bg-white rounded-3xl border-2 border-sky-200 p-6 sm:p-8 shadow-md space-y-6 hc-card"></div>
    </section>

    <!-- =========================================================
         VIEW 5: WAITING HALL TV BOARD & HOSPITAL FLOOR GUIDE
         ========================================================= -->
    <section id="view-waiting" class="hidden space-y-6">
      <div class="bg-white rounded-2xl border border-[#E6E0D6] p-5 shadow-sm flex flex-wrap items-center justify-between gap-4 hc-card">
        <div>
          <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900" data-i18n="waitingTvTitle">
            📺 Public Waiting Hall TV Display
          </h2>
          <p class="text-xs sm:text-sm text-slate-600" data-i18n="waitingTvSub">
            Live room-by-room token call board • Auto-synced across all hospital displays
          </p>
        </div>
        <div class="flex items-center gap-3 bg-teal-50 border border-teal-200 px-4 py-2 rounded-xl font-extrabold text-sm sm:text-base">
          <span class="text-emerald-800">✅ <span data-i18n="patientsSeen">Patients Seen</span>: <span id="tv-seen-count">14</span></span>
          <span class="text-slate-300">|</span>
          <span class="text-amber-800">⏳ <span data-i18n="patientsWaiting">Patients Waiting</span>: <span id="tv-waiting-count">7</span></span>
        </div>
      </div>

      <!-- Live Room Cards Grid -->
      <div id="waiting-hall-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>

      <!-- Hospital Floor & Wheelchair Accessibility Guide -->
      <div class="bg-white rounded-2xl border border-[#E6E0D6] p-5 sm:p-6 shadow-sm space-y-4 hc-card">
        <h3 class="text-lg font-extrabold text-slate-900 flex items-center gap-2">
          <span>🗺️</span> <span data-i18n="floorGuideTitle">Hospital Floor & Accessibility Guide</span>
        </h3>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="p-4 rounded-xl bg-teal-50/70 border border-teal-200">
            <div class="font-extrabold text-teal-900 text-base mb-1" data-i18n="groundFloorTitle">
              Ground Floor (Step-Free Wheelchair Access)
            </div>
            <p class="text-sm text-slate-700" data-i18n="groundFloorDesc">
              Rooms 101–104 (General Medicine & Geriatrics, Pediatrics, Orthopedics, Eye Care), Priority Senior Seating, Pharmacy Counters 1 & 2, Lab Bay 1, Drinking Water & Accessible Restrooms.
            </p>
          </div>
          <div class="p-4 rounded-xl bg-sky-50/70 border border-sky-200">
            <div class="font-extrabold text-sky-900 text-base mb-1" data-i18n="firstFloorTitle">
              First Floor (2 Wide Stretcher & Wheelchair Lifts)
            </div>
            <p class="text-sm text-slate-700" data-i18n="firstFloorDesc">
              Rooms 105–118+ (ENT, Dermatology, Cardiology, Neurology, Diabetology, OB-GYN, Gastroenterology, Pulmonology, Urology, Dental, Surgery, Psychiatry & Physiotherapy).
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         VIEW 6: HOSPITAL PHARMACY & PRE-ARRIVAL DIGITAL BILLING
         ========================================================= -->
    <section id="view-pharmacy" class="hidden space-y-6">
      <div class="bg-white rounded-2xl border border-[#E6E0D6] p-5 shadow-sm flex flex-wrap items-center justify-between gap-4 hc-card">
        <div>
          <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-purple-100 text-purple-900 text-xs font-extrabold mb-1">
            ⚡ <span data-i18n="preArrivalBadge">Pre-Arrival Digital Bill System Active</span>
          </div>
          <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900" data-i18n="pharmacyTitle">
            💊 Hospital Pharmacy & Transparent Medicine Counter
          </h2>
          <p class="text-sm text-slate-600" data-i18n="pharmacySub">
            Doctors send prescription bills digitally before the patient arrives — patients never carry or hand over paper bills.
          </p>
        </div>
        <div class="flex flex-wrap gap-2">
          <button onclick="callNextPharmacyToken()" class="px-4 py-2.5 rounded-xl bg-purple-700 hover:bg-purple-800 text-white font-extrabold text-sm shadow-sm cursor-pointer hc-btn-primary">
            📢 <span data-i18n="btnCallNextPharm">Call Next Pharmacy Token</span>
          </button>
        </div>
      </div>

      <!-- Pharmacy Counters Status -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <div class="bg-white rounded-2xl border-2 border-amber-300 p-4 shadow-sm hc-card">
          <div class="text-xs font-extrabold uppercase text-amber-800" data-i18n="pharmCounter1Title">
            Counter 1 • Senior Citizen & Comfort Lock Express
          </div>
          <div id="pharm-counter-1-now" class="text-lg font-extrabold text-slate-900 mt-1">
            PH-01 — Meenakshi Patti (Ready for Pickup • Patient En Route)
          </div>
        </div>
        <div class="bg-white rounded-2xl border-2 border-teal-300 p-4 shadow-sm hc-card">
          <div class="text-xs font-extrabold uppercase text-teal-800" data-i18n="pharmCounter2Title">
            Counter 2 • General & Outpatient Prescriptions
          </div>
          <div id="pharm-counter-2-now" class="text-lg font-extrabold text-slate-900 mt-1">
            PH-02 — Ravi (Bill Received • Preparing Medicines)
          </div>
        </div>
      </div>

      <!-- Two-Column Pharmacy Queue & Itemized Bill Breakdown -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <!-- Left: Incoming Pre-Arrival Pharmacy Queue -->
        <div class="lg:col-span-5 bg-white rounded-2xl border border-[#E6E0D6] p-5 shadow-sm space-y-3 hc-card">
          <h3 class="text-lg font-extrabold text-slate-900" data-i18n="pharmQueueListTitle">
            Pre-Sent Digital Prescription Queue
          </h3>
          <div id="pharmacy-queue-list" class="space-y-3"></div>
        </div>

        <!-- Right: Active Patient Itemized Prescription Bill -->
        <div class="lg:col-span-7 bg-white rounded-2xl border border-[#E6E0D6] p-5 sm:p-6 shadow-sm space-y-4 hc-card">
          <div id="pharmacy-bill-detail"></div>
        </div>
      </div>

      <!-- Searchable Hospital Medicine Rate Card -->
      <div class="bg-white rounded-2xl border border-[#E6E0D6] p-5 shadow-sm space-y-3 hc-card">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <h3 class="text-lg font-extrabold text-slate-900" data-i18n="medRateCardTitle">
            📋 Hospital Outpatient Medicine Price List (Transparent Rate Card)
          </h3>
          <input type="text" id="med-search" oninput="renderMedicineRateCard()" placeholder="Search medicine name..." class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm bg-white text-slate-900 w-full sm:w-64" />
        </div>
        <div id="medicine-rate-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3"></div>
      </div>
    </section>

    <!-- =========================================================
         VIEW 7: DOCTORS, STAFF & NEW DOCTOR PROFILE SETUP
         ========================================================= -->
    <section id="view-doctors" class="hidden space-y-6">
      <!-- Live Doctor & Staff Count + Availability Summary -->
      <div class="bg-white rounded-2xl border border-[#E6E0D6] p-5 shadow-sm space-y-4 hc-card">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900" data-i18n="doctorsBoardTitle">
              🩺 Doctors & Staff Control Board
            </h2>
            <p class="text-sm text-slate-600" data-i18n="doctorsBoardSub">
              Call next patients, push digital bills to pharmacy, toggle doctor breaks, and create new doctor profiles.
            </p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button onclick="rebalanceQueue()" class="px-4 py-2.5 rounded-xl bg-amber-600 hover:bg-amber-700 text-white font-extrabold text-sm shadow-sm cursor-pointer hc-btn-primary">
              ⚖️ <span data-i18n="btnRebalance">Rebalance Queue (Respect Comfort Lock)</span>
            </button>
          </div>
        </div>

        <!-- Doctor & Staff Live Headcount Bar -->
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2 border-t border-slate-100">
          <div class="p-3 rounded-xl bg-teal-50 border border-teal-200">
            <div class="text-xs font-bold text-teal-800" data-i18n="statTotalDocs">Total Doctors</div>
            <div id="doc-stat-total" class="text-2xl font-extrabold text-teal-950">17</div>
          </div>
          <div class="p-3 rounded-xl bg-emerald-50 border border-emerald-200">
            <div class="text-xs font-bold text-emerald-800" data-i18n="statAvailDocs">Available Now</div>
            <div id="doc-stat-avail" class="text-2xl font-extrabold text-emerald-950">15</div>
          </div>
          <div class="p-3 rounded-xl bg-amber-50 border border-amber-200">
            <div class="text-xs font-bold text-amber-800" data-i18n="statBreakDocs">On Break / Round</div>
            <div id="doc-stat-break" class="text-2xl font-extrabold text-amber-950">2</div>
          </div>
          <div class="p-3 rounded-xl bg-sky-50 border border-sky-200">
            <div class="text-xs font-bold text-sky-800" data-i18n="statTotalStaff">Hospital Staff On Duty</div>
            <div id="doc-stat-staff" class="text-2xl font-extrabold text-sky-950">28</div>
          </div>
        </div>
      </div>

      <!-- Live Queue Control Table + Filter -->
      <div class="bg-white rounded-2xl border border-[#E6E0D6] p-5 shadow-sm space-y-4 hc-card">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <h3 class="text-lg font-extrabold text-slate-900" data-i18n="livePatientQueueBoard">
            Live Patient Queue & Post-Visit Routing
          </h3>
          <select id="doctor-board-filter" onchange="renderDoctorQueueBoard()" class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm font-bold bg-white text-slate-900"></select>
        </div>
        <div id="doctor-queue-list" class="space-y-3"></div>
      </div>

      <!-- Two-Column Bottom: Create New Doctor Profile + Doctor & Staff Duty Directory -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <!-- Create New Doctor Profile Form (5 cols) -->
        <div class="lg:col-span-5 bg-white rounded-2xl border border-[#E6E0D6] p-5 shadow-sm space-y-4 hc-card">
          <h3 class="text-lg font-extrabold text-teal-900 flex items-center gap-2">
            <span>➕</span> <span data-i18n="createDocTitle">Create New Doctor Profile</span>
          </h3>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="newDocNameLbl">Doctor Name *</label>
            <input type="text" id="new-doc-name" placeholder="e.g., Dr. Harish" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm font-semibold" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="newDocDeptLbl">Specialty / Department *</label>
            <input type="text" id="new-doc-dept" placeholder="e.g., Sports Medicine & Ortho" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm font-semibold" />
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="newDocRoomLbl">Room Number *</label>
              <input type="text" id="new-doc-room" placeholder="e.g., Room 118" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm font-semibold" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="newDocStatusLbl">Initial Status</label>
              <select id="new-doc-status" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold">
                <option value="Available">Available</option>
                <option value="Short Break">Short Break (10m)</option>
                <option value="In Round">In Ward Round / Delay</option>
              </select>
            </div>
          </div>
          <label class="flex items-center gap-2 text-xs font-bold text-slate-800 cursor-pointer">
            <input type="checkbox" id="new-doc-lock" class="w-4 h-4 accent-teal-700" />
            <span data-i18n="newDocLockLbl">Auto-enable Comfort Lock for this department</span>
          </label>
          <button type="button" onclick="createDoctorProfile()" class="w-full py-2.5 px-4 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-extrabold text-sm shadow-sm cursor-pointer hc-btn-primary">
            ✓ <span data-i18n="btnAddDoctor">Add Doctor to Live Hospital</span>
          </button>
        </div>

        <!-- Doctor Availability Toggles + Hospital Staff Duty Tracker (7 cols) -->
        <div class="lg:col-span-7 space-y-4">
          <div class="bg-white rounded-2xl border border-[#E6E0D6] p-5 shadow-sm space-y-3 hc-card">
            <h3 class="text-lg font-extrabold text-slate-900" data-i18n="docAvailabilityControlTitle">
              Doctor Room Availability Controls
            </h3>
            <div id="doctor-status-controls" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 max-h-80 overflow-y-auto pr-1"></div>
          </div>

          <div class="bg-white rounded-2xl border border-[#E6E0D6] p-5 shadow-sm space-y-3 hc-card">
            <div class="flex items-center justify-between">
              <h3 class="text-lg font-extrabold text-slate-900" data-i18n="staffDutyTitle">
                Hospital Support Staff Roster
              </h3>
              <button onclick="addStaffMember()" class="px-3 py-1.5 rounded-lg bg-sky-100 hover:bg-sky-200 text-sky-900 text-xs font-extrabold cursor-pointer">
                + <span data-i18n="btnAddStaff">Add Staff Duty</span>
              </button>
            </div>
            <div id="staff-roster-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- TAMIL NADU EMERGENCY & SUPPORT HELPLINES FOOTER -->
  <footer class="bg-white border-t border-[#E6E0D6] mt-10 no-print hc-card">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 py-6 space-y-4">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
        <h3 class="text-base sm:text-lg font-extrabold text-slate-900" data-i18n="footerHelplineHeading">
          Tamil Nadu 24×7 Toll-Free Health & Citizen Helplines (Tap to Call)
        </h3>
        <span class="text-xs font-semibold text-slate-500" data-i18n="footerLocation">
          Anna Salai, Chennai – 600002 • Government of Tamil Nadu Outpatient Portal
        </span>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
        <a href="tel:104" class="p-3.5 rounded-2xl bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 flex items-center gap-3 transition">
          <span class="text-2xl">📞</span>
          <div>
            <div class="text-lg font-extrabold text-emerald-950">104</div>
            <div class="text-xs font-bold text-emerald-800" data-i18n="hl104Full">Health Helpline (Medical Advice)</div>
          </div>
        </a>

        <a href="tel:108" class="p-3.5 rounded-2xl bg-rose-50 hover:bg-rose-100 border border-rose-200 flex items-center gap-3 transition">
          <span class="text-2xl">🚑</span>
          <div>
            <div class="text-lg font-extrabold text-rose-950">108</div>
            <div class="text-xs font-bold text-rose-800" data-i18n="hl108Full">Emergency Ambulance</div>
          </div>
        </a>

        <a href="tel:1253" class="p-3.5 rounded-2xl bg-amber-50 hover:bg-amber-100 border border-amber-200 flex items-center gap-3 transition">
          <span class="text-2xl">👴</span>
          <div>
            <div class="text-lg font-extrabold text-amber-950">1253</div>
            <div class="text-xs font-bold text-amber-800" data-i18n="hl1253Full">Senior Citizen Helpline</div>
          </div>
        </a>

        <a href="tel:1098" class="p-3.5 rounded-2xl bg-sky-50 hover:bg-sky-100 border border-sky-200 flex items-center gap-3 transition">
          <span class="text-2xl">🧒</span>
          <div>
            <div class="text-lg font-extrabold text-sky-950">1098</div>
            <div class="text-xs font-bold text-sky-800" data-i18n="hl1098Full">Childline (Children Support)</div>
          </div>
        </a>
      </div>
    </div>
  </footer>

  <!-- =========================================================
       MODAL 1: THERMAL KIOSK SLIP + SCANNABLE QR CODE
       ========================================================= -->
  <div id="slip-modal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl border-2 border-slate-200 space-y-4 max-h-[92vh] overflow-y-auto">
      <div id="printable-slip-area" class="space-y-4">
        <div class="text-center border-b-2 border-dashed border-slate-300 pb-3">
          <div class="text-xs font-extrabold uppercase tracking-wider text-teal-800">
            Tamil Nadu Multispecialty Outpatient Hospital
          </div>
          <div class="text-[11px] text-slate-600">Anna Salai, Chennai – 600002, Tamil Nadu</div>
          <div id="slip-timestamp" class="text-[11px] font-mono text-slate-500 mt-1"></div>
        </div>

        <div id="slip-body-content" class="space-y-3"></div>

        <!-- Crisp High-Contrast QR Code Box -->
        <div class="flex flex-col items-center justify-center pt-2 border-t-2 border-dashed border-slate-300">
          <div id="slip-qr-box" class="qr-wrapper"></div>
          <div class="text-xs font-extrabold text-slate-800 mt-2">Scan for Live Token Status</div>
          <div id="slip-qr-payload-text" class="text-[11px] font-mono text-slate-500 text-center break-all mt-0.5"></div>
        </div>
      </div>

      <div class="grid grid-cols-2 gap-2 pt-2 no-print">
        <button onclick="window.print()" class="py-2.5 px-3 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-extrabold text-sm cursor-pointer">
          🖨️ Print Token Slip
        </button>
        <button onclick="copyTokenPass()" class="py-2.5 px-3 rounded-xl bg-sky-700 hover:bg-sky-800 text-white font-extrabold text-sm cursor-pointer">
          📋 Copy Queue Pass
        </button>
        <button onclick="previewScannedQrToken()" class="col-span-2 py-2 px-3 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-950 font-bold text-xs cursor-pointer">
          🔍 Test / Preview Scanned QR Data
        </button>
        <button onclick="closeModal('slip-modal')" class="col-span-2 py-2.5 px-3 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-900 font-bold text-sm cursor-pointer">
          Close
        </button>
      </div>
    </div>
  </div>

  <!-- =========================================================
       MODAL 2: PHONE-TO-WEBSITE TOKEN CHECK-IN SIMULATOR
       ========================================================= -->
  <div id="phone-checkin-modal" class="fixed inset-0 bg-slate-900/60 z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl border-2 border-sky-200 space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <h3 class="text-lg font-extrabold text-slate-900">📱 Phone Check-In / Live Token Entry</h3>
        <button onclick="closeModal('phone-checkin-modal')" class="text-slate-500 hover:text-slate-900 font-bold text-lg cursor-pointer">✕</button>
      </div>
      <p class="text-xs text-slate-600">
        Submit a token directly from a mobile check-in session. It syncs immediately across all hospital terminals with your Server User ID.
      </p>
      <div class="space-y-3">
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Server User ID</label>
          <select id="phone-modal-userid" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-mono font-bold">
            <option value="USR-PHONE-01">USR-PHONE-01 (Mobile Check-In 1)</option>
            <option value="USR-PHONE-02">USR-PHONE-02 (Mobile Check-In 2)</option>
            <option value="USR-KIOSK-01">USR-KIOSK-01 (Entrance Tablet)</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Patient Name *</label>
          <input type="text" id="phone-modal-name" placeholder="e.g., Kamakshi Paati" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Health Problem *</label>
          <input type="text" id="phone-modal-problem" placeholder="e.g., Joint stiffness & fever" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Select Doctor & Room</label>
          <select id="phone-modal-doctor" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold"></select>
        </div>
      </div>
      <button onclick="submitPhoneCheckInToken()" class="w-full py-3 rounded-xl bg-sky-700 hover:bg-sky-800 text-white font-extrabold text-sm cursor-pointer">
        🚀 Submit Phone Token & Sync Terminals
      </button>
    </div>
  </div>

  <!-- =========================================================
       MODAL 3: MULTI-COMPUTER SERVER & USER ID LOG
       ========================================================= -->
  <div id="server-modal" class="fixed inset-0 bg-slate-900/60 z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-2xl w-full p-6 shadow-2xl border-2 border-slate-200 space-y-4 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <div>
          <h3 class="text-lg font-extrabold text-slate-900">🖥️ Hospital Central Server & Connected Terminals</h3>
          <p class="text-xs text-slate-600">Real-time BroadcastChannel + localStorage sync across browser tabs & computers</p>
        </div>
        <button onclick="closeModal('server-modal')" class="text-slate-500 hover:text-slate-900 font-bold text-lg cursor-pointer">✕</button>
      </div>

      <div class="flex items-center justify-between bg-emerald-50 border border-emerald-200 p-3 rounded-xl">
        <span class="text-sm font-extrabold text-emerald-950">
          Connected Terminals: <span id="modal-terminal-count">6</span> PCs / Kiosks Online
        </span>
        <button onclick="connectAnotherTerminal()" class="px-3 py-1.5 rounded-lg bg-teal-700 hover:bg-teal-800 text-white text-xs font-extrabold cursor-pointer">
          + Connect Another Terminal
        </button>
      </div>

      <div id="terminals-list" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>

      <div class="pt-2 border-t border-slate-200">
        <h4 class="text-sm font-extrabold text-slate-900 mb-2">Live Server Session & User ID Activity Log</h4>
        <div id="server-activity-log" class="space-y-1.5 max-h-48 overflow-y-auto text-xs font-mono bg-slate-50 p-3 rounded-xl border border-slate-200"></div>
      </div>
    </div>
  </div>

  <script>
    /* =====================================================================
       1. INITIAL DATA: DOCTORS, PATIENTS, PHARMACY, TERMINALS & TRANSLATIONS
       ===================================================================== */
    const INITIAL_DOCTORS = [
      { id: 'D101', room: 'Room 101', name: 'Dr. Ramesh', dept: 'General Medicine & Geriatrics', deptTa: 'பொது மருத்துவம் & முதியோர் நலம்', keywords: ['fever', 'bp', 'cold', 'general', 'weakness', 'elderly'], status: 'Available', defaultLock: true, avgMin: 8 },
      { id: 'D102', room: 'Room 102', name: 'Dr. Kavitha', dept: 'Pediatrics (School Kids)', deptTa: 'குழந்தைகள் நலம்', keywords: ['child', 'kid', 'school', 'throat', 'cough'], status: 'Available', defaultLock: false, avgMin: 7 },
      { id: 'D103', room: 'Room 103', name: 'Dr. Senthil', dept: 'Orthopedics (Bone & Joint)', deptTa: 'எலும்பியல் மருத்துவம்', keywords: ['knee', 'bone', 'joint', 'fracture', 'sprain', 'back', 'ortho'], status: 'Available', defaultLock: true, avgMin: 10 },
      { id: 'D104', room: 'Room 104', name: 'Dr. Meera', dept: 'Ophthalmology (Eye Care)', deptTa: 'கண் மருத்துவம்', keywords: ['eye', 'vision', 'cataract', 'blur'], status: 'Available', defaultLock: true, avgMin: 8 },
      { id: 'D105', room: 'Room 105', name: 'Dr. Arun', dept: 'ENT (Ear, Nose & Throat)', deptTa: 'காது மூக்கு தொண்டை', keywords: ['ear', 'nose', 'throat', 'sinus'], status: 'Available', defaultLock: false, avgMin: 7 },
      { id: 'D106', room: 'Room 106', name: 'Dr. Priya', dept: 'Dermatology (Skin & Hair)', deptTa: 'தோல் மருத்துவம்', keywords: ['skin', 'rash', 'itch', 'allergy', 'hair'], status: 'Available', defaultLock: false, avgMin: 6 },
      { id: 'D107', room: 'Room 107', name: 'Dr. Karthikeyan', dept: 'Cardiology (Heart)', deptTa: 'இதயவியல்', keywords: ['heart', 'chest', 'bp', 'palpitation'], status: 'Short Break', defaultLock: true, avgMin: 12 },
      { id: 'D108', room: 'Room 108', name: 'Dr. Divya', dept: 'Neurology (Brain & Nerves)', deptTa: 'நரம்பியல்', keywords: ['nerve', 'migraine', 'headache', 'dizziness'], status: 'Available', defaultLock: true, avgMin: 11 },
      { id: 'D109', room: 'Room 109', name: 'Dr. Sundaram', dept: 'Diabetology & Endocrinology', deptTa: 'நீரிழிவு & நாளமில்லா சுரப்பி', keywords: ['sugar', 'diabetes', 'thyroid', 'fatigue'], status: 'Available', defaultLock: true, avgMin: 9 },
      { id: 'D110', room: 'Room 110', name: 'Dr. Lakshmi', dept: 'Obstetrics & Gynecology', deptTa: 'மகப்பேறு & மகளிர் நலம்', keywords: ['women', 'pregnancy', 'gynec'], status: 'Available', defaultLock: false, avgMin: 10 },
      { id: 'D111', room: 'Room 111', name: 'Dr. Vignesh', dept: 'Gastroenterology', deptTa: 'இரைப்பை & குடல் மருத்துவம்', keywords: ['stomach', 'digestion', 'gas', 'ulcer'], status: 'Available', defaultLock: false, avgMin: 8 },
      { id: 'D112', room: 'Room 112', name: 'Dr. Anitha', dept: 'Pulmonology (Lung & Asthma)', deptTa: 'நுரையீரல் மருத்துவம்', keywords: ['asthma', 'lung', 'breathing', 'wheezing'], status: 'In Round', defaultLock: false, avgMin: 10 },
      { id: 'D113', room: 'Room 113', name: 'Dr. Mohan', dept: 'Nephrology & Urology', deptTa: 'சிறுநீரகவியல்', keywords: ['kidney', 'urine', 'stone'], status: 'Available', defaultLock: false, avgMin: 9 },
      { id: 'D114', room: 'Room 114', name: 'Dr. Revathi', dept: 'Dental & Oral Care', deptTa: 'பல் மருத்துவம்', keywords: ['tooth', 'dental', 'gum', 'jaw'], status: 'Available', defaultLock: false, avgMin: 8 },
      { id: 'D115', room: 'Room 115', name: 'Dr. Bala', dept: 'General Surgery & Oncology', deptTa: 'பொது அறுவை சிகிச்சை', keywords: ['surgery', 'lump', 'oncology'], status: 'Available', defaultLock: false, avgMin: 12 },
      { id: 'D116', room: 'Room 116', name: 'Dr. Shalini', dept: 'Psychiatry & Mental Wellness', deptTa: 'மனநல மருத்துவம்', keywords: ['stress', 'sleep', 'anxiety', 'mental'], status: 'Available', defaultLock: false, avgMin: 15 },
      { id: 'D117', room: 'Room 117', name: 'Dr. Prakash', dept: 'Physiotherapy & Rehab', deptTa: 'இயன்முறை மருத்துவம்', keywords: ['physio', 'rehab', 'stiff', 'exercise'], status: 'Available', defaultLock: true, avgMin: 12 }
    ];

    const INITIAL_TOKENS = [
      { id: 'T01', name: 'Meenakshi Patti', category: 'Older Adult', problem: 'Severe knee & joint pain', doctorId: 'D103', comfortLock: true, urgent: false, status: 'Up Next', waitMins: 0, stars: 3, createdBy: 'USR-KIOSK-02', handledBy: 'USR-DR-103', phone: '', caregiverName: '', caregiverPhone: '', pharmToken: 'PH-01', pharmStatus: 'Ready for Pickup • Patient En Route' },
      { id: 'T02', name: 'Karthik', category: 'School Kid', problem: 'Fever & throat infection', doctorId: 'D102', comfortLock: false, urgent: false, status: 'Waiting', waitMins: 8, stars: 4, createdBy: 'USR-PHONE-01', handledBy: 'USR-PHONE-01', phone: '', caregiverName: '', caregiverPhone: '', pharmToken: null, pharmStatus: null },
      { id: 'T03', name: 'Sundar', category: 'Older Adult', problem: 'BP & heart checkup', doctorId: 'D107', comfortLock: true, urgent: false, status: 'Waiting', waitMins: 12, stars: 2, createdBy: 'USR-KIOSK-02', handledBy: 'USR-KIOSK-02', phone: '', caregiverName: '', caregiverPhone: '', pharmToken: null, pharmStatus: null },
      { id: 'T04', name: 'Ananya', category: 'School Kid', problem: 'Wrist sprain from school sports', doctorId: 'D103', comfortLock: false, urgent: false, status: 'Waiting', waitMins: 15, stars: 5, createdBy: 'USR-PHONE-01', handledBy: 'USR-PHONE-01', phone: '', caregiverName: '', caregiverPhone: '', pharmToken: null, pharmStatus: null },
      { id: 'T05', name: 'Lakshmi Amma', category: 'Older Adult', problem: 'Blurred vision & cataract review', doctorId: 'D104', comfortLock: true, urgent: false, status: 'Waiting', waitMins: 10, stars: 3, createdBy: 'USR-KIOSK-02', handledBy: 'USR-KIOSK-02', phone: '', caregiverName: '', caregiverPhone: '', pharmToken: null, pharmStatus: null },
      { id: 'T06', name: 'Ravi', category: 'General', problem: 'Skin rash & itching', doctorId: 'D106', comfortLock: false, urgent: false, status: 'Pharmacy', waitMins: 0, stars: 1, createdBy: 'USR-KIOSK-02', handledBy: 'USR-DR-106', phone: '', caregiverName: '', caregiverPhone: '', pharmToken: 'PH-02', pharmStatus: 'Bill Received • Preparing Medicines' },
      { id: 'T07', name: 'Murugan', category: 'Older Adult', problem: 'High blood sugar & fatigue', doctorId: 'D109', comfortLock: true, urgent: false, status: 'Pharmacy', waitMins: 0, stars: 3, createdBy: 'USR-PHONE-01', handledBy: 'USR-DR-109', phone: '', caregiverName: '', caregiverPhone: '', pharmToken: 'PH-03', pharmStatus: 'Bill Received • Preparing Medicines' }
    ];

    const INITIAL_PHARMACY_BILLS = [
      {
        pharmId: 'PH-01',
        tokenId: 'T01',
        patientName: 'Meenakshi Patti',
        category: 'Older Adult',
        comfortLock: true,
        doctorName: 'Dr. Senthil (Room 103 - Ortho)',
        status: 'Ready for Pickup • Patient En Route',
        cmSchemeFree: false,
        items: [
          { name: 'Aceclofenac + Paracetamol Tabs (10)', price: 45 },
          { name: 'Calcium + Vitamin D3 Tabs (15)', price: 110 },
          { name: 'Pain Relief Gel (30g tube)', price: 85 }
        ],
        discount: 40
      },
      {
        pharmId: 'PH-02',
        tokenId: 'T06',
        patientName: 'Ravi',
        category: 'General',
        comfortLock: false,
        doctorName: 'Dr. Priya (Room 106 - Dermatology)',
        status: 'Bill Received • Preparing Medicines',
        cmSchemeFree: false,
        items: [
          { name: 'Cetirizine 10mg Tablets (10)', price: 25 },
          { name: 'Calamine Soothing Lotion (100ml)', price: 75 }
        ],
        discount: 0
      },
      {
        pharmId: 'PH-03',
        tokenId: 'T07',
        patientName: 'Murugan',
        category: 'Older Adult',
        comfortLock: true,
        doctorName: 'Dr. Sundaram (Room 109 - Diabetology)',
        status: 'Bill Received • Preparing Medicines',
        cmSchemeFree: true,
        items: [
          { name: 'Metformin 500mg SR Tabs (30)', price: 90 },
          { name: 'Vitamin B12 Neuro Tabs (15)', price: 120 }
        ],
        discount: 40
      }
    ];

    const MEDICINE_RATE_LIST = [
      { name: 'Paracetamol 500mg (10 Tabs)', price: '₹15.00', stock: 'In Stock' },
      { name: 'Aceclofenac + Paracetamol (10 Tabs)', price: '₹45.00', stock: 'In Stock' },
      { name: 'Calcium + Vitamin D3 (15 Tabs)', price: '₹110.00', stock: 'In Stock' },
      { name: 'Metformin 500mg SR (30 Tabs)', price: '₹90.00', stock: 'In Stock' },
      { name: 'Amlodipine 5mg BP Tabs (15 Tabs)', price: '₹55.00', stock: 'In Stock' },
      { name: 'Cetirizine 10mg Allergy (10 Tabs)', price: '₹25.00', stock: 'In Stock' },
      { name: 'Pain Relief Topical Gel (30g)', price: '₹85.00', stock: 'In Stock' },
      { name: 'Lubricating Eye Drops (10ml)', price: '₹65.00', stock: 'In Stock' },
      { name: 'ORS Hydration Sachet (Pack of 2)', price: '₹20.00', stock: 'In Stock' }
    ];

    const INITIAL_TERMINALS = [
      { id: 'Terminal 01', name: 'Front Desk & Registration Kiosk', ip: '192.168.1.10', userId: 'USR-KIOSK-02' },
      { id: 'Terminal 02', name: 'Room 101 – Dr. Ramesh PC', ip: '192.168.1.11', userId: 'USR-DR-101' },
      { id: 'Terminal 03', name: 'Room 102 – Dr. Kavitha PC', ip: '192.168.1.12', userId: 'USR-DR-102' },
      { id: 'Terminal 04', name: 'Room 103 – Dr. Senthil Ortho PC', ip: '192.168.1.13', userId: 'USR-DR-103' },
      { id: 'Terminal 05', name: 'Pharmacy Counter 1 & 2 PCs', ip: '192.168.1.14', userId: 'USR-PHARM-01' },
      { id: 'Terminal 06', name: 'Waiting Hall TV & Billing Desk', ip: '192.168.1.15', userId: 'USR-TV-01' }
    ];

    const INITIAL_STAFF = [
      { role: 'Front Desk & Kiosk Staff', count: 6, onDuty: true },
      { role: 'Nursing & Triage Staff', count: 10, onDuty: true },
      { role: 'Pharmacists & Billing Staff', count: 6, onDuty: true },
      { role: 'Wheelchair & Senior Attendants', count: 6, onDuty: true }
    ];

    const I18N = {
      en: {
        hospitalName: 'Tamil Nadu Multispecialty Outpatient Hospital',
        hospitalAddress: 'Government Multispecialty Outpatient Hospital, Anna Salai, Chennai – 600002, Tamil Nadu',
        opdStatus: 'OPD & Pharmacy Open',
        largeText: 'Large Text',
        highContrast: 'High Contrast',
        hl104Short: 'Health',
        hl108Short: 'Ambulance',
        hl1253Short: 'Senior Citizen',
        hl1098Short: 'Childline',
        hl104Full: 'Health Helpline (Medical Advice)',
        hl108Full: 'Emergency Ambulance',
        hl1253Full: 'Senior Citizen Helpline',
        hl1098Full: 'Childline (Children Support)',
        patientsSeen: 'Patients Seen',
        patientsWaiting: 'Patients Waiting',
        serverSyncLabel: 'Hospital Server Sync',
        terminalsConnected: 'Terminals',
        navHome: 'Home Hub',
        navBooking: 'Book Token & Departments',
        navElderly: 'Older Adults Mode',
        navKids: 'School Kids Mode',
        navWaiting: 'Waiting Hall TV & Floor Guide',
        navPharmacy: 'Pharmacy & Billing',
        navDoctors: 'Doctors, Staff & Setup',
        homeBadge: 'Accessible Outpatient Portal • Tamil Nadu',
        homeWelcomeTitle: 'Simple, Voice-Guided Hospital Queue for Everyone',
        homeWelcomeSub: 'Designed for older adults, school children, caregivers, doctors, and pharmacy staff with Tamil & English support.',
        phoneCheckInBtn: 'Phone Check-In / Submit Token',
        viewTerminalsBtn: 'Server & User ID Log',
        kpiDoctorsTitle: 'Doctors On Duty',
        availableWord: 'Available',
        onBreakRoundWord: 'On Break / Ward Round',
        kpiStaffTitle: 'Active Hospital Staff',
        allCountersActive: 'All Counters Active',
        kpiStaffSub: 'Front Desk, Nursing, Pharmacy & Attendants',
        kpiQueueTitle: 'OPD Queue Status',
        seenShort: 'Seen',
        waitingShort: 'Waiting',
        kpiQueueSub: 'Live synced across all doctor rooms',
        kpiPharmacyTitle: 'Pre-Arrival Pharmacy',
        noPaperBillTag: 'No Paper Bill Needed',
        kpiPharmacySub: 'Bills sent digitally before arrival',
        chooseInterfaceHeading: 'Choose Your Hospital Interface',
        chooseInterfaceSub: 'Tap any card below to open its dedicated, easy-to-use workspace',
        cardBookingTitle: '1. Book OPD Token & Departments',
        cardBookingDesc: 'Register new patients, pick from 17+ doctors & rooms, generate scannable QR slips, and connect 10-digit SMS alerts.',
        cardElderlyTitle: '2. Older Adults Mode (Comfort Lock)',
        cardElderlyDesc: 'Extra-large text, fixed room Comfort Lock guarantee, Tamil/English voice read-aloud, QR code pass, and pharmacy counter guidance.',
        cardKidsTitle: '3. School Kids Mode & Star Rewards',
        cardKidsDesc: 'Kid-friendly picture steps, simple icons with minimal reading, and an interactive Star Counter while waiting for the doctor.',
        cardWaitingTitle: '4. Waiting Hall TV & Floor Guide',
        cardWaitingDesc: 'Public waiting hall display showing Now Serving & Up Next tokens per room, Seen/Waiting counts, and wheelchair floor map.',
        cardPharmacyTitle: '5. Hospital Pharmacy & Digital Bills',
        cardPharmacyDesc: 'Pre-arrival prescription bills sent directly from doctors, transparent ₹ medicine prices, CM Health Scheme free toggle, and pharmacy tokens.',
        cardDoctorsTitle: '6. Doctors, Staff & Profile Setup',
        cardDoctorsDesc: 'Call Next Member live sync, route patients to Pharmacy/Lab, toggle doctor break status, create new doctor profiles, and manage staff duty.',
        readAloudBtn: 'READ ALOUD IN ENGLISH',
        comfortLockActive: 'Comfort Lock Active: Your room assignment will NOT be shuffled.',
        preSentPharmBanner: 'Digital Prescription Bill Already Sent to Pharmacy — No paper bill handover needed at counter!'
      },
      ta: {
        hospitalName: 'தமிழ்நாடு பல்நோக்கு புறநோயாளிகள் மருத்துவமனை',
        hospitalAddress: 'அரசு பல்நோக்கு புறநோயாளிகள் மருத்துவமனை, அண்ணா சாலை, சென்னை – 600002, தமிழ்நாடு',
        opdStatus: 'புறநோயாளி பிரிவு & மருந்தகம் திறந்துள்ளது',
        largeText: 'பெரிய எழுத்து',
        highContrast: 'உயர் மாறுபாடு',
        hl104Short: 'மருத்துவ உதவி',
        hl108Short: 'ஆம்புலன்ஸ்',
        hl1253Short: 'மூத்த குடிமக்கள்',
        hl1098Short: 'குழந்தைகள் உதவி',
        hl104Full: '104 — மருத்துவ உதவி எண்',
        hl108Full: '108 — அவசர ஆம்புலன்ஸ்',
        hl1253Full: '1253 — மூத்த குடிமக்கள் உதவி எண்',
        hl1098Full: '1098 — குழந்தைகள் உதவி எண்',
        patientsSeen: 'பார்த்த நோயாளிகள்',
        patientsWaiting: 'காத்திருப்போர் எண்ணிக்கை',
        serverSyncLabel: 'மருத்துவமனை சர்வர் இணைப்பு',
        terminalsConnected: 'கணினிகள்',
        navHome: 'முகப்பு',
        navBooking: 'டோக்கன் பதிவு & துறைகள்',
        navElderly: 'முதியோர் பிரிவு',
        navKids: 'பள்ளி குழந்தைகள் பிரிவு',
        navWaiting: 'காத்திருப்பு அறை டிவி & வழிகாட்டி',
        navPharmacy: 'மருந்தகம் & பில் விவரம்',
        navDoctors: 'மருத்துவர்கள் & பணியாளர் கட்டுப்பாடு',
        homeBadge: 'அனைவருக்கும் எளிய மருத்துவமனை வரிசை அமைப்பு • தமிழ்நாடு',
        homeWelcomeTitle: 'முதியோர், குழந்தைகள் மற்றும் மருத்துவர்களுக்கான எளிய வரிசை முறை',
        homeWelcomeSub: 'தமிழ் மற்றும் ஆங்கில குரல் வழிகாட்டியுடன் கூடிய எளிய மருத்துவமனை இணையதளம்.',
        phoneCheckInBtn: 'மொபைல் வழி டோக்கன் பதிவு',
        viewTerminalsBtn: 'சர்வர் & பயனர் ஐடி பதிவு',
        kpiDoctorsTitle: 'பணியில் உள்ள மருத்துவர்கள்',
        availableWord: 'தயார் நிலை',
        onBreakRoundWord: 'இடைவேளை / வார்டு சுற்று',
        kpiStaffTitle: 'மருத்துவமனை பணியாளர்கள்',
        allCountersActive: 'அனைத்து கவுண்டர்களும் செயல்பாட்டில்',
        kpiStaffSub: 'வரவேற்பு, செவிலியர், மருந்தகம் & உதவியாளர்கள்',
        kpiQueueTitle: 'புறநோயாளிகள் வரிசை நிலை',
        seenShort: 'பார்த்தவர்கள்',
        waitingShort: 'காத்திருப்போர்',
        kpiQueueSub: 'அனைத்து அறைகளிலும் நேரலையில் புதுப்பிக்கப்படுகிறது',
        kpiPharmacyTitle: 'முன்கூட்டிய டிஜிட்டல் மருந்தக பில்',
        noPaperBillTag: 'காகித பில் தேவையில்லை',
        kpiPharmacySub: 'நோயாளி வருவதற்கு முன்பே பில் அனுப்பப்படும்',
        chooseInterfaceHeading: 'உங்கள் பிரிவைத் தேர்ந்தெடுக்கவும்',
        chooseInterfaceSub: 'தனித்தனி எளிய திரையைத் திறக்க கீழே உள்ள அட்டையைத் தொடவும்',
        cardBookingTitle: '1. டோக்கன் பதிவு & மருத்துவத் துறைகள்',
        cardBookingDesc: 'புதிய நோயாளி பதிவு, 17+ மருத்துவர்கள் தேர்வு, QR குறியீடு சீட்டு மற்றும் 10-இலக்க SMS எச்சரிக்கை.',
        cardElderlyTitle: '2. முதியோர் பிரிவு (Comfort Lock பாதுகாப்பு)',
        cardElderlyDesc: 'பெரிய எழுத்துக்கள், அறை மாற்றப்படாத பாதுகாப்பு, தமிழ் குரல் வாசிப்பு மற்றும் மருந்தக வழிகாட்டி.',
        cardKidsTitle: '3. பள்ளி குழந்தைகள் பிரிவு & நட்சத்திரப் பரிசு',
        cardKidsDesc: 'படங்களுடன் கூடிய எளிய படிகள் மற்றும் காத்திருக்கும்போது நட்சத்திரங்கள் சேகரிக்கும் விளையாட்டு.',
        cardWaitingTitle: '4. காத்திருப்பு அறை டிவி & தரை வழிகாட்டி',
        cardWaitingDesc: 'ஒவ்வொரு அறையிலும் இப்போது அழைக்கப்படும் டோக்கன் எண் மற்றும் சக்கர நாற்காலி வழித்தடம்.',
        cardPharmacyTitle: '5. மருத்துவமனை மருந்தகம் & டிஜிட்டல் பில்',
        cardPharmacyDesc: 'மருத்துவர் அனுப்பிய டிஜிட்டல் மருந்து பில், ₹ விலை விவரம் மற்றும் முதலமைச்சர் காப்பீட்டுத் திட்டம்.',
        cardDoctorsTitle: '6. மருத்துவர்கள், பணியாளர்கள் & சுயவிவர அமைப்பு',
        cardDoctorsDesc: 'அடுத்த நோயாளியை அழைத்தல், மருந்தகத்திற்கு அனுப்புதல் மற்றும் புதிய மருத்துவர் சேர்த்தல்.',
        readAloudBtn: 'தமிழில் வாசிக்கவும்',
        comfortLockActive: 'Comfort Lock செயல்பாட்டில்: உங்கள் மருத்துவர் அறை மாற்றப்படாது.',
        preSentPharmBanner: 'உங்கள் மருந்து பில் முன்கூட்டியே மருந்தகத்திற்கு அனுப்பப்பட்டுவிட்டது — கவுண்டரில் காகித பில் கொடுக்கத் தேவையில்லை!'
      }
    };

    /* =====================================================================
       2. APPLICATION STATE & MULTI-TERMINAL BROADCAST SYNC
       ===================================================================== */
    const STORAGE_KEY = 'tn_hospital_queue_state_v1';
    const channel = ('BroadcastChannel' in window) ? new BroadcastChannel('tn_hospital_sync_channel') : null;

    let state = {
      lang: 'en',
      activeView: 'home',
      activeTokenId: 'T01',
      selectedCategory: 'Older Adult',
      connectedPhone: '',
      doctors: JSON.parse(JSON.stringify(INITIAL_DOCTORS)),
      tokens: JSON.parse(JSON.stringify(INITIAL_TOKENS)),
      pharmacyBills: JSON.parse(JSON.stringify(INITIAL_PHARMACY_BILLS)),
      selectedPharmId: 'PH-01',
      terminals: JSON.parse(JSON.stringify(INITIAL_TERMINALS)),
      staffRoster: JSON.parse(JSON.stringify(INITIAL_STAFF)),
      seenCount: 14,
      logs: [
        { time: '05:55 PM', userId: 'USR-KIOSK-02', msg: 'Registered Token T01 (Meenakshi Patti) for Dr. Senthil • Room 103' },
        { time: '05:58 PM', userId: 'USR-DR-103', msg: 'Pre-sent digital prescription bill PH-01 to Pharmacy Counter 1' },
        { time: '06:00 PM', userId: 'USR-PHONE-01', msg: 'Mobile check-in submitted Token T02 (Karthik) for Room 102' }
      ]
    };

    function saveAndBroadcast(actionSummary, userId = 'USR-KIOSK-02') {
      const nowStr = new Date().toLocaleTimeString('en-IN', { hour: '2-digit', minute: '2-digit' });
      if (actionSummary) {
        state.logs.unshift({ time: nowStr, userId, msg: actionSummary });
        if (state.logs.length > 25) state.logs.pop();
      }
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {}
      if (channel) {
        channel.postMessage({ type: 'SYNC_STATE', state, summary: actionSummary });
      }
      showSyncToast(`Synced across ${state.terminals.length} connected hospital terminals in 0.2s`);
      renderAll();
    }

    if (channel) {
      channel.onmessage = (ev) => {
        if (ev.data && ev.data.type === 'SYNC_STATE' && ev.data.state) {
          state = ev.data.state;
          renderAll();
          showSyncToast(`Terminal Update: ${ev.data.summary || 'Queue synced'}`);
        }
      };
    }

    window.addEventListener('storage', (e) => {
      if (e.key === STORAGE_KEY && e.newValue) {
        state = JSON.parse(e.newValue);
        renderAll();
      }
    });

    /* =====================================================================
       3. LIVE CLOCK, ACCESSIBILITY & BILINGUAL TRANSLATION
       ===================================================================== */
    function updateClock() {
      const now = new Date();
      const datePart = now.toLocaleDateString('en-US', {
        weekday: 'long', year: 'numeric', month: 'long', day: 'numeric'
      });
      const timePart = now.toLocaleTimeString('en-US', {
        hour: '2-digit', minute: '2-digit', second: '2-digit', hour12: true
      });
      const el = document.getElementById('live-clock');
      if (el) el.textContent = `${datePart} • ${timePart}`;
    }
    setInterval(updateClock, 1000);
    updateClock();

    function toggleLanguage() {
      state.lang = state.lang === 'en' ? 'ta' : 'en';
      applyTranslations();
      renderAll();
    }

    function applyTranslations() {
      const dict = I18N[state.lang] || I18N.en;
      document.querySelectorAll('[data-i18n]').forEach(el => {
        const key = el.getAttribute('data-i18n');
        if (dict[key]) el.textContent = dict[key];
      });
      const langBtn = document.getElementById('lbl-lang-btn');
      if (langBtn) {
        langBtn.textContent = state.lang === 'en' ? 'தமிழ் / English' : 'English / தமிழ்';
      }
    }

    function toggleLargeText() {
      document.documentElement.classList.toggle('large-text');
    }

    function toggleHighContrast() {
      document.body.classList.toggle('high-contrast');
    }

    /* =====================================================================
       4. VOICE READ-ALOUD & CHIME (Web Speech API en-IN / ta-IN)
       ===================================================================== */
    function playChime() {
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(587.33, ctx.currentTime);
        osc.frequency.setValueAtTime(880, ctx.currentTime + 0.18);
        gain.gain.setValueAtTime(0.15, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.55);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + 0.55);
      } catch (e) {}
    }

    function speakText(text) {
      if (!('speechSynthesis' in window)) {
        showSyncToast('🔊 ' + text);
        return;
      }
      window.speechSynthesis.cancel();
      const utter = new SpeechSynthesisUtterance(text);
      utter.lang = state.lang === 'ta' ? 'ta-IN' : 'en-IN';
      utter.rate = 0.94;
      utter.onerror = () => showSyncToast('🔊 ' + text);
      window.speechSynthesis.speak(utter);
      showSyncToast('🔊 ' + text);
    }

    function readActiveTokenAloud() {
      const t = getTokenById(state.activeTokenId);
      const doc = getDoctorById(t.doctorId);
      const waitingTotal = getWaitingCount();
      if (state.lang === 'ta') {
        const msg = `டோக்கன் எண் ${t.id}. நோயாளி ${t.name}. பிரச்சனை ${t.problem}. மருத்துவர் ${doc.name}, ${doc.room}. நிலை ${t.status}. மருத்துவமனையில் பார்த்த நோயாளிகள் ${state.seenCount}, காத்திருப்போர் ${waitingTotal}.`;
        speakText(msg);
      } else {
        const msg = `Token ${t.id}, ${t.name}. Problem: ${t.problem}. Assigned to ${doc.name} in ${doc.room}. Status: ${t.status}. Hospital totals: ${state.seenCount} patients seen, ${waitingTotal} waiting.`;
        speakText(msg);
      }
    }

    /* =====================================================================
       5. NAVIGATION & HELPERS
       ===================================================================== */
    function switchView(viewName) {
      state.activeView = viewName;
      ['home', 'booking', 'elderly', 'kids', 'waiting', 'pharmacy', 'doctors'].forEach(v => {
        const sec = document.getElementById('view-' + v);
        const btn = document.getElementById('nav-' + v);
        if (sec) sec.classList.toggle('hidden', v !== viewName);
        if (btn) {
          if (v === viewName) {
            btn.className = 'nav-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition cursor-pointer bg-teal-700 text-white shadow-xs';
          } else {
            btn.className = 'nav-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition cursor-pointer bg-slate-100 text-slate-700 hover:bg-slate-200';
          }
        }
      });
      renderAll();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function getDoctorById(docId) {
      return state.doctors.find(d => d.id === docId) || state.doctors[0];
    }

    function getTokenById(tokId) {
      return state.tokens.find(t => t.id === tokId) || state.tokens[0];
    }

    function getWaitingCount() {
      return state.tokens.filter(t => t.status === 'Waiting' || t.status === 'Up Next' || t.status === 'In Room').length;
    }

    function selectActiveToken(tokId) {
      state.activeTokenId = tokId;
      renderAll();
    }

    function showSyncToast(message) {
      const area = document.getElementById('global-toast-area');
      if (!area) return;
      const div = document.createElement('div');
      div.className = 'bg-teal-900 text-white text-xs sm:text-sm font-bold px-4 py-2.5 rounded-xl shadow-md flex items-center justify-between gap-2 transition';
      div.innerHTML = `<span>⚡ ${message}</span><button onclick="this.parentElement.remove()" class="text-teal-200 hover:text-white cursor-pointer">✕</button>`;
      area.innerHTML = '';
      area.appendChild(div);
      setTimeout(() => { if (div.parentElement) div.remove(); }, 4500);
    }

    /* =====================================================================
       6. STRICT 10-DIGIT PHONE CONNECTION & 1-SECOND IN-APP SMS ALERT
       ===================================================================== */
    function handlePhoneInput(inputEl) {
      inputEl.value = inputEl.value.replace(/\D/g, '').slice(0, 10);
      const badge = document.getElementById('phone-connected-badge');
      const msg = document.getElementById('phone-validation-msg');
      if (inputEl.value.length < 10) {
        state.connectedPhone = '';
        badge.classList.add('hidden');
        msg.textContent = state.lang === 'ta'
          ? 'சரியான 10-இலக்க மொபைல் எண்ணை உள்ளிட்டு இணைக்கும் வரை SMS அனுப்பப்படாது.'
          : 'SMS alerts remain locked until a valid 10-digit mobile number is entered and connected.';
        msg.className = 'text-xs font-semibold text-slate-600';
      }
    }

    function connectAndVerifyPhone() {
      const phoneInput = document.getElementById('reg-phone');
      const val = (phoneInput.value || '').replace(/\D/g, '');
      const badge = document.getElementById('phone-connected-badge');
      const msg = document.getElementById('phone-validation-msg');

      if (val.length !== 10) {
        state.connectedPhone = '';
        badge.classList.add('hidden');
        msg.textContent = '⚠️ Please enter a valid 10-digit mobile number before connecting SMS alerts.';
        msg.className = 'text-xs font-extrabold text-rose-700';
        phoneInput.focus();
        return false;
      }

      state.connectedPhone = val;
      const formatted = `+91 ${val.slice(0, 5)} ${val.slice(5)}`;
      badge.textContent = `✓ Phone Connected: ${formatted}`;
      badge.classList.remove('hidden');
      msg.innerHTML = `✅ Mobile <strong>${formatted}</strong> linked. <button type="button" onclick="triggerTestSmsAlert()" class="underline text-sky-800 font-extrabold ml-1 cursor-pointer">Send Test Alert</button>`;
      msg.className = 'text-xs font-bold text-emerald-800';
      return true;
    }

    function toggleCaregiverFields() {
      const checked = document.getElementById('reg-caregiver-toggle').checked;
      const box = document.getElementById('caregiver-fields');
      box.classList.toggle('hidden', !checked);
      box.classList.toggle('grid', checked);
    }

    function triggerTestSmsAlert() {
      const t = getTokenById(state.activeTokenId);
      dispatchSmsAlertCard(t, state.connectedPhone);
    }

    function triggerManualSmsForActiveToken() {
      const t = getTokenById(state.activeTokenId);
      if (t.phone && t.phone.length === 10) {
        dispatchSmsAlertCard(t, t.phone);
      } else if (state.connectedPhone && state.connectedPhone.length === 10) {
        dispatchSmsAlertCard(t, state.connectedPhone);
      } else {
        switchView('booking');
        const msg = document.getElementById('phone-validation-msg');
        msg.textContent = '⚠️ Enter and connect a valid 10-digit mobile number first to receive SMS alerts.';
        msg.className = 'text-xs font-extrabold text-rose-700';
        document.getElementById('reg-phone').focus();
      }
    }

    function dispatchSmsAlertCard(token, phoneDigits) {
      if (!phoneDigits || phoneDigits.length !== 10) return;
      const doc = getDoctorById(token.doctorId);
      const container = document.getElementById('sms-alert-container');
      container.classList.remove('hidden');

      // 1-second realistic sending transition
      container.innerHTML = `
        <div class="bg-sky-50 border-2 border-sky-300 rounded-2xl p-4 flex items-center gap-3 shadow-sm">
          <span class="text-2xl animate-spin">⏳</span>
          <div class="text-sm font-extrabold text-sky-950">Sending instant SMS alert to +91 ${phoneDigits.slice(0,5)} ${phoneDigits.slice(5)} in 1s...</div>
        </div>
      `;

      setTimeout(() => {
        const formattedPhone = `+91 ${phoneDigits.slice(0, 5)} ${phoneDigits.slice(5)}`;
        const lockText = token.comfortLock ? 'Comfort Lock: ACTIVE (Fixed Room)' : 'Comfort Lock: Standard';
        const pharmNote = token.pharmToken
          ? `Pre-Sent Pharmacy Bill (${token.pharmToken}) — No paper bill handover needed.`
          : 'Digital prescription will be sent directly to Pharmacy upon consultation.';

        let caregiverHtml = '';
        if (token.caregiverPhone && token.caregiverPhone.length === 10) {
          caregiverHtml = `
            <div class="mt-2 pt-2 border-t border-emerald-200 text-xs text-emerald-950">
              <strong>👪 Companion SMS Also Sent to ${token.caregiverName || 'Caregiver'} (+91 ${token.caregiverPhone.slice(0,5)} ${token.caregiverPhone.slice(5)}):</strong> Live turn & room updates mirrored.
            </div>
          `;
        }

        container.innerHTML = `
          <div class="bg-white border-2 border-emerald-500 rounded-2xl p-4 sm:p-5 shadow-md space-y-2">
            <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-2">
              <div class="flex items-center gap-2">
                <span class="px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-900 text-xs font-extrabold">✓ SMS Sent!</span>
                <span class="text-xs font-bold text-slate-700">To: ${formattedPhone}</span>
                <span class="text-[11px] font-mono bg-slate-100 px-2 py-0.5 rounded text-slate-700">ID: ${token.createdBy}</span>
              </div>
              <button onclick="document.getElementById('sms-alert-container').classList.add('hidden')" class="text-xs font-bold text-slate-500 hover:text-slate-900 cursor-pointer">✕ Dismiss</button>
            </div>
            <div class="text-xs sm:text-sm text-slate-800 leading-relaxed bg-[#FAF8F5] p-3 rounded-xl border border-[#E6E0D6]">
              <div class="font-extrabold text-teal-900">🏥 Tamil Nadu Multispecialty Outpatient Hospital — Anna Salai, Chennai</div>
              <div class="mt-1">
                <strong>Token ${token.id}</strong> • Patient: <strong>${token.name}</strong> (${token.problem})<br/>
                Doctor & Room: <strong>${doc.name} — ${doc.dept} (${doc.room})</strong><br/>
                Status: <strong>${token.status}</strong> (Est. Wait: ${token.waitMins} mins) • ${lockText}<br/>
                💊 ${pharmNote}
              </div>
              ${caregiverHtml}
            </div>
            <div class="text-[11px] text-slate-500 font-medium">
              ℹ️ In-App SMS Preview (Browser prototype — connect a backend SMS API/gateway such as MSG91 or Twilio for real carrier SMS)
            </div>
          </div>
        `;
      }, 950);
    }

    /* =====================================================================
       7. TOKEN BOOKING, SMART AUTO-SUGGEST & SCANNABLE QR CODE SLIP
       ===================================================================== */
    function selectCategory(cat) {
      state.selectedCategory = cat;
      ['Older Adult', 'School Kid', 'General'].forEach(c => {
        const id = c === 'Older Adult' ? 'cat-elderly' : c === 'School Kid' ? 'cat-kid' : 'cat-general';
        const btn = document.getElementById(id);
        if (!btn) return;
        if (c === cat) {
          btn.className = 'cat-btn py-2.5 px-2 rounded-xl border-2 border-teal-600 bg-teal-50 text-teal-900 font-bold text-xs sm:text-sm cursor-pointer';
        } else {
          btn.className = 'cat-btn py-2.5 px-2 rounded-xl border-2 border-slate-200 bg-white text-slate-700 font-bold text-xs sm:text-sm cursor-pointer';
        }
      });

      const lockCheck = document.getElementById('reg-comfort-lock');
      if (cat === 'Older Adult') {
        lockCheck.checked = true;
      } else if (cat === 'School Kid') {
        lockCheck.checked = false;
        document.getElementById('reg-doctor-select').value = 'D102';
      }
    }

    function handleProblemAutoSuggest() {
      const txt = (document.getElementById('reg-problem').value || '').toLowerCase();
      const hint = document.getElementById('auto-suggest-hint');
      if (!txt.trim()) {
        hint.classList.add('hidden');
        return;
      }
      const match = state.doctors.find(d => d.keywords.some(k => txt.includes(k)));
      if (match) {
        document.getElementById('reg-doctor-select').value = match.id;
        if (match.defaultLock) document.getElementById('reg-comfort-lock').checked = true;
        hint.textContent = `✨ Suggested Specialist: ${match.name} — ${match.dept} (${match.room})`;
        hint.classList.remove('hidden');
      } else {
        hint.classList.add('hidden');
      }
    }

    function selectDeptForBooking(docId) {
      const doc = getDoctorById(docId);
      document.getElementById('reg-doctor-select').value = doc.id;
      if (doc.defaultLock) document.getElementById('reg-comfort-lock').checked = true;
      showSyncToast(`Selected ${doc.name} (${doc.dept} • ${doc.room})`);
    }

    function submitNewToken(deliveryMode) {
      const name = (document.getElementById('reg-name').value || '').trim();
      const problem = (document.getElementById('reg-problem').value || '').trim();
      const doctorId = document.getElementById('reg-doctor-select').value;
      const comfortLock = document.getElementById('reg-comfort-lock').checked;
      const urgent = document.getElementById('reg-urgent').checked;
      const phoneRaw = (document.getElementById('reg-phone').value || '').replace(/\D/g, '');
      const cgEnabled = document.getElementById('reg-caregiver-toggle').checked;
      const cgName = (document.getElementById('reg-caregiver-name').value || '').trim();
      const cgPhone = (document.getElementById('reg-caregiver-phone').value || '').replace(/\D/g, '');

      if (!name || !problem) {
        alert('Please enter both Patient Name and Health Problem.');
        return;
      }

      // Strict 10-digit phone check if user clicked Send Online SMS Alert
      if (deliveryMode === 'sms' && phoneRaw.length !== 10) {
        const msg = document.getElementById('phone-validation-msg');
        msg.textContent = '⚠️ SMS Blocked: Please enter a valid 10-digit mobile number first.';
        msg.className = 'text-xs font-extrabold text-rose-700';
        document.getElementById('reg-phone').focus();
        return;
      }

      if (phoneRaw.length === 10) {
        connectAndVerifyPhone();
      }

      const nextNum = state.tokens.length + 1;
      const newId = 'T' + String(nextNum).padStart(2, '0');
      const doc = getDoctorById(doctorId);
      const roomQueueLen = state.tokens.filter(t => t.doctorId === doctorId && (t.status === 'Waiting' || t.status === 'Up Next')).length;
      const waitMins = urgent ? 3 : (roomQueueLen + 1) * doc.avgMin;

      const newToken = {
        id: newId,
        name,
        category: state.selectedCategory,
        problem,
        doctorId,
        comfortLock,
        urgent,
        status: urgent ? 'Up Next' : 'Waiting',
        waitMins,
        stars: 2,
        createdBy: 'USR-KIOSK-02',
        handledBy: 'USR-KIOSK-02',
        phone: phoneRaw.length === 10 ? phoneRaw : '',
        caregiverName: cgEnabled ? cgName : '',
        caregiverPhone: (cgEnabled && cgPhone.length === 10) ? cgPhone : '',
        pharmToken: null,
        pharmStatus: null
      };

      if (urgent) {
        // Place near front while keeping Comfort-Locked elderly patients fixed
        const firstNonLockedIdx = state.tokens.findIndex(t => !t.comfortLock && t.status === 'Waiting');
        if (firstNonLockedIdx === -1) state.tokens.unshift(newToken);
        else state.tokens.splice(firstNonLockedIdx, 0, newToken);
      } else {
        state.tokens.push(newToken);
      }

      state.activeTokenId = newId;
      document.getElementById('reg-name').value = '';
      document.getElementById('reg-problem').value = '';
      document.getElementById('reg-urgent').checked = false;

      saveAndBroadcast(`Booked Token ${newId} (${name}) for ${doc.name} • ${doc.room}`, 'USR-KIOSK-02');

      if (deliveryMode === 'slip') {
        openSlipModal(newId);
      }
      if (phoneRaw.length === 10) {
        dispatchSmsAlertCard(newToken, phoneRaw);
      }
    }

    function openSlipModal(tokenId) {
      const t = getTokenById(tokenId);
      const doc = getDoctorById(t.doctorId);
      const nowStr = new Date().toLocaleString('en-IN');
      document.getElementById('slip-timestamp').textContent = nowStr;

      const qrPayload = `TNMH|${t.id}|${t.name}|${doc.room}|${doc.name}|Lock:${t.comfortLock ? 'ON' : 'OFF'}`;
      document.getElementById('slip-qr-payload-text').textContent = qrPayload;

      document.getElementById('slip-body-content').innerHTML = `
        <div class="flex items-center justify-between bg-teal-50 border border-teal-200 p-3.5 rounded-2xl">
          <div>
            <div class="text-xs font-bold text-teal-800 uppercase">Token Number</div>
            <div class="text-4xl font-extrabold text-teal-950 tracking-tight">${t.id}</div>
          </div>
          <div class="text-right">
            <span class="inline-block px-2.5 py-1 rounded-full text-xs font-extrabold ${t.comfortLock ? 'bg-amber-100 text-amber-950 border border-amber-300' : 'bg-slate-200 text-slate-800'}">
              ${t.comfortLock ? '🔒 Comfort Lock ON' : 'Standard Queue'}
            </span>
            <div class="text-[11px] font-mono text-slate-600 mt-1">By: ${t.createdBy}</div>
          </div>
        </div>
        <div class="space-y-1.5 text-sm">
          <div class="flex justify-between"><span class="text-slate-500 font-semibold">Patient:</span><strong class="text-slate-900">${t.name} (${t.category})</strong></div>
          <div class="flex justify-between"><span class="text-slate-500 font-semibold">Problem:</span><strong class="text-slate-900">${t.problem}</strong></div>
          <div class="flex justify-between"><span class="text-slate-500 font-semibold">Doctor:</span><strong class="text-slate-900">${doc.name}</strong></div>
          <div class="flex justify-between"><span class="text-slate-500 font-semibold">Department:</span><strong class="text-slate-900">${doc.dept}</strong></div>
          <div class="flex justify-between"><span class="text-slate-500 font-semibold">Room Number:</span><strong class="text-teal-800 text-base">${doc.room}</strong></div>
          <div class="flex justify-between"><span class="text-slate-500 font-semibold">Status / Wait:</span><strong class="text-slate-900">${t.status} (${t.waitMins} mins)</strong></div>
        </div>
        <div class="p-2.5 rounded-xl bg-purple-50 border border-purple-200 text-xs font-bold text-purple-900">
          💊 Digital Prescription Note: Your prescription bill is pushed directly to Pharmacy — no paper bill handover needed.
        </div>
      `;

      // Render genuine standards-compliant QR code
      const qrBox = document.getElementById('slip-qr-box');
      qrBox.innerHTML = '';
      if (typeof QRCode !== 'undefined') {
        new QRCode(qrBox, {
          text: qrPayload,
          width: 156,
          height: 156,
          colorDark: '#000000',
          colorLight: '#FFFFFF',
          correctLevel: QRCode.CorrectLevel.H
        });
      }

      const modal = document.getElementById('slip-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function previewScannedQrToken() {
      const t = getTokenById(state.activeTokenId);
      closeModal('slip-modal');
      switchView(t.category === 'School Kid' ? 'kids' : 'elderly');
      showSyncToast(`QR Scanned! Opened live card for ${t.id} — ${t.name}`);
    }

    function copyTokenPass() {
      const t = getTokenById(state.activeTokenId);
      const doc = getDoctorById(t.doctorId);
      const text = `Tamil Nadu Multispecialty Outpatient Hospital (Anna Salai, Chennai)\nToken: ${t.id} | Patient: ${t.name}\nProblem: ${t.problem}\nDoctor: ${doc.name} (${doc.dept}) — ${doc.room}\nComfort Lock: ${t.comfortLock ? 'ACTIVE' : 'Standard'} | Status: ${t.status}\nNote: Prescription bill is sent digitally to Pharmacy (no paper handover needed).`;
      navigator.clipboard?.writeText(text);
      showSyncToast('Queue pass copied to clipboard!');
    }

    function closeModal(id) {
      const m = document.getElementById(id);
      if (m) {
        m.classList.add('hidden');
        m.classList.remove('flex');
      }
    }

    /* =====================================================================
       8. PHONE CHECK-IN & SERVER TERMINALS MODALS
       ===================================================================== */
    function openPhoneCheckInModal() {
      const sel = document.getElementById('phone-modal-doctor');
      sel.innerHTML = state.doctors.map(d => `<option value="${d.id}">${d.room}: ${d.name} — ${d.dept}</option>`).join('');
      const m = document.getElementById('phone-checkin-modal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    }

    function submitPhoneCheckInToken() {
      const userId = document.getElementById('phone-modal-userid').value;
      const name = (document.getElementById('phone-modal-name').value || '').trim();
      const problem = (document.getElementById('phone-modal-problem').value || '').trim();
      const doctorId = document.getElementById('phone-modal-doctor').value;
      if (!name || !problem) {
        alert('Please enter Patient Name and Health Problem.');
        return;
      }
      const nextNum = state.tokens.length + 1;
      const newId = 'T' + String(nextNum).padStart(2, '0');
      const doc = getDoctorById(doctorId);

      state.tokens.push({
        id: newId,
        name,
        category: doc.defaultLock ? 'Older Adult' : 'General',
        problem,
        doctorId,
        comfortLock: doc.defaultLock,
        urgent: false,
        status: 'Waiting',
        waitMins: doc.avgMin,
        stars: 2,
        createdBy: userId,
        handledBy: userId,
        phone: '',
        caregiverName: '',
        caregiverPhone: '',
        pharmToken: null,
        pharmStatus: null
      });

      state.activeTokenId = newId;
      document.getElementById('phone-modal-name').value = '';
      document.getElementById('phone-modal-problem').value = '';
      closeModal('phone-checkin-modal');
      saveAndBroadcast(`Submitted via Phone • ID: ${userId} → Token ${newId} (${name}) for ${doc.room}`, userId);
    }

    function openServerModal() {
      renderServerModal();
      const m = document.getElementById('server-modal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    }

    function connectAnotherTerminal() {
      const nextIdx = state.terminals.length + 1;
      const numStr = String(nextIdx).padStart(2, '0');
      state.terminals.push({
        id: `Terminal ${numStr}`,
        name: `OPD Nursing & Triage Station #${nextIdx}`,
        ip: `192.168.1.${9 + nextIdx}`,
        userId: `USR-TERM-${numStr}`
      });
      saveAndBroadcast(`Connected Terminal ${numStr} (192.168.1.${9 + nextIdx}) to Central Server`, `USR-TERM-${numStr}`);
      renderServerModal();
    }

    /* =====================================================================
       9. DOCTOR QUEUE ACTIONS, CALL NEXT, REBALANCE & PRE-ARRIVAL PHARMACY
       ===================================================================== */
    function callNextForRoom(doctorId) {
      const doc = getDoctorById(doctorId);
      const docUserId = `USR-DR-${doc.room.replace(/\D/g, '') || '101'}`;

      // Complete current In Room / Up Next patient for this doctor
      const current = state.tokens.find(t => t.doctorId === doctorId && (t.status === 'In Room' || t.status === 'Up Next'));
      if (current) {
        current.status = 'Completed';
        current.handledBy = docUserId;
        state.seenCount += 1;
      }

      // Promote next waiting patient for this doctor
      const nextPat = state.tokens.find(t => t.doctorId === doctorId && t.status === 'Waiting');
      if (nextPat) {
        nextPat.status = 'Up Next';
        nextPat.waitMins = 0;
        nextPat.handledBy = docUserId;
        state.activeTokenId = nextPat.id;

        playChime();
        const announce = state.lang === 'ta'
          ? `டோக்கன் ${nextPat.id}, ${nextPat.name}, தயவுசெய்து ${doc.room} அறைக்குச் செல்லவும்.`
          : `Token ${nextPat.id}, ${nextPat.name}, please proceed to ${doc.room} — ${doc.name}.`;
        speakText(announce);

        if (nextPat.phone && nextPat.phone.length === 10) {
          dispatchSmsAlertCard(nextPat, nextPat.phone);
        }
      }

      saveAndBroadcast(`${doc.name} (${doc.room}) called next patient`, docUserId);
    }

    function sendPatientToRouting(tokenId, target) {
      const t = getTokenById(tokenId);
      const doc = getDoctorById(t.doctorId);
      const docUserId = `USR-DR-${doc.room.replace(/\D/g, '') || '101'}`;

      if (t.status === 'Waiting' || t.status === 'Up Next' || t.status === 'In Room') {
        state.seenCount += 1;
      }
      t.handledBy = docUserId;

      if (target === 'Pharmacy') {
        t.status = 'Pharmacy';
        t.waitMins = 0;
        if (!t.pharmToken) {
          const nextPh = 'PH-' + String(state.pharmacyBills.length + 1).padStart(2, '0');
          t.pharmToken = nextPh;
          t.pharmStatus = 'Bill Received • Preparing Medicines';
          state.pharmacyBills.unshift({
            pharmId: nextPh,
            tokenId: t.id,
            patientName: t.name,
            category: t.category,
            comfortLock: t.comfortLock,
            doctorName: `${doc.name} (${doc.room})`,
            status: 'Bill Received • Preparing Medicines',
            cmSchemeFree: t.category === 'Older Adult',
            items: [
              { name: 'Outpatient Prescribed Tablets (10)', price: 50 },
              { name: 'Supportive Vitamin / Relief Pack', price: 70 }
            ],
            discount: t.category === 'Older Adult' ? 30 : 0
          });
          state.selectedPharmId = nextPh;
        }
        saveAndBroadcast(`Pre-sent digital prescription bill ${t.pharmToken} for ${t.id} (${t.name}) to Pharmacy before arrival`, docUserId);
      } else {
        t.status = target;
        t.waitMins = 5;
        saveAndBroadcast(`Routed ${t.id} (${t.name}) to ${target}`, docUserId);
      }
    }

    function rebalanceQueue() {
      let moved = 0;
      state.tokens.forEach(t => {
        if (t.status === 'Waiting' && !t.comfortLock) {
          const currentDoc = getDoctorById(t.doctorId);
          if (currentDoc.status !== 'Available') {
            const availDoc = state.doctors.find(d => d.status === 'Available');
            if (availDoc) {
              t.doctorId = availDoc.id;
              t.waitMins = availDoc.avgMin;
              t.handledBy = 'USR-SERVER-AUTO';
              moved++;
            }
          }
        }
      });
      saveAndBroadcast(`Auto-rebalanced ${moved} unlocked token(s) while keeping Comfort-Locked seniors fixed`, 'USR-SERVER-AUTO');
    }

    function toggleDoctorStatus(docId, newStatus) {
      const doc = getDoctorById(docId);
      doc.status = newStatus;
      saveAndBroadcast(`Updated ${doc.name} (${doc.room}) status to ${newStatus}`, `USR-DR-${doc.room.replace(/\D/g, '')}`);
    }

    function createDoctorProfile() {
      const name = (document.getElementById('new-doc-name').value || '').trim();
      const dept = (document.getElementById('new-doc-dept').value || '').trim();
      const room = (document.getElementById('new-doc-room').value || '').trim();
      const status = document.getElementById('new-doc-status').value;
      const defaultLock = document.getElementById('new-doc-lock').checked;

      if (!name || !dept || !room) {
        alert('Please fill Doctor Name, Department, and Room Number.');
        return;
      }

      const newDoc = {
        id: 'D' + (101 + state.doctors.length),
        room: room.startsWith('Room') ? room : `Room ${room}`,
        name,
        dept,
        deptTa: dept,
        keywords: dept.toLowerCase().split(/\s+/),
        status,
        defaultLock,
        avgMin: 9
      };

      state.doctors.push(newDoc);
      document.getElementById('new-doc-name').value = '';
      document.getElementById('new-doc-dept').value = '';
      document.getElementById('new-doc-room').value = '';
      saveAndBroadcast(`Created new doctor profile: ${newDoc.name} — ${newDoc.dept} (${newDoc.room})`, 'USR-ADMIN-01');
    }

    function addStaffMember() {
      state.staffRoster[0].count += 1;
      saveAndBroadcast('Added 1 Front Desk / Accessibility Staff member to active duty', 'USR-ADMIN-01');
    }

    /* =====================================================================
       10. PHARMACY BILLING ACTIONS
       ===================================================================== */
    function selectPharmacyBill(pharmId) {
      state.selectedPharmId = pharmId;
      renderPharmacyView();
    }

    function toggleCmHealthScheme(pharmId) {
      const bill = state.pharmacyBills.find(b => b.pharmId === pharmId);
      if (!bill) return;
      bill.cmSchemeFree = !bill.cmSchemeFree;
      saveAndBroadcast(`Toggled CM Health Scheme (${bill.cmSchemeFree ? 'FREE ₹0' : 'Standard'}) for ${bill.pharmId}`, 'USR-PHARM-01');
    }

    function advancePharmacyStatus(pharmId) {
      const bill = state.pharmacyBills.find(b => b.pharmId === pharmId);
      if (!bill) return;
      if (bill.status.includes('Preparing')) {
        bill.status = 'Ready for Pickup • Patient En Route';
      } else {
        bill.status = 'Dispensed & Paid';
        const tok = state.tokens.find(t => t.id === bill.tokenId);
        if (tok) {
          tok.status = 'Completed';
          tok.pharmStatus = 'Dispensed & Paid';
        }
      }
      saveAndBroadcast(`Pharmacy updated ${bill.pharmId} (${bill.patientName}) → ${bill.status}`, 'USR-PHARM-01');
    }

    function callNextPharmacyToken() {
      const pending = state.pharmacyBills.find(b => b.status !== 'Dispensed & Paid');
      if (pending) {
        state.selectedPharmId = pending.pharmId;
        playChime();
        speakText(`Pharmacy Token ${pending.pharmId}, ${pending.patientName}, your medicines are ready at Counter ${pending.comfortLock ? '1' : '2'}. No paper bill needed.`);
        renderPharmacyView();
      }
    }

    function addStarForKid(tokenId) {
      const t = getTokenById(tokenId);
      t.stars = (t.stars || 0) + 1;
      playChime();
      saveAndBroadcast(`Awarded +1 patience star to ${t.name} (${t.id})`, 'USR-KID-KIOSK');
    }

    /* =====================================================================
       11. RENDER FUNCTIONS FOR ALL VIEWS
       ===================================================================== */
    function renderAll() {
      const waitingTotal = getWaitingCount();
      const availDocs = state.doctors.filter(d => d.status === 'Available').length;
      const breakDocs = state.doctors.length - availDocs;
      const totalStaff = state.staffRoster.reduce((acc, s) => acc + s.count, 0);

      // Update Header & Home KPIs
      document.getElementById('hdr-seen-count').textContent = state.seenCount;
      document.getElementById('hdr-waiting-count').textContent = waitingTotal;
      document.getElementById('hdr-terminal-count').textContent = state.terminals.length;

      document.getElementById('home-total-doctors').textContent = state.doctors.length;
      document.getElementById('home-avail-doctors').textContent = availDocs;
      document.getElementById('home-break-doctors').textContent = breakDocs;
      document.getElementById('home-total-staff').textContent = totalStaff;
      document.getElementById('home-seen-count').textContent = state.seenCount;
      document.getElementById('home-waiting-count').textContent = waitingTotal;
      document.getElementById('home-pharm-count').textContent = state.pharmacyBills.filter(b => b.status !== 'Dispensed & Paid').length;

      // Populate Doctor Dropdowns
      const docSelect = document.getElementById('reg-doctor-select');
      if (docSelect) {
        const prev = docSelect.value;
        docSelect.innerHTML = state.doctors.map(d =>
          `<option value="${d.id}">${d.room}: ${d.name} — ${state.lang === 'ta' ? d.deptTa : d.dept}</option>`
        ).join('');
        if (prev) docSelect.value = prev;
      }

      const boardFilter = document.getElementById('doctor-board-filter');
      if (boardFilter) {
        const prevF = boardFilter.value || 'ALL';
        boardFilter.innerHTML = `<option value="ALL">All Departments (${state.doctors.length} Rooms)</option>` +
          state.doctors.map(d => `<option value="${d.id}">${d.room} — ${d.name} (${d.dept})</option>`).join('');
        boardFilter.value = prevF;
      }

      // Populate Token Selectors
      const tokenOptions = state.tokens.map(t => {
        const doc = getDoctorById(t.doctorId);
        return `<option value="${t.id}">${t.id} — ${t.name} [${t.category}] • ${t.problem} (${doc.room})</option>`;
      }).join('');

      ['elderly-token-select', 'kids-token-select'].forEach(selId => {
        const el = document.getElementById(selId);
        if (el) {
          el.innerHTML = tokenOptions;
          el.value = state.activeTokenId;
        }
      });

      renderDepartmentsGrid();
      renderElderlyView();
      renderKidsView();
      renderWaitingHallView();
      renderPharmacyView();
      renderDoctorQueueBoard();
      renderServerModal();
    }

    function renderDepartmentsGrid() {
      const grid = document.getElementById('departments-grid');
      if (!grid) return;
      const q = (document.getElementById('dept-search')?.value || '').toLowerCase();

      const filtered = state.doctors.filter(d =>
        d.name.toLowerCase().includes(q) ||
        d.dept.toLowerCase().includes(q) ||
        d.room.toLowerCase().includes(q) ||
        d.keywords.some(k => k.includes(q))
      );

      grid.innerHTML = filtered.map(d => {
        const waitingInRoom = state.tokens.filter(t => t.doctorId === d.id && (t.status === 'Waiting' || t.status === 'Up Next')).length;
        const estWait = waitingInRoom * d.avgMin;
        const crowdColor = estWait <= 8 ? 'bg-emerald-100 text-emerald-900' : estWait <= 16 ? 'bg-amber-100 text-amber-900' : 'bg-rose-100 text-rose-900';
        const crowdLabel = estWait <= 8 ? `Fast • ~${estWait || 5}m` : estWait <= 16 ? `Moderate • ~${estWait}m` : `Busy • ~${estWait}m`;
        const statusColor = d.status === 'Available' ? 'bg-emerald-100 text-emerald-900 border-emerald-300' : 'bg-amber-100 text-amber-900 border-amber-300';

        return `
          <div class="p-3.5 rounded-xl border border-slate-200 bg-[#FAF8F5] hover:border-teal-600 transition flex flex-col justify-between gap-2.5 hc-card">
            <div>
              <div class="flex items-center justify-between gap-2">
                <span class="px-2.5 py-0.5 rounded-lg bg-teal-800 text-white text-xs font-extrabold">${d.room}</span>
                <span class="px-2 py-0.5 rounded-full text-[11px] font-extrabold border ${statusColor}">${d.status}</span>
              </div>
              <div class="font-extrabold text-slate-900 text-sm sm:text-base mt-1.5">${d.name}</div>
              <div class="text-xs font-semibold text-slate-600">${state.lang === 'ta' ? d.deptTa : d.dept}</div>
            </div>
            <div class="flex items-center justify-between gap-2 pt-2 border-t border-slate-200/80">
              <span class="px-2 py-0.5 rounded-md text-[11px] font-bold ${crowdColor}">${crowdLabel}</span>
              <button type="button" onclick="selectDeptForBooking('${d.id}')" class="px-3 py-1 rounded-lg bg-teal-700 hover:bg-teal-800 text-white text-xs font-extrabold cursor-pointer">
                Select Dept
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderElderlyView() {
      const box = document.getElementById('elderly-token-card');
      if (!box) return;
      const t = getTokenById(state.activeTokenId);
      const doc = getDoctorById(t.doctorId);
      const dict = I18N[state.lang] || I18N.en;

      const isTurnNow = t.status === 'Up Next' || t.status === 'In Room';
      const breakBanner = doc.status !== 'Available'
        ? `<div class="p-3.5 rounded-2xl bg-amber-100 border-2 border-amber-400 text-amber-950 font-extrabold text-sm sm:text-base">
             ⏸️ Doctor Status Notice: ${doc.name} (${doc.room}) is currently on <strong>${doc.status}</strong>. Your Comfort Lock seat remains reserved.
           </div>`
        : '';

      const pharmBanner = t.pharmToken
        ? `<div class="p-4 rounded-2xl bg-purple-100 border-2 border-purple-400 text-purple-950 font-extrabold text-sm sm:text-base flex flex-wrap items-center justify-between gap-2">
             <span>💊 ${dict.preSentPharmBanner} (${t.pharmToken})</span>
             <button onclick="switchView('pharmacy')" class="px-3 py-1.5 rounded-xl bg-purple-800 text-white text-xs font-extrabold cursor-pointer">View Bill →</button>
           </div>`
        : '';

      box.innerHTML = `
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6">
          <div class="space-y-4 flex-1">
            <!-- Bold Crisp Token Badge + Name -->
            <div class="flex flex-wrap items-center gap-4">
              <div class="px-5 py-3 rounded-2xl bg-teal-700 text-white font-extrabold text-3xl sm:text-4xl tracking-tight shadow-xs">
                ${t.id}
              </div>
              <div>
                <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">${t.name}</div>
                <div class="text-base sm:text-lg font-bold text-slate-700">${t.problem}</div>
                <div class="text-xs font-mono text-slate-500 mt-0.5">Created By: ${t.createdBy} • Last Updated: ${t.handledBy}</div>
              </div>
            </div>

            <!-- Assigned Doctor & Room Box -->
            <div class="p-4 sm:p-5 rounded-2xl bg-[#FAF8F5] border-2 border-[#E6E0D6] grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <div class="text-xs font-bold uppercase text-slate-500">Assigned Doctor & Department</div>
                <div class="text-lg sm:text-xl font-extrabold text-slate-900 mt-0.5">${doc.name}</div>
                <div class="text-sm font-semibold text-teal-800">${state.lang === 'ta' ? doc.deptTa : doc.dept}</div>
              </div>
              <div>
                <div class="text-xs font-bold uppercase text-slate-500">Consultation Room & Wait</div>
                <div class="text-xl sm:text-2xl font-extrabold text-teal-800 mt-0.5">${doc.room}</div>
                <div class="text-sm font-bold text-slate-700">Status: ${t.status} (${t.waitMins} mins)</div>
              </div>
            </div>

            <!-- Turn Alert Banner -->
            <div class="p-4 rounded-2xl ${isTurnNow ? 'bg-emerald-100 border-2 border-emerald-500 text-emerald-950' : 'bg-sky-50 border-2 border-sky-200 text-sky-950'} font-extrabold text-base sm:text-lg">
              ${isTurnNow
                ? `🔔 YOUR TURN IS NOW — Please proceed to ${doc.room} (${doc.name})!`
                : `🪑 Please sit comfortably near ${doc.room}. Estimated wait: ~${t.waitMins} minutes.`}
            </div>

            <!-- Comfort Lock Banner -->
            ${t.comfortLock ? `
              <div class="p-4 rounded-2xl bg-amber-50 border-2 border-amber-300 text-amber-950 font-extrabold text-sm sm:text-base flex items-center gap-2.5">
                <span class="text-2xl">🔒</span>
                <span>${dict.comfortLockActive}</span>
              </div>` : ''}

            ${breakBanner}
            ${pharmBanner}

            <!-- Large Voice Read Aloud Button -->
            <button onclick="readActiveTokenAloud()" class="w-full py-4 px-6 rounded-2xl bg-teal-700 hover:bg-teal-800 text-white font-extrabold text-lg sm:text-xl shadow-md transition cursor-pointer flex items-center justify-center gap-3 hc-btn-primary">
              <span class="text-2xl">🔊</span>
              <span>${dict.readAloudBtn}</span>
            </button>
          </div>

          <!-- Right Side: Crisp Scannable QR Code Card -->
          <div class="flex flex-col items-center justify-center bg-[#FAF8F5] border-2 border-[#E6E0D6] rounded-2xl p-5 shrink-0">
            <div id="elderly-qr-box" class="qr-wrapper"></div>
            <div class="text-xs font-extrabold text-slate-800 mt-2">Scan for Live Token Status</div>
            <button onclick="openSlipModal('${t.id}')" class="mt-2 px-3 py-1.5 rounded-lg bg-white border border-slate-300 text-xs font-bold text-slate-800 hover:bg-slate-100 cursor-pointer">
              🔍 Enlarge / Print Slip
            </button>
          </div>
        </div>
      `;

      const qrBox = document.getElementById('elderly-qr-box');
      if (qrBox && typeof QRCode !== 'undefined') {
        qrBox.innerHTML = '';
        new QRCode(qrBox, {
          text: `TNMH|${t.id}|${t.name}|${doc.room}|${doc.name}|Lock:${t.comfortLock ? 'ON' : 'OFF'}`,
          width: 136,
          height: 136,
          colorDark: '#000000',
          colorLight: '#FFFFFF',
          correctLevel: QRCode.CorrectLevel.H
        });
      }
    }

    function renderKidsView() {
      const box = document.getElementById('kids-token-card');
      if (!box) return;
      const t = getTokenById(state.activeTokenId);
      const doc = getDoctorById(t.doctorId);

      const step1Done = true;
      const step2Done = t.status === 'In Room' || t.status === 'Pharmacy' || t.status === 'Completed';
      const step3Done = t.status === 'Pharmacy' || t.status === 'Completed';

      box.innerHTML = `
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-sky-100 pb-5">
          <div class="flex items-center gap-4">
            <div class="w-16 h-16 rounded-2xl bg-sky-600 text-white font-extrabold text-2xl flex items-center justify-center shadow-xs">
              ${t.id}
            </div>
            <div>
              <h3 class="text-2xl font-extrabold text-slate-900">Hi ${t.name}! 👋</h3>
              <p class="text-sm font-bold text-sky-800">${t.problem} • ${doc.name} (${doc.room})</p>
            </div>
          </div>

          <!-- Interactive Patience Star Counter -->
          <div class="bg-amber-50 border-2 border-amber-300 rounded-2xl p-4 flex items-center gap-4">
            <div>
              <div class="text-xs font-extrabold uppercase text-amber-800">Patience Star Counter</div>
              <div class="text-2xl font-extrabold text-amber-950 mt-0.5">${'⭐'.repeat(Math.min(t.stars || 1, 8))} (${t.stars || 1})</div>
            </div>
            <button onclick="addStarForKid('${t.id}')" class="px-4 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-white font-extrabold text-sm shadow-xs cursor-pointer">
              +1 Star ⭐
            </button>
          </div>
        </div>

        <!-- Visual 4-Step Picture Journey -->
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
          <div class="p-4 rounded-2xl border-2 ${step1Done ? 'bg-emerald-50 border-emerald-400' : 'bg-slate-50 border-slate-200'} text-center">
            <div class="text-3xl mb-1">🎫</div>
            <div class="font-extrabold text-sm text-slate-900">1. Token Ready</div>
            <div class="text-xs text-emerald-800 font-bold mt-0.5">Done!</div>
          </div>
          <div class="p-4 rounded-2xl border-2 ${step2Done ? 'bg-emerald-50 border-emerald-400' : 'bg-sky-50 border-sky-300'} text-center">
            <div class="text-3xl mb-1">🩺</div>
            <div class="font-extrabold text-sm text-slate-900">2. Meet Doctor</div>
            <div class="text-xs text-sky-800 font-bold mt-0.5">${doc.room}</div>
          </div>
          <div class="p-4 rounded-2xl border-2 ${step3Done ? 'bg-emerald-50 border-emerald-400' : 'bg-slate-50 border-slate-200'} text-center">
            <div class="text-3xl mb-1">💊</div>
            <div class="font-extrabold text-sm text-slate-900">3. Easy Medicine</div>
            <div class="text-xs text-slate-600 font-bold mt-0.5">Bill Pre-Sent</div>
          </div>
          <div class="p-4 rounded-2xl border-2 bg-amber-50 border-amber-300 text-center">
            <div class="text-3xl mb-1">🏅</div>
            <div class="font-extrabold text-sm text-slate-900">4. Brave Kid Badge</div>
            <div class="text-xs text-amber-800 font-bold mt-0.5">All Done!</div>
          </div>
        </div>

        <button onclick="readActiveTokenAloud()" class="w-full py-3.5 px-5 rounded-2xl bg-sky-700 hover:bg-sky-800 text-white font-extrabold text-base cursor-pointer">
          🔊 ${I18N[state.lang].readAloudBtn}
        </button>
      `;
    }

    function renderWaitingHallView() {
      const grid = document.getElementById('waiting-hall-grid');
      if (!grid) return;
      document.getElementById('tv-seen-count').textContent = state.seenCount;
      document.getElementById('tv-waiting-count').textContent = getWaitingCount();

      grid.innerHTML = state.doctors.map(doc => {
        const roomTokens = state.tokens.filter(t => t.doctorId === doc.id && t.status !== 'Completed');
        const upNext = roomTokens.find(t => t.status === 'Up Next' || t.status === 'In Room');
        const waitingList = roomTokens.filter(t => t.status === 'Waiting');

        return `
          <div class="bg-white rounded-2xl border border-[#E6E0D6] p-4 shadow-sm space-y-2.5 hc-card">
            <div class="flex items-center justify-between border-b border-slate-100 pb-2">
              <div>
                <span class="px-2.5 py-0.5 rounded-lg bg-teal-800 text-white text-xs font-extrabold">${doc.room}</span>
                <span class="font-extrabold text-slate-900 text-sm ml-1.5">${doc.name}</span>
              </div>
              <span class="text-[11px] font-bold px-2 py-0.5 rounded-full ${doc.status === 'Available' ? 'bg-emerald-100 text-emerald-900' : 'bg-amber-100 text-amber-900'}">
                ${doc.status}
              </span>
            </div>
            <div class="text-xs text-slate-600 font-semibold">${state.lang === 'ta' ? doc.deptTa : doc.dept}</div>

            <div class="p-2.5 rounded-xl ${upNext ? 'bg-emerald-50 border border-emerald-300' : 'bg-slate-50 border border-slate-200'}">
              <div class="text-[11px] font-extrabold uppercase text-emerald-800">Now Serving / Up Next</div>
              <div class="text-base font-extrabold text-slate-900">
                ${upNext ? `${upNext.id} — ${upNext.name}` : 'Ready for Next Token'}
              </div>
            </div>

            <div class="flex items-center justify-between text-xs font-bold text-slate-600 pt-1">
              <span>Waiting: ${waitingList.length}</span>
              <span>${waitingList.slice(0, 2).map(w => w.id).join(', ') || 'No queue'}</span>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderPharmacyView() {
      const listEl = document.getElementById('pharmacy-queue-list');
      const detailEl = document.getElementById('pharmacy-bill-detail');
      if (!listEl || !detailEl) return;

      listEl.innerHTML = state.pharmacyBills.map(b => {
        const isSelected = b.pharmId === state.selectedPharmId;
        return `
          <button onclick="selectPharmacyBill('${b.pharmId}')" class="w-full text-left p-3.5 rounded-2xl border-2 transition cursor-pointer ${isSelected ? 'border-purple-600 bg-purple-50/60' : 'border-slate-200 bg-[#FAF8F5] hover:border-purple-400'}">
            <div class="flex items-center justify-between gap-2">
              <span class="px-2.5 py-0.5 rounded-lg bg-purple-800 text-white text-xs font-extrabold">${b.pharmId} (Token ${b.tokenId})</span>
              <span class="text-[11px] font-extrabold px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-900">Pre-Sent Before Arrival</span>
            </div>
            <div class="font-extrabold text-slate-900 text-base mt-1.5">${b.patientName} ${b.comfortLock ? '🔒' : ''}</div>
            <div class="text-xs font-semibold text-slate-600">${b.doctorName}</div>
            <div class="text-xs font-bold text-purple-900 mt-1">${b.status}</div>
          </button>
        `;
      }).join('');

      const activeBill = state.pharmacyBills.find(b => b.pharmId === state.selectedPharmId) || state.pharmacyBills[0];
      if (!activeBill) return;

      const subtotal = activeBill.items.reduce((s, it) => s + it.price, 0);
      const total = activeBill.cmSchemeFree ? 0 : Math.max(0, subtotal - activeBill.discount);

      detailEl.innerHTML = `
        <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3">
          <div>
            <span class="text-xs font-extrabold uppercase text-purple-800">Digital Prescription Bill • No Paper Handover Needed</span>
            <h4 class="text-xl font-extrabold text-slate-900">${activeBill.pharmId} (OPD ${activeBill.tokenId}) — ${activeBill.patientName}</h4>
            <div class="text-xs font-semibold text-slate-600">Prescribed by ${activeBill.doctorName}</div>
          </div>
          <span class="px-3 py-1 rounded-full bg-amber-100 text-amber-950 text-xs font-extrabold border border-amber-300">
            ${activeBill.status}
          </span>
        </div>

        <div class="space-y-2">
          ${activeBill.items.map(it => `
            <div class="flex items-center justify-between text-sm py-1.5 border-b border-slate-100">
              <span class="font-semibold text-slate-800">${it.name}</span>
              <span class="font-mono font-bold text-slate-900">₹${it.price.toFixed(2)}</span>
            </div>
          `).join('')}
          <div class="flex items-center justify-between text-xs font-bold text-emerald-800 pt-1">
            <span>Senior Citizen / Govt Hospital Discount</span>
            <span>-₹${activeBill.discount.toFixed(2)}</span>
          </div>
        </div>

        <!-- Chief Minister's Health Scheme Free Toggle -->
        <label class="flex items-center justify-between p-3 rounded-xl bg-emerald-50 border border-emerald-200 cursor-pointer">
          <span class="text-xs sm:text-sm font-extrabold text-emerald-950">Chief Minister's Comprehensive Health Scheme (₹0 Free)</span>
          <input type="checkbox" ${activeBill.cmSchemeFree ? 'checked' : ''} onchange="toggleCmHealthScheme('${activeBill.pharmId}')" class="w-5 h-5 accent-emerald-700 cursor-pointer" />
        </label>

        <div class="flex items-center justify-between bg-[#FAF8F5] p-4 rounded-2xl border border-[#E6E0D6]">
          <span class="text-base font-extrabold text-slate-900">Total Payable Amount</span>
          <span class="text-2xl font-extrabold text-teal-800">₹${total.toFixed(2)}</span>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
          <button onclick="advancePharmacyStatus('${activeBill.pharmId}')" class="py-2.5 px-3 rounded-xl bg-purple-700 hover:bg-purple-800 text-white font-extrabold text-xs sm:text-sm cursor-pointer">
            ✓ Mark Ready / Dispensed
          </button>
          <button onclick="window.print()" class="py-2.5 px-3 rounded-xl bg-slate-800 hover:bg-slate-900 text-white font-extrabold text-xs sm:text-sm cursor-pointer">
            🖨️ Print Bill Receipt
          </button>
          <button onclick="speakText('Pharmacy Token ${activeBill.pharmId} for ${activeBill.patientName}. Total amount ${total} rupees. Bill already received at counter.')" class="py-2.5 px-3 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-extrabold text-xs sm:text-sm cursor-pointer">
            🔊 Read Bill Aloud
          </button>
        </div>
      `;

      renderMedicineRateCard();
    }

    function renderMedicineRateCard() {
      const grid = document.getElementById('medicine-rate-grid');
      if (!grid) return;
      const q = (document.getElementById('med-search')?.value || '').toLowerCase();
      const filtered = MEDICINE_RATE_LIST.filter(m => m.name.toLowerCase().includes(q));
      grid.innerHTML = filtered.map(m => `
        <div class="p-3 rounded-xl bg-[#FAF8F5] border border-[#E6E0D6] flex items-center justify-between gap-2">
          <div>
            <div class="text-xs sm:text-sm font-bold text-slate-900">${m.name}</div>
            <div class="text-[11px] font-bold text-emerald-700">${m.stock}</div>
          </div>
          <div class="text-sm font-extrabold font-mono text-teal-900">${m.price}</div>
        </div>
      `).join('');
    }

    function renderDoctorQueueBoard() {
      const list = document.getElementById('doctor-queue-list');
      const statusControls = document.getElementById('doctor-status-controls');
      const staffGrid = document.getElementById('staff-roster-grid');
      if (!list) return;

      const availDocs = state.doctors.filter(d => d.status === 'Available').length;
      document.getElementById('doc-stat-total').textContent = state.doctors.length;
      document.getElementById('doc-stat-avail').textContent = availDocs;
      document.getElementById('doc-stat-break').textContent = state.doctors.length - availDocs;
      document.getElementById('doc-stat-staff').textContent = state.staffRoster.reduce((a, b) => a + b.count, 0);

      const filterDoc = document.getElementById('doctor-board-filter')?.value || 'ALL';
      const tokensToShow = filterDoc === 'ALL'
        ? state.tokens
        : state.tokens.filter(t => t.doctorId === filterDoc);

      list.innerHTML = tokensToShow.map(t => {
        const doc = getDoctorById(t.doctorId);
        return `
          <div class="p-4 rounded-2xl border border-slate-200 bg-[#FAF8F5] flex flex-col lg:flex-row lg:items-center justify-between gap-3 hc-card">
            <div class="space-y-1">
              <div class="flex flex-wrap items-center gap-2">
                <span class="px-3 py-1 rounded-xl bg-teal-800 text-white font-extrabold text-sm">${t.id}</span>
                <span class="font-extrabold text-slate-900 text-base">${t.name}</span>
                <span class="px-2 py-0.5 rounded-full text-xs font-bold bg-slate-200 text-slate-800">${t.category}</span>
                ${t.comfortLock ? '<span class="px-2 py-0.5 rounded-full text-xs font-extrabold bg-amber-100 text-amber-950 border border-amber-300">🔒 Comfort Lock</span>' : ''}
                ${t.urgent ? '<span class="px-2 py-0.5 rounded-full text-xs font-extrabold bg-rose-100 text-rose-900 border border-rose-300">🚨 URGENT</span>' : ''}
                <span class="px-2.5 py-0.5 rounded-full text-xs font-extrabold bg-sky-100 text-sky-900">${t.status}</span>
              </div>
              <div class="text-xs sm:text-sm font-semibold text-slate-700">
                Problem: <strong>${t.problem}</strong> • Doctor: <strong>${doc.name} (${doc.dept} — ${doc.room})</strong>
              </div>
              <div class="text-[11px] font-mono text-slate-500">
                Created By: ${t.createdBy} | Last Handled By: ${t.handledBy}
              </div>
            </div>

            <div class="flex flex-wrap items-center gap-2">
              <button onclick="callNextForRoom('${doc.id}')" class="px-3 py-2 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-extrabold text-xs cursor-pointer">
                📢 Call Next (${doc.room})
              </button>
              <button onclick="sendPatientToRouting('${t.id}', 'Pharmacy')" class="px-3 py-2 rounded-xl bg-purple-700 hover:bg-purple-800 text-white font-extrabold text-xs cursor-pointer">
                💊 Send to Pharmacy (Pre-Bill)
              </button>
              <button onclick="sendPatientToRouting('${t.id}', 'Lab (Bay 1)')" class="px-3 py-2 rounded-xl bg-sky-700 hover:bg-sky-800 text-white font-extrabold text-xs cursor-pointer">
                🧪 Lab Bay 1
              </button>
              <button onclick="sendPatientToRouting('${t.id}', 'Billing')" class="px-3 py-2 rounded-xl bg-slate-700 hover:bg-slate-800 text-white font-extrabold text-xs cursor-pointer">
                💳 Billing
              </button>
            </div>
          </div>
        `;
      }).join('');

      if (statusControls) {
        statusControls.innerHTML = state.doctors.map(d => `
          <div class="p-3 rounded-xl border border-slate-200 bg-[#FAF8F5] flex items-center justify-between gap-2">
            <div>
              <div class="text-xs font-extrabold text-teal-800">${d.room} • ${d.name}</div>
              <div class="text-[11px] text-slate-600">${d.dept}</div>
            </div>
            <select onchange="toggleDoctorStatus('${d.id}', this.value)" class="px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white">
              <option value="Available" ${d.status === 'Available' ? 'selected' : ''}>Available</option>
              <option value="Short Break" ${d.status === 'Short Break' ? 'selected' : ''}>Short Break</option>
              <option value="In Round" ${d.status === 'In Round' ? 'selected' : ''}>In Round</option>
            </select>
          </div>
        `).join('');
      }

      if (staffGrid) {
        staffGrid.innerHTML = state.staffRoster.map(s => `
          <div class="p-3 rounded-xl border border-slate-200 bg-[#FAF8F5] flex items-center justify-between">
            <div>
              <div class="text-xs font-extrabold text-slate-900">${s.role}</div>
              <div class="text-[11px] font-bold text-emerald-700">On Duty • Active</div>
            </div>
            <span class="px-2.5 py-1 rounded-lg bg-sky-100 text-sky-900 font-extrabold text-sm">${s.count}</span>
          </div>
        `).join('');
      }
    }

    function renderServerModal() {
      const tCount = document.getElementById('modal-terminal-count');
      const tList = document.getElementById('terminals-list');
      const logBox = document.getElementById('server-activity-log');
      if (tCount) tCount.textContent = state.terminals.length;
      if (tList) {
        tList.innerHTML = state.terminals.map(tm => `
          <div class="p-3 rounded-xl border border-slate-200 bg-[#FAF8F5]">
            <div class="flex items-center justify-between">
              <span class="text-xs font-extrabold text-teal-800">${tm.id}</span>
              <span class="text-[11px] font-mono text-slate-500">${tm.ip}</span>
            </div>
            <div class="text-xs font-bold text-slate-900 mt-0.5">${tm.name}</div>
            <div class="text-[11px] font-mono text-sky-800 mt-0.5">Session: ${tm.userId}</div>
          </div>
        `).join('');
      }
      if (logBox) {
        logBox.innerHTML = state.logs.map(l => `
          <div class="py-1 border-b border-slate-200/70">
            <span class="text-slate-500">[${l.time}]</span>
            <span class="font-bold text-teal-800">${l.userId}:</span>
            <span class="text-slate-800">${l.msg}</span>
          </div>
        `).join('');
      }
    }

    // Boot Application
    applyTranslations();
    renderAll();
  </script>
</body>
</html>
