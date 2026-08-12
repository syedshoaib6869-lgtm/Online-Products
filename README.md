<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Nura Facial Care</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { 
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
      background: #f4f7f6; 
      color: #222; 
      line-height: 1.6; 
    }
    a { text-decoration: none; color: inherit; }
    ul { list-style: none; }

    header {
      background: #2a9d8f;
      color: #fff;
      padding: 2rem 1rem;
      text-align: center;
    }
    header h1 { font-size: 2rem; margin-bottom: 0.5rem; }
    header p { opacity: 0.9; }

    .container { max-width: 860px; margin: 2rem auto; padding: 0 1.5rem; }

    .product-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1.5rem;
      margin-top: 1rem;
    }

    .product-card {
      background: #fff;
      border-radius: 10px;
      padding: 1.5rem;
      box-shadow: 0 2px 8px rgba(0,0,0,0.07);
      transition: transform .2s, box-shadow .2s;
    }
    .product-card:hover { transform: translateY(-4px); box-shadow: 0 6px 16px rgba(0,0,0,0.12); }

    .product-card h3 { margin-bottom: 0.5rem; font-size: 1.1rem; }
    .product-card p { font-size: 0.9rem; color: #555; margin-bottom: 1rem; }

    .footer {
      text-align: center;
      padding: 2rem;
      color: #777;
      font-size: 0.85rem;
      border-top: 1px solid #eee;
      margin-top: 3rem;
    }

    @media (max-width: 600px) {
      header h1 { font-size: 1.5rem; }
      .product-grid { gap: 1rem; }
    }
  </style>
</head>
<body>

<header>
  <h1>Nura Facial Care</h1>
  <p>Skincare information & product guide</p>
</header>

<div class="container">
  <section>
    <h2>Featured Products</h2>
    <div class="product-grid">
      <div class="product-card">
        <h3>Nuraphil Revitalizing Cream</h3>
        <p>Deep hydration with botanical extracts and barrier-repairing actives.</p>
      </div>
      <div class="product-card">
        <h3>Nura Glow Serum</h3>
        <p>Vitamin-C rich formula for brighter, more even skin tone.</p>
      </div>
      <div class="product-card">
        <h3>Philosopher's Moisturizer</h3>
        <p>Long-lasting moisture lock with squalane & glycerin.</p>
      </div>
    </div>
  </section>

  <section>
    <h2>About Nura</h2>
    <p>Welcome to the Nura skincare information portal. Here you'll find product details, ingredient breakdowns, and care tips to help you maintain healthy, glowing skin.</p>
  </section>
</div>

<footer class="footer">
  <p>&copy; 2025 Nura Facial Care. All rights reserved.</p>
</footer>

</body>
</html>
