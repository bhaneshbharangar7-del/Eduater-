<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EDUATER - let's do it... | Classes 5 to 12 (ICSE & CBSE)</title>
    <style>
        /* General Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f8fafc;
            color: #1e293b;
            line-height: 1.6;
        }

        /* Header / Navigation */
        header {
            background-color: #0b0f19;
            color: #fff;
            padding: 15px 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 2px solid #38bdf8;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .brand-text h1 {
            font-size: 26px;
            letter-spacing: 2px;
            color: #ffffff;
            border-bottom: 2px solid #38bdf8;
            line-height: 1.1;
            padding-bottom: 2px;
        }

        .brand-text span {
            display: block;
            font-size: 13px;
            font-style: italic;
            color: #cbd5e1;
            margin-top: 2px;
        }

        nav a {
            color: #e2e8f0;
            text-decoration: none;
            margin-left: 25px;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #38bdf8;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #0b0f19, #1e293b);
            color: white;
            text-align: center;
            padding: 80px 20px;
        }

        .hero-logo {
            margin: 0 auto 18px;
        }

        .hero h2 {
            font-size: 46px;
            letter-spacing: 3px;
            display: inline-block;
            border-bottom: 3px solid #ffffff;
            padding-bottom: 5px;
            margin-bottom: 8px;
        }

        .hero .tagline {
            font-size: 22px;
            font-style: italic;
            color: #38bdf8;
            margin-bottom: 18px;
        }

        .board-badges {
            display: flex;
            justify-content: center;
            gap: 12px;
            flex-wrap: wrap;
            margin-bottom: 22px;
        }

        .badge {
            background-color: rgba(56, 189, 248, 0.15);
            border: 1px solid #38bdf8;
            color: #38bdf8;
            padding: 6px 16px;
            border-radius: 20px;
            font-weight: 600;
            font-size: 15px;
        }

        .hero p.subtext {
            font-size: 17px;
            max-width: 650px;
            margin: 0 auto 30px;
            color: #cbd5e1;
        }

        .btn {
            display: inline-block;
            background-color: #38bdf8;
            color: #0b0f19;
            padding: 12px 30px;
            border-radius: 6px;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }

        .btn:hover {
            background-color: #0284c7;
            color: white;
        }

        /* Section Titles */
        .section-title {
            text-align: center;
            margin-top: 60px;
            font-size: 32px;
            color: #0b0f19;
        }

        .section-subtitle {
            text-align: center;
            color: #64748b;
            margin-bottom: 30px;
            padding: 0 15px;
        }

        /* Cards Grid */
        .container {
            max-width: 1100px;
            margin: 20px auto 50px;
            padding: 0 20px;
            display: flex;
            gap: 25px;
            flex-wrap: wrap;
        }

        .card {
            background: white;
            padding: 32px 25px;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
            flex: 1;
            min-width: 280px;
            border-top: 4px solid #0b0f19;
            text-align: center;
            transition: transform 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
            border-top-color: #38bdf8;
        }

        .card h3 {
            margin-bottom: 12px;
            color: #0b0f19;
            font-size: 22px;
        }

        .card p {
            color: #475569;
        }

        /* Academic Programs Strip */
        .academics-wrapper {
            background-color: #eef2f6;
            padding: 10px 0 30px;
        }

        .board-tag {
            display: inline-block;
            background-color: #0b0f19;
            color: #38bdf8;
            font-size: 13px;
            font-weight: bold;
            padding: 4px 12px;
            border-radius: 4px;
            margin-bottom: 12px;
        }

        /* Contact & Location Banner */
        .contact-section {
            background-color: #1e293b;
            color: white;
            padding: 55px 20px;
            text-align: center;
        }

        .contact-section h3 {
            font-size: 28px;
            margin-bottom: 25px;
            color: #38bdf8;
        }

        .contact-details {
            display: flex;
            justify-content: center;
            gap: 35px;
            flex-wrap: wrap;
            max-width: 900px;
            margin: 0 auto;
        }

        .contact-box {
            background: #0b0f19;
            padding: 25px 30px;
            border-radius: 8px;
            min-width: 270px;
            border-bottom: 3px solid #38bdf8;
        }

        .contact-box h4 {
            color: #38bdf8;
            margin-bottom: 10px;
            font-size: 18px;
        }

        .contact-box a {
            color: #ffffff;
            text-decoration: none;
            font-size: 18px;
            font-weight: bold;
            display: block;
            margin: 5px 0;
        }

        .contact-box a:hover {
            color: #38bdf8;
        }

        /* Footer */
        footer {
            background-color: #0b0f19;
            color: #94a3b8;
            text-align: center;
            padding: 20px;
            border-top: 1px solid #1e293b;
        }

        @media (max-width: 650px) {
            header {
                flex-direction: column;
                gap: 12px;
                padding: 15px 20px;
            }
            nav a {
                margin: 0 10px;
            }
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <div class="brand">
            <!-- Custom EDUATER Book + 'ed' Logo -->
            <svg width="48" height="42" viewBox="0 0 120 100" xmlns="http://www.w3.org/2000/svg">
                <path d="M10 15 Q35 22 60 15 Q85 22 110 15 L110 85 Q85 92 60 85 Q35 92 10 85 Z" fill="none" stroke="#ffffff" stroke-width="5"/>
                <path d="M16 20 Q38 26 60 20 L60 79 Q38 85 16 79 Z" fill="#ffffff"/>
                <path d="M60 20 Q82 26 104 20 L104 79 Q82 85 60 79 Z" fill="#0b0f19"/>
                <path d="M41 53 L55 53 A11 11 0 1 0 43 62" fill="none" stroke="#0b0f19" stroke-width="4.5" stroke-linecap="round"/>
                <circle cx="71" cy="53" r="9.5" fill="none" stroke="#ffffff" stroke-width="4.5"/>
                <line x1="80.5" y1="28" x2="80.5" y2="63" stroke="#ffffff" stroke-width="4.5" stroke-linecap="round"/>
            </svg>
            <div class="brand-text">
                <h1>EDUATER</h1>
                <span>let's do it...</span>
            </div>
        </div>
        <nav>
            <a href="#home">Home</a>
            <a href="#classes">Classes</a>
            <a href="#services">Our Services</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <!-- Hero Banner -->
    <section class="hero" id="home">
        <div class="hero-logo">
            <svg width="110" height="92" viewBox="0 0 120 100" xmlns="http://www.w3.org/2000/svg">
                <path d="M10 15 Q35 22 60 15 Q85 22 110 15 L110 85 Q85 92 60 85 Q35 92 10 85 Z" fill="none" stroke="#ffffff" stroke-width="5"/>
                <path d="M16 20 Q38 26 60 20 L60 79 Q38 85 16 79 Z" fill="#ffffff"/>
                <path d="M60 20 Q82 26 104 20 L104 79 Q82 85 60 79 Z" fill="#0b0f19"/>
                <path d="M41 53 L55 53 A11 11 0 1 0 43 62" fill="none" stroke="#0b0f19" stroke-width="4.5" stroke-linecap="round"/>
                <circle cx="71" cy="53" r="9.5" fill="none" stroke="#ffffff" stroke-width="4.5"/>
                <line x1="80.5" y1="28" x2="80.5" y2="63" stroke="#ffffff" stroke-width="4.5" stroke-linecap="round"/>
            </svg>
        </div>
        <h2>EDUATER</h2>
        <div class="tagline">let's do it...</div>
        <div class="board-badges">
            <span class="badge">Classes 5 to 12</span>
            <span class="badge">ICSE Board</span>
            <span class="badge">CBSE Board</span>
        </div>
        <p class="subtext">Dedicated academic guidance, personalized home tutoring, and flexible distance learning in Bhagwan Nagar Township, Mathura.</p>
        <a href="#contact" class="btn">Enroll / Contact Now</a>
    </section>

    <!-- Classes & Boards Section -->
    <div class="academics-wrapper" id="classes">
        <h2 class="section-title">Classes & Boards</h2>
        <p class="section-subtitle">Comprehensive syllabus coverage for both <strong>ICSE</strong> and <strong>CBSE</strong> students</p>
        <section class="container">
            <div class="card">
                <span class="board-tag">ICSE & CBSE</span>
                <h3>Classes 5 to 8</h3>
                <p>Strong foundation building in Mathematics, Science, English, and Social Studies with regular practice worksheets.</p>
            </div>
            <div class="card">
                <span class="board-tag">ICSE & CBSE</span>
                <h3>Classes 9 & 10</h3>
                <p>Focused board exam preparation, numerical problem-solving, and structured revision for top scores.</p>
            </div>
            <div class="card">
                <span class="board-tag">ISC & CBSE</span>
                <h3>Classes 11 & 12</h3>
                <p>In-depth subject mastery, conceptual clarity, and exam-oriented test series for senior secondary students.</p>
            </div>
        </section>
    </div>

    <!-- Services Section -->
    <div id="services">
        <h2 class="section-title">Our Services</h2>
        <p class="section-subtitle">Flexible learning options designed around every student's schedule</p>
        <section class="container">
            <div class="card">
                <h3>Coaching Classes</h3>
                <p>Focused classroom batches with clear concept building, regular tests, and exam-oriented preparation.</p>
            </div>
            <div class="card">
                <h3>Home Tuitions</h3>
                <p>One-on-one personalized tutoring right at your home for individual attention and doubt clearing.</p>
            </div>
            <div class="card">
                <h3>Distance Course</h3>
                <p>Flexible remote study programs and guided learning materials so you can study from anywhere.</p>
            </div>
        </section>
    </div>

    <!-- Contact & Location Section -->
    <section class="contact-section" id="contact">
        <h3>Get in Touch</h3>
        <div class="contact-details">
            <div class="contact-box">
                <h4>Our Location</h4>
                <p>Bhagwan Nagar Township,<br>Mathura, Uttar Pradesh</p>
            </div>
            <div class="contact-box">
                <h4>Call Us</h4>
                <a href="tel:9997845257">9997845257</a>
                <a href="tel:9557707937">9557707937</a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 EDUATER — <em>let's do it...</em> | Classes 5 to 12 (ICSE & CBSE) | Bhagwan Nagar Township, Mathura, U.P.</p>
    </footer>

</body>
</html>
