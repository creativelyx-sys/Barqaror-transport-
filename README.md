# Barqaror-transport-
Barqaror transport yoʻnalishi 
<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NeuroGPT - Barqaror Transport AI Platformasi</title>
    <link rel="stylesheet" href="style.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Manrope:wght@400;500;600;700&display=swap" rel="stylesheet">
</head>
<body class="dark-theme">
    <!-- Loading Screen -->
    <div id="loadingScreen" class="loading-screen">
        <div class="loading-content">
            <div class="neuro-logo">
                <div class="logo-icon">
                    <i class="fas fa-brain"></i>
                </div>
                <h1 class="logo-text">Neuro<span>GPT</span></h1>
            </div>
            <div class="loading-dots">
                <div class="dot"></div>
                <div class="dot"></div>
                <div class="dot"></div>
            </div>
            <p class="loading-text">Barqaror Transport Platformasi yuklanmoqda...</p>
        </div>
    </div>

    <!-- Login Modal -->
    <div id="loginModal" class="modal">
        <div class="modal-content neuro-modal">
            <div class="modal-header">
                <div class="modal-logo">
                    <i class="fas fa-brain"></i>
                    <span>NeuroGPT</span>
                </div>
                <span class="close">&times;</span>
            </div>
            <div class="modal-body">
                <h2><i class="fas fa-user-lock"></i> Talaba Kirishi</h2>
                <p class="modal-subtitle">354-25 guruhi talabalari uchun maxsus platforma</p>
                
                <div class="input-group">
                    <label for="studentLogin">
                        <i class="fas fa-user-circle"></i> Login (Familiya)
                    </label>
                    <div class="input-with-suggestions">
                        <input type="text" id="studentLogin" placeholder="Masalan: ABDUALIMOV">
                        <div class="suggestions-dropdown" id="loginSuggestions"></div>
                    </div>
                </div>
                
                <div class="input-group">
                    <label for="studentPassword">
                        <i class="fas fa-key"></i> Parol
                    </label>
                    <div class="password-field">
                        <input type="password" id="studentPassword" value="1jav0kh1r" readonly>
                        <div class="password-hint">
                            <i class="fas fa-info-circle"></i> Barcha talabalar uchun bir xil parol
                        </div>
                    </div>
                </div>
                
                <button id="loginBtn" class="neuro-btn neuro-btn-primary neuro-btn-lg">
                    <i class="fas fa-sign-in-alt"></i> Kirish
                </button>
                
                <div id="loginMessage" class="message"></div>
            </div>
        </div>
    </div>

    <!-- Navigation -->
    <nav class="main-nav">
        <div class="container">
            <div class="nav-content">
                <div class="nav-logo">
                    <i class="fas fa-leaf"></i>
                    <div>
                        <h1>Barqaror Transport</h1>
                        <p>AI Platformasi</p>
                    </div>
                </div>
                
                <ul class="nav-menu">
                    <li><a href="#home" class="nav-link active"><i class="fas fa-home"></i> Bosh Sahifa</a></li>
                    <li><a href="#ai-chat" class="nav-link"><i class="fas fa-robot"></i> AI Yordamchi</a></li>
                    <li><a href="#ev-market" class="nav-link"><i class="fas fa-chart-line"></i> EV Bozori</a></li>
                    <li><a href="#research" class="nav-link"><i class="fas fa-book-open"></i> Tadqiqotlar</a></li>
                    <li><a href="#students" class="nav-link"><i class="fas fa-users"></i> Talabalar</a></li>
                    <li><a href="#tools" class="nav-link"><i class="fas fa-tools"></i> Vositalar</a></li>
                </ul>
                
                <div class="nav-actions">
                    <div class="language-switcher">
                        <button class="lang-btn active" data-lang="uz">UZ</button>
                        <button class="lang-btn" data-lang="en">EN</button>
                    </div>
                    <button id="loginNavBtn" class="neuro-btn neuro-btn-outline">
                        <i class="fas fa-user"></i> Kirish
                    </button>
                    <div id="userNavInfo" class="user-nav-info" style="display: none;">
                        <span id="userNavName"></span>
                        <button id="logoutNavBtn" class="logout-btn">
                            <i class="fas fa-sign-out-alt"></i>
                        </button>
                    </div>
                </div>
                
                <button class="mobile-menu-btn">
                    <i class="fas fa-bars"></i>
                </button>
            </div>
        </div>
    </nav>

    <!-- Mobile Menu -->
    <div class="mobile-menu-overlay">
        <div class="mobile-menu-content">
            <div class="mobile-menu-header">
                <div class="mobile-logo">
                    <i class="fas fa-leaf"></i>
                    <span>Barqaror Transport</span>
                </div>
                <button class="mobile-menu-close">
                    <i class="fas fa-times"></i>
                </button>
            </div>
            <ul class="mobile-nav-links">
                <li><a href="#home" class="mobile-nav-link active"><i class="fas fa-home"></i> Bosh Sahifa</a></li>
                <li><a href="#ai-chat" class="mobile-nav-link"><i class="fas fa-robot"></i> AI Yordamchi</a></li>
                <li><a href="#ev-market" class="mobile-nav-link"><i class="fas fa-chart-line"></i> EV Bozori</a></li>
                <li><a href="#research" class="mobile-nav-link"><i class="fas fa-book-open"></i> Tadqiqotlar</a></li>
                <li><a href="#students" class="mobile-nav-link"><i class="fas fa-users"></i> Talabalar</a></li>
                <li><a href="#tools" class="mobile-nav-link"><i class="fas fa-tools"></i> Vositalar</a></li>
                <li><hr></li>
                <li><button id="mobileLoginBtn" class="neuro-btn"><i class="fas fa-user"></i> Kabinetga Kirish</button></li>
            </ul>
        </div>
    </div>

    <!-- Main Content -->
    <main class="main-content">
        <!-- Hero Section -->
        <section id="home" class="section hero-section active">
            <div class="container">
                <div class="hero-content">
                    <div class="hero-text">
                        <h1 class="hero-title" data-lang-uz="Barqaror Transport AI Platformasi" data-lang-en="Sustainable Transport AI Platform">
                            Barqaror Transport AI Platformasi
                        </h1>
                        <p class="hero-description" data-lang-uz="Elektromobillar, aqlli transport tizimlari va ekologik toza shahar infratuzilmalari bo'yicha ilmiy ma'lumotlar markazi" data-lang-en="Scientific information center about electric vehicles, smart transport systems and eco-friendly urban infrastructure">
                            Elektromobillar, aqlli transport tizimlari va ekologik toza shahar infratuzilmalari bo'yicha ilmiy ma'lumotlar markazi
                        </p>
                        
                        <div class="hero-stats">
                            <div class="hero-stat">
                                <h3>19</h3>
                                <p data-lang-uz="Talaba" data-lang-en="Students">Talaba</p>
                            </div>
                            <div class="hero-stat">
                                <h3>50+</h3>
                                <p data-lang-uz="Ilmiy Maqola" data-lang-en="Articles">Ilmiy Maqola</p>
                            </div>
                            <div class="hero-stat">
                                <h3>AI</h3>
                                <p data-lang-uz="Yordamchi" data-lang-en="Assistant">Yordamchi</p>
                            </div>
                            <div class="hero-stat">
                                <h3>24/7</h3>
                                <p data-lang-uz="Yangilanadi" data-lang-en="Updated">Yangilanadi</p>
                            </div>
                        </div>
                        
                        <div class="hero-actions">
                            <a href="#ai-chat" class="neuro-btn neuro-btn-primary btn-lg">
                                <i class="fas fa-robot"></i>
                                <span data-lang-uz="AI Yordamchiga Savol Bering" data-lang-en="Ask AI Assistant">AI Yordamchiga Savol Bering</span>
                            </a>
                            <a href="#research" class="neuro-btn neuro-btn-outline btn-lg">
                                <i class="fas fa-book-open"></i>
                                <span data-lang-uz="Tadqiqotlarni O'rganing" data-lang-en="Explore Research">Tadqiqotlarni O'rganing</span>
                            </a>
                        </div>
                    </div>
                    
                    <div class="hero-image">
                        <img src="https://images.unsplash.com/photo-1549317661-bd32c8ce0db2?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Electric Vehicle">
                        <div class="hero-image-caption" data-lang-uz="Kelajak - Barqaror Transport" data-lang-en="Future - Sustainable Transport">
                            Kelajak - Barqaror Transport
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- AI Chat Section -->
        <section id="ai-chat" class="section chat-section">
            <div class="container">
                <div class="section-header">
                    <h2 class="section-title">
                        <i class="fas fa-robot"></i>
                        <span data-lang-uz="AI Transport Yordamchisi" data-lang-en="AI Transport Assistant">
                            AI Transport Yordamchisi
                        </span>
                    </h2>
                    <p class="section-subtitle" data-lang-uz="ChatGPT uslubida ishlaydigan sun'iy intellekt yordamchisi" data-lang-en="AI assistant working in ChatGPT style">
                        ChatGPT uslubida ishlaydigan sun'iy intellekt yordamchisi
                    </p>
                </div>
                
                <div class="chat-container">
                    <div class="chat-welcome">
                        <div class="chat-welcome-avatar">
                            <div class="avatar-circle">
                                <i class="fas fa-brain"></i>
                            </div>
                        </div>
                        <div class="chat-welcome-text">
                            <h3 data-lang-uz="Salom! Men NeuroGPT - Transport AI Assistentiman" data-lang-en="Hello! I'm NeuroGPT - Transport AI Assistant">
                                Salom! Men NeuroGPT - Transport AI Assistentiman
                            </h3>
                            <p data-lang-uz="Barqaror transport, elektromobillar, shahar transport tizimlari va ekologik toza texnologiyalar bo'yicha savollaringizga javob beraman" data-lang-en="I answer your questions about sustainable transport, electric vehicles, urban transport systems and eco-friendly technologies">
                                Barqaror transport, elektromobillar, shahar transport tizimlari va ekologik toza texnologiyalar bo'yicha savollaringizga javob beraman
                            </p>
                        </div>
                    </div>
                    
                    <div class="chat-messages" id="chatMessages">
                        <!-- Chat messages will be loaded here -->
                    </div>
                    
                    <div class="chat-input-container">
                        <div class="chat-quick-questions">
                            <span data-lang-uz="Tezkor savollar:" data-lang-en="Quick questions:">Tezkor savollar:</span>
                            <button class="quick-question-btn" data-question="Elektromobilning afzalliklari nima?">
                                <span data-lang-uz="Elektromobil afzalliklari" data-lang-en="EV advantages">Elektromobil afzalliklari</span>
                            </button>
                            <button class="quick-question-btn" data-question="Barqaror transport nimalardan iborat?">
                                <span data-lang-uz="Barqaror transport" data-lang-en="Sustainable transport">Barqaror transport</span>
                            </button>
                            <button class="quick-question-btn" data-question="O'zbekistonda elektromobillar rivojlanishi">
                                <span data-lang-uz="O'zbekistonda EV" data-lang-en="EV in Uzbekistan">O'zbekistonda EV</span>
                            </button>
                        </div>
                        
                        <div class="chat-input-wrapper">
                            <textarea id="chatInput" placeholder="Savolingizni yozing..." data-lang-uz="Savolingizni yozing..." data-lang-en="Type your question..."></textarea>
                            <button id="sendChatMessage" class="neuro-btn neuro-btn-primary">
                                <i class="fas fa-paper-plane"></i>
                            </button>
                        </div>
                        
                        <div class="chat-model-selector">
                            <select id="aiModelSelect">
                                <option value="neuro" data-lang-uz="NeuroGPT (Asosiy)" data-lang-en="NeuroGPT (Main)">NeuroGPT (Asosiy)</option>
                                <option value="gpt" data-lang-uz="ChatGPT modeli" data-lang-en="ChatGPT model">ChatGPT modeli</option>
                                <option value="gemini" data-lang-uz="Gemini modeli" data-lang-en="Gemini model">Gemini modeli</option>
                            </select>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- EV Market Section -->
        <section id="ev-market" class="section ev-market-section">
            <div class="container">
                <div class="section-header">
                    <h2 class="section-title">
                        <i class="fas fa-chart-line"></i>
                        <span data-lang-uz="Elektr Mashinalar Bozori" data-lang-en="Electric Vehicles Market">
                            Elektr Mashinalar Bozori
                        </span>
                    </h2>
                    <p class="section-subtitle" data-lang-uz="Tesla, BYD va boshqa brendlarning yangiliklari, narxlari va O'zbekistondagi holati" data-lang-en="Latest updates, prices of Tesla, BYD and other brands in Uzbekistan">
                        Tesla, BYD va boshqa brendlarning yangiliklari, narxlari va O'zbekistondagi holati
                    </p>
                </div>
                
                <div class="ev-market-controls">
                    <div class="brand-filters">
                        <button class="brand-filter active" data-brand="all">
                            <i class="fas fa-th"></i>
                            <span data-lang-uz="Barchasi" data-lang-en="All">Barchasi</span>
                        </button>
                        <button class="brand-filter" data-brand="tesla">
                            <i class="fab fa-tesla"></i>
                            <span>Tesla</span>
                        </button>
                        <button class="brand-filter" data-brand="byd">
                            <i class="fas fa-car"></i>
                            <span>BYD</span>
                        </button>
                        <button class="brand-filter" data-brand="nissan">
                            <i class="fas fa-leaf"></i>
                            <span>Nissan</span>
                        </button>
                    </div>
                    
                    <div class="sort-controls">
                        <select id="sortEVs" class="sort-select">
                            <option value="newest" data-lang-uz="Eng yangilari" data-lang-en="Newest">Eng yangilari</option>
                            <option value="price_low" data-lang-uz="Arzondan qimmatga" data-lang-en="Price: Low to High">Arzondan qimmatga</option>
                            <option value="price_high" data-lang-uz="Qimmatdan arzonga" data-lang-en="Price: High to Low">Qimmatdan arzonga</option>
                        </select>
                    </div>
                </div>
                
                <div class="ev-cars-grid" id="evCarsGrid">
                    <!-- EV cars will be loaded here -->
                </div>
                
                <div class="uzbekistan-market">
                    <h3><i class="fas fa-flag-uz"></i> <span data-lang-uz="O'zbekistonda Elektr Mashinalar" data-lang-en="Electric Vehicles in Uzbekistan">O'zbekistonda Elektr Mashinalar</span></h3>
                    
                    <div class="uz-market-stats">
                        <div class="uz-stat">
                            <div class="uz-stat-icon">
                                <i class="fas fa-charging-station"></i>
                            </div>
                            <div class="uz-stat-content">
                                <h4 data-lang-uz="Zaryad Stansiyalari" data-lang-en="Charging Stations">Zaryad Stansiyalari</h4>
                                <div class="uz-stat-value">250+</div>
                            </div>
                        </div>
                        
                        <div class="uz-stat">
                            <div class="uz-stat-icon">
                                <i class="fas fa-car"></i>
                            </div>
                            <div class="uz-stat-content">
                                <h4 data-lang-uz="Ro'yxatdan O'tgan" data-lang-en="Registered">Ro'yxatdan O'tgan</h4>
                                <div class="uz-stat-value">1,500+</div>
                            </div>
                        </div>
                        
                        <div class="uz-stat">
                            <div class="uz-stat-icon">
                                <i class="fas fa-dollar-sign"></i>
                            </div>
                            <div class="uz-stat-content">
                                <h4 data-lang-uz="O'rtacha Narx" data-lang-en="Average Price">O'rtacha Narx</h4>
                                <div class="uz-stat-value">$35,000</div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="uz-news">
                        <h4><i class="fas fa-newspaper"></i> <span data-lang-uz="O'zbekistondagi Yangiliklar" data-lang-en="News in Uzbekistan">O'zbekistondagi Yangiliklar</span></h4>
                        <div class="uz-news-list" id="uzNewsList">
                            <!-- Uzbekistan news will be loaded here -->
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Research Section -->
        <section id="research" class="section research-section">
            <div class="container">
                <div class="section-header">
                    <h2 class="section-title">
                        <i class="fas fa-book-open"></i>
                        <span data-lang-uz="Tadqiqotlar va Maqolalar" data-lang-en="Research and Articles">
                            Tadqiqotlar va Maqolalar
                        </span>
                    </h2>
                    <p class="section-subtitle" data-lang-uz="Barqaror transport bo'yicha doimiy yangilanadigan ilmiy maqolalar" data-lang-en="Constantly updated scientific articles on sustainable transport">
                        Barqaror transport bo'yicha doimiy yangilanadigan ilmiy maqolalar
                    </p>
                </div>
                
                <div class="research-filters">
                    <button class="research-filter active" data-category="all">
                        <i class="fas fa-th"></i>
                        <span data-lang-uz="Barchasi" data-lang-en="All">Barchasi</span>
                    </button>
                    <button class="research-filter" data-category="sustainable">
                        <i class="fas fa-leaf"></i>
                        <span data-lang-uz="Barqaror Transport" data-lang-en="Sustainable Transport">Barqaror Transport</span>
                    </button>
                    <button class="research-filter" data-category="ev">
                        <i class="fas fa-car-battery"></i>
                        <span data-lang-uz="Elektromobillar" data-lang-en="Electric Vehicles">Elektromobillar</span>
                    </button>
                    <button class="research-filter" data-category="urban">
                        <i class="fas fa-city"></i>
                        <span data-lang-uz="Shahar Tizimlari" data-lang-en="Urban Systems">Shahar Tizimlari</span>
                    </button>
                </div>
                
                <div class="articles-grid" id="articlesGrid">
                    <!-- Articles will be loaded here -->
                </div>
                
                <div class="student-materials">
                    <h3><i class="fas fa-user-graduate"></i> <span data-lang-uz="354-25 Guruhi Talabalari Uchun" data-lang-en="For 354-25 Group Students">354-25 Guruhi Talabalari Uchun</span></h3>
                    
                    <div class="materials-grid">
                        <div class="material-card">
                            <div class="material-icon">
                                <i class="fas fa-tasks"></i>
                            </div>
                            <div class="material-content">
                                <h4 data-lang-uz="Haftalik Vazifalar" data-lang-en="Weekly Tasks">Haftalik Vazifalar</h4>
                                <p data-lang-uz="Har hafta yangilanadigan topshiriqlar" data-lang-en="Weekly updated assignments">
                                    Har hafta yangilanadigan topshiriqlar
                                </p>
                            </div>
                        </div>
                        
                        <div class="material-card">
                            <div class="material-icon">
                                <i class="fas fa-video"></i>
                            </div>
                            <div class="material-content">
                                <h4 data-lang-uz="Video Darslar" data-lang-en="Video Lessons">Video Darslar</h4>
                                <p data-lang-uz="Transport muhandisligi bo'yicha video kurslar" data-lang-en="Video courses on transport engineering">
                                    Transport muhandisligi bo'yicha video kurslar
                                </p>
                            </div>
                        </div>
                        
                        <div class="material-card">
                            <div class="material-icon">
                                <i class="fas fa-chart-bar"></i>
                            </div>
                            <div class="material-content">
                                <h4 data-lang-uz="Loyihalar" data-lang-en="Projects">Loyihalar</h4>
                                <p data-lang-uz="Amaliy loyihalar va tadqiqot ishlari" data-lang-en="Practical projects and research works">
                                    Amaliy loyihalar va tadqiqot ishlari
                                </p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Students Section -->
        <section id="students" class="section students-section">
            <div class="container">
                <div class="section-header">
                    <h2 class="section-title">
                        <i class="fas fa-users"></i>
                        <span data-lang-uz="354-25 Guruhi Talabalari" data-lang-en="354-25 Group Students">
                            354-25 Guruhi Talabalari
                        </span>
                    </h2>
                    <p class="section-subtitle" data-lang-uz="Barqaror Transport yo'nalishi talabalari ro'yxati" data-lang-en="List of Sustainable Transport program students">
                        Barqaror Transport yo'nalishi talabalari ro'yxati
                    </p>
                </div>
                
                <div class="students-grid" id="studentsGrid">
                    <!-- Students will be loaded here -->
                </div>
            </div>
        </section>

        <!-- Tools Section -->
        <section id="tools" class="section tools-section">
            <div class="container">
                <div class="section-header">
                    <h2 class="section-title">
                        <i class="fas fa-tools"></i>
                        <span data-lang-uz="Foydali Vositalar" data-lang-en="Useful Tools">
                            Foydali Vositalar
                        </span>
                    </h2>
                    <p class="section-subtitle" data-lang-uz="Transport muhandisligi bo'yicha kalkulyatorlar va vositalar" data-lang-en="Calculators and tools for transport engineering">
                        Transport muhandisligi bo'yicha kalkulyatorlar va vositalar
                    </p>
                </div>
                
                <div class="tools-grid">
                    <div class="tool-card">
                        <div class="tool-icon">
                            <i class="fas fa-calculator"></i>
                        </div>
                        <div class="tool-content">
                            <h3 data-lang-uz="EV Masofa Kalkulyatori" data-lang-en="EV Range Calculator">EV Masofa Kalkulyatori</h3>
                            <p data-lang-uz="Batareya quvvati va masofani hisoblang" data-lang-en="Calculate battery capacity and range">
                                Batareya quvvati va masofani hisoblang
                            </p>
                            <button class="neuro-btn neuro-btn-outline" onclick="openEVCalculator()">
                                <i class="fas fa-external-link-alt"></i>
                                <span data-lang-uz="Ochish" data-lang-en="Open">Ochish</span>
                            </button>
                        </div>
                    </div>
                    
                    <div class="tool-card">
                        <div class="tool-icon">
                            <i class="fas fa-money-bill-wave"></i>
                        </div>
                        <div class="tool-content">
                            <h3 data-lang-uz="Zaryad Narxi Hisobi" data-lang-en="Charging Cost Calculator">Zaryad Narxi Hisobi</h3>
                            <p data-lang-uz="Elektromobil zaryadlash narxini hisoblang" data-lang-en="Calculate electric vehicle charging cost">
                                Elektromobil zaryadlash narxini hisoblang
                            </p>
                            <button class="neuro-btn neuro-btn-outline" onclick="openChargingCalculator()">
                                <i class="fas fa-calculator"></i>
                                <span data-lang-uz="Hisoblash" data-lang-en="Calculate">Hisoblash</span>
                            </button>
                        </div>
                    </div>
                    
                    <div class="tool-card">
                        <div class="tool-icon">
                            <i class="fas fa-tree"></i>
                        </div>
                        <div class="tool-content">
                            <h3 data-lang-uz="CO2 Tejam Hisobi" data-lang-en="CO2 Savings Calculator">CO2 Tejam Hisobi</h3>
                            <p data-lang-uz="Elektromobil orqali qancha CO2 tejashingizni hisoblang" data-lang-en="Calculate how much CO2 you save with electric vehicle">
                                Elektromobil orqali qancha CO2 tejashingizni hisoblang
                            </p>
                            <button class="neuro-btn neuro-btn-outline" onclick="openCO2Calculator()">
                                <i class="fas fa-leaf"></i>
                                <span data-lang-uz="Hisoblash" data-lang-en="Calculate">Hisoblash</span>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <div class="footer-logo">
                        <i class="fas fa-leaf"></i>
                        <div>
                            <h3>Barqaror Transport</h3>
                            <p data-lang-uz="AI Platformasi" data-lang-en="AI Platform">AI Platformasi</p>
                        </div>
                    </div>
                    <p class="footer-text" data-lang-uz="354-25 guruhi talabalari uchun maxsus platforma" data-lang-en="Special platform for 354-25 group students">
                        354-25 guruhi talabalari uchun maxsus platforma
                    </p>
                </div>
                
                <div class="footer-section">
                    <h4 data-lang-uz="Tez Havolalar" data-lang-en="Quick Links">Tez Havolalar</h4>
                    <ul>
                        <li><a href="#home" data-lang-uz="Bosh Sahifa" data-lang-en="Home">Bosh Sahifa</a></li>
                        <li><a href="#ai-chat" data-lang-uz="AI Yordamchi" data-lang-en="AI Assistant">AI Yordamchi</a></li>
                        <li><a href="#ev-market" data-lang-uz="EV Bozori" data-lang-en="EV Market">EV Bozori</a></li>
                        <li><a href="#research" data-lang-uz="Tadqiqotlar" data-lang-en="Research">Tadqiqotlar</a></li>
                    </ul>
                </div>
                
                <div class="footer-section">
                    <h4 data-lang-uz="AI Tizimlar" data-lang-en="AI Systems">AI Tizimlar</h4>
                    <div class="ai-systems">
                        <span class="ai-badge">NeuroGPT</span>
                        <span class="ai-badge">ChatGPT</span>
                        <span class="ai-badge">Gemini</span>
                    </div>
                </div>
            </div>
            
            <div class="footer-bottom">
                <p>&copy; 2024 Barqaror Transport. <span data-lang-uz="Barcha huquqlar himoyalangan" data-lang-en="All rights reserved">Barcha huquqlar himoylangan</span>.</p>
                <p>Talabalar paroli: <strong>1jav0kh1r</strong></p>
            </div>
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>
