<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#1769e8">
  <meta name="description" content="TIVO brings social networking and entertainment together. Share posts, connect with people, chat, and explore live TV and entertainment categories.">
  <title>TIVO — Social & Entertainment</title>
  <style>
    :root {
      --blue: #1769e8;
      --blue-dark: #0d4fbd;
      --ink: #14233b;
      --muted: #65748b;
      --line: #e7edf5;
      --surface: #f5f8fd;
      --white: #fff;
      --shadow: 0 18px 55px rgba(31, 66, 122, .12);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0; color: var(--ink); background: var(--white);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      line-height: 1.6;
    }
    a { color: inherit; text-decoration: none; }
    .container { width: min(1120px, calc(100% - 40px)); margin: auto; }
    header {
      height: 76px; display: flex; align-items: center; justify-content: space-between;
      border-bottom: 1px solid var(--line); background: rgba(255,255,255,.92);
      position: sticky; top: 0; z-index: 20; backdrop-filter: blur(14px);
    }
    .brand { display: flex; align-items: center; gap: 11px; font-size: 25px; font-weight: 800; letter-spacing: -.8px; }
    .logo {
      width: 43px; height: 43px; border-radius: 13px; display: grid; place-items: center;
      color: white; font-size: 25px; font-weight: 900;
      background: linear-gradient(145deg, #2786ff, #0d4fc0);
      box-shadow: 0 7px 18px rgba(23,105,232,.28);
    }
    .brand span:last-child { color: var(--blue); }
    nav { display: flex; gap: 27px; color: #506078; font-size: 14px; font-weight: 600; }
    nav a:hover { color: var(--blue); }
    .nav-cta, .button {
      display: inline-flex; align-items: center; justify-content: center; gap: 9px;
      border-radius: 12px; padding: 12px 19px; background: var(--blue); color: white;
      font-weight: 700; border: 1px solid var(--blue); transition: .2s ease;
    }
    .nav-cta:hover, .button:hover { background: var(--blue-dark); transform: translateY(-2px); }
    .hero {
      overflow: hidden; position: relative; padding: 86px 0 80px;
      background: radial-gradient(circle at 82% 24%, #dceaff 0, transparent 31%),
                  linear-gradient(135deg, #f4f8ff 0%, #fff 58%, #edf5ff 100%);
    }
    .hero-grid { display: grid; grid-template-columns: 1.05fr .95fr; align-items: center; gap: 45px; }
    .eyebrow {
      display: inline-flex; align-items: center; gap: 8px; padding: 7px 12px;
      border: 1px solid #d9e8ff; background: #fff; color: var(--blue);
      border-radius: 99px; font-size: 12px; font-weight: 800; letter-spacing: .5px;
    }
    h1 { font-size: clamp(42px, 5.4vw, 68px); line-height: 1.08; letter-spacing: -2.8px; margin: 22px 0 18px; }
    h1 em { color: var(--blue); font-style: normal; }
    .hero-copy { color: var(--muted); font-size: 17px; max-width: 560px; margin-bottom: 29px; }
    .hero-actions { display: flex; flex-wrap: wrap; gap: 12px; align-items: center; }
    .button.secondary { background: white; color: var(--ink); border-color: #dce5f1; }
    .button.secondary:hover { color: var(--blue); background: #f8fbff; }
    .small-note { font-size: 12px; color: #8491a4; margin-top: 16px; }
    .phone-stage { min-height: 440px; position: relative; display: flex; align-items: center; justify-content: center; }
    .glow { position: absolute; width: 360px; height: 360px; border-radius: 50%; background: #d8e8ff; filter: blur(2px); }
    .phone {
      position: relative; width: 238px; padding: 9px; border-radius: 31px;
      background: #16243a; box-shadow: 0 30px 70px rgba(19,49,91,.28);
      transform: rotate(5deg); border: 2px solid #263852;
    }
    .phone img { width: 100%; height: 410px; object-fit: cover; object-position: top; border-radius: 23px; display: block; }
    .float-card {
      position: absolute; z-index: 2; background: white; padding: 13px 16px;
      border-radius: 15px; box-shadow: var(--shadow); font-size: 13px; font-weight: 700;
    }
    .float-card small { display: block; color: var(--muted); font-weight: 500; }
    .float-one { top: 65px; left: 0; }
    .float-two { right: -4px; bottom: 67px; }
    section { padding: 82px 0; }
    .section-head { text-align: center; max-width: 650px; margin: 0 auto 42px; }
    .section-head h2 { font-size: clamp(29px, 4vw, 40px); letter-spacing: -1.2px; line-height: 1.2; margin: 0 0 12px; }
    .section-head p { color: var(--muted); margin: 0; }
    .features { display: grid; grid-template-columns: repeat(3, 1fr); gap: 17px; }
    .feature {
      border: 1px solid var(--line); border-radius: 18px; padding: 24px;
      background: white; transition: .2s ease;
    }
    .feature:hover { transform: translateY(-4px); box-shadow: var(--shadow); border-color: #d5e5ff; }
    .feature-icon {
      width: 45px; height: 45px; display: grid; place-items: center; border-radius: 13px;
      background: #edf4ff; color: var(--blue); font-size: 22px; margin-bottom: 15px;
    }
    .feature h3 { margin: 0 0 7px; font-size: 17px; }
    .feature p { color: var(--muted); font-size: 14px; margin: 0; }
    .screens-section { background: var(--surface); }
    .screens { display: grid; grid-template-columns: repeat(5, 1fr); gap: 15px; align-items: start; }
    .screen-card { background: white; border: 1px solid var(--line); border-radius: 17px; padding: 9px; box-shadow: 0 8px 24px rgba(30,60,100,.06); }
    .screen-card img { width: 100%; aspect-ratio: 9 / 19; object-fit: cover; object-position: top; display: block; border-radius: 11px; background: #eaf0f8; }
    .screen-card h3 { font-size: 13px; text-align: center; margin: 10px 2px 3px; }
    .entertainment {
      background: linear-gradient(135deg, #0f55c5, #247df0); color: white; border-radius: 25px;
      padding: 42px; display: grid; grid-template-columns: 1fr 1fr; gap: 30px; align-items: center;
    }
    .entertainment h2 { font-size: 35px; line-height: 1.15; margin: 0 0 13px; letter-spacing: -1px; }
    .entertainment p { color: #e2edff; margin: 0; }
    .chips { display: flex; flex-wrap: wrap; gap: 10px; justify-content: flex-end; }
    .chip { padding: 12px 17px; border-radius: 99px; border: 1px solid rgba(255,255,255,.42); background: rgba(255,255,255,.12); font-weight: 700; }
    .release { text-align: center; padding: 70px 20px; }
    .release h2 { font-size: 34px; margin: 0 0 10px; }
    .release p { color: var(--muted); margin: 0 0 23px; }
    footer { border-top: 1px solid var(--line); padding: 26px 0; color: var(--muted); font-size: 13px; }
    .footer-inner { display: flex; align-items: center; justify-content: space-between; gap: 15px; flex-wrap: wrap; }
    .footer-brand { color: var(--ink); font-weight: 800; }
    @media (max-width: 800px) {
      nav { display: none; }
      .hero { padding: 58px 0 45px; }
      .hero-grid { grid-template-columns: 1fr; text-align: center; gap: 15px; }
      .hero-copy { margin-left: auto; margin-right: auto; }
      .hero-actions { justify-content: center; }
      .phone-stage { min-height: 390px; }
      .phone { width: 205px; }
      .phone img { height: 350px; }
      .float-one { left: 4%; top: 45px; }
      .float-two { right: 3%; bottom: 45px; }
      .features { grid-template-columns: repeat(2, 1fr); }
      .screens { grid-template-columns: repeat(3, 1fr); }
      .entertainment { grid-template-columns: 1fr; text-align: center; padding: 30px 22px; }
      .chips { justify-content: center; }
    }
    @media (max-width: 520px) {
      .container { width: min(100% - 28px, 1120px); }
      header { height: 66px; }
      .brand { font-size: 22px; }
      .nav-cta { padding: 9px 12px; font-size: 12px; }
      h1 { letter-spacing: -1.8px; }
      .hero-copy { font-size: 15px; }
      section { padding: 62px 0; }
      .features { grid-template-columns: 1fr; }
      .screens { grid-template-columns: repeat(2, 1fr); }
      .screen-card:last-child { grid-column: 1 / -1; width: 52%; justify-self: center; }
      .float-card { font-size: 11px; padding: 10px 12px; }
    }
  </style>
</head>
<body>
  <header>
    <div class="container" style="display:flex;align-items:center;justify-content:space-between;width:100%">
      <a class="brand" href="#" aria-label="TIVO home"><span class="logo">T</span><span>TIVO</span></a>
      <nav aria-label="Main navigation">
        <a href="#features">Features</a>
        <a href="#screenshots">Screenshots</a>
        <a href="#entertainment">Entertainment</a>
        <a href="#about">About</a>
      </nav>
      <a class="nav-cta" href="#download">Explore TIVO <span aria-hidden="true">↗</span></a>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container hero-grid">
        <div>
          <span class="eyebrow">✦ SOCIAL · CHAT · ENTERTAINMENT</span>
          <h1>Connect more.<br><em>Explore TIVO.</em></h1>
          <p class="hero-copy">A single place to share your moments, connect with people, chat, and explore entertainment. Discover the TIVO experience.</p>
          <div class="hero-actions">
            <a class="button" href="#features">Discover features <span aria-hidden="true">→</span></a>
            <a class="button secondary" href="#screenshots">View screenshots</a>
          </div>
          <p class="small-note">TIVO · Version 1.0 (Build 1)</p>
        </div>
        <div class="phone-stage" aria-label="TIVO app preview">
          <div class="glow"></div>
          <div class="float-card float-one">✦ Social Feed<small>Posts, photos & videos</small></div>
          <div class="phone"><img src="https://i.postimg.cc/4dGRbdjF/Screenshot-2026-1203-014311.jpg" alt="TIVO home page preview"></div>
          <div class="float-card float-two">▶ Live TV<small>Entertainment categories</small></div>
        </div>
      </div>
    </section>

    <section id="features">
      <div class="container">
        <div class="section-head">
          <h2>Everything in one experience</h2>
          <p>Explore the social and entertainment features shown in the TIVO app interface.</p>
        </div>
        <div class="features">
          <article class="feature"><div class="feature-icon">▤</div><h3>Social Feed</h3><p>Browse posts, photos, and videos. Like, comment on, and share content.</p></article>
          <article class="feature"><div class="feature-icon">◎</div><h3>Personal Profiles</h3><p>Manage your profile, profile photo, cover photo, and shared content.</p></article>
          <article class="feature"><div class="feature-icon">✉</div><h3>Messenger</h3><p>Access messaging and chat-related settings from the app.</p></article>
          <article class="feature"><div class="feature-icon">♧</div><h3>Notifications</h3><p>Notification controls for messages, social activity, and friend requests.</p></article>
          <article class="feature"><div class="feature-icon">◉</div><h3>Privacy Controls</h3><p>Manage online status, read receipts, and typing indicator preferences.</p></article>
          <article class="feature"><div class="feature-icon">▣</div><h3>App Settings</h3><p>Choose language and theme, manage saved posts, and check app updates.</p></article>
        </div>
      </div>
    </section>

    <section class="screens-section" id="screenshots">
      <div class="container">
        <div class="section-head">
          <h2>Take a closer look</h2>
          <p>Real interface previews from TIVO Version 1.0.</p>
        </div>
        <div class="screens">
          <div class="screen-card"><img src="https://i.postimg.cc/4dGRbdjF/Screenshot-2026-1203-014311.jpg" alt="TIVO social home feed"><h3>Home Feed</h3></div>
          <div class="screen-card"><img src="assets/profile.jpg" alt="TIVO user profile"><h3>User Profile</h3></div>
          <div class="screen-card"><img src="assets/settings.jpg" alt="TIVO settings screen"><h3>Settings</h3></div>
          <div class="screen-card"><img src="assets/profile-posts.jpg" alt="TIVO profile posts"><h3>Profile Posts</h3></div>
          <div class="screen-card"><img src="https://i.postimg.cc/50JWq0DG/Screenshot-20261203-014353.jpg" alt="TIVO Live TV screen"><h3>Live TV</h3></div>
        </div>
      </div>
    </section>

    <section id="entertainment">
      <div class="container">
        <div class="entertainment">
          <div>
            <h2>Entertainment, your way.</h2>
            <p>Explore the entertainment area with categories displayed in the app, including TV, movies, kids, and music.</p>
          </div>
          <div class="chips">
            <span class="chip">▣ All TV</span>
            <span class="chip">▤ Movies</span>
            <span class="chip">☻ Kids</span>
            <span class="chip">♫ Music</span>
            <span class="chip">● Live TV</span>
          </div>
        </div>
      </div>
    </section>

    <section id="about">
      <div class="container">
        <div class="section-head">
          <h2>Built with a clear vision</h2>
          <p>TIVO is a social and entertainment application developed by Al Mamun Sheikh.</p>
        </div>
        <div class="features" style="grid-template-columns:repeat(auto-fit,minmax(220px,1fr));max-width:760px;margin:auto">
          <article class="feature"><div class="feature-icon">✦</div><h3>Developer</h3><p>Al Mamun Sheikh</p></article>
          <article class="feature"><div class="feature-icon">⌂</div><h3>Role</h3><p>CEO</p></article>
          <article class="feature"><div class="feature-icon">▣</div><h3>Release</h3><p>Version 1.0 · Build 1</p></article>
        </div>
      </div>
    </section>

    <section class="release" id="download">
      <div class="container">
        <h2>Discover TIVO</h2>
        <p>Explore the app experience and stay connected.</p>
        <!-- Add your official Google Play Store or APK URL to the button below when available. -->
        <a class="button" href="https://github.com/tzalmamun/TIVO/releases/download/Tivoapp/TIVO_1.0.apk" target="_blank" rel="noopener">Download TIVO APK <span aria-hidden="true">↗</span></a>
        <p class="small-note">Android APK · Version 1.0 (Build 1)</p>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-inner">
      <div><span class="footer-brand">TIVO</span> · Social & Entertainment</div>
      <div>Developed by <strong>Al Mamun Sheikh</strong> · CEO</div>
      <div>© <span id="year"></span> TIVO. All rights reserved.</div>
    </div>
  </footer>
  <script>document.getElementById("year").textContent = new Date().getFullYear();</script>
</body>
</html>
