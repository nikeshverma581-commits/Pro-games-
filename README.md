<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="theme-color" content="#0f172a">
    <title>ProGames App</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body { font-family: 'Inter', sans-serif; background-color: #0f172a; color: white; -webkit-tap-highlight-color: transparent; user-select: none; overscroll-behavior-y: none; }
        
        /* Custom Animations */
        @keyframes fly {
            0% { transform: translate(0, 100px) scale(0.5); opacity: 0; }
            100% { transform: translate(100px, -50px) scale(1); opacity: 1; }
        }
        
        @keyframes slotSpin {
            0% { transform: translateY(0); }
            100% { transform: translateY(-500px); } 
        }
        
        .slot-spinning .reel-container {
            animation: slotSpin 0.2s linear infinite;
        }

        .nav-item.active { color: #fbbf24; }
        .nav-item.active i { transform: translateY(-2px); }
        
        .dice-face {
            width: 50px; height: 50px; background: white; border-radius: 8px; color: black;
            display: flex; align-items: center; justify-content: center; font-size: 28px;
            box-shadow: inset 0 0 10px rgba(0,0,0,0.2);
            transition: transform 0.3s;
        }

        /* Hide scrollbar */
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        
        .game-card { transition: transform 0.1s; }
        .game-card:active { transform: scale(0.95); }

        /* Toast Notification */
        #toast {
            visibility: hidden; min-width: 250px; background-color: #333; color: #fff; text-align: center;
            border-radius: 8px; padding: 16px; position: fixed; z-index: 100; left: 50%; bottom: 80px;
            transform: translateX(-50%); font-size: 14px; box-shadow: 0 4px 12px rgba(0,0,0,0.5);
        }
        #toast.show { visibility: visible; animation: fadein 0.5s, fadeout 0.5s 2.5s; }
        
        @keyframes fadein { from {bottom: 0; opacity: 0;} to {bottom: 80px; opacity: 1;} }
        @keyframes fadeout { from {bottom: 80px; opacity: 1;} to {bottom: 0; opacity: 0;} }
        
        @keyframes slideIn { from {transform: translateX(100%);} to {transform: translateX(0);} }

        /* Auth Screen Specific */
        .auth-bg {
            background: radial-gradient(circle at top right, #fbbf24 0%, transparent 20%),
                        radial-gradient(circle at bottom left, #4f46e5 0%, transparent 20%),
                        #0f172a;
        }

        /* ProGames Logo DP Style */
        .progames-dp {
            background: linear-gradient(135deg, #fbbf24 0%, #d97706 100%);
            box-shadow: 0 0 20px rgba(251, 191, 36, 0.4), inset 0 2px 5px rgba(255, 255, 255, 0.4);
            border: 2px solid #fff;
            position: relative;
            overflow: hidden;
        }
        .progames-dp::after {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(transparent, rgba(255,255,255,0.3), transparent);
            transform: rotate(45deg);
            animation: shine 3s infinite;
        }
        @keyframes shine {
            0% { transform: rotate(45deg) translateY(-100%); }
            100% { transform: rotate(45deg) translateY(100%); }
        }
    </style>
</head>
<body class="h-screen flex flex-col overflow-hidden bg-slate-900 text-white">

    <!-- ================= AUTH INTERFACE (Login/Register) ================= -->
    <div id="auth-interface" class="h-full flex flex-col items-center justify-center p-6 auth-bg relative z-50">
        
        <!-- Logo Animation -->
        <div class="mb-10 text-center animate-[fadeIn_1s]">
            <!-- Updated ProGames DP Logo -->
            <div class="w-24 h-24 rounded-2xl progames-dp flex items-center justify-center mx-auto mb-4 transform rotate-3 hover:rotate-0 transition-transform duration-500 shadow-2xl">
                <span class="font-black text-5xl text-slate-900 drop-shadow-sm italic pr-1">P</span>
            </div>
            <h1 class="font-bold text-3xl text-white tracking-wider drop-shadow-lg">ProGames</h1>
            <p class="text-slate-400 text-sm mt-1 font-medium tracking-wide">Play & Win Big Daily</p>
        </div>

        <!-- Login Form -->
        <div id="view-login" class="w-full max-w-sm bg-slate-800/80 backdrop-blur-md p-6 rounded-2xl border border-slate-700 shadow-xl animate-[fadeIn_0.5s]">
            <h2 class="text-xl font-bold mb-6 text-center">Login to your Account</h2>
            
            <div class="space-y-4">
                <div>
                    <label class="text-xs text-slate-400 ml-1">Phone Number</label>
                    <div class="flex items-center bg-slate-900 border border-slate-600 rounded-xl px-3 mt-1 focus-within:border-yellow-400 transition-colors">
                        <i class="fas fa-mobile-alt text-slate-500"></i>
                        <span class="ml-2 text-slate-500 border-r border-slate-600 pr-2">+91</span>
                        <input type="number" id="login-phone" class="w-full bg-transparent p-3 text-white focus:outline-none" placeholder="Enter Phone Number">
                    </div>
                </div>
                
                <div>
                    <label class="text-xs text-slate-400 ml-1">Password</label>
                    <div class="flex items-center bg-slate-900 border border-slate-600 rounded-xl px-3 mt-1 focus-within:border-yellow-400 transition-colors">
                        <i class="fas fa-lock text-slate-500"></i>
                        <input type="password" id="login-pass" class="w-full bg-transparent p-3 text-white focus:outline-none" placeholder="Enter Password">
                    </div>
                </div>

                <div class="text-right">
                    <button onclick="toggleAuthView('forgot')" class="text-xs text-yellow-500 hover:text-yellow-400 font-bold">Forgot Password?</button>
                </div>

                <button onclick="handleLogin()" class="w-full bg-gradient-to-r from-yellow-500 to-yellow-600 text-slate-900 font-bold py-3.5 rounded-xl shadow-lg shadow-yellow-500/20 active:scale-95 transition-transform">
                    LOG IN
                </button>

                <div class="text-center text-sm text-slate-400 mt-4">
                    Don't have an account? <button onclick="toggleAuthView('register')" class="text-white font-bold underline decoration-yellow-500 decoration-2 underline-offset-4">Register</button>
                </div>
            </div>
        </div>

        <!-- Forgot Password / OTP Reset Form -->
        <div id="view-forgot" class="hidden w-full max-w-sm bg-slate-800/80 backdrop-blur-md p-6 rounded-2xl border border-slate-700 shadow-xl animate-[fadeIn_0.5s]">
            <h2 class="text-xl font-bold mb-2 text-center">Reset Password</h2>
            <p class="text-xs text-slate-400 text-center mb-6">Verify your mobile number to set a new password.</p>
            
            <div class="space-y-4">
                <!-- Step 1: Phone Input -->
                <div id="reset-step-1">
                    <label class="text-xs text-slate-400 ml-1">Registered Phone Number</label>
                    <div class="flex items-center bg-slate-900 border border-slate-600 rounded-xl px-3 mt-1 mb-4">
                        <span class="text-slate-500 pr-2">+91</span>
                        <input type="number" id="reset-phone" class="w-full bg-transparent p-3 text-white focus:outline-none" placeholder="Enter Phone Number">
                    </div>
                    <button onclick="sendResetOTP()" class="w-full bg-blue-600 text-white font-bold py-3 rounded-xl shadow-lg active:scale-95 transition-transform">
                        SEND OTP
                    </button>
                </div>

                <!-- Step 2: OTP & New Password (Hidden initially) -->
                <div id="reset-step-2" class="hidden space-y-4 animate-[fadeIn_0.5s]">
                    <div class="bg-blue-500/10 border border-blue-500/30 p-3 rounded-lg text-center">
                        <p class="text-xs text-blue-300">OTP Sent successfully!</p>
                    </div>
                    
                    <div>
                        <label class="text-xs text-slate-400 ml-1">Enter OTP</label>
                        <input type="number" id="reset-otp" class="w-full bg-slate-900 border border-slate-600 rounded-xl p-3 mt-1 text-white text-center tracking-widest font-mono font-bold focus:border-yellow-400 focus:outline-none" placeholder="XXXX">
                    </div>

                    <div>
                        <label class="text-xs text-slate-400 ml-1">New Password</label>
                        <div class="flex items-center bg-slate-900 border border-slate-600 rounded-xl px-3 mt-1">
                            <i class="fas fa-key text-slate-500"></i>
                            <input type="password" id="reset-new-pass" class="w-full bg-transparent p-3 text-white focus:outline-none" placeholder="Set New Password">
                        </div>
                    </div>

                    <button onclick="verifyAndResetPassword()" class="w-full bg-green-500 text-slate-900 font-bold py-3 rounded-xl shadow-lg active:scale-95 transition-transform">
                        CHANGE PASSWORD
                    </button>
                </div>

                <div class="text-center text-sm text-slate-400 mt-4 border-t border-slate-700 pt-4">
                    <button onclick="toggleAuthView('login')" class="text-white hover:text-yellow-400 flex items-center justify-center gap-2 mx-auto">
                        <i class="fas fa-arrow-left text-xs"></i> Back to Login
                    </button>
                </div>
            </div>
        </div>

        <!-- Register Form -->
        <div id="view-register" class="hidden w-full max-w-sm bg-slate-800/80 backdrop-blur-md p-6 rounded-2xl border border-slate-700 shadow-xl animate-[fadeIn_0.5s]">
            <h2 class="text-xl font-bold mb-6 text-center">Create New Account</h2>
            
            <div class="space-y-4">
                <div>
                    <label class="text-xs text-slate-400 ml-1">Phone Number</label>
                    <div class="flex items-center bg-slate-900 border border-slate-600 rounded-xl px-3 mt-1">
                        <span class="text-slate-500 pr-2">+91</span>
                        <input type="number" id="reg-phone" class="w-full bg-transparent p-3 text-white focus:outline-none" placeholder="Enter Phone Number">
                    </div>
                </div>
                
                <div>
                    <label class="text-xs text-slate-400 ml-1">Set Password</label>
                    <div class="flex items-center bg-slate-900 border border-slate-600 rounded-xl px-3 mt-1">
                        <i class="fas fa-lock text-slate-500"></i>
                        <input type="password" id="reg-pass" class="w-full bg-transparent p-3 text-white focus:outline-none" placeholder="Create Password">
                    </div>
                </div>

                <div>
                    <label class="text-xs text-slate-400 ml-1">Invite Code (Optional)</label>
                    <div class="flex items-center bg-slate-900 border border-slate-600 rounded-xl px-3 mt-1">
                        <i class="fas fa-gift text-slate-500"></i>
                        <input type="text" id="reg-code" class="w-full bg-transparent p-3 text-white focus:outline-none" placeholder="Enter Invite Code">
                    </div>
                </div>

                <button onclick="handleRegister()" class="w-full bg-gradient-to-r from-blue-600 to-indigo-600 text-white font-bold py-3.5 rounded-xl shadow-lg shadow-blue-500/20 active:scale-95 transition-transform mt-2">
                    REGISTER
                </button>

                <div class="text-center text-sm text-slate-400 mt-4">
                    Already have an account? <button onclick="toggleAuthView('login')" class="text-white font-bold underline decoration-blue-500 decoration-2 underline-offset-4">Log In</button>
                </div>
            </div>
        </div>

    </div>

    <!-- ================= MAIN APP INTERFACE (Hidden by default) ================= -->
    <div id="app-interface" class="hidden h-full flex flex-col">
        
        <!-- Header (Shared) -->
        <header class="bg-slate-800 p-4 shadow-lg flex justify-between items-center z-20 shrink-0 border-b border-slate-700">
            <div class="flex items-center gap-3" onclick="switchTab('home')">
                <!-- Small Header DP -->
                <div class="w-9 h-9 rounded-lg progames-dp flex items-center justify-center">
                    <span class="font-black text-lg text-slate-900">P</span>
                </div>
                <h1 class="font-bold text-lg text-yellow-400 tracking-wider">ProGames</h1>
            </div>
            <div class="bg-slate-900 px-3 py-1.5 rounded-full flex items-center gap-2 border border-slate-700 shadow-inner">
                <i class="fas fa-wallet text-green-400 text-sm"></i>
                <span id="header-balance" class="font-mono font-bold text-sm">₹0.00</span>
                <button onclick="openWallet()" class="bg-blue-600 text-[10px] px-2 py-1 rounded hover:bg-blue-500 font-bold tracking-wide">ADD</button>
            </div>
        </header>

        <!-- Main Content Area -->
        <main id="main-container" class="flex-1 overflow-y-auto no-scrollbar relative pb-20">
            
            <!-- ================= HOME PAGE ================= -->
            <div id="page-home" class="p-4 space-y-6 animate-[fadeIn_0.3s] tab-content">
                <!-- Banner -->
                <div class="w-full h-44 bg-gradient-to-r from-indigo-600 to-purple-700 rounded-2xl flex items-center justify-center shadow-lg relative overflow-hidden group">
                    <div class="absolute inset-0 opacity-20 bg-[url('https://www.transparenttextures.com/patterns/cubes.png')]"></div>
                    <div class="absolute -bottom-10 -right-10 w-32 h-32 bg-yellow-400 rounded-full blur-3xl opacity-20"></div>
                    <div class="text-center z-10">
                        <h2 class="text-3xl font-bold text-white mb-1 drop-shadow-md">Join & Win Big</h2>
                        <p class="text-indigo-100 text-sm bg-white/10 px-3 py-1 rounded-full inline-block backdrop-blur-sm">Daily Rewards & Bonuses</p>
                        <button onclick="openWallet()" class="mt-3 bg-yellow-400 text-slate-900 px-4 py-2 rounded-lg font-bold text-sm hover:bg-yellow-300 shadow-lg shadow-yellow-400/20">Deposit Now</button>
                    </div>
                </div>

                <!-- Games Grid -->
                <div>
                    <h3 class="text-slate-400 font-bold mb-3 flex items-center gap-2 text-sm uppercase tracking-wider">
                        <i class="fas fa-fire text-orange-500"></i> Popular Games
                    </h3>
                    <div class="grid grid-cols-2 gap-4">
                        <!-- Win Go -->
                        <div onclick="openGame('Win Go', 'color')" class="game-card bg-slate-800 p-4 rounded-2xl border border-slate-700 shadow-lg relative group cursor-pointer hover:border-green-500/50">
                            <div class="absolute top-0 right-0 bg-red-500 text-[10px] px-2 py-1 rounded-bl-lg rounded-tr-xl text-white font-bold shadow-md">HOT</div>
                            <div class="h-20 mb-3 flex items-center justify-center text-5xl text-green-400 drop-shadow-lg">
                                <i class="fas fa-chart-pie"></i>
                            </div>
                            <h4 class="font-bold text-center text-lg">Win Go</h4>
                            <p class="text-xs text-slate-500 text-center">Color Prediction</p>
                        </div>

                        <!-- Aviator -->
                        <div onclick="openGame('Aviator', 'aviator')" class="game-card bg-slate-800 p-4 rounded-2xl border border-slate-700 shadow-lg cursor-pointer hover:border-red-500/50">
                            <div class="h-20 mb-3 flex items-center justify-center text-5xl text-red-500 drop-shadow-lg transform -rotate-12">
                                <i class="fas fa-plane-departure"></i>
                            </div>
                            <h4 class="font-bold text-center text-lg">Aviator</h4>
                            <p class="text-xs text-slate-500 text-center">Crash Game</p>
                        </div>

                        <!-- Slots -->
                        <div onclick="openGame('Lucky 777', 'slots')" class="game-card bg-slate-800 p-4 rounded-2xl border border-slate-700 shadow-lg cursor-pointer hover:border-yellow-500/50">
                            <div class="h-20 mb-3 flex items-center justify-center text-5xl text-yellow-400 drop-shadow-lg">
                                <i class="fas fa-gem"></i>
                            </div>
                            <h4 class="font-bold text-center text-lg">Lucky 777</h4>
                            <p class="text-xs text-slate-500 text-center">Slots Machine</p>
                        </div>

                        <!-- K3 / Dice -->
                        <div onclick="openGame('K3 Lotre', 'dice')" class="game-card bg-slate-800 p-4 rounded-2xl border border-slate-700 shadow-lg cursor-pointer hover:border-blue-500/50">
                            <div class="h-20 mb-3 flex items-center justify-center text-5xl text-blue-400 drop-shadow-lg">
                                <i class="fas fa-dice"></i>
                            </div>
                            <h4 class="font-bold text-center text-lg">K3 Lotre</h4>
                            <p class="text-xs text-slate-500 text-center">Dice Roll</p>
                        </div>
                    </div>
                </div>
                
                <!-- Live Winners Ticker -->
                <div class="bg-slate-800/50 rounded-lg p-3 border border-slate-700/50">
                    <div class="flex items-center gap-2 mb-2">
                        <div class="w-2 h-2 bg-green-500 rounded-full animate-pulse"></div>
                        <span class="text-xs text-slate-400 uppercase font-bold">Live Wins</span>
                    </div>
                    <div class="space-y-2 text-xs" id="live-wins">
                        <!-- JS populated -->
                    </div>
                </div>
            </div>

            <!-- ================= ACTIVITY PAGE ================= -->
            <div id="page-activity" class="p-4 space-y-6 hidden tab-content animate-[fadeIn_0.3s]">
                <h2 class="text-2xl font-bold mb-4">Activity Center</h2>
                
                <!-- Daily Check-in -->
                <div class="bg-gradient-to-r from-orange-500 to-red-500 rounded-2xl p-6 shadow-lg relative overflow-hidden">
                    <div class="absolute right-0 bottom-0 text-9xl opacity-20 rotate-12 -mr-6 -mb-6">
                        <i class="fas fa-calendar-check"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-1">Daily Check-in</h3>
                    <p 
