# Mishemishe.com
Build a complete, professional, mobile-friendly matchmaking website called MISHEMISHE.  1. HOME PAGE: Modern design, welcome message, register and login buttons, separate registration options for men and women. 2. REGISTRATION: Users must be 18 or older. Register as male or female. Secure authentication, login, logout and password reset. 3. PROFILE

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mishemishe - Find Your Connection</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #fff8fb;
  color: #29202a;
}
header {
  background: #8d245b;
  color: white;
  padding: 22px;
  text-align: center;
}
header h1 { margin: 0; font-size: 30px; }
.hero {
  text-align: center;
  padding: 75px 20px;
}
.hero h2 {
  color: #8d245b;
  font-size: 34px;
}
.hero p {
  font-size: 17px;
  line-height: 1.6;
}
button {
  border: 0;
  padding: 14px 25px;
  margin: 8px;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
}
.primary {
  background: #8d245b;
  color: white;
}
.secondary {
  background: white;
  color: #8d245b;
  border: 1px solid #8d245b;
}
footer {
  text-align: center;
  padding: 25px;
  color: #777;
}
</style>
</head>
<body>
<header>
  <h1>MISHEMISHE</h1>
  <p>Real Connections. Meaningful Relationships.</p>
</header>

<section class="hero">
  <h2>Find Someone Special</h2>
  <p>
    Welcome to Mishemishe, a place where
    meaningful connections begin.
    Meet people and discover new possibilities.
  </p>
  <button class="primary" onclick="location.href='register.html'">
    Create Account
  </button>
  <button class="secondary" onclick="location.href='login.html'">
    Login
  </button>
</section>

<footer>
  <p>© 2026 Mishemishe. All rights reserved.</p>
  <p>For adults aged 18 and above.</p>
</footer>
</body>
</html>
