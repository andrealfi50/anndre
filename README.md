# anndre
mapel pilihan
<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>ANDRE STORE</title>
  <style>
    :root{--accent:#1f2937;--muted:#6b7280}
    *{box-sizing:border-box}
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial;line-height:1.4;margin:0;color:var(--accent)}
    header{background:#fff;border-bottom:1px solid #e6e7ea;padding:18px 24px;display:flex;align-items:center;justify-content:space-between}
    .brand{font-weight:700;letter-spacing:0.6px}
    nav ul{list-style:none;margin:0;padding:0;display:flex;gap:12px}
    nav a{text-decoration:none;color:var(--muted)}
    .hero{padding:48px 24px;text-align:center}
    .hero h1{font-size:36px;margin:6px 0}
    .subscribe{margin-top:12px}
    .subscribe input{padding:10px;border:1px solid #d1d5db;border-radius:6px;min-width:260px}
    .subscribe button{padding:10px 14px;margin-left:8px;border-radius:6px;border:0;background:#111;color:#fff}
    .container{max-width:980px;margin:24px auto;padding:0 16px}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px}
    .card{background:#fff;border:1px solid #eef0f3;border-radius:12px;padding:14px;display:flex;flex-direction:column;align-items:center;text-align:center}
    .card img{width:100%;height:160px;object-fit:cover;border-radius:8px}
    .card h3{margin:10px 0 6px}
    .card p{margin:0;color:var(--muted);font-size:14px}
    .price{font-weight:700;margin-top:8px}
    footer{padding:18px 16px;text-align:center;color:var(--muted);font-size:14px;border-top:1px solid #e6e7ea;margin-top:36px}
    @media(min-width:800px){.hero h1{font-size:48px}}
  </style>
</head>
<body>
  <header>
    <div class="brand">ANDRE STORE</div>
    <nav>
      <ul>
        <li><a href="#">Beranda</a></li>
        <li><a href="#produk">Produk</a></li>
        <li><a href="#kontak">Kontak</a></li>
      </ul>
    </nav>
  </header>

  <section class="hero">
    <div class="container">
      <h2>WELCOME</h2>
      <h1>ANDRE STORE</h1>
      <div class="subscribe">
        <input aria-label="email" placeholder="Masukkan email Anda di sini" />
        <button>Kirim</button>
      </div>
    </div>
  </section>

  <main class="container">
    <section id="produk">
      <h2>BEST SELLER</h2>
      <p style="color:var(--muted)">Provide a general description of the items below and introduce the services you offer.</p>
      <div class="grid" style="margin-top:12px">
        <article class="card">
          <img src="https://via.placeholder.com/600x400?text=Hoodie" alt="Hoodie Best Seller" />
          <h3>Hoodie</h3>
          <p>“Hoodie paling laris! Nyaman dipakai, bikin gaya makin kece.”</p>
          <div class="price">Rp 150.000</div>
        </article>

        <article class="card">
          <img src="https://via.placeholder.com/600x400?text=Sweater" alt="Sweater Best Seller" />
          <h3>Sweater</h3>
          <p>Sweater hangat, nyaman, dan kece ini laris manis diburu banyak orang.</p>
          <div class="price">Rp 120.000</div>
        </article>

        <article class="card">
          <img src="https://via.placeholder.com/600x400?text=Jaket" alt="Jaket Best Seller" />
          <h3>Jaket</h3>
          <p>Jaket ini laris manis karena kualitas premium + harga ramah kantong.</p>
          <div class="price">Rp 180.000</div>
        </article>
      </div>
    </section>

    <section id="kontak" style="margin-top:28px">
      <h2>Ikuti Kami</h2>
      <p style="color:var(--muted)">Ikuti media sosial kami untuk update produk dan promo.</p>
      <div style="margin-top:8px;display:flex;gap:8px">
        <a href="#">LinkedIn</a>
        <a href="#">Facebook</a>
        <a href="#">Twitter</a>
      </div>
    </section>
  </main>

  <footer>
    © 2025 oleh ANDRE STORE. Didukung dan dijamin oleh Wix
  </footer>

</body>
</html>
