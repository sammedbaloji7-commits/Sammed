<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sammi | Robotics Engineer</title>

<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: #0f172a;
    color: #f1f5f9;
    scroll-behavior: smooth;
}

/* NAVBAR */
nav {
    display: flex;
    justify-content: center;
    gap: 30px;
    background: rgba(2,6,23,0.9);
    padding: 15px;
    position: sticky;
    top: 0;
    backdrop-filter: blur(10px);
}
nav a {
    color: #38bdf8;
    text-decoration: none;
    font-weight: bold;
}

/* HERO */
.hero {
    height: 100vh;
    background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.9)),
    url('https://images.unsplash.com/photo-1581092919535-7146ff1b42c0');
    background-size: cover;
    background-position: center;
    text-align: center;
    display: flex;
    flex-direction: column;
    justify-content: center;
}

.hero img {
    width: 140px;
    height: 140px;
    border-radius: 50%;
    border: 4px solid #38bdf8;
    margin: auto;
}

.hero h1 {
    font-size: 50px;
    margin: 20px 0 10px;
}

.hero p {
    color: #94a3b8;
}

/* BUTTON */
.btn {
    display: inline-block;
    margin-top: 15px;
    padding: 10px 20px;
    background: #38bdf8;
    color: black;
    border-radius: 6px;
    text-decoration: none;
    font-weight: bold;
}

/* SECTION */
section {
    max-width: 900px;
    margin: auto;
    padding: 60px 20px;
    opacity: 0;
    transform: translateY(30px);
    transition: 0.6s;
}
section.show {
    opacity: 1;
    transform: translateY(0);
}

h2 {
    border-left: 4px solid #38bdf8;
    padding-left: 10px;
}

/* CARDS */
.card {
    background: #1e293b;
    padding: 20px;
    margin: 15px 0;
    border-radius: 12px;
    transition: 0.3s;
}
.card:hover {
    transform: scale(1.03);
    background: #334155;
}

/* SKILLS */
.skills span {
    display: inline-block;
    background: #38bdf8;
    color: black;
    padding: 8px 12px;
    margin: 5px;
    border-radius: 6px;
}

/* HOBBIES */
.hobby {
    display: inline-block;
    margin: 10px;
    padding: 10px 15px;
    background: #1e293b;
    border-radius: 20px;
}

/* VIDEO */
video {
    width: 100%;
    border-radius: 10px;
    margin-top: 10px;
}

/* FOOTER */
footer {
    text-align: center;
    padding: 20px;
    background: #020617;
    color: #94a3b8;
}
</style>

</head>

<body>

<!-- NAV -->
<nav>
<a href="#about">About</a>
<a href="#skills">Skills</a>
<a href="#projects">Projects</a>
<a href="#hobbies">Hobbies</a>
<a href="#contact">Contact</a>
</nav>

<!-- HERO -->
<div class="hero">
    <img src="your-photo.jpg" alt="Sammi">
    <h1>Sammi</h1>
    <p>Robotics Engineer | Automation Specialist</p>
    <a href="resume.pdf" class="btn" download>Download Resume</a>
</div>

<!-- ABOUT -->
<section id="about">
<h2>👋 About Me</h2>
<p>
Robotics Engineer with hands-on experience in industrial robot programming across KUKA, FANUC, ABB, and Yaskawa. Skilled in motion control, automation logic, and building efficient robotic solutions.
</p>
</section>

<!-- SKILLS -->
<section id="skills">
<h2>🛠️ Skills</h2>
<div class="skills">
<span>KUKA</span>
<span>FANUC</span>
<span>ABB</span>
<span>Yaskawa</span>
<span>PTP / LIN / CIRC</span>
<span>Palletizing</span>
<span>Simulation</span>
</div>
</section>

<!-- PROJECTS -->
<section id="projects">
<h2>🚀 Projects</h2>

<div class="card">
<h3>Pick & Place Automation</h3>
<p>Automated material handling using optimized robot motion.</p>
<video controls>
<source src="project1.mp4" type="video/mp4">
</video>
</div>

<div class="card">
<h3>Palletizing System</h3>
<p>Developed stacking logic with cycle time optimization.</p>
<video controls>
<source src="project2.mp4" type="video/mp4">
</video>
</div>

</section>

<!-- HOBBIES -->
<section id="hobbies">
<h2>🎯 Hobbies</h2>
<div class="hobby">🚴 Bike Riding</div>
<div class="hobby">🌇 Sunset Chasing</div>
<div class="hobby">📸 Photography</div>
<div class="hobby">💻 Learning Tech</div>
</section>

<!-- CONTACT -->
<section id="contact">
<h2>📬 Contact</h2>
<p>Email: yourmail@gmail.com</p>
<p>LinkedIn: your-linkedin-link</p>
</section>

<footer>
<p>© 2026 Sammi | Robotics Portfolio</p>
</footer>

<!-- ANIMATION SCRIPT -->
<script>
const sections = document.querySelectorAll("section");

window.addEventListener("scroll", () => {
    sections.forEach(sec => {
        const top = window.scrollY;
        const offset = sec.offsetTop - 300;

        if(top > offset){
            sec.classList.add("show");
        }
    });
});
</script>

</body>
</html>
