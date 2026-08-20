html_content = """<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mamiro Logistics and General Supplies | Nationwide Freight & Transport Tanzania</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Space+Grotesk:wght@600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #0F2C59;
            --primary-dark: #0A1E3F;
            --accent: #F1C40F;
            --accent-hover: #D4AC0D;
            --secondary: #2563EB;
            --dark: #0F172A;
            --slate: #475569;
            --light-bg: #F8FAFC;
            --white: #FFFFFF;
            --border: #E2E8F0;
            --shadow: 0 10px 25px -5px rgba(15, 44, 89, 0.08), 0 8px 10px -6px rgba(15, 44, 89, 0.04);
            --shadow-lg: 0 20px 30px -10px rgba(15, 44, 89, 0.15);
            --radius: 12px;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
            color: var(--dark);
            background-color: var(--light-bg);
            line-height: 1.6;
        }

        h1, h2, h3, h4, .brand-font {
            font-family: 'Space Grotesk', system-ui, -apple-system, sans-serif;
            line-height: 1.2;
        }

        /* Top Bar */
        .top-bar {
            background-color: var(--primary-dark);
            color: #94A3B8;
            font-size: 0.875rem;
            padding: 8px 0;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .top-bar-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
        }

        .top-bar-info {
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
        }

        .top-bar-info span, .top-bar-info a {
            color: #CBD5E1;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }

        .top-bar-info a:hover {
            color: var(--accent);
        }

        /* Header / Nav */
        header {
            background-color: var(--white);
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 16px 0;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            text-decoration: none;
        }

        .logo-icon {
            width: 44px;
            height: 44px;
            background-color: var(--primary);
            color: var(--accent);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 800;
            font-size: 1.4rem;
        }

        .logo-text {
            display: flex;
            flex-direction: column;
        }

        .logo-title {
            font-size: 1.25rem;
            font-weight: 700;
            color: var(--primary);
            letter-spacing: -0.5px;
        }

        .logo-subtitle {
            font-size: 0.7rem;
            font-weight: 600;
            color: var(--slate);
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        .nav-links {
            display: flex;
            gap: 28px;
            list-style: none;
            align-items: center;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 600;
            font-size: 0.95rem;
            transition: color 0.2s;
        }

        .nav-links a:hover {
            color: var(--secondary);
        }

        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            padding: 12px 24px;
            border-radius: 8px;
            font-weight: 700;
            text-decoration: none;
            transition: all 0.2s ease;
            cursor: pointer;
            border: none;
            gap: 8px;
            font-size: 0.95rem;
        }

        .btn-accent {
            background-color: var(--accent);
            color: var(--primary-dark);
        }

        .btn-accent:hover {
            background-color: var(--accent-hover);
            transform: translateY(-2px);
        }

        .btn-primary {
            background-color: var(--primary);
            color: var(--white);
        }

        .btn-primary:hover {
            background-color: var(--primary-dark);
            transform: translateY(-2px);
        }

        .btn-outline {
            border: 2px solid var(--white);
            color: var(--white);
            background: transparent;
        }

        .btn-outline:hover {
            background: var(--white);
            color: var(--primary);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--primary-dark) 0%, var(--primary) 100%);
            color: var(--white);
            padding: 80px 0 100px;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            right: 0;
            width: 50%;
            height: 100%;
            background: radial-gradient(circle, rgba(241, 196, 15, 0.1) 0%, rgba(255,255,255,0) 70%);
            pointer-events: none;
        }

        .hero-grid {
            display: grid;
            grid-template-columns: 1.2fr 0.8fr;
            gap: 50px;
            align-items: center;
        }

        .badge {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: rgba(241, 196, 15, 0.15);
            color: var(--accent);
            border: 1px solid rgba(241, 196, 15, 0.3);
            padding: 6px 16px;
            border-radius: 30px;
            font-size: 0.85rem;
            font-weight: 700;
            margin-bottom: 20px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 20px;
            letter-spacing: -1px;
        }

        .hero h1 span {
            color: var(--accent);
        }

        .hero p {
            font-size: 1.15rem;
            color: #E2E8F0;
            margin-bottom: 32px;
            max-width: 600px;
        }

        .hero-actions {
            display: flex;
            gap: 16px;
            flex-wrap: wrap;
        }

        .hero-card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.15);
            border-radius: var(--radius);
            padding: 30px;
            box-shadow: var(--shadow-lg);
        }

        .hero-card h3 {
            font-size: 1.4rem;
            margin-bottom: 12px;
            color: var(--accent);
        }

        .hero-card-list {
            list-style: none;
            margin-top: 20px;
        }

        .hero-card-list li {
            padding: 10px 0;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 0.95rem;
        }

        /* Stats Strip */
        .stats-strip {
            background-color: var(--white);
            margin-top: -40px;
            position: relative;
            z-index: 10;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            padding: 30px;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            text-align: center;
        }

        .stat-item h3 {
            font-size: 2.2rem;
            color: var(--primary);
            font-weight: 800;
        }

        .stat-item p {
            color: var(--slate);
            font-size: 0.9rem;
            font-weight: 600;
        }

        /* Section Header */
        .section-header {
            text-align: center;
            max-width: 700px;
            margin: 80px auto 50px;
        }

        .section-header .sub-title {
            color: var(--secondary);
            font-weight: 700;
            text-transform: uppercase;
            font-size: 0.85rem;
            letter-spacing: 1px;
            margin-bottom: 8px;
            display: block;
        }

        .section-header h2 {
            font-size: 2.2rem;
            color: var(--primary-dark);
            margin-bottom: 16px;
        }

        /* Services Grid */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 30px;
        }

        .service-card {
            background-color: var(--white);
            border-radius: var(--radius);
            padding: 36px;
            box-shadow: var(--shadow);
            border: 1px solid var(--border);
            transition: all 0.3s ease;
            display: flex;
            flex-direction: column;
        }

        .service-card:hover {
            transform: translateY(-6px);
            box-shadow: var(--shadow-lg);
            border-color: var(--secondary);
        }

        .service-icon {
            width: 60px;
            height: 60px;
            background: #EFF6FF;
            color: var(--secondary);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            margin-bottom: 24px;
        }

        .service-card h3 {
            font-size: 1.35rem;
            color: var(--primary);
            margin-bottom: 12px;
        }

        .service-card p {
            color: var(--slate);
            font-size: 0.95rem;
            margin-bottom: 20px;
            flex-grow: 1;
        }

        .service-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 15px;
        }

        .tag {
            background-color: #F1F5F9;
            color: var(--dark);
            font-size: 0.78rem;
            font-weight: 600;
            padding: 4px 10px;
            border-radius: 6px;
        }

        /* Regional Coverage */
        .coverage-section {
            background: var(--primary-dark);
            color: var(--white);
            padding: 80px 0;
            margin-top: 90px;
            position: relative;
        }

        .regions-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 24px;
            margin-top: 40px;
        }

        .region-card {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: var(--radius);
            padding: 24px;
        }

        .region-card h4 {
            color: var(--accent);
            font-size: 1.15rem;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .region-card p {
            font-size: 0.9rem;
            color: #CBD5E1;
        }

        /* Quote Section */
        .quote-section {
            padding: 90px 0;
        }

        .quote-container {
            background: var(--white);
            border-radius: 16px;
            box-shadow: var(--shadow-lg);
            border: 1px solid var(--border);
            overflow: hidden;
            display: grid;
            grid-template-columns: 1fr 1.2fr;
        }

        .quote-info {
            background: var(--primary);
            color: var(--white);
            padding: 50px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .quote-info h2 {
            font-size: 2rem;
            margin-bottom: 16px;
            color: var(--white);
        }

        .quote-info p {
            color: #E2E8F0;
            font-size: 1rem;
            margin-bottom: 30px;
        }

        .contact-direct-item {
            display: flex;
            align-items: flex-start;
            gap: 16px;
            margin-bottom: 24px;
        }

        .contact-direct-icon {
            width: 40px;
            height: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--accent);
            font-size: 1.2rem;
            flex-shrink: 0;
        }

        .contact-direct-text h5 {
            font-size: 0.85rem;
            color: #94A3B8;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .contact-direct-text p, .contact-direct-text a {
            color: var(--white);
            font-weight: 700;
            font-size: 1rem;
            text-decoration: none;
        }

        .quote-form-wrapper {
            padding: 50px;
        }

        .form-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group.full {
            grid-column: span 2;
        }

        .form-group label {
            display: block;
            font-size: 0.85rem;
            font-weight: 700;
            color: var(--dark);
            margin-bottom: 8px;
        }

        .form-control {
            width: 100%;
            padding: 12px 16px;
            border: 1.5px solid var(--border);
            border-radius: 8px;
            font-family: inherit;
            font-size: 0.95rem;
            transition: border-color 0.2s;
            background-color: var(--light-bg);
        }

        .form-control:focus {
            outline: none;
            border-color: var(--secondary);
            background-color: var(--white);
        }

        textarea.form-control {
            resize: vertical;
            min-height: 100px;
        }

        /* Footer */
        footer {
            background-color: var(--primary-dark);
            color: #94A3B8;
            padding: 70px 0 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }

        .footer-grid {
            display: grid;
            grid-template-columns: 1.5fr 1fr 1fr 1fr;
            gap: 40px;
            margin-bottom: 50px;
        }

        .footer-col h4 {
            color: var(--white);
            font-size: 1.1rem;
            margin-bottom: 20px;
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 12px;
        }

        .footer-links a {
            color: #CBD5E1;
            text-decoration: none;
            font-size: 0.9rem;
            transition: color 0.2s;
        }

        .footer-links a:hover {
            color: var(--accent);
        }

        .social-links {
            display: flex;
            gap: 12px;
            margin-top: 20px;
        }

        .social-btn {
            width: 38px;
            height: 38px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--white);
            text-decoration: none;
            transition: background 0.2s;
        }

        .social-btn:hover {
            background: var(--accent);
            color: var(--primary-dark);
        }

        .footer-bottom {
            border-top: 1px solid rgba(255, 255, 255, 0.08);
            padding-top: 30px;
            text-align: center;
            font-size: 0.85rem;
            color: #64748B;
        }

        /* Responsive */
        @media (max-width: 992px) {
            .hero-grid, .quote-container {
                grid-template-columns: 1fr;
            }
            .hero h1 {
                font-size: 2.3rem;
            }
            .footer-grid {
                grid-template-columns: 1fr 1fr;
            }
        }

        @media (max-width: 600px) {
            .nav-links {
                display: none;
            }
            .form-grid {
                grid-template-columns: 1fr;
            }
            .form-group.full {
                grid-column: span 1;
            }
            .footer-grid {
                grid-template-columns: 1fr;
            }
            .quote-info, .quote-form-wrapper {
                padding: 30px 20px;
            }
        }
    </style>
</head>
<body>

    <!-- Top Contact Bar -->
    <div class="top-bar">
        <div class="container top-bar-content">
            <div class="top-bar-info">
                <span>📍 Head Office: Newala, Mtwara, Tanzania</span>
                <span>✉️ <a href="mailto:mamilologistics@gmail.com">mamilologistics@gmail.com</a></span>
            </div>
            <div class="top-bar-info">
                <span>📞 Call/WhatsApp: <a href="tel:0787591625">0787 591 625</a> | <a href="tel:0770824036">0770 824 036</a> | <a href="tel:0622299746">0622 299 746</a></span>
            </div>
        </div>
    </div>

    <!-- Header Navigation -->
    <header>
        <div class="container navbar">
            <a href="#" class="logo">
                <div class="logo-icon">M</div>
                <div class="logo-text">
                    <span class="logo-title">MAMIRO LOGISTICS</span>
                    <span class="logo-subtitle">&amp; General Supplies</span>
                </div>
            </a>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#coverage">31 Regions Coverage</a></li>
                <li><a href="#quote">Request Quote</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <a href="#quote" class="btn btn-accent">Get Freight Quote</a>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container hero-grid">
            <div>
                <div class="badge">🚛 Nationwide Haulage &amp; Supply Solutions</div>
                <h1>Reliable Freight Transport Across All <span>31 Regions of Tanzania</span></h1>
                <p>From agricultural crop harvests in the Southern Highlands to imported machinery, motorcycles, and spare parts from Dar es Salaam port — we deliver safely and on time.</p>
                <div class="hero-actions">
                    <a href="#quote" class="btn btn-accent">Request Cargo Quote</a>
                    <a href="tel:0787591625" class="btn btn-outline">📞 Call Dispatch Center</a>
                </div>
            </div>
            <div class="hero-card">
                <h3>Why Choose Mamiro Logistics?</h3>
                <p style="font-size: 0.9rem; color: #CBD5E1;">Built for Tanzania's highways, feeder roads, and demanding supply chains.</p>
                <ul class="hero-card-list">
                    <li>✅ <strong>100% Nationwide Access:</strong> All 31 Regions Covered</li>
                    <li>🌱 <strong>Crop Specialized:</strong> Grain, Cashews, Rice &amp; Produce</li>
                    <li>🏍️ <strong>Safe Equipment Transport:</strong> Motorcycles &amp; Spare Parts</li>
                    <li>🔒 <strong>Transit Safety:</strong> Soft-strap tie downs &amp; secure loading</li>
                    <li>📍 <strong>Base Headquarters:</strong> Newala, Mtwara Region</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Stats Strip -->
    <div class="container">
        <div class="stats-strip">
            <div class="stat-item">
                <h3>31</h3>
                <p>Regions Covered</p>
            </div>
            <div class="stat-item">
                <h3>100%</h3>
                <p>Cargo Safety Focus</p>
            </div>
            <div class="stat-item">
                <h3>24/7</h3>
                <p>Dispatch Availability</p>
            </div>
            <div class="stat-item">
                <h3>Port-to-Door</h3>
                <p>Dar Es Salaam &amp; Regional Hubs</p>
            </div>
        </div>
    </div>

    <!-- Core Services -->
    <section class="container" id="services">
        <div class="section-header">
            <span class="sub-title">What We Transport</span>
            <h2>Tailored Logistics &amp; Haulage Services</h2>
            <p>We handle heavy, specialized, and high-volume commercial shipments across Tanzania with utmost reliability.</p>
        </div>

        <div class="services-grid">
            <!-- Service 1 -->
            <div class="service-card">
                <div class="service-icon">🌾</div>
                <h3>Agricultural Goods &amp; Crops</h3>
                <p>Bulk transport for cashew nuts, maize, rice, sesame, timber, and farm produce. We ensure moisture-proof trailers and climate-aware handling from farm gates to market hubs.</p>
                <div class="service-tags">
                    <span class="tag">Cashew Nuts</span>
                    <span class="tag">Maize &amp; Grains</span>
                    <span class="tag">Rice</span>
                    <span class="tag">Farm Yields</span>
                </div>
            </div>

            <!-- Service 2 -->
            <div class="service-card">
                <div class="service-icon">⚙️</div>
                <h3>Specialized Equipment &amp; Spare Parts</h3>
                <p>Safe transport for motorcycles, automotive spare parts, industrial machinery, and hardware. Utilizing soft-strap tie-downs, enclosed haulage, and zero-scratch handling.</p>
                <div class="service-tags">
                    <span class="tag">Motorcycles</span>
                    <span class="tag">Auto Spare Parts</span>
                    <span class="tag">Machinery</span>
                    <span class="tag">Hardware</span>
                </div>
            </div>

            <!-- Service 3 -->
            <div class="service-card">
                <div class="service-icon">📦</div>
                <h3>General Freight &amp; Commercial Supplies</h3>
                <p>Comprehensive logistics for commercial inventory, building materials, and consumer goods. Full-Truckload (FTL) and Less-Than-Truckload (LTL) delivery across all regional corridors.</p>
                <div class="service-tags">
                    <span class="tag">Commercial Freight</span>
                    <span class="tag">Building Materials</span>
                    <span class="tag">FTL / LTL</span>
                    <span class="tag">Port Transit</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Regional Coverage Section -->
    <section class="coverage-section" id="coverage">
        <div class="container">
            <div class="section-header" style="margin-top: 0;">
                <span class="sub-title" style="color: var(--accent);">Operational Map</span>
                <h2 style="color: var(--white);">Serving All 31 Regions of Tanzania</h2>
                <p style="color: #CBD5E1;">From our strategic base in Newala, Mtwara to major port corridors and remote upcountry districts.</p>
            </div>

            <div class="regions-grid">
                <div class="region-card">
                    <h4>📍 Southern Corridor</h4>
                    <p>Mtwara (HQ in Newala), Lindi, Ruvuma, Mbeya, Songwe, Iringa, Njombe.</p>
                </div>
                <div class="region-card">
                    <h4>📍 Coastal &amp; Port Hubs</h4>
                    <p>Dar es Salaam Port, Pwani, Tanga, Morogoro. Direct port clearance &amp; dispatch.</p>
                </div>
                <div class="region-card">
                    <h4>📍 Lake &amp; Central Zones</h4>
                    <p>Mwanza, Tabora, Dodoma, Shinyanga, Geita, Kagera, Mara, Simiyu, Singida, Katavi, Kigoma, Rukwa.</p>
                </div>
                <div class="region-card">
                    <h4>📍 Northern Circuit &amp; Islands</h4>
                    <p>Arusha, Kilimanjaro, Manyara, plus coordinated freight to Pemba &amp; Zanzibar zones.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Quote Request Form Section -->
    <section class="quote-section container" id="quote">
        <div class="quote-container">
            <div class="quote-info">
                <div>
                    <h2>Ready to Move Your Cargo?</h2>
                    <p>Get a fast, transparent quote for freight haulage anywhere in Tanzania. Our dispatch team responds immediately.</p>
                </div>

                <div>
                    <div class="contact-direct-item">
                        <div class="contact-direct-icon">📞</div>
                        <div class="contact-direct-text">
                            <h5>Direct Dispatch Lines</h5>
                            <p><a href="tel:0787591625">0787 591 625</a></p>
                            <p><a href="tel:0770824036">0770 824 036</a></p>
                            <p><a href="tel:0622299746">0622 299 746</a></p>
                        </div>
                    </div>

                    <div class="contact-direct-item">
                        <div class="contact-direct-icon">✉️</div>
                        <div class="contact-direct-text">
                            <h5>Email Inquiries</h5>
                            <p><a href="mailto:mamilologistics@gmail.com">mamilologistics@gmail.com</a></p>
                        </div>
                    </div>

                    <div class="contact-direct-item">
                        <div class="contact-direct-icon">🏢</div>
                        <div class="contact-direct-text">
                            <h5>Head Office</h5>
                            <p>Newala, Mtwara Region — Tanzania</p>
                        </div>
                    </div>
                </div>
            </div>

            <div class="quote-form-wrapper">
                <form onsubmit="event.preventDefault(); alert('Thank you! Your quote request has been received. Mamiro Logistics dispatch team will contact you shortly.');">
                    <h3 style="margin-bottom: 24px; color: var(--primary);">Request a Freight Quote</h3>
                    
                    <div class="form-grid">
                        <div class="form-group">
                            <label for="fullname">Full Name / Company</label>
                            <input type="text" id="fullname" class="form-control" placeholder="e.g. Joseph Charles" required>
                        </div>
                        <div class="form-group">
                            <label for="phone">Phone / WhatsApp Number</label>
                            <input type="tel" id="phone" class="form-control" placeholder="e.g. 0787591625" required>
                        </div>

                        <div class="form-group">
                            <label for="cargotype">Cargo Category</label>
                            <select id="cargotype" class="form-control" required>
                                <option value="">Select Cargo Type...</option>
                                <option value="crops">Agricultural Goods &amp; Crops</option>
                                <option value="motorcycles">Motorcycles &amp; Vehicles</option>
                                <option value="spareparts">Spare Parts &amp; Machinery</option>
                                <option value="general">General Commercial Freight</option>
                            </select>
                        </div>

                        <div class="form-group">
                            <label for="weight">Estimated Weight / Quantity</label>
                            <input type="text" id="weight" class="form-control" placeholder="e.g. 15 Tons / 20 Units">
                        </div>

                        <div class="form-group">
                            <label for="pickup">Pickup Region</label>
                            <select id="pickup" class="form-control" required>
                                <option value="">Select Pickup Region...</option>
                                <option value="Arusha">Arusha</option>
                                <option value="Dar es Salaam">Dar es Salaam</option>
                                <option value="Dodoma">Dodoma</option>
                                <option value="Geita">Geita</option>
                                <option value="Iringa">Iringa</option>
                                <option value="Kagera">Kagera</option>
                                <option value="Katavi">Katavi</option>
                                <option value="Kigoma">Kigoma</option>
                                <option value="Kilimanjaro">Kilimanjaro</option>
                                <option value="Lindi">Lindi</option>
                                <option value="Manyara">Manyara</option>
                                <option value="Mara">Mara</option>
                                <option value="Mbeya">Mbeya</option>
                                <option value="Morogoro">Morogoro</option>
                                <option value="Mtwara" selected>Mtwara (Newala)</option>
                                <option value="Mwanza">Mwanza</option>
                                <option value="Njombe">Njombe</option>
                                <option value="Pemba North">Pemba North</option>
                                <option value="Pemba South">Pemba South</option>
                                <option value="Pwani">Pwani</option>
                                <option value="Rukwa">Rukwa</option>
                                <option value="Ruvuma">Ruvuma</option>
                                <option value="Shinyanga">Shinyanga</option>
                                <option value="Simiyu">Simiyu</option>
                                <option value="Singida">Singida</option>
                                <option value="Songwe">Songwe</option>
                                <option value="Tabora">Tabora</option>
                                <option value="Tanga">Tanga</option>
                                <option value="Zanzibar North">Zanzibar North</option>
                                <option value="Zanzibar South">Zanzibar South &amp; Central</option>
                                <option value="Zanzibar West">Zanzibar West / Urban</option>
                            </select>
                        </div>

                        <div class="form-group">
                            <label for="destination">Destination Region</label>
                            <select id="destination" class="form-control" required>
                                <option value="">Select Destination Region...</option>
                                <option value="Arusha">Arusha</option>
                                <option value="Dar es Salaam">Dar es Salaam</option>
                                <option value="Dodoma">Dodoma</option>
                                <option value="Geita">Geita</option>
                                <option value="Iringa">Iringa</option>
                                <option value="Kagera">Kagera</option>
                                <option value="Katavi">Katavi</option>
                                <option value="Kigoma">Kigoma</option>
                                <option value="Kilimanjaro">Kilimanjaro</option>
                                <option value="Lindi">Lindi</option>
                                <option value="Manyara">Manyara</option>
                                <option value="Mara">Mara</option>
                                <option value="Mbeya">Mbeya</option>
                                <option value="Morogoro">Morogoro</option>
                                <option value="Mtwara">Mtwara</option>
                                <option value="Mwanza">Mwanza</option>
                                <option value="Njombe">Njombe</option>
                                <option value="Pemba North">Pemba North</option>
                                <option value="Pemba South">Pemba South</option>
                                <option value="Pwani">Pwani</option>
                                <option value="Rukwa">Rukwa</option>
                                <option value="Ruvuma">Ruvuma</option>
                                <option value="Shinyanga">Shinyanga</option>
                                <option value="Simiyu">Simiyu</option>
                                <option value="Singida">Singida</option>
                                <option value="Songwe">Songwe</option>
                                <option value="Tabora">Tabora</option>
                                <option value="Tanga">Tanga</option>
                                <option value="Zanzibar North">Zanzibar North</option>
                                <option value="Zanzibar South">Zanzibar South &amp; Central</option>
                                <option value="Zanzibar West">Zanzibar West / Urban</option>
                            </select>
                        </div>

                        <div class="form-group full">
                            <label for="details">Cargo Description / Special Instructions</label>
                            <textarea id="details" class="form-control" placeholder="Specify cargo specifics, fragile handling, off-road farm pickup needs, or preferred pickup date..."></textarea>
                        </div>
                    </div>

                    <button type="submit" class="btn btn-primary" style="width: 100%; padding: 14px;">Submit Quote Request</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="container">
            <div class="footer-grid">
                <div>
                    <a href="#" class="logo" style="margin-bottom: 20px;">
                        <div class="logo-icon">M</div>
                        <div class="logo-text">
                            <span class="logo-title" style="color: var(--white);">MAMIRO LOGISTICS</span>
                            <span class="logo-subtitle" style="color: #94A3B8;">&amp; General Supplies</span>
                        </div>
                    </a>
                    <p style="font-size: 0.9rem; margin-bottom: 20px;">Reliable freight, crop haulage, equipment, and general supply distribution across all 31 regions of Tanzania.</p>
                    <div class="social-links">
                        <a href="https://facebook.com" class="social-btn" title="Facebook">f</a>
                        <a href="https://instagram.com" class="social-btn" title="Instagram">📷</a>
                    </div>
                </div>

                <div class="footer-col">
                    <h4>Quick Links</h4>
                    <ul class="footer-links">
                        <li><a href="#home">Home</a></li>
                        <li><a href="#services">Our Services</a></li>
                        <li><a href="#coverage">31 Regions Map</a></li>
                        <li><a href="#quote">Request Quote</a></li>
                    </ul>
                </div>

                <div class="footer-col">
                    <h4>Cargo Services</h4>
                    <ul class="footer-links">
                        <li><a href="#services">Agricultural &amp; Crop Haulage</a></li>
                        <li><a href="#services">Motorcycle &amp; Spare Parts</a></li>
                        <li><a href="#services">Machinery Transport</a></li>
                        <li><a href="#services">General Supplies &amp; FTL</a></li>
                    </ul>
                </div>

                <div class="footer-col">
                    <h4>Contact Headquarters</h4>
                    <p style="font-size: 0.9rem; margin-bottom: 10px;">📍 Newala, Mtwara Region, Tanzania</p>
                    <p style="font-size: 0.9rem; margin-bottom: 8px;">📞 0787 591 625</p>
                    <p style="font-size: 0.9rem; margin-bottom: 8px;">📞 0770 824 036</p>
                    <p style="font-size: 0.9rem; margin-bottom: 8px;">📞 0622 299 746</p>
                    <p style="font-size: 0.9rem;">✉️ mamilologistics@gmail.com</p>
                </div>
            </div>

            <div class="footer-bottom">
                <p>&copy; 2026 Mamiro Logistics and General Supplies. All rights reserved. Servicing all 31 Regions of Tanzania.</p>
            </div>
        </div>
    </footer>

</body>
</html>
"""

filename = "index.html"
with open(filename, "w", encoding="utf-8") as f:
    f.write(html_content)

print(f"Successfully generated {filename}")
