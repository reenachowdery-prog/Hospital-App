# Hospital-App
<!DOCTYPE html>
<html>
<head>
  <title>Website with Navbar on Top</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
    }

    /* Navbar */
    .navbar {
      background: #333;
      padding: 10px;
      display: flex;
      gap: 20px;
      justify-content: center;
      position: sticky;
      top: 0;
      z-index: 1000;
    }
    .navbar a {
      color: white;
      text-decoration: none;
      cursor: pointer;
    }
    .navbar a:hover {
      text-decoration: underline;
    }

    /* Banner */
    .banner {
      background: url('https://via.placeholder.com/1200x200') no-repeat center center;
      background-size: cover;
      height: 200px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      font-size: 2em;
      font-weight: bold;
      text-shadow: 2px 2px 4px rgba(0,0,0,0.7);
    }

    /* Forms as modals */
    .form-box {
      display: none; 
      position: fixed;
      top: 50%; left: 50%;
      transform: translate(-50%, -50%);
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.5);
      z-index: 1100;
      width: 350px;
      max-height: 80vh;
      overflow-y: auto;
    }
    .form-box h2 {
      margin-top: 0;
      text-align: center;
    }
    .form-box input, 
    .form-box select, 
    .form-box textarea, 
    .form-box button {
      width: 100%;
      margin: 8px 0;
      padding: 8px;
    }

    /* Dark overlay */
    .overlay {
      display: none;
      position: fixed;
      top: 0; left: 0;
      width: 100%; height: 100%;
      background: rgba(0,0,0,0.5);
      z-index: 1000;
    }

    /* Footer */
    .footer {
      background: #333;
      color: white;
      text-align: center;
      padding: 15px;
      margin-top: 20px;
    }
  </style>
</head>
<body>

  <!-- Navbar -->
  <div class="navbar">
    <a onclick="openForm('patientForm')">Patient Information</a>
    <a onclick="openForm('doctorForm')">Doctor Login</a>
    <a onclick="openForm('bookingForm')">Booking</a>
  </div>

  <!-- Banner -->
  <div class="banner">
    Welcome to My Website
  </div>

  <!-- Overlay -->
  <div id="overlay" class="overlay" onclick="closeForms()"></div>

  <!-- Patient Information Form -->
  <div id="patientForm" class="form-box">
    <h2>Patient Information</h2>
    <form method="post" action="backend.php">
      <label for="pname">Patient Name:</label>
      <input type="text" id="pname" name="pname" required>

      <label for="gender">Gender:</label>
      <select id="gender" name="gender" required>
        <option value="">--Select Gender--</option>
        <option value="Male">Male</option>
        <option value="Female">Female</option>
        <option value="Other">Other</option>
      </select>

      <label for="idnumber">ID Number:</label>
      <input type="text" id="idnumber" name="idnumber" required>

      <label for="age">Age:</label>
      <input type="number" id="age" name="age" required >

      <label>Insurance:</label>
      <select name="insurance">
        <option value="">--Select Insurance--</option>
        <option value="MedLife Insurance">MedLife Insurance</option>
        <option value="HealthSecure">HealthSecure</option>
        <option value="CarePlus Insurance">CarePlus Insurance</option>
        <option value="Global Health Cover">Global Health Cover</option>
        <option value="SafeWell Insurance">SafeWell Insurance</option>
      </select>

      <label>Doctor:</label>
      <select name="doctor" required>
        <option value="">--Select Doctor--</option>
        <option value="Dr. John Smith">Dr. John Smith – Cardiologist</option>
        <option value="Dr. Alysha Johnson">Dr. Alysha Johnson – Pediatrician</option>
        <option value="Dr. Ahmed Ali">Dr. Ahmed Ali – General Surgeon</option>
        <option value="Dr. Maria Lopez">Dr. Maria Lopez – Dermatologist</option>
        <option value="Dr. Rina Brown">Dr. Rina Brown – Orthopedic Specialist</option>
      </select>
      <button type="submit">Submit</button>
    </form>
  </div>

  <!-- Doctor Login Form -->
  <div id="doctorForm" class="form-box">
    <h2>Doctor Login</h2>
    <form method="post" action="doctor_login.php">
      <label for="username">Username:</label>
      <input type="text" id="username" name="username" required>

      <label for="password">Password:</label>
      <input type="password" id="password" name="password" required>

      <button type="submit">Login</button>
    </form>
  </div>

  <!-- Booking Form -->
  <div id="bookingForm" class="form-box">
    <h2>Patient Booking Form</h2>
    <form method="post" action="booking_backend.php">
      <label for="bpname">Patient Name:</label>
      <input type="text" id="bpname" name="pname" required>

      <label for="bage">Age:</label>
      <input type="number" id="bage" name="age" min="0" required>

      <label for="bgender">Gender:</label>
      <select id="bgender" name="gender" required>
        <option value="">--Select Gender--</option>
        <option value="Male">Male</option>
        <option value="Female">Female</option>
        <option value="Other">Other</option>
      </select>

      <label for="doctor">Choose Doctor:</label>
      <select id="doctor" name="doctor" required>
        <option value="">--Select Doctor--</option>
        <option value="Dr. Ahmed - Cardiologist">Dr. Ahmed - Cardiologist</option>
        <option value="Dr. Alysha - Dentist">Dr. Alysha - Dentist</option>
        <option value="Dr. Rina - General Physician">Dr. Rina - General Physician</option>
      </select>

      <label for="date">Preferred Date:</label>
      <input type="date" id="date" name="date" required>

      <label for="time">Preferred Time:</label>
      <input type="time" id="time" name="time" required>

      <label for="symptoms">Symptoms / Reason:</label>
      <textarea id="symptoms" name="symptoms" placeholder="Describe briefly..." required></textarea>

      <button type="submit">Book Appointment</button>
    </form>
  </div>

  <!-- Footer -->
  <div class="footer">
    &copy; 2025 My Website | All Rights Reserved
  </div>

  <!-- JS -->
  <script>
    function openForm(id) {
      closeForms();
      document.getElementById(id).style.display = 'block';
      document.getElementById('overlay').style.display = 'block';
    }
    function closeForms() {
      document.querySelectorAll('.form-box').forEach(f => f.style.display = 'none');
      document.getElementById('overlay').style.display = 'none';
    }
  </script>

</body>
</html>
