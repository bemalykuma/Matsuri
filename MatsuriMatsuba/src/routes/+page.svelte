<script>
  import { onMount } from 'svelte';

  const courses = [
    {
      id: 'html',
      name: 'HTML',
      kanji: '構造',
      icon: '🏯',
      color: '#E85D4A',
      desc: 'สร้างโครงสร้างเว็บเหมือนการวางรากฐานของวัด — แข็งแกร่ง ชัดเจน และมีความหมาย',
      tag: 'พื้นฐาน',
    },
    {
      id: 'css',
      name: 'CSS',
      kanji: '美学',
      icon: '🎐',
      color: '#F4A261',
      desc: 'ตกแต่งเว็บเหมือนชุดยูกาตะ — สวยงาม มีสไตล์ และเต็มไปด้วยชีวิตชีวา',
      tag: 'สไตล์',
    },
    {
      id: 'js',
      name: 'JavaScript',
      kanji: '動き',
      icon: '🎆',
      color: '#F9C74F',
      desc: 'ใส่ชีวิตให้เว็บเหมือนพลุสีสดในคืนเทศกาล — เคลื่อนไหว โต้ตอบ และน่าตื่นเต้น',
      tag: 'ลอจิก',
    },
    {
      id: 'sveltekit',
      name: 'SvelteKit',
      kanji: '速さ',
      icon: '⛩️',
      color: '#FF6B6B',
      desc: 'Framework ที่รวดเร็วเหมือนลมพัดผ่านประตูโทริอิ — สร้างแอปได้อย่างลื่นไหล',
      tag: 'Framework',
    },
    {
      id: 'firebase',
      name: 'Firebase',
      kanji: '炎',
      icon: '🔥',
      color: '#E76F51',
      desc: 'Backend ทรงพลังเหมือนไฟกองบูชา — จัดการข้อมูลและผู้ใช้ได้อย่างง่ายดาย',
      tag: 'Backend',
    },
    {
      id: 'tailwind',
      name: 'Tailwind CSS',
      kanji: '流れ',
      icon: '🌊',
      color: '#4CC9F0',
      desc: 'Utility-first CSS เหมือนกระแสน้ำที่ไหลเร็ว — ออกแบบ UI ได้ทันใจไม่ต้องออกจากไฟล์',
      tag: 'CSS Tools',
    },
    {
      id: 'figma',
      name: 'Figma',
      kanji: '夢想',
      icon: '🎋',
      color: '#A8DADC',
      desc: 'เครื่องมือออกแบบเหมือนการวาดภาพบนแผ่นกระดาษไม้ไผ่ — จากความฝันสู่ Prototype',
      tag: 'Design',
    },
  ];

  let lanternsEl;
  let heroVisible = false;

  onMount(() => {
    setTimeout(() => (heroVisible = true), 100);
  });
</script>

<svelte:head>
  <title>WebMatsuba — ค่ายเว็บไซต์สไตล์เทศกาลญี่ปุ่น</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="" />
  <link
    href="https://fonts.googleapis.com/css2?family=Noto+Serif+JP:wght@400;700;900&family=Noto+Sans+Thai:wght@300;400;600;700&family=Space+Mono:wght@400;700&display=swap"
    rel="stylesheet"
  />
</svelte:head>

<nav class="navbar">
  <div class="nav-inner">
    <div class="logo">
      <span class="logo-jp">松葉</span>
      <span class="logo-en">WebMatsuba</span>
    </div>
    <ul class="nav-links">
      <li><a href="#about">เกี่ยวกับ</a></li>
      <li><a href="#courses">หลักสูตร</a></li>
    </ul>
  </div>
</nav>

<section class="hero" class:visible={heroVisible}>
  <div class="lanterns" aria-hidden="true">
    {#each Array(12) as _, i}
      <div class="lantern" style="--i:{i}">
        <div class="lantern-body">
          <div class="lantern-glow"></div>
        </div>
        <div class="lantern-tassel"></div>
      </div>
    {/each}
  </div>

  <div class="hero-content">
    <p class="hero-sub">ようこそ · ยินดีต้อนรับสู่</p>
    <h1 class="hero-title">
      <span class="title-jp">ウェブ松葉</span>
      <span class="title-en">WebMatsuba</span>
    </h1>
    <p class="hero-desc">
      ค่ายพัฒนาเว็บไซต์สไตล์เทศกาลญี่ปุ่น<br />
      เรียนรู้ทักษะเว็บสมัยใหม่ในบรรยากาศ <em>Matsuri</em> ที่เต็มไปด้วยสีสัน
    </p>
    <div class="hero-actions">
      <a href="#courses" class="btn-primary">ดูหลักสูตร</a>
    </div>
  </div>

  <div class="hero-deco" aria-hidden="true">
    <div class="torii">
      <div class="torii-top"></div>
      <div class="torii-mid"></div>
      <div class="torii-pillars">
        <div class="pillar"></div>
        <div class="pillar"></div>
      </div>
    </div>
  </div>
</section>

<section class="about" id="about">
  <div class="about-inner">
    <div class="section-label">// เกี่ยวกับค่าย</div>
    <h2 class="section-title">
      เทศกาลแห่ง<span class="accent">การเรียนรู้</span>
    </h2>
    <p class="about-text">
      WebMatsuba คือค่ายพัฒนาเว็บไซต์ที่ออกแบบมาเพื่อผู้เริ่มต้นและนักพัฒนาที่ต้องการยกระดับทักษะ
      เราเชื่อว่าการเรียนรู้ควรสนุกเหมือนเทศกาล — เต็มไปด้วยสีสัน ความตื่นเต้น
      และความทรงจำที่ดี
    </p>
    <div class="stats">
      <div class="stat">
        <span class="stat-num">7</span>
        <span class="stat-label">หลักสูตร</span>
      </div>
      <div class="stat">
        <span class="stat-num">24</span>
        <span class="stat-label">ชั่วโมง</span>
      </div>
      <div class="stat">
        <span class="stat-num">∞</span>
        <span class="stat-label">ความสนุก</span>
      </div>
    </div>
  </div>
</section>

<section class="courses" id="courses">
  <div class="courses-inner">
    <div class="section-label">// หลักสูตร</div>
    <h2 class="section-title">
      ซุ้มร้าน<span class="accent">แห่งความรู้</span>
    </h2>
    <p class="section-sub">เลือกเรียนได้ตามใจ — เหมือนเดินชมซุ้มในงานเทศกาล</p>

    <div class="course-grid">
      {#each courses as course, i}
        <div
          class="course-card"
          style="--card-color:{course.color}; --delay:{i * 0.08}s"
        >
          <div class="card-top">
            <span class="card-icon">{course.icon}</span>
            <span class="card-kanji">{course.kanji}</span>
          </div>
          <div class="card-tag">{course.tag}</div>
          <h3 class="card-name">{course.name}</h3>
          <p class="card-desc">{course.desc}</p>
          <div class="card-bar"></div>
        </div>
      {/each}
    </div>
  </div>
</section>


<footer class="footer">
  <p class="footer-jp">ウェブ松葉 · WebMatsuba</p>
  <p class="footer-copy">© 2025 WebMatsuba Camp · สร้างด้วย ❤️ & SvelteKit</p>
</footer>

<style>
  :global(*) {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  :global(:root) {
    --bg: #0d0a0b;
    --bg2: #130f10;
    --red: #e63946;
    --gold: #f9c74f;
    --pink: #ffffff;
    --cream: #fdf0e0;
    --muted: #7a6a6e;
    --font-jp: 'Noto Serif JP', serif;
    --font-th: 'Noto Sans Thai', sans-serif;
    --font-mono: 'Space Mono', monospace;
  }

  :global(body) {
    background: var(--bg);
    color: var(--cream);
    font-family: var(--font-th);
    overflow-x: hidden;
  }

  /* ── NAVBAR ── */
  .navbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    z-index: 100;
    padding: 1rem 2rem;
    background: rgba(13, 10, 11, 0.85);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(249, 199, 79, 0.15);
  }
  .nav-inner {
    max-width: 1100px;
    margin: auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  .logo {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }
  .logo-jp {
    font-family: var(--font-jp);
    font-size: 1.5rem;
    color: var(--gold);
    font-weight: 900;
  }
  .logo-en {
    font-family: var(--font-mono);
    font-size: 1rem;
    color: var(--pink);
    letter-spacing: 0.05em;
  }
  .nav-links {
    list-style: none;
    display: flex;
    gap: 2rem;
    align-items: center;
  }
  .nav-links a {
    color: var(--cream);
    text-decoration: none;
    font-size: 0.9rem;
    opacity: 0.8;
    transition: opacity 0.2s;
  }
  .nav-links a:hover { opacity: 1; }
  .nav-cta {
    background: var(--red);
    color: #fff !important;
    padding: 0.4rem 1.2rem;
    border-radius: 2rem;
    opacity: 1 !important;
    font-weight: 700;
  }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    overflow: hidden;
    padding-top: 80px;
    background:
      radial-gradient(ellipse 80% 60% at 50% 80%, rgba(230, 57, 70, 0.18) 0%, transparent 70%),
      radial-gradient(ellipse 60% 40% at 80% 20%, rgba(249, 199, 79, 0.1) 0%, transparent 60%),
      var(--bg);
  }

  /* Lanterns */
  .lanterns {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 160px;
    display: flex;
    justify-content: space-around;
    padding: 0 2rem;
    pointer-events: none;
  }
  .lantern {
    display: flex;
    flex-direction: column;
    align-items: center;
    animation: sway 3s ease-in-out infinite alternate;
    animation-delay: calc(var(--i) * 0.3s);
    transform-origin: top center;
  }
  .lantern-body {
    width: 28px;
    height: 40px;
    background: linear-gradient(180deg, #e63946 0%, #c1121f 100%);
    border-radius: 50% 50% 40% 40%;
    position: relative;
    box-shadow: 0 0 20px rgba(230, 57, 70, 0.6), 0 0 40px rgba(230, 57, 70, 0.3);
    margin-top: 60px;
  }
  .lantern-glow {
    position: absolute;
    inset: 20% 25%;
    background: rgba(249, 199, 79, 0.8);
    border-radius: 50%;
    filter: blur(4px);
  }
  .lantern-tassel {
    width: 2px;
    height: 14px;
    background: var(--gold);
    margin-top: 2px;
  }
  @keyframes sway {
    from { transform: rotate(-5deg); }
    to   { transform: rotate(5deg); }
  }

  /* Torii */
  .hero-deco {
    position: absolute;
    bottom: 0;
    right: 5%;
    opacity: 0.12;
    pointer-events: none;
  }
  .torii { display: flex; flex-direction: column; align-items: center; }
  .torii-top {
    width: 220px; height: 18px;
    background: var(--red);
    border-radius: 4px 4px 0 0;
    margin-bottom: 6px;
  }
  .torii-mid {
    width: 180px; height: 10px;
    background: var(--red);
    margin-bottom: 20px;
  }
  .torii-pillars { display: flex; gap: 120px; }
  .pillar {
    width: 16px; height: 200px;
    background: var(--red);
    border-radius: 2px;
  }

  /* Sakura petals */
  .sakura-fall { position: absolute; inset: 0; pointer-events: none; overflow: hidden; }
  .petal {
    position: absolute;
    top: -2rem;
    font-size: 1rem;
    left: calc(var(--pi) * 5.8%);
    animation: fall calc(6s + var(--pi) * 0.4s) linear infinite;
    animation-delay: calc(var(--pi) * 0.35s);
    opacity: 0.6;
  }
  @keyframes fall {
    0%   { transform: translateY(-10px) rotate(0deg); opacity: 0; }
    10%  { opacity: 0.7; }
    90%  { opacity: 0.4; }
    100% { transform: translateY(105vh) rotate(360deg); opacity: 0; }
  }

  /* Hero content */
  .hero-content {
    position: relative;
    z-index: 2;
    text-align: center;
    max-width: 700px;
    padding: 2rem;
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.9s ease, transform 0.9s ease;
  }
  .hero.visible .hero-content {
    opacity: 1;
    transform: translateY(0);
  }
  .hero-sub {
    font-family: var(--font-mono);
    font-size: 0.85rem;
    color: var(--gold);
    letter-spacing: 0.2em;
    margin-bottom: 1.2rem;
  }
  .hero-title {
    display: flex;
    flex-direction: column;
    gap: 0.2rem;
    margin-bottom: 1.5rem;
  }
  .title-jp {
    font-family: var(--font-jp);
    font-size: clamp(2.5rem, 8vw, 6rem);
    font-weight: 900;
    color: var(--gold);
    text-shadow: 0 0 40px rgba(249,199,79,0.4);
    line-height: 1;
  }
  .title-en {
    font-family: var(--font-mono);
    font-size: clamp(1.2rem, 3vw, 2.2rem);
    color: var(--pink);
    letter-spacing: 0.25em;
    font-weight: 700;
  }
  .hero-desc {
    font-size: 1.05rem;
    line-height: 1.9;
    color: rgba(253, 240, 224, 0.8);
    margin-bottom: 2.5rem;
  }
  .hero-desc em { color: var(--pink); font-style: normal; font-weight: 600; }
  .hero-actions { display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap; }

  /* Buttons */
  .btn-primary {
    background: var(--red);
    color: #fff;
    padding: 0.8rem 2rem;
    border-radius: 2rem;
    text-decoration: none;
    font-weight: 700;
    font-size: 1rem;
    transition: transform 0.2s, box-shadow 0.2s;
    box-shadow: 0 4px 20px rgba(230, 57, 70, 0.5);
  }
  .btn-primary:hover {
    transform: translateY(-3px);
    box-shadow: 0 8px 30px rgba(230, 57, 70, 0.7);
  }
  .btn-primary.big { font-size: 1.2rem; padding: 1rem 2.5rem; }
  .btn-secondary {
    border: 2px solid var(--gold);
    color: var(--gold);
    padding: 0.8rem 2rem;
    border-radius: 2rem;
    text-decoration: none;
    font-weight: 600;
    transition: background 0.2s, color 0.2s;
  }
  .btn-secondary:hover { background: var(--gold); color: var(--bg); }

  /* ── ABOUT ── */
  .about {
    padding: 6rem 2rem;
    background: var(--bg2);
    position: relative;
  }
  .about::before {
    content: '祭';
    position: absolute;
    right: 4rem;
    top: 50%;
    transform: translateY(-50%);
    font-family: var(--font-jp);
    font-size: 16rem;
    color: rgba(230,57,70,0.04);
    pointer-events: none;
    line-height: 1;
  }
  .about-inner {
    max-width: 800px;
    margin: auto;
  }
  .section-label {
    font-family: var(--font-mono);
    font-size: 0.8rem;
    color: var(--red);
    letter-spacing: 0.15em;
    margin-bottom: 1rem;
  }
  .section-title {
    font-family: var(--font-jp);
    font-size: clamp(2rem, 5vw, 3.5rem);
    font-weight: 900;
    margin-bottom: 1.5rem;
    line-height: 1.2;
  }
  .accent { color: var(--gold); }
  .about-text {
    font-size: 1.05rem;
    line-height: 2;
    color: rgba(253,240,224,0.75);
    margin-bottom: 3rem;
  }
  .stats { display: flex; gap: 3rem; }
  .stat { display: flex; flex-direction: column; }
  .stat-num {
    font-family: var(--font-jp);
    font-size: 3rem;
    font-weight: 900;
    color: var(--gold);
    line-height: 1;
  }
  .stat-label { font-size: 0.85rem; color: var(--muted); margin-top: 0.3rem; }

  /* ── COURSES ── */
  .courses {
    padding: 6rem 2rem;
    background: var(--bg);
  }
  .courses-inner { max-width: 1100px; margin: auto; }
  .section-sub {
    color: var(--muted);
    margin-top: -0.5rem;
    margin-bottom: 3rem;
    font-size: 0.95rem;
  }
  .course-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 1.5rem;
  }
  .course-card {
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.07);
    border-radius: 16px;
    padding: 1.8rem;
    position: relative;
    overflow: hidden;
    transition: transform 0.3s, border-color 0.3s, box-shadow 0.3s;
    animation: fadeUp 0.6s ease both;
    animation-delay: var(--delay);
  }
  .course-card::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, var(--card-color) 0%, transparent 60%);
    opacity: 0.07;
    transition: opacity 0.3s;
  }
  .course-card:hover {
    transform: translateY(-6px);
    border-color: var(--card-color);
    box-shadow: 0 12px 40px rgba(0,0,0,0.4), 0 0 0 1px var(--card-color);
  }
  .course-card:hover::before { opacity: 0.15; }

  .card-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 0.8rem;
  }
  .card-icon { font-size: 2rem; }
  .card-kanji {
    font-family: var(--font-jp);
    font-size: 1.6rem;
    color: var(--card-color);
    opacity: 0.5;
    font-weight: 900;
  }
  .card-tag {
    font-family: var(--font-mono);
    font-size: 0.7rem;
    color: var(--card-color);
    background: rgba(255,255,255,0.05);
    border: 1px solid var(--card-color);
    padding: 0.2rem 0.7rem;
    border-radius: 2rem;
    display: inline-block;
    margin-bottom: 0.7rem;
    letter-spacing: 0.1em;
  }
  .card-name {
    font-family: var(--font-jp);
    font-size: 1.4rem;
    font-weight: 700;
    color: var(--cream);
    margin-bottom: 0.7rem;
  }
  .card-desc {
    font-size: 0.88rem;
    line-height: 1.8;
    color: rgba(253,240,224,0.6);
  }
  .card-bar {
    height: 3px;
    background: var(--card-color);
    border-radius: 2px;
    margin-top: 1.5rem;
    opacity: 0.6;
    transform: scaleX(0.3);
    transform-origin: left;
    transition: transform 0.3s;
  }
  .course-card:hover .card-bar { transform: scaleX(1); }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  /* ── REGISTER ── */
  .register {
    padding: 8rem 2rem;
    background: var(--bg2);
    text-align: center;
    position: relative;
    overflow: hidden;
  }
  .reg-bg-deco {
    position: absolute;
    inset: 0;
    display: flex;
    justify-content: space-around;
    align-items: center;
    pointer-events: none;
  }
  .reg-bg-deco span {
    font-family: var(--font-jp);
    font-size: 12rem;
    font-weight: 900;
    color: rgba(230, 57, 70, 0.04);
  }
  .reg-inner { position: relative; z-index: 2; }
  .reg-title {
    font-family: var(--font-jp);
    font-size: clamp(1.8rem, 4vw, 3rem);
    font-weight: 900;
    color: var(--gold);
    margin-bottom: 1rem;
  }
  .reg-sub {
    color: rgba(253,240,224,0.65);
    font-size: 1rem;
    margin-bottom: 2.5rem;
    line-height: 1.8;
  }

  /* ── FOOTER ── */
  .footer {
    padding: 2.5rem 2rem;
    background: #060405;
    text-align: center;
    border-top: 1px solid rgba(249,199,79,0.1);
  }
  .footer-jp {
    font-family: var(--font-jp);
    font-size: 1.2rem;
    color: var(--gold);
    margin-bottom: 0.5rem;
  }
  .footer-copy {
    font-size: 0.8rem;
    color: var(--muted);
  }

  /* Responsive */
  @media (max-width: 600px) {
    .nav-links { gap: 1rem; }
    .stats { gap: 1.5rem; }
    .reg-bg-deco span { font-size: 6rem; }
    .lanterns { display: none; }
  }
</style>