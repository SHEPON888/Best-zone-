# Best-zone-
A lightweight Amazon affiliate website built with HTML and CSS to showcase product reviews, top deals, and buying guides.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Amazon Affiliate Website</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: #f9f9f9;
      color: #333;
    }
    header {
      background: #222;
      color: #fff;
      padding: 15px;
      text-align: center;
    }
    nav {
      display: flex;
      justify-content: center;
      background: #444;
      padding: 10px;
    }
    nav a {
      color: #fff;
      text-decoration: none;
      margin: 0 15px;
      font-weight: bold;
    }
    nav a:hover {
      color: #ff9900;
    }
    .hero {
      text-align: center;
      padding: 50px 20px;
      background: #eee;
    }
    .hero h2 {
      font-size: 2em;
      margin-bottom: 10px;
    }
    .hero button {
      background: #ff9900;
      color: #fff;
      border: none;
      padding: 12px 20px;
      font-size: 16px;
      border-radius: 5px;
      cursor: pointer;
    }
    .hero button:hover {
      background: #e68a00;
    }
    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      padding: 40px;
    }
    .product-card {
      background: #fff;
      border-radius: 10px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
      padding: 20px;
      text-align: center;
    }
    .product-card img {
      max-width: 100%;
      border-radius: 10px;
    }
    .product-card h2 {
      font-size: 18px;
      margin: 15px 0 10px;
    }
    .product-card p {
      font-size: 14px;
      color: #555;
      margin-bottom: 15px;
    }
    .buy-btn {
      display: inline-block;
      background: #ff9900;
      color: #fff;
      padding: 10px 18px;
      border-radius: 5px;
      text-decoration: none;
      font-weight: bold;
    }
    .buy-btn:hover {
      background: #e68a00;
    }
    footer {
      text-align: center;
      background: #222;
      color: #fff;
      padding: 15px;
      margin-top: 30px;
    }
  </style>
</head>
<body>

  <header>
    <h1>My Amazon Affiliate Website</h1>
    <p>Find the Best Products & Honest Reviews</p>
  </header>

  <nav>
    <a href="#">Home</a>
    <a href="#">Reviews</a>
    <a href="#">Top Deals</a>
    <a href="#">Contact</a>
  </nav>

  <section class="hero">
    <h2>Discover the Best Amazon Products</h2>
    <p>Hand-picked reviews and top deals for 2025</p>
    <button>Browse Now</button>
  </section>

  <section class="products">
    <div class="product-card">
      <img src="https://via.placeholder.com/160" alt="Product 1">
      <h2>Best Laptop 2025</h2>
      <p>This is a powerful laptop with great performance, battery life, and sleek design. Perfect for students and professionals.</p>
      <a class="buy-btn" href="https://www.amazon.com/" target="_blank">Buy on Amazon</a>
    </div>
    <div class="product-card">
      <img src="https://via.placeholder.com/160" alt="Product 2">
      <h2>Smartwatch Under $100</h2>
      <p>Affordable smartwatch with fitness tracking, notifications, and stylish design. Great value for the price.</p>
      <a class="buy-btn" href="https://www.amazon.com/" target="_blank">Buy on Amazon</a>
    </div>
    <div class="product-card">
      <img src="https://via.placeholder.com/160" alt="Product 3">
      <h2>Wireless Earbuds</h2>
      <p>High-quality sound, noise cancellation, and long battery life. A must-have for music lovers.</p>
      <a class="buy-btn" href="https://www.amazon.com/" target="_blank">Buy on Amazon</a>
    </div>
  </section>

  <footer>
    © 2025 My Amazon Affiliate Site <br>
    Designed with ❤️ | Powered by HTML & CSS
  </footer>

</body>
</html>
