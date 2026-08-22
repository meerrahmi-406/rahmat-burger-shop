<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Rahmat Burger Shop | Washbood Panjgur</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: Arial, sans-serif;
      background: #fff8ed;
      color: #222;
    }

    header {
      background: linear-gradient(135deg, #d71920, #ff8c00);
      color: white;
      text-align: center;
      padding: 55px 20px;
    }

    header h1 {
      font-size: 42px;
      margin-bottom: 12px;
    }

    header p {
      font-size: 20px;
    }

    .container {
      max-width: 1000px;
      margin: auto;
      padding: 35px 20px;
    }

    .title {
      text-align: center;
      color: #d71920;
      font-size: 32px;
      margin-bottom: 25px;
    }

    .menu {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 20px;
    }

    .food {
      background: white;
      padding: 25px;
      text-align: center;
      border-radius: 18px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.12);
      transition: 0.3s;
    }

    .food:hover {
      transform: translateY(-5px);
    }

    .emoji {
      font-size: 50px;
      margin-bottom: 12px;
    }

    .food h3 {
      font-size: 22px;
      margin-bottom: 8px;
      color: #d71920;
    }

    .food p {
      color: #666;
    }

    .contact {
      margin-top: 40px;
      background: #222;
      color: white;
      text-align: center;
      padding: 35px 20px;
      border-radius: 20px;
    }

    .contact h2 {
      color: #ffae00;
      margin-bottom: 15px;
    }

    .contact p {
      margin: 8px 0;
      font-size: 17px;
    }

    .whatsapp {
      display: inline-block;
      margin-top: 20px;
      padding: 15px 28px;
      background: #25D366;
      color: white;
      text-decoration: none;
      border-radius: 30px;
      font-weight: bold;
      font-size: 18px;
    }

    footer {
      margin-top: 40px;
      background: #111;
      color: #aaa;
      text-align: center;
      padding: 22px;
    }

    @media (max-width: 600px) {
      header h1 {
        font-size: 32px;
      }

      header p {
        font-size: 17px;
      }
    }
  </style>
</head>

<body>

  <header>
    <h1>🍔 Rahmat Burger Shop</h1>
    <p>Delicious Food in Washbood, Panjgur</p>
  </header>

  <div class="container">

    <h2 class="title">🍽️ Our Menu</h2>

    <div class="menu">

      <div class="food">
        <div class="emoji">🍔</div>
        <h3>Burger</h3>
        <p>Fresh & delicious burgers</p>
      </div>

      <div class="food">
        <div class="emoji">🍕</div>
        <h3>Pizza</h3>
        <p>Hot and tasty pizza</p>
      </div>

      <div class="food">
        <div class="emoji">☕</div>
        <h3>Tea</h3>
        <p>Fresh hot tea</p>
      </div>

      <div class="food">
        <div class="emoji">🍟</div>
        <h3>French Fries</h3>
        <p>Crispy golden fries</p>
      </div>

      <div class="food">
        <div class="emoji">🌯</div>
        <h3>Chicken Roll</h3>
        <p>Delicious chicken roll</p>
      </div>

      <div class="food">
        <div class="emoji">🍦</div>
        <h3>Ice Cream</h3>
        <p>Cool and creamy ice cream</p>
      </div>

      <div class="food">
        <div class="emoji">🫓</div>
        <h3>Paratha</h3>
        <p>Fresh hot paratha</p>
      </div>

    </div>

    <div class="contact">

      <h2>📍 Visit Rahmat Burger Shop</h2>

      <p><strong>Address:</strong> Sardar Abad, Washbood, Panjgur</p>

      <p><strong>Phone:</strong> 0332 3961145</p>

      <a
        class="whatsapp"
        href="https://wa.me/923323961145"
        target="_blank">
        💬 Order on WhatsApp
      </a>

    </div>

  </div>

  <footer>
    © 2026 Rahmat Burger Shop | Washbood, Panjgur
  </footer>

</body>
</html>
