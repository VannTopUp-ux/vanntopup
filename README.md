```html
<!DOCTYPE html>
<html lang="km" class="dark scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VANN TOP-UP | លក់ Diamond Game រហ័សទាន់ចិត្ត 24/7</title>
    
    <!-- Google Fonts: Kantumruy Pro (Khmer) & Outfit / Inter (English) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Kantumruy+Pro:wght@400;500;600;700&family=Outfit:wght@600;700;800;900&display=swap" rel="stylesheet">
    
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Kantumruy Pro"', '"Inter"', 'sans-serif'],
                        display: ['"Outfit"', '"Kantumruy Pro"', 'sans-serif'],
                    },
                    colors: {
                        darkBg: '#090b10',
                        darkCard: '#121622',
                        darkCardHover: '#191f30',
                        accentRed: '#ef233c',
                        accentGold: '#f59e0b',
                        accentCyan: '#06b6d4',
                        khqrRed: '#e1232e'
                    },
                    animation: {
                        'pulse-slow': 'pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                        'float': 'float 4s ease-in-out infinite',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0)' },
                            '50%': { transform: 'translateY(-6px)' },
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-darkBg text-slate-100 font-sans antialiased selection:bg-accentRed selection:text-white min-h-screen flex flex-col">

    <!-- Toast Notification Container (Replaces alert()) -->
    <div id="toast-container" class="fixed top-20 right-4 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-40 bg-darkBg/90 backdrop-blur-md border-b border-slate-800/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 sm:h-20">
                <!-- Logo -->
                <a href="#" class="flex items-center gap-3 group">
                    <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-gradient-to-br from-accentRed via-rose-600 to-amber-500 p-0.5 shadow-lg shadow-accentRed/20 group-hover:scale-105 transition-transform">
                        <div class="w-full h-full bg-darkCard rounded-[10px] flex items-center justify-center">
                            <i class="fa-solid fa-gem text-xl bg-gradient-to-tr from-accentCyan to-amber-400 bg-clip-text text-transparent"></i>
                        </div>
                    </div>
                    <div>
                        <span class="font-display font-black text-xl sm:text-2xl tracking-wider text-white">VANN <span class="text-accentRed">TOP-UP</span></span>
                        <p class="text-[10px] sm:text-xs text-slate-400 -mt-1 font-medium">Cambodia Official Game Store</p>
                    </div>
                </a>

                <!-- Desktop Navigation -->
                <nav class="hidden md:flex items-center gap-8">
                    <a href="#games-section" class="text-sm font-medium text-white hover:text-accentCyan transition-colors flex items-center gap-2">
                        <i class="fa-solid fa-gamepad text-accentRed"></i>
                        <span data-i18n="nav_home">ទំព័រដើម (Home)</span>
                    </a>
                    <button onclick="openTrackModal()" class="text-sm font-medium text-slate-300 hover:text-accentCyan transition-colors flex items-center gap-2">
                        <i class="fa-solid fa-receipt text-accentGold"></i>
                        <span data-i18n="nav_track">ពិនិត្យការបញ្ជាទិញ (Track Order)</span>
                    </button>
                    <a href="#footer-support" class="text-sm font-medium text-slate-300 hover:text-accentCyan transition-colors flex items-center gap-2">
                        <i class="fa-solid fa-headset text-accentCyan"></i>
                        <span data-i18n="nav_support">ជំនួយអតិថិជន (Support)</span>
                    </a>
                </nav>

                <!-- Controls: Currency & Language Toggle -->
                <div class="flex items-center gap-2 sm:gap-3">
                    <!-- Currency Toggle -->
                    <button id="currency-toggle" onclick="toggleCurrency()" class="flex items-center gap-1.5 bg-darkCard hover:bg-darkCardHover border border-slate-700/80 px-3 py-2 rounded-xl text-xs sm:text-sm font-bold text-amber-400 transition-all shadow-sm">
                        <i class="fa-solid fa-coins"></i>
                        <span id="currency-label">USD ($)</span>
                    </button>

                    <!-- Language Toggle -->
                    <button id="lang-toggle" onclick="toggleLanguage()" class="flex items-center gap-1.5 bg-darkCard hover:bg-darkCardHover border border-slate-700/80 px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold text-slate-200 transition-all">
                        <i class="fa-solid fa-globe text-accentCyan"></i>
                        <span id="lang-label">ខ្មែរ / EN</span>
                    </button>

                    <!-- Mobile Order History Button -->
                    <button onclick="openTrackModal()" class="md:hidden bg-darkCard hover:bg-darkCardHover border border-slate-700/80 p-2.5 rounded-xl text-amber-400 relative" aria-label="Order History">
                        <i class="fa-solid fa-clock-rotate-left"></i>
                        <span id="mobile-order-badge" class="hidden absolute -top-1 -right-1 w-2.5 h-2.5 bg-accentRed rounded-full"></span>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Main Content -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8 space-y-8 sm:space-y-12">

        <!-- Hero Banner -->
        <section class="relative rounded-3xl overflow-hidden bg-gradient-to-r from-[#130912] via-[#181226] to-[#0a1929] border border-slate-800 shadow-2xl">
            <!-- Decorative Glow Orbs -->
            <div class="absolute -top-24 -left-24 w-72 h-72 bg-accentRed/25 rounded-full blur-3xl pointer-events-none"></div>
            <div class="absolute -bottom-24 right-10 w-80 h-80 bg-accentCyan/20 rounded-full blur-3xl pointer-events-none"></div>
            <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-96 h-40 bg-amber-500/10 rounded-full blur-3xl pointer-events-none"></div>

            <div class="relative z-10 px-6 py-8 sm:px-12 sm:py-12 lg:py-14 flex flex-col lg:flex-row items-center justify-between gap-8">
                <div class="max-w-2xl text-center lg:text-left space-y-4">
                    <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-accentRed/15 border border-accentRed/30 text-accentRed text-xs sm:text-sm font-semibold">
                        <span class="w-2 h-2 rounded-full bg-accentRed animate-ping"></span>
                        <span data-i18n="hero_badge">ប្រព័ន្ធបញ្ចូលស្វ័យប្រវត្តិ 24/7 • Auto Top-Up</span>
                    </div>
                    
                    <h1 class="font-display font-extrabold text-3xl sm:text-4xl lg:text-5xl text-white leading-tight">
                        <span data-i18n="hero_title_1">បញ្ចូលពេជ្រហ្គេម</span> 
                        <span class="bg-gradient-to-r from-amber-400 via-accentRed to-accentCyan bg-clip-text text-transparent" data-i18n="hero_title_2">រហ័សទាន់ចិត្ត & សុវត្ថិភាព 100%</span>
                    </h1>
                    
                    <p class="text-slate-300 text-sm sm:text-base max-w-xl mx-auto lg:mx-0 leading-relaxed" data-i18n="hero_desc">
                        តម្លៃសមរម្យ ទូទាត់ងាយស្រួលតាមរយៈ KHQR (ABA, ACLEDA, Wing) ទទួលបាន Diamond / UC / CP ភ្លាមៗក្នុងរយៈពេលត្រឹមតែ 5 វិនាទី!
                    </p>

                    <div class="pt-2 flex flex-wrap items-center justify-center lg:justify-start gap-3 sm:gap-4">
                        <a href="#games-section" class="px-6 py-3 rounded-xl bg-gradient-to-r from-accentRed to-rose-600 hover:from-rose-500 hover:to-accentRed text-white font-bold text-sm sm:text-base shadow-lg shadow-accentRed/30 transition-all transform hover:-translate-y-0.5 flex items-center gap-2">
                            <i class="fa-solid fa-bolt"></i>
                            <span data-i18n="hero_cta">បញ្ចូលឥឡូវនេះ (Top-Up Now)</span>
                        </a>
                        <button onclick="openTrackModal()" class="px-5 py-3 rounded-xl bg-slate-800/80 hover:bg-slate-700/80 border border-slate-700 text-slate-200 font-semibold text-sm sm:text-base transition-all flex items-center gap-2">
                            <i class="fa-solid fa-magnifying-glass text-accentGold"></i>
                            <span data-i18n="hero_track">ឆែកប្រវត្តិទិញ</span>
                        </button>
                    </div>
                </div>

                <!-- Hero Graphic Badge -->
                <div class="relative flex-shrink-0 animate-float">
                    <div class="w-48 h-48 sm:w-56 sm:h-56 rounded-3xl bg-gradient-to-tr from-darkCard via-slate-800 to-slate-900 border border-slate-700/80 p-5 flex flex-col items-center justify-center shadow-2xl relative">
                        <div class="absolute -top-3 -right-3 bg-gradient-to-r from-amber-500 to-orange-500 text-slate-950 font-black text-xs px-3 py-1 rounded-full shadow-lg">
                            INSTANT 5s
                        </div>
                        <div class="w-20 h-20 rounded-2xl bg-gradient-to-br from-cyan-400/20 to-blue-600/20 border border-cyan-400/30 flex items-center justify-center mb-3">
                            <i class="fa-solid fa-gem text-4xl text-accentCyan drop-shadow-[0_0_15px_rgba(6,182,212,0.6)]"></i>
                        </div>
                        <span class="font-display font-bold text-lg text-white">KHQR READY</span>
                        <span class="text-xs text-slate-400 text-center mt-1">ABA • ACLEDA • Wing</span>
                        <div class="mt-3 flex items-center gap-1 text-amber-400 text-xs">
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-solid fa-star"></i>
                            <i class="fa-solid fa-star"></i>
                            <span class="text-slate-300 ml-1 font-semibold">4.9/5</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Game Selection Grid -->
        <section id="games-section" class="space-y-4">
            <div class="flex items-center justify-between">
                <div class="flex items-center gap-2.5">
                    <div class="w-1.5 h-7 bg-accentRed rounded-full"></div>
                    <h2 class="font-display font-bold text-xl sm:text-2xl text-white" data-i18n="select_game_title">ជ្រើសរើសហ្គេម (Select Game)</h2>
                </div>
                <span class="text-xs sm:text-sm text-slate-400 hidden sm:inline" data-i18n="select_game_sub">ចុចលើហ្គេមដែលអ្នកចង់បញ្ចូល</span>
            </div>

            <div id="game-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-3 sm:gap-5">
                <!-- Game cards rendered dynamically by JS -->
            </div>
        </section>

        <!-- Interactive 3-Step Top-Up Flow -->
        <section id="topup-flow" class="grid grid-cols-1 lg:grid-cols-12 gap-6 sm:gap-8 items-start">
            
            <!-- Left Column: Step 1 & Step 2 (7 cols on lg) -->
            <div class="lg:col-span-7 space-y-6">
                
                <!-- STEP 1: Account Verification -->
                <div class="bg-darkCard border border-slate-800/90 rounded-2xl p-5 sm:p-6 shadow-xl relative overflow-hidden">
                    <div class="flex items-center gap-3 mb-5">
                        <span class="w-8 h-8 rounded-xl bg-accentRed text-white font-display font-bold flex items-center justify-center text-base shadow-md shadow-accentRed/30">1</span>
                        <div>
                            <h3 class="font-bold text-lg text-white" data-i18n="step1_title">បញ្ចូល ID គណនី (Enter Account ID)</h3>
                            <p class="text-xs text-slate-400" id="step1-helper">សូមបញ្ចូល User ID និង Zone ID ឱ្យបានត្រឹមត្រូវ</p>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-12 gap-3">
                        <!-- User ID Input -->
                        <div id="userid-container" class="sm:col-span-6">
                            <label class="block text-xs font-medium text-slate-400 mb-1.5" data-i18n="label_userid">User ID / Player ID</label>
                            <div class="relative">
                                <input type="text" id="user-id-input" inputmode="numeric" placeholder="ឧទាហរណ៍: 123456789" 
                                    class="w-full bg-darkBg border border-slate-700 focus:border-accentCyan focus:ring-1 focus:ring-accentCyan rounded-xl px-4 py-3 text-sm text-white placeholder-slate-500 outline-none transition-all">
                            </div>
                        </div>

                        <!-- Zone ID Input (Hidden for games without Zone ID) -->
                        <div id="zoneid-container" class="sm:col-span-3">
                            <label class="block text-xs font-medium text-slate-400 mb-1.5" data-i18n="label_zoneid">Zone / Server ID</label>
                            <input type="text" id="zone-id-input" inputmode="numeric" placeholder="(1234)" 
                                class="w-full bg-darkBg border border-slate-700 focus:border-accentCyan focus:ring-1 focus:ring-accentCyan rounded-xl px-4 py-3 text-sm text-white placeholder-slate-500 outline-none transition-all">
                        </div>

                        <!-- Verify Button -->
                        <div id="verify-btn-container" class="sm:col-span-3 flex items-end">
                            <button id="verify-btn" onclick="verifyPlayerID()" class="w-full bg-slate-800 hover:bg-accentCyan hover:text-slate-950 border border-slate-600 hover:border-accentCyan text-white font-bold py-3 px-4 rounded-xl text-sm transition-all flex items-center justify-center gap-2">
                                <i class="fa-solid fa-user-check"></i>
                                <span data-i18n="btn_verify">ពិនិត្យ ID</span>
                            </button>
                        </div>
                    </div>

                    <!-- Verification Result Box -->
                    <div id="verify-result" class="hidden mt-4 p-3.5 rounded-xl bg-emerald-500/10 border border-emerald-500/30 flex items-center justify-between">
                        <div class="flex items-center gap-3">
                            <div class="w-9 h-9 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center">
                                <i class="fa-solid fa-circle-check text-lg"></i>
                            </div>
                            <div>
                                <p class="text-xs text-emerald-300/80" data-i18n="verified_label">ឈ្មោះគណនី (IGN Verified):</p>
                                <p id="verified-nickname" class="font-bold text-base text-emerald-400 tracking-wide">VannCC</p>
                            </div>
                        </div>
                        <span class="text-xs bg-emerald-500/20 text-emerald-300 px-2.5 py-1 rounded-lg font-medium">Active</span>
                    </div>
                </div>

                <!-- STEP 2: Package Selection -->
                <div class="bg-darkCard border border-slate-800/90 rounded-2xl p-5 sm:p-6 shadow-xl">
                    <div class="flex items-center justify-between mb-5">
                        <div class="flex items-center gap-3">
                            <span class="w-8 h-8 rounded-xl bg-accentRed text-white font-display font-bold flex items-center justify-center text-base shadow-md shadow-accentRed/30">2</span>
                            <div>
                                <h3 class="font-bold text-lg text-white" id="step2-title">ជ្រើសរើសកញ្ចប់ Diamond</h3>
                                <p class="text-xs text-slate-400" data-i18n="step2_sub">តម្លៃពិសេស និងទទួលបានប្រាក់រង្វាន់បន្ថែម</p>
                            </div>
                        </div>
                        <span id="selected-game-badge" class="text-xs font-bold px-3 py-1 rounded-lg bg-slate-800 text-accentCyan border border-slate-700">MLBB</span>
                    </div>

                    <!-- Packages Grid -->
                    <div id="packages-grid" class="grid grid-cols-2 sm:grid-cols-3 gap-3 sm:gap-4">
                        <!-- Packages rendered dynamically by JS -->
                    </div>
                </div>
            </div>

            <!-- Right Column: Step 3 Payment & Checkout Summary (5 cols on lg) -->
            <div class="lg:col-span-5 space-y-6 lg:sticky lg:top-24">
                
                <!-- STEP 3: Payment Method & Checkout -->
                <div class="bg-darkCard border border-slate-800/90 rounded-2xl p-5 sm:p-6 shadow-xl space-y-6">
                    <div class="flex items-center gap-3">
                        <span class="w-8 h-8 rounded-xl bg-accentRed text-white font-display font-bold flex items-center justify-center text-base shadow-md shadow-accentRed/30">3</span>
                        <div>
                            <h3 class="font-bold text-lg text-white" data-i18n="step3_title">ជ្រើសរើសវិធីទូទាត់ (Payment)</h3>
                            <p class="text-xs text-slate-400" data-i18n="step3_sub">ស្កេន KHQR គ្រប់ធនាគារនៅកម្ពុជា</p>
                        </div>
                    </div>

                    <!-- Payment Options -->
                    <div class="space-y-3" id="payment-methods">
                        <!-- KHQR Universal -->
                        <label onclick="selectPayment('KHQR (ABA / ACLEDA / Wing)')" class="payment-option cursor-pointer block relative rounded-xl border-2 border-accentRed bg-accentRed/5 p-3.5 transition-all">
                            <div class="flex items-center justify-between">
                                <div class="flex items-center gap-3">
                                    <div class="w-12 h-9 rounded-lg bg-khqrRed flex items-center justify-center font-display font-black text-white text-xs tracking-wider shadow">
                                        KHQR
                                    </div>
                                    <div>
                                        <p class="font-bold text-sm text-white">KHQR Scan (គ្រប់ធនាគារ)</p>
                                        <p class="text-xs text-slate-400">ABA, ACLEDA, Wing, Canadia, Chip Mong</p>
                                    </div>
                                </div>
                                