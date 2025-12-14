<!DOCTYPE html>

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Professional Data Recovery Services</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

```
    body {
        font-family: -apple-system, BlinkMacSystemFont, 'Inter', 'Segoe UI', sans-serif;
        line-height: 1.6;
        color: #f0f0f0;
        background: #0a0a0a;
        overflow-x: hidden;
    }

    .logo {
        position: absolute;
        top: 30px;
        left: 50%;
        transform: translateX(-50%);
        display: flex;
        align-items: center;
        gap: 15px;
        z-index: 10;
    }

    .logo-icon {
        width: 70px;
        height: 85px;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        clip-path: polygon(50% 0%, 100% 0%, 100% 65%, 50% 100%, 0% 65%, 0% 0%);
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 2.8em;
        box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
        position: relative;
    }

    .logo-icon::before {
        content: '';
        position: absolute;
        inset: 4px;
        background: rgba(10, 10, 10, 0.3);
        clip-path: polygon(50% 0%, 100% 0%, 100% 65%, 50% 100%, 0% 65%, 0% 0%);
    }

    .logo-icon-inner {
        position: relative;
        z-index: 1;
        margin-top: -10px;
    }

    .logo-text {
        font-size: 1.5em;
        font-weight: 800;
        color: #fff;
        letter-spacing: -0.5px;
    }

    .logo-text span {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
    }

    .hero {
        position: relative;
        background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #16213e 100%);
        padding: 140px 20px 120px;
        text-align: center;
        overflow: hidden;
    }

    .hero::before {
        content: '';
        position: absolute;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background: radial-gradient(circle at 20% 50%, rgba(120, 119, 198, 0.15) 0%, transparent 50%),
                    radial-gradient(circle at 80% 80%, rgba(72, 149, 239, 0.15) 0%, transparent 50%);
        pointer-events: none;
    }

    .hero-content {
        position: relative;
        z-index: 1;
    }

    .hero h1 {
        font-size: 4.5em;
        margin-bottom: 25px;
        font-weight: 800;
        background: linear-gradient(135deg, #fff 0%, #b8b9ff 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        letter-spacing: -2px;
        line-height: 1.1;
    }

    .hero p {
        font-size: 1.4em;
        margin-bottom: 40px;
        color: #a0a0a0;
        font-weight: 400;
    }

    .cta-button {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        padding: 20px 50px;
        font-size: 1.1em;
        border: none;
        border-radius: 12px;
        cursor: pointer;
        transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        text-decoration: none;
        display: inline-block;
        font-weight: 600;
        box-shadow: 0 10px 40px rgba(102, 126, 234, 0.3);
    }

    .cta-button:hover {
        transform: translateY(-3px) scale(1.05);
        box-shadow: 0 20px 60px rgba(102, 126, 234, 0.4);
    }

    .container {
        max-width: 1200px;
        margin: 0 auto;
        padding: 0 20px;
    }

    .features {
        padding: 100px 20px;
        background: #0a0a0a;
        position: relative;
    }

    .features h2 {
        text-align: center;
        font-size: 3em;
        margin-bottom: 80px;
        font-weight: 800;
        background: linear-gradient(135deg, #fff 0%, #b8b9ff 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        letter-spacing: -1px;
    }

    .feature-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
        gap: 30px;
    }

    .feature-card {
        background: linear-gradient(135deg, rgba(255,255,255,0.05) 0%, rgba(255,255,255,0.02) 100%);
        padding: 45px 35px;
        border-radius: 20px;
        text-align: center;
        backdrop-filter: blur(10px);
        border: 1px solid rgba(255,255,255,0.1);
        transition: all 0.4s ease;
    }

    .feature-card:hover {
        transform: translateY(-10px);
        background: linear-gradient(135deg, rgba(102, 126, 234, 0.15) 0%, rgba(118, 75, 162, 0.15) 100%);
        border: 1px solid rgba(102, 126, 234, 0.3);
        box-shadow: 0 20px 60px rgba(102, 126, 234, 0.2);
    }

    .feature-icon {
        font-size: 3.5em;
        margin-bottom: 20px;
        filter: drop-shadow(0 0 20px rgba(102, 126, 234, 0.5));
    }

    .feature-card h3 {
        font-size: 1.6em;
        margin-bottom: 15px;
        color: #fff;
        font-weight: 700;
    }

    .feature-card p {
        color: #a0a0a0;
        line-height: 1.8;
        font-size: 1.05em;
    }

    .services {
        padding: 100px 20px;
        background: linear-gradient(180deg, #0a0a0a 0%, #16213e 100%);
    }

    .services h2 {
        text-align: center;
        font-size: 3em;
        margin-bottom: 80px;
        font-weight: 800;
        background: linear-gradient(135deg, #fff 0%, #b8b9ff 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        letter-spacing: -1px;
    }

    .service-list {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        gap: 20px;
        max-width: 1000px;
        margin: 0 auto;
    }

    .service-item {
        background: linear-gradient(135deg, rgba(102, 126, 234, 0.2) 0%, rgba(118, 75, 162, 0.2) 100%);
        color: white;
        padding: 30px;
        border-radius: 16px;
        text-align: center;
        font-size: 1.1em;
        font-weight: 600;
        border: 1px solid rgba(102, 126, 234, 0.3);
        backdrop-filter: blur(10px);
        transition: all 0.3s ease;
    }

    .service-item:hover {
        transform: scale(1.05);
        background: linear-gradient(135deg, rgba(102, 126, 234, 0.3) 0%, rgba(118, 75, 162, 0.3) 100%);
        box-shadow: 0 10px 40px rgba(102, 126, 234, 0.3);
    }

    .trust {
        padding: 100px 20px;
        background: #0a0a0a;
        text-align: center;
    }

    .trust h2 {
        font-size: 3em;
        margin-bottom: 30px;
        font-weight: 800;
        background: linear-gradient(135deg, #fff 0%, #b8b9ff 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        letter-spacing: -1px;
    }

    .trust > p {
        color: #a0a0a0;
        font-size: 1.3em;
        margin-bottom: 60px;
    }

    .stats {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 50px;
        max-width: 900px;
        margin: 0 auto;
    }

    .stat {
        text-align: center;
        padding: 30px;
        background: linear-gradient(135deg, rgba(255,255,255,0.05) 0%, rgba(255,255,255,0.02) 100%);
        border-radius: 20px;
        border: 1px solid rgba(255,255,255,0.1);
        backdrop-filter: blur(10px);
    }

    .stat-number {
        font-size: 3.5em;
        font-weight: 800;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
    }

    .stat-label {
        font-size: 1.2em;
        margin-top: 10px;
        color: #a0a0a0;
    }

    .cta-section {
        padding: 120px 20px;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        text-align: center;
        position: relative;
        overflow: hidden;
    }

    .cta-section::before {
        content: '';
        position: absolute;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background: radial-gradient(circle at 30% 50%, rgba(255, 255, 255, 0.1) 0%, transparent 50%),
                    radial-gradient(circle at 70% 80%, rgba(255, 255, 255, 0.08) 0%, transparent 50%);
        pointer-events: none;
    }

    .cta-content {
        position: relative;
        z-index: 1;
    }

    .cta-section h2 {
        font-size: 3.2em;
        margin-bottom: 30px;
        font-weight: 800;
        letter-spacing: -1px;
    }

    .cta-section p {
        font-size: 1.4em;
        margin-bottom: 50px;
        opacity: 0.95;
    }

    .contact-info {
        background: transparent;
        backdrop-filter: none;
        color: #fff;
        padding: 20px 20px;
        border-radius: 0;
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
        gap: 15px;
        margin-top: 30px;
        box-shadow: none;
        border: none;
        max-width: 800px;
        width: 100%;
    }

    .contact-info h3 {
        display: none;
    }

    .contact-item {
        display: flex;
        flex-direction: column;
        align-items: center;
        margin: 0;
        padding: 15px;
        background: rgba(255, 255, 255, 0.1);
        border-radius: 12px;
        transition: all 0.3s ease;
        backdrop-filter: blur(10px);
        border: 1px solid rgba(255, 255, 255, 0.2);
    }

    .contact-item:hover {
        background: rgba(255, 255, 255, 0.15);
        transform: translateY(-5px);
    }

    .contact-icon {
        font-size: 1.8em;
        margin-right: 0;
        margin-bottom: 0px;
        min-width: auto;
        text-align: center;
        display: none;
    }

    .contact-details {
        flex: 1;
        text-align: center;
    }

    .contact-label {
        font-size: 0.8em;
        color: rgba(255, 255, 255, 0.7);
        font-weight: 600;
        text-transform: uppercase;
        letter-spacing: 0.5px;
        margin-bottom: 8px;
    }

    .contact-value {
        font-size: 1em;
        color: #fff;
        font-weight: 600;
    }

    .contact-value a {
        color: #fff;
        text-decoration: none;
        font-weight: 600;
        transition: all 0.3s ease;
    }

    .contact-value a:hover {
        color: #b8b9ff;
    }

    .address-line {
        line-height: 1.5;
        font-size: 0.95em;
    }

    .contact-form-section {
        padding: 100px 20px;
        background: #0a0a0a;
        position: relative;
    }

    .contact-form-section h2 {
        text-align: center;
        font-size: 3em;
        margin-bottom: 20px;
        font-weight: 800;
        background: linear-gradient(135deg, #fff 0%, #b8b9ff 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        letter-spacing: -1px;
    }

    .contact-form-section > p {
        text-align: center;
        color: #a0a0a0;
        font-size: 1.3em;
        margin-bottom: 60px;
    }

    .contact-form {
        max-width: 700px;
        margin: 0 auto;
        background: linear-gradient(135deg, rgba(255,255,255,0.05) 0%, rgba(255,255,255,0.02) 100%);
        padding: 50px;
        border-radius: 20px;
        backdrop-filter: blur(10px);
        border: 1px solid rgba(255,255,255,0.1);
    }

    .form-group {
        margin-bottom: 25px;
    }

    .form-group label {
        display: block;
        color: #fff;
        font-weight: 600;
        margin-bottom: 8px;
        font-size: 1em;
    }

    .form-group input,
    .form-group textarea,
    .form-group select {
        width: 100%;
        padding: 15px;
        background: rgba(255, 255, 255, 0.08);
        border: 1px solid rgba(255, 255, 255, 0.2);
        border-radius: 10px;
        color: #fff;
        font-size: 1em;
        font-family: inherit;
        transition: all 0.3s ease;
    }

    .form-group input:focus,
    .form-group textarea:focus,
    .form-group select:focus {
        outline: none;
        background: rgba(255, 255, 255, 0.12);
        border-color: #667eea;
        box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.2);
    }

    .form-group textarea {
        min-height: 120px;
        resize: vertical;
    }

    .form-group input::placeholder,
    .form-group textarea::placeholder {
        color: rgba(255, 255, 255, 0.4);
    }

    .submit-btn {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        padding: 18px 60px;
        font-size: 1.2em;
        border: none;
        border-radius: 12px;
        cursor: pointer;
        font-weight: 700;
        width: 100%;
        transition: all 0.3s ease;
        box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
    }

    .submit-btn:hover {
        transform: translateY(-3px);
        box-shadow: 0 15px 40px rgba(102, 126, 234, 0.4);
    }

    footer {
        background: #000;
        color: #666;
        text-align: center;
        padding: 40px 20px;
        font-size: 0.95em;
    }

    .whatsapp-float {
        position: fixed;
        width: 60px;
        height: 60px;
        bottom: 30px;
        right: 30px;
        background-color: #25d366;
        color: #FFF;
        border-radius: 50px;
        text-align: center;
        font-size: 35px;
        box-shadow: 0 8px 25px rgba(37, 211, 102, 0.4);
        z-index: 100;
        display: flex;
        align-items: center;
        justify-content: center;
        cursor: pointer;
        transition: all 0.3s ease;
        text-decoration: none;
    }

    .whatsapp-float:hover {
        background-color: #20ba5a;
        transform: scale(1.1);
        box-shadow: 0 12px 35px rgba(37, 211, 102, 0.6);
    }

    .whatsapp-float::before {
        content: '';
        position: absolute;
        width: 100%;
        height: 100%;
        border-radius: 50%;
        border: 2px solid #25d366;
        animation: whatsappPulse 1.5s ease-out infinite;
    }

    @keyframes whatsappPulse {
        0% {
            transform: scale(1);
            opacity: 1;
        }
        100% {
            transform: scale(1.4);
            opacity: 0;
        }
    }

    @media (max-width: 768px) {
        .hero h1 {
            font-size: 2.5em;
        }

        .hero p {
            font-size: 1.1em;
        }

        .features h2, .services h2, .trust h2 {
            font-size: 2em;
        }

        .cta-section h2 {
            font-size: 2.2em;
        }
    }
</style>
```

</head>
<body>
    <div class="hero">
        <div class="logo">
            <div class="logo-icon">
                <div class="logo-icon-inner"></div>
            </div>
            <div class="logo-text">Data<span>Doctor</span></div>
        </div>
        <div class="hero-content">
            <div class="container">
                <h1>Lost Your Data?<br>We'll Get It Back.</h1>
                <p>Professional data recovery services for hard drives, SSDs, phones, and more</p>
                <button class="cta-button" onclick="document.getElementById('contact').scrollIntoView({behavior: 'smooth'})">Get Free Consultation</button>
            </div>
        </div>
    </div>

```
<div class="features">
    <div class="container">
        <h2>Why Choose Us?</h2>
        <div class="feature-grid">
            <div class="feature-card">
                <div class="feature-icon"></div>
                <h3>100% Confidential</h3>
                <p>Your data privacy is our top priority. All recoveries are handled with strict confidentiality protocols.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon"></div>
                <h3>Fast Turnaround</h3>
                <p>Emergency services available. Most recoveries completed within 24-48 hours.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon"></div>
                <h3>No Data, No Fee</h3>
                <p>You only pay if we successfully recover your data. Free evaluation included.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon"></div>
                <h3>Expert Technicians</h3>
                <p>Certified specialists with years of experience in data recovery.</p>
            </div>
        </div>
    </div>
</div>

<div class="services">
    <div class="container">
        <h2>What We Recover</h2>
        <div class="service-list">
            <div class="service-item">Hard Drives (HDD)</div>
            <div class="service-item">Solid State Drives (SSD)</div>
            <div class="service-item">Smartphones & Tablets</div>
            <div class="service-item">USB Flash Drives</div>
            <div class="service-item">Memory Cards (SD/microSD)</div>
            <div class="service-item">Laptops & Desktops</div>
        </div>
    </div>
</div>

<div class="trust">
    <div class="container">
        <h2>Trusted by Thousands</h2>
        <p>We've helped individuals and businesses recover their valuable data</p>
        <div class="stats">
            <div class="stat">
                <div class="stat-number">98%</div>
                <div class="stat-label">Success Rate</div>
            </div>
            <div class="stat">
                <div class="stat-number">5000+</div>
                <div class="stat-label">Happy Clients</div>
            </div>
            <div class="stat">
                <div class="stat-number">24/7</div>
                <div class="stat-label">Support Available</div>
            </div>
        </div>
    </div>
</div>

<div class="cta-section" id="contact">
    <div class="cta-content">
        <div class="container">
            <h2>Don't Lose Hope - We Can Help</h2>
            <p>Contact us now for a free evaluation and quote</p>
            <button class="cta-button">Call Now: 083 100 0200</button>
            <div class="contact-info">
                <div class="contact-item">
                    <div class="contact-details">
                        <div class="contact-label">Phone</div>
                        <div class="contact-value"><a href="tel:0831000200">083 100 0200</a></div>
                    </div>
                </div>

                <div class="contact-item">
                    <div class="contact-details">
                        <div class="contact-label">Email</div>
                        <div class="contact-value"><a href="mailto:datadoctorrecovery@outlook.com">datadoctorrecovery@outlook.com</a></div>
                    </div>
                </div>

                <div class="contact-item">
                    <div class="contact-details">
                        <div class="contact-label">Address</div>
                        <div class="contact-value address-line">
                            BBQ Business Centre<br>
                            Shankill, Dublin 18<br>
                            D18 ND39
                        </div>
                    </div>
                </div>
            </div>
            <p> Visit us at your nearest location</p>
            <a href="mailto:datadoctorrecovery@outlook.com" class="cta-button" style="display: inline-block; margin-top: 20px;"> Email Us</a>
        </div>
    </div>
</div>

<div class="contact-form-section">
    <div class="container">
        <h2>Get a Free Quote</h2>
        <p>Fill out the form below and we'll get back to you within 24 hours</p>

        <form class="contact-form" action="https://formsubmit.co/datadoctorrecovery@outlook.com" method="POST">
            <div class="form-group">
                <label for="name">Full Name *</label>
                <input type="text" id="name" name="name" placeholder="John Doe" required>
            </div>

            <div class="form-group">
                <label for="email">Email Address *</label>
                <input type="email" id="email" name="email" placeholder="john@example.com" required>
            </div>

            <div class="form-group">
                <label for="phone">Phone Number *</label>
                <input type="tel" id="phone" name="phone" placeholder="083 123 4567" required>
            </div>

            <div class="form-group">
                <label for="device">Device Type *</label>
                <select id="device" name="device" required>
                    <option value="">Select device type...</option>
                    <option value="Hard Drive (HDD)">Hard Drive (HDD)</option>
                    <option value="Solid State Drive (SSD)">Solid State Drive (SSD)</option>
                    <option value="Smartphone/Tablet">Smartphone/Tablet</option>
                    <option value="USB Flash Drive">USB Flash Drive</option>
                    <option value="Memory Card">Memory Card (SD/microSD)</option>
                    <option value="Laptop/Desktop">Laptop/Desktop</option>
                    <option value="Other">Other</option>
                </select>
            </div>

            <div class="form-group">
                <label for="message">Tell us about your data loss issue *</label>
                <textarea id="message" name="message" placeholder="Please describe what happened and what type of data you need recovered..." required></textarea>
            </div>

            <input type="hidden" name="_subject" value="New Data Recovery Inquiry - Data Doctor">
            <input type="hidden" name="_captcha" value="false">
            <input type="text" name="_honey" style="display:none">

            <button type="submit" class="submit-btn">Send Inquiry</button>
        </form>
    </div>
</div>

<footer>
    <p>&copy; 2026 Data Recovery Services. All rights reserved.</p>
</footer>

<a href="https://wa.me/353831000200?text=Hi%2C%20I%20need%20help%20with%20data%20recovery" class="whatsapp-float" target="_blank" aria-label="Chat on WhatsApp">
    <svg viewBox="0 0 32 32" width="35" height="35" fill="white">
        <path d="M16 0c-8.837 0-16 7.163-16 16 0 2.825 0.737 5.607 2.137 8.048l-2.137 7.952 7.933-2.127c2.42 1.37 5.173 2.127 8.067 2.127 8.837 0 16-7.163 16-16s-7.163-16-16-16zM16 29.467c-2.482 0-4.908-0.646-7.07-1.87l-0.507-0.292-4.713 1.262 1.262-4.669-0.292-0.508c-1.207-2.100-1.847-4.507-1.847-6.390 0-7.444 6.056-13.5 13.5-13.5s13.5 6.056 13.5 13.5-6.056 13.467-13.833 13.467zM21.967 18.567c-0.327-0.163-1.933-0.953-2.233-1.063s-0.517-0.163-0.733 0.163-0.842 1.063-1.033 1.279-0.383 0.245-0.708 0.082-1.383-0.51-2.633-1.625c-0.975-0.868-1.633-1.937-1.825-2.263s-0.018-0.502 0.145-0.664c0.148-0.145 0.327-0.383 0.492-0.573s0.218-0.327 0.327-0.545 0.055-0.41-0.028-0.573-0.733-1.765-1.005-2.417c-0.265-0.633-0.533-0.547-0.733-0.556-
```
