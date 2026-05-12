<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Foodie Hub Restaurant</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #fff8f0;
      color: #333;
    }

    header {
      background: linear-gradient(to right, #ff5722, #ff9800);
      color: white;
      padding: 20px;
      text-align: center;
      position: sticky;
      top: 0;
      z-index: 1000;
    }

    header h1 {
      font-size: 2.5rem;
    }

    nav {
      margin-top: 10px;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin: 0 15px;
      font-weight: bold;
    }

    .hero {
      height: 90vh;
      background: url('https://images.unsplash.com/photo-1504674900247-0877df9cc836?q=80&w=1200&auto=format&fit=crop') center/cover no-repeat;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
      color: white;
      padding: 20px;
    }

    .hero-content {
      background: rgba(0, 0, 0, 0.6);
      padding: 30px;
      border-radius: 12px;
    }

    .hero h2 {
      font-size: 3rem;
      margin-bottom: 15px;
    }

    .hero p {
      font-size: 1.2rem;
      margin-bottom: 20px;
    }

    .btn {
      background: #ff5722;
      color: white;
      padding: 12px 25px;
      border: none;
      border-radius: 8px;
      font-size: 1rem;
      cursor: pointer;
      transition: 0.3s;
    }

    .btn:hover {
      background: #e64a19;
    }

    section {
      padding: 60px 20px;
    }

    .section-title {
      text-align: center;
      font-size: 2.2rem;
      margin-bottom: 40px;
      color: #ff5722;
    }

    .menu-container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 25px;
    }

    .menu-card {
      background: white;
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      transition: 0.3s;
    }

    .menu-card:hover {
      transform: translateY(-8px);
    }

    .menu-card img {
      width: 100%;
      height: 200px;
      object-fit: cover;
    }

    .menu-content {
      padding: 20px;
    }

    .menu-content h3 {
      margin-bottom: 10px;
    }

    .price {
      color: #ff5722;
      font-size: 1.2rem;
      margin: 10px 0;
      font-weight: bold;
    }

    .cart {
      background: #fff3e0;
      border-radius: 12px;
      padding: 25px;
      max-width: 500px;
      margin: auto;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }

    .cart h3 {
      margin-bottom: 20px;
      text-align: center;
      color: #ff5722;
    }

    #cart-items {
      margin-bottom: 20px;
    }

    .cart-item {
      display: flex;
      justify-content: space-between;
      margin-bottom: 10px;
      border-bottom: 1px solid #ddd;
      padding-bottom: 5px;
    }

    .news-container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 20px;
    }

    .news-card {
      background: white;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }

    .news-card h3 {
      color: #ff5722;
      margin-bottom: 10px;
    }

    footer {
      background: #222;
      color: white;
      text-align: center;
      padding: 20px;
      margin-top: 30px;
    }

    @media(max-width: 768px) {
      .hero h2 {
        font-size: 2rem;
      }

      nav a {
        display: inline-block;
        margin: 8px;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>🍴 Foodie Hub</h1>
    <nav>
      <a href="#home">Home</a>
      <a href="#menu">Menu</a>
      <a href="#cart">Order</a>
      <a href="#news">News</a>
    </nav>
  </header>

  <section class="hero" id="home">
    <div class="hero-content">
      <h2>Welcome to Foodie Hub</h2>
      <p>Scan QR → Open Website → Order Delicious Food 🍕</p>
      <button class="btn" onclick="document.getElementById('menu').scrollIntoView({behavior:'smooth'})">
        Order Now
      </button>
    </div>
  </section>

  <section id="menu">
    <h2 class="section-title">🍔 Our Menu</h2>

    <div class="menu-container">

      <div class="menu-card">
        <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?q=80&w=1200&auto=format&fit=crop" alt="Burger">
        <div class="menu-content">
          <h3>Cheese Burger</h3>
          <p>Loaded with cheese and fresh veggies.</p>
          <div class="price">₹149</div>
          <button class="btn" onclick="addToCart('Cheese Burger',149)">Add to Cart</button>
        </div>
      </div>

      <div class="menu-card">
        <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?q=80&w=1200&auto=format&fit=crop" alt="Pizza">
        <div class="menu-content">
          <h3>Italian Pizza</h3>
          <p>Fresh cheesy pizza with extra toppings.</p>
          <div class="price">₹299</div>
          <button class="btn" onclick="addToCart('Italian Pizza',299)">Add to Cart</button>
        </div>
      </div>

      <div class="menu-card">
        <img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c?q=80&w=1200&auto=format&fit=crop" alt="Salad">
        <div class="menu-content">
          <h3>Healthy Salad</h3>
          <p>Healthy and fresh green salad bowl.</p>
          <div class="price">₹199</div>
          <button class="btn" onclick="addToCart('Healthy Salad',199)">Add to Cart</button>
        </div>
      </div>

      <div class="menu-card">
        <img src="https://images.unsplash.com/photo-1504754524776-8f4f37790ca0?q=80&w=1200&auto=format&fit=crop" alt="Pasta">
        <div class="menu-content">
          <h3>White Sauce Pasta</h3>
          <p>Creamy pasta with rich white sauce.</p>
          <div class="price">₹249</div>
          <button class="btn" onclick="addToCart('White Sauce Pasta',249)">Add to Cart</button>
        </div>
      </div>

    </div>
  </section>

  <section id="cart">
    <h2 class="section-title">🛒 Your Order</h2>

    <div class="cart">
      <h3>Selected Items</h3>
      <div id="cart-items"></div>
      <h2>Total: ₹<span id="total">0</span></h2>
      <br>
      <button class="btn" onclick="placeOrder()">Place Order</button>
    </div>
  </section>

  <section id="news">
    <h2 class="section-title">📰 Latest News</h2>

    <div class="news-container">
      <div class="news-card">
        <h3>🎉 Weekend Offer</h3>
        <p>Get 20% OFF on all pizzas this weekend!</p>
      </div>

      <div class="news-card">
        <h3>🍹 New Drinks Added</h3>
        <p>Try our fresh mocktails and cold coffee now.</p>
      </div>

      <div class="news-card">
        <h3>🚀 Fast QR Ordering</h3>
        <p>Now customers can directly order by scanning QR code on tables.</p>
      </div>
    </div>
  </section>

  <footer>
    <p>© 2026 Foodie Hub Restaurant | Designed using HTML, CSS & JavaScript</p>
  </footer>

  <script>
    let total = 0;

    function addToCart(item, price) {
      const cartItems = document.getElementById('cart-items');

      const div = document.createElement('div');
      div.classList.add('cart-item');
      div.innerHTML = `<span>${item}</span><span>₹${price}</span>`;

      cartItems.appendChild(div);

      total += price;
      document.getElementById('total').innerText = total;
    }

    function placeOrder() {
      if(total === 0) {
        alert('Please add items first!');
      } else {
        alert('✅ Order Placed Successfully!');
      }
    }
  </script>

</body>
</html>
