# mjp
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MJPTBCWRDC (MEN) Kothagudem</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --blue: #073b78;
    --dark: #06264c;
    --cyan: #08a6c5;
    --light: #eef6ff;
    --white: #ffffff;
    --shadow: 0 7px 20px rgba(5,42,87,.16);
}

body {
    font-family: Arial, sans-serif;
    background: var(--light);
    color: #263449;
}

/* HEADER WITH LOGO */

header {
    background: linear-gradient(120deg, #052653, #087ca5);
    color: white;
    padding: 28px 4%;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 24px;
    text-align: center;
    position: relative;
    overflow: hidden;
}

.logo {
    width: 132px;
    height: 132px;
    flex: 0 0 132px;
    border-radius: 50%;
    background: #fff;
    color: #062b5b;
    border: 5px double #e4b82b;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    box-shadow: 0 4px 12px #001c3b88;
    font-weight: 800;
    position: relative;
    z-index: 1;
}

.logo .symbol {
    font-size: 48px;
    line-height: 1.05;
}

.logo small {
    font-size: 10px;
    letter-spacing: 0.4px;
}

.header-content {
    max-width: 1200px;
    position: relative;
    z-index: 1;
}

.header-content h1 {
    font-size: 34px;
    letter-spacing: 1px;
    margin-bottom: 10px;
}

.header-content p {
    font-size: 16px;
    margin: 5px;
}

/* NAVIGATION */

nav {
    background: #062958;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-wrap: wrap;
    gap: 5px;
    padding: 8px 3%;
    position: sticky;
    top: 0;
    z-index: 50;
    box-shadow: 0 4px 12px #001b3b40;
}

nav button {
    border: 0;
    background: transparent;
    color: #fff;
    padding: 13px 17px;
    border-radius: 9px;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
    transition: 0.2s;
}

nav button:hover,
nav button.active {
    background: #078ed0;
    color: white;
}

/* PAGES */

.page {
    display: none;
    min-height: 70vh;
    padding: 40px 5%;
    animation: appear 0.5s ease;
}

.page.active {
    display: block;
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(12px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.section-title {
    text-align: center;
    color: var(--blue);
    font-size: 30px;
    margin-bottom: 12px;
}

.subtitle {
    text-align: center;
    color: #65758a;
    margin-bottom: 30px;
}

/* HOME HERO */

.hero {
    position: relative;
    width: 100%;
    max-width: 1300px;
    height: 520px;
    margin: 0 auto 35px;
    border-radius: 18px;
    overflow: hidden;
    box-shadow: 0 12px 35px #001c3d44;
}

.hero img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.hero-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(
        90deg,
        rgba(0,20,55,0.85),
        rgba(0,20,55,0.15)
    );
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: flex-start;
    padding: 8%;
    color: white;
}

.hero-overlay h2 {
    color: white;
    font-size: clamp(30px, 5vw, 55px);
    max-width: 650px;
    margin-bottom: 18px;
}

.hero-overlay p {
    font-size: 18px;
    margin-bottom: 20px;
}

.main-btn {
    padding: 13px 23px;
    border: 0;
    border-radius: 28px;
    color: #fff;
    background: linear-gradient(90deg, #087fc2, #063a78);
    font-weight: bold;
    font-size: 15px;
    cursor: pointer;
    transition: 0.3s;
}

.main-btn:hover {
    background: linear-gradient(90deg, #066399, #04254f);
    transform: scale(1.05);
}

/* INFORMATION CARDS */

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 25px;
    max-width: 1200px;
    margin: 35px auto;
}

.card {
    background: white;
    padding: 30px 22px;
    border-radius: 16px;
    text-align: center;
    box-shadow: 0 8px 22px #193b5c20;
    transition: 0.35s;
    border-bottom: 4px solid var(--cyan);
}

.card:hover {
    transform: translateY(-10px);
    box-shadow: 0 16px 30px #193b5c35;
}

.card .symbol {
    font-size: 38px;
    margin-bottom: 15px;
}

.card h3 {
    color: var(--blue);
    margin-bottom: 12px;
}

.card p {
    line-height: 1.7;
}

.card a, .contact-card a {
    color: #087fc2;
    text-decoration: none;
    font-weight: bold;
}

.card a:hover, .contact-card a:hover {
    text-decoration: underline;
}

/* HOME CAMPUS PHOTO CARD */

.campus-showcase {
    max-width: 1100px;
    margin: 0 auto 45px;
    background: white;
    padding: 16px 16px 18px;
    border-radius: 18px;
    box-shadow: var(--shadow);
    text-align: center;
}

.campus-showcase img {
    width: 100%;
    max-height: 480px;
    object-fit: cover;
    border-radius: 12px;
    display: block;
    cursor: pointer;
}

.campus-showcase p {
    margin-top: 12px;
    color: #54657a;
    font-size: 14px;
    font-weight: 500;
}

/* PRINCIPAL CARD ON HOME PAGE */

.principal-card {
    max-width: 850px;
    margin: 20px auto 35px;
    background: white;
    padding: 32px 36px;
    border-radius: 18px;
    box-shadow: var(--shadow);
    display: flex;
    align-items: center;
    gap: 32px;
    text-align: left;
}

.principal-photo {
    width: 155px;
    height: 155px;
    flex: 0 0 155px;
    border-radius: 50%;
    object-fit: cover;
    border: 4px solid #eef6ff;
    box-shadow: 0 6px 16px rgba(5, 42, 87, 0.14);
    cursor: pointer;
}

.principal-info h3 {
    color: #062b5b;
    font-size: 24px;
    margin-bottom: 8px;
}

.principal-info p {
    color: #3a5270;
    font-size: 16px;
    margin-bottom: 6px;
    line-height: 1.5;
}

.principal-info a {
    color: #087fc2;
    text-decoration: none;
    font-weight: bold;
}

.principal-info a:hover {
    text-decoration: underline;
}

/* STAFF LIST */

.staff-list {
    max-width: 850px;
    margin: 22px auto;
    background: white;
    border-radius: 14px;
    box-shadow: var(--shadow);
    overflow: hidden;
    text-align: left;
}

.staff-list h3 {
    background: #07366d;
    color: #fff;
    padding: 14px 18px;
}

.staff-list ul {
    list-style: none;
    padding: 8px 18px;
}

.staff-list li {
    padding: 12px 5px;
    border-bottom: 1px solid #e1e9f2;
}

.staff-list li:last-child {
    border: 0;
}

/* ABOUT IMAGE */

.about-image {
    width: 100%;
    max-width: 900px;
    height: 380px;
    object-fit: cover;
    border-radius: 15px;
    display: block;
    margin: 25px auto;
    box-shadow: 0 10px 25px #0003;
}

.description {
    max-width: 950px;
    margin: 20px auto;
    font-size: 17px;
    line-height: 2;
    text-align: center;
}

/* GALLERY */

.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(270px, 1fr));
    gap: 25px;
    max-width: 1250px;
    margin: 30px auto;
}

.photo-card {
    background: white;
    padding: 12px;
    border-radius: 15px;
    box-shadow: 0 8px 22px #0002;
    transition: 0.35s;
    overflow: hidden;
}

.photo-card:hover {
    transform: translateY(-10px) scale(1.02);
    box-shadow: 0 15px 30px #0003;
}

.photo-card img {
    width: 100%;
    height: 250px;
    object-fit: cover;
    border-radius: 10px;
    cursor: pointer;
}

.photo-card h3 {
    color: var(--blue);
    padding: 15px 5px 8px;
    text-align: center;
}

/* TABLE */

table {
    width: 95%;
    max-width: 950px;
    margin: 30px auto;
    border-collapse: collapse;
    background: white;
    box-shadow: 0 5px 20px #0002;
}

th, td {
    border: 1px solid #d8e1ed;
    padding: 16px;
    text-align: center;
}

th {
    background: var(--blue);
    color: white;
}

tr:nth-child(even) {
    background: #edf6ff;
}

/* CONTACT */

.contact-card {
    background: white;
    padding: 35px;
    max-width: 600px;
    margin: 30px auto;
    border-radius: 16px;
    box-shadow: var(--shadow);
    line-height: 2;
    text-align: center;
}

/* FOOTER */

footer {
    background: #05264c;
    color: white;
    text-align: center;
    padding: 30px 15px;
    margin-top: 35px;
}

footer p {
    margin: 7px;
}

/* PHOTO VIEWER */

#viewer {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.94);
    z-index: 100;
    justify-content: center;
    align-items: center;
    padding: 25px;
}

#viewer img {
    max-width: 95%;
    max-height: 85vh;
    border-radius: 12px;
    object-fit: contain;
}

#closeViewer {
    position: absolute;
    top: 20px;
    right: 30px;
    color: white;
    font-size: 40px;
    cursor: pointer;
    background: none;
    border: none;
}

/* RESPONSIVE */

@media(max-width: 760px) {
    header {
        padding: 18px 12px;
        gap: 12px;
    }

    .logo {
        width: 88px;
        height: 88px;
        flex-basis: 88px;
    }

    .logo .symbol {
        font-size: 34px;
    }

    .logo small {
        font-size: 7px;
    }

    .header-content h1 {
        font-size: 22px;
    }

    nav {
        gap: 2px;
    }

    nav button {
        padding: 10px 11px;
        font-size: 13px;
    }

    .hero {
        height: 380px;
    }

    .hero-overlay {
        padding: 6%;
    }

    .hero-overlay p {
        font-size: 15px;
    }

    .principal-card {
        flex-direction: column;
        text-align: center;
        padding: 25px 20px;
        gap: 20px;
    }

    .principal-photo {
        width: 130px;
        height: 130px;
        flex-basis: 130px;
    }

    .about-image {
        height: 250px;
    }

    .page {
        padding: 25px 4%;
    }
}
</style>
</head>

<body>

<!-- HEADER WITH LOGO -->

<header>
    <div class="logo">
        <div class="symbol">🎓</div>
        <small>MJPTBCWRDC (MEN)</small>
        <small>KOTHAGUDEM</small>
    </div>
    <div class="header-content">
        <h1>MJPTBCWRDC (MEN), KOTHAGUDEM</h1>
        <p>Located at: Annapureddypally</p>
        <p>Bhadradri Kothagudem District, Telangana</p>
        <p>Education • Empowerment • Excellence</p>
    </div>
</header>

<!-- NAVIGATION -->

<nav aria-label="Main navigation">
    <button class="active" onclick="showPage('home',this)">⌂ &nbsp;Home</button>
    <button onclick="showPage('about',this)">▣ &nbsp;About</button>
    <button onclick="showPage('groups',this)">♟ &nbsp;Groups</button>
    <button onclick="showPage('courses',this)">🎓 &nbsp;Courses</button>
    <button onclick="showPage('photos',this)">▧ &nbsp;Photos</button>
    <button onclick="showPage('staff',this)">♟ &nbsp;Staff Details</button>
    <button onclick="showPage('contact',this)">✉ &nbsp;Contact</button>
</nav>

<!-- HOME PAGE -->

<section id="home" class="page active">

    <div class="hero">
        <img src="D:\murali/mjp building.png" alt="MJPTBCWRDC College Building">
        <div class="hero-overlay">
            <h2>Welcome to MJPTBCWRDC (MEN)</h2>
            <p>Kothagudem, Annapureddypally</p>
            <p>Education is the foundation of a bright future.</p>
            <button class="main-btn" onclick="showPage('about')">
                Explore Our College &nbsp; →
            </button>
        </div>
    </div>

    <h2 class="section-title">Welcome to Our Institution</h2>
    <p class="subtitle">Education • Empowerment • Excellence</p>

    <div class="cards">
        <div class="card">
            <div class="symbol">🎓</div>
            <h3>Quality Education</h3>
            <p>Providing opportunities for academic learning and development.</p>
        </div>

        <div class="card">
            <div class="symbol">📚</div>
            <h3>Our Courses</h3>
            <p>Explore the degree programmes and subject combinations.</p>
            <button class="main-btn" onclick="showPage('courses')">View Courses</button>
        </div>

        <div class="card">
            <div class="symbol">👨‍🏫</div>
            <h3>Our Faculty</h3>
            <p>Learn about our teaching and supporting staff.</p>
            <button class="main-btn" onclick="showPage('staff')">View Staff</button>
        </div>

        <div class="card">
            <div class="symbol">📸</div>
            <h3>Photo Gallery</h3>
            <p>View our college building and special event memories.</p>
            <button class="main-btn" onclick="showPage('photos')">View Photos</button>
        </div>
    </div>

    <div class="campus-showcase">
        <img src="D:\murali/mjp building.png" alt="MJPTBCWRDC (MEN), Kothagudem Building" height=500 width=200 onclick="viewPhoto(this.src)">
        <p>MJPTBCWRDC (Men), Kothagudem • Annapureddypally</p>
    </div>

    <h2 class="section-title">Our Principal</h2>
    <p class="subtitle">Meet the Principal of MJPTBCWRDC (Men), Kothagudem.</p>

    <div class="principal-card">
        <img src="C:\Users\mjptb\OneDrive\Pictures\Screenshots/nvr.png" alt="Dr. N. Venkateswara Rao" class="principal-photo" onclick="viewPhoto(this.src)">
        <div class="principal-info">
            <h3>Dr. N. Venkateswara Rao</h3>
            <p>Principal • Head of the Department, Computer Science</p>
            <p><strong>Phone:</strong> <a href="tel:+919951734877">+91 99517 34877</a></p>
        </div>
    </div>

</section>

<!-- ABOUT PAGE -->

<section id="about" class="page">

    <h2 class="section-title">About Our College</h2>

    <img src="D:\murali/mjp building.png" class="about-image" alt="MJPTBCWRDC College">

    <div class="description">
        <h3>MJPTBCWRDC (MEN), KOTHAGUDEM</h3>
        <p>Our college is located at Annapureddypally, Bhadradri Kothagudem District, Telangana.</p>
        <p>The institution aims to promote education, discipline, knowledge and student development.</p>
        <p>Our motto is Education, Empowerment and Excellence.</p>
		<P>competition exam preparation for govt jobs is in our college </p>
		<p>We provide coaching for all games and sports in the  campus, and our best athletes are also selected for state and national meets.
    </div>

    <div class="cards">
        <div class="card">
            <h3>Our Vision</h3>
            <p>To encourage learning, knowledge and responsible citizenship.</p>
        </div>
        <div class="card">
            <h3>Our Mission</h3>
            <p>To support students through quality educational opportunities.</p>
        </div>
    </div>

</section>

<!-- GROUPS PAGE -->

<section id="groups" class="page">

    <h2 class="section-title">Degree Groups</h2>
    <p class="subtitle">Degree subject combinations</p>

    <div class="cards">
        <div class="card">
            <div class="symbol">🔬</div>
            <h3>B.Sc MPC</h3>
            <p>Mathematics, Physics, Chemistry</p>
			<a href="MJPTBCWRDC_Professional_Website/bsc-mpc.html">Click Here</a>
        </div>
        <div class="card">
            <div class="symbol">💻</div>
            <h3>B.Sc MPCS</h3>
            <p>Mathematics, Physics, Computer Science</p><a href="MJPTBCWRDC_Professional_Website/bsc-mpcs.html">Click Here</a>
        </div>
        <div class="card">
            <div class="symbol">🌿</div>
            <h3>B.Sc BZC</h3>
            <p>Botany, Zoology, Chemistry</p>
			<a href="MJPTBCWRDC_Professional_Website/bsc-bzc.html">Click Here</a>
        </div>
        <div class="card">
            <div class="symbol">📊</div>
            <h3>B.Sc MCCS</h3>
            <p>Mathematics,chemistry, Computer Science, </p>
			<a href="MJPTBCWRDC_Professional_Website/bsc-mccs.html">Click Here</a>
        </div>
        <div class="card">
            <div class="symbol">📖</div>
            <h3>B.Com General</h3>
            <p>Commerce</p><a href="MJPTBCWRDC_Professional_Website/bcom-general.html">Click Here</a>
        </div>
        <div class="card">
            <div class="symbol">🖥️</div>
            <h3>B.Com CA</h3>
            <p>Commerce with Computer Applications</p>
			<a href="MJPTBCWRDC_Professional_Website/bcom-ca.html">Click Here</a>
        </div>
        <div class="card">
            <div class="symbol">📚</div>
            <h3>B.A</h3>
            <p>Bachelor of Arts</p>
        </div>
    </div>

    <p class="subtitle">Please verify current group availability with the college.</p>

</section>

<!-- COURSES PAGE -->

<section id="courses" class="page">

    <h2 class="section-title">Courses Offered</h2>

    <div class="cards">
        <div class="card">
            <div class="symbol">🔬</div>
            <h3>Bachelor of Science</h3>
            <p>B.Sc</p>
        </div>
        <div class="card">
            <div class="symbol">📈</div>
            <h3>Bachelor of Commerce</h3>
            <p>B.Com</p>
        </div>
        <div class="card">
            <div class="symbol">📘</div>
            <h3>Bachelor of Arts</h3>
            <p>B.A</p>
        </div>
    </div>

    <h2 class="section-title">Course Information</h2>

    <table>
        <tr>
            <th>S.No</th>
            <th>Course</th>
            <th>Abbreviation</th>
        </tr>
        <tr>
            <td>1</td>
            <td>Bachelor of Science</td>
            <td>B.Sc</td>
        </tr>
        <tr>
            <td>2</td>
            <td>Bachelor of Commerce</td>
            <td>B.Com</td>
        </tr>
        <tr>
            <td>3</td>
            <td>Bachelor of Arts</td>
            <td>B.A</td>
        </tr>
    </table>

    <p class="subtitle">Refer to the college office for the approved current course list.</p>

</section>

<!-- PHOTOS PAGE -->

<section id="photos" class="page">

    <h2 class="section-title">Our College Photo Gallery</h2>
    <p class="subtitle">Memories and special moments of MJPTBCWRDC (MEN)</p>

    <div class="gallery">
        <div class="photo-card">
            <img src="D:\murali/mjp building.png" alt="College Building" onclick="viewPhoto(this.src)">
            <h3>Our College Building</h3>
        </div>
        <div class="photo-card">
            <img src="C:\Users\mjptb\OneDrive\Pictures\Screenshots/College 2.png" alt="College Event" onclick="viewPhoto(this.src)">
            <h3>College Event</h3>
        </div>
        <div class="photo-card">
            <img src="C:\Users\mjptb\OneDrive\Pictures\Screenshots/college event.png" alt="Staff Celebration" onclick="viewPhoto(this.src)">
            <h3>Staff Celebration</h3>
        </div>
        <div class="photo-card">
            <img src="C:\Users\mjptb\OneDrive\Pictures\Screenshots/COLLEGE 3.PNG" alt="College Celebration" onclick="viewPhoto(this.src)">
            <h3>College Celebration</h3>
        </div>
    </div>

</section>

<!-- STAFF PAGE -->

<section id="staff" class="page">

    <h2 class="section-title">Our College Staff</h2>

    <div class="cards" style="max-width: 350px;">
        <div class="card">
            <h3>Principal</h3>
            <p><strong>Dr. N. Venkateswara Rao</strong></p>
            <p>DL, Computer Science</p>
            <p>Head of the Department</p>
            <p>Phone: <a href="tel:+919951734877">+91 99517 34877</a></p>
        </div>
    </div>

    <div class="staff-list">
        <h3>Teaching Staff</h3>
        <ul>
            <li><strong>1. Dr. Raghuvaran</strong> — DL / Physical Director</li>
            <li><strong>2. Madhu Keetha</strong> — DL</li>
        </ul>
    </div>

    <div class="staff-list">
        <h3>Non-Teaching Staff</h3>
        <ul>
            <li>Office and supporting staff details will be updated when verified information is available.</li>
        </ul>
    </div>

</section>

<!-- CONTACT PAGE -->

<section id="contact" class="page">

    <h2 class="section-title">Contact Us</h2>

    <div class="contact-card">
        <h3 style="color:#087eaa;margin-bottom:12px">College Address</h3>
        <p><strong>MJPTBCWRDC (MEN), Kothagudem</strong></p>
        <p>Annapureddypally, Bhadradri Kothagudem District</p>
        <p>Telangana, India</p>
        <p style="margin-top:14px">Principal: <a href="tel:+919951734877">+91 99517 34877</a></p>
    </div>

</section>

<!-- PHOTO FULL SCREEN VIEWER -->

<div id="viewer" onclick="closePhoto()">
    <button id="closeViewer" onclick="closePhoto()">×</button>
    <img id="D:\murali/murali photo.png" src="" alt="Full size college photograph">
</div>

<!-- FOOTER -->

<footer>
    <h3>MJPTBCWRDC (MEN), KOTHAGUDEM</h3>
    <p>Annapureddypally, Telangana</p>
    <p>Education • Empowerment • Excellence</p>
    <p>© 2026 All Rights Reserved</p>
</footer>

<script>
function showPage(pageId, button) {
    document.querySelectorAll(".page").forEach(function(page) {
        page.classList.remove("active");
    });
    document.getElementById(pageId).classList.add("active");

    document.querySelectorAll("nav button").forEach(function(btn) {
        btn.classList.remove("active");
    });

    if (button) {
        button.classList.add("active");
    } else {
        document.querySelectorAll("nav button").forEach(function(btn) {
            if (btn.getAttribute("onclick") &&
                btn.getAttribute("onclick").includes("'" + pageId + "'")) {
                btn.classList.add("active");
            }
        });
    }

    closePhoto();
    window.scrollTo({ top: 0, behavior: "smooth" });
}

function viewPhoto(src) {
    document.getElementById("largePhoto").src = src;
    document.getElementById("viewer").style.display = "flex";
}

function closePhoto() {
    document.getElementById("viewer").style.display = "none";
}

document.addEventListener("keydown", function(event) {
    if (event.key === "Escape") {
        closePhoto();
    }
});
</script>

</body>
</html>
