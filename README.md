# satujari
satujari super app
<!DOCTYPE html>
<html lang="id" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>SATUJARI — Satu Jari Sejuta Aksi, Satu Jari Membangun Negeri</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            sj: {
              navy: '#0B132B',
              navyLight: '#111D42',
              navyCard: '#162447',
              gold: '#F5B700',
              goldBright: '#FFC107',
              goldDark: '#C99300',
            }
          },
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'Inter', 'sans-serif'],
          }
        }
      }
    }
  </script>
  <style>
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    body {
      background-color: #070C1B;
      color: #FFFFFF;
      font-family: 'Inter', sans-serif;
      overflow-x: hidden;
    }
    /* Custom scrollbar */
    ::-webkit-scrollbar { width: 4px; height: 4px; }
    ::-webkit-scrollbar-track { background: #0B132B; }
    ::-webkit-scrollbar-thumb { background: #263869; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #F5B700; }

    /* Biometric Scanner Animation */
    @keyframes scanLine {
      0% { top: 8%; opacity: 0.2; }
      50% { top: 88%; opacity: 1; }
      100% { top: 8%; opacity: 0.2; }
    }
    .bio-scan-line {
      animation: scanLine 1.8s ease-in-out infinite;
    }
    @keyframes pulseGold {
      0%, 100% { box-shadow: 0 0 0 0 rgba(245, 183, 0, 0.45); }
      50% { box-shadow: 0 0 0 12px rgba(245, 183, 0, 0); }
    }
    .pulse-gold { animation: pulseGold 2.2s infinite; }

    @keyframes spinSlow {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    .disc-spin { animation: spinSlow 8s linear infinite; }

    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    /* Glassmorphism utility */
    .glass-navy {
      background: rgba(11, 19, 43, 0.86);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
    }
    .glass-card {
      background: linear-gradient(145deg, rgba(22, 36, 71, 0.92), rgba(11, 19, 43, 0.96));
      border: 1px solid rgba(245, 183, 0, 0.16);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-center bg-[#060B19]">

  <!-- TOAST NOTIFICATION CONTAINER (Replacement for alert) -->
  <div id="toast-container" class="fixed top-4 left-1/2 -translate-x-1/2 z-[120] w-[92%] max-w-md flex flex-col gap-2 pointer-events-none"></div>

  <!-- ===================================================================== -->
  <!-- 1. AUTHENTICATION & ONBOARDING SCREEN (LOGIN / REGISTER / AGREEMENT)  -->
  <!-- ===================================================================== -->
  <div id="auth-screen" class="w-full max-w-lg min-h-screen bg-sj-navy border-x border-white/10 flex flex-col justify-between p-5 sm:p-7 relative overflow-y-auto">
    <!-- Decorative futuristic glow -->
    <div class="absolute -top-24 -right-24 w-64 h-64 bg-sj-gold/15 rounded-full blur-3xl pointer-events-none"></div>
    <div class="absolute -bottom-24 -left-24 w-64 h-64 bg-blue-500/15 rounded-full blur-3xl pointer-events-none"></div>

    <div class="relative z-10">
      <!-- Brand Header -->
      <div class="flex flex-col items-center text-center pt-2 pb-5">
        <!-- Custom SVG Logo SATUJARI -->
        <div class="w-20 h-20 rounded-2xl bg-[#0B132B] border-2 border-sj-gold/50 shadow-xl shadow-sj-gold/10 flex items-center justify-center mb-3">
          <svg viewBox="0 0 120 120" class="w-16 h-16" fill="none" xmlns="http://www.w3.org/2000/svg">
            <rect width="120" height="120" rx="26" fill="#0B132B"/>
            <!-- White upper finger arch -->
            <path d="M44 43C44 33.0589 52.0589 25 62 25C71.9411 25 80 33.0589 80 43C80 49.5 76.5 55.2 71.2 58.3" stroke="#FFFFFF" stroke-width="8.5" stroke-linecap="round"/>
            <!-- Gold Number 1 -->
            <path d="M51 44L59 38V68" stroke="#F5B700" stroke-width="10" stroke-linecap="round" stroke-linejoin="round"/>
            <!-- Gold curved finger/hand loops -->
            <path d="M35 55C31 73 43 91 62 91C77 91 89 80 90 65C90.5 58 84 55 79 60C74 65 73 74 62 74C52 74 46 66 47 56" stroke="#F5B700" stroke-width="8.5" stroke-linecap="round"/>
          </svg>
        </div>
        <div class="flex items-center gap-1 tracking-tight font-display font-extrabold text-2xl sm:text-3xl">
          <span class="text-sj-gold">SATU</span><span class="text-white">JARI</span>
        </div>
        <p class="text-[11px] font-semibold tracking-wider text-sj-gold uppercase mt-1">
          Satu Jari Sejuta Aksi, Satu Jari Membangun Negeri
        </p>
        <p class="text-xs text-slate-300 mt-1.5 max-w-sm leading-relaxed">
          "Satu aksi kecil yang dimulai dari ujung jarimu bisa sangat berdampak pada peningkatan nilai ekonomi di daerahmu"
        </p>
      </div>

      <!-- Auth Mode Tabs (Masuk vs Daftar Baru) -->
      <div class="grid grid-cols-2 bg-sj-navyLight p-1 rounded-xl border border-white/10 mb-5">
        <button id="tab-login-btn" onclick="switchAuthTab('login')" class="py-2.5 text-xs sm:text-sm font-bold rounded-lg bg-sj-gold text-sj-navy transition">
          Masuk Ekosistem
        </button>
        <button id="tab-register-btn" onclick="switchAuthTab('register')" class="py-2.5 text-xs sm:text-sm font-bold rounded-lg text-slate-300 hover:text-white transition">
          Daftar Akun Baru
        </button>
      </div>

      <!-- ==================== PANEL LOGIN ==================== -->
      <div id="panel-login" class="space-y-4">
        <div>
          <label class="block text-xs font-semibold text-slate-300 mb-2">Pilih Ekosistem Akun (3 Aplikasi Terintegrasi):</label>
          <div class="grid grid-cols-3 gap-2">
            <button type="button" onclick="selectLoginRole('user')" id="role-btn-user" class="role-card p-2.5 rounded-xl border-2 border-sj-gold bg-sj-navyCard text-left transition">
              <div class="text-xs font-extrabold text-sj-gold">SATUJARI</div>
              <div class="text-[10px] text-white font-semibold">User & Afiliator</div>
              <div class="text-[9px] text-slate-400 mt-0.5">Sosial & Belanja</div>
            </button>
            <button type="button" onclick="selectLoginRole('merchant')" id="role-btn-merchant" class="role-card p-2.5 rounded-xl border border-white/15 bg-sj-navyLight/70 text-left transition">
              <div class="text-xs font-extrabold text-emerald-400">MERCHANT</div>
              <div class="text-[10px] text-white font-semibold">UMKM/BUMDesa</div>
              <div class="text-[9px] text-slate-400 mt-0.5">Tukang & Kopdes</div>
            </button>
            <button type="button" onclick="selectLoginRole('master')" id="role-btn-master" class="role-card p-2.5 rounded-xl border border-white/15 bg-sj-navyLight/70 text-left transition">
              <div class="text-xs font-extrabold text-amber-300">MASTER</div>
              <div class="text-[10px] text-white font-semibold">Otoritas Sistem</div>
              <div class="text-[9px] text-slate-400 mt-0.5">Founder Control</div>
            </button>
          </div>
        </div>

        <!-- Quick Demo Account Selector -->
        <div class="bg-sj-navyLight/90 border border-sj-gold/25 rounded-xl p-3">
          <div class="flex items-center justify-between mb-1.5">
            <span class="text-[11px] font-bold text-sj-gold">Akun Siap Uji (Bridging Real-Time):</span>
            <span id="login-role-badge" class="text-[10px] px-2 py-0.5 rounded-full bg-sj-gold/20 text-sj-gold font-semibold">Mode: User</span>
          </div>
          <select id="quick-account-select" onchange="fillQuickAccount()" class="w-full bg-sj-navy border border-white/15 rounded-lg px-3 py-2 text-xs text-white focus:outline-none focus:border-sj-gold">
            <!-- Populated dynamically by JS -->
          </select>
        </div>

        <div class="space-y-3">
          <div>
            <label class="block text-xs text-slate-300 mb-1">Nomor HP Terdaftar</label>
            <input id="login-phone" type="tel" value="081211112222" placeholder="Contoh: 0812xxxxxxxx" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-sj-gold" />
          </div>
          <div>
            <label class="block text-xs text-slate-300 mb-1">Kata Sandi / PIN Keamanan</label>
            <input id="login-pass" type="password" value="satujari123" placeholder="••••••••" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-sj-gold" />
          </div>
        </div>

        <div class="grid grid-cols-5 gap-2.5 pt-1">
          <button type="button" onclick="handleLogin()" class="col-span-4 py-3 rounded-xl bg-gradient-to-r from-sj-gold to-sj-goldBright text-sj-navy font-extrabold text-sm shadow-lg shadow-sj-gold/20 hover:brightness-105 active:scale-[0.99] transition">
            Masuk ke SATUJARI
          </button>
          <button type="button" onclick="openBiometricModal()" title="Login Biometrik (Sidik Jari / Face ID)" class="col-span-1 py-3 rounded-xl bg-sj-navyCard border border-sj-gold/50 text-sj-gold flex items-center justify-center hover:bg-sj-gold/15 transition">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M7.864 4.243A7.5 7.5 0 0119.5 10.5c0 2.92-.556 5.709-1.568 8.268M5.742 6.364A7.465 7.465 0 004.5 10.5a7.464 7.464 0 01-1.15 3.993m1.989 3.559A11.209 11.209 0 008.25 10.5a3.75 3.75 0 117.5 0c0 .527-.021 1.049-.064 1.565M12 10.5a14.94 14.94 0 01-3.6 9.75m6.633-4.596a18.666 18.666 0 01-2.485 5.33" />
            </svg>
          </button>
        </div>
        <p class="text-[11px] text-center text-slate-400">
          Mendukung autentikasi <span class="text-sj-gold font-semibold">Biometrik (Sidik Jari / Face ID)</span> terenkripsi.
        </p>
      </div>

      <!-- ==================== PANEL REGISTER ==================== -->
      <div id="panel-register" class="hidden space-y-3.5">
        <div>
          <label class="block text-xs font-semibold text-slate-300 mb-1.5">Jenis Pendaftaran Akun:</label>
          <div class="grid grid-cols-2 gap-2">
            <button type="button" id="reg-type-user" onclick="switchRegType('user')" class="py-2 px-3 rounded-xl border-2 border-sj-gold bg-sj-navyCard text-xs font-bold text-sj-gold">
              1. Daftar User Umum
            </button>
            <button type="button" id="reg-type-merchant" onclick="switchRegType('merchant')" class="py-2 px-3 rounded-xl border border-white/15 bg-sj-navyLight text-xs font-bold text-slate-300">
              2. Merchant / BUMDesa / Kopdes
            </button>
          </div>
        </div>

        <!-- Form Fields Common & Specific -->
        <div id="reg-fields-user" class="space-y-2.5">
          <div>
            <label class="block text-[11px] text-slate-300 mb-1">Nama Tampilan Pengguna (Maks. 30 Karakter) *</label>
            <input id="reg-u-name" type="text" maxlength="30" placeholder="Contoh: Kang Asep Cianjur" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:border-sj-gold focus:outline-none" />
          </div>
          <div class="grid grid-cols-2 gap-2">
            <div>
              <label class="block text-[11px] text-slate-300 mb-1">Nomor HP Aktif *</label>
              <input id="reg-u-phone" type="tel" placeholder="08xxxxxxxxxx" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:border-sj-gold focus:outline-none" />
            </div>
            <div>
              <label class="block text-[11px] text-slate-300 mb-1">Email Aktif *</label>
              <input id="reg-u-email" type="email" placeholder="nama@email.com" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:border-sj-gold focus:outline-none" />
            </div>
          </div>
          <div class="grid grid-cols-2 gap-2">
            <div>
              <label class="block text-[11px] text-slate-300 mb-1">Kecamatan (Kab. Cianjur) *</label>
              <select id="reg-u-kec" onchange="populateDesaDropdown('reg-u-kec', 'reg-u-desa')" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-2.5 py-2 text-xs text-white focus:border-sj-gold focus:outline-none"></select>
            </div>
            <div>
              <label class="block text-[11px] text-slate-300 mb-1">Desa / Kelurahan *</label>
              <select id="reg-u-desa" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-2.5 py-2 text-xs text-white focus:border-sj-gold focus:outline-none"></select>
            </div>
          </div>
          <div>
            <label class="block text-[11px] text-slate-300 mb-1">Kata Sandi / Aktifkan Biometrik *</label>
            <input id="reg-u-pass" type="password" placeholder="Minimal 8 karakter" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:border-sj-gold focus:outline-none" />
          </div>
        </div>

        <!-- Merchant / BUMDesa / KOPDES / Tukang Specific Fields -->
        <div id="reg-fields-merchant" class="hidden space-y-2.5 max-h-[340px] overflow-y-auto pr-1">
          <div class="p-2.5 rounded-xl bg-sj-gold/10 border border-sj-gold/30 text-[11px] text-sj-gold">
            Pendaftaran Merchant, Jasa Tukang, BUMDesa, & KOPDES MERAH PUTIH akan diverifikasi oleh <b>SATUJARIMASTER</b> untuk mendapatkan lencana Akun Terverifikasi (Premium).
          </div>
          <div>
            <label class="block text-[11px] text-slate-300 mb-1">Jenis Entitas Usaha / Lembaga *</label>
            <select id="reg-m-entity" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:border-sj-gold focus:outline-none">
              <option value="Merchant UMKM">Merchant UMKM Lokal (Potongan 10% + 2.5% Jari Peduli)</option>
              <option value="Jasa Tukang">Mitra Jasa Tukang Profesional (Potongan 10% + 2.5% Jari Peduli)</option>
              <option value="BUMDesa">BUMDesa (Potongan Khusus 5% + 2.5% Jari Peduli)</option>
              <option value="KOPDES MERAH PUTIH">KOPDES MERAH PUTIH (Potongan Khusus 5% + 2.5% Jari Peduli)</option>
            </select>
          </div>
          <div class="grid grid-cols-2 gap-2">
            <div>
              <label class="block text-[11px] text-slate-300 mb-1">Nama Penanggung Jawab (Sesuai KTP) *</label>
              <input id="reg-m-pic" type="text" placeholder="Nama sesuai KTP" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:border-sj-gold focus:outline-none" />
            </div>
            <div>
              <label class="block text-[11px] text-slate-300 mb-1">NIK (16 Digit KTP) *</label>
              <input id="reg-m-nik" type="text" maxlength="16" placeholder="3203xxxxxxxxxxxx" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:border-sj-gold focus:outline-none" />
            </div>
          </div>
          <div>
            <label class="block text-[11px] text-slate-300 mb-1">Nama Toko / Jasa / BUMDesa / KOPDES (Maks. 30 Karakter) *</label>
            <input id="reg-m-shop" type="text" maxlength="30" placeholder="Contoh: BUMDesa Maju Sejahtera" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:border-sj-gold focus:outline-none" />
          </div>
          <div class="grid grid-cols-2 gap-2">
            <div>
              <label class="block text-[11px] text-slate-300 mb-1">No. HP Aktif *</label>
              <input id="reg-m-phone" type="tel" placeholder="08xxxxxxxxxx" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:border-sj-gold focus:outline-none" />
            </div>
            <div>
              <label class="block text-[11px] text-slate-300 mb-1">Kategori Utama *</label>
              <select id="reg-m-cat" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-2.5 py-2 text-xs text-white focus:border-sj-gold focus:outline-none">
                <option>JARI DESA</option>
                <option>SENAM JARI</option>
                <option>JARI TUKANG</option>
                <option>JARI PANEN</option>
                <option>JARI FASHION</option>
                <option>JARI OTOMOTIF</option>
                <option>E-JARI</option>
                <option>JARI HOBY</option>
                <option>JARI SPORT</option>
              </select>
            </div>
          </div>
          <div class="grid grid-cols-2 gap-2">
            <div>
              <label class="block text-[11px] text-slate-300 mb-1">Kecamatan (Kab. Cianjur) *</label>
              <select id="reg-m-kec" onchange="populateDesaDropdown('reg-m-kec', 'reg-m-desa')" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-2.5 py-2 text-xs text-white focus:border-sj-gold focus:outline-none"></select>
            </div>
            <div>
              <label class="block text-[11px] text-slate-300 mb-1">Desa / Kelurahan *</label>
              <select id="reg-m-desa" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-2.5 py-2 text-xs text-white focus:border-sj-gold focus:outline-none"></select>
            </div>
          </div>
          <div>
            <label class="block text-[11px] text-slate-300 mb-1">Deskripsi Profil Usaha / Layanan *</label>
            <textarea id="reg-m-desc" rows="2" placeholder="Jelaskan produk unggulan, jam operasional, atau keahlian jasa..." class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:border-sj-gold focus:outline-none"></textarea>
          </div>
          <div class="grid grid-cols-2 gap-2">
            <div>
              <label class="block text-[11px] text-slate-300 mb-1">Dokumen Legalitas (NIB/SKU/SK) *</label>
              <input id="reg-m-legal" type="text" placeholder="No. NIB / SK BUMDesa / SKU" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:border-sj-gold focus:outline-none" />
            </div>
            <div>
              <label class="block text-[11px] text-slate-300 mb-1">Rekening Pencairan (BRI/BNI/Mandiri/BCA/BJB) *</label>
              <input id="reg-m-bank" type="text" placeholder="Bank & No. Rekening" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:border-sj-gold focus:outline-none" />
            </div>
          </div>
        </div>

        <!-- Mandatory User Agreement Checkbox (Indonesian Law Compliant) -->
        <div class="bg-sj-navyLight/90 border border-white/15 rounded-xl p-3">
          <label class="flex items-start gap-2.5 cursor-pointer">
            <input id="agree-terms-checkbox" type="checkbox" checked class="mt-0.5 accent-sj-gold w-4 h-4 rounded" />
            <span class="text-[11px] text-slate-300 leading-relaxed">
              Saya telah membaca dan menyetujui <button type="button" onclick="openUserAgreementModal()" class="text-sj-gold underline font-semibold">Perjanjian Pengguna (User Agreement) & Kebijakan Privasi SATUJARI</button> sesuai hukum Republik Indonesia (UU ITE, PP 71/2019 PSE, UU PDP No. 27/2022, PP 80/2019 PMSE, UU Perlindungan Konsumen, & regulasi Payment Gateway BI/OJK).
            </span>
          </label>
        </div>

        <button type="button" onclick="handleRegister()" class="w-full py-3 rounded-xl bg-gradient-to-r from-sj-gold to-sj-goldBright text-sj-navy font-extrabold text-sm shadow-lg shadow-sj-gold/20 hover:brightness-105 transition">
          Daftar & Gabung SATUJARI
        </button>
      </div>
    </div>

    <!-- Governance & Founder Footer Info -->
    <div class="relative z-10 mt-6 pt-4 border-t border-white/10 text-[10px] text-slate-400 space-y-1">
      <div class="flex items-center justify-between">
        <span class="text-sj-gold font-bold">Tata Kelola Resmi Platform SATUJARI</span>
        <button type="button" onclick="openGovernanceModal()" class="text-sj-gold underline font-semibold">Detail Tata Kelola</button>
      </div>
      <p>Founder & Pemegang Otoritas Mutlak Sistem: <strong class="text-white">Gagan Abdul Gani, S.E.</strong> (Direktur BUMDesa Remaja Juara, Desa Mekarjaya, Kec. Sukaluyu, Kab. Cianjur; Kepala Desa: <strong class="text-slate-200">Saepuloh Rahmat</strong>).</p>
      <p>Co-Founder (Investasi, Pendanaan, Sosialisasi & Promosi): <strong class="text-white">Ns. Eli Suhaeli, S.Kep.</strong></p>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- 2. MAIN SUPER APP SHELL (SOCIAL FEED + SJ SHOP + INBOX + PROFILE)     -->
  <!-- ===================================================================== -->
  <div id="app-shell" class="hidden w-full max-w-lg min-h-screen bg-sj-navy border-x border-white/10 flex flex-col relative pb-20">

    <!-- ==================== VIEW 1: BERANDA (SOCIAL MEDIA FEED) ==================== -->
    <div id="view-beranda" class="flex-1 flex flex-col">
      <!-- Top Floating Futuristic Header -->
      <header class="sticky top-0 z-30 glass-navy border-b border-white/10 px-3 pt-3 pb-2.5 space-y-2.5">
        <div class="flex items-center justify-between gap-2">
          <!-- Left: Multilayer & Multitasking Drawer Trigger -->
          <button onclick="toggleMultilayerDrawer(true)" class="p-2 rounded-xl bg-sj-navyCard border border-sj-gold/30 text-sj-gold hover:bg-sj-gold/15 transition relative" title="Menu Multilayer & Multitasking">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h10M4 18h16"/>
            </svg>
            <span class="absolute -top-1 -right-1 w-2.5 h-2.5 rounded-full bg-sj-gold animate-ping"></span>
          </button>

          <!-- Center Tabs (Original SATUJARI Terms - NO TikTok wording) -->
          <div class="flex items-center gap-3 text-xs sm:text-sm font-bold">
            <button onclick="filterFeedTab('mengikuti')" id="feed-tab-mengikuti" class="text-slate-400 hover:text-white transition pb-1">Mengikuti</button>
            <button onclick="filterFeedTab('untukmu')" id="feed-tab-untukmu" class="text-sj-gold border-b-2 border-sj-gold pb-1">Untukmu</button>
            <button onclick="filterFeedTab('sorotan')" id="feed-tab-sorotan" class="text-slate-400 hover:text-white transition pb-1">Sorotan Desa</button>
          </div>

          <!-- Right: Add Friend by Phone & Live Stream Trigger -->
          <div class="flex items-center gap-1.5">
            <button onclick="openAddFriendModal()" class="p-2 rounded-xl bg-sj-navyCard border border-white/15 text-white hover:border-sj-gold hover:text-sj-gold transition" title="Tambah Teman via No. HP">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M18 9v3m0 0v3m0-3h3m-3 0h-3m-2-5a4 4 0 11-8 0 4 4 0 018 0zM3 20a6 6 0 0112 0v1H3v-1z"/>
              </svg>
            </button>
            <button onclick="openLiveStreamModal()" class="px-2.5 py-1.5 rounded-xl bg-gradient-to-r from-rose-600 to-amber-500 text-white text-[11px] font-extrabold flex items-center gap-1 shadow-md">
              <span class="w-2 h-2 rounded-full bg-white animate-pulse"></span> LIVE
            </button>
          </div>
        </div>

        <!-- Global Search Bar (Viral Content OR Registered Phone Number) -->
        <div class="relative flex items-center gap-2">
          <div class="relative flex-1">
            <svg class="w-4 h-4 text-sj-gold absolute left-3 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/>
            </svg>
            <input id="global-social-search" type="text" oninput="handleGlobalSearch(this.value)" placeholder="Cari foto/video viral atau ketik No. HP teman (mis: 0812...)..." class="w-full bg-sj-navyLight/90 border border-white/15 rounded-xl pl-9 pr-8 py-2 text-xs text-white placeholder-slate-400 focus:outline-none focus:border-sj-gold" />
            <button onclick="clearGlobalSearch()" id="clear-search-btn" class="hidden absolute right-2.5 top-1/2 -translate-y-1/2 text-slate-400 hover:text-white text-xs">✕</button>
          </div>
        </div>

        <!-- Instant Phone / Viral Search Dropdown Result -->
        <div id="global-search-results" class="hidden bg-sj-navyCard border border-sj-gold/40 rounded-xl p-2.5 space-y-2 shadow-2xl max-h-64 overflow-y-auto"></div>
      </header>

      <!-- Mini Social Dashboard Card (Cover Photo, Avatar, Followers, Following, Likes) -->
      <section class="mx-3 mt-3 rounded-2xl overflow-hidden border border-sj-gold/25 bg-sj-navyLight shadow-lg">
        <div id="mini-cover-bg" class="h-20 bg-cover bg-center relative" style="background-image: linear-gradient(to right, rgba(11,19,43,0.5), rgba(245,183,0,0.25)), url('https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=900&q=80');">
          <button onclick="switchMainTab('profil')" class="absolute top-2 right-2 px-2.5 py-1 rounded-lg bg-black/55 backdrop-blur-md text-[10px] font-semibold text-sj-gold border border-sj-gold/40 hover:bg-black/75">
            Ubah Latar & Profil
          </button>
          <div class="absolute bottom-1.5 left-24 flex items-center gap-1.5">
            <span id="mini-role-tag" class="px-2 py-0.5 rounded-full bg-sj-gold text-sj-navy text-[10px] font-extrabold">USER</span>
            <span id="mini-verified-tag" class="px-2 py-0.5 rounded-full bg-sky-500/20 border border-sky-400/50 text-sky-300 text-[10px] font-bold">✓ Terverifikasi</span>
          </div>
        </div>
        <div class="px-3 pb-3 pt-1.5 flex items-center justify-between gap-2 relative">
          <div class="flex items-center gap-2.5">
            <img id="mini-avatar-img" src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=200&q=80" alt="Avatar" class="w-14 h-14 rounded-2xl object-cover border-2 border-sj-gold -mt-8 bg-sj-navy shadow-md" />
            <div>
              <h2 id="mini-user-name" class="text-sm font-extrabold text-white leading-tight">Gagan Abdul Gani, S.E.</h2>
              <p id="mini-user-phone" class="text-[11px] text-slate-400">081211112222 • Mekarjaya, Sukaluyu</p>
            </div>
          </div>
          <!-- Follower / Following / Like Stats -->
          <div class="flex items-center gap-3 text-center">
            <div>
              <div id="mini-stat-followers" class="text-xs font-extrabold text-sj-gold">1.420</div>
              <div class="text-[9px] text-slate-400">Follower</div>
            </div>
            <div>
              <div id="mini-stat-following" class="text-xs font-extrabold text-white">318</div>
              <div class="text-[9px] text-slate-400">Following</div>
            </div>
            <div>
              <div id="mini-stat-likes" class="text-xs font-extrabold text-rose-400">9.850</div>
              <div class="text-[9px] text-slate-400">Like</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Jari Story Strip (Photo & Short Video Stories) -->
      <section class="px-3 pt-3 pb-2">
        <div class="flex items-center justify-between mb-2">
          <span class="text-[11px] font-bold text-slate-300 uppercase tracking-wider">Jari Story Desa & Kreator</span>
          <button onclick="openUploadModal('story')" class="text-[11px] text-sj-gold font-bold">+ Buat Story</button>
        </div>
        <div id="jari-story-list" class="flex items-center gap-3 overflow-x-auto no-scrollbar pb-1">
          <!-- Rendered dynamically -->
        </div>
      </section>

      <!-- Vertical Social Feed Stream -->
      <main id="social-feed-container" class="px-3 space-y-4 mt-1">
        <!-- Rendered dynamically -->
      </main>
    </div>

    <!-- ==================== VIEW 2: SJ SHOP (SATUJARI E-COMMERCE) ==================== -->
    <div id="view-shop" class="hidden flex-1 flex-col">
      <!-- SJ Shop Top Wallet & Quick Finance Header -->
      <header class="sticky top-0 z-30 glass-navy border-b border-white/10 px-3 pt-3 pb-3 space-y-2.5">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-2">
            <button onclick="toggleMultilayerDrawer(true)" class="p-2 rounded-xl bg-sj-navyCard border border-sj-gold/30 text-sj-gold">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h10M4 18h16"/>
              </svg>
            </button>
            <div>
              <div class="flex items-center gap-1 font-display font-extrabold text-base">
                <span class="text-sj-gold">SJ</span><span class="text-white">SHOP</span>
                <span class="text-[10px] px-1.5 py-0.5 rounded bg-sj-gold/20 text-sj-gold font-bold">E-Commerce</span>
              </div>
              <p class="text-[10px] text-slate-400">Ekonomi Digital Desa & UMKM Terintegrasi</p>
            </div>
          </div>

          <!-- Cart Button -->
          <button onclick="openCartModal()" class="relative p-2.5 rounded-xl bg-sj-navyCard border border-sj-gold/40 text-sj-gold hover:bg-sj-gold/15">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
            </svg>
            <span id="cart-badge-count" class="absolute -top-1.5 -right-1.5 w-5 h-5 rounded-full bg-sj-gold text-sj-navy text-[10px] font-extrabold flex items-center justify-center">0</span>
          </button>
        </div>

        <!-- JARI COIN Wallet Card (1 JARI COIN = Rp 1) -->
        <div class="glass-card rounded-2xl p-3 shadow-lg">
          <div class="flex items-center justify-between">
            <div>
              <div class="flex items-center gap-1.5">
                <span class="w-2 h-2 rounded-full bg-sj-gold"></span>
                <span class="text-[10px] font-bold uppercase tracking-wider text-slate-300">Saldo JARI COIN (1 Coin = Rp 1)</span>
              </div>
              <div id="shop-jaricoin-balance" class="text-xl font-display font-extrabold text-sj-gold mt-0.5">
                2.500.000 JARI COIN
              </div>
              <div id="shop-jaricoin-idr" class="text-[10px] text-slate-400">Setara Rp 2.500.000 • Terintegrasi OVO, DANA, GoPay & QRIS</div>
            </div>
            <button onclick="openJariPeduliModal()" class="px-2.5 py-2 rounded-xl bg-emerald-500/20 border border-emerald-400/40 text-emerald-300 text-[10px] font-bold text-center hover:bg-emerald-500/30 transition">
              🤝 JARI PEDULI<br><span class="text-[9px] text-emerald-200 font-normal">Donasi CSR</span>
            </button>
          </div>
          <div class="grid grid-cols-3 gap-2 mt-2.5 pt-2.5 border-t border-white/10">
            <button onclick="openWalletModal('topup')" class="py-1.5 px-2 rounded-lg bg-sj-gold text-sj-navy text-[11px] font-extrabold hover:brightness-105 transition">
              + Top-Up Coin
            </button>
            <button onclick="openWalletModal('transfer')" class="py-1.5 px-2 rounded-lg bg-sj-navyLight border border-white/15 text-white text-[11px] font-bold hover:border-sj-gold transition">
              ⇄ Transfer Teman
            </button>
            <button onclick="openWalletModal('withdraw')" class="py-1.5 px-2 rounded-lg bg-sj-navyLight border border-white/15 text-white text-[11px] font-bold hover:border-sj-gold transition">
              🏦 Tarik Bank/EW
            </button>
          </div>
        </div>

        <!-- Shop Search -->
        <div class="relative">
          <input id="shop-search-input" type="text" oninput="renderShopProducts()" placeholder="Cari jajanan, jasa tukang, hasil panen, produk desa, onderdil..." class="w-full bg-sj-navyLight border border-white/15 rounded-xl pl-9 pr-3 py-2 text-xs text-white placeholder-slate-400 focus:outline-none focus:border-sj-gold" />
          <svg class="w-4 h-4 text-sj-gold absolute left-3 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/>
          </svg>
        </div>
      </header>

      <!-- AI Advertising Digital Cinematic Promo Slider (Indonesian Models & Local Products) -->
      <section class="px-3 pt-3">
        <div id="ai-promo-banner" class="relative rounded-2xl overflow-hidden border border-sj-gold/30 h-40 shadow-xl">
          <!-- Dynamically cycled cinematic slide -->
        </div>
      </section>

      <!-- All SATUJARI Categories Grid (14 Complete Categories) -->
      <section class="px-3 pt-4">
        <div class="flex items-center justify-between mb-2.5">
          <h3 class="text-xs font-extrabold uppercase tracking-wider text-sj-gold">Kategori Layanan & Belanja SATUJARI</h3>
          <button onclick="selectShopCategory('SEMUA')" class="text-[11px] text-slate-300 hover:text-sj-gold underline">Lihat Semua</button>
        </div>
        <div id="shop-categories-grid" class="grid grid-cols-4 gap-2">
          <!-- Populated dynamically -->
        </div>
      </section>

      <!-- Special Sub-Filter Panel for JARI DESA (32 Kecamatan & All Desa/Kelurahan in Kab. Cianjur) -->
      <section id="jari-desa-filter-box" class="hidden mx-3 mt-3 p-3 rounded-2xl bg-sj-navyCard border border-sj-gold/40 space-y-2.5">
        <div class="flex items-center justify-between">
          <div>
            <h4 class="text-xs font-extrabold text-sj-gold">🏛️ JARI DESA — Kabupaten Cianjur</h4>
            <p class="text-[10px] text-slate-300">Etalase Resmi BUMDesa & KOPDES MERAH PUTIH se-Kabupaten Cianjur</p>
          </div>
          <span id="cianjur-stats-badge" class="text-[10px] px-2 py-0.5 rounded-full bg-sj-gold/20 text-sj-gold font-bold">32 Kecamatan</span>
        </div>
        <div class="grid grid-cols-2 gap-2">
          <div>
            <label class="block text-[10px] text-slate-300 mb-1">Filter Kecamatan:</label>
            <select id="shop-cianjur-kec" onchange="onShopKecamatanChange()" class="w-full bg-sj-navy border border-white/15 rounded-xl px-2.5 py-2 text-xs text-white focus:border-sj-gold focus:outline-none"></select>
          </div>
          <div>
            <label class="block text-[10px] text-slate-300 mb-1">Filter Desa / Kelurahan:</label>
            <select id="shop-cianjur-desa" onchange="renderShopProducts()" class="w-full bg-sj-navy border border-white/15 rounded-xl px-2.5 py-2 text-xs text-white focus:border-sj-gold focus:outline-none"></select>
          </div>
        </div>
      </section>

      <!-- Special Sub-Filter Panel for JARI TUKANG -->
      <section id="jari-tukang-filter-box" class="hidden mx-3 mt-3 p-3 rounded-2xl bg-sj-navyCard border border-emerald-400/35 space-y-2">
        <h4 class="text-xs font-extrabold text-emerald-400">🛠️ Direktori Mitra JARI TUKANG Terverifikasi</h4>
        <div id="tukang-specialties-chips" class="flex flex-wrap gap-1.5"></div>
      </section>

      <!-- Special Real-Time Harvest Banner for JARI PANEN -->
      <section id="jari-panen-filter-box" class="hidden mx-3 mt-3 p-3 rounded-2xl bg-sj-navyCard border border-amber-400/35 space-y-2">
        <div class="flex items-center justify-between">
          <h4 class="text-xs font-extrabold text-amber-300">🌾 Jadwal Panen Real-Time BUMDesa & KOPDES</h4>
          <span class="text-[10px] px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 font-bold">● LIVE PANEN</span>
        </div>
        <div class="grid grid-cols-2 gap-2 text-[10px]">
          <div class="p-2 rounded-xl bg-sj-navy/80 border border-white/10">
            <div class="font-bold text-white">Desa Mekarjaya, Sukaluyu</div>
            <div class="text-sj-gold">Padi Pandanwangi & Jagung Hibrida</div>
            <div class="text-slate-400">Estimasi: 18 Ton • Siap PO</div>
          </div>
          <div class="p-2 rounded-xl bg-sj-navy/80 border border-white/10">
            <div class="font-bold text-white">Desa Cimacan, Cipanas</div>
            <div class="text-sj-gold">Sayuran Organik & Stroberi</div>
            <div class="text-slate-400">Estimasi: 4,5 Ton • Panen Hari Ini</div>
          </div>
        </div>
      </section>

      <!-- Product / Service Marketplace Grid -->
      <section class="px-3 pt-4 pb-6">
        <div class="flex items-center justify-between mb-3">
          <div>
            <h3 id="active-shop-cat-title" class="text-sm font-extrabold text-white">Semua Etalase Unggulan</h3>
            <p id="active-shop-cat-sub" class="text-[10px] text-slate-400">Produk & Jasa Terverifikasi dengan Jaminan Escrow SATUJARI</p>
          </div>
          <span id="product-count-label" class="text-[11px] font-bold text-sj-gold">0 Item</span>
        </div>

        <div id="shop-products-grid" class="grid grid-cols-2 gap-3">
          <!-- Product cards rendered dynamically -->
        </div>
      </section>
    </div>

    <!-- ==================== VIEW 3: PESAN (INBOX, CHAT & JARI PEDULI RECEIPTS) ==================== -->
    <div id="view-pesan" class="hidden flex-1 flex-col">
      <header class="sticky top-0 z-30 glass-navy border-b border-white/10 px-4 py-3.5 flex items-center justify-between">
        <div>
          <h2 class="text-base font-display font-extrabold text-white">Kotak Pesan & Notifikasi</h2>
          <p class="text-[11px] text-slate-400">Chat Sosial, Pesanan, & Apresiasi Donasi JARI PEDULI</p>
        </div>
        <span id="unread-msg-badge" class="px-2.5 py-1 rounded-full bg-sj-gold text-sj-navy text-xs font-extrabold">2 Baru</span>
      </header>

      <div id="messages-list-container" class="p-3 space-y-2.5">
        <!-- Rendered dynamically -->
      </div>
    </div>

    <!-- ==================== VIEW 4: PROFIL & MERCHANT/MASTER MANAGEMENT ==================== -->
    <div id="view-profil" class="hidden flex-1 flex-col">
      <!-- Editable Cover Background -->
      <div id="profile-cover-banner" class="h-36 bg-cover bg-center relative" style="background-image: linear-gradient(to bottom, rgba(11,19,43,0.3), rgba(11,19,43,0.95)), url('https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=900&q=80');">
        <button onclick="openEditProfileModal()" class="absolute top-3 right-3 px-3 py-1.5 rounded-xl bg-black/60 backdrop-blur-md border border-sj-gold/50 text-sj-gold text-xs font-bold hover:bg-black/80">
          ✎ Edit Profil & Latar
        </button>
        <button onclick="toggleMultilayerDrawer(true)" class="absolute top-3 left-3 p-2 rounded-xl bg-black/60 backdrop-blur-md border border-white/20 text-white">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h10M4 18h16"/>
          </svg>
        </button>
      </div>

      <div class="px-4 pb-6 -mt-12 relative z-10 space-y-4">
        <!-- Profile Identity Card -->
        <div class="flex items-end justify-between">
          <div class="flex items-end gap-3">
            <img id="profile-main-avatar" src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=200&q=80" alt="Profil" class="w-20 h-20 rounded-2xl object-cover border-2 border-sj-gold bg-sj-navy shadow-xl" />
            <div class="pb-1">
              <div class="flex items-center gap-1.5 flex-wrap">
                <h2 id="profile-display-name" class="text-base font-extrabold text-white">Gagan Abdul Gani, S.E.</h2>
                <span id="profile-verified-badge" class="px-2 py-0.5 rounded-full bg-sky-500/20 border border-sky-400/50 text-sky-300 text-[10px] font-bold">✓ Terverifikasi</span>
              </div>
              <p id="profile-phone-loc" class="text-xs text-slate-400">081211112222 • Desa Mekarjaya, Kec. Sukaluyu</p>
              <span id="profile-entity-badge" class="inline-block mt-1 px-2 py-0.5 rounded bg-sj-gold/20 text-sj-gold text-[10px] font-bold">Founder & Otoritas Sistem</span>
            </div>
          </div>
        </div>

        <!-- Bio & Merchant Description -->
        <p id="profile-bio-text" class="text-xs text-slate-300 leading-relaxed bg-sj-navyLight/80 p-3 rounded-xl border border-white/10">
          Membangun ekonomi desa dari ujung jari. Direktur BUMDesa Remaja Juara, Desa Mekarjaya, Kecamatan Sukaluyu, Kabupaten Cianjur.
        </p>

        <!-- Social & Rating Metrics -->
        <div class="grid grid-cols-4 gap-2 bg-sj-navyLight p-3 rounded-2xl border border-white/10 text-center">
          <div>
            <div id="prof-followers" class="text-sm font-extrabold text-sj-gold">1.420</div>
            <div class="text-[10px] text-slate-400">Follower</div>
          </div>
          <div>
            <div id="prof-following" class="text-sm font-extrabold text-white">318</div>
            <div class="text-[10px] text-slate-400">Following</div>
          </div>
          <div>
            <div id="prof-likes" class="text-sm font-extrabold text-rose-400">9.850</div>
            <div class="text-[10px] text-slate-400">Like</div>
          </div>
          <div>
            <div id="prof-rating" class="text-sm font-extrabold text-amber-300">★ 4.9</div>
            <div class="text-[10px] text-slate-400">Rating Toko</div>
          </div>
        </div>

        <!-- Privacy & Account Mode Controls -->
        <div class="bg-sj-navyLight p-3.5 rounded-2xl border border-white/10 space-y-2.5">
          <div class="flex items-center justify-between">
            <div>
              <div class="text-xs font-bold text-white">Mode Privasi Akun</div>
              <div class="text-[10px] text-slate-400">Kontrol siapa yang dapat melihat profil & unggahan Anda</div>
            </div>
            <select id="profile-privacy-mode" onchange="updateAccountPrivacy(this.value)" class="bg-sj-navy border border-sj-gold/40 rounded-xl px-2.5 py-1.5 text-xs text-sj-gold font-bold focus:outline-none">
              <option value="Publik">🌐 Akun Publik</option>
              <option value="Privat">🔒 Akun Privat</option>
            </select>
          </div>
          <p class="text-[10px] text-slate-400">
            *Catatan Tata Kelola: Demi keamanan komunitas, <b>SATUJARIMASTER</b> tetap memiliki akses pengawasan atas seluruh konten yang melanggar hukum/ketentuan.
          </p>
        </div>

        <!-- Quick Role / Ecosystem Switcher inside Profile -->
        <div class="bg-sj-navyCard p-3.5 rounded-2xl border border-sj-gold/30 space-y-2.5">
          <div class="text-xs font-extrabold text-sj-gold">Bridging 3 Aplikasi Terintegrasi:</div>
          <div class="grid grid-cols-3 gap-2">
            <button onclick="quickSwitchRole('user')" class="py-2 px-2 rounded-xl bg-sj-navy border border-white/15 text-[11px] font-bold text-white hover:border-sj-gold">
              Mode User
            </button>
            <button onclick="quickSwitchRole('merchant')" class="py-2 px-2 rounded-xl bg-sj-navy border border-emerald-400/40 text-[11px] font-bold text-emerald-300 hover:bg-emerald-500/10">
              Mode Merchant
            </button>
            <button onclick="openMasterPanel()" class="py-2 px-2 rounded-xl bg-gradient-to-r from-sj-gold to-sj-goldBright text-[11px] font-extrabold text-sj-navy">
              SATUJARIMASTER
            </button>
          </div>
        </div>

        <!-- Merchant Etalase / Add Product Section (Visible for Merchant or Master) -->
        <div id="merchant-profile-tools" class="bg-sj-navyLight p-3.5 rounded-2xl border border-emerald-400/30 space-y-3">
          <div class="flex items-center justify-between">
            <div>
              <h3 class="text-xs font-extrabold text-emerald-400">Etalase Produk & Jasa Merchant</h3>
              <p class="text-[10px] text-slate-400">Maks. 10 Foto + 1 Video (60 dtk) per item • Best Selling/Service</p>
            </div>
            <button onclick="openAddProductModal()" class="px-3 py-1.5 rounded-xl bg-emerald-500 text-sj-navy text-xs font-extrabold hover:brightness-110">
              + Tambah Produk
            </button>
          </div>
          <div id="my-merchant-products-list" class="space-y-2">
            <!-- Rendered dynamically -->
          </div>
        </div>

        <!-- User's Own Posts Gallery -->
        <div>
          <h3 class="text-xs font-extrabold text-white mb-2">Unggahan Sosial Saya</h3>
          <div id="profile-posts-grid" class="grid grid-cols-2 gap-2.5">
            <!-- Rendered dynamically -->
          </div>
        </div>
      </div>
    </div>

    <!-- ==================== FIXED 5-ITEM BOTTOM NAVIGATION BAR ==================== -->
    <nav class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-lg z-40 glass-navy border-t border-white/15 px-2 py-1.5 flex items-center justify-around">
      <!-- 1. Kiri 1: Beranda -->
      <button onclick="switchMainTab('beranda')" id="nav-btn-beranda" class="nav-item flex flex-col items-center justify-center py-1 px-2 text-sj-gold">
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
          <path d="M11.47 3.84a.75.75 0 011.06 0l8.69 8.69a.75.75 0 101.06-1.06l-8.689-8.69a2.25 2.25 0 00-3.182 0l-8.69 8.69a.75.75 0 001.061 1.06l8.69-8.69z"/>
          <path d="M12 5.432l8.159 8.159c.03.03.06.058.091.086v6.198c0 1.035-.84 1.875-1.875 1.875H15a.75.75 0 01-.75-.75v-4.5a.75.75 0 00-.75-.75h-3a.75.75 0 00-.75.75V21a.75.75 0 01-.75.75H5.625a1.875 1.875 0 01-1.875-1.875v-6.198a2.29 2.29 0 00.091-.086L12 5.43z"/>
        </svg>
        <span class="text-[10px] font-bold mt-0.5">Beranda</span>
      </button>

      <!-- 2. Kiri 2: SJ Shop -->
      <button onclick="switchMainTab('shop')" id="nav-btn-shop" class="nav-item flex flex-col items-center justify-center py-1 px-2 text-slate-400 hover:text-white">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z"/>
        </svg>
        <span class="text-[10px] font-bold mt-0.5">SJ Shop</span>
      </button>

      <!-- 3. Tengah: + Upload Foto & Video -->
      <button onclick="openUploadModal('feed')" class="-mt-5 w-13 h-13 p-3 rounded-2xl bg-gradient-to-tr from-sj-goldDark via-sj-gold to-amber-300 text-sj-navy shadow-lg shadow-sj-gold/35 border-2 border-sj-navy flex items-center justify-center hover:scale-105 active:scale-95 transition" title="Unggah Foto & Video">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4"/>
        </svg>
      </button>

      <!-- 4. Kanan 2: Pesan -->
      <button onclick="switchMainTab('pesan')" id="nav-btn-pesan" class="nav-item relative flex flex-col items-center justify-center py-1 px-2 text-slate-400 hover:text-white">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z"/>
        </svg>
        <span id="nav-msg-dot" class="absolute top-1 right-2 w-2 h-2 rounded-full bg-sj-gold"></span>
        <span class="text-[10px] font-bold mt-0.5">Pesan</span>
      </button>

      <!-- 5. Kanan 1: Profil -->
      <button onclick="switchMainTab('profil')" id="nav-btn-profil" class="nav-item flex flex-col items-center justify-center py-1 px-2 text-slate-400 hover:text-white">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>
        </svg>
        <span class="text-[10px] font-bold mt-0.5">Profil</span>
      </button>
    </nav>
  </div>

  <!-- ===================================================================== -->
  <!-- 3. MULTILAYER & MULTITASKING DRAWER (LEFT SIDEBAR)                    -->
  <!-- ===================================================================== -->
  <div id="multilayer-drawer" class="hidden fixed inset-0 z-50 bg-black/70 backdrop-blur-sm flex justify-start">
    <div class="w-[84%] max-w-xs h-full bg-sj-navy border-r border-sj-gold/30 p-4 flex flex-col justify-between overflow-y-auto">
      <div class="space-y-4">
        <div class="flex items-center justify-between border-b border-white/10 pb-3">
          <div class="flex items-center gap-2">
            <div class="w-8 h-8 rounded-lg bg-sj-gold text-sj-navy font-display font-black flex items-center justify-center">1</div>
            <div>
              <div class="text-sm font-extrabold text-white">SATUJARI <span class="text-sj-gold">OS</span></div>
              <div class="text-[10px] text-slate-400">Menu Multilayer & Multitasking</div>
            </div>
          </div>
          <button onclick="toggleMultilayerDrawer(false)" class="p-1.5 rounded-lg bg-white/10 text-slate-300 hover:text-white">✕</button>
        </div>

        <!-- Active User Summary -->
        <div class="p-3 rounded-2xl bg-sj-navyCard border border-sj-gold/25">
          <div id="drawer-user-name" class="text-xs font-extrabold text-white">Gagan Abdul Gani, S.E.</div>
          <div id="drawer-user-role" class="text-[10px] text-sj-gold font-semibold mt-0.5">Founder • SATUJARIMASTER</div>
          <div class="mt-2 pt-2 border-t border-white/10 flex items-center justify-between text-[11px]">
            <span class="text-slate-400">JARI COIN:</span>
            <span id="drawer-coin-balance" class="font-extrabold text-sj-gold">2.500.000</span>
          </div>
        </div>

        <!-- Multilayer Menu Items -->
        <div class="space-y-1.5 text-xs">
          <button onclick="toggleMultilayerDrawer(false); switchMainTab('beranda')" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl hover:bg-white/10 text-left text-white font-semibold">
            <span>🏠</span> Beranda Sosial Media
          </button>
          <button onclick="toggleMultilayerDrawer(false); switchMainTab('shop')" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl hover:bg-white/10 text-left text-white font-semibold">
            <span>🛍️</span> SJ Shop (E-Commerce & Jasa)
          </button>
          <button onclick="toggleMultilayerDrawer(false); openWalletModal('topup')" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl hover:bg-white/10 text-left text-sj-gold font-bold">
            <span>🪙</span> Dompet JARI COIN (Top-Up/Tarik)
          </button>
          <button onclick="toggleMultilayerDrawer(false); openJariPeduliModal()" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl hover:bg-white/10 text-left text-emerald-300 font-bold">
            <span>🤝</span> JARI PEDULI (CSR & Donasi)
          </button>
          <button onclick="toggleMultilayerDrawer(false); openLiveStreamModal()" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl hover:bg-white/10 text-left text-rose-300 font-semibold">
            <span>📡</span> Live Stream & Keranjang Biru
          </button>
          <button onclick="toggleMultilayerDrawer(false); openAddFriendModal()" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl hover:bg-white/10 text-left text-white font-semibold">
            <span>📲</span> Cari Teman via Nomor HP
          </button>
          <button onclick="toggleMultilayerDrawer(false); switchMainTab('profil')" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl hover:bg-white/10 text-left text-white font-semibold">
            <span>⚙️</span> Pengaturan Akun & Privasi
          </button>
          <button onclick="toggleMultilayerDrawer(false); openUserAgreementModal()" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl hover:bg-white/10 text-left text-slate-300 font-semibold">
            <span>⚖️</span> Regulasi, Escrow & User Agreement
          </button>
          <button onclick="toggleMultilayerDrawer(false); openMasterPanel()" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl bg-sj-gold/15 border border-sj-gold/40 text-left text-sj-gold font-extrabold">
            <span>🛡️</span> Panel SATUJARIMASTER
          </button>
        </div>
      </div>

      <button onclick="logoutApp()" class="w-full py-2.5 rounded-xl bg-rose-600/20 border border-rose-500/40 text-rose-300 text-xs font-extrabold hover:bg-rose-600/30 transition">
        ⎋ Keluar (Log Out ke Layar Awal)
      </button>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- 4. MODALS (BIOMETRIC, UPLOAD, LIVE+BLUE CART, WALLET, CART, MASTER)   -->
  <!-- ===================================================================== -->

  <!-- A. BIOMETRIC LOGIN MODAL -->
  <div id="biometric-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-md flex items-center justify-center p-4">
    <div class="w-full max-w-xs bg-sj-navy border border-sj-gold/50 rounded-3xl p-6 text-center space-y-4">
      <h3 class="text-base font-extrabold text-white">Autentikasi Biometrik</h3>
      <p class="text-xs text-slate-300">Pindai Sidik Jari atau Face ID perangkat Anda untuk masuk aman ke SATUJARI</p>
      <div class="relative w-28 h-28 mx-auto rounded-2xl bg-sj-navyCard border-2 border-sj-gold flex items-center justify-center overflow-hidden">
        <div class="bio-scan-line absolute left-0 right-0 h-1 bg-sj-gold shadow-[0_0_12px_#F5B700]"></div>
        <svg class="w-16 h-16 text-sj-gold" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M7.864 4.243A7.5 7.5 0 0119.5 10.5c0 2.92-.556 5.709-1.568 8.268M5.742 6.364A7.465 7.465 0 004.5 10.5a7.464 7.464 0 01-1.15 3.993m1.989 3.559A11.209 11.209 0 008.25 10.5a3.75 3.75 0 117.5 0c0 .527-.021 1.049-.064 1.565M12 10.5a14.94 14.94 0 01-3.6 9.75m6.633-4.596a18.666 18.666 0 01-2.485 5.33" />
        </svg>
      </div>
      <div id="bio-status-text" class="text-xs font-bold text-sj-gold">Memverifikasi identitas biometrik...</div>
      <button onclick="closeModal('biometric-modal')" class="w-full py-2 rounded-xl bg-white/10 text-xs text-slate-300">Batal</button>
    </div>
  </div>

  <!-- B. ADD FRIEND BY PHONE NUMBER MODAL -->
  <div id="add-friend-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-md bg-sj-navy border border-sj-gold/40 rounded-3xl p-5 space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-sm font-extrabold text-sj-gold">📲 Tambah Teman via Nomor HP</h3>
        <button onclick="closeModal('add-friend-modal')" class="text-slate-400 hover:text-white">✕</button>
      </div>
      <p class="text-[11px] text-slate-300">Masukkan Nomor HP teman yang sudah terdaftar di SATUJARI untuk berteman, mengikuti, dan berinteraksi.</p>
      <div class="flex gap-2">
        <input id="friend-phone-input" type="tel" oninput="searchFriendByPhone(this.value)" placeholder="Ketik No. HP (contoh: 0812, 0813, 0857...)" class="flex-1 bg-sj-navyLight border border-white/15 rounded-xl px-3.5 py-2.5 text-xs text-white focus:border-sj-gold focus:outline-none" />
      </div>
      <div id="friend-phone-results" class="space-y-2 max-h-64 overflow-y-auto">
        <!-- Populated dynamically -->
      </div>
    </div>
  </div>

  <!-- C. UPLOAD PHOTO / VIDEO / STORY MODAL -->
  <div id="upload-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-md bg-sj-navy border border-sj-gold/40 rounded-3xl p-5 space-y-3.5 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between">
        <h3 class="text-sm font-extrabold text-sj-gold">✨ Studio Unggah SATUJARI</h3>
        <button onclick="closeModal('upload-modal')" class="text-slate-400 hover:text-white">✕</button>
      </div>

      <div class="grid grid-cols-2 gap-2">
        <button type="button" id="up-mode-feed" onclick="setUploadTarget('feed')" class="py-2 rounded-xl bg-sj-gold text-sj-navy text-xs font-extrabold">Beranda Sosial</button>
        <button type="button" id="up-mode-story" onclick="setUploadTarget('story')" class="py-2 rounded-xl bg-sj-navyLight text-slate-300 text-xs font-bold">Jari Story (24 Jam)</button>
      </div>

      <div>
        <label class="block text-[11px] text-slate-300 mb-1">Jenis Media & Preset Visual Ultra HD:</label>
        <select id="upload-media-preset" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:border-sj-gold focus:outline-none">
          <option value="https://images.unsplash.com/photo-1586771107445-d3ca888129ff?auto=format&fit=crop&w=900&q=85">🌾 Video Panen Padi Pandanwangi Cianjur (HD)</option>
          <option value="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=900&q=85">🍢 Kuliner UMKM Senam Jari & Jajanan Desa</option>
          <option value="https://images.unsplash.com/photo-1581092921461-eab62e97a780?auto=format&fit=crop&w=900&q=85">🛠️ Dokumentasi Layanan Jari Tukang Profesional</option>
          <option value="https://images.unsplash.com/photo-1523275335684-37898b6baf30?auto=format&fit=crop&w=900&q=85">⌚ Showcase Produk Fashion & Aksesoris Lokal</option>
        </select>
      </div>

      <div class="grid grid-cols-2 gap-2">
        <div>
          <label class="block text-[11px] text-slate-300 mb-1">Filter Fotografi:</label>
          <select id="upload-filter" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-2.5 py-2 text-xs text-white">
            <option value="none">Original Ultra HD</option>
            <option value="contrast(1.12) saturate(1.2)">Sinematik Emas</option>
            <option value="brightness(1.08) contrast(1.05)">Cerah Alami</option>
            <option value="sepia(0.25) contrast(1.1)">Hangat Nusantara</option>
          </select>
        </div>
        <div>
          <label class="block text-[11px] text-slate-300 mb-1">Musik Latar:</label>
          <select id="upload-music" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-2.5 py-2 text-xs text-white">
            <option>🎵 Kecapi Suling Cianjuran Modern</option>
            <option>🎵 Semangat UMKM Bangkit</option>
            <option>🎵 Nada Nusantara Futuristik</option>
            <option>🔇 Suara Asli Video</option>
          </select>
        </div>
      </div>

      <div>
        <label class="block text-[11px] text-slate-300 mb-1">Caption / Cerita Unggahan:</label>
        <textarea id="upload-caption" rows="2" placeholder="Bagikan aktivitas, promosi produk UMKM, atau kabar desa..." class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:border-sj-gold focus:outline-none"></textarea>
      </div>

      <div class="grid grid-cols-2 gap-2">
        <div>
          <label class="block text-[11px] text-slate-300 mb-1">Visibilitas Privasi:</label>
          <select id="upload-visibility" class="w-full bg-sj-navyLight border border-sj-gold/40 rounded-xl px-2.5 py-2 text-xs text-sj-gold font-bold">
            <option value="Publik">🌐 Publik (Semua)</option>
            <option value="Pengikut">👥 Pengikut Saja</option>
            <option value="Orang Tertentu">🎯 Orang Tertentu</option>
            <option value="Hanya Saya">🔒 Hanya Saya</option>
          </select>
        </div>
        <div>
          <label class="block text-[11px] text-slate-300 mb-1">Tautkan Produk Etalase:</label>
          <select id="upload-product-link" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-2.5 py-2 text-xs text-white">
            <option value="">Tanpa Tautan Produk</option>
          </select>
        </div>
      </div>

      <button onclick="submitNewPost()" class="w-full py-3 rounded-xl bg-gradient-to-r from-sj-gold to-sj-goldBright text-sj-navy font-extrabold text-xs shadow-lg">
        Publikasikan Sekarang
      </button>
    </div>
  </div>

  <!-- D. LIVE STREAM & KERANJANG BIRU MODAL -->
  <div id="livestream-modal" class="hidden fixed inset-0 z-50 bg-black flex flex-col justify-between max-w-lg mx-auto">
    <!-- Simulated Fullscreen Live Video Background -->
    <div class="absolute inset-0 bg-cover bg-center" style="background-image: linear-gradient(to bottom, rgba(11,19,43,0.75), rgba(11,19,43,0.2), rgba(11,19,43,0.92)), url('https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?auto=format&fit=crop&w=900&q=85');"></div>

    <!-- Top Live Header -->
    <div class="relative z-10 p-4 flex items-center justify-between">
      <div class="flex items-center gap-2.5 bg-black/55 backdrop-blur-md px-3 py-1.5 rounded-full border border-white/15">
        <span class="w-2.5 h-2.5 rounded-full bg-rose-500 animate-ping"></span>
        <div>
          <div class="text-xs font-extrabold text-white">BUMDesa Remaja Juara LIVE</div>
          <div class="text-[10px] text-sj-gold">1.284 Penonton • Desa Mekarjaya</div>
        </div>
      </div>
      <button onclick="closeModal('livestream-modal')" class="px-3 py-1.5 rounded-full bg-black/60 text-white text-xs font-bold border border-white/20">Tutup Live ✕</button>
    </div>

    <!-- Live Activation Requirement Info Banner -->
    <div class="relative z-10 mx-4 p-3 rounded-2xl glass-navy border border-sj-gold/40 text-xs space-y-1.5">
      <div class="flex items-center justify-between">
        <span class="font-extrabold text-sj-gold">Status Fitur Live & Afiliasi Anda:</span>
        <span id="live-eligibility-badge" class="px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 text-[10px] font-bold">Aktif Terverifikasi</span>
      </div>
      <p class="text-[11px] text-slate-300">
        Syarat aktivasi Live Stream Merchant/Afiliator: minimal <b>1.000 Follower</b> ATAU aktivasi instan <b>500.000 JARI COIN</b> dengan persetujuan <b>SATUJARIMASTER</b>.
      </p>
      <button onclick="activateLiveWithCoin()" class="px-3 py-1.5 rounded-lg bg-sj-gold text-sj-navy text-[11px] font-extrabold">
        Aktivasi Instan (500.000 JARI COIN)
      </button>
    </div>

    <!-- Bottom Live Controls + KERANJANG BIRU (Bottom-Left) -->
    <div class="relative z-10 p-4 space-y-3">
      <!-- Live Chat Stream -->
      <div class="space-y-1.5 max-h-32 overflow-y-auto text-xs">
        <div class="bg-black/45 px-3 py-1 rounded-xl w-fit"><span class="text-sj-gold font-bold">Teh Neng (Cianjur):</span> Beras Pandanwangi Mekarjaya ready kirim hari ini?</div>
        <div class="bg-black/45 px-3 py-1 rounded-xl w-fit"><span class="text-emerald-300 font-bold">Kang Deden:</span> Mantap BUMDesa Remaja Juara! Cek Keranjang Biru ya guys 👇</div>
      </div>

      <div class="flex items-center justify-between gap-3">
        <!-- KERANJANG BIRU BUTTON (Bottom-Left of Live Screen) -->
        <button onclick="toggleBlueCartDrawer(true)" class="flex items-center gap-2.5 px-4 py-3 rounded-2xl bg-gradient-to-r from-blue-600 to-sky-500 text-white font-extrabold text-xs shadow-lg shadow-blue-600/40 border border-sky-300/50 animate-bounce">
          <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
            <path d="M2.25 2.25a.75.75 0 000 1.5h1.386c.17 0 .318.114.362.278l2.558 9.592a3.752 3.752 0 00-2.806 3.63c0 .414.336.75.75.75h15.75a.75.75 0 000-1.5H5.378A2.25 2.25 0 017.5 15h11.218a.75.75 0 00.674-.421 60.358 60.358 0 002.96-7.228.75.75 0 00-.525-.965A60.864 60.864 0 005.68 4.509l-.232-.867A1.875 1.875 0 003.636 2.25H2.25z"/>
          </svg>
          <span>KERANJANG BIRU (4)</span>
        </button>

        <button onclick="showToast('❤️ Anda mengirim apresiasi ke siaran Live!')" class="p-3 rounded-2xl bg-rose-600/80 text-white font-bold text-xs">
          ❤️ Apresiasi
        </button>
      </div>
    </div>

    <!-- KERANJANG BIRU DRAWER INSIDE LIVE -->
    <div id="blue-cart-drawer" class="hidden absolute inset-x-0 bottom-0 z-20 bg-sj-navy border-t-2 border-sky-400 rounded-t-3xl p-4 space-y-3 max-h-[72vh] overflow-y-auto">
      <div class="flex items-center justify-between">
        <div>
          <h4 class="text-sm font-extrabold text-sky-400">🛒 Etalase KERANJANG BIRU Live</h4>
          <p class="text-[10px] text-slate-300">Maks. 5 Foto Ultra HD Realistis + 1 Video 39 Detik per Produk</p>
        </div>
        <button onclick="toggleBlueCartDrawer(false)" class="px-2.5 py-1 rounded-lg bg-white/10 text-xs">Tutup</button>
      </div>
      <div id="blue-cart-items-list" class="space-y-2.5"></div>
    </div>
  </div>

  <!-- E. PRODUCT DETAIL MODAL (10 PHOTOS + 60s VIDEO + MERCHANT RATING + REVIEWS) -->
  <div id="product-detail-modal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-sm flex items-center justify-center p-3">
    <div id="product-detail-content" class="w-full max-w-md bg-sj-navy border border-sj-gold/40 rounded-3xl overflow-hidden max-h-[92vh] overflow-y-auto">
      <!-- Rendered dynamically -->
    </div>
  </div>

  <!-- F. CART & CHECKOUT MODAL (DELIVERY OPTIONS + PAYMENT + COMMISSION CALCULATION WITH ONGKIR) -->
  <div id="cart-modal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-sm flex items-center justify-center p-3">
    <div class="w-full max-w-md bg-sj-navy border border-sj-gold/40 rounded-3xl p-5 space-y-4 max-h-[92vh] overflow-y-auto">
      <div class="flex items-center justify-between border-b border-white/10 pb-3">
        <h3 class="text-base font-extrabold text-sj-gold">🛒 Keranjang & Pembayaran SATUJARI</h3>
        <button onclick="closeModal('cart-modal')" class="text-slate-400 hover:text-white">✕</button>
      </div>

      <div id="cart-items-container" class="space-y-2.5">
        <!-- Rendered dynamically -->
      </div>

      <!-- Delivery Service Selection -->
      <div class="space-y-2 bg-sj-navyLight p-3 rounded-2xl border border-white/10">
        <label class="block text-xs font-extrabold text-white">1. Pilih Jasa Pengantaran:</label>
        <select id="checkout-courier" onchange="recalculateCheckout()" class="w-full bg-sj-navy border border-white/15 rounded-xl px-3 py-2 text-xs text-white focus:border-sj-gold focus:outline-none">
          <option value="10000|Ojek Lokal / Pangkalan Rekanan (Instan Sameday)">🛵 Ojek Lokal / Pangkalan Rekanan (Instan) — Rp 10.000</option>
          <option value="15000|GrabExpress Instan (Sameday)">🟢 GrabExpress Instan (Sameday) — Rp 15.000</option>
          <option value="15000|GoSend Instan (Sameday)">🟢 GoSend Instan (Sameday) — Rp 15.000</option>
          <option value="12000|J&T Express Reguler">📦 J&T Express Reguler — Rp 12.000</option>
          <option value="13000|JNE Reguler">📦 JNE Reguler — Rp 13.000</option>
          <option value="12500|TIKI Reguler">📦 TIKI Reguler — Rp 12.500</option>
          <option value="11500|Ninja Xpress">📦 Ninja Xpress — Rp 11.500</option>
          <option value="11000|SiCepat / Pos Indonesia">📦 SiCepat / Pos Indonesia — Rp 11.000</option>
        </select>
      </div>

      <!-- Payment Method Selection -->
      <div class="space-y-2 bg-sj-navyLight p-3 rounded-2xl border border-white/10">
        <label class="block text-xs font-extrabold text-white">2. Pilih Metode Pembayaran:</label>
        <select id="checkout-payment" class="w-full bg-sj-navy border border-sj-gold/40 rounded-xl px-3 py-2 text-xs text-sj-gold font-bold focus:outline-none">
          <option value="JARI COIN">🪙 Saldo JARI COIN (Otomatis Potong Saldo)</option>
          <option value="QRIS">📱 QRIS Nasional (Instant Scan)</option>
          <option value="E-Wallet (OVO / DANA / GoPay)">💳 E-Wallet (OVO / DANA / GoPay)</option>
          <option value="Transfer Bank (BRI/BNI/Mandiri/BCA/BJB)">🏦 Virtual Account Bank (BRI, BNI, Mandiri, BCA, BJB)</option>
          <option value="COD (Bayar di Tempat)">💵 COD (Cash on Delivery)</option>
        </select>
      </div>

      <!-- Transparent Commission & JARI PEDULI Breakdown (Calculated INCLUDING Ongkir!) -->
      <div id="checkout-summary-box" class="bg-sj-navyCard p-3.5 rounded-2xl border border-sj-gold/30 space-y-1.5 text-xs">
        <!-- Rendered dynamically -->
      </div>

      <button onclick="processCheckout()" class="w-full py-3.5 rounded-xl bg-gradient-to-r from-sj-gold to-sj-goldBright text-sj-navy font-extrabold text-sm shadow-lg shadow-sj-gold/25 hover:brightness-105 transition">
        Konfirmasi & Bayar Sekarang
      </button>
    </div>
  </div>

  <!-- G. JARI COIN WALLET MODAL (TOP-UP / TRANSFER / WITHDRAW) -->
  <div id="wallet-modal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-md bg-sj-navy border border-sj-gold/40 rounded-3xl p-5 space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-extrabold text-sj-gold">🪙 Dompet JARI COIN (1 Coin = Rp 1)</h3>
        <button onclick="closeModal('wallet-modal')" class="text-slate-400 hover:text-white">✕</button>
      </div>

      <div class="grid grid-cols-3 gap-1.5 bg-sj-navyLight p-1 rounded-xl">
        <button id="wtab-topup" onclick="switchWalletTab('topup')" class="py-2 rounded-lg bg-sj-gold text-sj-navy text-xs font-extrabold">Top-Up</button>
        <button id="wtab-transfer" onclick="switchWalletTab('transfer')" class="py-2 rounded-lg text-slate-300 text-xs font-bold">Transfer</button>
        <button id="wtab-withdraw" onclick="switchWalletTab('withdraw')" class="py-2 rounded-lg text-slate-300 text-xs font-bold">Konversi Bank</button>
      </div>

      <!-- Top-up Form -->
      <div id="wallet-form-topup" class="space-y-3">
        <div>
          <label class="block text-xs text-slate-300 mb-1">Metode Top-Up Payment Gateway:</label>
          <select id="topup-method" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white">
            <option>QRIS Nasional (Semua Bank & E-Wallet)</option>
            <option>DANA (Terintegrasi Langsung)</option>
            <option>OVO (Terintegrasi Langsung)</option>
            <option>GoPay (Terintegrasi Langsung)</option>
          </select>
        </div>
        <div>
          <label class="block text-xs text-slate-300 mb-1">Nominal Top-Up JARI COIN (Rp):</label>
          <input id="topup-amount" type="number" value="100000" min="10000" step="10000" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2.5 text-sm font-bold text-sj-gold" />
        </div>
        <button onclick="executeWalletTopup()" class="w-full py-3 rounded-xl bg-sj-gold text-sj-navy font-extrabold text-xs">Top-Up Saldo JARI COIN</button>
      </div>

      <!-- Transfer Form -->
      <div id="wallet-form-transfer" class="hidden space-y-3">
        <div>
          <label class="block text-xs text-slate-300 mb-1">Nomor HP Penerima Terdaftar:</label>
          <input id="transfer-phone" type="tel" value="081322223333" placeholder="08xxxxxxxxxx" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
        <div>
          <label class="block text-xs text-slate-300 mb-1">Jumlah Transfer JARI COIN:</label>
          <input id="transfer-amount" type="number" value="50000" min="1000" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2.5 text-sm font-bold text-sj-gold" />
        </div>
        <button onclick="executeWalletTransfer()" class="w-full py-3 rounded-xl bg-sj-gold text-sj-navy font-extrabold text-xs">Kirim JARI COIN Sekarang</button>
      </div>

      <!-- Withdraw / Convert Form -->
      <div id="wallet-form-withdraw" class="hidden space-y-3">
        <div>
          <label class="block text-xs text-slate-300 mb-1">Bank / E-Wallet Tujuan Konversi:</label>
          <select id="withdraw-bank" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white">
            <option>Bank BRI</option>
            <option>Bank BNI</option>
            <option>Bank Mandiri</option>
            <option>Bank BCA</option>
            <option>Bank BJB (Bank Jabar Banten)</option>
            <option>E-Wallet DANA</option>
            <option>E-Wallet OVO</option>
            <option>E-Wallet GoPay</option>
          </select>
        </div>
        <div>
          <label class="block text-xs text-slate-300 mb-1">Nomor Rekening / Nomor E-Wallet Tujuan:</label>
          <input id="withdraw-account" type="text" placeholder="Masukkan nomor rekening tujuan" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
        <div>
          <label class="block text-xs text-slate-300 mb-1">Nominal Konversi (JARI COIN -> Rupiah):</label>
          <input id="withdraw-amount" type="number" value="100000" min="10000" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2.5 text-sm font-bold text-sj-gold" />
        </div>
        <button onclick="executeWalletWithdraw()" class="w-full py-3 rounded-xl bg-sj-gold text-sj-navy font-extrabold text-xs">Konversi & Cairkan ke Rekening</button>
      </div>
    </div>
  </div>

  <!-- H. JARI PEDULI MODAL (SOCIAL CSR DONATION - HIDDEN PUBLIC BALANCE + AUTO THANK YOU MESSAGE) -->
  <div id="jari-peduli-modal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-md bg-sj-navy border border-emerald-400/50 rounded-3xl p-5 space-y-4">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl">🤝</span>
          <div>
            <h3 class="text-base font-extrabold text-emerald-300">JARI PEDULI — Dompet Sosial CSR</h3>
            <p class="text-[10px] text-slate-300">2,5% dari setiap transaksi + donasi sukarela untuk sesama</p>
          </div>
        </div>
        <button onclick="closeModal('jari-peduli-modal')" class="text-slate-400 hover:text-white">✕</button>
      </div>

      <!-- Confidential Balance Notice -->
      <div class="p-3.5 rounded-2xl bg-emerald-950/60 border border-emerald-400/30 space-y-1">
        <div class="text-[11px] font-bold text-emerald-300">🔒 Akumulasi Dana Sosial Terlindungi</div>
        <p class="text-[11px] text-slate-300 leading-relaxed">
          Untuk menjaga kerahasiaan dan integritas penyaluran bulanan oleh Tim Pengembang & Relawan SATUJARI PEDULI, nominal total saldo donasi <b>tidak ditampilkan secara publik</b> dan hanya dapat diaudit oleh <b>SATUJARIMASTER</b>.
        </p>
      </div>

      <div>
        <label class="block text-xs font-bold text-white mb-1.5">Nominal Donasi (Mulai 100 JARI COIN - Tak Terbatas):</label>
        <div class="grid grid-cols-4 gap-2 mb-2">
          <button type="button" onclick="document.getElementById('donasi-amount').value=100" class="py-1.5 rounded-lg bg-sj-navyLight border border-white/15 text-xs font-bold text-emerald-300">100</button>
          <button type="button" onclick="document.getElementById('donasi-amount').value=5000" class="py-1.5 rounded-lg bg-sj-navyLight border border-white/15 text-xs font-bold text-emerald-300">5.000</button>
          <button type="button" onclick="document.getElementById('donasi-amount').value=25000" class="py-1.5 rounded-lg bg-sj-navyLight border border-white/15 text-xs font-bold text-emerald-300">25.000</button>
          <button type="button" onclick="document.getElementById('donasi-amount').value=100000" class="py-1.5 rounded-lg bg-sj-navyLight border border-white/15 text-xs font-bold text-emerald-300">100.000</button>
        </div>
        <input id="donasi-amount" type="number" min="100" value="10000" class="w-full bg-sj-navyLight border border-emerald-400/40 rounded-xl px-3.5 py-2.5 text-sm font-extrabold text-emerald-300 focus:outline-none" />
      </div>

      <button onclick="submitJariPeduliDonation()" class="w-full py-3 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-400 text-sj-navy font-extrabold text-xs shadow-lg">
        Kirim Donasi JARI PEDULI Sekarang
      </button>
    </div>
  </div>

  <!-- I. SATUJARIMASTER PANEL (FOUNDER FULL CONTROL & AUDIT SYSTEM) -->
  <div id="master-panel-modal" class="hidden fixed inset-0 z-50 bg-black/90 backdrop-blur-md flex items-center justify-center p-2 sm:p-4">
    <div class="w-full max-w-2xl bg-sj-navy border-2 border-sj-gold rounded-3xl p-4 sm:p-6 space-y-4 max-h-[94vh] overflow-y-auto">
      <div class="flex items-center justify-between border-b border-sj-gold/30 pb-3">
        <div>
          <div class="flex items-center gap-2">
            <span class="px-2 py-0.5 rounded bg-sj-gold text-sj-navy text-[10px] font-black">OTORITAS MUTLAK SISTEM</span>
            <h3 class="text-base font-display font-extrabold text-white">SATUJARIMASTER Control Center</h3>
          </div>
          <p class="text-[11px] text-slate-300 mt-0.5">Pemegang Otoritas: <b class="text-sj-gold">Gagan Abdul Gani, S.E.</b> • Bridging Real-Time User & Merchant</p>
        </div>
        <button onclick="closeModal('master-panel-modal')" class="px-3 py-1.5 rounded-xl bg-white/10 text-xs font-bold text-white">Tutup ✕</button>
      </div>

      <!-- Master KPI Cards (Including Confidential JARI PEDULI Balance!) -->
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
        <div class="p-3.5 rounded-2xl bg-emerald-950/70 border border-emerald-400/40">
          <div class="text-[10px] font-bold text-emerald-300 uppercase">🔒 Dompet Rahasia JARI PEDULI</div>
          <div id="master-jaripeduli-total" class="text-lg font-display font-extrabold text-white mt-1">Rp 1.485.000</div>
          <div class="text-[10px] text-emerald-200/80">Hanya terlihat oleh SATUJARIMASTER</div>
        </div>
        <div class="p-3.5 rounded-2xl bg-sj-navyCard border border-sj-gold/40">
          <div class="text-[10px] font-bold text-sj-gold uppercase">💰 Komisi Platform (10% & 5%)</div>
          <div id="master-platform-revenue" class="text-lg font-display font-extrabold text-white mt-1">Rp 3.920.000</div>
          <div class="text-[10px] text-slate-300">Dihitung dari Harga + Ongkir</div>
        </div>
        <div class="p-3.5 rounded-2xl bg-sj-navyCard border border-sky-400/40">
          <div class="text-[10px] font-bold text-sky-300 uppercase">📊 Total Transaksi Tercatat</div>
          <div id="master-tx-count" class="text-lg font-display font-extrabold text-white mt-1">12 Transaksi</div>
          <div class="text-[10px] text-slate-300">100% Sinkron User & Merchant</div>
        </div>
      </div>

      <!-- Security Rule Banner -->
      <div class="p-3 rounded-xl bg-amber-500/10 border border-amber-400/40 text-[11px] text-amber-200">
        <b>Protokol Perlindungan Saldo:</b> SATUJARIMASTER dapat memantau seluruh nominal saldo JARI COIN milik User & Merchant, namun fitur ubah/potong saldo manual <b>dikunci secara sistem</b> kecuali melalui transaksi sah atau permintaan pemilik akun.
      </div>

      <!-- Master Tabs -->
      <div class="grid grid-cols-3 gap-2 bg-sj-navyLight p-1 rounded-xl text-xs font-bold">
        <button id="mtab-users" onclick="switchMasterTab('users')" class="py-2 rounded-lg bg-sj-gold text-sj-navy font-extrabold">Akun & Verifikasi</button>
        <button id="mtab-content" onclick="switchMasterTab('content')" class="py-2 rounded-lg text-slate-300">Moderasi Semua Konten</button>
        <button id="mtab-ledger" onclick="switchMasterTab('ledger')" class="py-2 rounded-lg text-slate-300">Buku Besar Transaksi</button>
      </div>

      <div id="master-tab-body" class="space-y-2.5">
        <!-- Rendered dynamically -->
      </div>
    </div>
  </div>

  <!-- J. EDIT PROFILE MODAL -->
  <div id="edit-profile-modal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-md bg-sj-navy border border-sj-gold/40 rounded-3xl p-5 space-y-3.5">
      <div class="flex items-center justify-between">
        <h3 class="text-sm font-extrabold text-sj-gold">✎ Sesuaikan Profil & Latar Dashboard</h3>
        <button onclick="closeModal('edit-profile-modal')" class="text-slate-400 hover:text-white">✕</button>
      </div>
      <div>
        <label class="block text-[11px] text-slate-300 mb-1">Nama Pengguna / Toko (Maks. 30 Karakter):</label>
        <input id="edit-prof-name" type="text" maxlength="30" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white" />
      </div>
      <div>
        <label class="block text-[11px] text-slate-300 mb-1">Pilih Foto Profil:</label>
        <select id="edit-prof-avatar" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white">
          <option value="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=200&q=80">Avatar Profesional 1</option>
          <option value="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&w=200&q=80">Avatar Pemimpin Desa 2</option>
          <option value="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&w=200&q=80">Avatar Pengusaha UMKM 3</option>
          <option value="https://images.unsplash.com/photo-1560250097-0b93528c311a?auto=format&fit=crop&w=200&q=80">Avatar Eksekutif 4</option>
        </select>
      </div>
      <div>
        <label class="block text-[11px] text-slate-300 mb-1">Pilih Latar Belakang Dashboard (Cover):</label>
        <select id="edit-prof-cover" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white">
          <option value="https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=900&q=80">🌾 Hamparan Sawah & Alam Cianjur</option>
          <option value="https://images.unsplash.com/photo-1451187580459-43490279c0fa?auto=format&fit=crop&w=900&q=80">🌐 Jaringan Digital Futuristik Navy-Gold</option>
          <option value="https://images.unsplash.com/photo-1542838132-92c53300491e?auto=format&fit=crop&w=900&q=80">🏪 Pasar Rakyat & UMKM Nusantara</option>
          <option value="https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=900&q=80">⚡ Teknologi & Inovasi Desa</option>
        </select>
      </div>
      <div>
        <label class="block text-[11px] text-slate-300 mb-1">Bio / Deskripsi Profil:</label>
        <textarea id="edit-prof-bio" rows="2" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white"></textarea>
      </div>
      <button onclick="saveProfileChanges()" class="w-full py-3 rounded-xl bg-sj-gold text-sj-navy font-extrabold text-xs">Simpan Perubahan Profil</button>
    </div>
  </div>

  <!-- K. ADD MERCHANT PRODUCT MODAL -->
  <div id="add-product-modal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-md bg-sj-navy border border-emerald-400/40 rounded-3xl p-5 space-y-3">
      <div class="flex items-center justify-between">
        <h3 class="text-sm font-extrabold text-emerald-400">+ Tambah Produk / Jasa ke Etalase</h3>
        <button onclick="closeModal('add-product-modal')" class="text-slate-400 hover:text-white">✕</button>
      </div>
      <div>
        <label class="block text-[11px] text-slate-300 mb-1">Nama Produk / Jasa:</label>
        <input id="new-prod-name" type="text" placeholder="Contoh: Beras Pandanwangi Asli Mekarjaya 5kg" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white" />
      </div>
      <div class="grid grid-cols-2 gap-2">
        <div>
          <label class="block text-[11px] text-slate-300 mb-1">Kategori:</label>
          <select id="new-prod-cat" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-2.5 py-2 text-xs text-white">
            <option>JARI DESA</option>
            <option>SENAM JARI</option>
            <option>JARI TUKANG</option>
            <option>JARI PANEN</option>
            <option>JARI FASHION</option>
            <option>JARI OTOMOTIF</option>
            <option>E-JARI</option>
            <option>JARI HOBY</option>
            <option>JARI SPORT</option>
          </select>
        </div>
        <div>
          <label class="block text-[11px] text-slate-300 mb-1">Harga (JARI COIN / Rp):</label>
          <input id="new-prod-price" type="number" value="75000" class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
      </div>
      <div>
        <label class="block text-[11px] text-slate-300 mb-1">Deskripsi Lengkap & Spesifikasi (Termasuk Info 10 Foto & Video 60 dtk):</label>
        <textarea id="new-prod-desc" rows="2" placeholder="Kualitas asli Ultra HD, siap kirim..." class="w-full bg-sj-navyLight border border-white/15 rounded-xl px-3 py-2 text-xs text-white"></textarea>
      </div>
      <button onclick="submitNewMerchantProduct()" class="w-full py-3 rounded-xl bg-emerald-500 text-sj-navy font-extrabold text-xs">Terbitkan ke Etalase SJ Shop</button>
    </div>
  </div>

  <!-- L. USER AGREEMENT & INDONESIAN LEGAL COMPLIANCE MODAL -->
  <div id="agreement-modal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-lg bg-sj-navy border border-sj-gold/40 rounded-3xl p-5 space-y-3 max-h-[88vh] overflow-y-auto text-xs text-slate-300 leading-relaxed">
      <div class="flex items-center justify-between border-b border-white/10 pb-2.5">
        <h3 class="text-sm font-extrabold text-sj-gold">⚖️ Perjanjian Pengguna & Kepatuhan Hukum RI</h3>
        <button onclick="closeModal('agreement-modal')" class="text-slate-400 hover:text-white">✕</button>
      </div>
      <p><b>1. Dasar Hukum & Penyelenggaraan Sistem Elektronik:</b> Platform <b>SATUJARI</b> beroperasi tunduk pada Undang-Undang Informasi dan Transaksi Elektronik (UU ITE), PP No. 71 Tahun 2019 tentang Penyelenggaraan Sistem dan Transaksi Elektronik (PSE), serta PP No. 80 Tahun 2019 tentang Perdagangan Melalui Sistem Elektronik (PMSE).</p>
      <p><b>2. Pelindungan Data Pribadi (UU No. 27 Tahun 2022 / UU PDP):</b> Data pribadi pengguna (Nama, NIK penanggung jawab merchant, Nomor HP, Email, dan alamat domisili) diproses secara sah, terbatas, dan terenkripsi. Pengguna berhak mengakses, memperbarui, atau mengajukan penghapusan data sesuai ketentuan perundang-undangan.</p>
      <p><b>3. Sistem Saldo JARI COIN & Payment Gateway:</b> Unit saldo <b>JARI COIN</b> (1 Coin = Rp 1) terintegrasi melalui mitra Payment Gateway berizin dan diawasi Bank Indonesia / OJK (QRIS, OVO, DANA, GoPay, serta transfer bank BRI, BNI, Mandiri, BCA, BJB).</p>
      <p><b>4. Skema Komisi Komersial & Sosial JARI PEDULI:</b> Setiap transaksi berhasil (dihitung dari total nilai produk/jasa <b>termasuk biaya ongkir</b>) dikenakan potongan otomatis: <b>10%</b> untuk Merchant/Jasa Tukang dan <b>5%</b> untuk BUMDesa/KOPDES MERAH PUTIH, ditambah <b>2,5%</b> untuk dana sosial <b>JARI PEDULI</b> yang disalurkan setiap bulan.</p>
      <p><b>5. Tata Kelola & Otoritas Sistem:</b> Otoritas penuh atas arsitektur sistem dipegang oleh Founder <b>Gagan Abdul Gani, S.E.</b>, sementara Co-Founder <b>Ns. Eli Suhaeli, S.Kep.</b> membidangi hubungan investor, pendanaan, serta sosialisasi/promosi. BUMDesa Remaja Juara berkedudukan setara dengan mitra BUMDesa/KOPDES/Merchant lainnya.</p>
      <button onclick="closeModal('agreement-modal')" class="w-full py-2.5 rounded-xl bg-sj-gold text-sj-navy font-extrabold">Saya Mengerti & Setuju</button>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- JAVASCRIPT APPLICATION ENGINE (COMPLETE STATE, CIANJUR DATA, LOGIC)    -->
  <!-- ===================================================================== -->
  <script>
    // -------------------------------------------------------------------------
    // 1. MASTER DATA: 32 KECAMATAN & SELURUH DESA/KELURAHAN DI KABUPATEN CIANJUR
    // -------------------------------------------------------------------------
    const CIANJUR_WILAYAH = {
      "Sukaluyu": ["Mekarjaya", "Babakansari", "Hegarmanah", "Panyindangan", "Selajambe", "Sindangraja", "Sukaluyu", "Sukamulya", "Sukasirna", "Tanjungsari"],
      "Agrabinta": ["Agrabinta", "Bojongkaso", "Karangsari", "Mekarsari", "Mulyasari", "Sinarlaut", "Sukamanah", "Tanjungharum", "Wanasari"],
      "Bojongpicung": ["Bojongpicung", "Cibarengkok", "Cikondang", "Hegarmanah", "Jati", "Kemang", "Neglasari", "Rambay", "Sukajaya", "Sukaratu", "Suntenjaya"],
      "Campaka": ["Campaka", "Campakawarna", "Cidadap", "Girijaya", "Karyamukti", "Margaluyu", "Mekarjaya", "Sukadana", "Sukajadi", "Wangunjaya"],
      "Campakamulya": ["Campakamulya", "Cibanggala", "Cimenteng", "Girimukti", "Karyasari"],
      "Cianjur": ["Bojongherang", "Limbangansari", "Mekarsari", "Muka", "Pamoyanan", "Sabandar", "Sawah Gede", "Sayang", "Selakopi", "Sukamaju", "Solokpandan"],
      "Cibeber": ["Cibadak", "Cibeber", "Cikondang", "Cimanggu", "Cipetir", "Girimulya", "Kanoman", "Mayak", "Peuteuycondong", "Salamnunggal", "Selajambe", "Sukamaju", "Sukaraharja", "Sukasari", "Wanasari"],
      "Cibinong": ["Batulawang", "Cikangkareng", "Cimaskara", "Cinerang", "Girijaya", "Hamerang", "Mekarmukti", "Padasuka", "Pamoyanan", "Pananggapan", "Sukajadi", "Sukamahi", "Wargasaluyu"],
      "Cidaun": ["Cidamar", "Cimaragang", "Cisela", "Gelarpawitan", "Jayapura", "Karangwangi", "Karyabakti", "Kertajaya", "Mekarjaya", "Neglasari", "Puncakbaru", "Sidangjaya", "Sukapura"],
      "Cijati": ["Bojonglarang", "Cijati", "Cibuluh", "Mekarsari", "Padaasih", "Sukamahi", "Sukaluyu", "Sukamaju", "Wanasari"],
      "Cikadu": ["Cikadu", "Cisaranten", "Mekarjaya", "Mekarlaksana", "Mekarwangi", "Padaluyu", "Sukaluyu", "Sukamulya", "Sukawangi"],
      "Cikalongkulon": ["Cigunungherang", "Cinangsi", "Ciramahilir", "Gudang", "Kamurang", "Lembahsari", "Majalaya", "Mekarjaya", "Mekarmulya", "Mentengsari", "Padajaya", "Parigi", "Pinggirjaya", "Sinargalih", "Sukagalih", "Sukahalus", "Sukamaju", "Sukamanah", "Warudoyong"],
      "Cilaku": ["Cibinonghilir", "Ciharashas", "Cikancana", "Mulyasari", "Rahong", "Rancagoong", "Sindangsari", "Sirnagalih", "Sukakerta", "Sukasari"],
      "Cipanas": ["Batulawang", "Ciloto", "Cimacan", "Cipanas", "Hanjawar", "Palasari", "Sindangjaya", "Sindanglaya", "Sukadamai", "Sukatani"],
      "Ciranjang": ["Ciranjang", "Gunungsari", "Karangwangi", "Kertajaya", "Mekargalih", "Nanggalamekar", "Sindangjaya", "Sindangsari", "Sukamaulana", "Sindangwangi"],
      "Cugenang": ["Benjot", "Cijedil", "Cikahuripan", "Cirumput", "Galudra", "Gasol", "Karangjaya", "Kawungluwuk", "Mangunkerta", "Nyalindung", "Padaluyu", "Sarampad", "Sukajaya", "Sukamanah", "Sukamulya", "Talaga"],
      "Gekbrong": ["Cikancana", "Cintaasih", "Cikahuripan", "Gekbrong", "Kebonpeuteuy", "Songgom", "Sukaratu"],
      "Haurwangi": ["Cihea", "Cipeuyeum", "Haurwangi", "Kertamukti", "Mekarwangi", "Ramasari", "Sukatanii"],
      "Kadupandak": ["Bojongkasih", "Kadupandak", "Kersagalih", "Neglasari", "Pasirdalem", "Sindangsari", "Sukaharja", "Sukakerta", "Sukaraja", "Sukaresmi", "Sukasari", "Wargasari"],
      "Karangtengah": ["Babakancaringin", "Bojong", "Ciherang", "Cikanteh", "Langensari", "Maleber", "Sabandar", "Sindangasih", "Sindanglaka", "Sukajaya", "Sukamantri", "Sukamulya", "Sukasari", "Sukataris"],
      "Leles": ["Mandalawangi", "Margaluyu", "Mekarwangi", "Nagasari", "Pusakasari", "Sindangsari", "Sukajaya", "Sukamulya", "Walahir"],
      "Mande": ["Bobojong", "Ciandam", "Cikidangbayabang", "Jamali", "Kutawaringin", "Leuwikoja", "Mande", "Mekarjaya", "Mulyasari", "Pamoyanan", "Sindangasih", "Sukamanah"],
      "Naringgul": ["Balegede", "Cinerang", "Malati", "Mekarsari", "Naringgul", "Sukabakti", "Sukamulya", "Wangunjaya", "Wanasari"],
      "Pacet": ["Cipendawa", "Ciwalen", "Gadog", "Pacet", "Sukanagalih", "Sukatani", "Sukaresmi"],
      "Pagelaran": ["Bunijaya", "Gelaranyar", "Karangjaya", "Kertaraharja", "Mekarsari", "Padamaju", "Pagelaran", "Pasirbaru", "Selagedang", "Sindangkerta", "Situhiang", "Sukamaju", "Sukaraja"],
      "Pasirkuda": ["Girimukti", "Kalibaru", "Karangjaya", "Kawungluwuk", "Kubang", "Padamulya", "Pasirkuda", "Simpang", "Sukajaya"],
      "Sindangbarang": ["Girimukti", "Hegarsari", "Jatisari", "Jayagiri", "Kertamukti", "Kersamaju", "Mekarlaksana", "Muara Cikadu", "Saganten", "Sirnagalih", "Sukamentri", "Talagasari"],
      "Sukanagara": ["Gunungsari", "Jayagiri", "Libungpayung", "Mekarlaksana", "Sindangsari", "Sukajembar", "Sukakarya", "Sukamekar", "Sukanagara"],
      "Sukaresmi": ["Cibadak", "Cikancana", "Ciwalen", "Kawungluwuk", "Kubang", "Mekarjaya", "Pakuon", "Rawabelut", "Sukamahi", "Sukaresmi", "Sukatani"],
      "Takokak": ["Bungbangsari", "Cisujen", "Hegarmulya", "Josari", "Karangharja", "Liangbuluh", "Pasawahan", "Simpang", "Sindanghayu", "Sukagalih", "Sukamulya", "Takokak", "Waringinsari"],
      "Tanggeung": ["Bojongpetir", "Karangtengah", "Margaluyu", "Pagermaneuh", "Rawabelut", "Sirnajaya", "Sukajaya", "Sukamanya", "Tanggeung"],
      "Warungkondang": ["Bunikasih", "Ciwalen", "Cisarandi", "Cieundeur", "Jambudipa", "Mekarwangi", "Mekarsari", "Pananggalan", "Sukamulya", "Sukawangi", "Tegallega", "Tunggilis", "Warungkondang"]
    };

    // -------------------------------------------------------------------------
    // 2. APPLICATION STATE (ACCOUNTS, POSTS, PRODUCTS, CART, LEDGER, MESSAGES)
    // -------------------------------------------------------------------------
    let selectedLoginRole = 'user';
    let currentUploadTarget = 'feed';
    let currentShopCategory = 'SEMUA';
    let currentFeedFilter = 'untukmu';
    let currentPromoSlide = 0;

    let accounts = [
      {
        id: 'acc-user-1',
        role: 'user',
        entityType: 'User & Afiliator',
        name: 'Gagan Abdul Gani, S.E.',
        phone: '081211112222',
        email: 'gagan@satujari.id',
        kecamatan: 'Sukaluyu',
        desa: 'Mekarjaya',
        coin: 2500000,
        followers: 1420,
        following: 318,
        likes: 9850,
        verified: true,
        liveApproved: true,
        active: true,
        privacy: 'Publik',
        rating: 4.9,
        avatar: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&w=200&q=80',
        cover: 'https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=900&q=80',
        bio: 'Founder SATUJARI & Direktur BUMDesa Remaja Juara, Desa Mekarjaya, Kec. Sukaluyu, Kab. Cianjur.'
      },
      {
        id: 'acc-user-2',
        role: 'user',
        entityType: 'User & Kreator Desa',
        name: 'Teh Neng Siti Rahma',
        phone: '081322223333',
        email: 'siti@satujari.id',
        kecamatan: 'Cianjur',
        desa: 'Bojongherang',
        coin: 750000,
        followers: 860,
        following: 210,
        likes: 4320,
        verified: true,
        liveApproved: false,
        active: true,
        privacy: 'Publik',
        rating: 4.8,
        avatar: 'https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=200&q=80',
        cover: 'https://images.unsplash.com/photo-1542838132-92c53300491e?auto=format&fit=crop&w=900&q=80',
        bio: 'Pecinta kuliner lokal Senam Jari & pendukung produk BUMDesa Cianjur.'
      },
      {
        id: 'acc-merch-1',
        role: 'merchant',
        entityType: 'BUMDesa',
        name: 'BUMDesa Remaja Juara',
        phone: '085733334444',
        email: 'bumdesa.remajajuara@satujari.id',
        kecamatan: 'Sukaluyu',
        desa: 'Mekarjaya',
        coin: 8450000,
        followers: 3250,
        following: 145,
        likes: 18400,
        verified: true,
        liveApproved: true,
        active: true,
        privacy: 'Publik',
        rating: 4.95,
        avatar: 'https://images.unsplash.com/photo-1560250097-0b93528c311a?auto=format&fit=crop&w=200&q=80',
        cover: 'https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=900&q=80',
        bio: 'Unit usaha resmi Desa Mekarjaya, Kec. Sukaluyu (Kades: Saepuloh Rahmat). Beras Pandanwangi, hasil panen & layanan warga.'
      },
      {
        id: 'acc-merch-2',
        role: 'merchant',
        entityType: 'KOPDES MERAH PUTIH',
        name: 'Kopdes Merah Putih Cipanas',
        phone: '087844445555',
        email: 'kopdes.cipanas@satujari.id',
        kecamatan: 'Cipanas',
        desa: 'Cimacan',
        coin: 5120000,
        followers: 1940,
        following: 98,
        likes: 11200,
        verified: true,
        liveApproved: true,
        active: true,
        privacy: 'Publik',
        rating: 4.9,
        avatar: 'https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&w=200&q=80',
        cover: 'https://images.unsplash.com/photo-1464226184884-fa280b87c399?auto=format&fit=crop&w=900&q=80',
        bio: 'Koperasi Desa Merah Putih Cimacan — Agribisnis sayuran dataran tinggi & buah segar langsung dari petani.'
      },
      {
        id: 'acc-merch-3',
        role: 'merchant',
        entityType: 'Jasa Tukang',
        name: 'Kang Ujang Teknik & AC',
        phone: '082155556666',
        email: 'ujang.tukang@satujari.id',
        kecamatan: 'Karangtengah',
        desa: 'Sabandar',
        coin: 1650000,
        followers: 640,
        following: 120,
        likes: 3100,
        verified: false,
        liveApproved: false,
        active: true,
        privacy: 'Publik',
        rating: 4.85,
        avatar: 'https://images.unsplash.com/photo-1540569014015-19a7be504e3a?auto=format&fit=crop&w=200&q=80',
        cover: 'https://images.unsplash.com/photo-1581092921461-eab62e97a780?auto=format&fit=crop&w=900&q=80',
        bio: 'Mitra JARI TUKANG: Servis AC, instalasi listrik, ledeng, las kanopi & renovasi rumah area Cianjur.'
      },
      {
        id: 'acc-master-1',
        role: 'master',
        entityType: 'SATUJARIMASTER (Founder)',
        name: 'Gagan Abdul Gani, S.E.',
        phone: '081100000001',
        email: 'master@satujari.id',
        kecamatan: 'Sukaluyu',
        desa: 'Mekarjaya',
        coin: 15000000,
        followers: 5400,
        following: 410,
        likes: 34200,
        verified: true,
        liveApproved: true,
        active: true,
        privacy: 'Publik',
        rating: 5.0,
        avatar: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&w=200&q=80',
        cover: 'https://images.unsplash.com/photo-1451187580459-43490279c0fa?auto=format&fit=crop&w=900&q=80',
        bio: 'Pemegang Otoritas Mutlak Sistem SATUJARI. Pengawasan ekosistem, verifikasi akun & audit JARI PEDULI.'
      }
    ];

    let currentUser = accounts[0];
    let jariPeduliSecretBalance = 1485000;
    let platformCommissionTotal = 3920000;

    // Categories (All 14 complete categories)
    const SHOP_CATEGORIES = [
      { id: 'SENAM JARI', label: 'Senam Jari', icon: '🍜', sub: 'Kuliner & Jajanan' },
      { id: 'JARI TUKANG', label: 'Jari Tukang', icon: '🛠️', sub: '17+ Jasa Keahlian' },
      { id: 'JARI PANEN', label: 'Jari Panen', icon: '🌾', sub: 'PO Pertanian Real-Time' },
      { id: 'JARI DESA', label: 'Jari Desa', icon: '🏛️', sub: 'BUMDesa & Kopdes' },
      { id: 'JARI FASHION', label: 'Jari Fashion', icon: '👕', sub: 'Busana & Aksesoris' },
      { id: 'JARI OTOMOTIF', label: 'Jari Otomotif', icon: '🏍️', sub: 'Onderdil R2 & R4' },
      { id: 'E-JARI', label: 'E-Jari', icon: '📱', sub: 'HP, Laptop & Elektronik' },
      { id: 'JARI HOBY', label: 'Jari Hoby', icon: '🎣', sub: 'Mancing, Tanaman, Koleksi' },
      { id: 'JARI SPORT', label: 'Jari Sport', icon: '⚽', sub: 'Alat & Pakaian Olahraga' },
      { id: 'JARI GRIYA', label: 'Jari Griya', icon: '🏠', sub: 'Bangunan & Furnitur' },
      { id: 'JARI SEHAT', label: 'Jari Sehat', icon: '🌿', sub: 'Herbal & Kecantikan' },
      { id: 'JARI IBU & ANAK', label: 'Ibu & Anak', icon: '🧸', sub: 'Perlengkapan Bayi' },
      { id: 'JARI EDUKASI', label: 'Jari Edukasi', icon: '📚', sub: 'ATK & Perlengkapan' },
      { id: 'JARI JASA', label: 'Jari Jasa', icon: '🎨', sub: 'Cetak, Event & Desain' }
    ];

    // AI Advertising Digital Slides (Indonesian Models & Local Products)
    const AI_PROMO_SLIDES = [
      {
        badge: 'AI ADVERTISING DIGITAL • MODEL NUSANTARA',
        title: 'Beras Pandanwangi Asli Mekarjaya',
        desc: 'Dipromosikan langsung oleh kreator muda Cianjur. Pulen, wangi alami, tanpa pemutih!',
        img: 'https://images.unsplash.com/photo-1586771107445-d3ca888129ff?auto=format&fit=crop&w=900&q=85',
        cta: 'Belanja JARI DESA'
      },
      {
        badge: 'SENAM JARI • KULINER HITS SEKITARMU',
        title: 'Jajanan & Minuman Segar UMKM Desa',
        desc: 'Pesan camilan hangat & es kopi lokal dengan pengantaran instan ojek pangkalan rekanan!',
        img: 'https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=900&q=85',
        cta: 'Jelajahi Senam Jari'
      },
      {
        badge: 'JARI TUKANG • SIAP PANGGIL KE RUMAH',
        title: 'Tukang Servis AC, Listrik, Bangunan & Motor',
        desc: 'Teknisi lokal terverifikasi dengan pembayaran aman via Escrow JARI COIN.',
        img: 'https://images.unsplash.com/photo-1581092921461-eab62e97a780?auto=format&fit=crop&w=900&q=85',
        cta: 'Pesan Jasa Tukang'
      }
    ];

    // Marketplace Products & Services
    let products = [
      {
        id: 'prod-1',
        name: 'Beras Pandanwangi Super BUMDesa Remaja Juara (5 Kg)',
        category: 'JARI DESA',
        price: 85000,
        merchantId: 'acc-merch-1',
        merchantName: 'BUMDesa Remaja Juara',
        entityType: 'BUMDesa',
        kecamatan: 'Sukaluyu',
        desa: 'Mekarjaya',
        rating: 4.95,
        sold: 412,
        bestBadge: 'BEST SELLING',
        photoCount: 10,
        hasVideo60s: true,
        image: 'https://images.unsplash.com/photo-1586201375761-83865001e31c?auto=format&fit=crop&w=800&q=85',
        desc: 'Beras Pandanwangi asli hasil panen petani Desa Mekarjaya, Kecamatan Sukaluyu, Kabupaten Cianjur. Kualitas Ultra HD terjamin higienis, pulen, dan beraroma pandan alami.',
        reviews: [
          { user: 'Teh Neng Siti Rahma', stars: 5, text: 'Nasinya pulen banget dan wangi pandan asli Mekarjaya!' },
          { user: 'H. Dedi Suryadi', stars: 5, text: 'Bangga beli produk BUMDesa sendiri, pengiriman cepat.' }
        ]
      },
      {
        id: 'prod-2',
        name: 'Paket Camilan Seblak & Es Teh Tarik Kampung (Senam Jari)',
        category: 'SENAM JARI',
        price: 25000,
        merchantId: 'acc-merch-1',
        merchantName: 'Kedai Senam Jari Mekarjaya',
        entityType: 'Merchant UMKM',
        kecamatan: 'Sukaluyu',
        desa: 'Mekarjaya',
        rating: 4.85,
        sold: 289,
        bestBadge: 'BEST SELLING',
        photoCount: 8,
        hasVideo60s: true,
        image: 'https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=800&q=85',
        desc: 'Paket jajanan hangat pedas gurih ditemani es teh tarik segar. Siap antar instan oleh mitra ojek pangkalan sekitar Sukaluyu.',
        reviews: [
          { user: 'Rina Marlina', stars: 5, text: 'Pedasnya nampol, sampai rumah masih hangat!' }
        ]
      },
      {
        id: 'prod-3',
        name: 'Jasa Servis AC, Cuci & Isi Freon Panggilan Rumah',
        category: 'JARI TUKANG',
        specialty: 'Service AC',
        price: 95000,
        merchantId: 'acc-merch-3',
        merchantName: 'Kang Ujang Teknik & AC',
        entityType: 'Jasa Tukang',
        kecamatan: 'Karangtengah',
        desa: 'Sabandar',
        rating: 4.9,
        sold: 178,
        bestBadge: 'BEST SERVICE',
        photoCount: 7,
        hasVideo60s: true,
        image: 'https://images.unsplash.com/photo-1581092921461-eab62e97a780?auto=format&fit=crop&w=800&q=85',
        desc: 'Layanan cuci AC split, pengecekan tekanan freon, perbaikan bocor air, dan kelistrikan rumah oleh teknisi terverifikasi SATUJARI.',
        reviews: [
          { user: 'Bpk. Hendra', stars: 5, text: 'Kerja rapi, tepat waktu, AC langsung dingin lagi.' }
        ]
      },
      {
        id: 'prod-4',
        name: 'PO Panen Sayur Organik & Stroberi Segar Cipanas (Box 3 Kg)',
        category: 'JARI PANEN',
        price: 65000,
        merchantId: 'acc-merch-2',
        merchantName: 'Kopdes Merah Putih Cipanas',
        entityType: 'KOPDES MERAH PUTIH',
        kecamatan: 'Cipanas',
        desa: 'Cimacan',
        rating: 4.92,
        sold: 340,
        bestBadge: 'PANEN REAL-TIME',
        photoCount: 10,
        hasVideo60s: true,
        image: 'https://images.unsplash.com/photo-1464226184884-fa280b87c399?auto=format&fit=crop&w=800&q=85',
        desc: 'Hasil panen pagi hari langsung dari kebun anggota KOPDES MERAH PUTIH Cimacan, Cipanas. Segar tanpa pengawet.',
        reviews: [
          { user: 'Ibu Yanti', stars: 5, text: 'Sayur dan stroberinya segar seperti petik sendiri.' }
        ]
      },
      {
        id: 'prod-5',
        name: 'Kemeja Batik Koko Modern Khas Cianjur (Gaya Nusantara)',
        category: 'JARI FASHION',
        price: 145000,
        merchantId: 'acc-merch-1',
        merchantName: 'Galeri Kriya BUMDesa Cianjur',
        entityType: 'BUMDesa',
        kecamatan: 'Cianjur',
        desa: 'Sayang',
        rating: 4.88,
        sold: 156,
        bestBadge: 'BEST SELLING',
        photoCount: 9,
        hasVideo60s: true,
        image: 'https://images.unsplash.com/photo-1596755094514-f87e34085b2c?auto=format&fit=crop&w=800&q=85',
        desc: 'Bahan katun primisima adem dengan motif batik khas Cianjur. Cocok untuk acara resmi maupun santai.',
        reviews: []
      },
      {
        id: 'prod-6',
        name: 'Paket Oli Mesin Full Synthetic & Kampas Rem OEM Roda Dua',
        category: 'JARI OTOMOTIF',
        price: 115000,
        merchantId: 'acc-merch-3',
        merchantName: 'Bengkel Mitra Otomotif Cianjur',
        entityType: 'Merchant UMKM',
        kecamatan: 'Cilaku',
        desa: 'Sirnagalih',
        rating: 4.8,
        sold: 204,
        bestBadge: 'BEST SELLING',
        photoCount: 6,
        hasVideo60s: true,
        image: 'https://images.unsplash.com/photo-1558618666-fcd25c85cd64?auto=format&fit=crop&w=800&q=85',
        desc: 'Onderdil dan pelumas original terjamin keasliannya untuk motor matic dan bebek.',
        reviews: []
      },
      {
        id: 'prod-7',
        name: 'Smartphone & Tablet Kasir UMKM Siap Pakai (Garansi Resmi)',
        category: 'E-JARI',
        price: 1850000,
        merchantId: 'acc-merch-1',
        merchantName: 'E-Jari Digital Center Cianjur',
        entityType: 'Merchant UMKM',
        kecamatan: 'Cianjur',
        desa: 'Pamoyanan',
        rating: 4.9,
        sold: 87,
        bestBadge: 'BEST SELLING',
        photoCount: 10,
        hasVideo60s: true,
        image: 'https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=800&q=85',
        desc: 'Perangkat elektronik bergaransi resmi Indonesia, siap menunjang operasional toko dan live streaming.',
        reviews: []
      },
      {
        id: 'prod-8',
        name: 'Set Joran Pancing Carbon & Perlengkapan Camping Outdoor',
        category: 'JARI HOBY',
        price: 230000,
        merchantId: 'acc-merch-2',
        merchantName: 'Jari Hoby & Alam Ciranjang',
        entityType: 'Merchant UMKM',
        kecamatan: 'Ciranjang',
        desa: 'Ciranjang',
        rating: 4.85,
        sold: 119,
        bestBadge: 'BEST SELLING',
        photoCount: 7,
        hasVideo60s: true,
        image: 'https://images.unsplash.com/photo-1504280390367-361c6d9f38f4?auto=format&fit=crop&w=800&q=85',
        desc: 'Perlengkapan memancing dan berkemah untuk penghobi wisata alam Ciranjang & Waduk Cirata.',
        reviews: []
      },
      {
        id: 'prod-9',
        name: 'Sepatu Futsal & Jersey Tim Desa Custom Full Print',
        category: 'JARI SPORT',
        price: 175000,
        merchantId: 'acc-merch-1',
        merchantName: 'Sportiva Desa Juara',
        entityType: 'BUMDesa',
        kecamatan: 'Sukaluyu',
        desa: 'Sukaluyu',
        rating: 4.9,
        sold: 165,
        bestBadge: 'BEST SELLING',
        photoCount: 8,
        hasVideo60s: true,
        image: 'https://images.unsplash.com/photo-1542291026-7eec264c27ff?auto=format&fit=crop&w=800&q=85',
        desc: 'Perlengkapan olahraga berkualitas untuk turnamen antar desa dan komunitas olahraga.',
        reviews: []
      }
    ];

    // Social Feed Posts
    let socialPosts = [
      {
        id: 'post-1',
        authorId: 'acc-merch-1',
        authorName: 'BUMDesa Remaja Juara',
        authorPhone: '085733334444',
        authorAvatar: 'https://images.unsplash.com/photo-1560250097-0b93528c311a?auto=format&fit=crop&w=200&q=80',
        verified: true,
        location: 'Desa Mekarjaya, Kec. Sukaluyu',
        mediaUrl: 'https://images.unsplash.com/photo-1586771107445-d3ca888129ff?auto=format&fit=crop&w=900&q=85',
        filter: 'none',
        music: '🎵 Kecapi Suling Cianjuran Modern',
        caption: 'Panen raya Beras Pandanwangi di Desa Mekarjaya! Dari ujung jari warga, ekonomi desa terus tumbuh mandiri. Pesan langsung lewat SJ Shop! 🌾🇮🇩',
        visibility: 'Publik',
        likes: 1240,
        likedByMe: false,
        followingAuthor: true,
        comments: [
          { user: 'Teh Neng Siti Rahma', text: 'Keren banget BUMDesa Remaja Juara, makin maju!' }
        ],
        linkedProductId: 'prod-1',
        isSorotanDesa: true
      },
      {
        id: 'post-2',
        authorId: 'acc-user-2',
        authorName: 'Teh Neng Siti Rahma',
        authorPhone: '081322223333',
        authorAvatar: 'https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=200&q=80',
        verified: true,
        location: 'Bojongherang, Kec. Cianjur',
        mediaUrl: 'https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=900&q=85',
        filter: 'contrast(1.1) saturate(1.15)',
        music: '🎵 Semangat UMKM Bangkit',
        caption: 'Jajan siang pakai fitur SENAM JARI! Ongkirnya ramah banget karena diantar abang ojek pangkalan sekitar. Yuk dukung UMKM lokal kita! 🍜✨',
        visibility: 'Publik',
        likes: 642,
        likedByMe: false,
        followingAuthor: false,
        comments: [],
        linkedProductId: 'prod-2',
        isSorotanDesa: false
      },
      {
        id: 'post-3',
        authorId: 'acc-merch-2',
        authorName: 'Kopdes Merah Putih Cipanas',
        authorPhone: '087844445555',
        authorAvatar: 'https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&w=200&q=80',
        verified: true,
        location: 'Desa Cimacan, Kec. Cipanas',
        mediaUrl: 'https://images.unsplash.com/photo-1464226184884-fa280b87c399?auto=format&fit=crop&w=900&q=85',
        filter: 'none',
        music: '🎵 Nada Nusantara Futuristik',
        caption: 'Update JARI PANEN Real-Time: Sayuran segar & stroberi Cimacan siap PO pagi ini tanpa perantara tengkulak! 🍓🥬',
        visibility: 'Publik',
        likes: 915,
        likedByMe: false,
        followingAuthor: true,
        comments: [],
        linkedProductId: 'prod-4',
        isSorotanDesa: true
      }
    ];

    // Stories
    let stories = [
      { id: 'st-1', name: 'Mekarjaya Live', img: 'https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=300&q=80', unread: true },
      { id: 'st-2', name: 'Senam Jari', img: 'https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=300&q=80', unread: true },
      { id: 'st-3', name: 'Jari Tukang', img: 'https://images.unsplash.com/photo-1581092921461-eab62e97a780?auto=format&fit=crop&w=300&q=80', unread: true },
      { id: 'st-4', name: 'Kopdes Cipanas', img: 'https://images.unsplash.com/photo-1464226184884-fa280b87c399?auto=format&fit=crop&w=300&q=80', unread: false },
      { id: 'st-5', name: 'Jari Peduli', img: 'https://images.unsplash.com/photo-1488521787991-ed7bbaae773c?auto=format&fit=crop&w=300&q=80', unread: true }
    ];

    // Cart & Transaction Ledger
    let cart = [
      { productId: 'prod-1', qty: 1 }
    ];

    let transactionLedger = [
      {
        id: 'TRX-SJ-8801',
        time: 'Hari Ini, 13:20 WIB',
        buyer: 'Teh Neng Siti Rahma',
        seller: 'BUMDesa Remaja Juara',
        entityType: 'BUMDesa',
        itemTotal: 85000,
        ongkir: 10000,
        grossTotal: 95000,
        platformFeePct: '5%',
        platformFeeRp: 4750,
        jariPeduliPct: '2.5%',
        jariPeduliRp: 2375,
        sellerNetRp: 87875,
        method: 'JARI COIN'
      }
    ];

    // Messages Inbox
    let inboxMessages = [
      {
        id: 'msg-1',
        sender: 'Sistem SATUJARI Official',
        time: 'Baru saja',
        unread: true,
        isPeduli: false,
        title: 'Selamat Datang di Ekosistem Super App SATUJARI',
        body: 'Satu Jari Sejuta Aksi, Satu Jari Membangun Negeri! Nikmati integrasi jejaring sosial, JARI COIN, SJ Shop, dan JARI PEDULI dalam satu genggaman.'
      },
      {
        id: 'msg-2',
        sender: 'BUMDesa Remaja Juara',
        time: '10 menit lalu',
        unread: true,
        isPeduli: false,
        title: 'Pesanan Beras Pandanwangi Siap Dikirim',
        body: 'Terima kasih telah mendukung ekonomi Desa Mekarjaya, Kec. Sukaluyu. Mitra ojek pangkalan kami siap mengantar pesanan Anda.'
      }
    ];

    // -------------------------------------------------------------------------
    // 3. UTILITY FUNCTIONS (TOASTS, MODALS, FORMATTING)
    // -------------------------------------------------------------------------
    function formatRupiah(num) {
      return Number(num || 0).toLocaleString('id-ID');
    }

    function showToast(message, type = 'gold') {
      const container = document.getElementById('toast-container');
      const el = document.createElement('div');
      const borderClass = type === 'error' ? 'border-rose-500 bg-rose-950/95 text-rose-100' : 'border-sj-gold bg-sj-navyCard/95 text-white';
      el.className = `pointer-events-auto px-4 py-3 rounded-2xl border ${borderClass} shadow-2xl text-xs font-semibold flex items-center justify-between gap-2 transition-all duration-300`;
      el.innerHTML = `<span>${message}</span><button onclick="this.parentElement.remove()" class="text-slate-400 hover:text-white">✕</button>`;
      container.appendChild(el);
      setTimeout(() => { if (el.parentElement) el.remove(); }, 4200);
    }

    function closeModal(id) {
      document.getElementById(id).classList.add('hidden');
    }

    function openUserAgreementModal() {
      document.getElementById('agreement-modal').classList.remove('hidden');
    }

    function openGovernanceModal() {
      openUserAgreementModal();
    }

    // -------------------------------------------------------------------------
    // 4. INITIALIZATION & CIANJUR WILAYAH POPULATORS
    // -------------------------------------------------------------------------
    function populateKecamatanDropdown(kecSelectId, desaSelectId, includeAll = false) {
      const kecEl = document.getElementById(kecSelectId);
      if (!kecEl) return;
      kecEl.innerHTML = includeAll ? '<option value="SEMUA">Semua 32 Kecamatan</option>' : '';
      Object.keys(CIANJUR_WILAYAH).forEach(kec => {
        const opt = document.createElement('option');
        opt.value = kec;
        opt.textContent = kec;
        kecEl.appendChild(opt);
      });
      populateDesaDropdown(kecSelectId, desaSelectId, includeAll);
    }

    function populateDesaDropdown(kecSelectId, desaSelectId, includeAll = false) {
      const kecEl = document.getElementById(kecSelectId);
      const desaEl = document.getElementById(desaSelectId);
      if (!kecEl || !desaEl) return;
      const selectedKec = kecEl.value;
      desaEl.innerHTML = includeAll ? '<option value="SEMUA">Semua Desa / Kelurahan</option>' : '';
      if (selectedKec && CIANJUR_WILAYAH[selectedKec]) {
        CIANJUR_WILAYAH[selectedKec].forEach(desa => {
          const opt = document.createElement('option');
          opt.value = desa;
          opt.textContent = desa;
          desaEl.appendChild(opt);
        });
      }
    }

    // -------------------------------------------------------------------------
    // 5. AUTHENTICATION, REGISTRATION & BIOMETRIC LOGIN LOGIC
    // -------------------------------------------------------------------------
    function switchAuthTab(tab) {
      const loginBtn = document.getElementById('tab-login-btn');
      const regBtn = document.getElementById('tab-register-btn');
      const panelLogin = document.getElementById('panel-login');
      const panelReg = document.getElementById('panel-register');

      if (tab === 'login') {
        loginBtn.className = 'py-2.5 text-xs sm:text-sm font-bold rounded-lg bg-sj-gold text-sj-navy transition';
        regBtn.className = 'py-2.5 text-xs sm:text-sm font-bold rounded-lg text-slate-300 hover:text-white transition';
        panelLogin.classList.remove('hidden');
        panelReg.classList.add('hidden');
      } else {
        regBtn.className = 'py-2.5 text-xs sm:text-sm font-bold rounded-lg bg-sj-gold text-sj-navy transition';
        loginBtn.className = 'py-2.5 text-xs sm:text-sm font-bold rounded-lg text-slate-300 hover:text-white transition';
        panelReg.classList.remove('hidden');
        panelLogin.classList.add('hidden');
      }
    }

    function selectLoginRole(role) {
      selectedLoginRole = role;
      ['user', 'merchant', 'master'].forEach(r => {
        const btn = document.getElementById(`role-btn-${r}`);
        if (r === role) {
          btn.className = 'role-card p-2.5 rounded-xl border-2 border-sj-gold bg-sj-navyCard text-left transition';
        } else {
          btn.className = 'role-card p-2.5 rounded-xl border border-white/15 bg-sj-navyLight/70 text-left transition';
        }
      });

      const badge = document.getElementById('login-role-badge');
      badge.textContent = `Mode: ${role.toUpperCase()}`;

      const select = document.getElementById('quick-account-select');
      select.innerHTML = '';
      accounts.filter(a => a.role === role).forEach(acc => {
        const opt = document.createElement('option');
        opt.value = acc.id;
        opt.textContent = `${acc.name} (${acc.phone}) — ${acc.entityType}`;
        select.appendChild(opt);
      });
      fillQuickAccount();
    }

    function fillQuickAccount() {
      const select = document.getElementById('quick-account-select');
      const found = accounts.find(a => a.id === select.value);
      if (found) {
        document.getElementById('login-phone').value = found.phone;
      }
    }

    function switchRegType(type) {
      const uBtn = document.getElementById('reg-type-user');
      const mBtn = document.getElementById('reg-type-merchant');
      const uFields = document.getElementById('reg-fields-user');
      const mFields = document.getElementById('reg-fields-merchant');

      if (type === 'user') {
        uBtn.className = 'py-2 px-3 rounded-xl border-2 border-sj-gold bg-sj-navyCard text-xs font-bold text-sj-gold';
        mBtn.className = 'py-2 px-3 rounded-xl border border-white/15 bg-sj-navyLight text-xs font-bold text-slate-300';
        uFields.classList.remove('hidden');
        mFields.classList.add('hidden');
      } else {
        mBtn.className = 'py-2 px-3 rounded-xl border-2 border-sj-gold bg-sj-navyCard text-xs font-bold text-sj-gold';
        uBtn.className = 'py-2 px-3 rounded-xl border border-white/15 bg-sj-navyLight text-xs font-bold text-slate-300';
        mFields.classList.remove('hidden');
        uFields.classList.add('hidden');
      }
    }

    function handleLogin() {
      const phone = document.getElementById('login-phone').value.trim();
      let found = accounts.find(a => a.phone === phone && a.role === selectedLoginRole) || accounts.find(a => a.phone === phone);

      if (!found) {
        showToast('Nomor HP belum terdaftar. Silakan pilih akun demo atau daftar akun baru.', 'error');
        return;
      }
      if (!found.active) {
        showToast('Akun ini sedang dinonaktifkan oleh SATUJARIMASTER.', 'error');
        return;
      }

      currentUser = found;
      enterApp();
      showToast(`Selamat datang, ${currentUser.name}!`);
    }

    function openBiometricModal() {
      document.getElementById('biometric-modal').classList.remove('hidden');
      document.getElementById('bio-status-text').textContent = 'Memindai Sidik Jari / Face ID...';
      setTimeout(() => {
        document.getElementById('bio-status-text').textContent = '✓ Biometrik Terverifikasi! Membuka SATUJARI...';
      }, 950);
      setTimeout(() => {
        closeModal('biometric-modal');
        handleLogin();
      }, 1550);
    }

    function handleRegister() {
      if (!document.getElementById('agree-terms-checkbox').checked) {
        showToast('Anda wajib menyetujui User Agreement sesuai hukum Indonesia.', 'error');
        return;
      }
      const isMerchant = !document.getElementById('reg-fields-merchant').classList.contains('hidden');
      if (!isMerchant) {
        const name = document.getElementById('reg-u-name').value.trim();
        const phone = document.getElementById('reg-u-phone').value.trim();
        const kec = document.getElementById('reg-u-kec').value;
        const desa = document.getElementById('reg-u-desa').value;
        if (!name || !phone) {
          showToast('Mohon lengkapi Nama Tampilan dan Nomor HP aktif.', 'error');
          return;
        }
        const newAcc = {
          id: 'acc-' + Date.now(),
          role: 'user',
          entityType: 'User Baru',
          name: name.slice(0, 30),
          phone,
          email: document.getElementById('reg-u-email').value || 'user@satujari.id',
          kecamatan: kec,
          desa: desa,
          coin: 100000,
          followers: 1,
          following: 1,
          likes: 0,
          verified: false,
          liveApproved: false,
          active: true,
          privacy: 'Publik',
          rating: 5.0,
          avatar: 'https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=200&q=80',
          cover: 'https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=900&q=80',
          bio: `Warga Desa ${desa}, Kec. ${kec}, Kab. Cianjur.`
        };
        accounts.push(newAcc);
        currentUser = newAcc;
        enterApp();
        showToast('Pendaftaran User berhasil! Bonus aktivasi 100.000 JARI COIN ditambahkan.');
      } else {
        const shopName = document.getElementById('reg-m-shop').value.trim();
        const phone = document.getElementById('reg-m-phone').value.trim();
        const entity = document.getElementById('reg-m-entity').value;
        const kec = document.getElementById('reg-m-kec').value;
        const desa = document.getElementById('reg-m-desa').value;
        const desc = document.getElementById('reg-m-desc').value.trim();
        if (!shopName || !phone) {
          showToast('Mohon lengkapi Nama Toko/BUMDesa/Kopdes dan Nomor HP.', 'error');
          return;
        }
        const newMerch = {
          id: 'acc-' + Date.now(),
          role: 'merchant',
          entityType: entity,
          name: shopName.slice(0, 30),
          phone,
          email: 'merchant@satujari.id',
          kecamatan: kec,
          desa: desa,
          coin: 250000,
          followers: 1,
          following: 1,
          likes: 0,
          verified: false, // Pending SATUJARIMASTER approval
          liveApproved: false,
          active: true,
          privacy: 'Publik',
          rating: 5.0,
          avatar: 'https://images.unsplash.com/photo-1560250097-0b93528c311a?auto=format&fit=crop&w=200&q=80',
          cover: 'https://images.unsplash.com/photo-1542838132-92c53300491e?auto=format&fit=crop&w=900&q=80',
          bio: desc || `${entity} resmi di Desa ${desa}, Kec. ${kec}.`
        };
        accounts.push(newMerch);
        currentUser = newMerch;
        enterApp();
        showToast('Pendaftaran Merchant terkirim! Menunggu verifikasi SATUJARIMASTER untuk lencana Premium.');
      }
    }

    function enterApp() {
      document.getElementById('auth-screen').classList.add('hidden');
      document.getElementById('app-shell').classList.remove('hidden');
      syncAllUI();
      if (currentUser.role === 'master') {
        openMasterPanel();
      } else {
        switchMainTab('beranda');
      }
    }

    function logoutApp() {
      toggleMultilayerDrawer(false);
      document.getElementById('app-shell').classList.add('hidden');
      document.getElementById('auth-screen').classList.remove('hidden');
      showToast('Anda telah keluar ke layar masuk awal.');
    }

    function quickSwitchRole(targetRole) {
      const targetAcc = accounts.find(a => a.role === targetRole && a.active);
      if (targetAcc) {
        currentUser = targetAcc;
        syncAllUI();
        showToast(`Beralih ke ekosistem ${targetAcc.name} (${targetRole.toUpperCase()})`);
      }
    }

    // -------------------------------------------------------------------------
    // 6. SYNC UI ACROSS ALL MODULES (BRIDGING REAL-TIME)
    // -------------------------------------------------------------------------
    function syncAllUI() {
      // Update Mini Dashboard Card on Beranda
      document.getElementById('mini-user-name').textContent = currentUser.name;
      document.getElementById('mini-user-phone').textContent = `${currentUser.phone} • ${currentUser.desa}, ${currentUser.kecamatan}`;
      document.getElementById('mini-avatar-img').src = currentUser.avatar;
      document.getElementById('mini-cover-bg').style.backgroundImage = `linear-gradient(to right, rgba(11,19,43,0.45), rgba(245,183,0,0.22)), url('${currentUser.cover}')`;
      document.getElementById('mini-role-tag').textContent = currentUser.entityType.toUpperCase();
      document.getElementById('mini-verified-tag').textContent = currentUser.verified ? '✓ Terverifikasi' : '⏳ Menunggu Verifikasi';
      document.getElementById('mini-stat-followers').textContent = formatRupiah(currentUser.followers);
      document.getElementById('mini-stat-following').textContent = formatRupiah(currentUser.following);
      document.getElementById('mini-stat-likes').textContent = formatRupiah(currentUser.likes);

      // Update Drawer
      document.getElementById('drawer-user-name').textContent = currentUser.name;
      document.getElementById('drawer-user-role').textContent = `${currentUser.entityType} • ${currentUser.verified ? 'Terverifikasi' : 'Reguler'}`;
      document.getElementById('drawer-coin-balance').textContent = `${formatRupiah(currentUser.coin)} Coin`;

      // Update SJ Shop Wallet
      document.getElementById('shop-jaricoin-balance').textContent = `${formatRupiah(currentUser.coin)} JARI COIN`;
      document.getElementById('shop-jaricoin-idr').textContent = `Setara Rp ${formatRupiah(currentUser.coin)} • Terintegrasi OVO, DANA, GoPay & QRIS`;

      // Update Profile Page
      document.getElementById('profile-display-name').textContent = currentUser.name;
      document.getElementById('profile-phone-loc').textContent = `${currentUser.phone} • Desa ${currentUser.desa}, Kec. ${currentUser.kecamatan}`;
      document.getElementById('profile-entity-badge').textContent = currentUser.entityType;
      document.getElementById('profile-verified-badge').textContent = currentUser.verified ? '✓ Akun Terverifikasi (Premium)' : '⏳ Menunggu Verifikasi Master';
      document.getElementById('profile-bio-text').textContent = currentUser.bio;
      document.getElementById('profile-main-avatar').src = currentUser.avatar;
      document.getElementById('profile-cover-banner').style.backgroundImage = `linear-gradient(to bottom, rgba(11,19,43,0.25), rgba(11,19,43,0.95)), url('${currentUser.cover}')`;
      document.getElementById('prof-followers').textContent = formatRupiah(currentUser.followers);
      document.getElementById('prof-following').textContent = formatRupiah(currentUser.following);
      document.getElementById('prof-likes').textContent = formatRupiah(currentUser.likes);
      document.getElementById('prof-rating').textContent = `★ ${currentUser.rating}`;
      document.getElementById('profile-privacy-mode').value = currentUser.privacy;

      updateCartBadge();
      renderStories();
      renderSocialFeed();
      renderShopCategories();
      renderShopProducts();
      renderMessagesInbox();
      renderProfilePostsAndProducts();
    }

    function switchMainTab(tabName) {
      ['beranda', 'shop', 'pesan', 'profil'].forEach(t => {
        document.getElementById(`view-${t}`).classList.add('hidden');
        const navBtn = document.getElementById(`nav-btn-${t}`);
        if (navBtn) {
          navBtn.classList.remove('text-sj-gold');
          navBtn.classList.add('text-slate-400');
        }
      });

      document.getElementById(`view-${tabName}`).classList.remove('hidden');
      const activeBtn = document.getElementById(`nav-btn-${tabName}`);
      if (activeBtn) {
        activeBtn.classList.remove('text-slate-400');
        activeBtn.classList.add('text-sj-gold');
      }
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function toggleMultilayerDrawer(open) {
      const el = document.getElementById('multilayer-drawer');
      if (open) el.classList.remove('hidden');
      else el.classList.add('hidden');
    }

    // -------------------------------------------------------------------------
    // 7. SOCIAL MEDIA FEED, STORIES, SEARCH BY PHONE & ADD FRIEND
    // -------------------------------------------------------------------------
    function renderStories() {
      const list = document.getElementById('jari-story-list');
      list.innerHTML = stories.map(s => `
        <button onclick="showToast('▶️ Memutar Jari Story: ${s.name}')" class="flex flex-col items-center shrink-0 gap-1">
          <div class="w-14 h-14 rounded-2xl p-0.5 ${s.unread ? 'bg-gradient-to-tr from-sj-gold to-amber-300' : 'bg-white/20'}">
            <img src="${s.img}" alt="${s.name}" class="w-full h-full object-cover rounded-[14px] border-2 border-sj-navy" />
          </div>
          <span class="text-[10px] text-slate-300 max-w-[60px] truncate">${s.name}</span>
        </button>
      `).join('');
    }

    function filterFeedTab(tab) {
      currentFeedFilter = tab;
      ['mengikuti', 'untukmu', 'sorotan'].forEach(t => {
        const btn = document.getElementById(`feed-tab-${t}`);
        if (t === tab) {
          btn.className = 'text-sj-gold border-b-2 border-sj-gold pb-1';
        } else {
          btn.className = 'text-slate-400 hover:text-white transition pb-1';
        }
      });
      renderSocialFeed();
    }

    function renderSocialFeed() {
      const container = document.getElementById('social-feed-container');
      const visiblePosts = socialPosts.filter(p => {
        if (currentUser.role !== 'master' && p.visibility === 'Hanya Saya' && p.authorId !== currentUser.id) {
          return false;
        }
        if (currentFeedFilter === 'mengikuti') return p.followingAuthor;
        if (currentFeedFilter === 'sorotan') return p.isSorotanDesa;
        return true;
      });

      if (visiblePosts.length === 0) {
        container.innerHTML = `<div class="p-8 text-center text-xs text-slate-400 bg-sj-navyLight rounded-2xl border border-white/10">Belum ada unggahan pada tab ini.</div>`;
        return;
      }

      container.innerHTML = visiblePosts.map(post => {
        const linkedProd = products.find(pr => pr.id === post.linkedProductId);
        return `
          <article class="relative rounded-3xl overflow-hidden border border-white/15 bg-sj-navyCard shadow-2xl">
            <!-- Full-bleed Vertical Media Card -->
            <div class="relative h-[430px] sm:h-[470px] w-full bg-black">
              <img src="${post.mediaUrl}" style="filter:${post.filter}" alt="Post" class="w-full h-full object-cover" />
              <div class="absolute inset-0 bg-gradient-to-t from-sj-navy via-sj-navy/25 to-black/40"></div>

              <!-- Top Author Bar -->
              <div class="absolute top-3 left-3 right-3 flex items-center justify-between">
                <div class="flex items-center gap-2 bg-black/45 backdrop-blur-md pr-3 pl-1.5 py-1 rounded-full border border-white/15">
                  <img src="${post.authorAvatar}" class="w-8 h-8 rounded-full object-cover border border-sj-gold" />
                  <div>
                    <div class="flex items-center gap-1">
                      <span class="text-xs font-extrabold text-white">${post.authorName}</span>
                      ${post.verified ? '<span class="text-sky-400 text-[10px]">✓</span>' : ''}
                    </div>
                    <div class="text-[9px] text-slate-300">${post.location} • ${post.visibility}</div>
                  </div>
                </div>
                <button onclick="toggleFollowPostAuthor('${post.id}')" class="px-3 py-1 rounded-full text-[11px] font-extrabold ${post.followingAuthor ? 'bg-white/20 text-white' : 'bg-sj-gold text-sj-navy'} transition">
                  ${post.followingAuthor ? 'Mengikuti' : '+ Ikuti'}
                </button>
              </div>

              <!-- Right Vertical Action Bar (Like, Comment, Share, Music Disc) -->
              <div class="absolute right-3 bottom-24 flex flex-col items-center gap-3.5 z-10">
                <button onclick="toggleLikePost('${post.id}')" class="flex flex-col items-center gap-0.5">
                  <div class="w-10 h-10 rounded-full bg-black/50 backdrop-blur-md border border-white/15 flex items-center justify-center ${post.likedByMe ? 'text-rose-500 scale-110' : 'text-white'} transition">
                    ♥
                  </div>
                  <span class="text-[10px] font-bold text-white">${formatRupiah(post.likes)}</span>
                </button>

                <button onclick="promptCommentPost('${post.id}')" class="flex flex-col items-center gap-0.5">
                  <div class="w-10 h-10 rounded-full bg-black/50 backdrop-blur-md border border-white/15 flex items-center justify-center text-white">
                    💬
                  </div>
                  <span class="text-[10px] font-bold text-white">${post.comments.length}</span>
                </button>

                <button onclick="showToast('🔗 Tautan unggahan SATUJARI disalin!')" class="flex flex-col items-center gap-0.5">
                  <div class="w-10 h-10 rounded-full bg-black/50 backdrop-blur-md border border-white/15 flex items-center justify-center text-white">
                    ↗
                  </div>
                  <span class="text-[10px] font-bold text-white">Bagikan</span>
                </button>

                <div class="w-9 h-9 rounded-full bg-gradient-to-tr from-sj-gold to-sj-navy border-2 border-white/40 flex items-center justify-center text-xs disc-spin">
                  🎵
                </div>
              </div>

              <!-- Bottom Caption & Product Link Overlay -->
              <div class="absolute bottom-3 left-3 right-16 space-y-2">
                <p class="text-xs text-white leading-relaxed line-clamp-3">${post.caption}</p>
                <div class="text-[10px] text-sj-gold font-semibold truncate">${post.music}</div>
                ${linkedProd ? `
                  <button onclick="openProductDetail('${linkedProd.id}')" class="flex items-center justify-between w-full px-3 py-2 rounded-xl bg-sj-gold/95 text-sj-navy font-extrabold text-[11px] shadow-lg">
                    <span class="truncate">🛍️ ${linkedProd.name}</span>
                    <span class="shrink-0 ml-2">Rp ${formatRupiah(linkedProd.price)} →</span>
                  </button>
                ` : ''}
              </div>
            </div>
          </article>
        `;
      }).join('');
    }

    function toggleLikePost(postId) {
      const post = socialPosts.find(p => p.id === postId);
      if (!post) return;
      post.likedByMe = !post.likedByMe;
      post.likes += post.likedByMe ? 1 : -1;
      renderSocialFeed();
    }

    function toggleFollowPostAuthor(postId) {
      const post = socialPosts.find(p => p.id === postId);
      if (!post) return;
      post.followingAuthor = !post.followingAuthor;
      currentUser.following += post.followingAuthor ? 1 : -1;
      syncAllUI();
      showToast(post.followingAuthor ? `Anda mengikuti ${post.authorName}` : `Berhenti mengikuti ${post.authorName}`);
    }

    function promptCommentPost(postId) {
      const post = socialPosts.find(p => p.id === postId);
      if (!post) return;
      post.comments.push({ user: currentUser.name, text: 'Mantap! Sukses selalu untuk kemajuan ekonomi desa kita 🙌' });
      renderSocialFeed();
      showToast('💬 Komentar Anda ditambahkan!');
    }

    // Search Viral Photos/Videos OR Registered Phone Numbers
    function handleGlobalSearch(query) {
      const box = document.getElementById('global-search-results');
      const clearBtn = document.getElementById('clear-search-btn');
      const q = query.trim().toLowerCase();

      if (!q) {
        box.classList.add('hidden');
        clearBtn.classList.add('hidden');
        return;
      }
      clearBtn.classList.remove('hidden');
      box.classList.remove('hidden');

      const matchedAccounts = accounts.filter(a => a.phone.includes(q) || a.name.toLowerCase().includes(q));
      const matchedPosts = socialPosts.filter(p => p.caption.toLowerCase().includes(q) || p.authorName.toLowerCase().includes(q));

      let html = '';
      if (matchedAccounts.length > 0) {
        html += `<div class="text-[10px] font-extrabold text-sj-gold uppercase">Akun Terdaftar (No. HP / Nama):</div>`;
        html += matchedAccounts.map(acc => `
          <div class="flex items-center justify-between p-2 rounded-xl bg-sj-navy/80 border border-white/10">
            <div class="flex items-center gap-2">
              <img src="${acc.avatar}" class="w-8 h-8 rounded-full object-cover" />
              <div>
                <div class="text-xs font-bold text-white">${acc.name} ${acc.verified ? '✓' : ''}</div>
                <div class="text-[10px] text-slate-400">📱 ${acc.phone} • ${acc.desa}, ${acc.kecamatan}</div>
              </div>
            </div>
            <button onclick="followAccountById('${acc.id}')" class="px-2.5 py-1 rounded-lg bg-sj-gold text-sj-navy text-[10px] font-extrabold">+ Berteman</button>
          </div>
        `).join('');
      }

      if (matchedPosts.length > 0) {
        html += `<div class="text-[10px] font-extrabold text-sky-400 uppercase mt-1">Foto & Video Viral Terkait:</div>`;
        html += matchedPosts.map(p => `
          <div onclick="clearGlobalSearch()" class="flex items-center gap-2 p-2 rounded-xl bg-sj-navy/80 border border-white/10 cursor-pointer hover:border-sj-gold">
            <img src="${p.mediaUrl}" class="w-10 h-10 rounded-lg object-cover" />
            <div class="text-[11px] text-slate-200 line-clamp-2">${p.caption}</div>
          </div>
        `).join('');
      }

      if (!html) {
        html = `<div class="text-xs text-slate-400 text-center py-2">Tidak ditemukan akun/konten untuk "${query}".</div>`;
      }
      box.innerHTML = html;
    }

    function clearGlobalSearch() {
      document.getElementById('global-social-search').value = '';
      document.getElementById('global-search-results').classList.add('hidden');
      document.getElementById('clear-search-btn').classList.add('hidden');
    }

    function openAddFriendModal() {
      document.getElementById('add-friend-modal').classList.remove('hidden');
      searchFriendByPhone('');
    }

    function searchFriendByPhone(query) {
      const container = document.getElementById('friend-phone-results');
      const q = query.trim();
      const list = accounts.filter(a => a.id !== currentUser.id && (!q || a.phone.includes(q) || a.name.toLowerCase().includes(q.toLowerCase())));
      container.innerHTML = list.map(acc => `
        <div class="flex items-center justify-between p-2.5 rounded-2xl bg-sj-navyLight border border-white/10">
          <div class="flex items-center gap-2.5">
            <img src="${acc.avatar}" class="w-10 h-10 rounded-xl object-cover border border-sj-gold/50" />
            <div>
              <div class="text-xs font-extrabold text-white">${acc.name} ${acc.verified ? '<span class="text-sky-400">✓</span>' : ''}</div>
              <div class="text-[10px] text-sj-gold font-semibold">📱 ${acc.phone}</div>
              <div class="text-[10px] text-slate-400">${acc.entityType} • ${acc.desa}</div>
            </div>
          </div>
          <button onclick="followAccountById('${acc.id}')" class="px-3 py-1.5 rounded-xl bg-sj-gold text-sj-navy text-[11px] font-extrabold hover:brightness-105">
            + Tambah
          </button>
        </div>
      `).join('');
    }

    function followAccountById(accId) {
      const target = accounts.find(a => a.id === accId);
      if (!target) return;
      target.followers += 1;
      currentUser.following += 1;
      syncAllUI();
      showToast(`🤝 Anda sekarang berteman & mengikuti ${target.name}!`);
    }

    // -------------------------------------------------------------------------
    // 8. UPLOAD STUDIO (PHOTO, VIDEO, STORY, PRIVACY VISIBILITY)
    // -------------------------------------------------------------------------
    function openUploadModal(target = 'feed') {
      document.getElementById('upload-modal').classList.remove('hidden');
      setUploadTarget(target);

      const prodSelect = document.getElementById('upload-product-link');
      prodSelect.innerHTML = '<option value="">Tanpa Tautan Produk</option>' +
        products.map(p => `<option value="${p.id}">${p.name} (Rp ${formatRupiah(p.price)})</option>`).join('');
    }

    function setUploadTarget(target) {
      currentUploadTarget = target;
      const fBtn = document.getElementById('up-mode-feed');
      const sBtn = document.getElementById('up-mode-story');
      if (target === 'feed') {
        fBtn.className = 'py-2 rounded-xl bg-sj-gold text-sj-navy text-xs font-extrabold';
        sBtn.className = 'py-2 rounded-xl bg-sj-navyLight text-slate-300 text-xs font-bold';
      } else {
        sBtn.className = 'py-2 rounded-xl bg-sj-gold text-sj-navy text-xs font-extrabold';
        fBtn.className = 'py-2 rounded-xl bg-sj-navyLight text-slate-300 text-xs font-bold';
      }
    }

    function submitNewPost() {
      const mediaUrl = document.getElementById('upload-media-preset').value;
      const filter = document.getElementById('upload-filter').value;
      const music = document.getElementById('upload-music').value;
      const caption = document.getElementById('upload-caption').value.trim() || 'Aksi nyata membangun ekonomi desa bersama SATUJARI! 🇮🇩';
      const visibility = document.getElementById('upload-visibility').value;
      const linkedProductId = document.getElementById('upload-product-link').value;

      if (currentUploadTarget === 'story') {
        stories.unshift({
          id: 'st-' + Date.now(),
          name: currentUser.name.slice(0, 12),
          img: mediaUrl,
          unread: true
        });
        renderStories();
        closeModal('upload-modal');
        showToast('✨ Jari Story berhasil dipublikasikan!');
        return;
      }

      socialPosts.unshift({
        id: 'post-' + Date.now(),
        authorId: currentUser.id,
        authorName: currentUser.name,
        authorPhone: currentUser.phone,
        authorAvatar: currentUser.avatar,
        verified: currentUser.verified,
        location: `Desa ${currentUser.desa}, Kec. ${currentUser.kecamatan}`,
        mediaUrl,
        filter,
        music,
        caption,
        visibility,
        likes: 1,
        likedByMe: true,
        followingAuthor: true,
        comments: [],
        linkedProductId: linkedProductId || null,
        isSorotanDesa: currentUser.role === 'merchant'
      });

      document.getElementById('upload-caption').value = '';
      closeModal('upload-modal');
      switchMainTab('beranda');
      renderSocialFeed();
      renderProfilePostsAndProducts();
      showToast(`🚀 Unggahan berhasil diterbitkan (Privasi: ${visibility})!`);
    }

    // -------------------------------------------------------------------------
    // 9. LIVE STREAM & KERANJANG BIRU
    // -------------------------------------------------------------------------
    function openLiveStreamModal() {
      document.getElementById('livestream-modal').classList.remove('hidden');
      const badge = document.getElementById('live-eligibility-badge');
      const eligible = currentUser.followers >= 1000 || currentUser.liveApproved;
      badge.textContent = eligible ? '✓ Siap Live Stream' : '⚠ Butuh 1.000 Follower / 500rb Coin';
      renderBlueCartItems();
    }

    function activateLiveWithCoin() {
      if (currentUser.coin < 500000) {
        showToast('Saldo JARI COIN tidak mencukupi (Butuh 500.000 JARI COIN).', 'error');
        return;
      }
      currentUser.coin -= 500000;
      currentUser.liveApproved = true;
      platformCommissionTotal += 500000;
      syncAllUI();
      openLiveStreamModal();
      showToast('📡 Aktivasi instan Live Stream berhasil (500.000 JARI COIN) & terverifikasi!');
    }

    function toggleBlueCartDrawer(open) {
      const el = document.getElementById('blue-cart-drawer');
      if (open) {
        el.classList.remove('hidden');
        renderBlueCartItems();
      } else {
        el.classList.add('hidden');
      }
    }

    function renderBlueCartItems() {
      const container = document.getElementById('blue-cart-items-list');
      container.innerHTML = products.slice(0, 4).map(p => `
        <div class="flex items-center justify-between gap-2.5 p-2.5 rounded-2xl bg-sj-navyLight border border-sky-400/30">
          <img src="${p.image}" class="w-14 h-14 rounded-xl object-cover" />
          <div class="flex-1 min-w-0">
            <div class="flex items-center gap-1">
              <span class="px-1.5 py-0.5 rounded bg-sky-500/20 text-sky-300 text-[9px] font-bold">5 Foto + Video 39d</span>
              <span class="px-1.5 py-0.5 rounded bg-sj-gold/20 text-sj-gold text-[9px] font-bold">Ultra HD</span>
            </div>
            <div class="text-xs font-extrabold text-white truncate mt-0.5">${p.name}</div>
            <div class="text-xs font-bold text-sj-gold">Rp ${formatRupiah(p.price)}</div>
          </div>
          <button onclick="addToCart('${p.id}'); toggleBlueCartDrawer(false); closeModal('livestream-modal'); openCartModal();" class="px-3 py-2 rounded-xl bg-sky-500 text-white text-[11px] font-extrabold shrink-0">
            Beli
          </button>
        </div>
      `).join('');
    }

    // -------------------------------------------------------------------------
    // 10. SJ SHOP: AI PROMO SLIDER, CATEGORIES, CIANJUR FILTER, PRODUCT DETAIL
    // -------------------------------------------------------------------------
    function renderAiPromoBanner() {
      const banner = document.getElementById('ai-promo-banner');
      if (!banner) return;
      const slide = AI_PROMO_SLIDES[currentPromoSlide];
      banner.innerHTML = `
        <img src="${slide.img}" class="w-full h-full object-cover" />
        <div class="absolute inset-0 bg-gradient-to-r from-sj-navy via-sj-navy/85 to-transparent p-4 flex flex-col justify-between">
          <div>
            <span class="inline-block px-2 py-0.5 rounded-full bg-sj-gold text-sj-navy text-[9px] font-black tracking-wider">${slide.badge}</span>
            <h4 class="text-sm sm:text-base font-display font-extrabold text-white mt-1.5 leading-snug max-w-[260px]">${slide.title}</h4>
            <p class="text-[11px] text-slate-300 mt-1 max-w-[250px] line-clamp-2">${slide.desc}</p>
          </div>
          <div class="flex items-center justify-between">
            <button onclick="nextPromoSlide()" class="px-3 py-1.5 rounded-xl bg-sj-gold text-sj-navy text-[11px] font-extrabold">${slide.cta} →</button>
            <div class="flex gap-1">
              ${AI_PROMO_SLIDES.map((_, idx) => `<span class="w-2 h-2 rounded-full ${idx === currentPromoSlide ? 'bg-sj-gold w-4' : 'bg-white/40'} transition-all"></span>`).join('')}
            </div>
          </div>
        </div>
      `;
    }

    function nextPromoSlide() {
      currentPromoSlide = (currentPromoSlide + 1) % AI_PROMO_SLIDES.length;
      renderAiPromoBanner();
    }

    function renderShopCategories() {
      const grid = document.getElementById('shop-categories-grid');
      grid.innerHTML = SHOP_CATEGORIES.map(cat => {
        const active = currentShopCategory === cat.id;
        return `
          <button onclick="selectShopCategory('${cat.id}')" class="p-2 rounded-2xl border ${active ? 'border-sj-gold bg-sj-navyCard shadow-md shadow-sj-gold/15' : 'border-white/10 bg-sj-navyLight/80 hover:border-sj-gold/50'} flex flex-col items-center text-center transition">
            <span class="text-xl mb-1">${cat.icon}</span>
            <span class="text-[10px] font-extrabold ${active ? 'text-sj-gold' : 'text-white'} leading-tight">${cat.label}</span>
            <span class="text-[8px] text-slate-400 mt-0.5 line-clamp-1">${cat.sub}</span>
          </button>
        `;
      }).join('');
    }

    function selectShopCategory(catId) {
      currentShopCategory = catId;
      renderShopCategories();

      // Toggle contextual sub-filters
      document.getElementById('jari-desa-filter-box').classList.toggle('hidden', catId !== 'JARI DESA');
      document.getElementById('jari-tukang-filter-box').classList.toggle('hidden', catId !== 'JARI TUKANG');
      document.getElementById('jari-panen-filter-box').classList.toggle('hidden', catId !== 'JARI PANEN');

      document.getElementById('active-shop-cat-title').textContent = catId === 'SEMUA' ? 'Semua Etalase Unggulan' : `Kategori ${catId}`;
      renderShopProducts();
    }

    function onShopKecamatanChange() {
      populateDesaDropdown('shop-cianjur-kec', 'shop-cianjur-desa', true);
      renderShopProducts();
    }

    function renderShopProducts() {
      const grid = document.getElementById('shop-products-grid');
      const query = (document.getElementById('shop-search-input')?.value || '').trim().toLowerCase();
      const selectedKec = document.getElementById('shop-cianjur-kec')?.value || 'SEMUA';
      const selectedDesa = document.getElementById('shop-cianjur-desa')?.value || 'SEMUA';

      const filtered = products.filter(p => {
        if (currentShopCategory !== 'SEMUA' && p.category !== currentShopCategory) return false;
        if (query && !p.name.toLowerCase().includes(query) && !p.merchantName.toLowerCase().includes(query) && !p.category.toLowerCase().includes(query)) return false;
        if (currentShopCategory === 'JARI DESA') {
          if (selectedKec !== 'SEMUA' && p.kecamatan !== selectedKec) return false;
          if (selectedDesa !== 'SEMUA' && p.desa !== selectedDesa) return false;
        }
        return true;
      });

      document.getElementById('product-count-label').textContent = `${filtered.length} Item`;

      if (filtered.length === 0) {
        grid.innerHTML = `<div class="col-span-2 p-6 text-center text-xs text-slate-400 bg-sj-navyLight rounded-2xl border border-white/10">Belum ada produk/jasa pada filter wilayah/kategori ini.</div>`;
        return;
      }

      grid.innerHTML = filtered.map(p => `
        <div class="rounded-2xl overflow-hidden bg-sj-navyLight border border-white/10 hover:border-sj-gold/50 flex flex-col justify-between shadow-lg transition">
          <div onclick="openProductDetail('${p.id}')" class="cursor-pointer">
            <div class="relative h-36 bg-black">
              <img src="${p.image}" alt="${p.name}" class="w-full h-full object-cover" />
              <span class="absolute top-2 left-2 px-2 py-0.5 rounded-md bg-sj-gold text-sj-navy text-[9px] font-black">${p.bestBadge}</span>
              <span class="absolute bottom-2 right-2 px-1.5 py-0.5 rounded bg-black/70 text-white text-[9px]">📷 ${p.photoCount} • 🎬 60d</span>
            </div>
            <div class="p-2.5 space-y-1">
              <div class="text-[9px] font-bold text-sj-gold uppercase">${p.category} • ${p.entityType}</div>
              <h4 class="text-xs font-extrabold text-white line-clamp-2 leading-snug">${p.name}</h4>
              <div class="text-sm font-display font-extrabold text-sj-gold">Rp ${formatRupiah(p.price)}</div>
              <div class="flex items-center justify-between text-[10px] text-slate-400 pt-1">
                <span class="truncate max-w-[100px]">✓ ${p.merchantName}</span>
                <span class="text-amber-300 font-bold">★ ${p.rating}</span>
              </div>
              <div class="text-[9px] text-slate-400">📍 ${p.desa}, ${p.kecamatan}</div>
            </div>
          </div>
          <div class="px-2.5 pb-2.5 pt-1 flex gap-1.5">
            <button onclick="addToCart('${p.id}')" class="flex-1 py-1.5 rounded-xl bg-sj-gold text-sj-navy text-[11px] font-extrabold hover:brightness-105">
              + Keranjang
            </button>
            <button onclick="openProductDetail('${p.id}')" class="px-2.5 py-1.5 rounded-xl bg-sj-navyCard border border-white/15 text-[11px] text-white font-bold">
              Detail
            </button>
          </div>
        </div>
      `).join('');
    }

    function openProductDetail(prodId) {
      const p = products.find(item => item.id === prodId);
      if (!p) return;
      const modal = document.getElementById('product-detail-modal');
      const content = document.getElementById('product-detail-content');

      content.innerHTML = `
        <div class="relative h-56 bg-black">
          <img src="${p.image}" class="w-full h-full object-cover" />
          <button onclick="closeModal('product-detail-modal')" class="absolute top-3 right-3 px-3 py-1.5 rounded-full bg-black/65 text-white text-xs font-bold">Tutup ✕</button>
          <div class="absolute bottom-3 left-3 flex gap-1.5">
            <span class="px-2.5 py-1 rounded-lg bg-sj-gold text-sj-navy text-[10px] font-black">${p.bestBadge}</span>
            <span class="px-2.5 py-1 rounded-lg bg-black/70 text-white text-[10px] font-semibold">📷 ${p.photoCount} Foto Ultra HD + 🎬 Video 60 Detik</span>
          </div>
        </div>
        <div class="p-4 space-y-3.5">
          <div>
            <div class="text-[10px] font-extrabold text-sj-gold uppercase">${p.category}</div>
            <h3 class="text-base font-extrabold text-white mt-0.5">${p.name}</h3>
            <div class="text-xl font-display font-extrabold text-sj-gold mt-1">Rp ${formatRupiah(p.price)} <span class="text-xs font-normal text-slate-400">(${formatRupiah(p.price)} JARI COIN)</span></div>
          </div>

          <!-- Merchant Profile & Accumulated Rating Card -->
          <div class="p-3 rounded-2xl bg-sj-navyCard border border-sj-gold/30 flex items-center justify-between">
            <div>
              <div class="flex items-center gap-1.5">
                <span class="text-xs font-extrabold text-white">${p.merchantName}</span>
                <span class="text-sky-400 text-xs">✓</span>
              </div>
              <div class="text-[10px] text-slate-300">${p.entityType} • Desa ${p.desa}, Kec. ${p.kecamatan}</div>
              <div class="text-[10px] text-emerald-300 mt-0.5">Terjual ${p.sold}x • Rekomendasi Sistem</div>
            </div>
            <div class="text-right">
              <div class="text-base font-extrabold text-amber-300">★ ${p.rating}</div>
              <div class="text-[9px] text-slate-400">Akumulasi Bintang</div>
            </div>
          </div>

          <div>
            <h4 class="text-xs font-extrabold text-white mb-1">Deskripsi Produk / Layanan:</h4>
            <p class="text-xs text-slate-300 leading-relaxed">${p.desc}</p>
          </div>

          <!-- Reviews Section -->
          <div class="space-y-2">
            <h4 class="text-xs font-extrabold text-white">Ulasan Pembeli (${p.reviews.length}):</h4>
            ${p.reviews.length ? p.reviews.map(r => `
              <div class="p-2.5 rounded-xl bg-sj-navyLight border border-white/10 text-xs">
                <div class="flex justify-between font-bold text-white">
                  <span>${r.user}</span>
                  <span class="text-amber-300">${'★'.repeat(r.stars)}</span>
                </div>
                <p class="text-slate-300 text-[11px] mt-1">${r.text}</p>
              </div>
            `).join('') : '<p class="text-[11px] text-slate-400">Jadilah pembeli pertama yang memberikan ulasan bintang 1–5!</p>'}
          </div>

          <button onclick="addToCart('${p.id}'); closeModal('product-detail-modal'); openCartModal();" class="w-full py-3.5 rounded-xl bg-gradient-to-r from-sj-gold to-sj-goldBright text-sj-navy font-extrabold text-sm shadow-lg">
            Beli Sekarang via SJ Shop
          </button>
        </div>
      `;
      modal.classList.remove('hidden');
    }

    // -------------------------------------------------------------------------
    // 11. CART, CHECKOUT & TRANSPARENT COMMISSION CALCULATION (WITH ONGKIR!)
    // -------------------------------------------------------------------------
    function addToCart(prodId) {
      const existing = cart.find(c => c.productId === prodId);
      if (existing) existing.qty += 1;
      else cart.push({ productId: prodId, qty: 1 });
      updateCartBadge();
      showToast('🛍️ Ditambahkan ke Keranjang SJ Shop!');
    }

    function updateCartBadge() {
      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      document.getElementById('cart-badge-count').textContent = totalQty;
    }

    function openCartModal() {
      document.getElementById('cart-modal').classList.remove('hidden');
      renderCartItems();
      recalculateCheckout();
    }

    function renderCartItems() {
      const container = document.getElementById('cart-items-container');
      if (cart.length === 0) {
        container.innerHTML = `<div class="p-4 text-center text-xs text-slate-400 bg-sj-navyLight rounded-xl">Keranjang belanja kosong.</div>`;
        return;
      }
      container.innerHTML = cart.map((item, idx) => {
        const p = products.find(pr => pr.id === item.productId);
        return `
          <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl bg-sj-navyLight border border-white/10">
            <div class="min-w-0 flex-1">
              <div class="text-xs font-extrabold text-white truncate">${p.name}</div>
              <div class="text-[10px] text-sj-gold">${p.merchantName} (${p.entityType})</div>
              <div class="text-xs font-bold text-slate-200 mt-0.5">Rp ${formatRupiah(p.price)} x ${item.qty}</div>
            </div>
            <div class="flex items-center gap-1.5">
              <button onclick="changeCartQty(${idx}, -1)" class="w-6 h-6 rounded bg-white/10 text-xs font-bold">-</button>
              <span class="text-xs font-bold">${item.qty}</span>
              <button onclick="changeCartQty(${idx}, 1)" class="w-6 h-6 rounded bg-sj-gold text-sj-navy text-xs font-bold">+</button>
            </div>
          </div>
        `;
      }).join('');
    }

    function changeCartQty(idx, delta) {
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) cart.splice(idx, 1);
      updateCartBadge();
      renderCartItems();
      recalculateCheckout();
    }

    function recalculateCheckout() {
      const box = document.getElementById('checkout-summary-box');
      if (cart.length === 0) {
        box.innerHTML = '<div class="text-slate-400">Tambahkan produk untuk melihat rincian.</div>';
        return null;
      }

      let subtotal = 0;
      let isBumdesOrKopdes = false;
      cart.forEach(item => {
        const p = products.find(pr => pr.id === item.productId);
        subtotal += p.price * item.qty;
        if (p.entityType === 'BUMDesa' || p.entityType === 'KOPDES MERAH PUTIH') {
          isBumdesOrKopdes = true;
        }
      });

      const courierVal = document.getElementById('checkout-courier').value.split('|');
      const ongkir = Number(courierVal[0]);
      const courierName = courierVal[1];

      // IMPORTANT BUSINESS RULE: Percentage deduction is calculated INCLUDING shipping cost (Ongkir)!
      const grossTotal = subtotal + ongkir;
      const platformRate = isBumdesOrKopdes ? 0.05 : 0.10;
      const peduliRate = 0.025;

      const platformFee = Math.round(grossTotal * platformRate);
      const peduliFee = Math.round(grossTotal * peduliRate);
      const sellerNet = grossTotal - platformFee - peduliFee;

      box.innerHTML = `
        <div class="flex justify-between text-slate-300"><span>Subtotal Produk/Jasa:</span><span>Rp ${formatRupiah(subtotal)}</span></div>
        <div class="flex justify-between text-slate-300"><span>Ongkos Kirim (${courierName.split(' ')[0]}):</span><span>Rp ${formatRupiah(ongkir)}</span></div>
        <div class="flex justify-between text-sm font-extrabold text-sj-gold pt-1 border-t border-white/10">
          <span>Total Bayar (Termasuk Ongkir):</span>
          <span>Rp ${formatRupiah(grossTotal)}</span>
        </div>
        <div class="pt-2 mt-2 border-t border-white/10 space-y-1 text-[10px] text-slate-300">
          <div class="font-bold text-sky-300">Alokasi Otomatis Sistem (Dihitung dari Total + Ongkir):</div>
          <div class="flex justify-between">
            <span>• Komisi Sistem (${isBumdesOrKopdes ? '5% BUMDesa/Kopdes' : '10% Merchant/Tukang'}):</span>
            <span class="text-white font-semibold">Rp ${formatRupiah(platformFee)}</span>
          </div>
          <div class="flex justify-between">
            <span>• Sisihan Sosial JARI PEDULI (2,5%):</span>
            <span class="text-emerald-300 font-semibold">Rp ${formatRupiah(peduliFee)}</span>
          </div>
          <div class="flex justify-between">
            <span>• Pendapatan Bersih Penjual:</span>
            <span class="text-sj-gold font-bold">Rp ${formatRupiah(sellerNet)}</span>
          </div>
        </div>
      `;

      return { subtotal, ongkir, courierName, grossTotal, isBumdesOrKopdes, platformFee, peduliFee, sellerNet };
    }

    function processCheckout() {
      const calc = recalculateCheckout();
      if (!calc) {
        showToast('Keranjang belanja masih kosong.', 'error');
        return;
      }

      const payMethod = document.getElementById('checkout-payment').value;
      if (payMethod === 'JARI COIN') {
        if (currentUser.coin < calc.grossTotal) {
          showToast('Saldo JARI COIN tidak mencukupi. Silakan Top-Up atau pilih QRIS/Bank/COD.', 'error');
          return;
        }
        currentUser.coin -= calc.grossTotal;
      }

      // Update Secret JARI PEDULI Wallet, Platform Revenue, Seller Balance & Master Ledger
      jariPeduliSecretBalance += calc.peduliFee;
      platformCommissionTotal += calc.platformFee;

      const firstProd = products.find(pr => pr.id === cart[0].productId);
      const sellerAcc = accounts.find(a => a.id === firstProd.merchantId);
      if (sellerAcc) sellerAcc.coin += calc.sellerNet;

      transactionLedger.unshift({
        id: 'TRX-SJ-' + Math.floor(1000 + Math.random() * 9000),
        time: 'Baru saja',
        buyer: currentUser.name,
        seller: firstProd.merchantName,
        entityType: firstProd.entityType,
        itemTotal: calc.subtotal,
        ongkir: calc.ongkir,
        grossTotal: calc.grossTotal,
        platformFeePct: calc.isBumdesOrKopdes ? '5%' : '10%',
        platformFeeRp: calc.platformFee,
        jariPeduliPct: '2.5%',
        jariPeduliRp: calc.peduliFee,
        sellerNetRp: calc.sellerNet,
        method: payMethod
      });

      inboxMessages.unshift({
        id: 'msg-' + Date.now(),
        sender: 'Escrow & Logistik SATUJARI',
        time: 'Baru saja',
        unread: true,
        isPeduli: false,
        title: `Pembayaran Berhasil (${payMethod}) — Rp ${formatRupiah(calc.grossTotal)}`,
        body: `Pesanan Anda melalui ${calc.courierName} sedang diproses oleh ${firstProd.merchantName}. Sebesar Rp ${formatRupiah(calc.peduliFee)} (2,5%) telah otomatis disisihkan ke dompet sosial JARI PEDULI.`
      });

      cart = [];
      closeModal('cart-modal');
      syncAllUI();
      showToast('✅ Transaksi berhasil! Tercatat real-time di SATUJARIMASTER.');
    }

    // -------------------------------------------------------------------------
    // 12. JARI COIN WALLET OPERATIONS (TOP-UP, TRANSFER, WITHDRAW)
    // -------------------------------------------------------------------------
    function openWalletModal(tab = 'topup') {
      document.getElementById('wallet-modal').classList.remove('hidden');
      switchWalletTab(tab);
    }

    function switchWalletTab(tab) {
      ['topup', 'transfer', 'withdraw'].forEach(t => {
        document.getElementById(`wallet-form-${t}`).classList.toggle('hidden', t !== tab);
        const btn = document.getElementById(`wtab-${t}`);
        btn.className = t === tab
          ? 'py-2 rounded-lg bg-sj-gold text-sj-navy text-xs font-extrabold'
          : 'py-2 rounded-lg text-slate-300 text-xs font-bold';
      });
    }

    function executeWalletTopup() {
      const amount = Number(document.getElementById('topup-amount').value);
      const method = document.getElementById('topup-method').value;
      if (amount < 10000) {
        showToast('Minimal Top-Up adalah 10.000 JARI COIN.', 'error');
        return;
      }
      currentUser.coin += amount;
      syncAllUI();
      closeModal('wallet-modal');
      showToast(`✅ Top-Up ${formatRupiah(amount)} JARI COIN via ${method} berhasil!`);
    }

    function executeWalletTransfer() {
      const phone = document.getElementById('transfer-phone').value.trim();
      const amount = Number(document.getElementById('transfer-amount').value);
      const target = accounts.find(a => a.phone === phone);
      if (!target) {
        showToast('Nomor HP penerima tidak ditemukan di SATUJARI.', 'error');
        return;
      }
      if (amount <= 0 || currentUser.coin < amount) {
        showToast('Saldo JARI COIN tidak mencukupi.', 'error');
        return;
      }
      currentUser.coin -= amount;
      target.coin += amount;
      syncAllUI();
      closeModal('wallet-modal');
      showToast(`⇄ Berhasil mengirim ${formatRupiah(amount)} JARI COIN ke ${target.name}!`);
    }

    function executeWalletWithdraw() {
      const bank = document.getElementById('withdraw-bank').value;
      const rek = document.getElementById('withdraw-account').value.trim();
      const amount = Number(document.getElementById('withdraw-amount').value);
      if (!rek) {
        showToast('Masukkan nomor rekening / e-wallet tujuan.', 'error');
        return;
      }
      if (amount < 10000 || currentUser.coin < amount) {
        showToast('Saldo tidak mencukupi (Minimal konversi 10.000 JARI COIN).', 'error');
        return;
      }
      currentUser.coin -= amount;
      syncAllUI();
      closeModal('wallet-modal');
      showToast(`🏦 Konversi Rp ${formatRupiah(amount)} ke ${bank} (${rek}) sedang diproses!`);
    }

    // -------------------------------------------------------------------------
    // 13. JARI PEDULI DONATION + AUTOMATIC LONG THANK YOU MESSAGE IN INBOX
    // -------------------------------------------------------------------------
    function openJariPeduliModal() {
      document.getElementById('jari-peduli-modal').classList.remove('hidden');
    }

    function submitJariPeduliDonation() {
      const amount = Number(document.getElementById('donasi-amount').value);
      if (amount < 100) {
        showToast('Minimal donasi JARI PEDULI adalah 100 JARI COIN.', 'error');
        return;
      }
      if (currentUser.coin < amount) {
        showToast('Saldo JARI COIN tidak mencukupi.', 'error');
        return;
      }

      currentUser.coin -= amount;
      jariPeduliSecretBalance += amount;

      // Automatic warm, long thank-you message sent directly to user's Inbox
      inboxMessages.unshift({
        id: 'msg-peduli-' + Date.now(),
        sender: 'Tim SATUJARI PEDULI & Pengembang',
        time: 'Baru saja',
        unread: true,
        isPeduli: true,
        title: `💚 Terima Kasih atas Donasi Mulia Anda (${formatRupiah(amount)} JARI COIN)`,
        body: `Assalamu'alaikum Wr. Wb. / Salam Sejahtera Sahabat Baik ${currentUser.name},\n\nDari lubuk hati yang paling dalam, seluruh keluarga besar SATUJARI bersama Tim Relawan SATUJARI PEDULI mengucapkan terima kasih yang sebesar-besarnya atas kepedulian dan ketulusan Anda berdonasi sebesar ${formatRupiah(amount)} JARI COIN (setara Rp ${formatRupiah(amount)}).\n\nSetiap keping kebaikan yang dimulai dari ujung jari Anda merupakan cahaya harapan bagi saudara-saudara kita yang membutuhkan di desa dan pelosok daerah. Amanah donasi ini akan kami himpun dan salurkan secara langsung setiap bulan dalam program sosial kemanusiaan SATUJARI PEDULI. Semoga kebaikan Anda dibalas dengan kesehatan, keberkahan rezeki yang berlipat ganda, serta kebahagiaan bagi keluarga. Satu Jari Sejuta Aksi, Satu Jari Membangun Negeri!`
      });

      closeModal('jari-peduli-modal');
      syncAllUI();
      switchMainTab('pesan');
      showToast('💚 Donasi JARI PEDULI terkirim! Cek pesan ucapan terima kasih di Kotak Pesan.');
    }

    // -------------------------------------------------------------------------
    // 14. MESSAGES INBOX
    // -------------------------------------------------------------------------
    function renderMessagesInbox() {
      const container = document.getElementById('messages-list-container');
      const unreadCount = inboxMessages.filter(m => m.unread).length;
      document.getElementById('unread-msg-badge').textContent = `${unreadCount} Baru`;
      document.getElementById('nav-msg-dot').classList.toggle('hidden', unreadCount === 0);

      container.innerHTML = inboxMessages.map(m => `
        <div onclick="markMessageRead('${m.id}')" class="p-3.5 rounded-2xl border ${m.isPeduli ? 'bg-emerald-950/60 border-emerald-400/50' : 'bg-sj-navyLight border-white/10'} space-y-1.5 cursor-pointer">
          <div class="flex items-center justify-between">
            <span class="text-xs font-extrabold ${m.isPeduli ? 'text-emerald-300' : 'text-sj-gold'}">${m.sender}</span>
            <span class="text-[10px] text-slate-400">${m.time} ${m.unread ? '• <b class="text-sj-gold">BARU</b>' : ''}</span>
          </div>
          <div class="text-xs font-bold text-white">${m.title}</div>
          <p class="text-[11px] text-slate-300 leading-relaxed whitespace-pre-line">${m.body}</p>
        </div>
      `).join('');
    }

    function markMessageRead(id) {
      const msg = inboxMessages.find(m => m.id === id);
      if (msg) msg.unread = false;
      renderMessagesInbox();
    }

    // -------------------------------------------------------------------------
    // 15. PROFILE EDITING & MERCHANT ETALASE MANAGEMENT
    // -------------------------------------------------------------------------
    function openEditProfileModal() {
      document.getElementById('edit-prof-name').value = currentUser.name;
      document.getElementById('edit-prof-avatar').value = currentUser.avatar;
      document.getElementById('edit-prof-cover').value = currentUser.cover;
      document.getElementById('edit-prof-bio').value = currentUser.bio;
      document.getElementById('edit-profile-modal').classList.remove('hidden');
    }

    function saveProfileChanges() {
      const newName = document.getElementById('edit-prof-name').value.trim();
      if (newName) currentUser.name = newName.slice(0, 30);
      currentUser.avatar = document.getElementById('edit-prof-avatar').value;
      currentUser.cover = document.getElementById('edit-prof-cover').value;
      currentUser.bio = document.getElementById('edit-prof-bio').value.trim();
      closeModal('edit-profile-modal');
      syncAllUI();
      showToast('✓ Profil & latar dashboard berhasil diperbarui!');
    }

    function updateAccountPrivacy(mode) {
      currentUser.privacy = mode;
      showToast(`Pengaturan privasi diubah ke: Akun ${mode}`);
    }

    function openAddProductModal() {
      document.getElementById('add-product-modal').classList.remove('hidden');
    }

    function submitNewMerchantProduct() {
      const name = document.getElementById('new-prod-name').value.trim();
      const cat = document.getElementById('new-prod-cat').value;
      const price = Number(document.getElementById('new-prod-price').value);
      const desc = document.getElementById('new-prod-desc').value.trim();

      if (!name || price <= 0) {
        showToast('Lengkapi nama produk/jasa dan harga.', 'error');
        return;
      }

      products.unshift({
        id: 'prod-' + Date.now(),
        name,
        category: cat,
        price,
        merchantId: currentUser.id,
        merchantName: currentUser.name,
        entityType: currentUser.entityType,
        kecamatan: currentUser.kecamatan,
        desa: currentUser.desa,
        rating: 5.0,
        sold: 1,
        bestBadge: 'BARU & UNGGULAN',
        photoCount: 10,
        hasVideo60s: true,
        image: 'https://images.unsplash.com/photo-1523275335684-37898b6baf30?auto=format&fit=crop&w=800&q=85',
        desc: desc || 'Produk berkualitas asli dari mitra terverifikasi SATUJARI.',
        reviews: []
      });

      document.getElementById('new-prod-name').value = '';
      closeModal('add-product-modal');
      syncAllUI();
      showToast('🎉 Produk baru berhasil masuk ke etalase SJ Shop!');
    }

    function renderProfilePostsAndProducts() {
      const myProdList = document.getElementById('my-merchant-products-list');
      const myProds = products.filter(p => p.merchantId === currentUser.id);
      myProdList.innerHTML = myProds.length ? myProds.map(p => `
        <div class="flex items-center justify-between p-2.5 rounded-xl bg-sj-navy border border-white/10 text-xs">
          <div class="truncate pr-2">
            <div class="font-bold text-white truncate">${p.name}</div>
            <div class="text-[10px] text-sj-gold">${p.category} • Rp ${formatRupiah(p.price)} • ★ ${p.rating}</div>
          </div>
          <span class="px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300 text-[9px] font-bold shrink-0">Aktif</span>
        </div>
      `).join('') : '<p class="text-[11px] text-slate-400">Belum ada produk di etalase akun ini.</p>';

      const postsGrid = document.getElementById('profile-posts-grid');
      const myPosts = socialPosts.filter(p => p.authorId === currentUser.id);
      postsGrid.innerHTML = myPosts.length ? myPosts.map(p => `
        <div class="relative rounded-2xl overflow-hidden h-36 border border-white/10">
          <img src="${p.mediaUrl}" class="w-full h-full object-cover" />
          <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-transparent to-transparent p-2 flex flex-col justify-end">
            <div class="text-[10px] text-white line-clamp-2">${p.caption}</div>
            <div class="text-[9px] text-sj-gold mt-0.5">♥ ${p.likes} • ${p.visibility}</div>
          </div>
        </div>
      `).join('') : '<p class="col-span-2 text-[11px] text-slate-400">Belum ada unggahan pribadi.</p>';
    }

    // -------------------------------------------------------------------------
    // 16. SATUJARIMASTER CONTROL CENTER (FOUNDER FULL AUDIT & MODERATION)
    // -------------------------------------------------------------------------
    function openMasterPanel() {
      document.getElementById('master-panel-modal').classList.remove('hidden');
      document.getElementById('master-jaripeduli-total').textContent = `Rp ${formatRupiah(jariPeduliSecretBalance)}`;
      document.getElementById('master-platform-revenue').textContent = `Rp ${formatRupiah(platformCommissionTotal)}`;
      document.getElementById('master-tx-count').textContent = `${transactionLedger.length} Transaksi`;
      switchMasterTab('users');
    }

    function switchMasterTab(tab) {
      ['users', 'content', 'ledger'].forEach(t => {
        const btn = document.getElementById(`mtab-${t}`);
        btn.className = t === tab
          ? 'py-2 rounded-lg bg-sj-gold text-sj-navy font-extrabold'
          : 'py-2 rounded-lg text-slate-300';
      });

      const body = document.getElementById('master-tab-body');

      if (tab === 'users') {
        body.innerHTML = accounts.map(acc => `
          <div class="p-3 rounded-2xl bg-sj-navyLight border border-white/10 flex flex-col sm:flex-row sm:items-center justify-between gap-2.5 text-xs">
            <div>
              <div class="flex items-center gap-1.5">
                <span class="font-extrabold text-white">${acc.name}</span>
                <span class="px-2 py-0.5 rounded-full text-[9px] font-bold ${acc.verified ? 'bg-sky-500/20 text-sky-300' : 'bg-amber-500/20 text-amber-300'}">
                  ${acc.verified ? '✓ Premium Terverifikasi' : '⏳ Belum Verifikasi'}
                </span>
              </div>
              <div class="text-[10px] text-slate-400 mt-0.5">${acc.entityType} • 📱 ${acc.phone} • ${acc.desa}, ${acc.kecamatan}</div>
              <div class="text-[11px] text-sj-gold font-bold mt-1">Saldo Pantauan: ${formatRupiah(acc.coin)} JARI COIN <span class="text-[9px] text-slate-400 font-normal">(Edit Manual Dikunci)</span></div>
            </div>
            <div class="flex flex-wrap gap-1.5">
              ${!acc.verified ? `<button onclick="masterVerifyAccount('${acc.id}')" class="px-2.5 py-1.5 rounded-lg bg-emerald-500 text-sj-navy text-[10px] font-extrabold">Approve Premium</button>` : ''}
              <button onclick="masterToggleAccountStatus('${acc.id}')" class="px-2.5 py-1.5 rounded-lg ${acc.active ? 'bg-rose-600/25 text-rose-300 border border-rose-500/40' : 'bg-sky-500 text-sj-navy'} text-[10px] font-bold">
                ${acc.active ? 'Nonaktifkan' : 'Aktifkan Kembali'}
              </button>
            </div>
          </div>
        `).join('');
      } else if (tab === 'content') {
        body.innerHTML = socialPosts.map(p => `
          <div class="p-3 rounded-2xl bg-sj-navyLight border border-white/10 flex items-center justify-between gap-3 text-xs">
            <div class="flex items-center gap-2.5 min-w-0">
              <img src="${p.mediaUrl}" class="w-12 h-12 rounded-xl object-cover shrink-0" />
              <div class="min-w-0">
                <div class="font-bold text-white truncate">${p.authorName} <span class="text-[10px] text-amber-300">[Privasi: ${p.visibility}]</span></div>
                <p class="text-[11px] text-slate-300 line-clamp-2">${p.caption}</p>
              </div>
            </div>
            <button onclick="masterDeletePost('${p.id}')" class="px-2.5 py-1.5 rounded-lg bg-rose-600 text-white text-[10px] font-extrabold shrink-0">Hapus Konten</button>
          </div>
        `).join('');
      } else {
        body.innerHTML = transactionLedger.map(tx => `
          <div class="p-3 rounded-2xl bg-sj-navyLight border border-white/10 text-xs space-y-1">
            <div class="flex justify-between font-extrabold text-sj-gold">
              <span>${tx.id} • ${tx.method}</span>
              <span>Total + Ongkir: Rp ${formatRupiah(tx.grossTotal)}</span>
            </div>
            <div class="text-[11px] text-white">${tx.buyer} → ${tx.seller} (${tx.entityType})</div>
            <div class="text-[10px] text-slate-300">
              Barang: Rp ${formatRupiah(tx.itemTotal)} + Ongkir: Rp ${formatRupiah(tx.ongkir)} | Komisi Sistem (${tx.platformFeePct}): Rp ${formatRupiah(tx.platformFeeRp)} | JARI PEDULI (2,5%): Rp ${formatRupiah(tx.jariPeduliRp)}
            </div>
          </div>
        `).join('');
      }
    }

    function masterVerifyAccount(accId) {
      const acc = accounts.find(a => a.id === accId);
      if (acc) {
        acc.verified = true;
        acc.liveApproved = true;
        syncAllUI();
        switchMasterTab('users');
        showToast(`✓ Akun ${acc.name} resmi diverifikasi menjadi Akun Premium!`);
      }
    }

    function masterToggleAccountStatus(accId) {
      const acc = accounts.find(a => a.id === accId);
      if (acc) {
        acc.active = !acc.active;
        switchMasterTab('users');
        showToast(acc.active ? `Akun ${acc.name} diaktifkan kembali.` : `Akun ${acc.name} dinonaktifkan oleh Master.`);
      }
    }

    function masterDeletePost(postId) {
      socialPosts = socialPosts.filter(p => p.id !== postId);
      renderSocialFeed();
      switchMasterTab('content');
      showToast('🗑️ Unggahan dihapus oleh SATUJARIMASTER.');
    }

    // -------------------------------------------------------------------------
    // BOOTSTRAP ON LOAD
    // -------------------------------------------------------------------------
    window.addEventListener('DOMContentLoaded', () => {
      populateKecamatanDropdown('reg-u-kec', 'reg-u-desa', false);
      populateKecamatanDropdown('reg-m-kec', 'reg-m-desa', false);
      populateKecamatanDropdown('shop-cianjur-kec', 'shop-cianjur-desa', true);

      // Populate Tukang specialties chips
      const tukangSpecs = [
        'Tukang Jahit', 'Potong Rambut/Cukur', 'Ledeng & Pipa', 'Service AC',
        'Service Motor', 'Service Mobil', 'Perawatan Kebun', 'Tukang Bangunan',
        'Kayu & Furnitur', 'Instalasi Listrik', 'Servis HP/Elektronik',
        'Las & Kanopi', 'Cleaning Rumah', 'Sedot WC', 'Sumur & Pompa Air', 'Cat & Keramik'
      ];
      const chipBox = document.getElementById('tukang-specialties-chips');
      if (chipBox) {
        chipBox.innerHTML = tukangSpecs.map(sp => `
          <span class="px-2 py-1 rounded-lg bg-sj-navy border border-emerald-400/30 text-[10px] text-emerald-200">${sp}</span>
        `).join('');
      }

      selectLoginRole('user');
      renderAiPromoBanner();
      setInterval(nextPromoSlide, 5500);
    });
  </script>
</body>
</html>
