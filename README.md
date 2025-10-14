<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Moram Raviteja Reddy - M.Tech VLSI System Design | RTL Design & Verification Enthusiast | RISC-V | ASIC | SoC">
    <meta name="keywords" content="VLSI Design, RTL, Verification, RISC-V, ASIC, SystemVerilog, UVM, Chip Design">
    <meta name="author" content="Moram Raviteja Reddy">
    <title>Moram Raviteja Reddy | VLSI Portfolio</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght:400;700;900&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #00FF9D;
            --accent: #00E0C0;
            --bg: #0D1117;
            --card-bg: #161B22;
            --text: #FFFFFF;
            --gradient: linear-gradient(90deg, #00FF9D, #00E0C0);
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: var(--bg);
            color: var(--text);
            overflow-x: hidden;
            line-height: 1.6;
        }

        h1, h2, h3 {
            font-family: 'Orbitron', sans-serif;
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(13, 17, 23, 0.95);
            backdrop-filter: blur(10px);
            padding: 1rem 5%;
            z-index: 1000;
            border-bottom: 2px solid var(--primary);
        }

        nav .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
        }

        nav .logo {
            font-size: 1.5rem;
            font-weight: 900;
            background: var(--gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            color: var(--text);
            text-decoration: none;
            transition: all 0.3s ease;
            position: relative;
        }

        nav a:hover {
            color: var(--primary);
        }

        nav a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--gradient);
            transition: width 0.3s ease;
        }

        nav a:hover::after {
            width: 100%;
        }

        .menu-toggle {
            display: none;
            flex-direction: column;
            cursor: pointer;
        }

        .menu-toggle span {
            width: 25px;
            height: 3px;
            background: var(--primary);
            margin: 3px 0;
            transition: 0.3s;
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
            padding: 100px 5% 50px;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: 
                radial-gradient(circle at 20% 50%, rgba(0, 255, 157, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(0, 224, 192, 0.1) 0%, transparent 50%);
            animation: pulse 8s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 0.5; }
            50% { opacity: 1; }
        }

        .circuit-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            opacity: 0.05;
            background-image: 
                repeating-linear-gradient(0deg, transparent, transparent 50px, var(--primary) 50px, var(--primary) 51px),
                repeating-linear-gradient(90deg, transparent, transparent 50px, var(--primary) 50px, var(--primary) 51px);
            animation: moveCircuit 20s linear infinite;
        }

        @keyframes moveCircuit {
            0% { transform: translate(0, 0); }
            100% { transform: translate(50px, 50px); }
        }

        .hero-content {
            max-width: 1200px;
            text-align: center;
            position: relative;
            z-index: 1;
        }

        .hero-banner {
            background: var(--gradient);
            padding: 1.5rem 3rem;
            border-radius: 50px;
            margin-bottom: 3rem;
            animation: glow 2s ease-in-out infinite;
            box-shadow: 0 0 30px rgba(0, 255, 157, 0.5);
        }

        @keyframes glow {
            0%, 100% { box-shadow: 0 0 30px rgba(0, 255, 157, 0.5); }
            50% { box-shadow: 0 0 50px rgba(0, 255, 157, 0.8); }
        }

        .hero-banner h1 {
            font-size: 2rem;
            color: var(--bg);
            margin-bottom: 0.5rem;
        }

        .hero-banner p {
            font-size: 1.2rem;
            color: var(--bg);
        }

        .hero-title {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            background: var(--gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero-subtitle {
            font-size: 1.5rem;
            color: var(--accent);
            margin-bottom: 2rem;
        }

        .cta-buttons {
            display: flex;
            gap: 2rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            padding: 1rem 2.5rem;
            border: 2px solid var(--primary);
            background: transparent;
            color: var(--primary);
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            transition: all 0.3s ease;
            cursor: pointer;
            font-size: 1rem;
        }

        .btn:hover {
            background: var(--primary);
            color: var(--bg);
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(0, 255, 157, 0.4);
        }

        .btn-primary {
            background: var(--gradient);
            color: var(--bg);
            border: none;
        }

        /* Section Styles */
        section {
            padding: 100px 5%;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            font-size: 2.5rem;
            text-align: center;
            margin-bottom: 3rem;
            position: relative;
            display: inline-block;
            left: 50%;
            transform: translateX(-50%);
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 0;
            width: 100%;
            height: 3px;
            background: var(--gradient);
        }

        /* About Section */
        .about-content {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 3rem;
            align-items: center;
        }

        .profile-img {
            width: 100%;
            max-width: 300px;
            border-radius: 20px;
            border: 3px solid var(--primary);
            box-shadow: 0 0 30px rgba(0, 255, 157, 0.3);
            transition: all 0.3s ease;
        }

        .profile-img:hover {
            transform: scale(1.05);
            box-shadow: 0 0 50px rgba(0, 255, 157, 0.6);
        }

        .about-text {
            font-size: 1.1rem;
            line-height: 1.8;
        }

        .about-text p {
            margin-bottom: 1.5rem;
        }

        /* Skills Section */
        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .skill-card {
            background: var(--card-bg);
            padding: 2rem;
            border-radius: 15px;
            border: 2px solid transparent;
            transition: all 0.3s ease;
        }

        .skill-card:hover {
            border-color: var(--primary);
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0, 255, 157, 0.2);
        }

        .skill-card h3 {
            color: var(--primary);
            margin-bottom: 1rem;
            font-size: 1.3rem;
        }

        .skill-list {
            list-style: none;
        }

        .skill-list li {
            padding: 0.5rem 0;
            border-bottom: 1px solid rgba(0, 255, 157, 0.1);
        }

        .skill-list li:last-child {
            border-bottom: none;
        }

        /* Projects Section */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .project-card {
            background: var(--card-bg);
            border-radius: 15px;
            overflow: hidden;
            border: 2px solid transparent;
            transition: all 0.3s ease;
            position: relative;
        }

        .project-card:hover {
            border-color: var(--primary);
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(0, 255, 157, 0.3);
        }

        .project-icon {
            font-size: 3rem;
            text-align: center;
            padding: 2rem;
            background: rgba(0, 255, 157, 0.1);
        }

        .project-content {
            padding: 1.5rem;
        }

        .project-content h3 {
            color: var(--primary);
            margin-bottom: 1rem;
        }

        .project-content p {
            margin-bottom: 1.5rem;
        }

        /* Education Section */
        .timeline {
            position: relative;
            padding-left: 3rem;
        }

        .timeline::before {
            content: '';
            position: absolute;
            left: 0;
            top: 0;
            bottom: 0;
            width: 3px;
            background: var(--gradient);
        }

        .timeline-item {
            position: relative;
            padding: 2rem;
            background: var(--card-bg);
            border-radius: 15px;
            margin-bottom: 2rem;
            border: 2px solid transparent;
            transition: all 0.3s ease;
        }

        .timeline-item::before {
            content: '';
            position: absolute;
            left: -3.5rem;
            top: 2rem;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: var(--primary);
            border: 3px solid var(--bg);
            box-shadow: 0 0 20px rgba(0, 255, 157, 0.5);
        }

        .timeline-item:hover {
            border-color: var(--primary);
            transform: translateX(10px);
        }

        .timeline-item h3 {
            color: var(--primary);
            margin-bottom: 0.5rem;
        }

        .timeline-item .cgpa {
            color: var(--accent);
            font-weight: 600;
        }

        /* Certifications */
        .cert-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
        }

        .cert-badge {
            background: var(--card-bg);
            padding: 1.5rem;
            border-radius: 15px;
            border: 2px solid transparent;
            transition: all 0.3s ease;
            text-align: center;
        }

        .cert-badge:hover {
            border-color: var(--primary);
            box-shadow: 0 0 30px rgba(0, 255, 157, 0.2);
        }

        .cert-badge i {
            font-size: 2rem;
            color: var(--primary);
            margin-bottom: 1rem;
        }

        /* GitHub Stats */
        .stats-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            justify-items: center;
        }

        .stats-container img {
            width: 100%;
            max-width: 500px;
            border-radius: 15px;
            border: 2px solid var(--primary);
        }

        /* Contact Section */
        .contact-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
        }

        .contact-form {
            background: var(--card-bg);
            padding: 2rem;
            border-radius: 15px;
            border: 2px solid var(--primary);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: var(--primary);
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 1rem;
            background: var(--bg);
            border: 2px solid rgba(0, 255, 157, 0.3);
            border-radius: 10px;
            color: var(--text);
            font-family: 'Poppins', sans-serif;
            transition: all 0.3s ease;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 20px rgba(0, 255, 157, 0.2);
        }

        .contact-links {
            display: flex;
            flex-direction: column;
            gap: 2rem;
        }

        .contact-link {
            display: flex;
            align-items: center;
            gap: 1rem;
            padding: 1.5rem;
            background: var(--card-bg);
            border-radius: 15px;
            border: 2px solid transparent;
            transition: all 0.3s ease;
            text-decoration: none;
            color: var(--text);
        }

        .contact-link:hover {
            border-color: var(--primary);
            transform: translateX(10px);
        }

        .contact-link i {
            font-size: 2rem;
            color: var(--primary);
        }

        /* Footer */
        footer {
            background: var(--card-bg);
            padding: 3rem 5%;
            text-align: center;
            border-top: 2px solid var(--primary);
        }

        .footer-quote {
            font-style: italic;
            font-size: 1.2rem;
            margin-bottom: 1rem;
            color: var(--accent);
        }

        .footer-cta {
            font-size: 1.1rem;
            margin-top: 2rem;
        }

        /* Responsive */
        @media (max-width: 768px) {
            nav ul {
                position: fixed;
                top: 70px;
                left: -100%;
                width: 100%;
                height: calc(100vh - 70px);
                background: var(--bg);
                flex-direction: column;
                align-items: center;
                justify-content: center;
                transition: left 0.3s ease;
            }

            nav ul.active {
                left: 0;
            }

            .menu-toggle {
                display: flex;
            }

            .hero-title {
                font-size: 2rem;
            }

            .hero-banner h1 {
                font-size: 1.5rem;
            }

            .about-content,
            .contact-content {
                grid-template-columns: 1fr;
            }

            .timeline {
                padding-left: 2rem;
            }

            .cta-buttons {
                flex-direction: column;
                align-items: center;
            }
        }

        .wave-divider {
            width: 100%;
            height: 100px;
            background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 1200 100'%3E%3Cpath fill='%2300FF9D' d='M0,50 Q300,0 600,50 T1200,50 L1200,100 L0,100 Z' opacity='0.2'/%3E%3C/svg%3E") repeat-x;
            background-size: contain;
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav>
        <div class="container">
            <div class="logo">TEJAR-EDDY</div>
            <div class="menu-toggle" onclick="toggleMenu()">
                <span></span>
                <span></span>
                <span></span>
            </div>
            <ul id="navMenu">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#skills">Skills</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#education">Education</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="circuit-bg"></div>
        <div class="hero-content">
            <div class="hero-banner">
                <h1>🚀 Open to Internship & Full-Time Opportunities</h1>
                <p>Turning circuits into intelligence ⚙️ — RTL | RISC-V | SoC | ASIC</p>
            </div>
            <h1 class="hero-title">MORAM RAVITEJA REDDY</h1>
            <p class="hero-subtitle">M.Tech (VLSI System Design) | RTL Design & Verification Enthusiast</p>
            <div class="cta-buttons">
                <a href="#contact" class="btn btn-primary">Hire Me</a>
                <a href="#projects" class="btn">View Projects</a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about">
        <h2 class="section-title">About Me</h2>
        <div class="about-content">
            <img src="https://via.placeholder.com/300x300/161B22/00FF9D?text=MRR" alt="Profile" class="profile-img">
            <div class="about-text">
                <p>I'm an M.Tech VLSI System Design student passionate about RTL Design, Functional Verification, and RISC-V Architecture. I aim to contribute to semiconductor innovation through custom SoC architectures and AI-based hardware acceleration.</p>
                <p>Seeking internship or full-time roles to gain hands-on experience in chip design and verification. My focus is on designing innovative silicon architectures integrating AI-assisted logic for medical imaging, embedded vision, and chip-level acceleration.</p>
                <a href="#" class="btn">Download Resume</a>
            </div>
        </div>
    </section>

    <div class="wave-divider"></div>

    <!-- Skills Section -->
    <section id="skills">
        <h2 class="section-title">Technical Skills</h2>
        <div class="skills-grid">
            <div class="skill-card">
                <h3><i class="fas fa-microchip"></i> VLSI Design</h3>
                <ul class="skill-list">
                    <li>RTL Design</li>
                    <li>Logic Synthesis</li>
                    <li>Timing Analysis</li>
                    <li>ASIC Design Flow</li>
                </ul>
            </div>
            <div class="skill-card">
                <h3><i class="fas fa-check-circle"></i> Verification</h3>
                <ul class="skill-list">
                    <li>Verilog</li>
                    <li>SystemVerilog</li>
                    <li>UVM Methodology</li>
                    <li>Functional Coverage</li>
                </ul>
            </div>
            <div class="skill-card">
                <h3><i class="fas fa-tools"></i> EDA Tools</h3>
                <ul class="skill-list">
                    <li>Xilinx Vivado</li>
                    <li>Mentor QuestaSim</li>
                    <li>Synopsys VCS</li>
                    <li>Cadence Xcelium</li>
                </ul>
            </div>
            <div class="skill-card">
                <h3><i class="fas fa-network-wired"></i> Protocols</h3>
                <ul class="skill-list">
                    <li>AXI / AHB / APB</li>
                    <li>SPI / UART / I2C</li>
                    <li>PCIe</li>
                    <li>USB</li>
                </ul>
            </div>
            <div class="skill-card">
                <h3><i class="fas fa-code"></i> Languages</h3>
                <ul class="skill-list">
                    <li>C Programming</li>
                    <li>Python</li>
                    <li>Perl Scripting</li>
                    <li>TCL</li>
                </ul>
            </div>
            <div class="skill-card">
                <h3><i class="fas fa-star"></i> Specializations</h3>
                <ul class="skill-list">
                    <li>RISC-V Architecture</li>
                    <li>Pipeline Design</li>
                    <li>SoC Integration</li>
                    <li>Low Power Design</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects">
        <h2 class="section-title">Featured Projects</h2>
        <div class="projects-grid">
            <div class="project-card">
                <div class="project-icon">🧠</div>
                <div class="project-content">
                    <h3>RISC-V RV32ISC Project</h3>
                    <p>Custom RISC-V CPU core designed for medical AI operations with optimized instruction set.</p>
                    <a href="https://github.com/TEJAR-EDDY/RISC_V_RV32ISC_PROJECT" target="_blank" class="btn">View Repo</a>
                </div>
            </div>
            <div class="project-card">
                <div class="project-icon">⚙️</div>
                <div class="project-content">
                    <h3>AXI4 Protocol Design</h3>
                    <p>AMBA AXI4 bus implementation with comprehensive verification coverage and testbenches.</p>
                    <a href="https://github.com/TEJAR-EDDY/VLSI_MAJOR_PROJECTS/tree/main/ONCHIP_AMBA_PROTOCOLS/AXI" target="_blank" class="btn">View Repo</a>
                </div>
            </div>
            <div class="project-card">
                <div class="project-icon">🔄</div>
                <div class="project-content">
                    <h3>AHB-APB Bridge</h3>
                    <p>Bus interface bridging high-speed AHB and low-power APB domains with proper handshaking.</p>
                    <a href="https://github.com/TEJAR-EDDY/VLSI_MAJOR_PROJECTS/tree/main/ONCHIP_AMBA_PROTOCOLS/AHB_APB_BRIDGE" target="_blank" class="btn">View Repo</a>
                </div>
            </div>
            <div class="project-card">
                <div class="project-icon">🔬</div>
                <div class="project-content">
                    <h3>I2C Master-Slave Protocol</h3>
                    <p>Complete I2C implementation supporting arbitration, ACK/NACK, and comprehensive error detection.</p>
                    <a href="https://github.com/TEJAR-EDDY/VLSI_MAJOR_PROJECTS/tree/main/PERIPHERAL_PROTOCOLS/I2C" target="_blank" class="btn">View Repo</a>
                </div>
            </div>
            <div class="project-card">
                <div class="project-icon">⚡</div>
                <div class="project-content">
                    <h3>Asynchronous FIFO</h3>
                    <p>Dual-clock domain FIFO design with proper clock domain crossing (CDC) verification techniques.</p>
                    <a href="https://github.com/TEJAR-EDDY/VLSI_MINI_PROJECTS_FE/tree/main/synchronous_asynchronous_fifo" target="_blank" class="btn">View Repo</a>
                </div>
            </div>
        </div>
    </section>

    <div class="wave-divider"></div>

    <!-- Education Section -->
    <section id="education">
        <h2 class="section-title">Education</h2>
        <div class="timeline">
            <div class="timeline-item">
                <h3>M.Tech in VLSI System Design</h3>
                <p>JNTU Anantapur</p>
                <p class="cgpa">CGPA: 8.83/10</p>
                <p>2023 - 2025</p>
            </div>
            <div class="timeline-item">
                <h3>B.Tech in Electronics & Communication Engineering</h3>
                <p>AITS Rajampet</p>
                <p class="cgpa">CGPA: 8.86/10</p>
                <p>2019 - 2023</p>
            </div>
            <div class="timeline-item">
                <h3>Intermediate (MPC)</h3>
                <p>Sri Chaitanya Junior College</p>
                <p class="cgpa">CGPA: 9.78/10</p>
                <p>2017 - 2019</p>
            </div>
            <div class="timeline-item">
                <h3>Secondary School Certificate</h3>
                <p>Sri Saraswathi Shish Mandir</p>
                <p class="cgpa">CGPA: 9.3/10</p>
                <p>2017</p>
            </div>
        </div>
    </section>

    <!-- Certifications Section -->
    <section id="certifications">
        <h2 class="section-title">Certifications</h2>
        <div class="cert-grid">
            <div class="cert-badge">
                <i class="fas fa-certificate"></i>
                <h3>ASIC Verification Methodologies</h3>
                <p>2024</p>
            </div>
            <div class="cert-badge">
                <i class="fas fa-certificate"></i>
                <h3>Emerging Trends in Semiconductor Technologies</h3>
                <p>2024</p>
            </div>
            <div class="cert-badge">
                <i class="fas fa-certificate"></i>
                <h3>Chip Design</h3>
                <p>AICTE ATAL - 2023</p>
            </div>
            <div class="cert-badge">
                <i class="fas fa-certificate"></i>
                <h3>RTL to GDS Flow</h3>
                <p>NPTEL</p>
            </div>
            <div class="cert-badge">
                <i class="fas fa-certificate"></i>
                <h3>Digital Design with Verilog</h3>
                <p>NPTEL</p>
            </div>
        </div>
    </section>

    <!-- GitHub Stats -->
    <section id="github-stats">
        <h2 class="section-title">GitHub Statistics</h2>
        <div class="stats-container">
            <img src="https://github-readme-stats.vercel.app/api?username=TEJAR-EDDY&show_icons=true&theme=react&hide_border=true&bg_color=0D1117&title_color=00FF9D&icon_color=00E0C0" alt="GitHub Stats">
            <img src="https://github-readme-streak-stats.herokuapp.com/?user=TEJAR-EDDY&theme=react&hide_border=true&background=0D1117&ring=00FF9D&fire=00E0C0" alt="GitHub Streak">
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <h2 class="section-title">Get In Touch</h2>
        <div class="contact-content">
            <form class="contact-form" id="contactForm">
                <div class="form-group">
                    <label for="name">Name</label>
                    <input type="text" id="name" name="name" required>
                </div>
                <div class="form-group">
                    <label for="email">Email</label>
                    <input type="email" id="email" name="email" required>
                </div>
                <div class="form-group">
                    <label for="message">Message</label>
                    <textarea id="message" name="message" rows="5" required></textarea>
                </div>
                <button type="submit" class="btn btn-primary">Send Message</button>
            </form>
            
            <div class="contact-links">
                <a href="https://www.linkedin.com/in/ravitejamoram/" target="_blank" class="contact-link">
                    <i class="fab fa-linkedin"></i>
                    <div>
                        <h3>LinkedIn</h3>
                        <p>Connect with me professionally</p>
                    </div>
                </a>
                <a href="https://github.com/TEJAR-EDDY" target="_blank" class="contact-link">
                    <i class="fab fa-github"></i>
                    <div>
                        <h3>GitHub</h3>
                        <p>Check out my projects</p>
                    </div>
                </a>
                <a href="mailto:moramraviteja@gmail.com" class="contact-link">
                    <i class="fas fa-envelope"></i>
                    <div>
                        <h3>Email</h3>
                        <p>moramraviteja@gmail.com</p>
                    </div>
                </a>
                <a href="#" class="contact-link">
                    <i class="fas fa-map-marker-alt"></i>
                    <div>
                        <h3>Location</h3>
                        <p>Kadapa, Andhra Pradesh, India</p>
                    </div>
                </a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p class="footer-quote">"Chips are not just circuits — they are ideas made of silicon." — Moram Raviteja Reddy</p>
        <p class="footer-cta">⚡ Thank you for visiting — let's connect and design the future of silicon intelligence!</p>
        <p style="margin-top: 2rem; opacity: 0.7;">&copy; 2024 Moram Raviteja Reddy. All rights reserved.</p>
    </footer>

    <script>
        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                    // Close mobile menu if open
                    document.getElementById('navMenu').classList.remove('active');
                }
            });
        });

        // Mobile menu toggle
        function toggleMenu() {
            document.getElementById('navMenu').classList.toggle('active');
        }

        // Form submission
        document.getElementById('contactForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const formData = {
                name: document.getElementById('name').value,
                email: document.getElementById('email').value,
                message: document.getElementById('message').value
            };
            
            // Here you can integrate with EmailJS or Formspree
            // For now, we'll show an alert
            alert('Thank you for reaching out! I will get back to you soon.');
            this.reset();
        });

        // Navbar background on scroll
        window.addEventListener('scroll', function() {
            const nav = document.querySelector('nav');
            if (window.scrollY > 100) {
                nav.style.background = 'rgba(13, 17, 23, 0.98)';
            } else {
                nav.style.background = 'rgba(13, 17, 23, 0.95)';
            }
        });

        // Intersection Observer for animations
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver(function(entries) {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        // Observe all sections
        document.querySelectorAll('section').forEach(section => {
            section.style.opacity = '0';
            section.style.transform = 'translateY(20px)';
            section.style.transition = 'all 0.6s ease-out';
            observer.observe(section);
        });

        // Observe cards
        document.querySelectorAll('.skill-card, .project-card, .timeline-item, .cert-badge').forEach(card => {
            card.style.opacity = '0';
            card.style.transform = 'translateY(20px)';
            card.style.transition = 'all 0.6s ease-out';
            observer.observe(card);
        });
    </script>
</body>
</html>
