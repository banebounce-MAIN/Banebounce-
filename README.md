<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bane Bounce - Jumping Castle Fun!</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Arial Rounded MT Bold', 'Arial', sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #4BC0C8 0%, #FF9966 100%);
            color: #333;
            line-height: 1.6;
            text-align: center;
        }
        
        header {
            background: linear-gradient(to right, #FF512F, #DD2476);
            color: white;
            padding: 10px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .logo-container {
            display: flex;
            align-items: center;
        }
        
        .logo {
            width: 60px;
            height: 60px;
            background: #FFCD00;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            margin-right: 15px;
            border: 3px solid white;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.2);
            overflow: hidden;
        }
        
        .logo img {
            width: 100%;
            height: auto;
        }
        
        nav {
            display: flex;
            align-items: center;
        }
        
        nav a {
            margin: 0 10px;
            color: white;
            text-decoration: none;
            font-weight: bold;
            padding: 8px 15px;
            border-radius: 20px;
            transition: all 0.3s;
        }
        
        nav a:hover {
            background: rgba(255, 255, 255, 0.2);
            transform: translateY(-2px);
        }
        
        .signup-btn {
            background: #FFCD00;
            color: #E53935 !important;
            padding: 10px 20px !important;
            margin-left: 15px !important;
        }
        
        .signup-btn:hover {
            background: #FFD700 !important;
            transform: scale(1.05) !important;
        }
        
        .hero {
            background: linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)), url('https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b') no-repeat center/cover;
            color: white;
            padding: 100px 20px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
            position: relative;
        }
        
        .hero h2 {
            font-size: 2.8rem;
            margin: 0 0 20px 0;
            color: #fff;
            text-shadow: 3px 3px 0px #FF512F;
        }
        
        .hero p {
            font-size: 1.4rem;
            max-width: 700px;
            margin: 0 auto 30px;
        }
        
        .btn {
            display: inline-block;
            margin-top: 20px;
            padding: 15px 30px;
            background: #E53935;
            color: white;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.2rem;
            box-shadow: 0 4px 0 #B71C1C;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
        }
        
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 0 #B71C1C;
            background: #FF5252;
        }
        
        .btn:active {
            transform: translateY(1px);
            box-shadow: 0 2px 0 #B71C1C;
        }
        
        .section {
            padding: 70px 20px;
        }
        
        .section-title {
            font-size: 2.5rem;
            margin-bottom: 40px;
            color: #E53935;
            text-shadow: 2px 2px 0px #FFCD00;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        .card {
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
            border: 5px solid #4CAF50;
            transition: transform 0.3s;
            height: 100%;
        }
        
        .card:hover {
            transform: translateY(-10px);
        }
        
        .card h3 {
            font-size: 1.8rem;
            color: #E53935;
            margin-bottom: 15px;
        }
        
        .card p {
            margin-bottom: 20px;
            font-size: 1.1rem;
        }
        
        .price {
            font-size: 2.2rem;
            color: #4CAF50;
            font-weight: bold;
            margin: 15px 0;
            text-shadow: 2px 2px 0px #e6e6e6;
        }
        
        .features {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 25px;
            margin: 40px 0;
        }
        
        .feature {
            flex: 1;
            min-width: 250px;
            background: white;
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .feature i {
            font-size: 3rem;
            color: #2196F3;
            margin-bottom: 15px;
        }
        
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin: 40px 0;
        }
        
        .gallery-item {
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            transition: transform 0.3s;
            height: 250px;
        }
        
        .gallery-item:hover {
            transform: scale(1.05);
        }
        
        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .pricing-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin: 40px 0;
        }
        
        .pretoria-card {
            border-color: #E53935;
        }
        
        .joburg-card {
            border-color: #2196F3;
        }
        
        .contact-info {
            line-height: 1.8;
            font-size: 1.2rem;
            margin: 20px 0;
        }
        
        .contact-info i {
            width: 30px;
            color: #E53935;
        }
        
        footer {
            background: #333;
            color: white;
            padding: 30px 20px;
            margin-top: 40px;
        }
        
        .bounce {
            animation: bounce 2s infinite;
        }
        
        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% {transform: translateY(0);}
            40% {transform: translateY(-20px);}
            60% {transform: translateY(-10px);}
        }
        
        .floating {
            animation: float 6s ease-in-out infinite;
        }
        
        @keyframes float {
            0% {transform: translateY(0px);}
            50% {transform: translateY(-15px);}
            100% {transform: translateY(0px);}
        }
        
        /* Modal styles */
        .modal {
            display: none;
            position: fixed;
            z-index: 1000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.5);
        }
        
        .modal-content {
            background-color: #fefefe;
            margin: 10% auto;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            width: 90%;
            max-width: 500px;
            position: relative;
            animation: modalopen 0.5s;
        }
        
        @keyframes modalopen {
            from {opacity: 0; transform: translateY(-50px);}
            to {opacity: 1; transform: translateY(0);}
        }
        
        .close {
            color: #aaa;
            float: right;
            font-size: 28px;
            font-weight: bold;
            position: absolute;
            top: 15px;
            right: 20px;
        }
        
        .close:hover,
        .close:focus {
            color: #E53935;
            text-decoration: none;
            cursor: pointer;
        }
        
        .form-group {
            margin-bottom: 20px;
            text-align: left;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
            color: #E53935;
        }
        
        .form-group input {
            width: 100%;
            padding: 12px;
            border: 2px solid #ddd;
            border-radius: 10px;
            font-size: 16px;
        }
        
        .form-group input:focus {
            border-color: #2196F3;
            outline: none;
        }
        
        .submit-btn {
            background: #4CAF50;
            color: white;
            padding: 15px 30px;
            border: none;
            border-radius: 50px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
            transition: all 0.3s;
        }
        
        .submit-btn:hover {
            background: #43A047;
            transform: translateY(-3px);
        }
        
        /* Responsive adjustments */
        @media (max-width: 768px) {
            header {
                flex-direction: column;
                padding: 15px;
            }
            
            .logo-container {
                margin-bottom: 15px;
            }
            
            nav {
                width: 100%;
                display: flex;
                justify-content: space-around;
                flex-wrap: wrap;
            }
            
            nav a {
                margin: 5px;
            }
            
            .hero h2 {
                font-size: 2rem;
            }
            
            .hero p {
                font-size: 1.1rem;
            }
            
            .section-title {
                font-size: 2rem;
            }
            
            .gallery {
                grid-template-columns: 1fr;
            }
            
            .pricing-container {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="logo-container">
            <div class="logo">
                <!-- Replace with your logo image -->
                <i class="fas fa-cloud" style="font-size: 28px; color: #E53935;"></i>
            </div>
        </div>
        <nav>
            <a href="#services">Services</a>
            <a href="#gallery">Gallery</a>
            <a href="#pricing">Pricing</a>
            <a href="#contact">Contact</a>
            <a href="#" class="signup-btn" id="signupBtn">Sign Up</a>
        </nav>
    </header>

    <section class="hero">
        <h2>Make Every Party Unforgettable! 🎉</h2>
        <p>Fun and safe jumping castle for kids' birthdays, school events, and more!</p>
        <a href="#contact" class="btn bounce"><i class="fas fa-ticket-alt"></i> Book Now!</a>
    </section>

    <section id="services" class="section">
        <h2 class="section-title">Our Service</h2>
        <div class="container">
            <p>We provide a reliable, high-quality jumping castle for events in Pretoria & Gauteng. Perfect for birthdays, community events, or any special celebration!</p>
            
            <div class="features">
                <div class="feature floating">
                    <i class="fas fa-shield-alt"></i>
                    <h3>Safe & Clean</h3>
                    <p>Thoroughly cleaned and safety checked before every event</p>
                </div>
                <div class="feature floating" style="animation-delay: 0.5s;">
                    <i class="fas fa-truck"></i>
                    <h3>Delivery & Setup</h3>
                    <p>We deliver, set up, and collect - hassle free!</p>
                </div>
                <div class="feature floating" style="animation-delay: 1s;">
                    <i class="fas fa-star"></i>
                    <h3>Premium Quality</h3>
                    <p>Well-maintained castle that kids absolutely love</p>
                </div>
            </div>
        </div>
    </section>

    <section id="gallery" class="section" style="background: linear-gradient(to right, #FFCD00, #4CAF50);">
        <h2 class="section-title">Our Amazing Castle!</h2>
        <div class="container">
            <div class="gallery">
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1590137856172-6d0cba3d8e8f" alt="Colorful jumping castle">
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1511882150382-421056c89033" alt="Kids playing in jumping castle">
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1532187643603-ba119ca4109e" alt="Jumping castle at a party">
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1622737133809-d95047b9e673" alt="Happy children bouncing">
                </div>
            </div>
            <p style="margin-top: 20px; font-size: 1.2rem; color: white; text-shadow: 1px 1px 2px rgba(0,0,0,0.5);">Our vibrant 3x3m castle guarantees hours of bouncing fun!</p>
        </div>
    </section>

    <section id="pricing" class="section">
        <h2 class="section-title">Pricing</h2>
        <div class="container">
            <div class="pricing-container">
                <div class="card pretoria-card">
                    <h3>3x3m Jumping Castle - PRETORIA</h3>
                    <p>Perfect size for most parties and gatherings. Includes delivery, setup, and collection within Pretoria.</p>
                    <div class="price">R670 per day</div>
                    <a href="#contact" class="btn">Book This Castle</a>
                </div>
                
                <div class="card joburg-card">
                    <h3>3x3m Jumping Castle - JOBURG</h3>
                    <p>Perfect size for most parties and gatherings. Includes delivery, setup, and collection within Johannesburg.</p>
                    <div class="price">R750 per day</div>
                    <a href="#contact" class="btn">Book This Castle</a>
                </div>
            </div>
        </div>
    </section>

    <section id="contact" class="section">
        <h2 class="section-title">Contact Us</h2>
        <div class="container">
            <div class="card">
                <div class="contact-info">
                    <p><i class="fas fa-phone"></i> Call: 067 688 9364</p>
                    <p><i class="fas fa-envelope"></i> Email: banabounce@gmail.co.za</p>
                    <p><i class="fas fa-map-marker-alt"></i> Based in Pretoria, Gauteng</p>
                </div>
                <!-- FIXED WhatsApp link with South African country code -->
                <a href="https://wa.me/27676889364?text=Hi%20Bane%20Bounce!%20I'm%20interested%20in%20your%20jumping%20castle." class="btn" style="background: #25D366;"><i class="fab fa-whatsapp"></i> WhatsApp Us</a>
            </div>
        </div>
    </section>

    <footer>
        <p>© 2023 Bane Bounce. All Rights Reserved.</p>
        <p>Making parties fun and memorable!</p>
    </footer>

    <!-- Sign Up Modal -->
    <div id="signupModal" class="modal">
        <div class="modal-content">
            <span class="close">&times;</span>
            <h2>Sign Up</h2>
            <p>Enter your details and we'll contact you!</p>
            <form id="signupForm">
                <div class="form-group">
                    <label for="name">Full Name</label>
                    <input type="text" id="name" name="name" required>
                </div>
                <div class="form-group">
                    <label for="email">Email Address</label>
                    <input type="email" id="email" name="email" required>
                </div>
                <div class="form-group">
                    <label for="phone">Phone Number</label>
                    <input type="tel" id="phone" name="phone" required>
                </div>
                <div class="form-group">
                    <label for="address">Address</label>
                    <input type="text" id="address" name="address" required>
                </div>
                <button type="submit" class="submit-btn">Submit</button>
            </form>
        </div>
    </div>

    <script>
        // Modal functionality
        const modal = document.getElementById("signupModal");
        const btn = document.getElementById("signupBtn");
        const span = document.getElementsByClassName("close")[0];
        
        btn.onclick = function(e) {
            e.preventDefault();
            modal.style.display = "block";
        }
        
        span.onclick = function() {
            modal.style.display = "none";
        }
        
        window.onclick = function(event) {
            if (event.target == modal) {
                modal.style.display = "none";
            }
        }
        
        // Form submission
        document.getElementById("signupForm").addEventListener("submit", function(e) {
            e.preventDefault();
            alert("Thanks for signing up! We'll contact you soon.");
            modal.style.display = "none";
        });
        
        // Simple animation for the booking buttons
        document.querySelectorAll('.btn').forEach(btn => {
            btn.addEventListener('mouseover', () => {
                btn.style.transform = 'translateY(-3px)';
            });
            
            btn.addEventListener('mouseout', () => {
                btn.style.transform = 'translateY(0)';
            });
        });
    </script>
</body>
</html>
