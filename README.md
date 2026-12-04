# Dompetbiru
Aplikasi memonitor keuangan pribadi
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>DompetBiru — Monitoring Keuangan & Struk</title>
    <meta name="theme-color" content="#0284c7">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="description" content="Aplikasi Monitoring Keuangan Pemasukan, Pengeluaran, Foto Struk, dan Sinkronisasi Google Drive.">

    <!-- Google Fonts: Inter & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        skybrand: {
                            50: '#f0f9ff',
                            100: '#e0f2fe',
                            200: '#bae6fd',
                            300: '#7dd3fc',
                            400: '#38bdf8',
                            500: '#0ea5e9',
                            600: '#0284c7',
                            700: '#0369a1',
                            800: '#075985',
                            900: '#0c4a6e',
                        }
                    }
                }
            }
        }
    </script>

    <!-- Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Google Identity Services (GIS) untuk Integrasi Google Drive -->
    <script src="https://accounts.google.com/gsi/client" async defer></script>

    <style>
        body {
            background-color: #f0f9ff;
            background-image: radial-gradient(at 0% 0%, rgba(186, 230, 253, 0.45) 0px, transparent 50%),
                              radial-gradient(at 100% 0%, rgba(125, 211, 252, 0.35) 0px, transparent 50%);
            min-height: 100vh;
            -webkit-tap-highlight-color: transparent;
        }
        .glass-card {
            background: rgba(255, 255, 255, 0.94);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(186, 230, 253, 0.7);
            box-shadow: 0 10px 25px -5px rgba(2, 132, 199, 0.06), 0 4px 10px -3px rgba(2, 132, 199, 0.04);
        }
        .sky-gradient {
            background: linear-gradient(135deg, #0284c7 0%, #0ea5e9 55%, #38bdf8 100%);
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #e0f2fe;
        }
        ::-webkit-scrollbar-thumb {
            background: #7dd3fc;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #0284c7;
        }
        .tab-active {
            color: #0284c7;
            background-color: #e0f2fe;
            font-weight: 600;
        }
        @keyframes slideUp {
            from { opacity: 0; transform: translateY(14px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-slide-up {
            animation: slideUp 0.3s ease-out forwards;
        }
    </style>
</head>
<body class="text-slate-800 pb-24 md:pb-10">

    <!-- Toast Notification Container -->
    <div id="toastContainer" class="fixed top-4 right-4 left-4 md:left-auto md:w-96 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Top Navigation Bar -->
    <header class="sticky top-0 z-30 bg-white/90 backdrop-blur-md border-b border-sky-100 shadow-sm">
        <div class="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between gap-2">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-2xl sky-gradient flex items-center justify-center text-white shadow-md shadow-sky-200">
                    <i data-lucide="wallet" class="w-5 h-5"></i>
                </div>
                <div>
                    <h1 class="font-display font-bold text-lg sm:text-xl text-sky-900 leading-tight flex items-center gap-1.5">
                        DompetBiru
                        <span class="text-[10px] font-semibold uppercase tracking-wider px-2 py-0.5 rounded-full bg-sky-100 text-sky-700">PWA</span>
                    </h1>
                    <p class="text-xs text-slate-500 hidden sm:block">Monitoring Keuangan & Arsip Struk Cloud</p>
                </div>
            </div>

            <div class="flex items-center gap-2">
                <!-- Status Google Drive Badge -->
                <button onclick="switchTab('drive')" id="driveHeaderBadge" class="flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-medium bg-sky-50 hover:bg-sky-100 text-sky-700 border border-sky-200 transition">
                    <span id="driveStatusDot" class="w-2 h-2 rounded-full bg-amber-400"></span>
                    <span class="hidden sm:inline" id="driveStatusText">Google Drive</span>
                    <i data-lucide="cloud" class="w-4 h-4"></i>
                </button>

                <!-- Tombol Install Android PWA -->
                <button onclick="openInstallModal()" id="installAppBtn" class="flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-semibold bg-sky-600 hover:bg-sky-700 text-white shadow-sm shadow-sky-200 transition">
                    <i data-lucide="smartphone" class="w-4 h-4"></i>
                    <span>Install App</span>
                </button>
            </div>
        </div>

        <!-- Desktop Navigation Tabs -->
        <nav class="hidden md:block border-t border-sky-50 bg-white/60">
            <div class="max-w-6xl mx-auto px-4 flex gap-2 py-2">
                <button onclick="switchTab('dashboard')" data-tab="dashboard" class="nav-btn tab-active flex items-center gap-2 px-4 py-2 rounded-xl text-sm transition">
                    <i data-lucide="layout-dashboard" class="w-4 h-4"></i> Dashboard & Grafik
                </button>
                <button onclick="switchTab('tambah')" data-tab="tambah" class="nav-btn text-slate-600 hover:bg-sky-50 flex items-center gap-2 px-4 py-2 rounded-xl text-sm transition">
                    <i data-lucide="plus-circle" class="w-4 h-4"></i> Input Transaksi & Struk
                </button>
                <button onclick="switchTab('riwayat')" data-tab="riwayat" class="nav-btn text-slate-600 hover:bg-sky-50 flex items-center gap-2 px-4 py-2 rounded-xl text-sm transition">
                    <i data-lucide="receipt" class="w-4 h-4"></i> Riwayat & Galeri Struk
                </button>
                <button onclick="switchTab('drive')" data-tab="drive" class="nav-btn text-slate-600 hover:bg-sky-50 flex items-center gap-2 px-4 py-2 rounded-xl text-sm transition">
                    <i data-lucide="hard-drive" class="w-4 h-4"></i> Google Drive & Backup
                </button>
            </div>
        </nav>
    </header>

    <!-- Main Content Area -->
    <main class="max-w-6xl mx-auto px-4 pt-5">

        <!-- Filter Bar Global (Untuk Dashboard & Riwayat) -->
        <div id="globalFilterBar" class="glass-card rounded-2xl p-3.5 mb-5 flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-2 flex-wrap">
                <span class="text-xs font-semibold text-sky-800 uppercase tracking-wider flex items-center gap-1">
                    <i data-lucide="calendar" class="w-3.5 h-3.5 text-sky-600"></i> Periode:
                </span>
                <select id="filterMonth" onchange="refreshUI()" class="bg-sky-50 border border-sky-200 text-sky-900 text-sm rounded-xl px-3 py-1.5 focus:outline-none focus:ring-2 focus:ring-sky-400">
                    <option value="ALL">Semua Bulan</option>
                    <option value="01">Januari</option>
                    <option value="02">Februari</option>
                    <option value="03">Maret</option>
                    <option value="04">April</option>
                    <option value="05">Mei</option>
                    <option value="06">Juni</option>
                    <option value="07">Juli</option>
                    <option value="08">Agustus</option>
                    <option value="09">September</option>
                    <option value="10">Oktober</option>
                    <option value="11">November</option>
                    <option value="12">Desember</option>
                </select>
                <select id="filterYear" onchange="refreshUI()" class="bg-sky-50 border border-sky-200 text-sky-900 text-sm rounded-xl px-3 py-1.5 focus:outline-none focus:ring-2 focus:ring-sky-400">
                    <option value="ALL">Semua Tahun</option>
                </select>
            </div>

            <div class="flex items-center gap-2 w-full sm:w-auto">
                <button onclick="switchTab('tambah')" class="w-full sm:w-auto flex items-center justify-center gap-1.5 bg-sky-600 hover:bg-sky-700 text-white text-xs sm:text-sm font-semibold px-4 py-2 rounded-xl shadow-sm transition">
                    <i data-lucide="camera" class="w-4 h-4"></i> Catat + Foto Struk
                </button>
            </div>
        </div>

        <!-- ==================== TAB 1: DASHBOARD ==================== -->
        <section id="tab-dashboard" class="tab-section animate-slide-up space-y-6">
            <!-- Summary Cards -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                <!-- Card Saldo -->
                <div class="sky-gradient rounded-3xl p-6 text-white shadow-lg shadow-sky-200/80 relative overflow-hidden">
                    <div class="absolute -right-6 -top-6 w-28 h-28 rounded-full bg-white/15"></div>
                    <div class="absolute -right-2 -bottom-8 w-24 h-24 rounded-full bg-white/10"></div>
                    <div class="flex items-center justify-between mb-3">
                        <span class="text-sky-100 text-xs font-semibold uppercase tracking-wider">Saldo Bersih (Periode)</span>
                        <div class="w-9 h-9 rounded-xl bg-white/20 flex items-center justify-center">
                            <i data-lucide="landmark" class="w-5 h-5 text-white"></i>
                        </div>
                    </div>
                    <div id="statBalance" class="font-display text-2xl sm:text-3xl font-extrabold tracking-tight mb-1">Rp 0</div>
                    <p id="statCountInfo" class="text-xs text-sky-100">0 transaksi tercatat</p>
                </div>

                <!-- Card Pemasukan -->
                <div class="glass-card rounded-3xl p-6 relative overflow-hidden">
                    <div class="flex items-center justify-between mb-3">
                        <span class="text-slate-500 text-xs font-semibold uppercase tracking-wider">Total Pemasukan</span>
                        <div class="w-9 h-9 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center border border-emerald-100">
                            <i data-lucide="trending-up" class="w-5 h-5"></i>
                        </div>
                    </div>
                    <div id="statIncome" class="font-display text-2xl sm:text-3xl font-bold text-emerald-600 mb-1">Rp 0</div>
                    <p id="statIncomeCount" class="text-xs text-slate-500">0 transaksi masuk</p>
                </div>

                <!-- Card Pengeluaran -->
                <div class="glass-card rounded-3xl p-6 relative overflow-hidden">
                    <div class="flex items-center justify-between mb-3">
                        <span class="text-slate-500 text-xs font-semibold uppercase tracking-wider">Total Pengeluaran</span>
                        <div class="w-9 h-9 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center border border-rose-100">
                            <i data-lucide="trending-down" class="w-5 h-5"></i>
                        </div>
                    </div>
                    <div id="statExpense" class="font-display text-2xl sm:text-3xl font-bold text-rose-600 mb-1">Rp 0</div>
                    <p id="statExpenseCount" class="text-xs text-slate-500">0 transaksi keluar</p>
                </div>
            </div>

            <!-- Charts Section -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
                <!-- Bar Chart Pemasukan vs Pengeluaran -->
                <div class="glass-card rounded-3xl p-5 lg:col-span-2">
                    <div class="flex items-center justify-between mb-4">
                        <div>
                            <h2 class="font-display font-bold text-base sm:text-lg text-sky-950">Arus Kas Bulanan</h2>
                            <p class="text-xs text-slate-500">Perbandingan Pemasukan & Pengeluaran Tahun <span id="chartYearLabel">2026</span></p>
                        </div>
                        <span class="px-2.5 py-1 rounded-lg bg-sky-50 text-sky-700 text-xs font-medium border border-sky-100">Grafik Batang</span>
                    </div>
                    <div class="relative h-64 sm:h-72 w-full">
                        <canvas id="cashflowChart"></canvas>
                    </div>
                </div>

                <!-- Doughnut Chart Pengeluaran per Kategori -->
                <div class="glass-card rounded-3xl p-5">
                    <div class="flex items-center justify-between mb-4">
                        <div>
                            <h2 class="font-display font-bold text-base sm:text-lg text-sky-950">Porsi Pengeluaran</h2>
                            <p class="text-xs text-slate-500">Berdasarkan kategori periode ini</p>
                        </div>
                    </div>
                    <div class="relative h-56 w-full flex items-center justify-center">
                        <canvas id="categoryChart"></canvas>
                        <div id="emptyCategoryChart" class="hidden text-center text-xs text-slate-400">
                            Belum ada data pengeluaran pada periode ini.
                        </div>
                    </div>
                </div>
            </div>

            <!-- Transaksi Terbaru (Preview 5 item) -->
            <div class="glass-card rounded-3xl p-5">
                <div class="flex items-center justify-between mb-4">
                    <div>
                        <h2 class="font-display font-bold text-base sm:text-lg text-sky-950">Transaksi Terbaru</h2>
                        <p class="text-xs text-slate-500">Klik ikon foto untuk melihat bukti struk belanja</p>
                    </div>
                    <button onclick="switchTab('riwayat')" class="text-xs font-semibold text-sky-600 hover:text-sky-800 flex items-center gap-1">
                        Lihat Semua <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
                    </button>
                </div>
                <div id="recentTransactionsList" class="divide-y divide-sky-100"></div>
            </div>
        </section>

        <!-- ==================== TAB 2: INPUT TRANSAKSI & FOTO STRUK ==================== -->
        <section id="tab-tambah" class="tab-section hidden animate-slide-up">
            <div class="max-w-2xl mx-auto glass-card rounded-3xl p-6 sm:p-8">
                <div class="flex items-center gap-3 mb-6">
                    <div class="w-11 h-11 rounded-2xl bg-sky-100 text-sky-600 flex items-center justify-center">
                        <i data-lucide="file-plus-2" class="w-6 h-6"></i>
                    </div>
                    <div>
                        <h2 class="font-display font-bold text-xl text-sky-950">Catat Transaksi Baru</h2>
                        <p class="text-xs text-slate-500">Lengkapi nominal, kategori, dan lampirkan foto struk jika ada</p>
                    </div>
                </div>

                <form id="transactionForm" onsubmit="handleSaveTransaction(event)" class="space-y-5">
                    <!-- Toggle Jenis Transaksi -->
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-2">Jenis Transaksi</label>
                        <div class="grid grid-cols-2 gap-3 p-1.5 bg-sky-50 rounded-2xl border border-sky-100">
                            <button type="button" id="btnTypeExpense" onclick="setTransactionType('expense')" class="py-2.5 px-4 rounded-xl text-sm font-bold flex items-center justify-center gap-2 bg-rose-500 text-white shadow-sm transition">
                                <i data-lucide="arrow-up-right" class="w-4 h-4"></i> Pengeluaran
                            </button>
                            <button type="button" id="btnTypeIncome" onclick="setTransactionType('income')" class="py-2.5 px-4 rounded-xl text-sm font-semibold flex items-center justify-center gap-2 text-slate-600 hover:bg-white/60 transition">
                                <i data-lucide="arrow-down-left" class="w-4 h-4"></i> Pemasukan
                            </button>
                        </div>
                        <input type="hidden" id="txType" value="expense">
                    </div>

                    <!-- Nominal Rupiah -->
                    <div>
                        <label for="txAmount" class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-1.5">Nominal (Rp) *</label>
                        <div class="relative">
                            <span class="absolute left-4 top-1/2 -translate-y-1/2 font-bold text-sky-600">Rp</span>
                            <input type="text" id="txAmount" inputmode="numeric" required placeholder="0" oninput="formatRupiahInput(this)"
                                class="w-full pl-12 pr-4 py-3.5 bg-sky-50/60 border border-sky-200 rounded-2xl text-xl font-display font-bold text-sky-950 focus:outline-none focus:ring-2 focus:ring-sky-500 focus:bg-white transition">
                        </div>
                    </div>

                    <!-- Tanggal & Kategori -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label for="txDate" class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-1.5">Tanggal *</label>
                            <input type="date" id="txDate" required
                                class="w-full px-4 py-3 bg-sky-50/60 border border-sky-200 rounded-2xl text-sm text-slate-800 focus:outline-none focus:ring-2 focus:ring-sky-500 focus:bg-white">
                        </div>
                        <div>
                            <label for="txCategory" class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-1.5">Kategori *</label>
                            <select id="txCategory" required
                                class="w-full px-4 py-3 bg-sky-50/60 border border-sky-200 rounded-2xl text-sm text-slate-800 focus:outline-none focus:ring-2 focus:ring-sky-500 focus:bg-white">
                                <!-- Diisi dinamis oleh JS sesuai tipe -->
                            </select>
                        </div>
                    </div>

                    <!-- Catatan / Keterangan -->
                    <div>
                        <label for="txNote" class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-1.5">Keterangan / Nama Toko *</label>
                        <input type="text" id="txNote" required placeholder="Contoh: Belanja bahan baku, Makan siang, Gaji bulanan..."
                            class="w-full px-4 py-3 bg-sky-50/60 border border-sky-200 rounded-2xl text-sm text-slate-800 focus:outline-none focus:ring-2 focus:ring-sky-500 focus:bg-white">
                    </div>

                    <!-- Upload / Kamera Foto Struk -->
                    <div id="receiptUploadSection">
                        <label class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-1.5">
                            Foto Struk / Bukti Transaksi <span class="text-sky-600 font-normal">(Kamera HP / Galeri)</span>
                        </label>
                        
                        <div class="border-2 border-dashed border-sky-300 bg-sky-50/50 hover:bg-sky-50 rounded-2xl p-5 text-center transition relative">
                            <input type="file" id="txReceiptInput" accept="image/*" capture="environment" onchange="handleReceiptImage(event)"
                                class="absolute inset-0 w-full h-full opacity-0 cursor-pointer z-10">
                            
                            <div id="receiptPlaceholder" class="flex flex-col items-center justify-center py-2">
                                <div class="w-12 h-12 rounded-2xl bg-sky-100 text-sky-600 flex items-center justify-center mb-2">
                                    <i data-lucide="camera" class="w-6 h-6"></i>
                                </div>
                                <p class="text-sm font-semibold text-sky-900">Ketuk untuk Foto Struk atau Pilih Gambar</p>
                                <p class="text-xs text-slate-500 mt-1">Otomatis dikompres agar hemat kuota & cepat tersimpan</p>
                            </div>

                            <!-- Preview Foto Struk -->
                            <div id="receiptPreviewWrapper" class="hidden relative z-20">
                                <img id="receiptPreviewImg" src="" alt="Preview Struk" class="max-h-60 mx-auto rounded-xl shadow-md border border-sky-200 object-contain">
                                <div class="mt-3 flex items-center justify-center gap-2">
                                    <span id="receiptSizeBadge" class="text-xs bg-emerald-100 text-emerald-700 px-2.5 py-1 rounded-full font-medium">Siap disimpan</span>
                                    <button type="button" onclick="clearReceiptPreview()" class="text-xs bg-rose-100 hover:bg-rose-200 text-rose-700 px-3 py-1 rounded-full font-semibold flex items-center gap-1">
                                        <i data-lucide="trash-2" class="w-3.5 h-3.5"></i> Hapus Foto
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Submit Button -->
                    <div class="pt-2 flex gap-3">
                        <button type="submit" id="btnSubmitTx" class="w-full sky-gradient hover:opacity-95 text-white font-display font-bold py-3.5 px-6 rounded-2xl shadow-lg shadow-sky-200 flex items-center justify-center gap-2 transition">
                            <i data-lucide="check-circle-2" class="w-5 h-5"></i> Simpan Transaksi
                        </button>
                    </div>
                </form>
            </div>
        </section>

        <!-- ==================== TAB 3: RIWAYAT & GALERI STRUK ==================== -->
        <section id="tab-riwayat" class="tab-section hidden animate-slide-up space-y-5">
            <div class="glass-card rounded-3xl p-5">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
                    <div>
                        <h2 class="font-display font-bold text-lg text-sky-950">Semua Riwayat Transaksi</h2>
                        <p class="text-xs text-slate-500">Filter berdasarkan jenis, struk, atau kata kunci</p>
                    </div>
                    <div class="flex flex-wrap gap-2">
                        <input type="text" id="searchTxInput" oninput="renderHistoryList()" placeholder="Cari catatan / kategori..."
                            class="px-3.5 py-2 bg-sky-50 border border-sky-200 rounded-xl text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-sky-400">
                        <select id="filterTxType" onchange="renderHistoryList()"
                            class="px-3 py-2 bg-sky-50 border border-sky-200 rounded-xl text-xs sm:text-sm text-sky-900 focus:outline-none focus:ring-2 focus:ring-sky-400">
                            <option value="ALL">Semua Jenis</option>
                            <option value="income">Pemasukan Saja</option>
                            <option value="expense">Pengeluaran Saja</option>
                            <option value="with_receipt">Ada Foto Struk</option>
                        </select>
                    </div>
                </div>

                <div id="fullHistoryList" class="divide-y divide-sky-100"></div>
            </div>
        </section>

        <!-- ==================== TAB 4: GOOGLE DRIVE & BACKUP CLOUD ==================== -->
        <section id="tab-drive" class="tab-section hidden animate-slide-up space-y-6">
            <!-- Kartu Integrasi Google Drive API Langsung -->
            <div class="glass-card rounded-3xl p-6 sm:p-8 border-2 border-sky-200">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-5 border-b border-sky-100">
                    <div class="flex items-center gap-3.5">
                        <div class="w-12 h-12 rounded-2xl bg-sky-100 text-sky-600 flex items-center justify-center shrink-0">
                            <i data-lucide="cloud-cog" class="w-7 h-7"></i>
                        </div>
                        <div>
                            <h2 class="font-display font-bold text-lg sm:text-xl text-sky-950">Sinkronisasi Google Drive Pribadi</h2>
                            <p class="text-xs text-slate-500">Simpan database transaksi & foto struk langsung ke Google Drive Anda yang aman</p>
                        </div>
                    </div>
                    <span id="driveConnectionPill" class="self-start sm:self-center px-3 py-1.5 rounded-full text-xs font-semibold bg-amber-50 text-amber-700 border border-amber-200">
                        Belum Terhubung
                    </span>
                </div>

                <!-- Konfigurasi Client ID -->
                <div class="mt-5 space-y-4">
                    <div>
                        <label for="googleClientIdInput" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1.5">
                            Google OAuth 2.0 Client ID (Web Application)
                        </label>
                        <div class="flex flex-col sm:flex-row gap-2">
                            <input type="text" id="googleClientIdInput" placeholder="Contoh: 1234567890-abcxyz.apps.googleusercontent.com"
                                class="flex-1 px-4 py-2.5 bg-sky-50/70 border border-sky-200 rounded-xl text-xs sm:text-sm font-mono text-slate-800 focus:outline-none focus:ring-2 focus:ring-sky-500">
                            <button onclick="saveGoogleClientId()" class="px-4 py-2.5 bg-sky-600 hover:bg-sky-700 text-white text-xs sm:text-sm font-semibold rounded-xl transition">
                                Simpan ID
                            </button>
                        </div>
                    </div>

                    <!-- Tombol Aksi Google Drive -->
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 pt-2">
                        <button onclick="connectGoogleDrive()" id="btnConnectDrive" class="flex items-center justify-center gap-2 py-3 px-4 rounded-2xl bg-white hover:bg-sky-50 text-sky-800 font-semibold text-sm border-2 border-sky-200 shadow-sm transition">
                            <i data-lucide="log-in" class="w-4 h-4 text-sky-600"></i>
                            <span id="btnConnectDriveText">Hubungkan Google Drive</span>
                        </button>

                        <button onclick="backupToGoogleDrive()" id="btnBackupDrive" class="flex items-center justify-center gap-2 py-3 px-4 rounded-2xl sky-gradient hover:opacity-95 text-white font-semibold text-sm shadow-md shadow-sky-200 transition">
                            <i data-lucide="cloud-upload" class="w-4 h-4"></i>
                            <span>Backup ke Drive Sekarang</span>
                        </button>

                        <button onclick="restoreFromGoogleDrive()" id="btnRestoreDrive" class="flex items-center justify-center gap-2 py-3 px-4 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-semibold text-sm shadow-md shadow-emerald-100 transition">
                            <i data-lucide="cloud-download" class="w-4 h-4"></i>
                            <span>Pulihkan dari Drive</span>
                        </button>
                    </div>

                    <!-- Info Sinkronisasi Terakhir -->
                    <div class="bg-sky-50/80 rounded-2xl p-4 border border-sky-100 flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs text-slate-600">
                        <div class="flex items-center gap-2">
                            <i data-lucide="shield-check" class="w-4 h-4 text-sky-600 shrink-0"></i>
                            <span>Menggunakan izin <code class="bg-white px-1.5 py-0.5 rounded border border-sky-200 text-sky-800">drive.file</code> — aplikasi hanya mengakses file backup <strong class="text-sky-900">DompetBiru_Backup.json</strong> yang dibuat aplikasi ini.</span>
                        </div>
                        <span id="lastSyncLabel" class="font-semibold text-sky-800 shrink-0">Terakhir sync: Belum pernah</span>
                    </div>

                    <!-- Panduan Singkat Setup Google Client ID -->
                    <details class="bg-white rounded-2xl border border-sky-100 p-4 text-xs text-slate-600">
                        <summary class="font-semibold text-sky-800 cursor-pointer flex items-center gap-1.5">
                            <i data-lucide="help-circle" class="w-4 h-4 text-sky-600"></i>
                            Cara Mendapatkan Google Client ID Gratis (1 Menit)
                        </summary>
                        <ol class="list-decimal list-inside space-y-1.5 mt-3 text-slate-600 leading-relaxed">
                            <li>Buka <a href="https://console.cloud.google.com/" target="_blank" class="text-sky-600 underline font-medium">Google Cloud Console</a> dan buat Project baru (misal: <em>DompetBiru</em>).</li>
                            <li>Buka menu <strong>APIs & Services &gt; Library</strong>, cari dan aktifkan <strong>Google Drive API</strong>.</li>
                            <li>Buka <strong>OAuth consent screen</strong> &gt; pilih <strong>External</strong> &gt; isi nama aplikasi & email Anda &gt; tambahkan email Anda di <em>Test users</em>.</li>
                            <li>Buka <strong>Credentials &gt; Create Credentials &gt; OAuth client ID</strong> &gt; pilih <strong>Web application</strong>.</li>
                            <li>Pada <em>Authorized JavaScript origins</em>, masukkan URL tempat file ini dibuka (contoh: <code class="bg-slate-100 px-1 rounded" id="currentOriginHint"></code>).</li>
                            <li>Salin <strong>Client ID</strong> yang muncul dan tempelkan pada kolom di atas.</li>
                        </ol>
                    </details>
                </div>
            </div>

            <!-- Kartu Cadangan Manual (Export JSON / CSV / Share Android) -->
            <div class="glass-card rounded-3xl p-6">
                <h3 class="font-display font-bold text-base sm:text-lg text-sky-950 mb-1">Backup & Export Instan (Tanpa Setup)</h3>
                <p class="text-xs text-slate-500 mb-4">Unduh laporan Excel (CSV) atau file cadangan lengkap beserta foto struk (JSON) untuk disimpan ke Google Drive Android Anda.</p>

                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                    <button onclick="exportToCSV()" class="flex items-center justify-center gap-2 py-3 px-4 rounded-2xl bg-sky-50 hover:bg-sky-100 text-sky-800 font-semibold text-xs sm:text-sm border border-sky-200 transition">
                        <i data-lucide="file-spreadsheet" class="w-4 h-4 text-emerald-600"></i> Download Excel (CSV)
                    </button>
                    <button onclick="exportToJSON()" class="flex items-center justify-center gap-2 py-3 px-4 rounded-2xl bg-sky-50 hover:bg-sky-100 text-sky-800 font-semibold text-xs sm:text-sm border border-sky-200 transition">
                        <i data-lucide="download" class="w-4 h-4 text-sky-600"></i> Download Backup (JSON)
                    </button>
                    <label class="flex items-center justify-center gap-2 py-3 px-4 rounded-2xl bg-sky-50 hover:bg-sky-100 text-sky-800 font-semibold text-xs sm:text-sm border border-sky-200 cursor-pointer transition">
                        <i data-lucide="upload" class="w-4 h-4 text-amber-600"></i> Restore File JSON
                        <input type="file" accept=".json" onchange="importFromJSON(event)" class="hidden">
                    </label>
                </div>

                <div class="mt-5 pt-4 border-t border-sky-100 flex items-center justify-between">
                    <span class="text-xs text-slate-500">Ingin mulai dari nol tanpa data contoh?</span>
                    <button onclick="confirmResetData()" class="text-xs font-semibold text-rose-600 hover:text-rose-800 px-3 py-1.5 rounded-xl bg-rose-50 hover:bg-rose-100 transition">
                        Hapus Semua Data Lokal
                    </button>
                </div>
            </div>
        </section>

    </main>

    <!-- Bottom Navigation Bar (Mobile Android Style) -->
    <nav class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-sky-100 px-2 py-1.5 shadow-[0_-4px_15px_rgba(2,132,199,0.06)]">
        <div class="grid grid-cols-4 gap-1">
            <button onclick="switchTab('dashboard')" data-tab="dashboard" class="nav-btn tab-active flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] transition">
                <i data-lucide="layout-dashboard" class="w-5 h-5 mb-0.5"></i>
                <span>Dashboard</span>
            </button>
            <button onclick="switchTab('tambah')" data-tab="tambah" class="nav-btn text-slate-500 flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] transition">
                <i data-lucide="plus-circle" class="w-5 h-5 mb-0.5"></i>
                <span>Catat</span>
            </button>
            <button onclick="switchTab('riwayat')" data-tab="riwayat" class="nav-btn text-slate-500 flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] transition">
                <i data-lucide="receipt" class="w-5 h-5 mb-0.5"></i>
                <span>Riwayat</span>
            </button>
            <button onclick="switchTab('drive')" data-tab="drive" class="nav-btn text-slate-500 flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] transition">
                <i data-lucide="cloud" class="w-5 h-5 mb-0.5"></i>
                <span>G-Drive</span>
            </button>
        </div>
    </nav>

    <!-- Modal Preview Foto Struk -->
    <div id="receiptModal" class="fixed inset-0 z-50 hidden bg-slate-900/75 backdrop-blur-sm flex items-center justify-center p-4" onclick="closeReceiptModal(event)">
        <div class="bg-white rounded-3xl max-w-lg w-full overflow-hidden shadow-2xl animate-slide-up" onclick="event.stopPropagation()">
            <div class="px-5 py-3.5 bg-sky-50 border-b border-sky-100 flex items-center justify-between">
                <div>
                    <h3 id="modalReceiptTitle" class="font-display font-bold text-sm text-sky-950">Foto Struk Transaksi</h3>
                    <p id="modalReceiptMeta" class="text-xs text-slate-500"></p>
                </div>
                <button onclick="closeReceiptModal()" class="w-8 h-8 rounded-full bg-white text-slate-600 hover:bg-rose-50 hover:text-rose-600 flex items-center justify-center">
                    <i data-lucide="x" class="w-4 h-4"></i>
                </button>
            </div>
            <div class="p-4 bg-slate-100 flex items-center justify-center max-h-[70vh] overflow-auto">
                <img id="modalReceiptImage" src="" alt="Bukti Struk" class="max-w-full max-h-[62vh] rounded-xl shadow">
            </div>
            <div class="px-5 py-3 bg-white border-t border-sky-100 flex justify-between items-center">
                <a id="modalReceiptDownload" href="#" download="struk-transaksi.jpg" class="text-xs font-semibold text-sky-600 hover:text-sky-800 flex items-center gap-1.5">
                    <i data-lucide="download" class="w-4 h-4"></i> Simpan Foto ke HP
                </a>
                <button onclick="closeReceiptModal()" class="px-4 py-1.5 rounded-xl bg-sky-600 text-white text-xs font-semibold">Tutup</button>
            </div>
        </div>
    </div>

    <!-- Modal Panduan Install App di Android -->
    <div id="installModal" class="fixed inset-0 z-50 hidden bg-slate-900/70 backdrop-blur-sm flex items-center justify-center p-4" onclick="closeInstallModal(event)">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl animate-slide-up" onclick="event.stopPropagation()">
            <div class="flex items-center justify-between mb-4">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-2xl sky-gradient text-white flex items-center justify-center">
                        <i data-lucide="smartphone" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h3 class="font-display font-bold text-base text-sky-950">Install di HP Android</h3>
                        <p class="text-xs text-slate-500">Berjalan penuh seperti aplikasi native & offline</p>
                    </div>
                </div>
                <button onclick="closeInstallModal()" class="w-8 h-8 rounded-full bg-sky-50 text-slate-600 flex items-center justify-center">
                    <i data-lucide="x" class="w-4 h-4"></i>
                </button>
            </div>

            <!-- Tombol Direct PWA Install Prompt jika browser mendukung -->
            <div id="nativeInstallPromptBox" class="hidden mb-4 p-4 rounded-2xl bg-sky-50 border border-sky-200 text-center">
                <p class="text-xs text-sky-900 font-medium mb-2.5">Perangkat Anda siap meng-install aplikasi ini langsung!</p>
                <button onclick="triggerNativeInstall()" class="w-full py-2.5 px-4 rounded-xl sky-gradient text-white font-bold text-sm shadow">
                    Install DompetBiru Sekarang
                </button>
            </div>

            <div class="space-y-3 text-xs text-slate-600 bg-slate-50 p-4 rounded-2xl border border-slate-100">
                <p class="font-semibold text-slate-800">Langkah Install Manual di Chrome Android:</p>
                <div class="flex items-start gap-2.5">
                    <span class="w-5 h-5 rounded-full bg-sky-600 text-white font-bold flex items-center justify-center shrink-0 text-[11px]">1</span>
                    <p>Buka halaman aplikasi ini menggunakan browser <strong>Google Chrome</strong> di HP Android Anda.</p>
                </div>
                <div class="flex items-start gap-2.5">
                    <span class="w-5 h-5 rounded-full bg-sky-600 text-white font-bold flex items-center justify-center shrink-0 text-[11px]">2</span>
                    <p>Ketuk ikon <strong>titik tiga (⋮)</strong> di pojok kanan atas Chrome.</p>
                </div>
                <div class="flex items-start gap-2.5">
                    <span class="w-5 h-5 rounded-full bg-sky-600 text-white font-bold flex items-center justify-center shrink-0 text-[11px]">3</span>
                    <p>Pilih menu <strong>"Install app"</strong> atau <strong>"Tambahkan ke Layar Utama"</strong> (Add to Home screen).</p>
                </div>
                <div class="flex items-start gap-2.5">
                    <span class="w-5 h-5 rounded-full bg-sky-600 text-white font-bold flex items-center justify-center shrink-0 text-[11px]">4</span>
                    <p>Ikon <strong>DompetBiru</strong> akan muncul di layar utama Android Anda dan siap dipakai offline kapan saja!</p>
                </div>
            </div>

            <div class="mt-4 pt-3 border-t border-sky-100 flex justify-between items-center">
                <button onclick="downloadStandaloneHTML()" class="text-xs font-semibold text-sky-600 hover:text-sky-800 flex items-center gap-1">
                    <i data-lucide="file-code" class="w-4 h-4"></i> Simpan File Aplikasi (.html)
                </button>
                <button onclick="closeInstallModal()" class="px-4 py-2 rounded-xl bg-sky-600 text-white text-xs font-semibold">Mengerti</button>
            </div>
        </div>
    </div>

    <!-- Modal Konfirmasi Reset Data -->
    <div id="resetConfirmModal" class="fixed inset-0 z-50 hidden bg-slate-900/70 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl text-center">
            <div class="w-12 h-12 rounded-2xl bg-rose-100 text-rose-600 flex items-center justify-center mx-auto mb-3">
                <i data-lucide="alert-triangle" class="w-6 h-6"></i>
            </div>
            <h3 class="font-display font-bold text-lg text-slate-900 mb-1">Hapus Semua Data?</h3>
            <p class="text-xs text-slate-500 mb-5">Semua transaksi dan foto struk di perangkat ini akan dihapus permanen. Pastikan Anda sudah backup ke Google Drive.</p>
            <div class="grid grid-cols-2 gap-3">
                <button onclick="document.getElementById('resetConfirmModal').classList.add('hidden')" class="py-2.5 px-4 rounded-xl bg-slate-100 text-slate-700 text-xs font-semibold">Batal</button>
                <button onclick="executeResetData()" class="py-2.5 px-4 rounded-xl bg-rose-600 text-white text-xs font-semibold">Ya, Hapus Semua</button>
            </div>
        </div>
    </div>

    <script>
        // =========================================================================
        // 1. KONFIGURASI PWA DINAMIS (MANIFEST & SERVICE WORKER UNTUK ANDROID)
        // =========================================================================
        (function setupPWA() {
            const iconSvg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#0284c7"/><stop offset="100%" stop-color="#38bdf8"/></linearGradient></defs><rect width="512" height="512" rx="115" fill="url(#g)"/><path d="M136 184c0-22.1 17.9-40 40-40h168c13.3 0 24 10.7 24 24v16h8c17.7 0 32 14.3 32 32v128c0 22.1-17.9 40-40 40H176c-22.1 0-40-17.9-40-40V184zm40-16c-8.8 0-16 7.2-16 16s7.2 16 16 16h168v-32H176zm184 96c-13.3 0-24 10.7-24 24s10.7 24 24 24 24-10.7 24-24-10.7-24-24-24z" fill="#ffffff"/></svg>`;
            const iconUrl = 'data:image/svg+xml;base64,' + btoa(iconSvg);

            const manifest = {
                name: "DompetBiru — Monitoring Keuangan & Struk",
                short_name: "DompetBiru",
                description: "Sistem Monitoring Pemasukan, Pengeluaran, Foto Struk, dan Sinkronisasi Google Drive.",
                start_url: location.href.split('#')[0],
                display: "standalone",
                background_color: "#f0f9ff",
                theme_color: "#0284c7",
                orientation: "portrait-primary",
                icons: [
                    { src: iconUrl, sizes: "192x192", type: "image/svg+xml", purpose: "any maskable" },
                    { src: iconUrl, sizes: "512x512", type: "image/svg+xml", purpose: "any maskable" }
                ]
            };

            const manifestBlob = new Blob([JSON.stringify(manifest)], { type: 'application/json' });
            const manifestURL = URL.createObjectURL(manifestBlob);
            const link = document.createElement('link');
            link.rel = 'manifest';
            link.href = manifestURL;
            document.head.appendChild(link);

            // Daftarkan Service Worker inline jika didukung & protokol HTTPS/localhost
            if ('serviceWorker' in navigator && (location.protocol === 'https:' || location.hostname === 'localhost')) {
                const swCode = `
                    const CACHE_NAME = 'dompetbiru-v1';
                    self.addEventListener('install', e => self.skipWaiting());
                    self.addEventListener('activate', e => e.waitUntil(clients.claim()));
                    self.addEventListener('fetch', e => {
                        e.respondWith(fetch(e.request).catch(() => caches.match(e.request)));
                    });
                `;
                const swBlob = new Blob([swCode], { type: 'application/javascript' });
                navigator.serviceWorker.register(URL.createObjectURL(swBlob)).catch(() => {});
            }
        })();

        let deferredInstallPrompt = null;
        window.addEventListener('beforeinstallprompt', (e) => {
            e.preventDefault();
            deferredInstallPrompt = e;
            document.getElementById('nativeInstallPromptBox').classList.remove('hidden');
        });

        async function triggerNativeInstall() {
            if (!deferredInstallPrompt) return;
            deferredInstallPrompt.prompt();
            const { outcome } = await deferredInstallPrompt.userChoice;
            if (outcome === 'accepted') {
                showToast('Aplikasi DompetBiru berhasil di-install!', 'success');
                closeInstallModal();
            }
            deferredInstallPrompt = null;
        }

        // =========================================================================
        // 2. INDEXEDDB STORAGE ENGINE (UNTUK MENYIMPAN DATA & FOTO STRUK KAPASITAS BESAR)
        // =========================================================================
        const DB_NAME = 'DompetBiruDB';
        const DB_VERSION = 1;
        const STORE_NAME = 'transactions';
        let dbInstance = null;
        let allTransactions = [];

        function initDB() {
            return new Promise((resolve, reject) => {
                const request = indexedDB.open(DB_NAME, DB_VERSION);
                request.onupgradeneeded = (e) => {
                    const db = e.target.result;
                    if (!db.objectStoreNames.contains(STORE_NAME)) {
                        db.createObjectStore(STORE_NAME, { keyPath: 'id' });
                    }
                };
                request.onsuccess = (e) => {
                    dbInstance = e.target.result;
                    resolve(dbInstance);
                };
                request.onerror = (e) => reject(e.target.error);
            });
        }

        async function loadAllTransactionsFromDB() {
            if (!dbInstance) await initDB();
            return new Promise((resolve) => {
                const tx = dbInstance.transaction(STORE_NAME, 'readonly');
                const store = tx.objectStore(STORE_NAME);
                const req = store.getAll();
                req.onsuccess = () => {
                    let data = req.result || [];
                    data.sort((a, b) => new Date(b.date) - new Date(a.date) || b.createdAt - a.createdAt);
                    resolve(data);
                };
                req.onerror = () => resolve([]);
            });
        }

        async function saveTransactionToDB(item) {
            if (!dbInstance) await initDB();
            return new Promise((resolve, reject) => {
                const tx = dbInstance.transaction(STORE_NAME, 'readwrite');
                const store = tx.objectStore(STORE_NAME);
                const req = store.put(item);
                req.onsuccess = () => resolve();
                req.onerror = (e) => reject(e.target.error);
            });
        }

        async function deleteTransactionFromDB(id) {
            if (!dbInstance) await initDB();
            return new Promise((resolve, reject) => {
                const tx = dbInstance.transaction(STORE_NAME, 'readwrite');
                const store = tx.objectStore(STORE_NAME);
                const req = store.delete(id);
                req.onsuccess = () => resolve();
                req.onerror = (e) => reject(e.target.error);
            });
        }

        async function clearAndReplaceAllDB(items) {
            if (!dbInstance) await initDB();
            return new Promise((resolve, reject) => {
                const tx = dbInstance.transaction(STORE_NAME, 'readwrite');
                const store = tx.objectStore(STORE_NAME);
                store.clear();
                items.forEach(item => store.put(item));
                tx.oncomplete = () => resolve();
                tx.onerror = (e) => reject(e.target.error);
            });
        }

        // Seed data awal agar dashboard langsung hidup saat pertama kali dibuka
        async function seedInitialDataIfEmpty() {
            const initialized = localStorage.getItem('dompetbiru_initialized');
            const existing = await loadAllTransactionsFromDB();
            if (!initialized && existing.length === 0) {
                const today = new Date();
                const yyyy = today.getFullYear();
                const mm = String(today.getMonth() + 1).padStart(2, '0');
                const sampleReceipt = createSampleReceiptSVG();

                const samples = [
                    {
                        id: 'tx-' + Date.now() + '-1',
                        type: 'income',
                        amount: 8500000,
                        date: `${yyyy}-${mm}-01`,
                        category: 'Gaji & Pendapatan',
                        note: 'Gaji Bulanan Utama',
                        receipt: null,
                        createdAt: Date.now() - 50000
                    },
                    {
                        id: 'tx-' + Date.now() + '-2',
                        type: 'expense',
                        amount: 425000,
                        date: `${yyyy}-${mm}-03`,
                        category: 'Belanja & Kebutuhan',
                        note: 'Belanja Bulanan Supermarket (Contoh Struk)',
                        receipt: sampleReceipt,
                        createdAt: Date.now() - 40000
                    },
                    {
                        id: 'tx-' + Date.now() + '-3',
                        type: 'expense',
                        amount: 185000,
                        date: `${yyyy}-${mm}-04`,
                        category: 'Makan & Minum',
                        note: 'Makan Siang Tim & Kopi',
                        receipt: null,
                        createdAt: Date.now() - 30000
                    },
                    {
                        id: 'tx-' + Date.now() + '-4',
                        type: 'income',
                        amount: 1750000,
                        date: `${yyyy}-${mm}-05`,
                        category: 'Bonus & Freelance',
                        note: 'Proyek Desain & Konsultasi',
                        receipt: null,
                        createdAt: Date.now() - 20000
                    }
                ];
                await clearAndReplaceAllDB(samples);
                localStorage.setItem('dompetbiru_initialized', 'true');
            }
        }

        function createSampleReceiptSVG() {
            const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="360" height="440" viewBox="0 0 360 440">
                <rect width="360" height="440" fill="#f8fafc"/>
                <rect x="20" y="20" width="320" height="400" rx="12" fill="#ffffff" stroke="#cbd5e1" stroke-width="2"/>
                <text x="180" y="60" font-family="monospace" font-size="18" font-weight="bold" text-anchor="middle" fill="#0f172a">MART BIRU SEJAHTERA</text>
                <text x="180" y="82" font-family="monospace" font-size="11" text-anchor="middle" fill="#64748b">Jl. Merdeka No. 88 - NPWP 01.234.567</text>
                <line x1="36" y1="100" x2="324" y2="100" stroke="#94a3b8" stroke-dasharray="4 4"/>
                <text x="40" y="130" font-family="monospace" font-size="13" fill="#334155">1. Beras Premium 5kg      Rp 75.000</text>
                <text x="40" y="158" font-family="monospace" font-size="13" fill="#334155">2. Minyak Goreng 2L       Rp 38.000</text>
                <text x="40" y="186" font-family="monospace" font-size="13" fill="#334155">3. Susu & Kebutuhan Dapur Rp 192.000</text>
                <text x="40" y="214" font-family="monospace" font-size="13" fill="#334155">4. Buah & Sayur Segar     Rp 120.000</text>
                <line x1="36" y1="240" x2="324" y2="240" stroke="#94a3b8" stroke-dasharray="4 4"/>
                <text x="40" y="272" font-family="monospace" font-size="15" font-weight="bold" fill="#0284c7">TOTAL BAYAR              Rp 425.000</text>
                <text x="40" y="298" font-family="monospace" font-size="12" fill="#64748b">METODE: QRIS / DEBIT BCA</text>
                <rect x="95" y="330" width="170" height="36" rx="6" fill="#e0f2fe"/>
                <text x="180" y="353" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle" fill="#0284c7">CONTOH STRUK DIGITAL</text>
            </svg>`;
            return 'data:image/svg+xml;base64,' + btoa(svg);
        }

        // =========================================================================
        // 3. MANAJEMEN FORM, KATEGORI & KOMPRESI FOTO STRUK
        // =========================================================================
        const CATEGORIES = {
            expense: [
                'Makan & Minum',
                'Belanja & Kebutuhan',
                'Transportasi & BBM',
                'Tagihan & Utilitas',
                'Operasional Bisnis',
                'Kesehatan',
                'Hiburan & Lainnya'
            ],
            income: [
                'Gaji & Pendapatan',
                'Penjualan / Omzet',
                'Bonus & Freelance',
                'Investasi & Dividen',
                'Pemasukan Lainnya'
            ]
        };

        let currentCompressedReceipt = null;

        function setTransactionType(type) {
            document.getElementById('txType').value = type;
            const btnExp = document.getElementById('btnTypeExpense');
            const btnInc = document.getElementById('btnTypeIncome');

            if (type === 'expense') {
                btnExp.className = 'py-2.5 px-4 rounded-xl text-sm font-bold flex items-center justify-center gap-2 bg-rose-500 text-white shadow-sm transition';
                btnInc.className = 'py-2.5 px-4 rounded-xl text-sm font-semibold flex items-center justify-center gap-2 text-slate-600 hover:bg-white/60 transition';
            } else {
                btnInc.className = 'py-2.5 px-4 rounded-xl text-sm font-bold flex items-center justify-center gap-2 bg-emerald-600 text-white shadow-sm transition';
                btnExp.className = 'py-2.5 px-4 rounded-xl text-sm font-semibold flex items-center justify-center gap-2 text-slate-600 hover:bg-white/60 transition';
            }

            const catSelect = document.getElementById('txCategory');
            catSelect.innerHTML = CATEGORIES[type].map(c => `<option value="${c}">${c}</option>`).join('');
        }

        function formatRupiahInput(el) {
            let raw = el.value.replace(/\D/g, '');
            if (!raw) {
                el.value = '';
                return;
            }
            el.value = new Intl.NumberFormat('id-ID').format(parseInt(raw, 10));
        }

        function formatCurrency(num) {
            return 'Rp ' + new Intl.NumberFormat('id-ID').format(num || 0);
        }

        // Kompresi otomatis gambar foto struk menggunakan HTML5 Canvas
        function handleReceiptImage(event) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                const img = new Image();
                img.onload = function() {
                    const canvas = document.createElement('canvas');
                    const MAX_WIDTH = 900;
                    const MAX_HEIGHT = 1200;
                    let width = img.width;
                    let height = img.height;

                    if (width > height) {
                        if (width > MAX_WIDTH) {
                            height *= MAX_WIDTH / width;
                            width = MAX_WIDTH;
                        }
                    } else {
                        if (height > MAX_HEIGHT) {
                            width *= MAX_HEIGHT / height;
                            height = MAX_HEIGHT;
                        }
                    }

                    canvas.width = width;
                    canvas.height = height;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, width, height);

                    // Kompres ke JPEG kualitas 0.72 (~80KB - 180KB per struk)
                    currentCompressedReceipt = canvas.toDataURL('image/jpeg', 0.72);
                    const kbSize = Math.round((currentCompressedReceipt.length * 3) / 4 / 1024);

                    document.getElementById('receiptPreviewImg').src = currentCompressedReceipt;
                    document.getElementById('receiptSizeBadge').textContent = `Terkompres (${kbSize} KB)`;
                    document.getElementById('receiptPlaceholder').classList.add('hidden');
                    document.getElementById('receiptPreviewWrapper').classList.remove('hidden');
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        function clearReceiptPreview() {
            currentCompressedReceipt = null;
            document.getElementById('txReceiptInput').value = '';
            document.getElementById('receiptPreviewImg').src = '';
            document.getElementById('receiptPlaceholder').classList.remove('hidden');
            document.getElementById('receiptPreviewWrapper').classList.add('hidden');
        }

        async function handleSaveTransaction(e) {
            e.preventDefault();
            const type = document.getElementById('txType').value;
            const amountRaw = document.getElementById('txAmount').value.replace(/\D/g, '');
            const amount = parseInt(amountRaw, 10);
            const date = document.getElementById('txDate').value;
            const category = document.getElementById('txCategory').value;
            const note = document.getElementById('txNote').value.trim();

            if (!amount || amount <= 0) {
                showToast('Masukkan nominal transaksi yang valid.', 'error');
                return;
            }

            const newTx = {
                id: 'tx-' + Date.now() + '-' + Math.random().toString(36).substring(2, 6),
                type,
                amount,
                date,
                category,
                note,
                receipt: currentCompressedReceipt,
                createdAt: Date.now()
            };

            await saveTransactionToDB(newTx);
            allTransactions = await loadAllTransactionsFromDB();

            // Reset form
            document.getElementById('txAmount').value = '';
            document.getElementById('txNote').value = '';
            clearReceiptPreview();

            populateYearFilter();
            refreshUI();
            switchTab('dashboard');
            showToast('Transaksi berhasil disimpan!', 'success');

            // Auto sync ke Google Drive jika sudah terhubung
            if (googleAccessToken) {
                backupToGoogleDrive(true);
            }
        }

        async function deleteTransaction(id) {
            await deleteTransactionFromDB(id);
            allTransactions = await loadAllTransactionsFromDB();
            refreshUI();
            showToast('Transaksi dihapus.', 'info');
        }

        // =========================================================================
        // 4. RENDER DASHBOARD, GRAFIK CHART.JS & RIWAYAT
        // =========================================================================
        let cashflowChartInstance = null;
        let categoryChartInstance = null;

        function populateYearFilter() {
            const yearSelect = document.getElementById('filterYear');
            const currentVal = yearSelect.value;
            const currentYear = String(new Date().getFullYear());
            const years = new Set([currentYear]);
            allTransactions.forEach(t => {
                if (t.date && t.date.length >= 4) years.add(t.date.substring(0, 4));
            });

            const sortedYears = Array.from(years).sort((a, b) => b - a);
            yearSelect.innerHTML = `<option value="ALL">Semua Tahun</option>` +
                sortedYears.map(y => `<option value="${y}">${y}</option>`).join('');

            if (currentVal && (currentVal === 'ALL' || sortedYears.includes(currentVal))) {
                yearSelect.value = currentVal;
            } else {
                yearSelect.value = currentYear;
            }
        }

        function getFilteredTransactions() {
            const m = document.getElementById('filterMonth').value;
            const y = document.getElementById('filterYear').value;

            return allTransactions.filter(tx => {
                if (!tx.date) return true;
                const [txY, txM] = tx.date.split('-');
                const matchY = (y === 'ALL' || txY === y);
                const matchM = (m === 'ALL' || txM === m);
                return matchY && matchM;
            });
        }

        function refreshUI() {
            const filtered = getFilteredTransactions();

            let totalIncome = 0, totalExpense = 0;
            let incCount = 0, expCount = 0;

            filtered.forEach(tx => {
                if (tx.type === 'income') {
                    totalIncome += tx.amount;
                    incCount++;
                } else {
                    totalExpense += tx.amount;
                    expCount++;
                }
            });

            const balance = totalIncome - totalExpense;
            document.getElementById('statBalance').textContent = formatCurrency(balance);
            document.getElementById('statCountInfo').textContent = `${filtered.length} transaksi pada periode terpilih`;
            document.getElementById('statIncome').textContent = formatCurrency(totalIncome);
            document.getElementById('statIncomeCount').textContent = `${incCount} transaksi pemasukan`;
            document.getElementById('statExpense').textContent = formatCurrency(totalExpense);
            document.getElementById('statExpenseCount').textContent = `${expCount} transaksi pengeluaran`;

            renderCharts(filtered);
            renderRecentList(filtered);
            renderHistoryList();
            lucide.createIcons();
        }

        function renderCharts(filteredPeriodTx) {
            const selectedYear = document.getElementById('filterYear').value === 'ALL'
                ? String(new Date().getFullYear())
                : document.getElementById('filterYear').value;

            document.getElementById('chartYearLabel').textContent = selectedYear;

            // 1. Bar Chart Arus Kas 12 Bulan pada tahun terpilih
            const monthlyInc = Array(12).fill(0);
            const monthlyExp = Array(12).fill(0);

            allTransactions.forEach(tx => {
                if (tx.date && tx.date.startsWith(selectedYear)) {
                    const monthIdx = parseInt(tx.date.split('-')[1], 10) - 1;
                    if (monthIdx >= 0 && monthIdx < 12) {
                        if (tx.type === 'income') monthlyInc[monthIdx] += tx.amount;
                        else monthlyExp[monthIdx] += tx.amount;
                    }
                }
            });

            const ctxBar = document.getElementById('cashflowChart').getContext('2d');
            if (cashflowChartInstance) cashflowChartInstance.destroy();

            cashflowChartInstance = new Chart(ctxBar, {
                type: 'bar',
                data: {
                    labels: ['Jan', 'Feb', 'Mar', 'Apr', 'Mei', 'Jun', 'Jul', 'Agu', 'Sep', 'Okt', 'Nov', 'Des'],
                    datasets: [
                        {
                            label: 'Pemasukan',
                            data: monthlyInc,
                            backgroundColor: '#0ea5e9',
                            borderRadius: 6,
                            barPercentage: 0.7
                        },
                        {
                            label: 'Pengeluaran',
                            data: monthlyExp,
                            backgroundColor: '#f43f5e',
                            borderRadius: 6,
                            barPercentage: 0.7
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { position: 'top', labels: { usePointStyle: true, font: { family: 'Inter', size: 12 } } },
                        tooltip: {
                            callbacks: {
                                label: (ctx) => `${ctx.dataset.label}: ${formatCurrency(ctx.raw)}`
                            }
                        }
                    },
                    scales: {
                        y: {
                            beginAtZero: true,
                            grid: { color: '#e0f2fe' },
                            ticks: {
                                font: { size: 11 },
                                callback: (val) => val >= 1000000 ? (val / 1000000) + ' Jt' : (val >= 1000 ? (val / 1000) + ' rb' : val)
                            }
                        },
                        x: { grid: { display: false }, ticks: { font: { size: 11 } } }
                    }
                }
            });

            // 2. Doughnut Chart Kategori Pengeluaran
            const catTotals = {};
            filteredPeriodTx.filter(t => t.type === 'expense').forEach(t => {
                catTotals[t.category] = (catTotals[t.category] || 0) + t.amount;
            });

            const catLabels = Object.keys(catTotals);
            const catValues = Object.values(catTotals);
            const emptyMsg = document.getElementById('emptyCategoryChart');
            const canvasDoughnut = document.getElementById('categoryChart');

            if (categoryChartInstance) categoryChartInstance.destroy();

            if (catLabels.length === 0) {
                canvasDoughnut.classList.add('hidden');
                emptyMsg.classList.remove('hidden');
            } else {
                canvasDoughnut.classList.remove('hidden');
                emptyMsg.classList.add('hidden');

                categoryChartInstance = new Chart(canvasDoughnut.getContext('2d'), {
                    type: 'doughnut',
                    data: {
                        labels: catLabels,
                        datasets: [{
                            data: catValues,
                            backgroundColor: ['#0284c7', '#38bdf8', '#f43f5e', '#f59e0b', '#10b981', '#8b5cf6', '#64748b'],
                            borderWidth: 2,
                            borderColor: '#ffffff'
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        cutout: '64%',
                        plugins: {
                            legend: { position: 'bottom', labels: { boxWidth: 10, font: { size: 11 } } },
                            tooltip: {
                                callbacks: {
                                    label: (ctx) => `${ctx.label}: ${formatCurrency(ctx.raw)}`
                                }
                            }
                        }
                    }
                });
            }
        }

        function createTransactionItemHTML(tx, allowDelete = false) {
            const isIncome = tx.type === 'income';
            const iconBg = isIncome ? 'bg-emerald-50 text-emerald-600 border-emerald-100' : 'bg-rose-50 text-rose-600 border-rose-100';
            const iconName = isIncome ? 'arrow-down-left' : 'arrow-up-right';
            const amountColor = isIncome ? 'text-emerald-600' : 'text-rose-600';
            const sign = isIncome ? '+' : '-';

            const receiptBadge = tx.receipt
                ? `<button onclick="openReceiptModal('${tx.id}')" class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-sky-100 hover:bg-sky-200 text-sky-800 text-[11px] font-semibold transition">
                        <i data-lucide="image" class="w-3.5 h-3.5"></i> Lihat Struk
                   </button>`
                : '';

            const deleteBtn = allowDelete
                ? `<button onclick="deleteTransaction('${tx.id}')" title="Hapus" class="p-1.5 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50 transition">
                        <i data-lucide="trash-2" class="w-4 h-4"></i>
                   </button>`
                : '';

            return `
                <div class="py-3.5 flex items-center justify-between gap-3">
                    <div class="flex items-center gap-3 min-w-0">
                        <div class="w-10 h-10 rounded-2xl border ${iconBg} flex items-center justify-center shrink-0">
                            <i data-lucide="${iconName}" class="w-5 h-5"></i>
                        </div>
                        <div class="min-w-0">
                            <p class="font-semibold text-sm text-slate-800 truncate">${escapeHTML(tx.note)}</p>
                            <div class="flex flex-wrap items-center gap-x-2 gap-y-1 mt-0.5 text-xs text-slate-500">
                                <span class="font-medium text-sky-700">${escapeHTML(tx.category)}</span>
                                <span>•</span>
                                <span>${formatDateIndo(tx.date)}</span>
                                ${receiptBadge}
                            </div>
                        </div>
                    </div>
                    <div class="flex items-center gap-2 shrink-0">
                        <span class="font-display font-bold text-sm sm:text-base ${amountColor}">${sign}${formatCurrency(tx.amount)}</span>
                        ${deleteBtn}
                    </div>
                </div>
            `;
        }

        function renderRecentList(filtered) {
            const container = document.getElementById('recentTransactionsList');
            if (filtered.length === 0) {
                container.innerHTML = `<div class="py-8 text-center text-sm text-slate-400">Belum ada transaksi pada periode ini.</div>`;
                return;
            }
            container.innerHTML = filtered.slice(0, 5).map(tx => createTransactionItemHTML(tx, false)).join('');
        }

        function renderHistoryList() {
            const container = document.getElementById('fullHistoryList');
            const query = document.getElementById('searchTxInput').value.toLowerCase();
            const typeFilter = document.getElementById('filterTxType').value;

            let list = getFilteredTransactions().filter(tx => {
                const matchText = tx.note.toLowerCase().includes(query) || tx.category.toLowerCase().includes(query);
                if (!matchText) return false;
                if (typeFilter === 'income') return tx.type === 'income';
                if (typeFilter === 'expense') return tx.type === 'expense';
                if (typeFilter === 'with_receipt') return Boolean(tx.receipt);
                return true;
            });

            if (list.length === 0) {
                container.innerHTML = `<div class="py-10 text-center text-sm text-slate-400">Tidak ditemukan transaksi yang sesuai filter.</div>`;
                return;
            }

            container.innerHTML = list.map(tx => createTransactionItemHTML(tx, true)).join('');
            lucide.createIcons();
        }

        // =========================================================================
        // 5. INTEGRASI GOOGLE DRIVE API V3 (OAUTH2 + BACKUP & RESTORE JSON)
        // =========================================================================
        let googleTokenClient = null;
        let googleAccessToken = null;
        const DRIVE_BACKUP_FILENAME = 'DompetBiru_Backup.json';

        function loadGoogleDriveSettings() {
            const savedClientId = localStorage.getItem('dompetbiru_gdrive_client_id') || '';
            document.getElementById('googleClientIdInput').value = savedClientId;
            document.getElementById('currentOriginHint').textContent = window.location.origin;

            const lastSync = localStorage.getItem('dompetbiru_last_sync');
            if (lastSync) {
                document.getElementById('lastSyncLabel').textContent = 'Terakhir sync: ' + lastSync;
            }
        }

        function saveGoogleClientId() {
            const cid = document.getElementById('googleClientIdInput').value.trim();
            localStorage.setItem('dompetbiru_gdrive_client_id', cid);
            showToast('Google Client ID berhasil disimpan!', 'success');
        }

        function connectGoogleDrive() {
            const clientId = document.getElementById('googleClientIdInput').value.trim();
            if (!clientId) {
                showToast('Masukkan Google OAuth Client ID terlebih dahulu.', 'error');
                return;
            }
            if (typeof google === 'undefined' || !google.accounts || !google.accounts.oauth2) {
                showToast('Library Google Identity belum siap. Pastikan koneksi internet aktif.', 'error');
                return;
            }

            googleTokenClient = google.accounts.oauth2.initTokenClient({
                client_id: clientId,
                scope: 'https://www.googleapis.com/auth/drive.file',
                callback: (tokenResponse) => {
                    if (tokenResponse && tokenResponse.access_token) {
                        googleAccessToken = tokenResponse.access_token;
                        updateDriveConnectedUI(true);
                        showToast('Terhubung ke Google Drive Anda!', 'success');
                    }
                }
            });

            googleTokenClient.requestAccessToken({ prompt: 'consent' });
        }

        function updateDriveConnectedUI(connected) {
            const dot = document.getElementById('driveStatusDot');
            const text = document.getElementById('driveStatusText');
            const pill = document.getElementById('driveConnectionPill');
            const btnText = document.getElementById('btnConnectDriveText');

            if (connected) {
                dot.className = 'w-2 h-2 rounded-full bg-emerald-500 animate-pulse';
                text.textContent = 'Drive Aktif';
                pill.className = 'self-start sm:self-center px-3 py-1.5 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200';
                pill.textContent = 'Terhubung ke Google Drive';
                btnText.textContent = 'Akun Google Terhubung';
            }
        }

        async function findDriveBackupFileId() {
            const q = encodeURIComponent(`name='${DRIVE_BACKUP_FILENAME}' and trashed=false`);
            const res = await fetch(`https://www.googleapis.com/drive/v3/files?q=${q}&fields=files(id,name,modifiedTime)`, {
                headers: { Authorization: `Bearer ${googleAccessToken}` }
            });
            if (!res.ok) throw new Error('Gagal mencari file di Google Drive');
            const data = await res.json();
            return (data.files && data.files.length > 0) ? data.files[0].id : null;
        }

        async function backupToGoogleDrive(silent = false) {
            if (!googleAccessToken) {
                if (!silent) showToast('Silakan klik "Hubungkan Google Drive" terlebih dahulu.', 'error');
                return;
            }

            try {
                if (!silent) showToast('Mengunggah data & struk ke Google Drive...', 'info');
                const payload = JSON.stringify({
                    app: 'DompetBiru PWA',
                    exportedAt: new Date().toISOString(),
                    transactions: allTransactions
                });

                const existingFileId = await findDriveBackupFileId();
                const metadata = {
                    name: DRIVE_BACKUP_FILENAME,
                    mimeType: 'application/json'
                };

                const boundary = '-------dompetbiru31415926535';
                const multipartRequestBody =
                    `--${boundary}\r\n` +
                    `Content-Type: application/json; charset=UTF-8\r\n\r\n` +
                    `${JSON.stringify(metadata)}\r\n` +
                    `--${boundary}\r\n` +
                    `Content-Type: application/json\r\n\r\n` +
                    `${payload}\r\n` +
                    `--${boundary}--`;

                const url = existingFileId
                    ? `https://www.googleapis.com/upload/drive/v3/files/${existingFileId}?uploadType=multipart`
                    : `https://www.googleapis.com/upload/drive/v3/files?uploadType=multipart`;

                const method = existingFileId ? 'PATCH' : 'POST';

                const uploadRes = await fetch(url, {
                    method,
                    headers: {
                        Authorization: `Bearer ${googleAccessToken}`,
                        'Content-Type': `multipart/related; boundary=${boundary}`
                    },
                    body: multipartRequestBody
                });

                if (!uploadRes.ok) throw new Error('Gagal menyimpan ke Google Drive');

                const nowStr = new Date().toLocaleString('id-ID');
                localStorage.setItem('dompetbiru_last_sync', nowStr);
                document.getElementById('lastSyncLabel').textContent = 'Terakhir sync: ' + nowStr;
                if (!silent) showToast('Backup berhasil tersimpan di Google Drive!', 'success');
            } catch (err) {
                if (!silent) showToast('Error Google Drive: ' + err.message, 'error');
            }
        }

        async function restoreFromGoogleDrive() {
            if (!googleAccessToken) {
                showToast('Silakan klik "Hubungkan Google Drive" terlebih dahulu.', 'error');
                return;
            }

            try {
                showToast('Mengambil cadangan dari Google Drive...', 'info');
                const fileId = await findDriveBackupFileId();
                if (!fileId) {
                    showToast('File backup DompetBiru_Backup.json belum ditemukan di Google Drive.', 'error');
                    return;
                }

                const res = await fetch(`https://www.googleapis.com/drive/v3/files/${fileId}?alt=media`, {
                    headers: { Authorization: `Bearer ${googleAccessToken}` }
                });
                if (!res.ok) throw new Error('Gagal mengunduh file backup');

                const parsed = await res.json();
                if (parsed && Array.isArray(parsed.transactions)) {
                    await clearAndReplaceAllDB(parsed.transactions);
                    allTransactions = await loadAllTransactionsFromDB();
                    populateYearFilter();
                    refreshUI();
                    showToast(`Berhasil memulihkan ${parsed.transactions.length} transaksi dari Drive!`, 'success');
                }
            } catch (err) {
                showToast('Gagal restore: ' + err.message, 'error');
            }
        }

        // =========================================================================
        // 6. EXPORT & IMPORT LOKAL (CSV EXCEL & JSON)
        // =========================================================================
        function exportToCSV() {
            if (allTransactions.length === 0) {
                showToast('Tidak ada data untuk diexport.', 'error');
                return;
            }
            const headers = ['ID', 'Tanggal', 'Jenis', 'Kategori', 'Nominal (Rp)', 'Keterangan', 'Ada Foto Struk'];
            const rows = allTransactions.map(t => [
                t.id,
                t.date,
                t.type === 'income' ? 'Pemasukan' : 'Pengeluaran',
                `"${t.category.replace(/"/g, '""')}"`,
                t.amount,
                `"${t.note.replace(/"/g, '""')}"`,
                t.receipt ? 'Ya' : 'Tidak'
            ]);

            const csvContent = [headers.join(','), ...rows.map(r => r.join(','))].join('\n');
            const blob = new Blob(['\uFEFF' + csvContent], { type: 'text/csv;charset=utf-8;' });
            downloadBlob(blob, `Laporan_Keuangan_${new Date().toISOString().slice(0, 10)}.csv`);
            showToast('File Excel (CSV) berhasil diunduh!', 'success');
        }

        function exportToJSON() {
            const payload = JSON.stringify({
                app: 'DompetBiru PWA',
                exportedAt: new Date().toISOString(),
                transactions: allTransactions
            }, null, 2);
            const blob = new Blob([payload], { type: 'application/json' });
            downloadBlob(blob, `DompetBiru_Backup_${new Date().toISOString().slice(0, 10)}.json`);
            showToast('File Backup JSON (termasuk foto struk) diunduh!', 'success');
        }

        function importFromJSON(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = async (e) => {
                try {
                    const parsed = JSON.parse(e.target.result);
                    const items = Array.isArray(parsed) ? parsed : parsed.transactions;
                    if (!Array.isArray(items)) throw new Error('Format JSON tidak valid');
                    await clearAndReplaceAllDB(items);
                    allTransactions = await loadAllTransactionsFromDB();
                    populateYearFilter();
                    refreshUI();
                    showToast(`Berhasil memuat ${items.length} transaksi dari file!`, 'success');
                } catch (err) {
                    showToast('Gagal membaca file JSON: ' + err.message, 'error');
                }
            };
            reader.readAsText(file);
        }

        function downloadStandaloneHTML() {
            const htmlContent = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
            const blob = new Blob([htmlContent], { type: 'text/html' });
            downloadBlob(blob, 'DompetBiru-Keuangan-App.html');
            showToast('File aplikasi HTML siap dipindahkan ke HP Android!', 'success');
        }

        function downloadBlob(blob, filename) {
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = filename;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        }

        function confirmResetData() {
            document.getElementById('resetConfirmModal').classList.remove('hidden');
        }

        async function executeResetData() {
            await clearAndReplaceAllDB([]);
            localStorage.setItem('dompetbiru_initialized', 'true');
            allTransactions = [];
            refreshUI();
            document.getElementById('resetConfirmModal').classList.add('hidden');
            showToast('Seluruh data transaksi lokal telah dibersihkan.', 'info');
        }

        // =========================================================================
        // 7. NAVIGASI TAB, MODAL STRUK & UTILITAS UI
        // =========================================================================
        function switchTab(tabName) {
            document.querySelectorAll('.tab-section').forEach(sec => sec.classList.add('hidden'));
            document.getElementById('tab-' + tabName).classList.remove('hidden');

            document.querySelectorAll('.nav-btn').forEach(btn => {
                if (btn.dataset.tab === tabName) {
                    btn.classList.add('tab-active');
                    btn.classList.remove('text-slate-600', 'text-slate-500');
                } else {
                    btn.classList.remove('tab-active');
                    btn.classList.add('text-slate-600');
                }
            });

            // Sembunyikan filter periode saat di tab input atau pengaturan drive
            const filterBar = document.getElementById('globalFilterBar');
            if (tabName === 'tambah' || tabName === 'drive') {
                filterBar.classList.add('hidden');
            } else {
                filterBar.classList.remove('hidden');
            }

            window.scrollTo({ top: 0, behavior: 'smooth' });
            lucide.createIcons();
        }

        function openReceiptModal(txId) {
            const tx = allTransactions.find(t => t.id === txId);
            if (!tx || !tx.receipt) return;

            document.getElementById('modalReceiptTitle').textContent = tx.note;
            document.getElementById('modalReceiptMeta').textContent = `${tx.category} • ${formatDateIndo(tx.date)} • ${formatCurrency(tx.amount)}`;
            document.getElementById('modalReceiptImage').src = tx.receipt;
            document.getElementById('modalReceiptDownload').href = tx.receipt;
            document.getElementById('modalReceiptDownload').download = `Struk_${tx.date}_${tx.note.replace(/\s+/g, '_')}.jpg`;
            document.getElementById('receiptModal').classList.remove('hidden');
        }

        function closeReceiptModal(e) {
            if (!e || e.target === document.getElementById('receiptModal')) {
                document.getElementById('receiptModal').classList.add('hidden');
            }
        }

        function openInstallModal() {
            document.getElementById('installModal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closeInstallModal(e) {
            if (!e || e.target === document.getElementById('installModal')) {
                document.getElementById('installModal').classList.add('hidden');
            }
        }

        function showToast(message, type = 'info') {
            const container = document.getElementById('toastContainer');
            const colors = {
                success: 'bg-emerald-600 text-white',
                error: 'bg-rose-600 text-white',
                info: 'bg-sky-700 text-white'
            };
            const toast = document.createElement('div');
            toast.className = `${colors[type] || colors.info} px-4 py-3 rounded-2xl shadow-lg text-xs sm:text-sm font-medium flex items-center justify-between gap-2 pointer-events-auto animate-slide-up`;
            toast.innerHTML = `<span>${escapeHTML(message)}</span>`;
            container.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transition = 'opacity 0.3s';
                setTimeout(() => toast.remove(), 300);
            }, 3400);
        }

        function formatDateIndo(dateStr) {
            if (!dateStr) return '-';
            const [y, m, d] = dateStr.split('-');
            const months = ['Jan', 'Feb', 'Mar', 'Apr', 'Mei', 'Jun', 'Jul', 'Agu', 'Sep', 'Okt', 'Nov', 'Des'];
            return `${d} ${months[parseInt(m, 10) - 1] || m} ${y}`;
        }

        function escapeHTML(str) {
            return String(str).replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));
        }

        // =========================================================================
        // 8. INISIALISASI APLIKASI SAAT HALAMAN DIMUAT
        // =========================================================================
        window.addEventListener('DOMContentLoaded', async () => {
            // Set tanggal hari ini pada form
            const now = new Date();
            const yyyy = now.getFullYear();
            const mm = String(now.getMonth() + 1).padStart(2, '0');
            const dd = String(now.getDate()).padStart(2, '0');
            document.getElementById('txDate').value = `${yyyy}-${mm}-${dd}`;
            document.getElementById('filterMonth').value = mm;

            setTransactionType('expense');
            loadGoogleDriveSettings();

            await initDB();
            await seedInitialDataIfEmpty();
            allTransactions = await loadAllTransactionsFromDB();

            populateYearFilter();
            refreshUI();
            lucide.createIcons();
        });
    </script>
    https://script.google.com/macros/s/AKfycbymRqT7aUJW0ouhbYJAmmfpZ0Oy87B2V5ge0dN1utXYW0QlnP1lQtpjT3LIxX4sRAk1jg/exec
</body>
</html>
