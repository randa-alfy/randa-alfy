```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Randa Alfy | Frontend Developer</title>

    <link rel="stylesheet" href="style.css">

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
</head>

<body>

    <!-- Navbar -->
    <header class="header">
        <nav class="navbar">
            <a href="#home" class="logo">Randa<span>.</span></a>

            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#skills">Skills</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>

            <button class="menu-btn" id="menuBtn">☰</button>
        </nav>
    </header>


    <!-- Hero -->
    <section class="hero" id="home">

        <div class="hero-content fade-in">

            <p class="welcome">WELCOME TO MY PORTFOLIO</p>

            <h1>
                Hi, I'm <span>Randa Alfy</span>
            </h1>

            <h2>Frontend Developer</h2>

            <p class="hero-text">
                I create modern, responsive and user-friendly websites
                using HTML, CSS and JavaScript.
            </p>

            <div class="hero-buttons">
                <a href="#projects" class="btn primary-btn">View Projects</a>
                <a href="#contact" class="btn secondary-btn">Contact Me</a>
            </div>

        </div>

        <div class="hero-shape"></div>

    </section>


    <!-- About -->
    <section class="section about" id="about">

        <div class="section-title fade-in">
            <p>GET TO KNOW ME</p>
            <h2>About <span>Me</span></h2>
        </div>

        <div class="about-container">

            <div class="about-image fade-in">
                <div class="profile-card">
                    <div class="profile-icon">RA</div>
                </div>
            </div>

            <div class="about-content fade-in">

                <h3>I'm Randa Alfy</h3>

                <p>
                    I am a passionate Frontend Developer interested in
                    creating clean, modern and responsive websites.
                </p>

                <p>
                    I enjoy turning ideas into interactive web experiences
                    and continuously improving my skills in web development.
                </p>

                <p>
                    My goal is to build websites that look beautiful,
                    work smoothly and provide a great user experience.
                </p>

                <a href="#contact" class="btn primary-btn">
                    Let's Talk
                </a>

            </div>

        </div>

    </section>


    <!-- Skills -->
    <section class="section skills" id="skills">

        <div class="section-title fade-in">
            <p>MY EXPERTISE</p>
            <h2>My <span>Skills</span></h2>
        </div>

        <div class="skills-container">

            <div class="skill-card fade-in">
                <div class="skill-icon">HTML</div>
                <h3>HTML</h3>
                <p>Building structured and semantic web pages.</p>
            </div>

            <div class="skill-card fade-in">
                <div class="skill-icon">CSS</div>
                <h3>CSS</h3>
                <p>Creating modern layouts, animations and designs.</p>
            </div>

            <div class="skill-card fade-in">
                <div class="skill-icon">JS</div>
                <h3>JavaScript</h3>
                <p>Adding interaction and dynamic functionality.</p>
            </div>

            <div class="skill-card fade-in">
                <div class="skill-icon">B</div>
                <h3>Bootstrap</h3>
                <p>Building responsive interfaces quickly.</p>
            </div>

            <div class="skill-card fade-in">
                <div class="skill-icon">R</div>
                <h3>Responsive Design</h3>
                <p>Designing websites for all screen sizes.</p>
            </div>

            <div class="skill-card fade-in">
                <div class="skill-icon">GH</div>
                <h3>GitHub</h3>
                <p>Managing and publishing web projects.</p>
            </div>

        </div>

    </section>


    <!-- Projects -->
    <section class="section projects" id="projects">

        <div class="section-title fade-in">
            <p>MY WORK</p>
            <h2>My <span>Projects</span></h2>
        </div>

        <div class="projects-container">

            <article class="project-card fade-in">

                <div class="project-image project-one">
                    <div class="project-overlay">
                        <span>Frontend Project</span>
                    </div>
                </div>

                <div class="project-content">
                    <h3>Modern Landing Page</h3>

                    <p>
                        A modern responsive landing page designed using
                        HTML, CSS and JavaScript with smooth animations.
                    </p>

                    <div class="project-tags">
                        <span>HTML</span>
                        <span>CSS</span>
                        <span>JavaScript</span>
                    </div>
                </div>

            </article>


            <article class="project-card fade-in">

                <div class="project-image project-two">
                    <div class="project-overlay">
                        <span>Responsive Design</span>
                    </div>
                </div>

                <div class="project-content">
                    <h3>Responsive Website</h3>

                    <p>
                        A fully responsive website that adapts smoothly
                        to mobile, tablet and desktop screens.
                    </p>

                    <div class="project-tags">
                        <span>HTML</span>
                        <span>CSS</span>
                        <span>Bootstrap</span>
                    </div>
                </div>

            </article>


            <article class="project-card fade-in">

                <div class="project-image project-three">
                    <div class="project-overlay">
                        <span>JavaScript Project</span>
                    </div>
                </div>

                <div class="project-content">
                    <h3>Interactive Web App</h3>

                    <p>
                        An interactive frontend project using JavaScript
                        to create dynamic user interactions.
                    </p>

                    <div class="project-tags">
                        <span>HTML</span>
                        <span>CSS</span>
                        <span>JavaScript</span>
                    </div>
                </div>

            </article>

        </div>

    </section>


    <!-- Contact -->
    <section class="section contact" id="contact">

        <div class="section-title fade-in">
            <p>GET IN TOUCH</p>
            <h2>Contact <span>Me</span></h2>
        </div>

        <div class="contact-container">

            <div class="contact-info fade-in">

                <h3>Let's work together</h3>

                <p>
                    Have a project idea or want to get in touch?
                    Feel free to contact me.
                </p>

                <div class="contact-item">
                    <span>✉</span>
                    <div>
                        <h4>Email</h4>
                        <a href="mailto:randaalfie@gmail.com">
                            randaalfie@gmail.com
                        </a>
                    </div>
                </div>

                <div class="contact-item">
                    <span>☎</span>
                    <div>
                        <h4>Phone</h4>
                        <a href="tel:01275294508">
                            01275294508
                        </a>
                    </div>
                </div>

                <div class="contact-item">
                    <span>in</span>
                    <div>
                        <h4>LinkedIn</h4>
                        <a href="#" target="_blank">
                            LinkedIn Profile
                        </a>
                    </div>
                </div>

                <div class="contact-item">
                    <span>GH</span>
                    <div>
                        <h4>GitHub</h4>
                        <a href="#" target="_blank">
                            GitHub Profile
                        </a>
                    </div>
                </div>

            </div>


            <form class="contact-form fade-in" id="contactForm">

                <input
                    type="text"
                    placeholder="Your Name"
                    required
                >

                <input
                    type="email"
                    placeholder="Your Email"
                    required
                >

                <textarea
                    placeholder="Your Message"
                    rows="6"
                    required
                ></textarea>

                <button type="submit" class="btn primary-btn">
                    Send Message
                </button>

            </form>

        </div>

    </section>


    <!-- Footer -->
    <footer class="footer">

        <p>
            © 2026 Randa Alfy. All Rights Reserved.
        </p>

        <p>
            Designed & Built by <span>Randa Alfy</span>
        </p>

    </footer>


    <script src="script.js"></script>

</body>
</html>
```

