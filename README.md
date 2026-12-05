<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Premium Subscription — Global Digital Plans</title>
  <style>
    :root {
      --bg: #0b0b0f;
      --card: #16161e;
      --border: #262633;
      --accent: #e50914;
      --accent-hover: #ff1e27;
      --text: #f4f4f6;
      --muted: #9ca3af;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; }
    body { background: var(--bg); color: var(--text); line-height: 1.5; padding: 20px; }
    .container { max-width: 900px; margin: 0 auto; }
    header { text-align: center; padding: 30px 10px 35px; }
    header h1 { font-size: 2rem; font-weight: 800; letter-spacing: -0.5px; text-transform: uppercase; }
    header h1 span { color: var(--accent); }
    header p { color: var(--muted); margin-top: 8px; font-size: 0.95rem; }
    .badges { display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; margin-top: 16px; }
    .badge { background: var(--card); border: 1px solid var(--border); padding: 6px 12px; border-radius: 999px; font-size: 0.8rem; color: #d1d5db; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 18px; }
    .card { background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 22px; display: flex; flex-direction: column; justify-content: space-between; transition: transform 0.2s, border-color 0.2s; }
    .card:hover { transform: translateY(-4px); border-color: var(--accent); }
    .tag { display: inline-block; background: rgba(229, 9, 20, 0.15); color: #ff4d57; font-size: 0.75rem; font-weight: 700; padding: 4px 10px; border-radius: 6px; margin-bottom: 12px; width: fit-content; }
    .card h2 { font-size: 1.25rem; margin-bottom: 6px; }
    .price { font-size: 1.75rem; font-weight: 800; margin: 10px 0; }
    .price span { font-size: 0.85rem; font-weight: 400; color: var(--muted); }
    ul { list-style: none; margin: 12px 0 20px; color: var(--muted); font-size: 0.9rem; }
    ul li { margin-bottom: 6px; }
    ul li::before { content: "✓ "; color: #22c55e; font-weight: bold; }
    .btn { display: block; text-align: center; background: var(--accent); color: #fff; text-decoration: none; font-weight: 700; padding: 12px; border-radius: 8px; transition: background 0.2s; }
    .btn:hover { background: var(--accent-hover); }
    .how-to { background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 22px; margin-top: 32px; text-align: center; }
    .how-to h3 { font-size: 1.1rem; margin-bottom: 8px; }
    .how-to p { color: var(--muted); font-size: 0.9rem; max-width: 650px; margin: 0 auto; }
    footer { text-align: center; margin-top: 40px; padding-top: 20px; border-top: 1px solid var(--border); color: var(--muted); font-size: 0.85rem; }
    footer a { color: var(--text); text-decoration: none; font-weight: 600; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1><span>PREMIUM</span> SUBSCRIPTION</h1>
      <p>Global Digital Plans • Instant Worldwide Delivery • 30-Day Replacement Warranty</p>
      <div class="badges">
        <span class="badge">🌍 Works Worldwide</span>
        <span class="badge">💳 Crypto / Binance Pay / PayPal</span>
        <span class="badge">🛡️ 30-Day Guarantee</span>
      </div>
    </header>

    <section class="grid">
      <!-- Plan 1 -->
      <div class="card">
        <div>
          <span class="tag">MOST POPULAR</span>
          <h2>4K UHD Stream — 1 Screen</h2>
          <div class="price">$3.99 <span>/ month</span></div>
          <ul>
            <li>Ultra HD 4K + HDR Quality</li>
            <li>Private Profile with PIN Lock</li>
            <li>Global Access (No Region Lock)</li>
            <li>Full 30-Day Warranty</li>
          </ul>
        </div>
        <a class="btn" href="https://ig.me" target="_blank" rel="noopener">Chat on Instagram to Order</a>
      </div>

      <!-- Plan 2 -->
      <div class="card">
        <div>
          <span class="tag">BEST VALUE</span>
          <h2>Music Premium — Individual</h2>
          <div class="price">$2.49 <span>/ month</span></div>
          <ul>
            <li>Ad-Free High Quality Audio</li>
            <li>Offline Downloads Enabled</li>
            <li>Activated on Your Own Account</li>
            <li>Worldwide Support</li>
          </ul>
        </div>
        <a class="btn" href="https://ig.me" target="_blank" rel="noopener">Chat on Instagram to Order</a>
      </div>

      <!-- Plan 3 -->
      <div class="card">
        <div>
          <span class="tag">BUNDLE</span>
          <h2>Prime Video + Music</h2>
          <div class="price">$2.99 <span>/ month</span></div>
          <ul>
            <li>Full HD & 4K Originals</li>
            <li>1 Dedicated Screen</li>
            <li>Instant Login Delivery</li>
            <li>30-Day Replacement Support</li>
          </ul>
        </div>
        <a class="btn" href="https://ig.me" target="_blank" rel="noopener">Chat on Instagram to Order</a>
      </div>
    </section>

    <section class="how-to">
      <h3>💬 How to Order via Instagram DM</h3>
      <p>Tap <strong>Chat on Instagram to Order</strong> on your chosen plan, send us the <strong>plan name</strong> and your <strong>preferred payment method</strong> (Crypto, Binance Pay, PayPal, or Card) to <strong>@premium_subscription</strong>, and get instant access within 5–15 minutes.</p>
    </section>

    <footer>
      <p>Need custom plans or multi-month deals? DM <a href="https://www.instagram.com/premium_subscription/" target="_blank" rel="noopener">@premium_subscription</a></p>
    </footer>
  </div>
</body>
</html>
