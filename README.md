<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sammed Baloji | Robotics Engineer</title>

<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: #020617;
    color: #f1f5f9;
    overflow-x: hidden;
}

/* PARTICLE BACKGROUND */
#particles-js {
    position: fixed;
    width: 100%;
    height: 100%;
    z-index: -1;
}

/* NAV */
nav {
    display: flex;
    justify-content: center;
    gap: 20px;
    background: rgba(0,0,0,0.7);
    padding: 12px;
    position: sticky;
    top: 0;
    backdrop-filter: blur(10px);
}
nav a {
    color: #38bdf8;
    text-decoration: none;
    font-size: 14px;
}

/* HERO */
.hero {
    height: 100vh;
    text-align: center;
    display: flex;
    flex-direction: column;
    justify-content: center;
![Percivon LinkedIn Banner](https://github.com/user-attachments/assets/559e81e8-dbc9-46de-b64b-d028584acb79)
}

.hero img {
    width: 120px;
    border-radius: 50%;
    border: 3px solid #38bdf8;
    margin: auto;
    box-shadow: 0 0 20px #38bdf8;
}

.hero h1 {
    font-size: 40px;
}

.typing {
    color: #38bdf8;
    font-size: 18px;
}

/* GLOW BUTTON */
.btn {
    margin-top: 15px;
    padding: 10px 20px;
    background: #38bdf8;
    color: black;
    border-radius: 6px;
    text-decoration: none;
    box-shadow: 0 0 10px #38bdf8;
}

/* SECTION */
section {
    padding: 50px 15px;
    max-width: 900px;
    margin: auto;
    opacity: 0;
    transform: translateY(30px);
    transition: 0.6s;
}
section.show {
    opacity: 1;
    transform: translateY(0);
}

/* CARDS */
.card {
    background: #0f172a;
    padding: 15px;
    margin: 10px 0;
    border-radius: 10px;
    box-shadow: 0 0 10px rgba(56,189,248,0.2);
    transition: 0.3s;
}
.card:hover {
    transform: scale(1.03);
    box-shadow: 0 0 20px #38bdf8;
}

/* SKILLS */
.skills span {
    display: inline-block;
    margin: 5px;
    padding: 6px 10px;
    background: #38bdf8;
    color: black;
    border-radius: 5px;
    font-size: 13px;
}

/* MOBILE */
@media(max-width:600px){
    .hero h1 {font-size:28px;}
    nav {gap:10px;}
}

/* VIDEO */
video {
    width: 100%;
    border-radius: 8px;
    margin-top: 10px;
}

footer {
    text-align: center;
    padding: 20px;
    color: #94a3b8;
}
</style>

</head>

<body>

<div id="particles-js"></div>

<!-- NAV -->
<nav>
<a href="#about">About</a>
<a href="#skills">Skills</a>
<a href="#projects">Projects</a>
<a href="#contact">Contact</a>
</nav>

<!-- HERO -->
<div class="hero">
    <img src="your-photo.jpg">
    <h1>Sammed Baloji</h1>
    <div class="typing" id="typing"></div>
    <a href="resume.pdf" class="btn" download>Download Resume</a>
</div>

<!-- ABOUT -->
<section id="about">
<h2>About Me</h2>
<p>Mechatronics Engineer specializing in robotics programming and industrial automation, with hands-on experience in developing, commissioning, and optimizing robotic systems for industrial applications. Proficient in KUKA robots, with strong working knowledge of ABB, FANUC, Yaskawa, and Epson robotic platforms. Skilled in robot-to-PLC communication, system integration, and troubleshooting across automated production environments. Experienced in improving cycle time, enhancing system efficiency, and ensuring reliable operation through continuous optimization and debugging. Passionate about leveraging advanced automation technologies to deliver high-performance, cost-effective solutions while continuously expanding expertise in robotic programming and smart manufacturing systems.</p>
</section>

<!-- SKILLS -->
<section id="skills">
<h2>Skills</h2>
<div class="skills">
<span>Robot programming</span><span>problem solving</span><span>Training and team support</span><span>Troubleshooting</span>
<span>Time Mangement</span><span>Adaptability and Learning</span><span>Team Player</span>
</div>
</section>

<!-- PROJECTS -->
<section id="projects">
<h2>Projects</h2>

<div class="card">
<h3>Fanuc R 2000ic|Material Handling</h3>
<video controls>
<source src="project1.mp4">
</video>
</div>

<div class="card">
<h3>Fanuc LR mate SCARA|Material Handling</h3>
<video controls>
<source src="project2.mp4">
</video>
</div>
  
<div class="card">
<h3>Fanuc M 900ib|Material Handling</h3>
<video controls>
<source src="project2.mp4">
</video>
</div>
</section>

  <div class="card">
<h3>Yaskawa AR1440|Arc Welding</h3>
<video controls>
<source src="project2.mp4">
</video>
</div>
</section>

  <div class="card">
<h3>Fanuc M 900ib|Material Handling</h3>
<video controls>
<source src="project2.mp4">
</video>
</div>
</section>

  <div class="card">
<h3>Epson T6-B602S|Sealant Dispensing</h3>
<video controls>
<source src="project2.mp4">
</video>
</div>
</section>

  <div class="card">
<h3>ABB IRB 4600|Mig Welding</h3>
<video controls>
<source src="project2.mp4">
</video>
</div>
</section>

  <div class="card">
<h3>OTC DEIHEN|Mig Welding</h3>
<video controls>
<source src="project2.mp4">
</video>
</div>
</section>

   <div class="card">
<h3>Fanuc R-2000ic|Spot Welding</h3>
<video controls>
<source src="project2.mp4">
</video>
</div>
</section>

   <div class="card">
<h3>Fanuc CRX-25iA (Cobot)|Material </h3>
<video controls>
<source src="project2.mp4">
</video>
</div>
</section>

<!-- CONTACT -->
<section id="contact">
<h2>Contact</h2>
<p>Email: Sammed Baloji</p>
</section>

<footer>© Sammed Baloji Portfolio</footer>

<!-- TYPING EFFECT -->
<script>
const text = ["Robotics Engineer", "Mechatronics Engineer", "Automation Ethuist"];
let i=0, j=0, currentText="", isDeleting=false;

function type(){
    currentText = text[i];
    if(isDeleting){
        j--;
    } else {
        j++;
    }

    document.getElementById("typing").innerHTML = currentText.substring(0,j);

    if(!isDeleting && j===currentText.length){
        isDeleting=true;
        setTimeout(type,1000);
        return;
    }

    if(isDeleting && j===0){
        isDeleting=false;
        i=(i+1)%text.length;
    }

    setTimeout(type,100);
}
type();
</script>

<!-- SCROLL ANIMATION -->
<script>
const sections = document.querySelectorAll("section");
window.addEventListener("scroll",()=>{
sections.forEach(sec=>{
if(window.scrollY > sec.offsetTop-300){
sec.classList.add("show");
}
});
});
</script>

<!-- PARTICLES -->
<script src="https://cdn.jsdelivr.net/npm/particles.js"></script>
<script>
particlesJS("particles-js", {
particles: {
number: { value: 50 },
size: { value: 3 },
color: { value: "#38bdf8" },
line_linked: { enable: true }
}
});
</script>

</body>
</html>
