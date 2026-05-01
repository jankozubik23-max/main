# main<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SGW VECTOR-2026 | Plánovaná Skutečnost</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@300;500;700&display=swap" rel="stylesheet">
    <style>
        body {
            background-color: #000a00;
            color: #00ff00;
            font-family: 'Fira Code', monospace;
        }
        .matrix-bg {
            background: linear-gradient(rgba(0, 20, 0, 0.9), rgba(0, 10, 0, 0.9)), 
                        url('https://www.transparenttextures.com/patterns/carbon-fibre.png');
        }
        .glow {
            text-shadow: 0 0 10px #00ff00, 0 0 20px #00ff00;
        }
        .border-glow {
            border: 1px solid #00ff00;
            box-shadow: 0 0 15px rgba(0, 255, 0, 0.2);
        }
        .terminal-header {
            background-color: #002200;
            border-bottom: 1px solid #00ff00;
        }
        @keyframes scanline {
            0% { transform: translateY(-100%); }
            100% { transform: translateY(100%); }
        }
        .scanline {
            width: 100%;
            height: 2px;
            background: rgba(0, 255, 0, 0.1);
            position: fixed;
            top: 0;
            left: 0;
            animation: scanline 8s linear infinite;
            pointer-events: none;
        }
    </style>
</head>
<body class="matrix-bg">
    <div class="scanline"></div>

    <!-- Navigation -->
    <nav class="p-6 flex justify-between items-center border-b border-green-900 bg-black bg-opacity-50">
        <div class="text-2xl font-bold glow">SGW VECTOR-2026</div>
        <div class="space-x-6 text-sm uppercase">
            <a href="#about" class="hover:text-white">Protokol</a>
            <a href="#board" class="hover:text-white">Board</a>
            <a href="#legal" class="hover:text-white">Licence</a>
            <a href="#" class="border border-green-500 px-4 py-2 hover:bg-green-500 hover:text-black transition">Stáhnout APK</a>
        </div>
    </nav>

    <!-- Hero Section -->
    <header class="py-20 px-6 text-center">
        <h1 class="text-5xl md:text-7xl font-bold mb-4 glow">PLÁNOVANÁ SKUTEČNOST</h1>
        <p class="text-xl md:text-2xl text-cyan-400 mb-8 uppercase tracking-widest">Sovereign Financial Ecosystem</p>
        <div class="max-w-3xl mx-auto border-glow p-4 bg-black bg-opacity-80 rounded-lg">
            <code class="text-sm">
                [SYSTEM]: Genesis Block Anchored... OK<br>
                [SAURON]: Master Anchor Verified... OK<br>
                [VECTOR]: Semantic Tunnel Active... OK
            </code>
        </div>
    </header>

    <!-- Corporate Structure -->
    <section id="legal" class="py-16 px-6 max-w-6xl mx-auto grid md:grid-cols-2 gap-8">
        <div class="border-glow p-8 bg-black bg-opacity-60 rounded-xl">
            <h2 class="text-2xl font-bold mb-6 border-b border-green-500 pb-2">EXEKUTIVNÍ VEDENÍ</h2>
            <div class="space-y-4">
                <div>
                    <span class="text-gray-400 uppercase text-xs block">Svrchovaný Majitel & Architekt</span>
                    <span class="text-xl font-bold text-white">Jan Kozubík</span>
                </div>
                <div>
                    <span class="text-gray-400 uppercase text-xs block">Provozní Ředitel (Director)</span>
                    <span class="text-xl font-bold text-white">Roman Kozubík</span>
                </div>
                <div>
                    <span class="text-gray-400 uppercase text-xs block">Právní Štít (IČO / DIČ)</span>
                    <span class="text-green-400 font-mono">13654942 / CZ6103232047</span>
                </div>
            </div>
        </div>

        <div class="border-glow p-8 bg-black bg-opacity-60 rounded-xl">
            <h2 class="text-2xl font-bold mb-6 border-b border-green-500 pb-2">OFICIÁLNÍ CERTIFIKACE</h2>
            <div class="space-y-4 text-sm font-mono">
                <div class="flex justify-between">
                    <span>Fintech Harbour:</span>
                    <span class="text-white">FH-LICENSE-VEC-2026-STABLE</span>
                </div>
                <div class="flex justify-between">
                    <span>VASP Registry:</span>
                    <span class="text-white">VASP-CZ-2026-SGW</span>
                </div>
                <div class="flex justify-between">
                    <span>Financial Release:</span>
                    <span class="text-white">GOOG-FIN-99283-AX</span>
                </div>
                <div class="flex justify-between">
                    <span>System Integrity:</span>
                    <span class="text-cyan-400">SAURON-COMPLIANT</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Asset Board (Live Status) -->
    <section id="board" class="py-16 px-6 bg-black bg-opacity-40">
        <div class="max-w-6xl mx-auto">
            <h2 class="text-3xl font-bold mb-10 text-center">VISIONVAULT ASSET BOARD</h2>
            <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-4">
                <div class="border-glow p-4 text-center">
                    <span class="block text-xs text-gray-400">CZK FIAT</span>
                    <span class="text-xl font-bold text-yellow-500">948 000</span>
                </div>
                <div class="border-glow p-4 text-center">
                    <span class="block text-xs text-gray-400">ETH</span>
                    <span class="text-xl font-bold text-white">12.40</span>
                </div>
                <div class="border-glow p-4 text-center">
                    <span class="block text-xs text-gray-400">USDT</span>
                    <span class="text-xl font-bold text-white">4 250</span>
                </div>
                <div class="border-glow p-4 text-center">
                    <span class="block text-xs text-gray-400">LTC</span>
                    <span class="text-xl font-bold text-white">45.80</span>
                </div>
                <div class="border-glow p-4 text-center">
                    <span class="block text-xs text-gray-400">SGW-BTC</span>
                    <span class="text-xl font-bold text-cyan-400">1 000</span>
                </div>
                <div class="border-glow p-4 text-center">
                    <span class="block text-xs text-gray-400">STATUS</span>
                    <span class="text-xl font-bold text-green-500">ONLINE</span>
                </div>
            </div>
        </div>
    </section>

    <!-- White Paper Summary -->
    <section id="about" class="py-16 px-6 max-w-4xl mx-auto">
        <h2 class="text-3xl font-bold mb-8 border-l-4 border-green-500 pl-4">WHITE PAPER v2.0</h2>
        <div class="space-y-6 text-gray-300 leading-relaxed">
            <p>
                <strong class="text-green-500 uppercase">Monolitické Jádro:</strong> 
                Systém operující v nestálé paměti (RAM) s fragmentací 2048. Nulová digitální stopa, absolutní bezpečnost.
            </p>
            <p>
                <strong class="text-green-500 uppercase">Sémantický Tunel VECTOR:</strong> 
                Přímé finanční vypořádání (DUE: IMMEDIATE) bez prostředníků. Podpora pro Google Pay Stealth bránu.
            </p>
            <p>
                <strong class="text-green-500 uppercase">Dividendový Protokol:</strong> 
                Půlroční redistribuce zisku mezi Architekta, Ředitele a infrastrukturní fondy Google/Apple.
            </p>
        </div>
        <div class="mt-12 text-center">
            <button class="bg-green-600 text-black font-bold px-10 py-4 text-xl hover:bg-white transition duration-300 rounded shadow-lg glow">
                ZÍSKAT PŘÍSTUPOVÝ KLÍČ
            </button>
        </div>
    </section>

    <!-- Footer -->
    <footer class="py-12 border-t border-green-900 text-center text-xs text-gray-500">
        <p>&copy; 2026 SGW VECTOR. Všechna práva vyhrazena Architektovi Zero (Jan Kozubík).</p>
        <p class="mt-2">Licensed under Fintech Harbour Protocol | SAURON EYE MONITORING ACTIVE</p>
    </footer>
</body>
</html>
