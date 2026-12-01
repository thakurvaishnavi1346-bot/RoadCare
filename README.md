
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RoadWatch | Safer Roads, Better Future</title>
    <link rel="stylesheet" href="style.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
</head>
<body>

<header class="navbar">
    <a href="#" class="logo">🛣️ Road<span>Watch</span></a>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#reports">Reports</a>
    </nav>

    <a href="#report" class="nav-btn">Report a Road Issue</a>
</header>

<!-- HERO SECTION -->
<section class="hero" id="home">
    <div class="hero-content">
        <span class="tag">🚧 BUILDING SAFER ROADS TOGETHER</span>

        <h1>Better Roads.<br>
            <span>Safer Journeys.</span>
        </h1>

        <p>
            Help make roads safer by reporting potholes, cracks,
            and damaged road conditions in your area.
            Your one report can make a difference!
        </p>

        <div class="hero-buttons">
            <a href="#report" class="primary-btn">Report an Issue →</a>
            <a href="#reports" class="secondary-btn">View Reports</a>
        </div>
    </div>

    <div class="hero-image">
        <div class="road-card">
            <div class="road-icon">🚧</div>
            <h3>Safer Roads Start With You</h3>
            <p>Notice a road problem? Report it today.</p>
        </div>
    </div>
</section>

<!-- STATS SECTION -->
<section class="stats">
    <div class="stat-card">
        <h2 id="totalReports">0</h2>
        <p>Total Reports</p>
    </div>

    <div class="stat-card">
        <h2 id="pendingReports">0</h2>
        <p>Pending Issues</p>
    </div>

    <div class="stat-card">
        <h2 id="resolvedReports">0</h2>
        <p>Resolved Issues</p>
    </div>
</section>

<!-- ABOUT SECTION -->
<section class="about" id="about">
    <div class="section-heading">
        <span>ABOUT ROADWATCH</span>
        <h2>Making Every Road Safer</h2>
        <p>
            RoadWatch connects citizens with road safety awareness
            by making it easier to identify and report damaged roads.
        </p>
    </div>

    <div class="features">
        <div class="feature-card">
            <div class="feature-icon">📍</div>
            <h3>Easy Reporting</h3>
            <p>Report damaged roads by providing their location and details.</p>
        </div>

        <div class="feature-card">
            <div class="feature-icon">📸</div>
            <h3>Upload Photos</h3>
            <p>Attach photographs to help describe the road condition.</p>
        </div>

        <div class="feature-card">
            <div class="feature-icon">📊</div>
            <h3>Track Reports</h3>
            <p>View submitted reports and their current status.</p>
        </div>
    </div>
</section>

<!-- REPORT FORM -->
<section class="report-section" id="report">
    <div class="form-container">
        <div class="section-heading">
            <span>REPORT A PROBLEM</span>
            <h2>Help Us Fix The Roads</h2>
            <p>Fill in the details below to report a road issue.</p>
        </div>

        <form id="reportForm">

            <div class="form-group">
                <label for="name">Your Name</label>
                <input type="text" id="name" placeholder="Enter your name" required>
            </div>

            <div class="form-group">
                <label for="issue">Type of Issue</label>
                <select id="issue" required>
                    <option value="">Select an issue</option>
                    <option value="Pothole">Pothole</option>
                    <option value="Road Cracks">Road Cracks</option>
                    <option value="Broken Road">Broken Road</option>
                    <option value="Waterlogging">Waterlogging</option>
                    <option value="Other">Other</option>
                </select>
            </div>

            <div class="form-group">
                <label for="location">Road Location</label>
                <input type="text" id="location"
                    placeholder="Enter area, street or city" required>
            </div>

            <div class="form-group">
                <label for="description">Problem Description</label>
                <textarea id="description" rows="4"
                    placeholder="Describe the road problem..." required></textarea>
            </div>

            <div class="form-group">
                <label for="photo">Upload Road Image (Optional)</label>
                <input type="file" id="photo" accept="image/*">
                <img id="preview" alt="Image preview" hidden>
            </div>

            <button type="submit" class="submit-btn">
                Submit Report →
            </button>

            <p id="successMessage" class="success-message"></p>
        </form>
    </div>
</section>

<!-- RECENT REPORTS -->
<section class="reports-section" id="reports">
    <div class="section-heading">
        <span>COMMUNITY REPORTS</span>
        <h2>Recent Road Issues</h2>
        <p>Explore road problems reported by the community.</p>
    </div>

    <div class="search-box">
        <input type="text" id="searchInput"
            placeholder="Search by location or issue...">
        <select id="statusFilter">
            <option value="All">All Status</option>
            <option value="Pending">Pending</option>
            <option value="Resolved">Resolved</option>
        </select>
    </div>

    <div id="reportsList" class="reports-grid"></div>
    <p id="emptyMessage" class="empty-message" hidden>
        No matching reports found.
    </p>
</section>

<!-- FOOTER -->
<footer>
    <h2>🛣️ RoadWatch</h2>
    <p>Safer Roads, Stronger Communities.</p>
    <p class="copyright">© 2026 RoadWatch. All Rights Reserved.</p>
</footer>

<script src="script.js"></script>
</body>
</html>
<style class="css">
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Inter', sans-serif;
    scroll-behavior: smooth;
}

body {
    background: #f8fafc;
    color: #172033;
}

/* NAVBAR */
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 8%;
    background: white;
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 2px 15px rgba(0,0,0,0.05);
}

.logo {
    font-size: 25px;
    font-weight: 800;
    color: #172033;
    text-decoration: none;
}

.logo span {
    color: #f59e0b;
}

nav {
    display: flex;
    gap: 30px;
}

nav a {
    text-decoration: none;
    color: #475569;
    font-weight: 600;
}

nav a:hover {
    color: #f59e0b;
}

.nav-btn, .primary-btn {
    background: #f59e0b;
    color: white;
    padding: 13px 22px;
    border-radius: 8px;
    text-decoration: none;
    font-weight: 700;
}

/* HERO */
.hero {
    min-height: 520px;
    padding: 90px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 40px;
    background: linear-gradient(120deg, #101f36, #203b58);
    color: white;
}

.hero-content {
    max-width: 600px;
}

.tag {
    color: #fbbf24;
    font-size: 12px;
    font-weight: 800;
    letter-spacing: 2px;
}

.hero h1 {
    font-size: clamp(40px, 5vw, 65px);
    line-height: 1.15;
    margin: 25px 0;
}

.hero h1 span {
    color: #fbbf24;
}

.hero-content p {
    color: #cbd5e1;
    line-height: 1.8;
    margin-bottom: 30px;
}

.hero-buttons {
    display: flex;
    flex-wrap: wrap;
    gap: 15px;
}

.secondary-btn {
    border: 1px solid white;
    color: white;
    padding: 13px 22px;
    border-radius: 8px;
    text-decoration: none;
}

.hero-image {
    width: 40%;
    min-height: 300px;
    border-radius: 20px;
    background:
      linear-gradient(rgba(10,20,35,.35),rgba(10,20,35,.65)),
      url('https://images.unsplash.com/photo-1519608487953-e999c86e7455?w=1000')
      center/cover;
    display: flex;
    justify-content: center;
    align-items: center;
}

.road-card {
    background: white;
    color: #172033;
    padding: 30px;
    border-radius: 15px;
    margin: 20px;
    text-align: center;
}

.road-icon {
    font-size: 45px;
    margin-bottom: 15px;
}

.road-card p {
    margin-top: 10px;
    color: #64748b;
}

/* STATS */
.stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    padding: 45px 8%;
    background: white;
}

.stat-card {
    text-align: center;
    padding: 25px;
    border: 1px solid #e2e8f0;
    border-radius: 12px;
}

.stat-card h2 {
    color: #f59e0b;
    font-size: 35px;
}

.stat-card p {
    color: #64748b;
    margin-top: 8px;
}

/* COMMON SECTIONS */
.about, .reports-section {
    padding: 80px 8%;
}

.section-heading {
    text-align: center;
    max-width: 650px;
    margin: 0 auto 45px;
}

.section-heading span {
    color: #f59e0b;
    font-size: 13px;
    font-weight: 800;
    letter-spacing: 2px;
}

.section-heading h2 {
    font-size: 34px;
    margin: 15px 0;
}

.section-heading p {
    color: #64748b;
    line-height: 1.7;
}

/* FEATURES */
.features {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
}

.feature-card {
    background: white;
    padding: 35px 25px;
    border-radius: 14px;
    border: 1px solid #e2e8f0;
    transition: .3s;
}

.feature-card:hover {
    transform: translateY(-7px);
    box-shadow: 0 12px 30px rgba(0,0,0,.08);
}

.feature-icon {
    font-size: 35px;
    margin-bottom: 20px;
}

.feature-card h3 {
    margin-bottom: 12px;
}

.feature-card p {
    color: #64748b;
    line-height: 1.7;
}

/* REPORT FORM */
.report-section {
    padding: 80px 8%;
    background: #eef2f7;
}

.form-container {
    max-width: 650px;
    margin: auto;
    background: white;
    padding: 40px;
    border-radius: 15px;
    box-shadow: 0 10px 35px rgba(0,0,0,.05);
}

.form-group {
    margin-bottom: 22px;
}

.form-group label {
    display: block;
    font-weight: 700;
    margin-bottom: 10px;
}

.form-group input,
.form-group select,
.form-group textarea {
    width: 100%;
    padding: 14px;
    border: 1px solid #cbd5e1;
    border-radius: 8px;
    font-size: 14px;
    outline: none;
    background: white;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
    border-color: #f59e0b;
}

.form-group textarea {
    resize: vertical;
}

#preview {
    max-width: 100%;
    max-height: 200px;
    margin-top: 12px;
    border-radius: 8px;
}

.submit-btn {
    width: 100%;
    background: #f59e0b;
    color: white;
    padding: 15px;
    border: none;
    border-radius: 8px;
    font-size: 16px;
    font-weight: 700;
    cursor: pointer;
}

.submit-btn:hover, .primary-btn:hover, .nav-btn:hover {
    background: #d97706;
}

.success-message {
    margin-top: 15px;
    color: #15803d;
    font-weight: 600;
    text-align: center;
}

/* REPORTS */
.search-box {
    display: flex;
    gap: 15px;
    max-width: 750px;
    margin: 0 auto 35px;
}

.search-box input, .search-box select {
    padding: 13px;
    border: 1px solid #cbd5e1;
    border-radius: 8px;
    background: white;
}

.search-box input {
    flex: 1;
}

.reports-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
}

.report-card {
    background: white;
    padding: 24px;
    border-radius: 12px;
    border: 1px solid #e2e8f0;
    overflow-wrap: anywhere;
}

.report-card h3 {
    margin: 12px 0;
}

.report-card p {
    color: #64748b;
    margin: 9px 0;
    line-height: 1.5;
}

.report-card img {
    width: 100%;
    height: 170px;
    object-fit: cover;
    border-radius: 8px;
    margin-bottom: 12px;
}

.status {
    display: inline-block;
    padding: 6px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
}

.pending {
    background: #fef3c7;
    color: #92400e;
}

.resolved {
    background: #dcfce7;
    color: #166534;
}

.resolve-btn {
    margin-top: 12px;
    padding: 9px 14px;
    border: none;
    background: #172033;
    color: white;
    border-radius: 6px;
    cursor: pointer;
}

.empty-message {
    text-align: center;
    color: #64748b;
    padding: 20px;
}

/* FOOTER */
footer {
    text-align: center;
    background: #101f36;
    color: white;
    padding: 40px 15px;
}

footer p {
    color: #cbd5e1;
    margin-top: 12px;
}

.copyright {
    font-size: 13px;
    margin-top: 25px;
}

/* RESPONSIVE DESIGN */
@media(max-width: 850px) {
    .hero {
        flex-direction: column;
        align-items: flex-start;
    }

    .hero-image {
        width: 100%;
    }

    .features, .reports-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .navbar {
        padding: 18px 4%;
        flex-wrap: wrap;
        gap: 15px;
    }
}

@media(max-width: 600px) {
    nav {
        width: 100%;
        justify-content: center;
        gap: 20px;
    }

    .nav-btn {
        display: none;
    }

    .stats, .features, .reports-grid {
        grid-template-columns: 1fr;
    }

    .hero {
        padding: 65px 6%;
    }

    .hero h1 {
        font-size: 42px;
    }

    .about, .reports-section, .report-section {
        padding: 55px 6%;
    }

    .form-container {
        padding: 25px 18px;
    }

    .search-box {
        flex-direction: column;
    }
}
</style>
<script class="js">
const form = document.getElementById("reportForm");
const reportsList = document.getElementById("reportsList");
const searchInput = document.getElementById("searchInput");
const statusFilter = document.getElementById("statusFilter");
const photoInput = document.getElementById("photo");
const preview = document.getElementById("preview");

let reports = JSON.parse(localStorage.getItem("roadwatchReports")) || [];

// IMAGE PREVIEW
photoInput.addEventListener("change", function () {
    const file = this.files[0];

    if (!file) {
        preview.hidden = true;
        preview.src = "";
        return;
    }

    if (!file.type.startsWith("image/")) {
        alert("Please select an image file.");
        this.value = "";
        return;
    }

    if (file.size > 2 * 1024 * 1024) {
        alert("Please upload an image smaller than 2 MB.");
        this.value = "";
        return;
    }

    preview.src = URL.createObjectURL(file);
    preview.hidden = false;
});

// SAVE REPORTS
function saveReports() {
    localStorage.setItem("roadwatchReports", JSON.stringify(reports));
}

// UPDATE STATISTICS
function updateStats() {
    document.getElementById("totalReports").textContent = reports.length;

    document.getElementById("pendingReports").textContent =
        reports.filter(r => r.status === "Pending").length;

    document.getElementById("resolvedReports").textContent =
        reports.filter(r => r.status === "Resolved").length;
}

// DISPLAY REPORTS
function displayReports() {
    reportsList.innerHTML = "";

    const search = searchInput.value.toLowerCase();
    const filter = statusFilter.value;

    const filteredReports = reports.filter(report => {
        const matchesSearch =
            report.location.toLowerCase().includes(search) ||
            report.issue.toLowerCase().includes(search);

        const matchesStatus =
            filter === "All" || report.status === filter;

        return matchesSearch && matchesStatus;
    });

    document.getElementById("emptyMessage").hidden =
        filteredReports.length !== 0;

    filteredReports.forEach(report => {
        const card = document.createElement("div");
        card.className = "report-card";

        const image = document.createElement("img");
        if (report.photo) {
            image.src = report.photo;
            image.alt = "Road issue reported";
            card.appendChild(image);
        }

        const heading = document.createElement("h3");
        heading.textContent = report.issue;

        const location = document.createElement("p");
        location.textContent = "📍 " + report.location;

        const description = document.createElement("p");
        description.textContent = report.description;

        const name = document.createElement("p");
        name.textContent = "Reported by: " + report.name;

        const status = document.createElement("span");
        status.className = "status " +
            (report.status === "Resolved" ? "resolved" : "pending");
        status.textContent = report.status;

        card.append(heading, location, description, name, status);

        if (report.status === "Pending") {
            const button = document.createElement("button");
            button.className = "resolve-btn";
            button.textContent = "Mark as Resolved";

            button.addEventListener("click", () => {
                report.status = "Resolved";
                saveReports();
                displayReports();
                updateStats();
            });

            card.appendChild(button);
        }

        reportsList.appendChild(card);
    });
}

// SUBMIT REPORT
form.addEventListener("submit", function (e) {
    e.preventDefault();

    const file = photoInput.files[0];

    const report = {
        id: Date.now(),
        name: document.getElementById("name").value.trim(),
        issue: document.getElementById("issue").value,
        location: document.getElementById("location").value.trim(),
        description: document.getElementById("description").value.trim(),
        photo: "",
        status: "Pending",
        date: new Date().toLocaleDateString()
    };

    if (!report.name || !report.location || !report.description) {
        alert("Please fill all required fields.");
        return;
    }

    function addReport(photoData) {
        report.photo = photoData || "";

        reports.unshift(report);

        try {
            saveReports();
        } catch (error) {
            reports.shift();
            alert("Storage is full. Please try a smaller image or remove old reports.");
            return;
        }

        displayReports();
        updateStats();

        form.reset();
        preview.hidden = true;
        preview.src = "";

        document.getElementById("successMessage").textContent =
            "✓ Your road issue has been submitted successfully!";

        document.getElementById("reports").scrollIntoView({
            behavior: "smooth"
        });
    }

    if (file) {
        const reader = new FileReader();

        reader.onload = function () {
            addReport(reader.result);
        };

        reader.onerror = function () {
            alert("Unable to read the selected image.");
        };

        reader.readAsDataURL(file);
    } else {
        addReport("");
    }
});

// SEARCH REPORTS
searchInput.addEventListener("input", displayReports);

// FILTER REPORTS
statusFilter.addEventListener("change", displayReports);

// INITIAL LOAD
displayReports();
updateStats();
</script>
