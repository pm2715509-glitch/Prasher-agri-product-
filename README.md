<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Praashar Agriculture Business</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0; padding: 0;
      background: #f5fff5;
      color: #333;
    }
    header {
      background: #2e7d32;
      color: white;
      padding: 20px;
      text-align: center;
    }
    nav {
      display: flex;
      justify-content: center;
      background: #1b5e20;
      flex-wrap: wrap;
    }
    nav a {
      color: white;
      text-decoration: none;
      padding: 14px 20px;
      display: block;
    }
    nav a:hover {
      background: #388e3c;
    }
    section {
      padding: 40px;
      max-width: 1000px;
      margin: auto;
    }
    .hero {
      text-align: center;
      background: url('https://images.unsplash.com/photo-1599639952234-bb6a5ce0df19?ixlib=rb-4.0.3&q=80&fm=jpg') center/cover no-repeat;
      color: white;
      padding: 100px 20px;
    }
    .hero h1 {
      font-size: 48px;
      margin: 0;
      text-shadow: 2px 2px 5px #000;
    }
    .hero p {
      font-size: 20px;
      margin-top: 10px;
    }
    .products, .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }
    .card, .gallery img {
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
      text-align: center;
    }
    .gallery img {
      width: 100%;
      height: 200px;
      object-fit: cover;
      cursor: pointer;
      transition: transform 0.3s;
    }
    .gallery img:hover {
      transform: scale(1.05);
    }
    footer {
      background: #2e7d32;
      color: white;
      text-align: center;
      padding: 20px;
      margin-top: 20px;
    }
    form input, form textarea {
      width: 100%;
      padding: 10px;
      margin: 8px 0;
      border: 1px solid #ccc;
      border-radius: 5px;
    }
    form button {
      background: #2e7d32;
      color: white;
      padding: 10px 20px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    form button:hover {
      background: #1b5e20;
    }
    iframe {
      width: 100%;
      height: 300px;
      border: 0;
      border-radius: 10px;
      margin-top: 20px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Praashar Agriculture Business</h1>
    <p>Growing Nature, Growing Future</p>
  </header>

  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#products">Products</a>
    <a href="#gallery">Gallery</a>
    <a href="#contact">Contact</a>
  </nav>

  <section id="home" class="hero">
    <h1>Welcome to Praashar Agriculture Business</h1>
    <p>Fresh Produce, Organic Farming & Trusted Quality</p>
  </section>

  <section id="about">
    <h2>About Us</h2>
    <p>
      At <b>Praashar Agriculture Business</b>, we believe in sustainable farming practices 
      that bring fresh and healthy produce directly from our fields to your home. 
      Our mission is to support nature, empower farmers, and deliver quality you can trust.
    </p>
  </section>

  <section id="products">
    <h2>Our Products</h2>
    <div class="products">
      <div class="card">
        <h3>Fresh Vegetables</h3>
        <p>Locally grown, chemical-free vegetables full of nutrition.</p>
      </div>
      <div class="card">
        <h3>Organic Grains</h3>
        <p>Healthy and natural grains directly from our farms.</p>
      </div>
      <div class="card">
        <h3>Dairy Products</h3>
        <p>Pure and fresh milk, ghee, and other dairy items.</p>
      </div>
    </div>
  </section>

  <section id="gallery">
    <h2>Our Farm Gallery</h2>
    <div class="gallery">
      <img src="https://images.unsplash.com/photo-1592928303009-5f21853fba85?q=80&fm=jpg" alt="Farm field">
      <img src="https://images.unsplash.com/photo-1600431521340-491eca880813?q=80&fm=jpg" alt="Harvest">
      <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?q=80&fm=jpg" alt="Vegetables">
      <img src="https://images.unsplash.com/photo-1589927986089-35812388d1a7?q=80&fm=jpg" alt="Dairy">
    </div>
  </section>

  <section id="contact">
    <h2>Contact Us</h2>
    <p>Have questions or want to place an order? Get in touch!</p>
    <form>
      <input type="text" placeholder="Your Name" required>
      <input type="email" placeholder="Your Email" required>
      <textarea placeholder="Your Message" rows="5" required></textarea>
      <button type="submit">Send Message</button>
    </form>

    <!-- Google Map Embed -->
    <h3>Find Us Here:</h3>
    <iframe 
      src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3153.198758343021!2d-122.08424938468162!3d37.42199977982525!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x808fb5e9e93a5f1d%3A0x5a5f1d9d44f4b9d5!2sGoogleplex!5e0!3m2!1sen!2sin!4v1614034234000!5m2!1sen!2sin" 
      allowfullscreen="" loading="lazy">
    </iframe>
  </section>

  <footer>
    <p>&copy; 2025 Praashar Agriculture Business | All Rights Reserved</p>
  </footer>

</body>
</html>
