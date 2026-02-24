<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>ALTECH-PRO Banking</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap');
        
        * {
            font-family: 'Inter', sans-serif;
            -webkit-tap-highlight-color: transparent;
        }
        
        body {
            background: #0f172a;
            overflow-x: hidden;
        }
        
        .glass-panel {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .gradient-text {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .card-gradient {
            background: linear-gradient(135deg, #1e3a8a 0%, #3b82f6 50%, #06b6d4 100%);
        }
        
        .gold-gradient {
            background: linear-gradient(135deg, #fbbf24 0%, #f59e0b 50%, #d97706 100%);
        }
        
        .animate-slide-up {
            animation: slideUp 0.4s cubic-bezier(0.16, 1, 0.3, 1);
        }
        
        @keyframes slideUp {
            from { transform: translateY(100%); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        
        .animate-fade-in {
            animation: fadeIn 0.3s ease-out;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        .shake {
            animation: shake 0.5s cubic-bezier(.36,.07,.19,.97) both;
        }
        
        @keyframes shake {
            10%, 90% { transform: translate3d(-1px, 0, 0); }
            20%, 80% { transform: translate3d(2px, 0, 0); }
            30%, 50%, 70% { transform: translate3d(-4px, 0, 0); }
            40%, 60% { transform: translate3d(4px, 0, 0); }
        }
        
        .pulse-ring {
            position: relative;
        }
        
        .pulse-ring::before {
            content: '';
            position: absolute;
            inset: -4px;
            border-radius: 50%;
            border: 2px solid #3b82f6;
            animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
        }
        
        @keyframes pulse {
            0%, 100% { transform: scale(1); opacity: 1; }
            50% { transform: scale(1.1); opacity: 0.5; }
        }
        
        .hide-scrollbar::-webkit-scrollbar {
            display: none;
        }
        
        .hide-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        
        .coin-float {
            animation: float 3s ease-in-out infinite;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }
        
        .security-shield {
            animation: shieldPulse 2s ease-in-out infinite;
        }
        
        @keyframes shieldPulse {
            0%, 100% { filter: drop-shadow(0 0 5px rgba(59, 130, 246, 0.5)); }
            50% { filter: drop-shadow(0 0 20px rgba(59, 130, 246, 0.8)); }
        }
        
        .page-transition {
            transition: opacity 0.3s ease, transform 0.3s ease;
        }
        
        .page-hidden {
            opacity: 0;
            pointer-events: none;
            position: absolute;
            transform: scale(0.95);
        }
        
        .page-active {
            opacity: 1;
            pointer-events: all;
            position: relative;
            transform: scale(1);
        }
        
        .tier-badge {
            background: linear-gradient(90deg, #c0c0c0 0%, #e8e8e8 50%, #c0c0c0 100%);
        }
        
        .tier-badge.gold {
            background: linear-gradient(90deg, #ffd700 0%, #ffed4e 50%, #ffd700 100%);
        }
        
        .tier-badge.platinum {
            background: linear-gradient(90deg, #e5e4e2 0%, #f0f0f0 50%, #e5e4e2 100%);
        }
        
        .input-pin {
            letter-spacing: 1rem;
            font-size: 1.5rem;
        }
        
        .scan-line {
            position: absolute;
            width: 100%;
            height: 2px;
            background: linear-gradient(to right, transparent, #3b82f6, transparent);
            animation: scan 2s linear infinite;
        }
        
        @keyframes scan {
            0% { top: 0; }
            100% { top: 100%; }
        }
    </style>
<base target="_blank">
</head>
<body class="text-white antialiased">

    <!-- Auth Container -->
    <div id="authContainer" class="fixed inset-0 z-50 bg-slate-900 flex flex-col">
        <!-- Login Screen -->
        <div id="loginScreen" class="flex-1 flex flex-col p-6 animate-fade-in">
            <div class="flex-1 flex flex-col justify-center items-center mb-8">
                <div class="w-20 h-20 bg-blue-600 rounded-2xl flex items-center justify-center mb-6 shadow-2xl security-shield">
                    <i class="fas fa-shield-alt text-3xl text-white"></i>
                </div>
                <h1 class="text-3xl font-bold mb-2">ALTECH-PRO</h1>
                <p class="text-slate-400 text-sm">Secure Banking • CBN Licensed • NDIC Insured</p>
                <div class="flex gap-4 mt-4 text-xs text-slate-500">
                    <span class="flex items-center gap-1"><i class="fas fa-check-circle text-green-500"></i> CBN Licensed</span>
                    <span class="flex items-center gap-1"><i class="fas fa-check-circle text-green-500"></i> NDIC Insured</span>
                </div>
            </div>
            
            <div class="space-y-4 mb-8">
                <div class="relative">
                    <input type="email" id="loginEmail" placeholder="Email or Phone Number" 
                           class="w-full bg-slate-800 border border-slate-700 rounded-xl px-4 py-4 text-white placeholder-slate-500 focus:outline-none focus:border-blue-500 transition-colors">
                    <i class="fas fa-user absolute right-4 top-1/2 -translate-y-1/2 text-slate-500"></i>
                </div>
                <div class="relative">
                    <input type="password" id="loginPassword" placeholder="Password" 
                           class="w-full bg-slate-800 border border-slate-700 rounded-xl px-4 py-4 text-white placeholder-slate-500 focus:outline-none focus:border-blue-500 transition-colors">
                    <i class="fas fa-lock absolute right-4 top-1/2 -translate-y-1/2 text-slate-500"></i>
                </div>
            </div>
            
            <button onclick="initiateLogin()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-4 rounded-xl transition-all transform active:scale-95 shadow-lg shadow-blue-600/30">
                Sign In Securely
            </button>
            
            <div class="mt-6 text-center space-y-3">
                <a href="#" class="text-blue-400 text-sm hover:text-blue-300">Forgot Password?</a>
                <p class="text-slate-500 text-sm">Don't have an account? <a href="#" class="text-blue-400 hover:text-blue-300">Register</a></p>
            </div>
            
            <div class="mt-auto pt-6 text-center">
                <div class="flex justify-center gap-4 mb-4">
                    <i class="fas fa-fingerprint text-2xl text-slate-600"></i>
                    <i class="fas fa-face-smile text-2xl text-slate-600"></i>
                </div>
                <p class="text-xs text-slate-600">Protected by 256-bit encryption & 2FA</p>
            </div>
        </div>

        <!-- Verification Screen -->
        <div id="verifyScreen" class="hidden flex-1 flex flex-col p-6">
            <div class="flex items-center mb-8">
                <button onclick="backToLogin()" class="text-slate-400 hover:text-white">
                    <i class="fas fa-arrow-left text-xl"></i>
                </button>
                <span class="ml-4 text-lg font-semibold">Verification</span>
            </div>
            
            <div class="flex-1 flex flex-col items-center">
                <div class="w-16 h-16 bg-blue-600/20 rounded-full flex items-center justify-center mb-6">
                    <i class="fas fa-mobile-alt text-2xl text-blue-500"></i>
                </div>
                <h2 class="text-2xl font-bold mb-2 text-center">Enter Verification Code</h2>
                <p class="text-slate-400 text-center mb-8 text-sm">We've sent a 6-digit code to<br><span class="text-white font-medium">+234 •••• •••• 91</span></p>
                
                <div class="flex gap-2 mb-8">
                    <input type="text" maxlength="1" class="w-12 h-14 bg-slate-800 border-2 border-slate-700 rounded-xl text-center text-2xl font-bold focus:border-blue-500 focus:outline-none transition-colors code-input" onkeyup="moveToNext(this, 0)">
                    <input type="text" maxlength="1" class="w-12 h-14 bg-slate-800 border-2 border-slate-700 rounded-xl text-center text-2xl font-bold focus:border-blue-500 focus:outline-none transition-colors code-input" onkeyup="moveToNext(this, 1)">
                    <input type="text" maxlength="1" class="w-12 h-14 bg-slate-800 border-2 border-slate-700 rounded-xl text-center text-2xl font-bold focus:border-blue-500 focus:outline-none transition-colors code-input" onkeyup="moveToNext(this, 2)">
                    <input type="text" maxlength="1" class="w-12 h-14 bg-slate-800 border-2 border-slate-700 rounded-xl text-center text-2xl font-bold focus:border-blue-500 focus:outline-none transition-colors code-input" onkeyup="moveToNext(this, 3)">
                    <input type="text" maxlength="1" class="w-12 h-14 bg-slate-800 border-2 border-slate-700 rounded-xl text-center text-2xl font-bold focus:border-blue-500 focus:outline-none transition-colors code-input" onkeyup="moveToNext(this, 4)">
                    <input type="text" maxlength="1" class="w-12 h-14 bg-slate-800 border-2 border-slate-700 rounded-xl text-center text-2xl font-bold focus:border-blue-500 focus:outline-none transition-colors code-input" onkeyup="verifyCode(this)">
                </div>
                
                <p class="text-slate-500 text-sm mb-4">Didn't receive code? <button onclick="resendCode()" class="text-blue-400 hover:text-blue-300">Resend (45s)</button></p>
                
                <button onclick="verifyAndLogin()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-4 rounded-xl transition-all shadow-lg shadow-blue-600/30">
                    Verify & Continue
                </button>
            </div>
        </div>
    </div>

    <!-- Main App Container -->
    <div id="mainApp" class="hidden min-h-screen bg-slate-950 pb-24">
        
        <!-- Header -->
        <header class="sticky top-0 z-40 bg-slate-950/80 backdrop-blur-xl border-b border-slate-800">
            <div class="flex items-center justify-between p-4">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-full bg-gradient-to-br from-blue-500 to-purple-600 flex items-center justify-center text-sm font-bold">
                        JD
                    </div>
                    <div>
                        <p class="text-xs text-slate-400">Welcome back</p>
                        <p class="font-semibold text-sm">John Doe</p>
                    </div>
                </div>
                <div class="flex items-center gap-4">
                    <button onclick="toggleScan()" class="relative p-2 hover:bg-slate-800 rounded-full transition-colors pulse-ring">
                        <i class="fas fa-qrcode text-xl"></i>
                    </button>
                    <button onclick="showNotifications()" class="relative p-2 hover:bg-slate-800 rounded-full transition-colors">
                        <i class="fas fa-bell text-xl"></i>
                        <span class="absolute top-1 right-1 w-2 h-2 bg-red-500 rounded-full"></span>
                    </button>
                    <button onclick="showHelp()" class="p-2 hover:bg-slate-800 rounded-full transition-colors">
                        <i class="fas fa-question-circle text-xl text-slate-400"></i>
                    </button>
                </div>
            </div>
        </header>

        <!-- Pages Container -->
        <div class="relative">
            
            <!-- HOME PAGE -->
            <div id="pageHome" class="page-active page-transition p-4 space-y-6">
                <!-- Balance Card -->
                <div class="glass-panel rounded-2xl p-6 relative overflow-hidden">
                    <div class="absolute top-0 right-0 w-32 h-32 bg-blue-500/20 rounded-full blur-3xl -mr-10 -mt-10"></div>
                    <div class="relative z-10">
                        <div class="flex items-center justify-between mb-2">
                            <span class="text-slate-400 text-sm">Available Balance</span>
                            <button onclick="toggleBalance()" class="text-slate-400 hover:text-white transition-colors">
                                <i id="eyeIcon" class="fas fa-eye"></i>
                            </button>
                        </div>
                        <div class="flex items-baseline gap-1 mb-4">
                            <span class="text-2xl font-bold">₦</span>
                            <span id="balanceAmount" class="text-4xl font-bold tracking-tight">245,800.00</span>
                        </div>
                        <div class="flex items-center gap-2 text-xs text-green-400">
                            <i class="fas fa-arrow-up"></i>
                            <span>+12.5% this month</span>
                        </div>
                    </div>
                </div>

                <!-- Quick Actions -->
                <div class="grid grid-cols-4 gap-4">
                    <button onclick="showTransferModal()" class="flex flex-col items-center gap-2 group">
                        <div class="w-14 h-14 bg-blue-600/20 rounded-2xl flex items-center justify-center group-hover:bg-blue-600/30 transition-colors">
                            <i class="fas fa-building-columns text-blue-500 text-xl"></i>
                        </div>
                        <span class="text-xs text-slate-300">To Bank</span>
                    </button>
                    <button onclick="showWithdrawModal()" class="flex flex-col items-center gap-2 group">
                        <div class="w-14 h-14 bg-purple-600/20 rounded-2xl flex items-center justify-center group-hover:bg-purple-600/30 transition-colors">
                            <i class="fas fa-money-bill-wave text-purple-500 text-xl"></i>
                        </div>
                        <span class="text-xs text-slate-300">Withdraw</span>
                    </button>
                    <button onclick="showAirtimeModal()" class="flex flex-col items-center gap-2 group">
                        <div class="w-14 h-14 bg-green-600/20 rounded-2xl flex items-center justify-center group-hover:bg-green-600/30 transition-colors">
                            <i class="fas fa-mobile-screen text-green-500 text-xl"></i>
                        </div>
                        <span class="text-xs text-slate-300">Airtime</span>
                    </button>
                    <button onclick="showDataModal()" class="flex flex-col items-center gap-2 group">
                        <div class="w-14 h-14 bg-cyan-600/20 rounded-2xl flex items-center justify-center group-hover:bg-cyan-600/30 transition-colors">
                            <i class="fas fa-wifi text-cyan-500 text-xl"></i>
                        </div>
                        <span class="text-xs text-slate-300">Data</span>
                    </button>
                </div>

                <!-- Services Grid -->
                <div class="grid grid-cols-4 gap-4">
                    <button class="flex flex-col items-center gap-2 p-3 rounded-xl hover:bg-slate-800/50 transition-colors">
                        <div class="w-12 h-12 bg-orange-600/20 rounded-xl flex items-center justify-center">
                            <i class="fas fa-futbol text-orange-500"></i>
                        </div>
                        <span class="text-xs text-slate-400">Betting</span>
                    </button>
                    <button class="flex flex-col items-center gap-2 p-3 rounded-xl hover:bg-slate-800/50 transition-colors">
                        <div class="w-12 h-12 bg-pink-600/20 rounded-xl flex items-center justify-center">
                            <i class="fas fa-tv text-pink-500"></i>
                        </div>
                        <span class="text-xs text-slate-400">TV</span>
                    </button>
                    <button onclick="navigateTo('finance')" class="flex flex-col items-center gap-2 p-3 rounded-xl hover:bg-slate-800/50 transition-colors">
                        <div class="w-12 h-12 bg-yellow-600/20 rounded-xl flex items-center justify-center">
                            <i class="fas fa-vault text-yellow-500"></i>
                        </div>
                        <span class="text-xs text-slate-400">SafeBox</span>
                    </button>
                    <button onclick="navigateTo('finance')" class="flex flex-col items-center gap-2 p-3 rounded-xl hover:bg-slate-800/50 transition-colors">
                        <div class="w-12 h-12 bg-red-600/20 rounded-xl flex items-center justify-center">
                            <i class="fas fa-hand-holding-dollar text-red-500"></i>
                        </div>
                        <span class="text-xs text-slate-400">Loan</span>
                    </button>
                    <button onclick="checkIn()" class="flex flex-col items-center gap-2 p-3 rounded-xl hover:bg-slate-800/50 transition-colors relative">
                        <div class="w-12 h-12 bg-indigo-600/20 rounded-xl flex items-center justify-center">
                            <i class="fas fa-calendar-check text-indigo-500"></i>
                        </div>
                        <span class="text-xs text-slate-400">Check-in</span>
                        <span id="checkinBadge" class="absolute -top-1 -right-1 w-4 h-4 bg-red-500 rounded-full text-[10px] flex items-center justify-center">1</span>
                    </button>
                    <button class="flex flex-col items-center gap-2 p-3 rounded-xl hover:bg-slate-800/50 transition-colors">
                        <div class="w-12 h-12 bg-slate-700/50 rounded-xl flex items-center justify-center">
                            <i class="fas fa-ellipsis text-slate-400"></i>
                        </div>
                        <span class="text-xs text-slate-400">More</span>
                    </button>
                </div>

                <!-- Income Chart -->
                <div class="glass-panel rounded-2xl p-4">
                    <div class="flex items-center justify-between mb-4">
                        <h3 class="font-semibold">Income Analytics</h3>
                        <div class="flex bg-slate-800 rounded-lg p-1">
                            <button onclick="updateChart('weekly')" id="btnWeekly" class="px-3 py-1 rounded-md text-xs bg-blue-600 text-white transition-colors">Weekly</button>
                            <button onclick="updateChart('monthly')" id="btnMonthly" class="px-3 py-1 rounded-md text-xs text-slate-400 hover:text-white transition-colors">Monthly</button>
                        </div>
                    </div>
                    <canvas id="incomeChart" height="200"></canvas>
                </div>

                <!-- Recent Transactions -->
                <div class="space-y-3">
                    <div class="flex items-center justify-between">
                        <h3 class="font-semibold">Recent Transactions</h3>
                        <button onclick="viewAllTransactions()" class="text-blue-400 text-sm hover:text-blue-300">View All</button>
                    </div>
                    <div class="space-y-2" id="transactionList">
                        <!-- Transactions injected by JS -->
                    </div>
                </div>
            </div>

            <!-- REWARDS PAGE -->
            <div id="pageRewards" class="page-hidden page-transition p-4 space-y-6">
                <div class="text-center py-8">
                    <div class="inline-block coin-float mb-4">
                        <div class="w-24 h-24 gold-gradient rounded-full flex items-center justify-center shadow-2xl shadow-yellow-500/30 relative">
                            <i class="fas fa-coins text-4xl text-white"></i>
                            <div class="absolute -bottom-2 -right-2 w-8 h-8 bg-green-500 rounded-full flex items-center justify-center border-4 border-slate-950">
                                <i class="fas fa-plus text-xs"></i>
                            </div>
                        </div>
                    </div>
                    <h2 class="text-3xl font-bold mb-1">2,450</h2>
                    <p class="text-slate-400 text-sm">ALTECH Coins</p>
                    <p class="text-yellow-500 text-xs mt-2">≈ ₦2,450.00 value</p>
                </div>

                <div class="glass-panel rounded-2xl p-4">
                    <div class="flex items-center justify-between mb-4">
                        <h3 class="font-semibold">Daily Tasks</h3>
                        <span class="text-xs text-slate-400">Resets in 8h 24m</span>
                    </div>
                    <div class="space-y-3" id="tasksList">
                        <!-- Tasks injected by JS -->
                    </div>
                </div>

                <div class="glass-panel rounded-2xl p-4">
                    <h3 class="font-semibold mb-4">Rewards History</h3>
                    <div class="space-y-3">
                        <div class="flex items-center justify-between p-3 bg-slate-800/50 rounded-xl">
                            <div class="flex items-center gap-3">
                                <div class="w-10 h-10 bg-green-600/20 rounded-full flex items-center justify-center">
                                    <i class="fas fa-check text-green-500"></i>
                                </div>
                                <div>
                                    <p class="text-sm font-medium">Daily Login</p>
                                    <p class="text-xs text-slate-400">Today, 08:30 AM</p>
                                </div>
                            </div>
                            <span class="text-green-400 font-semibold">+50</span>
                        </div>
                        <div class="flex items-center justify-between p-3 bg-slate-800/50 rounded-xl">
                            <div class="flex items-center gap-3">
                                <div class="w-10 h-10 bg-blue-600/20 rounded-full flex items-center justify-center">
                                    <i class="fas fa-exchange-alt text-blue-500"></i>
                                </div>
                                <div>
                                    <p class="text-sm font-medium">Transfer Made</p>
                                    <p class="text-xs text-slate-400">Yesterday</p>
                                </div>
                            </div>
                            <span class="text-green-400 font-semibold">+100</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- FINANCE PAGE -->
            <div id="pageFinance" class="page-hidden page-transition p-4 space-y-6">
                <div class="glass-panel rounded-2xl p-6 card-gradient text-white relative overflow-hidden">
                    <div class="absolute top-0 right-0 w-40 h-40 bg-white/10 rounded-full blur-3xl -mr-10 -mt-10"></div>
                    <div class="relative z-10">
                        <p class="text-white/80 text-sm mb-1">Total Savings Balance</p>
                        <h2 class="text-3xl font-bold mb-4">₦845,200.00</h2>
                        <div class="flex items-center gap-2 text-sm text-white/90">
                            <i class="fas fa-chart-line"></i>
                            <span>Total interest earned: ₦12,450.00</span>
                        </div>
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-4">
                    <div class="glass-panel rounded-2xl p-4 cursor-pointer hover:bg-slate-800/50 transition-colors" onclick="showSavingsDetail('targets')">
                        <div class="w-10 h-10 bg-blue-600/20 rounded-xl flex items-center justify-center mb-3">
                            <i class="fas fa-bullseye text-blue-500"></i>
                        </div>
                        <h4 class="font-semibold text-sm mb-1">Targets</h4>
                        <p class="text-xs text-slate-400 mb-2">Save for goals</p>
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-medium">₦150k goal</span>
                            <span class="text-xs text-green-400">Active</span>
                        </div>
                        <div class="w-full bg-slate-700 h-1 rounded-full mt-2">
                            <div class="bg-blue-500 h-1 rounded-full" style="width: 65%"></div>
                        </div>
                    </div>
                    
                    <div class="glass-panel rounded-2xl p-4 cursor-pointer hover:bg-slate-800/50 transition-colors" onclick="showSavingsDetail('safebox')">
                        <div class="w-10 h-10 bg-yellow-600/20 rounded-xl flex items-center justify-center mb-3">
                            <i class="fas fa-vault text-yellow-500"></i>
                        </div>
                        <h4 class="font-semibold text-sm mb-1">SafeBox</h4>
                        <p class="text-xs text-slate-400 mb-2">Locked savings</p>
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-medium">₦500k locked</span>
                            <span class="text-xs text-green-400">10% p.a.</span>
                        </div>
                        <div class="w-full bg-slate-700 h-1 rounded-full mt-2">
                            <div class="bg-yellow-500 h-1 rounded-full" style="width: 100%"></div>
                        </div>
                    </div>
                    
                    <div class="glass-panel rounded-2xl p-4 cursor-pointer hover:bg-slate-800/50 transition-colors" onclick="showSavingsDetail('fixed')">
                        <div class="w-10 h-10 bg-purple-600/20 rounded-xl flex items-center justify-center mb-3">
                            <i class="fas fa-lock text-purple-500"></i>
                        </div>
                        <h4 class="font-semibold text-sm mb-1">Fixed</h4>
                        <p class="text-xs text-slate-400 mb-2">Fixed deposit</p>
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-medium">₦200k</span>
                            <span class="text-xs text-green-400">15% p.a.</span>
                        </div>
                        <div class="w-full bg-slate-700 h-1 rounded-full mt-2">
                            <div class="bg-purple-500 h-1 rounded-full" style="width: 100%"></div>
                        </div>
                    </div>
                    
                    <div class="glass-panel rounded-2xl p-4 cursor-pointer hover:bg-slate-800/50 transition-colors" onclick="showSavingsDetail('spendsave')">
                        <div class="w-10 h-10 bg-green-600/20 rounded-xl flex items-center justify-center mb-3">
                            <i class="fas fa-piggy-bank text-green-500"></i>
                        </div>
                        <h4 class="font-semibold text-sm mb-1">Spend & Save</h4>
                        <p class="text-xs text-slate-400 mb-2">Auto-save on spend</p>
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-medium">₦45k saved</span>
                            <span class="text-xs text-green-400">5% p.a.</span>
                        </div>
                        <div class="w-full bg-slate-700 h-1 rounded-full mt-2">
                            <div class="bg-green-500 h-1 rounded-full" style="width: 40%"></div>
                        </div>
                    </div>
                </div>

                <div class="glass-panel rounded-2xl p-4">
                    <div class="flex items-center justify-between mb-4">
                        <h3 class="font-semibold">Loan Overview</h3>
                        <button class="text-blue-400 text-sm">Apply New</button>
                    </div>
                    <div class="bg-slate-800/50 rounded-xl p-4 mb-4">
                        <div class="flex items-center justify-between mb-2">
                            <span class="text-sm text-slate-400">Available Credit</span>
                            <span class="text-lg font-bold">₦500,000</span>
                        </div>
                        <div class="w-full bg-slate-700 h-2 rounded-full">
                            <div class="bg-blue-500 h-2 rounded-full" style="width: 0%"></div>
                        </div>
                        <p class="text-xs text-slate-400 mt-2">0% utilized • Pay 0% interest if paid in 30 days</p>
                    </div>
                    <button class="w-full bg-blue-600 hover:bg-blue-700 text-white py-3 rounded-xl font-medium transition-colors">
                        Get Instant Loan
                    </button>
                </div>
            </div>

            <!-- CARDS PAGE -->
            <div id="pageCards" class="page-hidden page-transition p-4 space-y-6">
                <div class="flex justify-center mb-6">
                    <div class="inline-flex bg-slate-800 rounded-full p-1">
                        <button onclick="switchCardView('virtual')" id="tabVirtual" class="px-6 py-2 rounded-full text-sm font-medium bg-blue-600 text-white transition-all">Virtual</button>
                        <button onclick="switchCardView('physical')" id="tabPhysical" class="px-6 py-2 rounded-full text-sm font-medium text-slate-400 hover:text-white transition-all">Physical</button>
                    </div>
                </div>

                <!-- Virtual Card -->
                <div id="virtualCardView" class="space-y-6">
                    <div class="relative w-full aspect-[1.586/1] rounded-2xl overflow-hidden shadow-2xl transform transition-transform hover:scale-[1.02] cursor-pointer" onclick="flipCard(this)">
                        <div class="absolute inset-0 card-gradient"></div>
                        <div class="absolute inset-0 opacity-30">
                            <div class="absolute top-0 left-0 w-full h-full bg-[url('data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PGNpcmNsZSBjeD0iMzAiIGN5PSIzMCIgcj0iMjAiIGZpbGw9Im5vbmUiIHN0cm9rZT0id2hpdGUiIHN0cm9rZS1vcGFjaXR5PSIwLjEiLz48L3N2Zz4=')]"></div>
                        </div>
                        <div class="absolute top-4 right-4">
                            <span class="bg-white/20 backdrop-blur-md px-3 py-1 rounded-full text-xs font-medium border border-white/30">Virtual Card</span>
                        </div>
                        <div class="absolute top-4 left-4">
                            <div class="flex items-center gap-2">
                                <div class="w-8 h-8 bg-white/20 rounded-lg flex items-center justify-center backdrop-blur-md">
                                    <i class="fas fa-shield-alt text-white text-sm"></i>
                                </div>
                                <span class="font-bold text-lg tracking-wider">ALTECH-PRO</span>
                            </div>
                        </div>
                        <div class="absolute bottom-20 left-6 right-6">
                            <div class="flex justify-between items-end">
                                <div class="font-mono text-xl tracking-widest">**** **** **** 4589</div>
                                <div class="text-right">
                                    <div class="text-xs text-white/70 mb-1">VALID THRU</div>
                                    <div class="font-mono">12/28</div>
                                </div>
                            </div>
                        </div>
                        <div class="absolute bottom-6 left-6 right-6 flex justify-between items-end">
                            <div>
                                <div class="text-xs text-white/70 mb-1">CARD HOLDER</div>
                                <div class="font-medium tracking-wide uppercase">John Doe</div>
                            </div>
                            <div class="text-right">
                                <div class="text-xs text-white/70 mb-1">CVV</div>
                                <div class="font-mono text-lg">***</div>
                            </div>
                        </div>
                        <div class="absolute bottom-0 right-0 w-32 h-32 bg-white/10 rounded-full blur-2xl"></div>
                    </div>

                    <div class="grid grid-cols-3 gap-3">
                        <button class="glass-panel p-3 rounded-xl flex flex-col items-center gap-2 hover:bg-slate-800/50 transition-colors">
                            <i class="fas fa-copy text-blue-400"></i>
                            <span class="text-xs">Copy Details</span>
                        </button>
                        <button class="glass-panel p-3 rounded-xl flex flex-col items-center gap-2 hover:bg-slate-800/50 transition-colors">
                            <i class="fas fa-eye-slash text-purple-400"></i>
                            <span class="text-xs">Hide CVV</span>
                        </button>
                        <button class="glass-panel p-3 rounded-xl flex flex-col items-center gap-2 hover:bg-slate-800/50 transition-colors">
                            <i class="fas fa-lock text-red-400"></i>
                            <span class="text-xs">Freeze</span>
                        </button>
                    </div>

                    <div class="glass-panel rounded-2xl p-6 text-center">
                        <div class="w-16 h-16 bg-green-600/20 rounded-full flex items-center justify-center mx-auto mb-4">
                            <i class="fas fa-check-circle text-3xl text-green-500"></i>
                        </div>
                        <h3 class="font-bold text-lg mb-2">Card Active</h3>
                        <p class="text-slate-400 text-sm mb-4">Zero maintenance fees • Free online transactions</p>
                        <div class="space-y-2 text-sm">
                            <div class="flex justify-between py-2 border-b border-slate-700">
                                <span class="text-slate-400">Usage</span>
                                <span class="text-green-400">Free Application</span>
                            </div>
                            <div class="flex justify-between py-2 border-b border-slate-700">
                                <span class="text-slate-400">Maintenance</span>
                                <span class="text-green-400">Zero Fees</span>
                            </div>
                            <div class="flex justify-between py-2">
                                <span class="text-slate-400">Earn</span>
                                <span class="text-green-400">20% Annual Interest</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Physical Card -->
                <div id="physicalCardView" class="hidden space-y-6">
                    <div class="relative w-full aspect-[1.586/1] rounded-2xl overflow-hidden shadow-2xl gold-gradient">
                        <div class="absolute inset-0 opacity-20 bg-[repeating-linear-gradient(45deg,transparent,transparent_10px,rgba(255,255,255,.1)_10px,rgba(255,255,255,.1)_20px)]"></div>
                        <div class="absolute top-4 right-4">
                            <span class="bg-black/30 backdrop-blur-md px-3 py-1 rounded-full text-xs font-medium border border-yellow-500/50 text-yellow-200">Physical Card</span>
                        </div>
                        <div class="absolute top-4 left-4">
                            <div class="flex items-center gap-2">
                                <div class="w-8 h-8 bg-yellow-500/30 rounded-lg flex items-center justify-center backdrop-blur-md border border-yellow-500/50">
                                    <i class="fas fa-crown text-yellow-200 text-sm"></i>
                                </div>
                                <span class="font-bold text-lg tracking-wider text-yellow-100">ALTECH-PRO</span>
                            </div>
                        </div>
                        <div class="absolute top-1/2 left-6 right-6">
                            <div class="h-12 bg-slate-900/80 rounded flex items-center px-4">
                                <div class="w-8 h-6 bg-gradient-to-r from-yellow-600 to-yellow-400 rounded-sm mr-4"></div>
                                <div class="flex-1 h-8 bg-[repeating-linear-gradient(90deg,transparent,transparent_2px,rgba(255,255,255,0.3)_2px,rgba(255,255,255,0.3)_4px)]"></div>
                            </div>
                        </div>
                        <div class="absolute bottom-6 left-6 right-6 flex justify-between items-end">
                            <div>
                                <div class="text-xs text-yellow-200/70 mb-1">CARD HOLDER</div>
                                <div class="font-medium tracking-wide uppercase text-yellow-100">John Doe</div>
                            </div>
                            <div class="text-right">
                                <div class="text-xs text-yellow-200/70 mb-1">CARD TYPE</div>
                                <div class="font-bold text-yellow-200">GOLD</div>
                            </div>
                        </div>
                    </div>

                    <div class="glass-panel rounded-2xl p-6">
                        <h3 class="font-semibold mb-4">Order Physical Card</h3>
                        <div class="space-y-3 mb-6">
                            <div class="flex items-start gap-3">
                                <i class="fas fa-check-circle text-green-500 mt-1"></i>
                                <div>
                                    <p class="text-sm font-medium">Premium Metal Design</p>
                                    <p class="text-xs text-slate-400">Durable gold-plated finish</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-3">
                                <i class="fas fa-check-circle text-green-500 mt-1"></i>
                                <div>
                                    <p class="text-sm font-medium">Global Acceptance</p>
                                    <p class="text-xs text-slate-400">Use anywhere Visa is accepted</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-3">
                                <i class="fas fa-check-circle text-green-500 mt-1"></i>
                                <div>
                                    <p class="text-sm font-medium">Contactless Payment</p>
                                    <p class="text-xs text-slate-400">Tap to pay technology</p>
                                </div>
                            </div>
                        </div>
                        <button class="w-full gold-gradient text-slate-900 font-bold py-4 rounded-xl hover:opacity-90 transition-opacity shadow-lg shadow-yellow-500/20">
                            Get It Now • ₦2,500
                        </button>
                    </div>
                </div>
            </div>

            <!-- ME PAGE -->
            <div id="pageMe" class="page-hidden page-transition p-4 space-y-6">
                <!-- Profile Header -->
                <div class="glass-panel rounded-2xl p-6 text-center relative overflow-hidden">
                    <div class="absolute top-0 left-0 w-full h-24 bg-gradient-to-b from-blue-600/20 to-transparent"></div>
                    <div class="relative z-10">
                        <div class="w-24 h-24 mx-auto rounded-full bg-gradient-to-br from-blue-500 to-purple-600 p-1 mb-4">
                            <div class="w-full h-full rounded-full bg-slate-800 flex items-center justify-center text-2xl font-bold">
                                JD
                            </div>
                        </div>
                        <h2 class="text-xl font-bold mb-1">John Doe</h2>
                        <p class="text-slate-400 text-sm mb-3">john.doe@email.com</p>
                        
                        <!-- Tier Badge -->
                        <div class="inline-flex items-center gap-2 tier-badge px-4 py-2 rounded-full mb-4" id="tierBadge">
                            <i class="fas fa-medal text-slate-700"></i>
                            <span class="text-slate-800 font-bold text-sm">Tier 1</span>
                        </div>
                        
                        <div class="flex justify-center gap-2">
                            <button onclick="upgradeTier()" class="text-xs bg-blue-600/20 text-blue-400 px-3 py-1 rounded-full hover:bg-blue-600/30 transition-colors">
                                Upgrade to Tier 2
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Quick Stats -->
                <div class="grid grid-cols-2 gap-4">
                    <div class="glass-panel rounded-2xl p-4">
                        <div class="flex items-center gap-3 mb-2">
                            <div class="w-10 h-10 bg-blue-600/20 rounded-full flex items-center justify-center">
                                <i class="fas fa-wallet text-blue-500"></i>
                            </div>
                            <div>
                                <p class="text-xs text-slate-400">Total Balance</p>
                                <p class="font-bold">₦1,091,000</p>
                            </div>
                        </div>
                    </div>
                    <div class="glass-panel rounded-2xl p-4">
                        <div class="flex items-center gap-3 mb-2">
                            <div class="w-10 h-10 bg-green-600/20 rounded-full flex items-center justify-center">
                                <i class="fas fa-chart-line text-green-500"></i>
                            </div>
                            <div>
                                <p class="text-xs text-slate-400">This Month</p>
                                <p class="font-bold text-green-400">+₦45,200</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Menu Items -->
                <div class="glass-panel rounded-2xl overflow-hidden divide-y divide-slate-800">
                    <button onclick="viewAllTransactions()" class="w-full flex items-center justify-between p-4 hover:bg-slate-800/30 transition-colors">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 bg-blue-600/20 rounded-full flex items-center justify-center">
                                <i class="fas fa-list-ul text-blue-500"></i>
                            </div>
                            <span class="font-medium">Transaction History</span>
                        </div>
                        <i class="fas fa-chevron-right text-slate-500"></i>
                    </button>
                    
                    <button class="w-full flex items-center justify-between p-4 hover:bg-slate-800/30 transition-colors">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 bg-purple-600/20 rounded-full flex items-center justify-center">
                                <i class="fas fa-gauge-high text-purple-500"></i>
                            </div>
                            <div class="text-left">
                                <span class="font-medium block">Account Limit</span>
                                <span class="text-xs text-slate-400">Tier 1: ₦50k/transaction</span>
                            </div>
                        </div>
                        <i class="fas fa-chevron-right text-slate-500"></i>
                    </button>
                    
                    <button onclick="navigateTo('cards')" class="w-full flex items-center justify-between p-4 hover:bg-slate-800/30 transition-colors">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 bg-yellow-600/20 rounded-full flex items-center justify-center">
                                <i class="fas fa-credit-card text-yellow-500"></i>
                            </div>
                            <span class="font-medium">Bank Cards</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <span class="text-xs text-slate-400">2 cards</span>
                            <i class="fas fa-chevron-right text-slate-500"></i>
                        </div>
                    </button>
                    
                    <button class="w-full flex items-center justify-between p-4 hover:bg-slate-800/30 transition-colors">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 bg-green-600/20 rounded-full flex items-center justify-center">
                                <i class="fas fa-briefcase text-green-500"></i>
                            </div>
                            <span class="font-medium">My Business</span>
                        </div>
                        <i class="fas fa-chevron-right text-slate-500"></i>
                    </button>
                    
                    <button onclick="shareApp()" class="w-full flex items-center justify-between p-4 hover:bg-slate-800/30 transition-colors">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 bg-pink-600/20 rounded-full flex items-center justify-center">
                                <i class="fas fa-share-nodes text-pink-500"></i>
                            </div>
                            <span class="font-medium">Share ALTECH-PRO</span>
                        </div>
                        <i class="fas fa-chevron-right text-slate-500"></i>
                    </button>
                    
                    <button onclick="showCustomerService()" class="w-full flex items-center justify-between p-4 hover:bg-slate-800/30 transition-colors">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 bg-orange-600/20 rounded-full flex items-center justify-center">
                                <i class="fas fa-headset text-orange-500"></i>
                            </div>
                            <span class="font-medium">Customer Service</span>
                        </div>
                        <i class="fas fa-chevron-right text-slate-500"></i>
                    </button>
                    
                    <button onclick="rateApp()" class="w-full flex items-center justify-between p-4 hover:bg-slate-800/30 transition-colors">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 bg-yellow-600/20 rounded-full flex items-center justify-center">
                                <i class="fas fa-star text-yellow-500"></i>
                            </div>
                            <span class="font-medium">Rate Us</span>
                        </div>
                        <div class="flex items-center gap-1">
                            <span class="text-xs text-slate-400">4.9</span>
                            <i class="fas fa-chevron-right text-slate-500"></i>
                        </div>
                    </button>
                </div>

                <!-- Security Section -->
                <div class="glass-panel rounded-2xl p-4">
                    <h3 class="font-semibold mb-4 flex items-center gap-2">
                        <i class="fas fa-shield-alt text-blue-500"></i>
                        Security
                    </h3>
                    <button onclick="toggle2FA()" class="w-full flex items-center justify-between p-3 bg-slate-800/50 rounded-xl mb-3">
                        <div class="flex items-center gap-3">
                            <i class="fas fa-mobile-screen-button text-green-500"></i>
                            <div class="text-left">
                                <span class="font-medium text-sm block">Two-Factor Auth</span>
                                <span class="text-xs text-slate-400">Enabled via SMS</span>
                            </div>
                        </div>
                        <div class="w-12 h-6 bg-green-600 rounded-full relative">
                            <div class="absolute right-1 top-1 w-4 h-4 bg-white rounded-full"></div>
                        </div>
                    </button>
                    <button class="w-full flex items-center justify-between p-3 bg-slate-800/50 rounded-xl">
                        <div class="flex items-center gap-3">
                            <i class="fas fa-fingerprint text-blue-500"></i>
                            <span class="font-medium text-sm">Biometric Login</span>
                        </div>
                        <div class="w-12 h-6 bg-slate-600 rounded-full relative">
                            <div class="absolute left-1 top-1 w-4 h-4 bg-white rounded-full"></div>
                        </div>
                    </button>
                </div>

                <!-- Certifications -->
                <div class="flex justify-center gap-6 py-4 opacity-50">
                    <div class="flex flex-col items-center gap-1">
                        <i class="fas fa-certificate text-2xl"></i>
                        <span class="text-[10px]">CBN Licensed</span>
                    </div>
                    <div class="flex flex-col items-center gap-1">
                        <i class="fas fa-shield-halved text-2xl"></i>
                        <span class="text-[10px]">NDIC Insured</span>
                    </div>
                    <div class="flex flex-col items-center gap-1">
                        <i class="fas fa-lock text-2xl"></i>
                        <span class="text-[10px]">256-bit SSL</span>
                    </div>
                </div>

                <button onclick="logout()" class="w-full border border-red-500/30 text-red-400 py-3 rounded-xl hover:bg-red-500/10 transition-colors">
                    Sign Out
                </button>
            </div>
        </div>

        <!-- Bottom Navigation -->
        <nav class="fixed bottom-0 left-0 right-0 bg-slate-900/90 backdrop-blur-xl border-t border-slate-800 z-40 pb-safe">
            <div class="flex justify-around items-center py-3">
                <button onclick="navigateTo('home')" class="nav-btn flex flex-col items-center gap-1 w-16 group" data-page="home">
                    <i class="fas fa-home text-xl group-hover:text-blue-400 transition-colors text-blue-500"></i>
                    <span class="text-[10px] text-blue-500">Home</span>
                </button>
                <button onclick="navigateTo('rewards')" class="nav-btn flex flex-col items-center gap-1 w-16 group" data-page="rewards">
                    <i class="fas fa-gift text-xl text-slate-500 group-hover:text-yellow-400 transition-colors"></i>
                    <span class="text-[10px] text-slate-500">Rewards</span>
                </button>
                <button onclick="navigateTo('finance')" class="nav-btn flex flex-col items-center gap-1 w-16 group" data-page="finance">
                    <i class="fas fa-chart-pie text-xl text-slate-500 group-hover:text-green-400 transition-colors"></i>
                    <span class="text-[10px] text-slate-500">Finance</span>
                </button>
                <button onclick="navigateTo('cards')" class="nav-btn flex flex-col items-center gap-1 w-16 group" data-page="cards">
                    <i class="fas fa-credit-card text-xl text-slate-500 group-hover:text-purple-400 transition-colors"></i>
                    <span class="text-[10px] text-slate-500">Cards</span>
                </button>
                <button onclick="navigateTo('me')" class="nav-btn flex flex-col items-center gap-1 w-16 group" data-page="me">
                    <i class="fas fa-user text-xl text-slate-500 group-hover:text-pink-400 transition-colors"></i>
                    <span class="text-[10px] text-slate-500">Me</span>
                </button>
            </div>
        </nav>

        <!-- Scan Modal -->
        <div id="scanModal" class="fixed inset-0 z-50 hidden bg-black/95 flex flex-col items-center justify-center p-8">
            <div class="relative w-64 h-64 border-2 border-blue-500/50 rounded-3xl overflow-hidden mb-8">
                <div class="scan-line"></div>
                <div class="absolute inset-0 border-[20px] border-black/50 rounded-3xl"></div>
                <div class="absolute top-4 left-4 w-8 h-8 border-l-4 border-t-4 border-blue-500"></div>
                <div class="absolute top-4 right-4 w-8 h-8 border-r-4 border-t-4 border-blue-500"></div>
                <div class="absolute bottom-4 left-4 w-8 h-8 border-l-4 border-b-4 border-blue-500"></div>
                <div class="absolute bottom-4 right-4 w-8 h-8 border-r-4 border-b-4 border-blue-500"></div>
            </div>
            <p class="text-slate-400 mb-8">Align QR code within frame</p>
            <button onclick="closeScan()" class="w-16 h-16 bg-slate-800 rounded-full flex items-center justify-center hover:bg-slate-700 transition-colors">
                <i class="fas fa-times text-2xl"></i>
            </button>
        </div>

        <!-- Transfer Modal -->
        <div id="transferModal" class="fixed inset-0 z-50 hidden bg-black/80 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
            <div class="bg-slate-900 w-full max-w-md rounded-t-3xl sm:rounded-3xl p-6 animate-slide-up">
                <div class="flex items-center justify-between mb-6">
                    <h3 class="text-xl font-bold">Transfer to Bank</h3>
                    <button onclick="closeModal('transferModal')" class="w-8 h-8 bg-slate-800 rounded-full flex items-center justify-center">
                        <i class="fas fa-times"></i>
                    </button>
                </div>
                <div class="space-y-4">
                    <div>
                        <label class="text-xs text-slate-400 mb-2 block">Select Bank</label>
                        <select class="w-full bg-slate-800 border border-slate-700 rounded-xl px-4 py-3 text-white focus:outline-none focus:border-blue-500">
                            <option>First Bank of Nigeria</option>
                            <option>GTBank</option>
                            <option>Zenith Bank</option>
                            <option>Access Bank</option>
                        </select>
                    </div>
                    <div>
                        <label class="text-xs text-slate-400 mb-2 block">Account Number</label>
                        <input type="text" placeholder="10 digit number" class="w-full bg-slate-800 border border-slate-700 rounded-xl px-4 py-3 text-white placeholder-slate-500 focus:outline-none focus:border-blue-500">
                    </div>
                    <div>
                        <label class="text-xs text-slate-400 mb-2 block">Amount</label>
                        <div class="relative">
                            <span class="absolute left-4 top-1/2 -translate-y-1/2 text-slate-400">₦</span>
                            <input type="number" placeholder="0.00" class="w-full bg-slate-800 border border-slate-700 rounded-xl pl-10 pr-4 py-3 text-white placeholder-slate-500 focus:outline-none focus:border-blue-500">
                        </div>
                    </div>
                    <button onclick="processTransfer()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-4 rounded-xl mt-4 transition-colors">
                        Continue
                    </button>
                </div>
            </div>
        </div>

        <!-- Toast Notification -->
        <div id="toast" class="fixed top-20 left-1/2 -translate-x-1/2 bg-slate-800 border border-slate-700 text-white px-6 py-3 rounded-full shadow-2xl transform -translate-y-20 opacity-0 transition-all duration-300 z-50 flex items-center gap-2">
            <i id="toastIcon" class="fas fa-check-circle text-green-500"></i>
            <span id="toastMessage">Success!</span>
        </div>
    </div>

    <script>
        // State Management
        let currentUser = null;
        let currentPage = 'home';
        let balanceVisible = true;
        let currentTier = 1;
        let chartInstance = null;
        let checkinDone = false;

        // Initialize
        document.addEventListener('DOMContentLoaded', () => {
            generateTasks();
            generateTransactions();
            initChart();
        });

        // Auth Functions
        function initiateLogin() {
            const email = document.getElementById('loginEmail').value;
            const password = document.getElementById('loginPassword').value;
            
            if (!email || !password) {
                showToast('Please fill in all fields', 'error');
                document.getElementById('loginScreen').classList.add('shake');
                setTimeout(() => document.getElementById('loginScreen').classList.remove('shake'), 500);
                return;
            }
            
            document.getElementById('loginScreen').classList.add('hidden');
            document.getElementById('verifyScreen').classList.remove('hidden');
            document.getElementById('verifyScreen').classList.add('animate-fade-in');
            
            // Auto-focus first input
            setTimeout(() => document.querySelectorAll('.code-input')[0].focus(), 100);
        }

        function backToLogin() {
            document.getElementById('verifyScreen').classList.add('hidden');
            document.getElementById('loginScreen').classList.remove('hidden');
        }

        function moveToNext(input, index) {
            if (input.value && index < 5) {
                document.querySelectorAll('.code-input')[index + 1].focus();
            }
        }

        function verifyCode(input) {
            if (input.value) {
                setTimeout(verifyAndLogin, 300);
            }
        }

        function verifyAndLogin() {
            const inputs = document.querySelectorAll('.code-input');
            let code = '';
            inputs.forEach(input => code += input.value);
            
            if (code.length === 6) {
                showToast('Verification successful!', 'success');
                setTimeout(() => {
                    document.getElementById('authContainer').classList.add('hidden');
                    document.getElementById('mainApp').classList.remove('hidden');
                    currentUser = { name: 'John Doe', tier: 1 };
                }, 1000);
            } else {
                showToast('Please enter complete code', 'error');
            }
        }

        function resendCode() {
            showToast('Code resent to your device', 'success');
        }

        function logout() {
            location.reload();
        }

        // Navigation
        function navigateTo(page) {
            // Hide all pages
            document.querySelectorAll('[id^="page"]').forEach(p => {
                p.classList.remove('page-active');
                p.classList.add('page-hidden');
            });
            
            // Show target page
            document.getElementById(`page${page.charAt(0).toUpperCase() + page.slice(1)}`).classList.remove('page-hidden');
            document.getElementById(`page${page.charAt(0).toUpperCase() + page.slice(1)}`).classList.add('page-active');
            
            // Update nav icons
            document.querySelectorAll('.nav-btn').forEach(btn => {
                const icon = btn.querySelector('i');
                const text = btn.querySelector('span');
                if (btn.dataset.page === page) {
                    icon.classList.remove('text-slate-500');
                    icon.classList.add('text-blue-500');
                    text.classList.remove('text-slate-500');
                    text.classList.add('text-blue-500');
                } else {
                    icon.classList.add('text-slate-500');
                    icon.classList.remove('text-blue-500');
                    text.classList.add('text-slate-500');
                    text.classList.remove('text-blue-500');
                }
            });
            
            currentPage = page;
        }

        // Home Functions
        function toggleBalance() {
            const amount = document.getElementById('balanceAmount');
            const icon = document.getElementById('eyeIcon');
            
            if (balanceVisible) {
                amount.textContent = '•••••••';
                icon.classList.remove('fa-eye');
                icon.classList.add('fa-eye-slash');
            } else {
                amount.textContent = '245,800.00';
                icon.classList.remove('fa-eye-slash');
                icon.classList.add('fa-eye');
            }
            balanceVisible = !balanceVisible;
        }

        function toggleScan() {
            document.getElementById('scanModal').classList.remove('hidden');
        }

        function closeScan() {
            document.getElementById('scanModal').classList.add('hidden');
        }

        function showNotifications() {
            showToast('3 new notifications', 'info');
        }

        function showHelp() {
            showToast('Help center coming soon', 'info');
        }

        function checkIn() {
            if (!checkinDone) {
                checkinDone = true;
                document.getElementById('checkinBadge').classList.add('hidden');
                showToast('Daily check-in: +50 coins!', 'success');
            } else {
                showToast('Already checked in today', 'info');
            }
        }

        // Chart
        function initChart() {
            const ctx = document.getElementById('incomeChart').getContext('2d');
            const gradient = ctx.createLinearGradient(0, 0, 0, 200);
            gradient.addColorStop(0, 'rgba(59, 130, 246, 0.3)');
            gradient.addColorStop(1, 'rgba(59, 130, 246, 0)');
            
            chartInstance = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'],
                    datasets: [{
                        label: 'Income',
                        data: [45000, 52000, 48000, 61000, 55000, 72000, 68000],
                        borderColor: '#3b82f6',
                        backgroundColor: gradient,
                        fill: true,
                        tension: 0.4,
                        borderWidth: 2,
                        pointRadius: 0,
                        pointHoverRadius: 6
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { display: false } },
                    scales: {
                        x: { grid: { display: false }, ticks: { color: '#64748b' } },
                        y: { grid: { color: '#1e293b' }, ticks: { color: '#64748b', callback: v => '₦' + v/1000 + 'k' } }
                    }
                }
            });
        }

        function updateChart(period) {
            const btnWeekly = document.getElementById('btnWeekly');
            const btnMonthly = document.getElementById('btnMonthly');
            
            if (period === 'weekly') {
                btnWeekly.classList.add('bg-blue-600', 'text-white');
                btnWeekly.classList.remove('text-slate-400');
                btnMonthly.classList.remove('bg-blue-600', 'text-white');
                btnMonthly.classList.add('text-slate-400');
                chartInstance.data.labels = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'];
                chartInstance.data.datasets[0].data = [45000, 52000, 48000, 61000, 55000, 72000, 68000];
            } else {
                btnMonthly.classList.add('bg-blue-600', 'text-white');
                btnMonthly.classList.remove('text-slate-400');
                btnWeekly.classList.remove('bg-blue-600', 'text-white');
                btnWeekly.classList.add('text-slate-400');
                chartInstance.data.labels = ['Week 1', 'Week 2', 'Week 3', 'Week 4'];
                chartInstance.data.datasets[0].data = [320000, 380000, 410000, 450000];
            }
            chartInstance.update();
        }

        // Transactions
        function generateTransactions() {
            const transactions = [
                { name: 'Netflix Subscription', type: 'debit', amount: 4500, date: 'Today', icon: 'fa-film', color: 'red' },
                { name: 'Salary Deposit', type: 'credit', amount: 350000, date: 'Yesterday', icon: 'fa-briefcase', color: 'green' },
                { name: 'Transfer to Sarah', type: 'debit', amount: 25000, date: 'Yesterday', icon: 'fa-arrow-right', color: 'blue' },
                { name: 'Airtime Purchase', type: 'debit', amount: 1000, date: '2 days ago', icon: 'fa-mobile', color: 'orange' }
            ];
            
            const html = transactions.map(t => `
                <div class="flex items-center justify-between p-3 bg-slate-800/30 rounded-xl hover:bg-slate-800/50 transition-colors cursor-pointer">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 bg-${t.color}-600/20 rounded-full flex items-center justify-center">
                            <i class="fas ${t.icon} text-${t.color}-500"></i>
                        </div>
                        <div>
                            <p class="font-medium text-sm">${t.name}</p>
                            <p class="text-xs text-slate-400">${t.date}</p>
                        </div>
                    </div>
                    <span class="font-semibold ${t.type === 'credit' ? 'text-green-400' : 'text-white'}">
                        ${t.type === 'credit' ? '+' : '-'}₦${t.amount.toLocaleString()}
                    </span>
                </div>
            `).join('');
            
            document.getElementById('transactionList').innerHTML = html;
        }

        function viewAllTransactions() {
            showToast('Full history: Last 90 days', 'info');
        }

        // Rewards
        function generateTasks() {
            const tasks = [
                { title: 'Daily Login', reward: 50, progress: 100, completed: true, icon: 'fa-calendar-check' },
                { title: 'Make a Transfer', reward: 100, progress: 0, completed: false, icon: 'fa-exchange-alt' },
                { title: 'Save ₦5000', reward: 200, progress: 60, completed: false, icon: 'fa-piggy-bank' },
                { title: 'Refer a Friend', reward: 500, progress: 0, completed: false, icon: 'fa-user-plus' },
                { title: 'Check Exchange Rate', reward: 25, progress: 0, completed: false, icon: 'fa-globe' }
            ];
            
            const html = tasks.map(t => `
                <div class="flex items-center justify-between p-3 bg-slate-800/50 rounded-xl ${t.completed ? 'opacity-60' : ''}">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 ${t.completed ? 'bg-green-600/20' : 'bg-blue-600/20'} rounded-full flex items-center justify-center">
                            <i class="fas ${t.icon} ${t.completed ? 'text-green-500' : 'text-blue-500'}"></i>
                        </div>
                        <div>
                            <p class="font-medium text-sm ${t.completed ? 'line-through' : ''}">${t.title}</p>
                            <div class="flex items-center gap-2 mt-1">
                                <div class="w-16 h-1 bg-slate-700 rounded-full">
                                    <div class="h-1 bg-blue-500 rounded-full" style="width: ${t.progress}%"></div>
                                </div>
                                <span class="text-xs text-yellow-500">+${t.reward}</span>
                            </div>
                        </div>
                    </div>
                    ${t.completed ? 
                        '<i class="fas fa-check-circle text-green-500 text-xl"></i>' : 
                        '<button onclick="completeTask(this)" class="px-3 py-1 bg-blue-600 rounded-lg text-xs hover:bg-blue-700 transition-colors">Do</button>'
                    }
                </div>
            `).join('');
            
            document.getElementById('tasksList').innerHTML = html;
        }

        function completeTask(btn) {
            btn.textContent = 'Done!';
            btn.classList.remove('bg-blue-600');
            btn.classList.add('bg-green-600');
            showToast('Task completed! +100 coins', 'success');
            setTimeout(() => generateTasks(), 1000);
        }

        // Cards
        function switchCardView(type) {
            const virtual = document.getElementById('virtualCardView');
            const physical = document.getElementById('physicalCardView');
            const tabVirtual = document.getElementById('tabVirtual');
            const tabPhysical = document.getElementById('tabPhysical');
            
            if (type === 'virtual') {
                virtual.classList.remove('hidden');
                physical.classList.add('hidden');
                tabVirtual.classList.add('bg-blue-600', 'text-white');
                tabVirtual.classList.remove('text-slate-400');
                tabPhysical.classList.remove('bg-blue-600', 'text-white');
                tabPhysical.classList.add('text-slate-400');
            } else {
                virtual.classList.add('hidden');
                physical.classList.remove('hidden');
                tabPhysical.classList.add('bg-blue-600', 'text-white');
                tabPhysical.classList.remove('text-slate-400');
                tabVirtual.classList.remove('bg-blue-600', 'text-white');
                tabVirtual.classList.add('text-slate-400');
            }
        }

        function flipCard(card) {
            card.style.transform = card.style.transform === 'rotateY(180deg)' ? 'rotateY(0deg)' : 'rotateY(180deg)';
        }

        // Me Page
        function upgradeTier() {
            if (currentTier < 3) {
                currentTier++;
                const badge = document.getElementById('tierBadge');
                const text = badge.querySelector('span');
                const icon = badge.querySelector('i');
                
                if (currentTier === 2) {
                    badge.classList.remove('tier-badge');
                    badge.classList.add('gold');
                    text.textContent = 'Tier 2';
                    icon.classList.remove('text-slate-700');
                    icon.classList.add('text-yellow-700');
                    showToast('Upgraded to Tier 2! Limit increased', 'success');
                } else if (currentTier === 3) {
                    badge.classList.remove('gold');
                    badge.classList.add('tier-badge', 'platinum');
                    text.textContent = 'Tier 3';
                    icon.classList.remove('text-yellow-700');
                    icon.classList.add('text-slate-600');
                    showToast('Maximum Tier reached!', 'success');
                }
            }
        }

        function shareApp() {
            if (navigator.share) {
                navigator.share({
                    title: 'ALTECH-PRO Banking',
                    text: 'Join me on ALTECH-PRO for secure banking!',
                    url: window.location.href
                });
            } else {
                showToast('Link copied to clipboard!', 'success');
            }
        }

        function showCustomerService() {
            const phone = '07044111791';
            const whatsapp = '2347044111791'; // Hidden number
            
            if (confirm(`Call Customer Service?\n${phone}\n\nClick OK to call, Cancel for WhatsApp`)) {
                window.location.href = `tel:${phone}`;
            } else {
                window.location.href = `https://wa.me/${whatsapp}`;
            }
        }

        function rateApp() {
            showToast('Thank you for rating us 5 stars!', 'success');
        }

        function toggle2FA() {
            showToast('2FA settings updated', 'success');
        }

        // Modals
        function showTransferModal() {
            document.getElementById('transferModal').classList.remove('hidden');
        }

        function showWithdrawModal() {
            showToast('Withdrawal feature: Coming soon', 'info');
        }

        function showAirtimeModal() {
            showToast('Airtime purchase: Select network', 'info');
        }

        function showDataModal() {
            showToast('Data purchase: Select bundle', 'info');
        }

        function closeModal(id) {
            document.getElementById(id).classList.add('hidden');
        }

        function processTransfer() {
            closeModal('transferModal');
            showToast('Transfer successful!', 'success');
            generateTransactions();
        }

        function showSavingsDetail(type) {
            const names = { targets: 'Savings Targets', safebox: 'SafeBox', fixed: 'Fixed Deposit', spendsave: 'Spend & Save' };
            showToast(`${names[type]}: Auto-saving active`, 'info');
        }

        // Toast System
        function showToast(message, type = 'info') {
            const toast = document.getElementById('toast');
            const icon = document.getElementById('toastIcon');
            const msg = document.getElementById('toastMessage');
            
            msg.textContent = message;
            
            if (type === 'success') {
                icon.className = 'fas fa-check-circle text-green-500';
            } else if (type === 'error') {
                icon.className = 'fas fa-exclamation-circle text-red-500';
            } else {
                icon.className = 'fas fa-info-circle text-blue-500';
            }
            
            toast.classList.remove('-translate-y-20', 'opacity-0');
            
            setTimeout(() => {
                toast.classList.add('-translate-y-20', 'opacity-0');
            }, 3000);
        }

        // Close modals on outside click
        window.onclick = function(event) {
            if (event.target.id === 'transferModal') {
                closeModal('transferModal');
            }
        }
    </script>
</body>
</html>
