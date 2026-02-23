<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>SIAGATEPAT - Dashboard Korban</title>
    
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/alpinejs@3.x.x/dist/cdn.min.js" defer></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"/>
    <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <style>
        :root {
            --bg: #f8fafc; /* Slate 50 - Latar belakang utama terang */
            --bg-card: #ffffff; /* Putih untuk kartu */
            --fg: #0f172a; /* Slate 900 - Teks utama gelap */
            --muted: #64748b; /* Slate 500 - Teks sekunder */
            --accent: #0891b2; /* Cyan 600 - Aksen lebih solid untuk light mode */
            --accent-glow: rgba(8, 145, 178, 0.2);
            --danger: #dc2626; /* Red 600 */
            --success: #16a34a; /* Green 600 */
            --warning: #d97706; /* Amber 600 */
            --border: rgba(0, 0, 0, 0.08);
        }
        
        body { 
            font-family: 'Space Grotesk', sans-serif; 
            background: var(--bg); 
            color: var(--fg);
            overflow-x: hidden;
        }
        
        .bg-pattern {
            /* Gradient lembut untuk light mode */
            background-image: 
                radial-gradient(ellipse at 10% 20%, rgba(8, 145, 178, 0.08) 0%, transparent 50%),
                radial-gradient(ellipse at 90% 80%, rgba(220, 38, 38, 0.05) 0%, transparent 40%),
                radial-gradient(ellipse at 50% 50%, rgba(22, 163, 74, 0.05) 0%, transparent 60%);
        }
        
        .grid-bg {
            background-image: 
                linear-gradient(rgba(0,0,0,0.03) 1px, transparent 1px),
                linear-gradient(90deg, rgba(0,0,0,0.03) 1px, transparent 1px);
            background-size: 60px 60px;
        }
        
        .custom-scroll::-webkit-scrollbar { width: 6px; }
        .custom-scroll::-webkit-scrollbar-track { background: transparent; }
        .custom-scroll::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 10px; }
        
        .glass-card {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(12px);
            border: 1px solid var(--border);
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -2px rgba(0, 0, 0, 0.05);
        }
        
        .sos-pulse { 
            animation: sos-pulse 1.5s ease-in-out infinite; 
        }
        @keyframes sos-pulse {
            0%, 100% { 
                box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.4),
                            0 0 10px rgba(220, 38, 38, 0.2); 
            }
            50% { 
                box-shadow: 0 0 0 12px rgba(220, 38, 38, 0),
                            0 0 20px rgba(220, 38, 38, 0.3); 
            }
        }
        
        .glow-accent { 
            box-shadow: 0 0 30px var(--accent-glow),
                        0 0 60px rgba(8, 145, 178, 0.1); 
        }
        
        .status-dot {
            animation: statusPulse 2s ease-in-out infinite;
        }
        @keyframes statusPulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }
        
        input:focus, select:focus, textarea:focus {
            outline: none;
            border-color: var(--accent) !important;
            box-shadow: 0 0 0 3px var(--accent-glow);
        }
        
        .card-hover {
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .card-hover:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
            border-color: rgba(8, 145, 178, 0.3);
        }
        
        .btn-primary {
            background: linear-gradient(135deg, var(--accent) 0%, #0e7490 100%);
            transition: all 0.3s ease;
            color: white;
        }
        .btn-primary:hover {
            transform: translateY(-1px);
            box-shadow: 0 8px 30px var(--accent-glow);
        }
        
        .btn-danger {
            background: linear-gradient(135deg, var(--danger) 0%, #b91c1c 100%);
            transition: all 0.3s ease;
            color: white;
        }
        .btn-danger:hover {
            transform: translateY(-1px);
            box-shadow: 0 8px 30px rgba(220, 38, 38, 0.3);
        }
        
        .progress-bar {
            background: linear-gradient(90deg, var(--accent) 0%, var(--success) 100%);
        }
        
        .floating-shape {
            position: absolute;
            border-radius: 50%;
            filter: blur(80px);
            opacity: 0.6;
            animation: float 20s ease-in-out infinite;
        }
        @keyframes float {
            0%, 100% { transform: translate(0, 0) rotate(0deg); }
            25% { transform: translate(30px, -30px) rotate(90deg); }
            50% { transform: translate(0, -50px) rotate(180deg); }
            75% { transform: translate(-30px, -30px) rotate(270deg); }
        }
        
        .loading-spinner {
            animation: spin 1s linear infinite;
        }
        @keyframes spin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        
        [x-cloak] { display: none !important; }
        
        @media (prefers-reduced-motion: reduce) {
            *, *::before, *::after {
                animation-duration: 0.01ms !important;
                animation-iteration-count: 1 !important;
                transition-duration: 0.01ms !important;
            }
        }
        
        .safe-area-bottom {
            padding-bottom: env(safe-area-inset-bottom, 0);
        }
        
        .input-error {
            border-color: #dc2626 !important;
        }
        
        .shake {
            animation: shake 0.5s ease-in-out;
        }
        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-5px); }
            75% { transform: translateX(5px); }
        }
    </style>
</head>

<body x-data="siagaApp()" x-init="init()" class="min-h-screen bg-pattern grid-bg">
    
    <!-- Floating Background Elements -->
    <div class="fixed inset-0 overflow-hidden pointer-events-none z-0">
        <div class="floating-shape w-96 h-96 bg-cyan-300/20 top-0 -left-48"></div>
        <div class="floating-shape w-80 h-80 bg-rose-300/20 bottom-20 -right-40" style="animation-delay: -5s;"></div>
        <div class="floating-shape w-64 h-64 bg-emerald-300/20 top-1/2 left-1/3" style="animation-delay: -10s;"></div>
    </div>

    <!-- SIREN AUDIO -->
    <audio id="sirenSound" loop preload="auto">
        <source src="https://actions.google.com/sounds/v1/alarms/beep_short.ogg" type="audio/ogg">
    </audio>

    <!-- Toast Notifications -->
    <div class="fixed top-4 right-4 z-[200] space-y-2 max-w-sm">
        <template x-for="toast in toasts" :key="toast.id">
            <div x-show="toast.show" 
                 x-transition:enter="transition ease-out duration-300"
                 x-transition:enter-start="opacity-0 transform translate-x-full"
                 x-transition:enter-end="opacity-100 transform translate-x-0"
                 x-transition:leave="transition ease-in duration-200"
                 x-transition:leave-start="opacity-100"
                 x-transition:leave-end="opacity-0"
                 class="glass-card px-5 py-4 rounded-2xl flex items-center gap-3 shadow-lg"
                 :class="toast.type === 'error' ? 'border-l-4 border-l-red-500' : toast.type === 'success' ? 'border-l-4 border-l-green-500' : 'border-l-4 border-l-cyan-500'">
                <div class="w-8 h-8 rounded-full flex items-center justify-center shrink-0"
                     :class="toast.type === 'error' ? 'bg-red-100' : toast.type === 'success' ? 'bg-green-100' : 'bg-cyan-100'">
                    <span x-text="toast.type === 'error' ? '✕' : toast.type === 'success' ? '✓' : 'ℹ'" 
                          :class="toast.type === 'error' ? 'text-red-600' : toast.type === 'success' ? 'text-green-600' : 'text-cyan-600'"></span>
                </div>
                <p class="text-sm font-medium flex-1 text-slate-700" x-text="toast.msg"></p>
            </div>
        </template>
    </div>

    <!-- LOGIN SCREEN -->
    <template x-if="!isLogged">
        <div class="fixed inset-0 z-50 flex items-center justify-center p-6 overflow-y-auto bg-slate-100">
            <div class="w-full max-w-md animate__animated animate__fadeInUp py-8 relative z-10">
                <!-- Logo -->
                <div class="text-center mb-8">
                    <div class="w-24 h-24 mx-auto mb-5 rounded-3xl bg-gradient-to-br from-cyan-500 to-teal-500 flex items-center justify-center text-5xl glow-accent relative shadow-lg">
                        <span class="relative z-10 text-white">S</span>
                    </div>
                    <h1 class="text-4xl font-bold tracking-tight text-slate-800">SIAGATEPAT</h1>
                    <p class="text-sm text-slate-500 mt-2 font-light">Sistem Informasi Evakuasi Korban Bencana</p>
                </div>
                
                <!-- Login Form -->
                <div x-show="!registerMode" class="glass-card p-8 rounded-3xl space-y-5 animate__animated animate__fadeIn shadow-xl">
                    <div class="text-center mb-6">
                        <h3 class="font-bold text-xl text-slate-800">Masuk ke Akun</h3>
                        <p class="text-xs text-slate-500 mt-1">Gunakan nama dan password terdaftar</p>
                    </div>
                    
                    <div>
                        <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider block mb-2">Nama Lengkap</label>
                        <input type="text" x-model="loginForm.name" 
                               @keydown.enter="performLogin()"
                               :class="loginErrors.name ? 'input-error shake' : ''"
                               class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3.5 text-slate-800 placeholder-slate-400 transition-all"
                               placeholder="Masukkan nama lengkap">
                        <p x-show="loginErrors.name" class="text-red-500 text-xs mt-1" x-text="loginErrors.name"></p>
                    </div>
                    <div>
                        <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider block mb-2">Password</label>
                        <input type="password" x-model="loginForm.password" 
                               @keydown.enter="performLogin()"
                               :class="loginErrors.password ? 'input-error shake' : ''"
                               class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3.5 text-slate-800 placeholder-slate-400 transition-all"
                               placeholder="Masukkan password">
                        <p x-show="loginErrors.password" class="text-red-500 text-xs mt-1" x-text="loginErrors.password"></p>
                    </div>
                    
                    <button @click="performLogin()" 
                            :disabled="isLoading"
                            class="w-full btn-primary py-4 rounded-xl font-bold uppercase tracking-wider disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2 shadow-md">
                        <span x-show="isLoading" class="loading-spinner">
                            <svg class="w-5 h-5 text-white" fill="none" viewBox="0 0 24 24">
                                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                            </svg>
                        </span>
                        <span x-text="isLoading ? 'Memproses...' : 'Masuk'"></span>
                    </button>
                    
                    <div class="text-center pt-5 border-t border-slate-100">
                        <p class="text-slate-500 text-sm mb-3">Belum punya akun?</p>
                        <button @click="registerMode = true; resetErrors();" 
                                class="w-full bg-slate-100 hover:bg-slate-200 text-slate-700 py-3.5 rounded-xl font-semibold transition-colors">
                            Daftar Akun Baru
                        </button>
                    </div>
                </div>
                
                <!-- Register Form -->
                <div x-show="registerMode" class="glass-card p-8 rounded-3xl space-y-5 animate__animated animate__fadeIn shadow-xl">
                    <div class="flex items-center justify-between mb-4">
                        <h3 class="font-bold text-xl text-slate-800">Daftar Akun Baru</h3>
                        <button @click="registerMode = false; resetErrors();" class="text-slate-500 hover:text-slate-800 text-sm flex items-center gap-1 transition-colors">
                            <span>←</span> Kembali
                        </button>
                    </div>
                    
                    <div>
                        <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider block mb-2">Nama Lengkap *</label>
                        <input type="text" x-model="registerForm.name" 
                               :class="registerErrors.name ? 'input-error' : ''"
                               class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3.5 text-slate-800 placeholder-slate-400 transition-all"
                               placeholder="Masukkan nama lengkap">
                        <p x-show="registerErrors.name" class="text-red-500 text-xs mt-1" x-text="registerErrors.name"></p>
                    </div>
                    
                    <div>
                        <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider block mb-2">Password *</label>
                        <input type="password" x-model="registerForm.password" 
                               :class="registerErrors.password ? 'input-error' : ''"
                               class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3.5 text-slate-800 placeholder-slate-400 transition-all"
                               placeholder="Minimal 6 karakter">
                        <p x-show="registerErrors.password" class="text-red-500 text-xs mt-1" x-text="registerErrors.password"></p>
                    </div>
                    
                    <div>
                        <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider block mb-2">Konfirmasi Password *</label>
                        <input type="password" x-model="registerForm.confirmPassword" 
                               :class="registerErrors.confirmPassword ? 'input-error' : ''"
                               class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3.5 text-slate-800 placeholder-slate-400 transition-all"
                               placeholder="Ulangi password">
                        <p x-show="registerErrors.confirmPassword" class="text-red-500 text-xs mt-1" x-text="registerErrors.confirmPassword"></p>
                    </div>
                    
                    <div>
                        <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider block mb-2">Nomor HP (WhatsApp)</label>
                        <input type="tel" x-model="registerForm.phone" 
                               :class="registerErrors.phone ? 'input-error' : ''"
                               class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3.5 text-slate-800 placeholder-slate-400 transition-all"
                               placeholder="08xxxxxxxxxx">
                        <p x-show="registerErrors.phone" class="text-red-500 text-xs mt-1" x-text="registerErrors.phone"></p>
                    </div>
                    
                    <div>
                        <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider block mb-2">Alamat Lengkap</label>
                        <textarea x-model="registerForm.address" rows="2"
                                  class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3.5 text-slate-800 placeholder-slate-400 transition-all resize-none"
                                  placeholder="Alamat lengkap Anda"></textarea>
                    </div>
                    
                    <button @click="performRegister()" 
                            :disabled="isLoading"
                            class="w-full bg-gradient-to-r from-emerald-500 to-teal-500 text-white py-4 rounded-xl font-bold uppercase tracking-wider hover:from-emerald-600 hover:to-teal-600 transition-all disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2 shadow-md">
                        <span x-show="isLoading" class="loading-spinner">
                            <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24">
                                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                            </svg>
                        </span>
                        <span x-text="isLoading ? 'Memproses...' : 'Daftar Sekarang'"></span>
                    </button>
                    
                    <p class="text-xs text-slate-400 text-center">* Data tersimpan permanen di perangkat ini</p>
                </div>
            </div>
        </div>
    </template>

    <!-- MAIN DASHBOARD -->
    <template x-if="isLogged">
        <div class="flex h-screen relative z-10">
            <!-- SIDEBAR (Desktop) -->
            <aside class="hidden lg:flex flex-col w-72 border-r border-slate-200 bg-white/50 backdrop-blur-xl">
                <div class="p-6 border-b border-slate-100">
                    <div class="flex items-center gap-4">
                        <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-cyan-500 to-teal-500 flex items-center justify-center text-2xl font-bold text-white shadow-md">
                            S
                        </div>
                        <div>
                            <h1 class="font-bold text-lg text-slate-800">SIAGATEPAT</h1>
                            <p class="text-[10px] text-slate-500 uppercase tracking-widest">Dashboard Korban</p>
                        </div>
                    </div>
                </div>
                
                <nav class="flex-1 p-4 space-y-1 overflow-y-auto custom-scroll">
                    <button @click="activeTab = 'beranda'" 
                            :class="activeTab === 'beranda' ? 'bg-cyan-50 text-cyan-700 border-l-2 border-cyan-500' : 'text-slate-600 hover:bg-slate-50'"
                            class="w-full flex items-center gap-3 px-4 py-3.5 rounded-r-xl transition-all text-left group">
                        <svg class="w-5 h-5 transition-transform group-hover:scale-110" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"/></svg>
                        <span class="font-medium text-sm">Beranda</span>
                    </button>
                    
                    <button @click="activeTab = 'sos'" 
                            :class="activeTab === 'sos' ? 'bg-rose-50 text-rose-700 border-l-2 border-rose-500' : 'text-slate-600 hover:bg-slate-50'"
                            class="w-full flex items-center gap-3 px-4 py-3.5 rounded-r-xl transition-all text-left group">
                        <span class="text-lg transition-transform group-hover:scale-110 font-bold">SOS</span>
                        <span class="font-medium text-sm">Darurat</span>
                        <span x-show="appMode === 'DARURAT'" class="ml-auto w-2.5 h-2.5 bg-rose-500 rounded-full animate-pulse"></span>
                    </button>
                    
                    <button @click="activeTab = 'bantuan'" 
                            :class="activeTab === 'bantuan' ? 'bg-amber-50 text-amber-700 border-l-2 border-amber-500' : 'text-slate-600 hover:bg-slate-50'"
                            class="w-full flex items-center gap-3 px-4 py-3.5 rounded-r-xl transition-all text-left group">
                        <span class="text-lg transition-transform group-hover:scale-110">📦</span>
                        <span class="font-medium text-sm">Bantuan</span>
                    </button>
                    
                    <button @click="activeTab = 'profil'" 
                            :class="activeTab === 'profil' ? 'bg-cyan-50 text-cyan-700 border-l-2 border-cyan-500' : 'text-slate-600 hover:bg-slate-50'"
                            class="w-full flex items-center gap-3 px-4 py-3.5 rounded-r-xl transition-all text-left group">
                        <span class="text-lg transition-transform group-hover:scale-110">👤</span>
                        <span class="font-medium text-sm">Profil</span>
                    </button>
                </nav>
                
                <div class="p-4 border-t border-slate-100">
                    <div class="flex items-center gap-3 mb-3 p-3 rounded-xl bg-slate-50">
                        <div class="w-10 h-10 rounded-full bg-gradient-to-br from-cyan-500 to-teal-500 flex items-center justify-center text-sm font-bold text-white">
                            <span x-text="userData.name ? userData.name.charAt(0).toUpperCase() : 'U'"></span>
                        </div>
                        <div class="flex-1 min-w-0">
                            <p class="font-medium text-sm text-slate-800 truncate" x-text="userData.name"></p>
                            <p class="text-xs text-slate-500 truncate" x-text="userData.phone || 'Belum ada HP'"></p>
                        </div>
                    </div>
                    <button @click="logout()" class="w-full text-rose-600 hover:bg-rose-50 py-2.5 rounded-xl text-sm font-medium transition-colors">
                        Keluar
                    </button>
                </div>
            </aside>
            
            <!-- MAIN CONTENT -->
            <main class="flex-1 overflow-y-auto custom-scroll pb-24 lg:pb-0">
                
                <!-- Mobile Header -->
                <div class="lg:hidden sticky top-0 z-40 bg-white/80 backdrop-blur-xl border-b border-slate-200 p-4">
                    <div class="flex items-center justify-between">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-cyan-500 to-teal-500 flex items-center justify-center font-bold text-white shadow-sm">
                                S
                            </div>
                            <div>
                                <h1 class="font-bold text-slate-800">SIAGATEPAT</h1>
                                <p class="text-[10px] text-slate-500" x-text="appMode"></p>
                            </div>
                        </div>
                        <div class="flex items-center gap-3">
                            <button @click="refreshData()" class="p-2 rounded-lg bg-slate-100 hover:bg-slate-200 transition-colors" title="Refresh Data">
                                <svg class="w-5 h-5 text-slate-500" :class="isSyncing ? 'loading-spinner' : ''" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/>
                                </svg>
                            </button>
                            <div :class="appMode === 'DARURAT' ? 'bg-rose-500' : 'bg-emerald-500'" 
                                 class="w-3 h-3 rounded-full status-dot"></div>
                        </div>
                    </div>
                </div>
                
                <div class="p-4 lg:p-8 max-w-5xl mx-auto">
                    
                    <!-- BERANDA TAB -->
                    <div x-show="activeTab === 'beranda'" x-transition class="space-y-6 animate__animated animate__fadeIn">
                        
                        <!-- Status Banner -->
                        <div :class="appMode === 'DARURAT' ? 'bg-gradient-to-r from-rose-50 to-rose-100 border-rose-300' : 'bg-gradient-to-r from-cyan-50 to-teal-50 border-cyan-200'" 
                             class="glass-card p-8 rounded-3xl border relative overflow-hidden shadow-sm">
                            <div class="absolute -right-16 -top-16 text-[180px] opacity-10" x-text="appMode === 'DARURAT' ? '!' : '✓'"></div>
                            <div class="relative">
                                <p class="text-xs font-semibold text-slate-500 uppercase tracking-widest mb-2">Status Sistem</p>
                                <h2 class="text-4xl font-bold mb-3" 
                                    :class="appMode === 'DARURAT' ? 'text-rose-600' : 'text-cyan-700'"
                                    x-text="appMode === 'DARURAT' ? 'DARURAT AKTIF' : 'KONDISI AMAN'"></h2>
                                <p class="text-slate-600 text-sm" x-text="appMode === 'DARURAT' ? 'Tim rescue sedang menuju lokasi Anda' : 'Tidak ada laporan darurat aktif'"></p>
                                
                                <!-- Progress Status saat DARURAT -->
                                <div x-show="appMode === 'DARURAT'" class="mt-6 p-4 bg-white/50 rounded-xl border border-slate-200">
                                    <div class="flex items-center justify-between mb-2">
                                        <span class="text-xs text-slate-500">Progress Penanganan</span>
                                        <span class="text-xs font-medium text-cyan-700" x-text="sosWorkflow[currentWorkflowIndex] || '-'"></span>
                                    </div>
                                    <div class="w-full h-2 bg-slate-200 rounded-full overflow-hidden">
                                        <div class="h-full progress-bar rounded-full transition-all duration-500"
                                             :style="'width: ' + (currentWorkflowIndex / (sosWorkflow.length - 1) * 100) + '%'"></div>
                                    </div>
                                </div>
                            </div>
                        </div>
                        
                        <!-- Quick Actions -->
                        <div class="grid grid-cols-2 gap-4">
                            <button @click="activeTab = 'sos'" 
                                    class="glass-card p-6 rounded-2xl text-center hover:border-rose-300 transition-all group card-hover">
                                <div class="w-20 h-20 mx-auto mb-4 rounded-2xl bg-rose-100 flex items-center justify-center group-hover:scale-110 transition-transform"
                                     :class="appMode === 'DARURAT' ? 'sos-pulse' : ''">
                                    <span class="text-rose-600 font-bold text-2xl">SOS</span>
                                </div>
                                <h3 class="font-bold text-rose-600">Kirim SOS</h3>
                                <p class="text-xs text-slate-500 mt-1">Laporkan keadaan darurat</p>
                            </button>
                            
                            <button @click="sendSafeMessage()" 
                                    class="glass-card p-6 rounded-2xl text-center hover:border-emerald-300 transition-all group card-hover">
                                <div class="w-20 h-20 mx-auto mb-4 rounded-2xl bg-emerald-100 flex items-center justify-center text-4xl group-hover:scale-110 transition-transform">
                                    <span class="text-emerald-600">✓</span>
                                </div>
                                <h3 class="font-bold text-emerald-600">Saya Aman</h3>
                                <p class="text-xs text-slate-500 mt-1">Kabari keluarga</p>
                            </button>
                        </div>
                        
                        <!-- Info Cards -->
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <!-- Kebutuhan & Posko Card -->
                            <div @click="activeTab = 'bantuan'" class="glass-card p-6 rounded-2xl cursor-pointer hover:border-amber-300 transition-all card-hover">
                                <div class="flex items-center gap-3 mb-4">
                                    <div class="w-10 h-10 rounded-xl bg-amber-100 flex items-center justify-center">
                                        <span class="text-amber-600">📦</span>
                                    </div>
                                    <h3 class="font-bold text-slate-800">Kebutuhan & Posko</h3>
                                </div>
                                <div class="space-y-2 text-sm">
                                    <div class="flex items-center justify-between">
                                        <span class="text-slate-500">Kebutuhan:</span>
                                        <span class="font-medium text-amber-600" x-text="logisticsNeeds.length + ' item'">0 item</span>
                                    </div>
                                    <div class="flex items-center justify-between">
                                        <span class="text-slate-500">Posko Tujuan:</span>
                                        <span class="font-medium text-emerald-600 truncate ml-2" x-text="assignedPosko ? assignedPosko.name : 'Menunggu'">-</span>
                                    </div>
                                </div>
                            </div>
                            
                            <!-- Petugas Card -->
                            <div class="glass-card p-6 rounded-2xl" :class="officerInfo.name ? 'border-l-4 border-l-emerald-500' : ''">
                                <div class="flex items-center gap-3 mb-4">
                                    <div class="w-10 h-10 rounded-xl bg-emerald-100 flex items-center justify-center">
                                        <span class="text-xl">👨‍🚒</span>
                                    </div>
                                    <h3 class="font-bold text-slate-800">Petugas Penangan</h3>
                                </div>
                                <div x-show="officerInfo.name" class="flex items-center gap-3">
                                    <div class="flex-1">
                                        <p class="font-medium text-slate-800" x-text="officerInfo.name"></p>
                                        <p class="text-xs text-slate-500" x-text="officerInfo.note"></p>
                                    </div>
                                    <button @click="contactOfficer()" class="bg-emerald-600 hover:bg-emerald-700 text-white px-4 py-2 rounded-lg text-sm font-medium transition-colors shadow-sm">
                                        Hubungi
                                    </button>
                                </div>
                                <div x-show="!officerInfo.name" class="text-center py-4">
                                    <p class="text-slate-400 text-sm">Belum ada petugas ditugaskan</p>
                                </div>
                            </div>
                        </div>
                        
                        <!-- Hotline Darurat -->
                        <div class="glass-card p-6 rounded-2xl">
                            <div class="flex items-center gap-3 mb-5">
                                <div class="w-10 h-10 rounded-xl bg-rose-100 flex items-center justify-center">
                                    <span class="text-xl">🚨</span>
                                </div>
                                <div>
                                    <h3 class="font-bold text-lg text-slate-800">Hotline Darurat Nasional</h3>
                                    <p class="text-[10px] text-slate-500">Tekan untuk menelepon langsung</p>
                                </div>
                            </div>
                            
                            <div class="grid grid-cols-2 md:grid-cols-4 gap-3">
                                <a href="tel:110" class="bg-blue-50 hover:bg-blue-100 p-4 rounded-xl flex flex-col items-center justify-center gap-2 transition group border border-transparent hover:border-blue-200 text-center">
                                    <div class="w-12 h-12 rounded-full bg-blue-200 flex items-center justify-center text-2xl group-hover:scale-110 transition-transform">🚓</div>
                                    <div>
                                        <p class="font-bold text-sm text-blue-700 group-hover:text-blue-800 transition">Polisi</p>
                                        <p class="text-lg font-bold font-mono text-blue-600">110</p>
                                    </div>
                                </a>
                                
                                <a href="tel:113" class="bg-orange-50 hover:bg-orange-100 p-4 rounded-xl flex flex-col items-center justify-center gap-2 transition group border border-transparent hover:border-orange-200 text-center">
                                    <div class="w-12 h-12 rounded-full bg-orange-200 flex items-center justify-center text-2xl group-hover:scale-110 transition-transform">🚒</div>
                                    <div>
                                        <p class="font-bold text-sm text-orange-700 group-hover:text-orange-800 transition">Damkar</p>
                                        <p class="text-lg font-bold font-mono text-orange-600">113</p>
                                    </div>
                                </a>
                                
                                <a href="tel:118" class="bg-emerald-50 hover:bg-emerald-100 p-4 rounded-xl flex flex-col items-center justify-center gap-2 transition group border border-transparent hover:border-emerald-200 text-center">
                                    <div class="w-12 h-12 rounded-full bg-emerald-200 flex items-center justify-center text-2xl group-hover:scale-110 transition-transform">🚑</div>
                                    <div>
                                        <p class="font-bold text-sm text-emerald-700 group-hover:text-emerald-800 transition">Ambulans</p>
                                        <p class="text-lg font-bold font-mono text-emerald-600">118</p>
                                    </div>
                                </a>
                                
                                <a href="tel:115" class="bg-cyan-50 hover:bg-cyan-100 p-4 rounded-xl flex flex-col items-center justify-center gap-2 transition group border border-transparent hover:border-cyan-200 text-center">
                                    <div class="w-12 h-12 rounded-full bg-cyan-200 flex items-center justify-center text-2xl group-hover:scale-110 transition-transform">🚁</div>
                                    <div>
                                        <p class="font-bold text-sm text-cyan-700 group-hover:text-cyan-800 transition">Basarnas</p>
                                        <p class="text-lg font-bold font-mono text-cyan-600">115</p>
                                    </div>
                                </a>
                            </div>
                        </div>

                        <!-- Panduan Singkat -->
                        <div class="glass-card p-6 rounded-2xl">
                            <div class="flex items-center gap-3 mb-5">
                                <div class="w-10 h-10 rounded-xl bg-cyan-100 flex items-center justify-center">
                                    <span class="text-xl">📘</span>
                                </div>
                                <h3 class="font-bold text-lg text-slate-800">Panduan Singkat</h3>
                            </div>
                            
                            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                                <div class="bg-blue-50 p-4 rounded-xl border border-blue-100">
                                    <div class="flex items-center gap-2 mb-2">
                                        <span class="text-blue-500">🔵</span>
                                        <span class="font-medium text-sm text-blue-700">Sebelum</span>
                                    </div>
                                    <p class="text-xs text-slate-600">Siapkan tas darurat, pastikan HP terisi, hafal jalur evakuasi</p>
                                </div>
                                
                                <div class="bg-rose-50 p-4 rounded-xl border border-rose-100">
                                    <div class="flex items-center gap-2 mb-2">
                                        <span class="text-rose-500">🔴</span>
                                        <span class="font-medium text-sm text-rose-700">Saat Bencana</span>
                                    </div>
                                    <p class="text-xs text-slate-600">Tetap tenang, lindungi diri, gunakan fitur SOS</p>
                                </div>
                                
                                <div class="bg-emerald-50 p-4 rounded-xl border border-emerald-100">
                                    <div class="flex items-center gap-2 mb-2">
                                        <span class="text-emerald-500">🟢</span>
                                        <span class="font-medium text-sm text-emerald-700">Setelah</span>
                                    </div>
                                    <p class="text-xs text-slate-600">Cek kondisi, ikuti arahan petugas, kabari keluarga</p>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- SOS TAB -->
                    <div x-show="activeTab === 'sos'" x-transition class="space-y-6 animate__animated animate__fadeIn">
                        <h2 class="text-2xl font-bold text-slate-800">Lapor Darurat</h2>
                        
                        <div x-show="appMode === 'DARURAT'" class="bg-rose-50 border border-rose-200 rounded-3xl p-8 text-center">
                            <div class="w-20 h-20 mx-auto mb-5 rounded-full bg-rose-500 flex items-center justify-center text-4xl animate-bounce shadow-lg">
                                <span class="text-white">!</span>
                            </div>
                            <h3 class="text-2xl font-bold text-rose-600 mb-3">SOS AKTIF</h3>
                            <p class="text-slate-600 text-sm mb-6">Tim rescue sedang dalam perjalanan ke lokasi Anda.</p>
                            <div class="flex flex-col sm:flex-row gap-4 justify-center">
                                <button @click="activeTab = 'beranda'" class="bg-cyan-600 hover:bg-cyan-700 text-white px-8 py-4 rounded-xl font-bold transition-colors shadow-sm">
                                    Lihat Status
                                </button>
                                <button @click="cancelSOS()" class="bg-white text-rose-600 border border-rose-200 px-8 py-4 rounded-xl font-bold hover:bg-rose-50 transition-colors">
                                    Batalkan SOS
                                </button>
                            </div>
                        </div>
                        
                        <div x-show="appMode !== 'DARURAT'" class="glass-card p-8 rounded-3xl space-y-6">
                            <div class="text-center mb-8">
                                <div class="w-16 h-16 mx-auto mb-4 rounded-2xl bg-rose-100 flex items-center justify-center text-3xl">
                                    <span class="text-rose-500 font-bold text-xl">SOS</span>
                                </div>
                                <h3 class="font-bold text-xl text-slate-800">Formulir Laporan Darurat</h3>
                                <p class="text-xs text-slate-500 mt-1">Isi data berikut untuk meminta bantuan evakuasi</p>
                            </div>
                            
                            <div>
                                <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider block mb-2">Nama Pelapor</label>
                                <input type="text" x-model="sosForm.reporterName" disabled
                                       class="w-full bg-slate-100 border border-slate-200 rounded-xl px-4 py-3.5 text-slate-500 cursor-not-allowed">
                                <p class="text-[10px] text-slate-400 mt-1">* Terisi otomatis dari akun</p>
                            </div>
                            
                            <div>
                                <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider block mb-2">Jenis Bencana *</label>
                                <select x-model="sosForm.disasterType" 
                                        :class="sosErrors.disasterType ? 'input-error' : ''"
                                        class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3.5 text-slate-800 appearance-none cursor-pointer">
                                    <option value="">-- Pilih Jenis Bencana --</option>
                                    <option value="banjir">Banjir</option>
                                    <option value="gempa">Gempa Bumi</option>
                                    <option value="longsor">Tanah Longsor</option>
                                    <option value="kebakaran">Kebakaran</option>
                                    <option value="puting_beliung">Puting Beliung</option>
                                    <option value="lainnya">Lainnya</option>
                                </select>
                                <p x-show="sosErrors.disasterType" class="text-red-500 text-xs mt-1" x-text="sosErrors.disasterType"></p>
                            </div>
                            
                            <div>
                                <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider block mb-2">Jumlah Orang yang Dievakuasi *</label>
                                <input type="number" x-model="sosForm.peopleCount" min="1" placeholder="Masukkan jumlah orang"
                                       :class="sosErrors.peopleCount ? 'input-error' : ''"
                                       class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3.5 text-slate-800">
                                <p x-show="sosErrors.peopleCount" class="text-red-500 text-xs mt-1" x-text="sosErrors.peopleCount"></p>
                            </div>
                            
                            <div>
                                <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider block mb-2">Kebutuhan Logistik</label>
                                <div class="space-y-3">
                                    <template x-for="(item, index) in sosForm.needs" :key="index">
                                        <div class="flex gap-2">
                                            <input type="text" x-model="item.name" placeholder="Nama barang"
                                                   class="flex-1 bg-white border border-slate-200 rounded-xl px-4 py-3 text-slate-800 text-sm">
                                            <input type="number" x-model="item.qty" placeholder="Jumlah" min="1"
                                                   class="w-24 bg-white border border-slate-200 rounded-xl px-3 py-3 text-slate-800 text-sm text-center">
                                            <button @click="removeNeed(index)" x-show="sosForm.needs.length > 1"
                                                    class="w-10 h-12 rounded-xl bg-rose-100 text-rose-500 hover:bg-rose-200 transition-colors">
                                                ✕
                                            </button>
                                        </div>
                                    </template>
                                    <button @click="addNeed()" class="w-full py-3 rounded-xl border border-dashed border-slate-300 text-slate-500 hover:border-cyan-400 hover:text-cyan-600 transition-colors text-sm">
                                        + Tambah Kebutuhan
                                    </button>
                                </div>
                            </div>
                            
                            <div>
                                <label class="text-xs font-semibold text-slate-500 uppercase tracking-wider block mb-2">Catatan Tambahan (Opsional)</label>
                                <textarea x-model="sosForm.notes" rows="3" placeholder="Deskripsikan kondisi atau kebutuhan khusus..."
                                          class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3.5 text-slate-800 resize-none"></textarea>
                            </div>
                            
                            <div class="bg-slate-50 rounded-2xl p-5 space-y-3 border border-slate-100">
                                <p class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Data Otomatis Tercatat:</p>
                                <div class="grid grid-cols-2 gap-4 text-sm">
                                    <div>
                                        <span class="text-slate-500">Lokasi GPS:</span>
                                        <p class="font-mono text-cyan-600 text-xs mt-1" x-text="gpsCoords || 'Mendeteksi...'"></p>
                                    </div>
                                    <div>
                                        <span class="text-slate-500">Waktu Lapor:</span>
                                        <p class="text-cyan-600" x-text="currentTime"></p>
                                    </div>
                                    <div>
                                        <span class="text-slate-500">Tanggal:</span>
                                        <p class="text-cyan-600 text-xs" x-text="currentDate"></p>
                                    </div>
                                    <div>
                                        <span class="text-slate-500">No. HP:</span>
                                        <p class="text-cyan-600" x-text="userData.phone || '-'"></p>
                                    </div>
                                </div>
                                
                                <button @click="getGPS()" class="w-full mt-2 py-2 bg-cyan-100 text-cyan-700 rounded-lg text-sm hover:bg-cyan-200 transition-colors font-medium">
                                    Perbarui Lokasi GPS
                                </button>
                            </div>
                            
                            <button @click="submitSOS()" 
                                    :disabled="isLoading"
                                    class="w-full btn-danger py-4 rounded-xl font-bold uppercase tracking-wider disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2 shadow-md">
                                <span x-show="isLoading" class="loading-spinner">
                                    <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24">
                                        <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                                        <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z"></path>
                                    </svg>
                                </span>
                                <span x-text="isLoading ? 'Mengirim...' : 'KIRIM LAPORAN SOS'"></span>
                            </button>
                        </div>
                        
                        <!-- Detail Laporan Terakhir -->
                        <div x-show="lastReport" class="glass-card p-6 rounded-2xl">
                            <h3 class="font-bold mb-5 text-slate-800">Detail Laporan Terakhir</h3>
                            <div class="space-y-4 text-sm">
                                <div class="flex justify-between items-center py-2 border-b border-slate-100">
                                    <span class="text-slate-500">Jenis Bencana:</span>
                                    <span class="font-medium text-slate-800 capitalize" x-text="formatDisasterType(lastReport?.disasterType)"></span>
                                </div>
                                <div class="flex justify-between items-center py-2 border-b border-slate-100">
                                    <span class="text-slate-500">Jumlah Orang:</span>
                                    <span class="font-medium text-slate-800" x-text="lastReport?.peopleCount + ' orang'"></span>
                                </div>
                                <div class="flex justify-between items-center py-2 border-b border-slate-100">
                                    <span class="text-slate-500">Waktu Lapor:</span>
                                    <span class="font-medium text-slate-800" x-text="lastReport?.time + ' - ' + lastReport?.date"></span>
                                </div>
                                <div class="flex justify-between items-center py-2 border-b border-slate-100">
                                    <span class="text-slate-500">Lokasi:</span>
                                    <span class="font-medium font-mono text-xs text-cyan-600" x-text="lastReport?.coords"></span>
                                </div>
                                <div x-show="lastReport?.notes">
                                    <span class="text-slate-500 block mb-2">Catatan:</span>
                                    <p class="text-slate-700 bg-slate-50 p-3 rounded-lg text-xs" x-text="lastReport?.notes"></p>
                                </div>
                                <div x-show="lastReport?.needs && lastReport?.needs?.length > 0">
                                    <span class="text-slate-500 block mb-3">Kebutuhan:</span>
                                    <div class="flex flex-wrap gap-2">
                                        <template x-for="need in lastReport?.needs" :key="need.name">
                                            <span class="px-3 py-1.5 bg-amber-100 text-amber-700 rounded-lg text-xs font-medium" x-text="need.name + ' (' + need.qty + ')'"></span>
                                        </template>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- BANTUAN TAB -->
                    <div x-show="activeTab === 'bantuan'" x-transition class="space-y-6 animate__animated animate__fadeIn">
                        <h2 class="text-2xl font-bold text-slate-800">Pusat Bantuan</h2>
                        
                        <!-- Tab Navigation -->
                        <div class="flex gap-2 bg-slate-100 p-1.5 rounded-xl">
                            <button @click="bantuanTab = 'posko'" 
                                    :class="bantuanTab === 'posko' ? 'bg-white text-cyan-700 shadow-sm' : 'text-slate-500 hover:text-slate-800'"
                                    class="flex-1 py-3 rounded-lg text-sm font-medium transition-all">
                                Posko Evakuasi
                            </button>
                            <button @click="bantuanTab = 'logistik'" 
                                    :class="bantuanTab === 'logistik' ? 'bg-white text-amber-700 shadow-sm' : 'text-slate-500 hover:text-slate-800'"
                                    class="flex-1 py-3 rounded-lg text-sm font-medium transition-all">
                                Kebutuhan
                            </button>
                            <button @click="bantuanTab = 'panduan'" 
                                    :class="bantuanTab === 'panduan' ? 'bg-white text-emerald-700 shadow-sm' : 'text-slate-500 hover:text-slate-800'"
                                    class="flex-1 py-3 rounded-lg text-sm font-medium transition-all">
                                Panduan
                            </button>
                        </div>
                        
                        <!-- POSKO SECTION -->
                        <div x-show="bantuanTab === 'posko'" class="space-y-6">
                            <div x-show="assignedPosko" class="glass-card p-6 rounded-2xl border-l-4 border-l-emerald-500 bg-emerald-50/50">
                                <div class="flex flex-col md:flex-row gap-6">
                                    <div class="w-full md:w-1/3">
                                        <div class="w-full h-40 bg-emerald-100 rounded-2xl flex items-center justify-center text-6xl mb-4">
                                            🏕️
                                        </div>
                                        <div class="bg-emerald-100 p-3 rounded-xl text-center">
                                            <p class="text-xs text-emerald-700 font-semibold uppercase tracking-wider">Posko Tujuan</p>
                                        </div>
                                    </div>
                                    
                                    <div class="flex-1 space-y-4">
                                        <div>
                                            <h3 class="text-xl font-bold text-slate-800" x-text="assignedPosko.name"></h3>
                                            <p class="text-slate-500 text-sm mt-1" x-text="assignedPosko.address"></p>
                                        </div>
                                        
                                        <div>
                                            <div class="flex justify-between text-sm mb-2">
                                                <span class="text-slate-500">Kapasitas Terpakai</span>
                                                <span class="font-medium text-slate-800" x-text="assignedPosko.current + '/' + assignedPosko.capacity"></span>
                                            </div>
                                            <div class="w-full h-2.5 bg-slate-200 rounded-full overflow-hidden">
                                                <div class="h-full progress-bar rounded-full transition-all duration-500"
                                                     :style="'width: ' + (assignedPosko.current / assignedPosko.capacity * 100) + '%'"></div>
                                            </div>
                                        </div>
                                        
                                        <div class="grid grid-cols-2 gap-3 text-sm">
                                            <div class="bg-white/50 p-3 rounded-xl border border-slate-100">
                                                <span class="text-slate-500 block text-xs">Penanggung Jawab</span>
                                                <span class="font-medium text-slate-800" x-text="assignedPosko.pic"></span>
                                            </div>
                                            <div class="bg-white/50 p-3 rounded-xl border border-slate-100">
                                                <span class="text-slate-500 block text-xs">Kontak</span>
                                                <span class="font-medium font-mono text-sm text-slate-800" x-text="assignedPosko.phone"></span>
                                            </div>
                                        </div>
                                        
                                        <div class="flex gap-3 pt-2">
                                            <button @click="openMaps()" class="flex-1 btn-primary py-3 rounded-xl font-medium text-sm">
                                                Buka Maps
                                            </button>
                                            <button @click="contactPosko()" class="flex-1 bg-emerald-600 hover:bg-emerald-700 text-white py-3 rounded-xl font-medium text-sm transition-colors shadow-sm">
                                                Hubungi
                                            </button>
                                        </div>
                                    </div>
                                </div>
                            </div>
                            
                            <div x-show="!assignedPosko" class="glass-card p-12 rounded-2xl text-center bg-slate-50">
                                <div class="w-20 h-20 mx-auto mb-4 rounded-full bg-slate-200 flex items-center justify-center text-4xl animate-pulse">
                                    ⏳
                                </div>
                                <h3 class="font-bold text-xl mb-2 text-slate-800">Menunggu Penugasan</h3>
                                <p class="text-slate-500 text-sm">Petugas sedang menentukan posko evakuasi yang sesuai.</p>
                            </div>
                            
                            <!-- Daftar Posko Tersedia -->
                            <div class="glass-card p-6 rounded-2xl">
                                <h3 class="font-bold mb-4 text-slate-800">Posko Tersedia</h3>
                                <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
                                    <template x-for="posko in availablePoskos" :key="posko.id">
                                        <div class="bg-slate-50 p-4 rounded-xl hover:bg-slate-100 transition-colors cursor-pointer border border-slate-100"
                                             @click="selectPosko(posko)">
                                            <div class="flex items-center gap-3">
                                                <div class="w-10 h-10 rounded-lg bg-emerald-100 flex items-center justify-center">🏕️</div>
                                                <div class="flex-1 min-w-0">
                                                    <p class="font-medium text-slate-800 truncate" x-text="posko.name"></p>
                                                    <p class="text-xs text-slate-500 truncate" x-text="posko.address"></p>
                                                </div>
                                            </div>
                                        </div>
                                    </template>
                                </div>
                            </div>
                        </div>
                        
                        <!-- LOGISTIK SECTION -->
                        <div x-show="bantuanTab === 'logistik'" class="space-y-6">
                            <div class="flex items-center justify-between">
                                <h3 class="font-bold text-lg text-slate-800">Daftar Kebutuhan</h3>
                                <span x-show="logisticsNeeds.length > 0" class="text-xs bg-amber-100 text-amber-700 px-3 py-1.5 rounded-full font-medium" x-text="logisticsNeeds.length + ' item'"></span>
                            </div>
                            
                            <div x-show="logisticsNeeds.length === 0" class="glass-card p-12 rounded-2xl text-center bg-slate-50">
                                <div class="w-16 h-16 mx-auto mb-4 rounded-full bg-slate-200 flex items-center justify-center text-3xl">
                                    📦
                                </div>
                                <p class="text-lg mb-2 text-slate-700">Belum ada kebutuhan logistik</p>
                                <p class="text-xs text-slate-500">Kirim laporan SOS untuk menambahkan kebutuhan.</p>
                            </div>
                            
                            <div x-show="logisticsNeeds.length > 0" class="space-y-3">
                                <template x-for="(item, index) in logisticsNeeds" :key="index">
                                    <div class="glass-card p-4 rounded-xl flex items-center gap-4 bg-amber-50/30 border border-amber-100">
                                        <div class="w-12 h-12 rounded-xl bg-amber-100 flex items-center justify-center text-xl">📦</div>
                                        <div class="flex-1">
                                            <p class="font-medium text-slate-800" x-text="item.name"></p>
                                            <p class="text-xs text-slate-500">Jumlah: <span class="text-amber-600 font-medium" x-text="item.qty"></span></p>
                                        </div>
                                    </div>
                                </template>
                            </div>
                        </div>
                        
                        <!-- PANDUAN SECTION -->
                        <div x-show="bantuanTab === 'panduan'" class="space-y-6">
                            <!-- Instruksi Khusus -->
                            <div x-show="officerInstruction" class="glass-card p-6 rounded-2xl border-l-4 border-l-amber-500 bg-amber-50">
                                <div class="flex items-center gap-3 mb-3">
                                    <div class="w-10 h-10 rounded-xl bg-amber-100 flex items-center justify-center">
                                        <span class="text-xl">📢</span>
                                    </div>
                                    <h3 class="font-bold text-amber-700">Instruksi Khusus</h3>
                                </div>
                                <p class="text-slate-700 whitespace-pre-wrap leading-relaxed" x-text="officerInstruction"></p>
                            </div>
                            
                            <!-- Panduan Resmi -->
                            <div x-show="globalPanduanList.length > 0" class="space-y-4">
                                <div class="flex items-center gap-3">
                                    <div class="w-10 h-10 rounded-xl bg-cyan-100 flex items-center justify-center">
                                        <span class="text-xl">📘</span>
                                    </div>
                                    <h3 class="font-bold text-lg text-slate-800">Panduan Resmi</h3>
                                </div>
                                
                                <template x-for="panduan in globalPanduanList" :key="panduan.id">
                                    <div class="glass-card p-5 rounded-xl hover:bg-white/80 transition card-hover">
                                        <div class="flex items-start gap-4">
                                            <div class="w-10 h-10 rounded-xl bg-cyan-100 flex items-center justify-center text-lg shrink-0">
                                                <span x-text="panduan.icon"></span>
                                            </div>
                                            <div class="flex-1">
                                                <h4 class="font-bold mb-1 text-slate-800" x-text="panduan.title"></h4>
                                                <p class="text-sm text-slate-600 whitespace-pre-wrap leading-relaxed" x-text="panduan.content"></p>
                                                <p class="text-[10px] text-slate-400 mt-2" x-text="panduan.createdAt"></p>
                                            </div>
                                        </div>
                                    </div>
                                </template>
                            </div>
                            
                            <div x-show="globalPanduanList.length === 0 && !officerInstruction" class="glass-card p-12 rounded-2xl text-center bg-slate-50">
                                <div class="w-16 h-16 mx-auto mb-4 rounded-full bg-slate-200 flex items-center justify-center text-3xl animate-pulse">
                                    📡
                                </div>
                                <h3 class="font-bold text-xl mb-2 text-slate-800">Menunggu Panduan</h3>
                                <p class="text-slate-500 text-sm">Panduan akan muncul di sini secara real-time.</p>
                            </div>
                            
                            <!-- Panduan Umum -->
                            <div class="pt-6 border-t border-slate-200">
                                <h3 class="font-bold text-lg mb-4 text-slate-500">Panduan Umum</h3>
                                <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                                    <div class="glass-card p-5 rounded-xl card-hover bg-blue-50/50">
                                        <div class="flex items-center gap-2 mb-3">
                                            <span class="text-blue-500">🔵</span>
                                            <h4 class="font-bold text-sm text-slate-800">Sebelum Bencana</h4>
                                        </div>
                                        <ul class="text-xs text-slate-600 space-y-1">
                                            <li>• Siapkan tas darurat</li>
                                            <li>• Pastikan HP terisi</li>
                                            <li>• Hafal jalur evakuasi</li>
                                        </ul>
                                    </div>
                                    
                                    <div class="glass-card p-5 rounded-xl card-hover bg-rose-50/50">
                                        <div class="flex items-center gap-2 mb-3">
                                            <span class="text-rose-500">🔴</span>
                                            <h4 class="font-bold text-sm text-slate-800">Saat Bencana</h4>
                                        </div>
                                        <ul class="text-xs text-slate-600 space-y-1">
                                            <li>• Tetap tenang</li>
                                            <li>• Lindungi diri</li>
                                            <li>• Gunakan fitur SOS</li>
                                        </ul>
                                    </div>
                                    
                                    <div class="glass-card p-5 rounded-xl card-hover bg-emerald-50/50">
                                        <div class="flex items-center gap-2 mb-3">
                                            <span class="text-emerald-500">🟢</span>
                                            <h4 class="font-bold text-sm text-slate-800">Setelah Bencana</h4>
                                        </div>
                                        <ul class="text-xs text-slate-600 space-y-1">
                                            <li>• Cek kondisi diri</li>
                                            <li>• Ikuti arahan petugas</li>
                                            <li>• Kabari keluarga</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- PROFIL TAB -->
                    <div x-show="activeTab === 'profil'" x-transition class="space-y-6 animate__animated animate__fadeIn">
                        <h2 class="text-2xl font-bold text-slate-800">Profil Saya</h2>
                        
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                            <div class="glass-card p-8 rounded-3xl text-center">
                                <div class="w-28 h-28 mx-auto mb-5 rounded-full bg-gradient-to-br from-cyan-500 to-teal-500 flex items-center justify-center text-5xl font-bold text-white glow-accent">
                                    <span x-text="userData.name ? userData.name.charAt(0).toUpperCase() : 'U'"></span>
                                </div>
                                <h3 class="font-bold text-xl text-slate-800" x-text="userData.name"></h3>
                                <p class="text-sm text-slate-500 mt-1" x-text="userData.phone || 'Belum ada nomor HP'"></p>
                                
                                <button @click="editMode = true" class="mt-6 w-full bg-slate-100 hover:bg-slate-200 text-slate-700 py-3 rounded-xl text-sm font-medium transition-colors">
                                    Edit Profil
                                </button>
                            </div>
                            
                            <div class="md:col-span-2 glass-card p-8 rounded-3xl space-y-5">
                                <h3 class="font-bold mb-2 text-lg text-slate-800">Data Diri</h3>
                                
                                <div>
                                    <label class="text-xs text-slate-500 uppercase tracking-wider block mb-2">Nama Lengkap</label>
                                    <input type="text" x-model="userData.name" :disabled="!editMode"
                                           class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3.5 text-slate-800 disabled:opacity-50 disabled:cursor-not-allowed">
                                </div>
                                
                                <div>
                                    <label class="text-xs text-slate-500 uppercase tracking-wider block mb-2">Nomor HP (WhatsApp)</label>
                                    <input type="tel" x-model="userData.phone" :disabled="!editMode"
                                           class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3.5 text-slate-800 disabled:opacity-50 disabled:cursor-not-allowed">
                                </div>
                                
                                <div>
                                    <label class="text-xs text-slate-500 uppercase tracking-wider block mb-2">Alamat</label>
                                    <textarea x-model="userData.address" :disabled="!editMode" rows="2"
                                              class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3.5 text-slate-800 disabled:opacity-50 disabled:cursor-not-allowed resize-none"></textarea>
                                </div>
                                
                                <div>
                                    <label class="text-xs text-slate-500 uppercase tracking-wider block mb-2">Nomor Keluarga (WhatsApp)</label>
                                    <input type="tel" x-model="userData.familyPhone" :disabled="!editMode" placeholder="08xxxxxxxxxx"
                                           class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3.5 text-slate-800 disabled:opacity-50 disabled:cursor-not-allowed">
                                </div>
                                
                                <div x-show="editMode" class="flex gap-4 pt-2">
                                    <button @click="saveProfile()" class="flex-1 bg-emerald-600 hover:bg-emerald-700 text-white py-3.5 rounded-xl font-medium transition-colors shadow-sm">
                                        Simpan Perubahan
                                    </button>
                                    <button @click="cancelEdit()" class="px-8 bg-slate-200 hover:bg-slate-300 text-slate-700 py-3.5 rounded-xl font-medium transition-colors">
                                        Batal
                                    </button>
                                </div>
                            </div>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <button @click="sendSafeMessage()" class="glass-card p-6 rounded-2xl flex items-center gap-4 hover:border-emerald-300 transition-all card-hover bg-emerald-50/50">
                                <div class="w-14 h-14 rounded-xl bg-emerald-100 flex items-center justify-center">
                                    <span class="text-2xl">✓</span>
                                </div>
                                <div class="text-left">
                                    <h3 class="font-bold text-emerald-700">Kabari Keluarga</h3>
                                    <p class="text-xs text-slate-500">Kirim pesan bahwa Anda dalam keadaan aman</p>
                                </div>
                            </button>
                            
                            <button @click="contactOfficer()" class="glass-card p-6 rounded-2xl flex items-center gap-4 hover:border-cyan-300 transition-all card-hover bg-cyan-50/50">
                                <div class="w-14 h-14 rounded-xl bg-cyan-100 flex items-center justify-center">
                                    <span class="text-2xl">💬</span>
                                </div>
                                <div class="text-left">
                                    <h3 class="font-bold text-cyan-700">Hubungi Petugas</h3>
                                    <p class="text-xs text-slate-500">Komunikasi langsung via WhatsApp</p>
                                </div>
                            </button>
                        </div>
                        
                        <button @click="logout()" class="w-full bg-rose-50 hover:bg-rose-100 text-rose-600 py-4 rounded-xl font-medium transition-colors border border-rose-200">
                            Keluar dari Akun
                        </button>
                    </div>
                    
                </div>
            </main>
            
            <!-- MOBILE BOTTOM NAV -->
            <nav class="lg:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-xl border-t border-slate-200 safe-area-bottom shadow-top">
                <div class="flex justify-around items-center py-2 px-2">
                    <button @click="activeTab = 'beranda'" :class="activeTab === 'beranda' ? 'text-cyan-600' : 'text-slate-400'" class="flex flex-col items-center gap-1 p-2 min-w-[60px]">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"/></svg>
                        <span class="text-[10px] font-medium">Beranda</span>
                    </button>
                    
                    <button @click="activeTab = 'sos'" :class="activeTab === 'sos' ? 'text-rose-600' : 'text-slate-400'" class="flex flex-col items-center gap-1 p-2 min-w-[60px] relative">
                        <div class="w-12 h-12 -mt-6 rounded-full bg-rose-500 flex items-center justify-center text-lg font-bold border-4 border-white shadow-lg"
                             :class="appMode === 'DARURAT' ? 'sos-pulse' : ''">
                            <span class="text-white">SOS</span>
                        </div>
                        <span class="text-[10px] font-medium -mt-1">Darurat</span>
                    </button>
                    
                    <button @click="activeTab = 'bantuan'" :class="activeTab === 'bantuan' ? 'text-amber-600' : 'text-slate-400'" class="flex flex-col items-center gap-1 p-2 min-w-[60px]">
                        <span class="text-xl">📦</span>
                        <span class="text-[10px] font-medium">Bantuan</span>
                    </button>
                    
                    <button @click="activeTab = 'profil'" :class="activeTab === 'profil' ? 'text-cyan-600' : 'text-slate-400'" class="flex flex-col items-center gap-1 p-2 min-w-[60px]">
                        <span class="text-xl">👤</span>
                        <span class="text-[10px] font-medium">Profil</span>
                    </button>
                </div>
            </nav>
        </div>
    </template>

    <script>
        // JavaScript tetap sama persis, tidak ada perubahan logika.
        // Hanya CSS dan kelas Tailwind yang diubah untuk penyesuaian warna.
        function siagaApp() {
            return {
                isLogged: false,
                registerMode: false,
                editMode: false,
                isLoading: false,
                isSyncing: false,
                isSimulating: false,
                
                loginForm: { name: '', password: '' },
                registerForm: { name: '', password: '', confirmPassword: '', phone: '', address: '' },
                userData: { id: null, name: '', password: '', phone: '', address: '', familyPhone: '' },
                
                loginErrors: {},
                registerErrors: {},
                sosErrors: {},
                
                activeTab: 'beranda',
                bantuanTab: 'posko',
                appMode: 'SIAGA',
                
                toasts: [],
                sirenPlaying: false,
                
                sosForm: {
                    reporterName: '',
                    disasterType: '',
                    peopleCount: '',
                    needs: [{ name: '', qty: '' }],
                    notes: ''
                },
                
                sosWorkflow: ['SOS Terkirim', 'Diverifikasi', 'Diproses', 'Tim Dikirim', 'Dalam Evakuasi', 'Selesai'],
                currentWorkflowIndex: 0,
                lastUpdate: '-',
                officerInfo: { name: '', note: '' },
                lastReport: null,
                
                logisticsNeeds: [],
                globalPanduanList: [],
                
                assignedPosko: null,
                availablePoskos: [],
                officerInstruction: '',
                
                gpsCoords: '',
                currentTime: '',
                currentDate: '',
                
                originalUserData: null,
                
                syncInterval: null,
                
                init() {
                    this.updateTime();
                    setInterval(() => this.updateTime(), 1000);
                    this.initializeDefaultData();
                    this.loadSession();
                    
                    if (this.isLogged) {
                        this.getGPS();
                        this.loadAllData();
                        this.startSync();
                    }
                },
                
                initializeDefaultData() {
                    if (!localStorage.getItem('siaga_poskos')) {
                        const defaultPoskos = [
                            { id: 1, name: 'Posko Evakuasi Kelurahan A', address: 'Jl. Merdeka No. 10, Kelurahan A, Jakarta Selatan', capacity: 500, current: 120, pic: 'Budi Santoso', phone: '08111222333' },
                            { id: 2, name: 'Posko Evakuasi Kelurahan B', address: 'Jl. Sudirman No. 45, Kelurahan B, Jakarta Pusat', capacity: 300, current: 85, pic: 'Siti Rahayu', phone: '08122333444' },
                            { id: 3, name: 'Posko Evakuasi Kelurahan C', address: 'Jl. Gatot Subroto No. 88, Kelurahan C, Jakarta Timur', capacity: 400, current: 200, pic: 'Ahmad Hidayat', phone: '08133444555' }
                        ];
                        localStorage.setItem('siaga_poskos', JSON.stringify(defaultPoskos));
                    }
                    
                    if (!localStorage.getItem('siaga_panduan_list')) {
                        const defaultPanduan = [ { id: 1, icon: '📢', title: 'Perhatian: Potensi Banjir', content: 'Warga di sekitar daerah aliran sungai diminta untuk waspada potensi banjir.\n\nSegera evakuasi jika air mulai naik ke permukiman.', createdAt: new Date().toLocaleString('id-ID') } ];
                        localStorage.setItem('siaga_panduan_list', JSON.stringify(defaultPanduan));
                    }
                    
                    if (!localStorage.getItem('siaga_officer_phone')) { localStorage.setItem('siaga_officer_phone', '6281234567890'); }
                    
                    this.loadAvailablePoskos();
                },
                
                loadAvailablePoskos() {
                    try { this.availablePoskos = JSON.parse(localStorage.getItem('siaga_poskos') || '[]'); } catch(e) { this.availablePoskos = []; }
                },
                
                updateTime() {
                    const now = new Date();
                    this.currentTime = now.toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' });
                    this.currentDate = now.toLocaleDateString('id-ID', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' });
                },
                
                getUserKey(key) { return this.userData && this.userData.id ? `${key}_${this.userData.id}` : key; },

                resetAppState() {
                    this.logisticsNeeds = [];
                    this.appMode = 'SIAGA';
                    this.currentWorkflowIndex = 0;
                    this.lastReport = null;
                    this.assignedPosko = null;
                    this.officerInstruction = '';
                    this.globalPanduanList = [];
                    this.lastUpdate = '-';
                    this.officerInfo = { name: '', note: '' };
                    this.stopSiren();
                },
                
                loadSession() {
                    const session = localStorage.getItem('siaga_current_user');
                    if (session) {
                        try {
                            const sessionData = JSON.parse(session);
                            const users = this.getUsers();
                            let exists = users.find(u => u.id === sessionData.id);
                            if (!exists) { exists = users.find(u => u.name === sessionData.name); }
                            if (exists) {
                                this.userData = { ...exists };
                                this.originalUserData = { ...exists };
                                this.isLogged = true;
                                this.resetAppState();
                                this.sosForm.reporterName = this.userData.name;
                                this.getGPS();
                                this.loadAllData();
                                this.startSync();
                                this.loadAvailablePoskos();
                            }
                        } catch(e) { console.error('Error loading session:', e); }
                    }
                },
                
                getUsers() { try { const data = localStorage.getItem('siaga_users'); if (!data) return []; const users = JSON.parse(data); return Array.isArray(users) ? users : []; } catch(e) { return []; } },
                saveUsers(users) { localStorage.setItem('siaga_users', JSON.stringify(users)); },
                resetErrors() { this.loginErrors = {}; this.registerErrors = {}; this.sosErrors = {}; },
                
                validateLoginForm() {
                    this.loginErrors = {}; let isValid = true;
                    if (!this.loginForm.name.trim()) { this.loginErrors.name = 'Nama harus diisi'; isValid = false; }
                    if (!this.loginForm.password.trim()) { this.loginErrors.password = 'Password harus diisi'; isValid = false; }
                    return isValid;
                },
                
                validateRegisterForm() {
                    this.registerErrors = {}; let isValid = true;
                    if (!this.registerForm.name.trim()) { this.registerErrors.name = 'Nama harus diisi'; isValid = false; } else if (this.registerForm.name.length < 3) { this.registerErrors.name = 'Nama minimal 3 karakter'; isValid = false; }
                    if (!this.registerForm.password.trim()) { this.registerErrors.password = 'Password harus diisi'; isValid = false; } else if (this.registerForm.password.length < 6) { this.registerErrors.password = 'Password minimal 6 karakter'; isValid = false; }
                    if (this.registerForm.password !== this.registerForm.confirmPassword) { this.registerErrors.confirmPassword = 'Password tidak cocok'; isValid = false; }
                    if (this.registerForm.phone && !/^08\d{8,12}$/.test(this.registerForm.phone)) { this.registerErrors.phone = 'Format nomor HP tidak valid'; isValid = false; }
                    return isValid;
                },
                
                validateSOSForm() {
                    this.sosErrors = {}; let isValid = true;
                    if (!this.sosForm.disasterType) { this.sosErrors.disasterType = 'Pilih jenis bencana'; isValid = false; }
                    if (!this.sosForm.peopleCount || parseInt(this.sosForm.peopleCount) < 1) { this.sosErrors.peopleCount = 'Masukkan jumlah orang yang valid'; isValid = false; }
                    return isValid;
                },
                
                async performLogin() {
                    if (!this.validateLoginForm()) return; this.isLoading = true; await this.delay(500);
                    const users = this.getUsers(); const inputName = this.loginForm.name.trim(); const inputPassword = this.loginForm.password;
                    const found = users.find(u => { const nameMatch = u.name.trim().toLowerCase() === inputName.toLowerCase(); const passwordMatch = u.password === inputPassword; return nameMatch && passwordMatch; });
                    if (found) {
                        this.userData = { ...found }; this.originalUserData = { ...found }; localStorage.setItem('siaga_current_user', JSON.stringify(this.userData)); this.isLogged = true; this.sosForm.reporterName = this.userData.name;
                        this.resetAppState(); this.getGPS(); this.loadAllData(); this.startSync(); this.loadAvailablePoskos(); this.showToast('Login berhasil', 'success');
                    } else { const nameExists = users.find(u => u.name.trim().toLowerCase() === inputName.toLowerCase()); if (nameExists) { this.showToast('Password salah untuk user tersebut', 'error'); } else { this.showToast('Nama tidak terdaftar', 'error'); } }
                    this.isLoading = false;
                },
                
                async performRegister() {
                    if (!this.validateRegisterForm()) return; this.isLoading = true; await this.delay(500);
                    const users = this.getUsers(); const nameExists = users.find(u => u.name.trim().toLowerCase() === this.registerForm.name.trim().toLowerCase());
                    if (nameExists) { this.showToast('Nama sudah terdaftar', 'error'); this.isLoading = false; return; }
                    const newUser = { id: Date.now(), name: this.registerForm.name.trim(), password: this.registerForm.password, phone: this.registerForm.phone || '', address: this.registerForm.address || '', familyPhone: '', createdAt: new Date().toISOString() };
                    users.push(newUser); this.saveUsers(users); this.userData = { ...newUser }; this.originalUserData = { ...newUser }; localStorage.setItem('siaga_current_user', JSON.stringify(this.userData));
                    this.isLogged = true; this.registerMode = false; this.sosForm.reporterName = this.userData.name; this.resetAppState(); this.getGPS(); this.startSync(); this.loadAvailablePoskos(); this.showToast('Pendaftaran berhasil', 'success'); this.isLoading = false;
                },
                
                logout() { if (confirm('Yakin ingin keluar? Semua data Anda akan tetap tersimpan.')) { this.stopSiren(); if (this.syncInterval) { clearInterval(this.syncInterval); } localStorage.removeItem('siaga_current_user'); this.isLogged = false; this.loginForm = { name: '', password: '' }; this.editMode = false; this.showToast('Berhasil keluar. Data tersimpan.', 'success'); } },
                cancelEdit() { this.editMode = false; if (this.originalUserData) { this.userData = { ...this.originalUserData }; } },
                saveProfile() { const users = this.getUsers(); const idx = users.findIndex(u => u.id === this.userData.id); if (idx !== -1) { users[idx] = { ...this.userData }; this.saveUsers(users); } localStorage.setItem('siaga_current_user', JSON.stringify(this.userData)); this.originalUserData = { ...this.userData }; this.editMode = false; this.showToast('Profil tersimpan', 'success'); },
                delay(ms) { return new Promise(resolve => setTimeout(resolve, ms)); },
                
                playSiren() { try { const audio = document.getElementById('sirenSound'); if (audio && !this.sirenPlaying) { audio.volume = 0.5; audio.play().catch(e => console.log('Audio play failed:', e)); this.sirenPlaying = true; } } catch(e) { console.log('Siren error:', e); } },
                stopSiren() { try { const audio = document.getElementById('sirenSound'); if (audio) { audio.pause(); audio.currentTime = 0; } this.sirenPlaying = false; } catch(e) { console.log('Stop siren error:', e); } },
                checkSirenStatus() { const mode = localStorage.getItem(this.getUserKey('siaga_appMode')); const idx = parseInt(localStorage.getItem(this.getUserKey('siaga_workflow_idx')) || '0'); if (mode === 'DARURAT' && idx === 0) { this.playSiren(); } else { this.stopSiren(); } },
                
                loadAllData() {
                    const needs = localStorage.getItem(this.getUserKey('siaga_victim_needs')); if (needs) { try { this.logisticsNeeds = JSON.parse(needs); } catch(e) { this.logisticsNeeds = []; } }
                    const report = localStorage.getItem(this.getUserKey('siaga_sos_report')); if (report) { try { this.lastReport = JSON.parse(report); } catch(e) { this.lastReport = null; } }
                    const panduanList = localStorage.getItem('siaga_panduan_list'); if (panduanList) { try { this.globalPanduanList = JSON.parse(panduanList); } catch(e) { this.globalPanduanList = []; } }
                },
                saveAllData() { localStorage.setItem(this.getUserKey('siaga_victim_needs'), JSON.stringify(this.logisticsNeeds)); },
                
                getGPS() { if (navigator.geolocation) { navigator.geolocation.getCurrentPosition( (pos) => { this.gpsCoords = `${pos.coords.latitude.toFixed(6)}, ${pos.coords.longitude.toFixed(6)}`; localStorage.setItem(this.getUserKey('siaga_victim_coords'), this.gpsCoords); }, (err) => { console.log('GPS Error:', err); this.gpsCoords = 'GPS tidak tersedia'; }, { enableHighAccuracy: true, timeout: 10000, maximumAge: 30000 } ); } else { this.gpsCoords = 'GPS tidak didukung'; } },
                
                addNeed() { this.sosForm.needs.push({ name: '', qty: '' }); },
                removeNeed(index) { if (this.sosForm.needs.length > 1) { this.sosForm.needs.splice(index, 1); } },
                formatDisasterType(type) { const types = { 'banjir': 'Banjir', 'gempa': 'Gempa Bumi', 'longsor': 'Tanah Longsor', 'kebakaran': 'Kebakaran', 'puting_beliung': 'Puting Beliung', 'lainnya': 'Lainnya' }; return types[type] || type; },
                
                async submitSOS() {
                    if (!this.validateSOSForm()) return; this.isLoading = true; await this.delay(500); const validNeeds = this.sosForm.needs.filter(n => n.name && n.qty);
                    const report = { id: Date.now(), reporterName: this.userData.name, reporterPhone: this.userData.phone, disasterType: this.sosForm.disasterType, peopleCount: this.sosForm.peopleCount, needs: validNeeds, notes: this.sosForm.notes, coords: this.gpsCoords, time: this.currentTime, date: this.currentDate, timestamp: Date.now(), status: 'pending', userId: this.userData.id };
                    localStorage.setItem(this.getUserKey('siaga_sos_report'), JSON.stringify(report)); this.appMode = 'DARURAT'; localStorage.setItem(this.getUserKey('siaga_appMode'), 'DARURAT'); localStorage.setItem(this.getUserKey('siaga_workflow_idx'), '0');
                    this.logisticsNeeds = validNeeds.map(n => ({ name: n.name, qty: n.qty })); localStorage.setItem(this.getUserKey('siaga_victim_needs'), JSON.stringify(this.logisticsNeeds)); this.lastReport = report; this.currentWorkflowIndex = 0; this.lastUpdate = this.currentTime; localStorage.setItem(this.getUserKey('siaga_last_update'), this.currentTime);
                    this.playSiren(); this.showToast('Laporan SOS terkirim!', 'success'); this.sosForm = { reporterName: this.userData.name, disasterType: '', peopleCount: '', needs: [{ name: '', qty: '' }], notes: '' }; this.activeTab = 'beranda'; this.saveAllData(); this.isLoading = false;
                },
                
                cancelSOS() { if (confirm('Batalkan laporan SOS?')) { this.stopSiren(); this.appMode = 'SIAGA'; localStorage.setItem(this.getUserKey('siaga_appMode'), 'SIAGA'); localStorage.removeItem(this.getUserKey('siaga_sos_report')); localStorage.setItem(this.getUserKey('siaga_workflow_idx'), '0'); this.currentWorkflowIndex = 0; this.officerInfo = { name: '', note: '' }; this.logisticsNeeds = []; localStorage.removeItem(this.getUserKey('siaga_victim_needs')); this.lastReport = null; this.assignedPosko = null; localStorage.removeItem(this.getUserKey('siaga_assigned_posko_id')); this.officerInstruction = ''; localStorage.removeItem(this.getUserKey('siaga_safety_instruction')); this.showToast('SOS dibatalkan', 'info'); this.activeTab = 'beranda'; this.saveAllData(); } },
                
                startSync() { this.syncInterval = setInterval(() => this.syncWithOfficer(), 2000); },
                
                syncWithOfficer() {
                    const mode = localStorage.getItem(this.getUserKey('siaga_appMode')); if (mode) this.appMode = mode; const idx = localStorage.getItem(this.getUserKey('siaga_workflow_idx'));
                    if (idx !== null) { const newIdx = parseInt(idx); if (this.currentWorkflowIndex === 0 && newIdx >= 1) { this.stopSiren(); } this.currentWorkflowIndex = newIdx; }
                    const officer = localStorage.getItem(this.getUserKey('siaga_officer_info')); if (officer) { try { this.officerInfo = JSON.parse(officer); } catch(e) {} }
                    const poskoId = localStorage.getItem(this.getUserKey('siaga_assigned_posko_id')); const poskos = localStorage.getItem('siaga_poskos');
                    if (poskoId && poskos) { try { const poskoList = JSON.parse(poskos); this.assignedPosko = poskoList.find(p => p.id == poskoId); } catch(e) { this.assignedPosko = null; } } else { this.assignedPosko = null; }
                    const instruction = localStorage.getItem(this.getUserKey('siaga_safety_instruction')); if (instruction) this.officerInstruction = instruction;
                    const panduanList = localStorage.getItem('siaga_panduan_list'); if (panduanList) { try { this.globalPanduanList = JSON.parse(panduanList); } catch(e) { this.globalPanduanList = []; } }
                    const update = localStorage.getItem(this.getUserKey('siaga_last_update')); if (update) this.lastUpdate = update; this.checkSirenStatus();
                },
                
                refreshData() { this.isSyncing = true; this.loadAllData(); this.syncWithOfficer(); this.loadAvailablePoskos(); this.getGPS(); setTimeout(() => { this.isSyncing = false; this.showToast('Data diperbarui', 'success'); }, 500); },
                formatPhone(phone) { if (!phone) return ''; let p = phone.replace(/\D/g, ''); if (p.startsWith('0')) p = '62' + p.substring(1); return p; },
                
                contactOfficer() { const officerPhone = localStorage.getItem('siaga_officer_phone') || '6281234567890'; const msg = encodeURIComponent(`Halo Petugas SIAGATEPAT, saya ${this.userData.name} butuh bantuan.\n\nLokasi: ${this.gpsCoords}\nStatus: ${this.appMode}\nWaktu: ${this.currentTime}`); window.open(`https://wa.me/${officerPhone}?text=${msg}`, '_blank'); this.showToast('Membuka WhatsApp...', 'success'); },
                sendSafeMessage() { if (!this.userData.familyPhone) { this.showToast('Isi nomor keluarga di profil dulu', 'error'); this.activeTab = 'profil'; this.editMode = true; return; } const phone = this.formatPhone(this.userData.familyPhone); const msg = encodeURIComponent(`Halo, saya ${this.userData.name}.\n\nSaya ingin memberitahu bahwa saya dalam keadaan AMAN.\n\nLokasi saat ini: ${this.gpsCoords}\nWaktu: ${this.currentTime}\n\nMohon tidak khawatir.\n\n- Dikirim dari SIAGATEPAT`); window.open(`https://wa.me/${phone}?text=${msg}`, '_blank'); this.showToast('Membuka WhatsApp...', 'success'); },
                openMaps() { if (this.assignedPosko) { const query = encodeURIComponent(this.assignedPosko.address); window.open(`https://www.google.com/maps/search/?api=1&query=${query}`, '_blank'); this.showToast('Membuka Google Maps...', 'success'); } else { this.showToast('Tidak ada posko yang ditugaskan', 'error'); } },
                contactPosko() { if (!this.assignedPosko) { this.showToast('Tidak ada posko yang ditugaskan', 'error'); return; } if (!this.assignedPosko.phone) { this.showToast('Nomor telepon posko tidak tersedia', 'error'); return; } const phone = this.formatPhone(this.assignedPosko.phone); const msg = encodeURIComponent(`Halo, saya ${this.userData.name} dari SIAGATEPAT.\n\nSaya ingin konfirmasi keberadaan posko evakuasi.\n\nTerima kasih.`); window.open(`https://wa.me/${phone}?text=${msg}`, '_blank'); this.showToast('Membuka WhatsApp...', 'success'); },
                selectPosko(posko) { this.assignedPosko = posko; localStorage.setItem(this.getUserKey('siaga_assigned_posko_id'), posko.id); this.showToast(`Posko ${posko.name} dipilih`, 'success'); },
                
                async simulateOfficerResponse() {
                    if (this.appMode !== 'DARURAT') { this.showToast('Tidak ada SOS aktif', 'error'); return; } this.isSimulating = true;
                    await this.delay(1000); this.currentWorkflowIndex = 1; localStorage.setItem(this.getUserKey('siaga_workflow_idx'), '1'); this.lastUpdate = this.currentTime; localStorage.setItem(this.getUserKey('siaga_last_update'), this.currentTime); this.stopSiren();
                    await this.delay(1500); this.currentWorkflowIndex = 2; localStorage.setItem(this.getUserKey('siaga_workflow_idx'), '2'); this.lastUpdate = this.currentTime; localStorage.setItem(this.getUserKey('siaga_last_update'), this.currentTime); this.officerInfo = { name: 'Budi Santoso', note: 'Tim Evakuasi Daerah Selatan' }; localStorage.setItem(this.getUserKey('siaga_officer_info'), JSON.stringify(this.officerInfo));
                    await this.delay(1500); this.currentWorkflowIndex = 3; localStorage.setItem(this.getUserKey('siaga_workflow_idx'), '3'); this.lastUpdate = this.currentTime; localStorage.setItem(this.getUserKey('siaga_last_update'), this.currentTime);
                    await this.delay(1500); this.currentWorkflowIndex = 4; localStorage.setItem(this.getUserKey('siaga_workflow_idx'), '4'); this.lastUpdate = this.currentTime; localStorage.setItem(this.getUserKey('siaga_last_update'), this.currentTime); this.assignRandomPosko();
                    this.officerInstruction = 'Tim evakuasi akan tiba dalam 15 menit.\n\nTetap di lokasi aman. Jika memungkinkan, berikan tanda visual untuk memudahkan tim menemukan Anda.'; localStorage.setItem(this.getUserKey('siaga_safety_instruction'), this.officerInstruction);
                    this.showToast('Simulasi selesai - Tim dalam perjalanan', 'success'); this.isSimulating = false;
                },
                
                assignRandomPosko() { if (this.availablePoskos.length > 0) { const randomPosko = this.availablePoskos[Math.floor(Math.random() * this.availablePoskos.length)]; this.assignedPosko = randomPosko; localStorage.setItem(this.getUserKey('siaga_assigned_posko_id'), randomPosko.id); this.showToast(`Posko ${randomPosko.name} ditugaskan`, 'success'); } },
                sendRandomPanduan() { const panduanList = [ { icon: '📢', title: 'Peringatan Dini', content: 'Warga di sekitar daerah aliran sungai diminta untuk waspada potensi banjir.\n\nSegera evakuasi jika air mulai naik.' }, { icon: '🌧️', title: 'Cuaca Ekstrem', content: 'Prediksi hujan lebat dalam 24 jam ke depan.\n\nHindari bepergian ke daerah rawan longsor.' }, { icon: '🏥', title: 'Layanan Kesehatan', content: 'Pos kesehatan telah didirikan di setiap posko evakuasi.\n\nSegera hubungi petugas jika membutuhkan bantuan medis.' } ]; const randomPanduan = panduanList[Math.floor(Math.random() * panduanList.length)]; const newPanduan = { ...randomPanduan, id: Date.now(), createdAt: this.currentTime + ' - ' + this.currentDate }; this.globalPanduanList.unshift(newPanduan); localStorage.setItem('siaga_panduan_list', JSON.stringify(this.globalPanduanList)); this.showToast('Panduan baru diterima', 'success'); },
                
                showToast(msg, type = 'info') { const id = Date.now(); this.toasts.push({ id, msg, type, show: true }); setTimeout(() => { const idx = this.toasts.findIndex(t => t.id === id); if (idx !== -1) this.toasts.splice(idx, 1); }, 3500); }
            };
        }
    </script>
</body>
</html>