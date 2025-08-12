<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Kaki Games - Book Your Gaming Session</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: #111;
      color: #fff;
    }
    header {
      background: #ff5500;
      padding: 1rem;
      text-align: center;
    }
    header h1 {
      margin: 0;
      font-size: 2rem;
    }
    main {
      max-width: 600px;
      margin: 2rem auto;
      background: #222;
      padding: 2rem;
      border-radius: 10px;
      box-shadow: 0 0 15px rgba(0,0,0,0.5);
    }
    h2 {
      text-align: center;
      margin-bottom: 1.5rem;
      color: #ff5500;
    }
    form {
      display: flex;
      flex-direction: column;
    }
    label {
      margin-bottom: 0.5rem;
      font-weight: bold;
    }
    input, select {
      padding: 0.75rem;
      margin-bottom: 1.5rem;
      border: none;
      border-radius: 5px;
      font-size: 1rem;
    }
    input[type="submit"] {
      background: #ff5500;
      color: white;
      cursor: pointer;
      font-weight: bold;
    }
    input[type="submit"]:hover {
      background: #e64900;
    }
    footer {
      text-align: center;
      padding: 1rem;
      margin-top: 2rem;
      font-size: 0.9rem;
      background: #1a1a1a;
      color: #999;
    }
  </style>
</head>
<body>

  <header>
    <h1>Kaki Games</h1>
    <p>Book your next gaming session today!</p>
  </header>

  <main>
    <h2>Reserve Your Spot</h2>
    <form id="bookingForm">
      <label for="name">Full Name</label>
      <input type="text" id="name" name="name" placeholder="Your name" required>

      <label for="email">Email Address</label>
      <input type="email" id="email" name="email" placeholder="you@example.com" required>

      <label for="phone">Phone Number</label>
      <input type="tel" id="phone" name="phone" placeholder="+237 6xx xxx xxx" required>

      <label for="date">Date</label>
      <input type="date" id="date" name="date" required>

      <label for="time">Time</label>
      <input type="time" id="time" name="time" required>

      <label for="duration">Duration</label>
      <select id="duration" name="duration" required>
        <option value="">Select duration</option>
        <option value="1 hour">1 hour</option>
        <option value="2 hours">2 hours</option>
        <option value="3 hours">3 hours</option>
        <option value="4 hours">4 hours</option>
      </select>

      <input type="submit" value="Book Now">
    </form>
  </main>

  <footer>
    &copy; 2025 Kaki Games. All rights reserved.
  </footer>

  <script>
    document.getElementById('bookingForm').addEventListener('submit', function(event) {
      event.preventDefault();

      const name = document.getElementById('name').value.trim();
      const email = document.getElementById('email').value.trim();
      const phone = document.getElementById('phone').value.trim();
      const date = document.getElementById('date').value;
      const time = document.getElementById('time').value;
      const duration = document.getElementById('duration').value;

      if (!name || !email || !phone || !date || !time || !duration) {
        alert('Please fill in all fields.');
        return;
      }

      alert(`Thank you, ${name}! Your gaming session is booked for ${date} at ${time} for ${duration}.`);
      this.reset();
    });
  </script>

</body>
</html>
