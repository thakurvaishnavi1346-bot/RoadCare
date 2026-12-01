<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>RoadWatch - Road Damage Reporting</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<header class="header">
  <a class="logo" href="#">🛣️ RoadWatch</a>
  <nav><a href="#home">Home</a><a href="#report">Report Damage</a><a href="#reports">Reports</a></nav>
</header>

<section class="hero" id="home">
  <div>
    <p class="tagline">SAFER ROADS START WITH US</p>
    <h1>See a pothole?<br><span>Report it here.</span></h1>
    <p class="intro">Help make roads safer by reporting potholes, cracks and other damaged road conditions in your area.</p>
    <a class="button" href="#report">Report Road Damage +</a>
  </div>
  <div class="hero-art"><div>⚠️</div><strong>ROAD SAFETY<br>MATTERS</strong></div>
</section>

<section class="stats">
  <div class="stat"><p>Total Reports</p><h2 id="totalReports">0</h2></div>
  <div class="stat"><p>Pending Reports</p><h2 id="pendingReports">0</h2></div>
  <div class="stat"><p>Resolved Reports</p><h2 id="resolvedReports">0</h2></div>
</section>

<main class="content">
  <section class="panel" id="report">
    <h2>📍 Report Road Damage</h2>
    <p class="muted">Enter the details of the damaged road below.</p>
    <form id="reportForm">
      <label for="location">Road location *</label>
      <input id="location" type="text" placeholder="Near College Gate, Main Road" required>

      <label for="damageType">Type of damage *</label>
      <select id="damageType" required>
        <option value="">Select damage type</option>
        <option>Pothole</option><option>Cracked Road</option>
        <option>Waterlogging</option><option>Broken Road Edge</option>
        <option>Open Manhole</option><option>Other</option>
      </select>

      <label for="severity">Damage severity *</label>
      <select id="severity" required>
        <option value="">Select severity</option>
        <option>Low</option><option>Medium</option><option>High</option>
      </select>

      <label for="description">Description *</label>
      <textarea id="description" rows="4" placeholder="Explain what is damaged..." required></textarea>

      <label for="photo">Add a photo (optional)</label>
      <input id="photo" type="file" accept="image/*">
      <p class="small">Demo limit: choose an image smaller than 500 KB.</p>
      <button class="button submit" type="submit">Submit Report</button>
      <p id="message" role="status"></p>
    </form>
  </section>

  <section class="panel" id="reports">
    <h2>📋 Recent Reports</h2>
    <p class="muted">Search reports and check their demo status.</p>
    <input id="searchBox" type="search" placeholder="Search by location, type or ID...">
    <select id="statusFilter" aria-label="Filter reports">
      <option value="All">All statuses</option><option>Pending</option>
      <option>In Progress</option><option>Resolved</option>
    </select>
    <div id="reportList"></div>
    <p id="noReports" class="empty">No reports yet. Submit your first report!</p>
  </section>
</main>

<section class="how">
  <h2>How RoadWatch Works</h2>
  <div class="how-grid">
    <article><span>📷</span><h3>1. Find damage</h3><p>Notice a pothole or unsafe road condition.</p></article>
    <article><span>📝</span><h3>2. Submit a report</h3><p>Enter the location and describe the problem.</p></article>
    <article><span>🛠️</span><h3>3. Track status</h3><p>See the demo status of your submitted report.</p></article>
  </div>
</section>

<footer><h3>🛣️ RoadWatch</h3><p>A student project for reporting road damage.</p>
<p class="small">Demo only: reports are not sent to government authorities.</p></footer>

<script src="script.js"></script>
</body>
</html>
/* RoadWatch design - CSS controls the look of the website */
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body { margin: 0; font-family: Arial, sans-serif; color: #20332d; background: #f4f7f1; }

.header { background: white; padding: 18px 7%; display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #e2e9df; }
.logo { color: #214c3d; font-size: 23px; font-weight: bold; text-decoration: none; }
nav a { color: #42564c; text-decoration: none; margin-left: 22px; font-weight: bold; }
nav a:hover { color: #659b37; }

.hero { background: #e8f1df; padding: 60px 7%; display: flex; justify-content: space-between; align-items: center; gap: 30px; }
.tagline { color: #5c8c35; font-size: 12px; font-weight: bold; letter-spacing: 2px; }
h1 { font-size: 48px; line-height: 1.1; margin: 15px 0; }
h1 span { color: #5b8e32; }
.intro { color: #5d6d63; max-width: 520px; line-height: 1.7; margin-bottom: 25px; }
.button { display: inline-block; background: #214c3d; color: white; border: 0; border-radius: 8px; padding: 14px 20px; text-decoration: none; font-size: 15px; font-weight: bold; cursor: pointer; }
.button:hover { background: #326b50; }
.hero-art { background: linear-gradient(145deg,#c6dfb4,#91b887); width: 38%; min-width: 280px; height: 250px; border-radius: 20px; display: flex; flex-direction: column; justify-content: center; align-items: center; color: #214c3d; font-size: 22px; text-align: center; line-height: 1.5; }
.hero-art div { font-size: 65px; }

.stats { padding: 25px 7% 5px; display: flex; gap: 18px; }
.stat { background: white; border: 1px solid #e1e9df; border-radius: 12px; padding: 18px; flex: 1; }
.stat p { color: #68796f; margin: 0 0 8px; }
.stat h2 { font-size: 30px; margin: 0; color: #214c3d; }

.content { padding: 25px 7% 60px; display: grid; grid-template-columns: 1fr 1fr; gap: 22px; align-items: start; }
.panel { background: white; border: 1px solid #e1e9df; border-radius: 14px; padding: 25px; }
.panel h2 { margin-top: 0; font-size: 22px; }
.muted { color: #718077; font-size: 14px; line-height: 1.5; }
label { display: block; font-weight: bold; font-size: 14px; margin: 17px 0 7px; }
input, select, textarea { width: 100%; padding: 12px; border: 1px solid #d8e2d6; border-radius: 7px; background: #fbfcfa; font-size: 14px; font-family: Arial,sans-serif; margin-bottom: 8px; }
input:focus, select:focus, textarea:focus { outline: 2px solid #b8d69f; border-color: #659b37; }
textarea { resize: vertical; }
.small { color: #7b887f; font-size: 12px; line-height: 1.5; }
.submit { width: 100%; margin-top: 12px; }
#message { font-size: 14px; margin-bottom: 0; }
.success { color: #397c32; }
.error { color: #b23c32; }

.report-card { border: 1px solid #e1e9df; border-radius: 10px; padding: 15px; margin-top: 14px; background: white; }
.report-card h3 { margin: 8px 0; font-size: 17px; }
.report-card p { color: #66766c; font-size: 13px; line-height: 1.5; }
.report-meta { color: #7b887f; font-size: 12px; }
.status { display: inline-block; padding: 6px 9px; border-radius: 20px; background: #fff2d6; color: #8b681b; font-size: 12px; font-weight: bold; }
.status.progress { background: #e5efff; color: #315f9c; }
.status.resolved { background: #e5f4dc; color: #42732c; }
.report-card img { width: 100%; max-height: 180px; object-fit: cover; border-radius: 8px; margin-top: 10px; }
.actions { display: flex; gap: 8px; margin-top: 12px; align-items: center; }
.actions select { flex: 1; margin: 0; }
.delete { background: #fff0ed; color: #a23f32; border: 0; border-radius: 6px; padding: 10px; cursor: pointer; }
.empty { color: #7b887f; text-align: center; padding: 25px 10px; }

.how { background: #e8f1df; padding: 45px 7%; text-align: center; }
.how-grid { display: flex; gap: 18px; margin-top: 25px; }
.how-grid article { background: white; padding: 25px; border-radius: 12px; flex: 1; }
.how-grid span { font-size: 35px; }
.how-grid p { color: #68796f; font-size: 14px; line-height: 1.5; }
footer { background: #214c3d; color: white; padding: 28px 7%; text-align: center; }
footer h3 { margin-top: 0; }

@media (max-width: 750px) {
  .header { flex-direction: column; gap: 15px; }
  nav a { margin: 0 8px; font-size: 13px; }
  .hero { flex-direction: column; align-items: flex-start; padding: 40px 6%; }
  h1 { font-size: 38px; }
  .hero-art { width: 100%; min-width: 0; }
  .stats { padding-left: 6%; padding-right: 6%; flex-direction: column; }
  .content { padding-left: 6%; padding-right: 6%; grid-template-columns: 1fr; }
  .how-grid { flex-direction: column; }
}
// ROADWATCH - BEGINNER JAVASCRIPT
// JavaScript makes the website interactive.

// 1. Get the HTML elements that we need.
const form = document.getElementById("reportForm");
const reportList = document.getElementById("reportList");
const message = document.getElementById("message");

const locationInput = document.getElementById("location");
const typeInput = document.getElementById("damageType");
const severityInput = document.getElementById("severity");
const descriptionInput = document.getElementById("description");
const photoInput = document.getElementById("photo");

const searchBox = document.getElementById("searchBox");
const statusFilter = document.getElementById("statusFilter");

// 2. Load reports saved in this browser.
// If there are no saved reports, use an empty array.
const STORAGE_KEY = "roadwatchReports";
let reports = JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
let photoData = "";

// 3. Read an optional photo selected by the user.
photoInput.addEventListener("change", function () {
    const file = photoInput.files[0];
    photoData = "";

    if (!file) return;

    if (file.size > 500 * 1024) {
        alert("Please choose an image smaller than 500 KB.");
        photoInput.value = "";
        return;
    }

    const reader = new FileReader();

    reader.onload = function () {
        photoData = reader.result;
    };

    reader.readAsDataURL(file);
});

// 4. When the form is submitted, create a report.
form.addEventListener("submit", function (event) {
    event.preventDefault(); // Stop the page from refreshing.

    const newReport = {
        id: "RW-" + Date.now(),
        location: locationInput.value.trim(),
        type: typeInput.value,
        severity: severityInput.value,
        description: descriptionInput.value.trim(),
        status: "Pending",
        date: new Date().toLocaleDateString(),
        photo: photoData
    };

    reports.unshift(newReport); // Add the new report at the top.
    saveReports();              // Save reports in this browser.
    showReports();              // Refresh the report list.

    form.reset();
    photoData = "";

    message.textContent = "Report submitted! Your ID is " + newReport.id;
    message.className = "success";
});

// 5. Save the reports in browser storage.
function saveReports() {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(reports));
}

// 6. Display reports on the page.
function showReports() {
    reportList.innerHTML = "";

    const searchText = searchBox.value.toLowerCase();
    const selectedStatus = statusFilter.value;

    // Keep only reports that match the search and status filter.
    const matchingReports = reports.filter(function (report) {
        const matchesSearch =
            report.location.toLowerCase().includes(searchText) ||
            report.type.toLowerCase().includes(searchText) ||
            report.id.toLowerCase().includes(searchText);

        const matchesStatus =
            selectedStatus === "All" || report.status === selectedStatus;

        return matchesSearch && matchesStatus;
    });

    document.getElementById("noReports").style.display =
        matchingReports.length === 0 ? "block" : "none";

    matchingReports.forEach(function (report) {
        // Create a report card.
        const card = document.createElement("div");
        card.className = "report-card";

        const title = document.createElement("h3");
        title.textContent = report.location;

        const details = document.createElement("p");
        details.textContent = report.type + " | " + report.severity + " severity";

        const description = document.createElement("p");
        description.textContent = report.description;

        const info = document.createElement("div");
        info.className = "report-meta";
        info.textContent = "ID: " + report.id + " | Date: " + report.date;

        const status = document.createElement("span");
        status.className = "status";
        status.textContent = report.status;

        if (report.status === "In Progress") {
            status.classList.add("progress");
        } else if (report.status === "Resolved") {
            status.classList.add("resolved");
        }

        // Create a menu to update report status.
        const actions = document.createElement("div");
        actions.className = "actions";

        const statusMenu = document.createElement("select");
        statusMenu.innerHTML =
            '<option>Pending</option>' +
            '<option>In Progress</option>' +
            '<option>Resolved</option>';
        statusMenu.value = report.status;

        statusMenu.addEventListener("change", function () {
            report.status = statusMenu.value;
            saveReports();
            showReports();
        });

        // Create a delete button.
        const deleteButton = document.createElement("button");
        deleteButton.textContent = "Delete";
        deleteButton.className = "delete";

        deleteButton.addEventListener("click", function () {
            if (confirm("Delete this report?")) {
                reports = reports.filter(function (item) {
                    return item.id !== report.id;
                });
                saveReports();
                showReports();
            }
        });

        actions.appendChild(statusMenu);
        actions.appendChild(deleteButton);

        card.appendChild(title);
        card.appendChild(details);
        card.appendChild(description);
        card.appendChild(info);
        card.appendChild(document.createElement("br"));
        card.appendChild(status);

        // Show the photo if the user selected one.
        if (report.photo) {
            const image = document.createElement("img");
            image.src = report.photo;
            image.alt = "Road damage photo";
            card.appendChild(image);
        }

        card.appendChild(actions);
        reportList.appendChild(card);
    });

    updateCounters();
}

// 7. Update the dashboard numbers.
function updateCounters() {
    document.getElementById("totalReports").textContent = reports.length;

    const pending = reports.filter(function (report) {
        return report.status === "Pending";
    }).length;

    const resolved = reports.filter(function (report) {
        return report.status === "Resolved";
    }).length;

    document.getElementById("pendingReports").textContent = pending;
    document.getElementById("resolvedReports").textContent = resolved;
}

// 8. Refresh reports when user searches or changes the filter.
searchBox.addEventListener("input", showReports);
statusFilter.addEventListener("change", showReports);

// 9. Show previously saved reports when the page opens.
showReports();
