<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Blood Donor Finder</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background-color: #f5f5f5;
      color: #333;
    }

    /* ---------- Header ---------- */
    header {
      background-color: #c62828;
      color: white;
      padding: 20px;
      text-align: center;
    }

    header h1 {
      font-size: 28px;
    }

    header p {
      margin-top: 5px;
    }

    nav {
      background-color: #8e0000;
      text-align: center;
      padding: 10px;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin: 0 15px;
      font-weight: bold;
    }

    nav a:hover {
      text-decoration: underline;
    }

    /* ---------- Layout ---------- */
    .container {
      max-width: 1000px;
      margin: 20px auto;
      padding: 0 15px;
    }

    .box {
      background-color: white;
      padding: 20px;
      margin-bottom: 20px;
      border-radius: 8px;
      box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
    }

    .box h2 {
      color: #c62828;
      margin-bottom: 15px;
    }

    /* ---------- Forms ---------- */
    label {
      display: block;
      margin-top: 10px;
      font-weight: bold;
    }

    input, select {
      width: 100%;
      padding: 10px;
      margin-top: 5px;
      border: 1px solid #ccc;
      border-radius: 5px;
      font-size: 15px;
    }

    button {
      background-color: #c62828;
      color: white;
      border: none;
      padding: 12px 20px;
      margin-top: 15px;
      border-radius: 5px;
      font-size: 15px;
      cursor: pointer;
    }

    button:hover {
      background-color: #8e0000;
    }

    .search-row {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    .search-row div {
      flex: 1;
      min-width: 180px;
    }

    .message {
      margin-top: 10px;
      font-weight: bold;
      color: green;
    }

    /* ---------- Donor table ---------- */
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 15px;
    }

    th, td {
      padding: 10px;
      border: 1px solid #ddd;
      text-align: left;
    }

    th {
      background-color: #c62828;
      color: white;
    }

    tr:nth-child(even) {
      background-color: #fafafa;
    }

    .blood-badge {
      background-color: #ffebee;
      color: #c62828;
      padding: 3px 8px;
      border-radius: 4px;
      font-weight: bold;
    }

    /* ---------- Footer ---------- */
    footer {
      background-color: #333;
      color: white;
      text-align: center;
      padding: 15px;
      margin-top: 20px;
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <h1>🩸 Blood Donor Finder</h1>
    <p>Find blood donors near you. Donate blood, save lives.</p>
  </header>

  <!-- Navigation -->
  <nav>
    <a href="#search">Find Donor</a>
    <a href="#register">Become a Donor</a>
    <a href="#about">About</a>
  </nav>

  <div class="container">

    <!-- Search Section -->
    <div class="box" id="search">
      <h2>Find a Donor</h2>
      <div class="search-row">
        <div>
          <label for="searchBlood">Blood Group</label>
          <select id="searchBlood">
            <option value="">All</option>
            <option>A+</option>
            <option>A-</option>
            <option>B+</option>
            <option>B-</option>
            <option>AB+</option>
            <option>AB-</option>
            <option>O+</option>
            <option>O-</option>
          </select>
        </div>
        <div>
          <label for="searchCity">City</label>
          <input type="text" id="searchCity" placeholder="e.g. Kathmandu">
        </div>
      </div>
      <button onclick="searchDonors()">Search</button>
      <button onclick="showAllDonors()">Show All</button>

      <p id="resultCount" style="margin-top: 15px;"></p>

      <table>
        <thead>
          <tr>
            <th>Name</th>
            <th>Blood Group</th>
            <th>City</th>
            <th>Phone</th>
          </tr>
        </thead>
        <tbody id="donorTable">
          <!-- Donor rows are added here by JavaScript -->
        </tbody>
      </table>
    </div>

    <!-- Register Section -->
    <div class="box" id="register">
      <h2>Become a Donor</h2>
      <form id="donorForm">
        <label for="name">Full Name</label>
        <input type="text" id="name" placeholder="Enter your full name" required>

        <label for="age">Age</label>
        <input type="number" id="age" placeholder="Must be 18 to 60" min="18" max="60" required>

        <label for="blood">Blood Group</label>
        <select id="blood" required>
          <option value="">Select blood group</option>
          <option>A+</option>
          <option>A-</option>
          <option>B+</option>
          <option>B-</option>
          <option>AB+</option>
          <option>AB-</option>
          <option>O+</option>
          <option>O-</option>
        </select>

        <label for="city">City</label>
        <input type="text" id="city" placeholder="Enter your city" required>

        <label for="phone">Phone Number</label>
        <input type="tel" id="phone" placeholder="10-digit mobile number" pattern="[0-9]{10}" required>

        <button type="submit">Register</button>
        <p class="message" id="formMessage"></p>
      </form>
    </div>

    <!-- About Section -->
    <div class="box" id="about">
      <h2>About</h2>
      <p>
        Blood Donor Finder is a simple website that connects people who need blood
        with voluntary donors. Donors can register with their blood group and city,
        and anyone can search for a donor in an emergency.
      </p>
      <br>
      <p><strong>Who can donate?</strong> Healthy people aged 18 to 60, weighing at least 45 kg,
        can usually donate blood every 3 months.</p>
    </div>

  </div>

  <!-- Footer -->
  <footer>
    <p>&copy; 2026 Blood Donor Finder | College Project</p>
  </footer>

  <script>
    // Sample donors (fictional data for demo)
    let donors = [
      { name: "Ram Sharma",     blood: "A+",  city: "Kathmandu", phone: "9800000001" },
      { name: "Sita Thapa",     blood: "O+",  city: "Pokhara",   phone: "9800000002" },
      { name: "Hari Gurung",    blood: "B+",  city: "Lalitpur",  phone: "9800000003" },
      { name: "Gita Rai",       blood: "AB+", city: "Kathmandu", phone: "9800000004" },
      { name: "Bikash Tamang",  blood: "O-",  city: "Bhaktapur", phone: "9800000005" },
      { name: "Anita Magar",    blood: "A-",  city: "Chitwan",   phone: "9800000006" },
      { name: "Suresh KC",      blood: "B-",  city: "Pokhara",   phone: "9800000007" },
      { name: "Puja Shrestha",  blood: "O+",  city: "Kathmandu", phone: "9800000008" }
    ];

    // Load saved donors from the browser (if any)
    try {
      const saved = localStorage.getItem("donors");
      if (saved) {
        donors = JSON.parse(saved);
      }
    } catch (e) {
      // If storage is not available, just use the sample data
    }

    // Save donors to the browser
    function saveDonors() {
      try {
        localStorage.setItem("donors", JSON.stringify(donors));
      } catch (e) {
        // Ignore if storage is not available
      }
    }

    // Show a list of donors in the table
    function displayDonors(list) {
      const table = document.getElementById("donorTable");
      table.innerHTML = "";

      if (list.length === 0) {
        table.innerHTML = "<tr><td colspan='4' style='text-align:center;'>No donors found.</td></tr>";
      }

      list.forEach(function (donor) {
        const row = document.createElement("tr");
        row.innerHTML =
          "<td>" + donor.name + "</td>" +
          "<td><span class='blood-badge'>" + donor.blood + "</span></td>" +
          "<td>" + donor.city + "</td>" +
          "<td><a href='tel:" + donor.phone + "'>" + donor.phone + "</a></td>";
        table.appendChild(row);
      });

      document.getElementById("resultCount").textContent = list.length + " donor(s) found";
    }

    // Search by blood group and city
    function searchDonors() {
      const blood = document.getElementById("searchBlood").value;
      const city = document.getElementById("searchCity").value.trim().toLowerCase();

      const results = donors.filter(function (donor) {
        const bloodMatch = blood === "" || donor.blood === blood;
        const cityMatch = city === "" || donor.city.toLowerCase().includes(city);
        return bloodMatch && cityMatch;
      });

      displayDonors(results);
    }

    // Show every donor
    function showAllDonors() {
      document.getElementById("searchBlood").value = "";
      document.getElementById("searchCity").value = "";
      displayDonors(donors);
    }

    // Register a new donor
    document.getElementById("donorForm").addEventListener("submit", function (event) {
      event.preventDefault();

      const newDonor = {
        name: document.getElementById("name").value.trim(),
        blood: document.getElementById("blood").value,
        city: document.getElementById("city").value.trim(),
        phone: document.getElementById("phone").value.trim()
      };

      donors.push(newDonor);
      saveDonors();
      displayDonors(donors);

      document.getElementById("formMessage").textContent =
        "Thank you, " + newDonor.name + "! You are now registered as a donor.";
      this.reset();
    });

    // Show all donors when the page loads
    displayDonors(donors);
  </script>

</body>
</html>
