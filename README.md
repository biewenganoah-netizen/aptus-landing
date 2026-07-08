<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aptus - Coming Soon</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #FF5858;
            --primary-light: #FFC8C8;
            --bg: #F4F4F9;
            --dark: #000000;
            --gray: #64748b;
            --card-bg: rgba(0, 0, 0, 0.03);
            --glass: rgba(255, 255, 255, 0.5);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background: var(--bg);
            color: var(--dark);
            overflow-x: hidden;
            line-height: 1.6;
        }

        /* Animated background */
        .bg-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            background: 
                radial-gradient(ellipse at 20% 20%, rgba(255, 88, 88, 0.08) 0%, transparent 50%),
                radial-gradient(ellipse at 80% 80%, rgba(255, 200, 200, 0.15) 0%, transparent 50%);
        }

        .bg-animation::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: repeating-linear-gradient(
                0deg,
                transparent,
                transparent 40px,
                rgba(255, 88, 88, 0.02) 40px,
                rgba(255, 88, 88, 0.02) 41px
            );
            animation: gridMove 20s linear infinite;
        }

        @keyframes gridMove {
            0% { transform: translateY(0); }
            100% { transform: translateY(40px); }
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1.5rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            backdrop-filter: blur(20px);
            background: rgba(244, 244, 249, 0.8);
            border-bottom: 1px solid rgba(0, 0, 0, 0.05);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 800;
            color: var(--primary);
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-links a {
            color: var(--gray);
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
            font-size: 0.95rem;
        }

        .nav-links a:hover {
            color: var(--dark);
        }

        .nav-cta {
            padding: 0.6rem 1.5rem;
            background: var(--primary);
            border: none;
            border-radius: 50px;
            color: white;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
            text-decoration: none;
            font-size: 0.9rem;
        }

        .nav-cta:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(255, 88, 88, 0.3);
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 8rem 5% 4rem;
            position: relative;
        }

        .hero-content {
            max-width: 800px;
        }

        .badge {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            padding: 0.5rem 1rem;
            background: var(--glass);
            border: 1px solid rgba(255, 88, 88, 0.2);
            border-radius: 50px;
            font-size: 0.85rem;
            color: var(--primary);
            margin-bottom: 2rem;
            backdrop-filter: blur(10px);
        }

        .badge::before {
            content: '';
            width: 8px;
            height: 8px;
            background: var(--primary);
            border-radius: 50%;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.5; transform: scale(1.2); }
        }

        .hero h1 {
            font-size: clamp(2.5rem, 6vw, 4.5rem);
            font-weight: 800;
            line-height: 1.1;
            margin-bottom: 1.5rem;
            color: var(--dark);
        }

        .hero p {
            font-size: 1.25rem;
            color: var(--gray);
            max-width: 600px;
            margin: 0 auto 2.5rem;
            line-height: 1.7;
        }

        .hero-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn-primary {
            padding: 1rem 2.5rem;
            background: var(--primary);
            border: none;
            border-radius: 50px;
            color: white;
            font-weight: 600;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.3s;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 20px 40px rgba(255, 88, 88, 0.3);
        }

        .btn-secondary {
            padding: 1rem 2.5rem;
            background: transparent;
            border: 1px solid rgba(0, 0, 0, 0.15);
            border-radius: 50px;
            color: var(--dark);
            font-weight: 600;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.3s;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
        }

        .btn-secondary:hover {
            background: rgba(0, 0, 0, 0.03);
            border-color: rgba(0, 0, 0, 0.3);
        }

        /* App Preview */
        .app-preview {
            margin-top: 4rem;
            position: relative;
        }

        .phone-mockup {
            width: 300px;
            height: 600px;
            background: linear-gradient(145deg, #ffffff, #f4f4f9);
            border-radius: 40px;
            border: 8px solid #e2e2e8;
            margin: 0 auto;
            position: relative;
            overflow: hidden;
            box-shadow: 
                0 50px 100px rgba(0, 0, 0, 0.1),
                0 0 0 1px rgba(0, 0, 0, 0.05);
        }

        .phone-screen {
            width: 100%;
            height: 100%;
            background: linear-gradient(180deg, #ffffff 0%, #f4f4f9 100%);
            border-radius: 32px;
            padding: 2rem;
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .phone-notch {
            width: 120px;
            height: 25px;
            background: #f4f4f9;
            border-radius: 0 0 20px 20px;
            margin: -2rem auto 1rem;
        }

        .screen-card {
            background: rgba(0, 0, 0, 0.03);
            border-radius: 16px;
            padding: 1rem;
            border: 1px solid rgba(0, 0, 0, 0.05);
        }

        .screen-card-header {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            margin-bottom: 0.75rem;
        }

        .screen-avatar {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: var(--primary);
        }

        .screen-lines {
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
        }

        .screen-line {
            height: 8px;
            background: rgba(0, 0, 0, 0.08);
            border-radius: 4px;
        }

        .screen-line.short { width: 60%; }
        .screen-line.medium { width: 80%; }
        .screen-line.long { width: 100%; }

        .screen-chart {
            height: 80px;
            background: linear-gradient(180deg, rgba(255, 88, 88, 0.15), transparent);
            border-radius: 8px;
            margin-top: 0.5rem;
            position: relative;
            overflow: hidden;
        }

        .screen-chart::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            height: 40px;
            background: var(--primary);
            opacity: 0.3;
            clip-path: polygon(0 100%, 20% 40%, 40% 60%, 60% 20%, 80% 50%, 100% 30%, 100% 100%);
        }

        /* Features Section */
        .features {
            padding: 6rem 5%;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-header h2 {
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 1rem;
            color: var(--dark);
        }

        .section-header p {
            color: var(--gray);
            font-size: 1.1rem;
            max-width: 600px;
            margin: 0 auto;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .feature-card {
            background: #ffffff;
            border: 1px solid rgba(0, 0, 0, 0.05);
            border-radius: 24px;
            padding: 2.5rem;
            transition: all 0.3s;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.03);
        }

        .feature-card:hover {
            transform: translateY(-5px);
            border-color: rgba(255, 88, 88, 0.2);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.08);
        }

        .feature-icon {
            width: 60px;
            height: 60px;
            border-radius: 16px;
            background: var(--primary);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            margin-bottom: 1.5rem;
            color: white;
        }

        .feature-card h3 {
            font-size: 1.25rem;
            font-weight: 600;
            margin-bottom: 0.75rem;
            color: var(--dark);
        }

        .feature-card p {
            color: var(--gray);
            font-size: 0.95rem;
            line-height: 1.6;
        }

        /* Waitlist Section */
        .waitlist {
            padding: 6rem 5%;
            text-align: center;
            position: relative;
        }

        .waitlist-container {
            max-width: 600px;
            margin: 0 auto;
            background: #ffffff;
            border: 1px solid rgba(0, 0, 0, 0.05);
            border-radius: 32px;
            padding: 4rem 3rem;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.05);
        }

        .waitlist h2 {
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 1rem;
            color: var(--dark);
        }

        .waitlist p {
            color: var(--gray);
            margin-bottom: 2rem;
        }

        .email-form {
            display: flex;
            gap: 1rem;
            max-width: 500px;
            margin: 0 auto;
        }

        .email-input {
            flex: 1;
            padding: 1rem 1.5rem;
            background: #f4f4f9;
            border: 1px solid rgba(0, 0, 0, 0.08);
            border-radius: 50px;
            color: var(--dark);
            font-size: 1rem;
            outline: none;
            transition: border-color 0.3s;
        }

        .email-input:focus {
            border-color: var(--primary);
        }

        .email-input::placeholder {
            color: var(--gray);
        }

        .submit-btn {
            padding: 1rem 2rem;
            background: var(--primary);
            border: none;
            border-radius: 50px;
            color: white;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            white-space: nowrap;
        }

        .submit-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(255, 88, 88, 0.3);
        }

        .social-proof {
            margin-top: 2rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 1rem;
            color: var(--gray);
            font-size: 0.9rem;
        }

        .avatars {
            display: flex;
        }

        .avatars div {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            border: 3px solid white;
            margin-left: -10px;
            background: var(--primary);
        }

        .avatars div:first-child {
            margin-left: 0;
        }

        /* Footer */
        footer {
            padding: 3rem 5%;
            text-align: center;
            border-top: 1px solid rgba(0, 0, 0, 0.05);
            color: var(--gray);
            font-size: 0.9rem;
            background: #ffffff;
        }

        footer a {
            color: var(--gray);
            text-decoration: none;
            margin: 0 1rem;
            transition: color 0.3s;
        }

        footer a:hover {
            color: var(--dark);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links { display: none; }
            .hero h1 { font-size: 2.5rem; }
            .hero p { font-size: 1rem; }
            .phone-mockup { width: 260px; height: 520px; }
            .email-form { flex-direction: column; }
            .features-grid { grid-template-columns: 1fr; }
            .waitlist-container { padding: 3rem 1.5rem; }
        }

        /* Scroll animations */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.6s ease, transform 0.6s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
<base target="_blank">
</head>
<body>
    <div class="bg-animation"></div>

    <!-- Navigation -->
    <nav>
        <div class="logo">Aptus</div>
        <ul class="nav-links">
            <li><a href="#features">Features</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#waitlist">Waitlist</a></li>
        </ul>
        <a href="#waitlist" class="nav-cta">Get Early Access</a>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-content">
            <div class="badge">Currently in Development</div>
            <h1>The Future of [Your App Category] Starts Here</h1>
            <p>We're building something extraordinary. Be the first to experience the next generation of [what your app does].</p>
            <div class="hero-buttons">
                <a href="#waitlist" class="btn-primary">
                    Join the Waitlist
                    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
                </a>
                <a href="#features" class="btn-secondary">
                    Learn More
                    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14"/><path d="m19 12-7 7-7-7"/></svg>
                </a>
            </div>

            <!-- App Preview -->
            <div class="app-preview">
                <div class="phone-mockup">
                    <div class="phone-screen">
                        <div class="phone-notch"></div>
                        <div class="screen-card">
                            <div class="screen-card-header">
                                <div class="screen-avatar"></div>
                                <div class="screen-lines">
                                    <div class="screen-line short"></div>
                                    <div class="screen-line medium"></div>
                                </div>
                            </div>
                            <div class="screen-chart"></div>
                        </div>
                        <div class="screen-card">
                            <div class="screen-lines">
                                <div class="screen-line long"></div>
                                <div class="screen-line medium"></div>
                                <div class="screen-line short"></div>
                            </div>
                        </div>
                        <div class="screen-card">
                            <div class="screen-card-header">
                                <div class="screen-avatar"></div>
                                <div class="screen-lines">
                                    <div class="screen-line short"></div>
                                    <div class="screen-line medium"></div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="features" id="features">
        <div class="section-header fade-in">
            <h2>Powerful Features</h2>
            <p>Everything you need to [solve your user's problem], all in one place.</p>
        </div>
        <div class="features-grid">
            <div class="feature-card fade-in">
                <div class="feature-icon">⚡</div>
                <h3>Lightning Fast</h3>
                <p>Built with performance in mind. Experience instant load times and smooth interactions that keep your users engaged.</p>
            </div>
            <div class="feature-card fade-in">
                <div class="feature-icon">🔒</div>
                <h3>Secure by Default</h3>
                <p>Enterprise-grade security protects your data. We use end-to-end encryption and follow best practices.</p>
            </div>
            <div class="feature-card fade-in">
                <div class="feature-icon">🎨</div>
                <h3>Beautiful Design</h3>
                <p>Intuitive interface crafted with care. Every pixel is designed to make your experience delightful.</p>
            </div>
            <div class="feature-card fade-in">
                <div class="feature-icon">📱</div>
                <h3>Cross Platform</h3>
                <p>Available on iOS, Android, and Web. Your data syncs seamlessly across all your devices.</p>
            </div>
            <div class="feature-card fade-in">
                <div class="feature-icon">🤖</div>
                <h3>AI Powered</h3>
                <p>Leverage cutting-edge AI to automate tasks and get insights that help you work smarter, not harder.</p>
            </div>
            <div class="feature-card fade-in">
                <div class="feature-icon">🔗</div>
                <h3>Integrations</h3>
                <p>Connect with your favorite tools. We support integrations with 100+ popular services and platforms.</p>
            </div>
        </div>
    </section>

    <!-- Waitlist Section -->
    <section class="waitlist" id="waitlist">
        <div class="waitlist-container fade-in">
            <h2>Be the First to Know</h2>
            <p>Join our exclusive waitlist and get early access when we launch. No spam, just updates.</p>
            <form class="email-form" onsubmit="handleSubmit(event)">
                <input type="email" class="email-input" placeholder="Enter your email address" required>
                <button type="submit" class="submit-btn">Join Waitlist</button>
            </form>
            <div class="social-proof">
                <div class="avatars">
                    <div></div>
                    <div style="background: var(--primary-light);"></div>
                    <div></div>
                </div>
                <span>Join 2,500+ people on the waitlist</span>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div style="margin-bottom: 1rem;">
            <a href="#">Twitter</a>
            <a href="#">LinkedIn</a>
            <a href="#">GitHub</a>
            <a href="#">Contact</a>
        </div>
        <p> 2026 Aptus. All rights reserved.</p>
    </footer>

    <script>
        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Scroll animations
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));

        // Form handling
        function handleSubmit(e) {
            e.preventDefault();
            const email = e.target.querySelector('input[type="email"]').value;
            alert('Thanks for joining! We\'ll notify you at ' + email + ' when we launch.');
            e.target.reset();
        }

        // Nav background on scroll
        window.addEventListener('scroll', () => {
            const nav = document.querySelector('nav');
            if (window.scrollY > 50) {
                nav.style.background = 'rgba(244, 244, 249, 0.95)';
            } else {
                nav.style.background = 'rgba(244, 244, 249, 0.8)';
            }
        });
    </script>
</body>
</html>
