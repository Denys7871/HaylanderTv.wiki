`<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HaylanderTV</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');
        
        .among-us-font {
            font-family: 'Press Start 2P', cursive;
        }
        
        .crewmate {
            position: relative;
            width: 150px;
            height: 200px;
            background-color: #ff5e5e;
            border-radius: 60% 60% 50% 50% / 70% 70% 30% 30%;
            box-shadow: 0 0 20px rgba(255, 94, 94, 0.7);
        }
        
        .crewmate::before {
            content: '';
            position: absolute;
            top: 30px;
            left: 50%;
            transform: translateX(-50%);
            width: 120px;
            height: 120px;
            background-color: #ff5e5e;
            border-radius: 50%;
            z-index: -1;
        }
        
        .crewmate::after {
            content: '';
            position: absolute;
            bottom: -20px;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 40px;
            background-color: #ff5e5e;
            border-radius: 50%;
            z-index: -2;
        }
        
        .visor {
            position: absolute;
            top: 50px;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 40px;
            background-color: #5eccff;
            border-radius: 20px;
            box-shadow: 0 0 15px rgba(94, 204, 255, 0.7);
        }
        
        .backpack {
            position: absolute;
            top: 70px;
            right: -20px;
            width: 40px;
            height: 60px;
            background-color: #ff5e5e;
            border-radius: 10px;
        }
        
        .pulse {
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0% {
                box-shadow: 0 0 0 0 rgba(255, 94, 94, 0.7);
            }
            70% {
                box-shadow: 0 0 0 15px rgba(255, 94, 94, 0);
            }
            100% {
                box-shadow: 0 0 0 0 rgba(255, 94, 94, 0);
            }
        }
        
        .price-card {
            transition: all 0.3s ease;
        }
        
        .price-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
        }
    </style>
</head>
<body class="bg-gray-900 text-white min-h-screen">
    <div class="container mx-auto px-4 py-8">
        <!-- Header with Among Us character -->
        <header class="flex flex-col items-center justify-center mb-12">
            <div class="crewmate pulse mb-6 relative">
                <div class="visor"></div>
                <div class="backpack"></div>
            </div>
            <h1 class="among-us-font text-4xl md:text-6xl text-center mb-8 text-red-400">
                HAYLANDER<span class="text-blue-400">TV</span>
            </h1>
        </header>
        
        <!-- Quick Access Links -->
        <div class="grid grid-cols-2 md:grid-cols-4 gap-4 mb-16">
            <a href="https://chat.whatsapp.com/KgRnHDWgGbXL1CaiYTH1iS" target="_blank" class="bg-green-600 hover:bg-green-700 rounded-lg p-4 flex flex-col items-center justify-center transition-all duration-300 transform hover:scale-105">
                <i class="fab fa-whatsapp text-4xl mb-2"></i>
                <span class="font-bold">WhatsApp</span>
            </a>
            <a href="https://discord.gg/haylander" target="_blank" class="bg-indigo-600 hover:bg-indigo-700 rounded-lg p-4 flex flex-col items-center justify-center transition-all duration-300 transform hover:scale-105">
                <i class="fab fa-discord text-4xl mb-2"></i>
                <span class="font-bold">Discord</span>
            </a>
            <a href="https://www.instagram.com/haylandertv?igsh=MXAwMWVzZWw5Zm5pbw==" target="_blank" class="bg-pink-600 hover:bg-pink-700 rounded-lg p-4 flex flex-col items-center justify-center transition-all duration-300 transform hover:scale-105">
                <i class="fab fa-instagram text-4xl mb-2"></i>
                <span class="font-bold">Instagram</span>
            </a>
            <a href="https://livepix.gg/hay" target="_blank" class="bg-purple-600 hover:bg-purple-700 rounded-lg p-4 flex flex-col items-center justify-center transition-all duration-300 transform hover:scale-105">
                <i class="fas fa-gem text-4xl mb-2"></i>
                <span class="font-bold">LivePix</span>
            </a>
        </div>
        
        <!-- Pricing Table -->
        <section class="mb-16">
            <h2 class="among-us-font text-3xl text-center mb-8 text-yellow-300">TABELA DE PREÇOS</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-6">
                <div class="price-card bg-gray-800 rounded-xl p-6 text-center border-2 border-red-500">
                    <h3 class="among-us-font text-xl mb-4">FURA FILA</h3>
                    <p class="text-3xl font-bold text-red-400">5R$</p>
                </div>
                <div class="price-card bg-gray-800 rounded-xl p-6 text-center border-2 border-blue-500">
                    <h3 class="among-us-font text-xl mb-4">VOUCHER</h3>
                    <p class="text-3xl font-bold text-blue-400">15R$</p>
                </div>
                <div class="price-card bg-gray-800 rounded-xl p-6 text-center border-2 border-green-500">
                    <h3 class="among-us-font text-xl mb-4">TROLAGEM</h3>
                    <p class="text-3xl font-bold text-green-400">15R$</p>
                </div>
                <div class="price-card bg-gray-800 rounded-xl p-6 text-center border-2 border-purple-500">
                    <h3 class="among-us-font text-xl mb-4">VIP</h3>
                    <p class="text-3xl font-bold text-purple-400">20R$</p>
                </div>
                <div class="price-card bg-gray-800 rounded-xl p-6 text-center border-2 border-yellow-500">
                    <h3 class="among-us-font text-xl mb-4">VOUCHER DIÁRIO</h3>
                    <p class="text-3xl font-bold text-yellow-400">50R$</p>
                </div>
            </div>
        </section>
        
        <!-- Live Schedule -->
        <section class="bg-gray-800 rounded-xl p-8 max-w-3xl mx-auto border-2 border-pink-500">
            <div class="flex flex-col md:flex-row items-center justify-center">
                <div class="mb-4 md:mb-0 md:mr-8">
                    <i class="fas fa-broadcast-tower text-5xl text-pink-400"></i>
                </div>
                <div class="text-center md:text-left">
                    <h2 class="among-us-font text-2xl mb-2 text-pink-300">AO VIVO TODOS OS DIAS</h2>
                    <p class="text-xl font-bold">
                        <i class="fab fa-tiktok mr-2"></i> TikTok às 17:30 (Horário de Brasília)
                    </p>
                </div>
            </div>
        </section>
        
        <!-- Footer -->
        <footer class="mt-16 text-center text-gray-400 text-sm">
            <p>© 2023 HaylanderTV - Todos os direitos reservados</p>
        </footer>
    </div>
</body>
</html>
***
`[Haylandertv](HTTPS://HaylanderTVsite)