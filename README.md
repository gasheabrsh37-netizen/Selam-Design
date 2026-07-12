# Selam-Design
<html lang="am">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Selam Design - ሰላም ዲዛይን</title>
    <!-- Tailwind CSS for Modern Styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts (Habesha Aesthetic Vibes) -->
    <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+Ethiopic:wght@300;400;700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Poppins', 'Noto Serif Ethiopic', sans-serif;
        }
        .cultural-bg {
            background-color: #fdfbf7;
        }
    </style>
</head>
<body class="cultural-bg text-gray-800 antialiased">

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md shadow-sm border-b border-amber-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
            <div class="flex flex-col">
                <span class="text-2xl font-bold tracking-wider text-amber-900">SELAM</span>
                <span class="text-xs tracking-[0.2em] text-amber-600 -mt-1 font-semibold">DESIGN • ሰላም ዲዛይን</span>
            </div>
            <nav class="hidden md:flex space-x-8 text-sm font-medium text-gray-600">
                <a href="#home" class="hover:text-amber-700 transition">ዋና ገጽ</a>
                <a href="#gallery" class="hover:text-amber-700 transition">የስራዎች ማዕከስ (ጋለሪ)</a>
                <a href="#about" class="hover:text-amber-700 transition">ስለ እኛ</a>
                <a href="#contact" class="hover:text-amber-700 transition">አድራሻ</a>
            </nav>
            <a href="#gallery" class="bg-amber-800 text-white px-5 py-2.5 rounded-full text-sm font-medium hover:bg-amber-900 transition shadow-md shadow-amber-900/10">
                አሁን እዘዝ (Order Now)
            </a>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="home" class="relative overflow-hidden bg-gradient-to-b from-amber-50/50 to-transparent py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
                <span class="text-amber-700 font-semibold tracking-widest text-xs uppercase bg-amber-100 px-3 py-1 rounded-full">Bahlawi & Zemenawi</span>
                <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold text-gray-900 leading-tight">
                    ባህላዊ ውበት ከዘመናዊ <span class="text-amber-800">ፋሽን</span> ጋር ስምምነት።
                </h1>
                <p class="text-lg text-gray-600 leading-relaxed">
                    ለሰላም ዲዛይን እያንዳንዱ ስፌት ታሪክ አለው። ጥራት ያላቸውን የሀገር ውስጥ እና የዘመናዊ ዲዛይኖችን በጥበብ እናዘጋጃለን። ሰርፕራይዝ ለሚገባቸው ልዩ ሰዎች!
                </p>
                <div class="flex flex-wrap gap-4 pt-2">
                    <a href="#gallery" class="bg-gray-900 text-white px-8 py-3.5 rounded-xl font-medium hover:bg-gray-800 transition shadow-lg">
                        ዲዛይኖችን ይመልከቱ
                    </a>
                    <a href="https://wa.me/251911223344" target="_blank" class="border border-gray-300 bg-white text-gray-700 px-8 py-3.5 rounded-xl font-medium hover:bg-gray-50 transition flex items-center gap-2">
                        <i class="fab fa-whatsapp text-green-600 text-lg"></i> ቀጥታ ማዘዣ
                    </a>
                </div>
            </div>
            <div class="relative">
                <div class="absolute -inset-1 rounded-2xl bg-gradient-to-r from-amber-500 to-amber-700 opacity-20 blur-xl"></div>
                <img src="https://images.unsplash.com/photo-1549064482-6779ba3292fe?auto=format&fit=crop&q=80&w=800" alt="Selam Design Hero" class="relative rounded-2xl shadow-2xl w-full object-cover h-[450px]">
            </div>
        </div>
    </section>

    <!-- Products / Gallery Section with Order Functionality -->
    <section id="gallery" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl font-bold text-gray-950 mb-4">የተሰሩ ስራዎችና ዋጋቸው</h2>
            <p class="text-gray-600">ከታች ካሉት ስራዎች መካከል የወደዱትን መርጠው በዋትስአፕ (WhatsApp) ወይም በቴሌግራም በቀላሉ ማዘዝ ይችላሉ።</p>
        </div>

        <!-- Filter Tabs -->
        <div class="flex justify-center space-x-4 mb-12">
            <button onclick="filterGallery('all')" class="gallery-tab px-5 py-2 rounded-full text-sm font-medium bg-amber-800 text-white transition shadow-sm">ሁሉንም</button>
            <button onclick="filterGallery('bahlawi')" class="gallery-tab px-5 py-2 rounded-full text-sm font-medium bg-white text-gray-600 hover:bg-amber-50 transition border border-gray-100">ባህላዊ</button>
            <button onclick="filterGallery('zemenawi')" class="gallery-tab px-5 py-2 rounded-full text-sm font-medium bg-white text-gray-600 hover:bg-amber-50 transition border border-gray-100">ዘመናዊ</button>
        </div>

        <!-- Product Grid -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <!-- Card 1: Bahlawi -->
            <div class="product-item bg-white rounded-2xl overflow-hidden shadow-md border border-gray-100 hover:shadow-xl transition duration-300" data-category="bahlawi">
                <div class="h-80 overflow-hidden relative group">
                    <img src="https://images.unsplash.com/photo-1617627143750-d86bc21e42bb?auto=format&fit=crop&q=80&w=800" alt="Habesha Kemis" class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
                    <span class="absolute top-4 left-4 bg-amber-800 text-white text-xs px-3 py-1 rounded-full font-medium">ባህላዊ</span>
                </div>
                <div class="p-6">
                    <h3 class="text-xl font-semibold text-gray-900 mb-1">የሚያምር የሀበሻ ቀሚስ</h3>
                    <p class="text-sm text-gray-500 mb-4">በጥጥ ፈትል የተሰራ፣ ጥበቡ ዘመናዊ ቅርጽ ያለው ምርጥ ቀሚስ።</p>
                    <div class="flex items-center justify-between pt-2 border-t border-gray-50">
                        <div>
                            <span class="text-xs text-gray-400 block">ዋጋ</span>
                            <span class="text-xl font-bold text-amber-900">8,500 ETB</span>
                        </div>
                        <button onclick="openOrderModal('የሚያምር የሀበሻ ቀሚስ', '8,500 ETB')" class="bg-gray-950 hover:bg-amber-800 text-white text-sm px-4 py-2.5 rounded-xl font-medium transition flex items-center gap-2">
                            <i class="fas fa-shopping-bag"></i> እዘዝ
                        </button>
                    </div>
                </div>
            </div>

            <!-- Card 2: Zemenawi -->
            <div class="product-item bg-white rounded-2xl overflow-hidden shadow-md border border-gray-100 hover:shadow-xl transition duration-300" data-category="zemenawi">
                <div class="h-80 overflow-hidden relative group">
                    <img src="https://images.unsplash.com/photo-1595777457583-95e059d581b8?auto=format&fit=crop&q=80&w=800" alt="Modern Dress" class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
                    <span class="absolute top-4 left-4 bg-blue-800 text-white text-xs px-3 py-1 rounded-full font-medium">ዘመናዊ</span>
                </div>
                <div class="p-6">
                    <h3 class="text-xl font-semibold text-gray-900 mb-1">ዘመናዊ የምሽት ቀሚስ</h3>
                    <p class="text-sm text-gray-500 mb-4">ለሰርግ እና ለልዩ ፕሮግራሞች የሚሆን ማራኪ ዲዛይን።</p>
                    <div class="flex items-center justify-between pt-2 border-t border-gray-50">
                        <div>
                            <span class="text-xs text-gray-400 block">ዋጋ</span>
                            <span class="text-xl font-bold text-amber-900">6,200 ETB</span>
                        </div>
                        <button onclick="openOrderModal('ዘመናዊ የምሽት ቀሚስ', '6,200 ETB')" class="bg-gray-950 hover:bg-amber-800 text-white text-sm px-4 py-2.5 rounded-xl font-medium transition flex items-center gap-2">
                            <i class="fas fa-shopping-bag"></i> እዘዝ
                        </button>
                    </div>
                </div>
            </div>

            <!-- Card 3: Bahlawi & Zemenawi Mix -->
            <div class="product-item bg-white rounded-2xl overflow-hidden shadow-md border border-gray-100 hover:shadow-xl transition duration-300" data-category="bahlawi">
                <div class="h-80 overflow-hidden relative group">
                    <img src="https://images.unsplash.com/photo-1583391733956-3750e0ff4e8b?auto=format&fit=crop&q=80&w=800" alt="Cultural Fusion" class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
                    <span class="absolute top-4 left-4 bg-amber-800 text-white text-xs px-3 py-1 rounded-full font-medium">ባህላዊ</span>
                </div>
                <div class="p-6">
                    <h3 class="text-xl font-semibold text-gray-900 mb-1">የባህልና ዘመናዊ ጥምረት ሽፎን</h3>
                    <p class="text-sm text-gray-500 mb-4">ቀላል ክብደት ያለው፣ ለዕለት ተዕለትም ለዝግጅትም የሚመች።</p>
                    <div class="flex items-center justify-between pt-2 border-t border-gray-50">
                        <div>
                            <span class="text-xs text-gray-400 block">ዋጋ</span>
                            <span class="text-xl font-bold text-amber-900">4,800 ETB</span>
                        </div>
                        <button onclick="openOrderModal('የባህልና ዘመናዊ ጥምረት ሽፎን', '4,800 ETB')" class="bg-gray-950 hover:bg-amber-800 text-white text-sm px-4 py-2.5 rounded-xl font-medium transition flex items-center gap-2">
                            <i class="fas fa-shopping-bag"></i> እዘዝ
                        </button>
                    </div>
                </div>
            </div>

        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="bg-amber-900/5 py-20 border-y border-amber-900/10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
            <div>
                <img src="https://images.unsplash.com/photo-1529139574466-a303027c1d8b?auto=format&fit=crop&q=80&w=800" alt="Designer Work" class="rounded-2xl shadow-xl">
            </div>
            <div class="space-y-6">
                <h2 class="text-3xl font-bold text-gray-900">ስለ "ሰላም ዲዛይን"</h2>
                <p class="text-gray-600 leading-relaxed">
                    ሰላም ዲዛይን የረጅም ጊዜ የልብስ ስፌት ጥበብን ከዘመናዊው አለም ፋሽን ጋር በማዋሃድ የምትሰራ ድንቅ ባለሙያ ናት። ስራዎቿ በሙሉ ጥራታቸውን የጠበቁ፣ የባህል እሴትን የማይለቁ እና ለባሾቹን ውበት ጎልቶ እንዲታይ የሚያደርጉ ናቸው። 
                </p>
                <div class="grid grid-cols-2 gap-4 pt-4">
                    <div class="border-l-4 border-amber-800 pl-4">
                        <h4 class="font-bold text-xl text-gray-900">100%</h4>
                        <p class="text-xs text-gray-500">የእጅ ስራና ጥራት</p>
                    </div>
                    <div class="border-l-4 border-amber-800 pl-4">
                        <h4 class="font-bold text-xl text-gray-900">ፈጣን</h4>
                        <p class="text-xs text-gray-500">ትዕዛዝ ማድረስ</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer / Contact Section -->
    <footer id="contact" class="bg-gray-950 text-gray-400 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-3 gap-8 border-b border-gray-800 pb-8">
            <div>
                <span class="text-xl font-bold text-white tracking-wider">SELAM DESIGN</span>
                <p class="mt-4 text-sm text-gray-400">ከፍቅር እና ከጥበብ ጋር የሚሰሩ ምርጥ የሀገር ውስጥ አልባሳት።</p>
            </div>
            <div>
                <h4 class="text-white font-semibold mb-4">ፈጣን ሊንኮች</h4>
                <ul class="space-y-2 text-sm">
                    <li><a href="#home" class="hover:text-white transition">ዋና ገጽ</a></li>
                    <li><a href="#gallery" class="hover:text-white transition">ስራዎችና ዋጋ</a></li>
                    <li><a href="#about" class="hover:text-white transition">ስለ እኛ</a></li>
                </ul>
            </div>
            <div>
                <h4 class="text-white font-semibold mb-4">ማዘዝ እና አድራሻ</h4>
                <p class="text-sm mb-2"><i class="fas fa-map-marker-alt text-amber-600 mr-2"></i> አዲስ አበባ, ኢትዮጵያ</p>
                <p class="text-sm mb-4"><i class="fas fa-phone text-amber-600 mr-2"></i> +251 911 22 33 44</p>
                <div class="flex space-x-4">
                    <a href="#" class="hover:text-white transition text-lg"><i class="fab fa-instagram"></i></a>
                    <a href="#" class="hover:text-white transition text-lg"><i class="fab fa-telegram-plane"></i></a>
                    <a href="#" class="hover:text-white transition text-lg"><i class="fab fa-whatsapp"></i></a>
                </div>
            </div>
        </div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-6 text-center text-xs">
            <p>&copy; 2026 ሰላም ዲዛይን. የተሰራው በልዩ ፍቅር (Surprise Gift).</p>
        </div>
    </footer>

    <!-- Order Modal (Popup Box) -->
    <div id="orderModal" class="fixed inset-0 bg-black/60 backdrop-blur-sm z-50 flex items-center justify-center hidden opacity-0 transition-opacity duration-300">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 mx-4 relative shadow-2xl transform scale-95 transition-transform duration-300">
            <button onclick="closeOrderModal()" class="absolute top-4 right-4 text-gray-400 hover:text-gray-600">
                <i class="fas fa-times text-xl"></i>
            </button>
            <h3 class="text-2xl font-bold text-gray-900 mb-2">ትዕዛዝ ማረጋገጫ</h3>
            <p class="text-sm text-gray-500 mb-6">የመረጡትን ዲዛይን በቀጥታ ለ "ሰላም" በፈለጉት አማራጭ በመላክ ማዘዝ ይችላሉ።</p>
            
            <div class="bg-amber-50 border border-amber-100 p-4 rounded-xl mb-6">
                <span class="text-xs text-amber-800 font-semibold block uppercase tracking-wider">የተመረጠው ዕቃ</span>
                <span id="modalItemName" class="text-lg font-bold text-gray-900 block">--</span>
                <span id="modalItemPrice" class="text-amber-900 font-semibold text-sm">--</span>
            </div>

            <div class="space-y-3">
                <!-- Telegram Order Button -->
                <a id="telegramOrderLink" href="#" target="_blank" class="w-full bg-[#26a5e4] text-white py-3 px-4 rounded-xl font-medium hover:bg-[#2295cc] transition flex items-center justify-center gap-3 shadow-md">
                    <i class="fab fa-telegram-plane text-xl"></i> በቴሌግራም እዘዝ (Telegram)
                </a>
                <!-- WhatsApp Order Button -->
                <a id="whatsappOrderLink" href="#" target="_blank" class="w-full bg-[#25D366] text-white py-3 px-4 rounded-xl font-medium hover:bg-[#20ba5a] transition flex items-center justify-center gap-3 shadow-md">
                    <i class="fab fa-whatsapp text-xl"></i> በዋትስአፕ እዘዝ (WhatsApp)
                </a>
            </div>
        </div>
    </div>

    <!-- UI Interaction Scripts -->
    <script>
        // Gallery Filter System
        function filterGallery(category) {
            const items = document.querySelectorAll('.product-item');
            const tabs = document.querySelectorAll('.gallery-tab');
            
            // Update active tab style
            tabs.forEach(tab => {
                tab.classList.remove('bg-amber-800', 'text-white');
                tab.classList.add('bg-white', 'text-gray-600', 'border', 'border-gray-100');
            });
            event.target.classList.remove('bg-white', 'text-gray-600', 'border', 'border-gray-100');
            event.target.classList.add('bg-amber-800', 'text-white');

            // Filter items
            items.forEach(item => {
                if (category === 'all' || item.getAttribute('data-category') === category) {
                    item.style.display = 'block';
                } else {
                    item.style.display = 'none';
                }
            });
        }

        // Order Modal Logic
        const modal = document.getElementById('orderModal');
        
        function openOrderModal(name, price) {
            document.getElementById('modalItemName').innerText = name;
            document.getElementById('modalItemPrice').innerText = price;
            
            // Format messaging links (Replace with actual phone/username handles)
            const telegramUser = "SelamDesign_Username"; // Put actual telegram handle here
            const whatsappNumber = "251911223344"; // Put actual WhatsApp number here
            
            const message = encodeURIComponent(`ሰላም! ይህንን ልብስ ማዘዝ እፈልጋለሁ:\n\nዲዛይን: ${name}\nዋጋ: ${price}\nእባክሽ ዝርዝሩን ንገሪኝ።`);
            
            document.getElementById('telegramOrderLink').href = `https://t.me/${telegramUser}?text=${message}`;
            document.getElementById('whatsappOrderLink').href = `https://wa.me/${whatsappNumber}?text=${message}`;
            
            // Show Modal with Smooth animation
            modal.classList.remove('hidden');
            setTimeout(() => {
                modal.classList.remove('opacity-0');
                modal.querySelector('div').classList.remove('scale-95');
            }, 10);
        }

        function closeOrderModal() {
            modal.classList.add('opacity-0');
            modal.querySelector('div').classList.add('scale-95');
            setTimeout(() => {
                modal.classList.add('hidden');
            }, 300);
        }

        // Close modal when clicking outside
        window.onclick = function(event) {
            if (event.target == modal) {
                closeOrderModal();
            }
        }
    </script>
</body>
</html>
