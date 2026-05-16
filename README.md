<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Best Phones Under 20K | Mobile Reviews Hindi</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<body>
    <!-- Header -->
    <header>
        <nav class="navbar">
            <div class="nav-container">
                <div class="logo">
                    <i class="fas fa-mobile-alt"></i>
                    <span>BestPhonesUnder20K</span>
                </div>
                <div class="nav-menu">
                    <a href="#home" class="nav-link">Home</a>
                    <a href="#reviews" class="nav-link">Reviews</a>
                    <a href="#compare" class="nav-link">Compare</a>
                    <a href="#deals" class="nav-link">Deals</a>
                    <button id="loginBtn" class="login-btn">
                        <i class="fas fa-user"></i> Login
                    </button>
                </div>
                <div class="hamburger">
                    <span></span>
                    <span></span>
                    <span></span>
                </div>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>🏆 Best Phones Under ₹20,000</h1>
            <p>2024 के टॉप मोबाइल फोन रिव्यू हिंदी में | Camera | Battery | Gaming</p>
            <div class="hero-buttons">
                <a href="#reviews" class="btn-primary">View Top Phones</a>
                <a href="#deals" class="btn-secondary">Today's Deals</a>
            </div>
        </div>
        <div class="hero-image">
            <img src="https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?w=400" alt="Mobile">
        </div>
    </section>

    <!-- Featured Reviews -->
    <section id="reviews" class="reviews-section">
        <div class="container">
            <h2 class="section-title">🔥 Top 5 Phones Under 20K</h2>
            <div class="reviews-grid">
                <div class="review-card">
                    <img src="https://images.unsplash.com/photo-1592899677979-7611e9e6e96b?w=300" alt="Poco X6">
                    <div class="card-content">
                        <h3>Poco X6 5G</h3>
                        <div class="rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <span>4.8/5</span>
                        </div>
                        <p>Best Gaming Phone | Snapdragon 7s Gen 2</p>
                        <div class="price">
                            <span class="old-price">₹21,999</span>
                            <span class="new-price">₹18,999</span>
                        </div>
                        <a href="https://amzn.to/3XXXXXX" class="buy-btn" target="_blank">
                            <i class="fab fa-amazon"></i> Amazon पर खरीदें
                        </a>
                    </div>
                </div>

                <div class="review-card">
                    <img src="https://images.unsplash.com/photo-1598350330083-4e9c943f8c47?w=300" alt="Realme">
                    <div class="card-content">
                        <h3>Realme 12 5G</h3>
                        <div class="rating">
                            <i class="fas fa-star"></i>4.6/5
                        </div>
                        <p>Best Camera | 108MP | 5000mAh</p>
                        <div class="price">
                            <span class="new-price">₹17,999</span>
                        </div>
                        <a href="https://fkrt.it/XXXXXX" class="buy-btn" target="_blank">
                            <i class="fab fa-flipkart"></i> Flipkart
                        </a>
                    </div>
                </div>

                <!-- Add 3 more cards similarly -->
            </div>
        </div>
    </section>

    <!-- Deals Section -->
    <section id="deals" class="deals-section">
        <div class="container">
            <h2>💥 Today's Flash Deals</h2>
            <div class="deals-grid">
                <div class="deal-card">
                    <div class="deal-discount">-35%</div>
                    <img src="https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?w=200" alt="Deal">
                    <h4>Samsung A15</h4>
                    <div class="deal-price">₹14,999 <span>₹22,999</span></div>
                    <a href="#" class="deal-btn">Grab Deal</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>&copy; 2024 BestPhonesUnder20K.in | Affiliate Disclosure</p>
        </div>
    </footer>

    <!-- Login Modal -->
    <div id="loginModal" class="modal">
        <div class="modal-content">
            <span class="close">&times;</span>
            <div id="firebaseui-auth-container"></div>
        </div>
    </div>

    <!-- Firebase SDKs -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
        import { getAuth, GoogleAuthProvider, signInWithPopup } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-auth.js";
        
        // Your Firebase config
        const firebaseConfig = {
            // Yahan apna Firebase config daalo
            apiKey: "your-api-key",
            authDomain: "your-project.firebaseapp.com",
            projectId: "your-project-id",
        };

        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
    </script>

    <script src="script.js"></script>
</body>
</html>
