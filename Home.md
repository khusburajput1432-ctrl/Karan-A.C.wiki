
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Karan A.C. | AC Repair & Service</title>
  <meta name="description" content="Karan A.C. - AC Repair, Service, Installation and Gas Filling. Contact us for reliable AC service.">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #f5f9fc;
      color: #222;
      line-height: 1.6;
    }

    header {
      background: linear-gradient(135deg, #0066ff, #00b4ff);
      color: white;
      padding: 18px 7%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 1000;
      box-shadow: 0 3px 12px rgba(0,0,0,0.15);
    }

    .logo {
      font-size: 27px;
      font-weight: bold;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin-left: 22px;
      font-weight: bold;
    }

    nav a:hover {
      opacity: 0.8;
    }

    .hero {
      min-height: 560px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 70px 7%;
      background: linear-gradient(135deg, #e9f7ff, #ffffff);
    }

    .hero-text {
      max-width: 600px;
    }

    .hero h1 {
      font-size: 52px;
      color: #005bea;
      margin-bottom: 15px;
    }

    .hero h2 {
      font-size: 28px;
      margin-bottom: 18px;
      color: #222;
    }

    .hero p {
      font-size: 18px;
      color: #555;
      margin-bottom: 28px;
    }

    .buttons {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
    }

    .btn {
      display: inline-block;
      padding: 14px 25px;
      border-radius: 30px;
      text-decoration: none;
      color: white;
      font-weight: bold;
      transition: 0.3s;
    }

    .call {
      background: #0066ff;
    }

    .whatsapp {
      background: #25d366;
    }

    .btn:hover {
      transform: translateY(-3px);
      box-shadow: 0 5px 15px rgba(0,0,0,0.18);
    }

    .ac-icon {
      width: 300px;
      height: 210px;
      background: white;
      border-radius: 25px;
      box-shadow: 0 15px 35px rgba(0,0,0,0.12);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 100px;
    }

    section {
      padding: 70px 7%;
    }

    .title {
      text-align: center;
      margin-bottom: 45px;
    }

    .title h2 {
      font-size: 35px;
      color: #005bea;
      margin-bottom: 8px;
    }

    .title p {
      color: #666;
    }

    .services {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 22px;
    }

    .service-card {
      background: white;
      padding: 30px 20px;
      border-radius: 18px;
      text-align: center;
      box-shadow: 0 7px 25px rgba(0,0,0,0.08);
      transition: 0.3s;
    }

    .service-card:hover {
      transform: translateY(-7px);
    }

    .service-icon {
      font-size: 45px;
      margin-bottom: 15px;
    }

    .service-card h3 {
      margin-bottom: 10px;
      color: #222;
    }

    .service-card p {
      color: #666;
      font-size: 15px;
    }

    .about {
      background: white;
    }

    .about-box {
      max-width: 900px;
      margin: auto;
      text-align: center;
    }

    .about-box p {
      font-size: 18px;
      color: #555;
    }

    .contact-box {
      max-width: 850px;
      margin: auto;
      background: white;
      padding: 40px;
      border-radius: 20px;
      box-shadow: 0 8px 30px rgba(0,0,0,0.08);
      text-align: center;
    }

    .contact-item {
      margin: 15px 0;
      font-size: 18px;
    }

    .contact-item strong {
      color: #005bea;
    }

    footer {
      background: #071d35;
      color: white;
      text-align: center;
      padding: 25px 10px;
    }

    .floating-call {
      position: fixed;
      right: 20px;
      bottom: 20px;
      width: 58px;
      height: 58px;
      border-radius: 50%;
      background: #0066ff;
      color: white;
      display: flex;
      align-items: center;
      justify-content: center;
      text-decoration: none;
      font-size: 25px;
      box-shadow: 0 5px 18px rgba(0,0,0,0.25);
      z-index: 999;
    }

    @media (max-width: 900px) {
      .services {
        grid-template-columns: repeat(2, 1fr);
      }

      .hero {
        text-align: center;
        flex-direction: column;
        gap: 45px;
      }

      .buttons {
        justify-content: center;
      }

      nav {
        display: none;
      }
    }

    @media (max-width: 550px) {
      .hero h1 {
        font-size: 40px;
      }

      .hero h2 {
        font-size: 22px;
      }

      .services {
        grid-template-columns: 1fr;
      }

      section {
        padding: 50px 5%;
      }

      .contact-box {
        padding: 25px 15px;
      }
    }
  </style>
</head>

<body>

  <!-- HEADER -->
  <header>
    <div class="logo">❄️ Karan A.C.</div>

    <nav>
      <a href="#home">Home</a>
      <a href="#services">Services</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>


  <!-- HERO -->
  <section class="hero" id="home">

    <div class="hero-text">
      <h1>Karan A.C.</h1>

      <h2>AC Repair & Service</h2>

      <p>
        Fast, reliable and professional AC repair, servicing,
        installation and gas filling services.
      </p>

      <div class="buttons">
        <a class="btn call" href="tel:9528997015">
          📞 Call Now
        </a>

        <a class="btn whatsapp"
           href="https://wa.me/919528997015"
           target="_blank">
          💬 WhatsApp
        </a>
      </div>
    </div>

    <div class="ac-icon">
      ❄️
    </div>

  </section>


  <!-- SERVICES -->
  <section id="services">

    <div class="title">
      <h2>Our Services</h2>
      <p>Complete AC solutions at your doorstep</p>
    </div>

    <div class="services">

      <div class="service-card">
        <div class="service-icon">🔧</div>
        <h3>AC Repair</h3>
        <p>
          Split and window AC repair services.
        </p>
      </div>

      <div class="service-card">
        <div class="service-icon">🧹</div>
        <h3>AC Service</h3>
        <p>
          Professional AC cleaning and servicing.
        </p>
      </div>

      <div class="service-card">
        <div class="service-icon">❄️</div>
        <h3>Gas Filling</h3>
        <p>
          AC gas checking and gas filling service.
        </p>
      </div>

      <div class="service-card">
        <div class="service-icon">⚙️</div>
        <h3>AC Installation</h3>
        <p>
          New AC installation and shifting service.
        </p>
      </div>

    </div>

  </section>


  <!-- ABOUT -->
  <section class="about" id="about">

    <div class="title">
      <h2>About Karan A.C.</h2>
    </div>

    <div class="about-box">

      <p>
        Karan A.C. provides professional air-conditioner
        repair and servicing solutions. We focus on
        reliable service, proper diagnosis and customer
        satisfaction.
      </p>

      <br>

      <p>
        AC Repair • AC Service • Gas Filling • Installation
      </p>

    </div>

  </section>


  <!-- CONTACT -->
  <section id="contact">

    <div class="title">
      <h2>Contact Us</h2>
      <p>Book your AC service today</p>
    </div>

    <div class="contact-box">

      <div class="contact-item">
        📞 <strong>Phone:</strong>
        <a href="tel:9528997015">9528997015</a>
      </div>

      <div class="contact-item">
        💬 <strong>WhatsApp:</strong>
        <a href="https://wa.me/919528997015" target="_blank">
          Chat on WhatsApp
        </a>
      </div>

      <div class="contact-item">
        📍 <strong>Address:</strong>
        Astal Mandir, Band Road, Sangvihar
      </div>

      <br>

      <a class="btn call" href="tel:9528997015">
        📞 Book AC Service
      </a>

    </div>

  </section>


  <!-- FOOTER -->
  <footer>
    <p>© 2026 Karan A.C. | All Rights Reserved</p>
  </footer>


  <!-- FLOATING CALL BUTTON -->
  <a class="floating-call" href="tel:9528997015">
    📞
  </a>

</body>
</html>