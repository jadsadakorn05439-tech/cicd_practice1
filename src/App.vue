
<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)

const places = [
  {
    no: '01',
    name: 'วัดภูมินทร์',
    eng: 'WAT PHUMIN',
    location: 'อำเภอเมืองน่าน',
    type: 'CULTURE',
    desc: 'สัมผัสเสน่ห์แห่งศิลปะล้านนา ชมภาพจิตรกรรมฝาผนังอันเป็นเอกลักษณ์ของเมืองน่าน',
    image: 'https://images.unsplash.com/photo-1548013146-72479768bada?w=1000'
  },
  {
    no: '02',
    name: 'ดอยเสมอดาว',
    eng: 'DOI SAMER DAO',
    location: 'อำเภอนาน้อย',
    type: 'NATURE',
    desc: 'เปิดประสบการณ์ท่ามกลางทะเลหมอก ภูเขาสลับซับซ้อน และท้องฟ้าที่เต็มไปด้วยดวงดาว',
    image: 'https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=1000'
  },
  {
    no: '03',
    name: 'บ่อเกลือ',
    eng: 'BO KLUEA',
    location: 'อำเภอบ่อเกลือ',
    type: 'LIFESTYLE',
    desc: 'เรียนรู้ภูมิปัญญาการทำเกลือโบราณ และสัมผัสวิถีชีวิตอันสงบสุขของชุมชนกลางหุบเขา',
    image: 'https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=1000'
  }
]
</script>

<template>
  <div class="page">

    <!-- NAVBAR -->
    <header class="navbar">
      <a href="#home" class="brand">
        NAN<span>°</span>
        <small>THAILAND</small>
      </a>

      <nav :class="{ active: menuOpen }">
        <a href="#home" @click="menuOpen = false">HOME</a>
        <a href="#about" @click="menuOpen = false">ABOUT</a>
        <a href="#destination" @click="menuOpen = false">DESTINATIONS</a>
        <a href="#contact" @click="menuOpen = false">CONTACT</a>
      </nav>

      <a href="#destination" class="nav-cta">EXPLORE NAN ↗</a>

      <button class="menu-btn" @click="menuOpen = !menuOpen">
        {{ menuOpen ? 'CLOSE' : 'MENU' }}
      </button>
    </header>

    <!-- HERO -->
    <section class="hero" id="home">
      <div class="hero-image"></div>
      <div class="hero-shade"></div>

      <div class="hero-text">
        <div class="hero-tag">
          <span></span> THE BEAUTY OF NORTHERN THAILAND
        </div>

        <h1>
          Discover<br />
          The Soul Of<br />
          <i>Nan.</i>
        </h1>

        <p>
          ค้นพบความงดงามของเมืองน่าน
          เมืองเล็ก ๆ ที่ซ่อนเสน่ห์ไว้ท่ามกลางขุนเขา
          ธรรมชาติ และวัฒนธรรมล้านนา
        </p>

        <a href="#destination" class="discover">
          DISCOVER DESTINATIONS
          <span>↗</span>
        </a>
      </div>

      <div class="hero-side">18°46'N — 100°46'E</div>

      <div class="hero-bottom">
        <span>EXPLORE THE UNSEEN BEAUTY</span>
        <span>01 — 03 / NAN JOURNEY</span>
      </div>
    </section>

    <!-- INTRO -->
    <section class="intro" id="about">
      <div class="intro-top">
        <span class="section-no">01 / THE STORY</span>
        <span class="small-line"></span>
      </div>

      <div class="intro-layout">
        <h2>
          A PLACE TO<br />
          <span>FEEL ALIVE.</span>
        </h2>

        <div class="intro-description">
          <span class="gold-label">THE CHARM OF NAN</span>

          <p>
            จังหวัดน่าน ดินแดนแห่งขุนเขาทางภาคเหนือของประเทศไทย
            ที่เต็มไปด้วยเรื่องราวทางประวัติศาสตร์
            สถาปัตยกรรมอันงดงาม และธรรมชาติที่ยังคงความสมบูรณ์
          </p>

          <p>
            ที่นี่ไม่ใช่เพียงจุดหมายปลายทางของการเดินทาง
            แต่เป็นสถานที่ที่ทำให้เราได้หยุดพัก
            และค้นพบความสุขจากสิ่งเรียบง่าย
          </p>
        </div>
      </div>

      <div class="stats">
        <div>
          <strong>01</strong>
          <span>เมืองแห่งวัฒนธรรม</span>
        </div>
        <div>
          <strong>02</strong>
          <span>ธรรมชาติอันงดงาม</span>
        </div>
        <div>
          <strong>03</strong>
          <span>วิถีชีวิตเรียบง่าย</span>
        </div>
      </div>
    </section>

    <!-- DESTINATIONS -->
    <section class="destination" id="destination">
      <div class="destination-head">
        <div>
          <span class="section-no">02 / PLACES TO VISIT</span>
          <h2>Explore <i>Nan.</i></h2>
          <p>สามจุดหมายที่สะท้อนเสน่ห์ของจังหวัดน่าน</p>
        </div>

        <span class="total">SELECTED DESTINATIONS — 03</span>
      </div>

      <div class="places">
        <article
          class="place"
          v-for="place in places"
          :key="place.no"
        >
          <div class="place-image">
            <img :src="place.image" :alt="place.name" />
            <span class="place-no">{{ place.no }}</span>
            <span class="place-type">{{ place.type }}</span>
          </div>

          <div class="place-content">
            <div class="place-location">
              <span>LOCATION</span>
              {{ place.location }}
            </div>

            <h3>{{ place.name }}</h3>
            <span class="english-name">{{ place.eng }}</span>

            <p>{{ place.desc }}</p>

            <div class="place-bottom">
              <span>DISCOVER MORE</span>
              <span class="round-arrow">↗</span>
            </div>
          </div>
        </article>
      </div>
    </section>

    <!-- FULL IMAGE BANNER -->
    <section class="banner">
      <div class="banner-bg"></div>
      <div class="banner-overlay"></div>

      <div class="banner-content">
        <span>THE ART OF SLOW LIVING</span>
        <h2>Find Your<br /><i>Peace.</i></h2>
        <p>Sometimes, the best journey is the one that slows you down.</p>
      </div>

      <span class="banner-caption">NAN, THAILAND — 2026</span>
    </section>

    <!-- QUOTE -->
    <section class="quote">
      <span class="section-no">03 / A THOUGHT TO REMEMBER</span>
      <h2>
        "ความสุขอาจไม่ได้อยู่ที่<br />
        การเดินทางไปให้ไกลที่สุด"
      </h2>
      <p>แต่อยู่ที่การได้สัมผัสช่วงเวลาที่ดีที่สุดระหว่างทาง</p>
      <span class="quote-line"></span>
      <strong>NAN JOURNEY</strong>
    </section>

    <!-- FOOTER -->
    <footer id="contact">
      <div class="footer-top">
        <div>
          <h2>NAN<span>°</span></h2>
          <p>THE BEAUTY OF NORTHERN THAILAND.</p>
        </div>

        <div class="footer-menu">
          <a href="#home">HOME</a>
          <a href="#about">ABOUT NAN</a>
          <a href="#destination">DESTINATIONS</a>
        </div>
      </div>

      <div class="footer-bottom">
        <span>© 2026 NAN TRAVEL JOURNAL</span>
        <span>DESIGNED BY JETSADAKON</span>
      </div>

      <div class="credit">
        จัดทำโดย เจษฎากรณ์ อายุยืน
      </div>
    </footer>

  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500;600;700&family=Kanit:wght@300;400;500;600&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500;1,600&display=swap');

:root {
  --green: #263b30;
  --dark: #17261f;
  --cream: #f5f2e9;
  --gold: #b3a477;
  --muted: #85877c;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  background: var(--cream);
  font-family: 'Kanit', sans-serif;
  color: var(--green);
}

a {
  text-decoration: none;
  color: inherit;
}

button {
  font: inherit;
}

.navbar {
  height: 90px;
  background: var(--cream);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 9%;
  position: relative;
  z-index: 5;
}

.brand {
  font-family: 'Playfair Display', serif;
  font-size: 31px;
  font-weight: 700;
  letter-spacing: 2px;
}

.brand span {
  color: var(--gold);
}

.brand small {
  display: block;
  font: 9px 'DM Sans', sans-serif;
  letter-spacing: 4px;
  text-align: center;
}

.navbar nav {
  display: flex;
  gap: 38px;
}

.navbar nav a,
.nav-cta {
  font: 10px 'DM Sans', sans-serif;
  letter-spacing: 1.5px;
  transition: .3s;
}

.navbar nav a:hover {
  color: var(--gold);
}

.nav-cta {
  border-bottom: 1px solid var(--green);
  padding-bottom: 8px;
}

.menu-btn {
  display: none;
  border: 0;
  background: transparent;
  color: var(--green);
}

/* HERO */

.hero {
  min-height: 720px;
  height: calc(100vh - 90px);
  max-height: 900px;
  position: relative;
  overflow: hidden;
  background: var(--dark);
  color: white;
}

.hero-image {
  position: absolute;
  inset: 0;
  background: url('https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=2000') center/cover;
  animation: zoom 15s ease-in-out infinite alternate;
}

@keyframes zoom {
  from { transform: scale(1); }
  to { transform: scale(1.09); }
}

.hero-shade {
  position: absolute;
  inset: 0;
  background: linear-gradient(90deg, rgba(12,25,19,.86), rgba(12,25,19,.45) 55%, rgba(12,25,19,.08)),
              linear-gradient(0deg, rgba(12,25,19,.55), transparent 35%);
}

.hero-text {
  position: absolute;
  top: 50%;
  left: 12%;
  transform: translateY(-48%);
  z-index: 2;
}

.hero-tag {
  font: 10px 'DM Sans', sans-serif;
  letter-spacing: 3px;
  color: #e0d8ba;
  display: flex;
  align-items: center;
  gap: 12px;
}

.hero-tag span {
  height: 1px;
  width: 35px;
  background: var(--gold);
}

.hero h1 {
  font: 600 clamp(65px, 9vw, 115px)/1.05 'Playfair Display', serif;
  margin: 35px 0 20px;
  letter-spacing: -3px;
}

.hero h1 i {
  color: #d4c59b;
}

.hero-text p {
  font-size: 14px;
  line-height: 2.2;
  color: #e0e0d9;
  max-width: 420px;
}

.discover {
  display: inline-flex;
  align-items: center;
  gap: 35px;
  margin-top: 35px;
  padding: 17px 22px;
  border: 1px solid rgba(255,255,255,.6);
  font: 10px 'DM Sans', sans-serif;
  letter-spacing: 2px;
  transition: .3s;
}

.discover:hover {
  background: var(--cream);
  color: var(--green);
}

.discover span {
  font-size: 18px;
}

.hero-side {
  position: absolute;
  right: 5%;
  top: 50%;
  writing-mode: vertical-rl;
  font: 10px 'DM Sans', sans-serif;
  letter-spacing: 3px;
  color: #ddd;
}

.hero-bottom {
  position: absolute;
  bottom: 30px;
  left: 9%;
  right: 9%;
  display: flex;
  justify-content: space-between;
  font: 9px 'DM Sans', sans-serif;
  letter-spacing: 2px;
  color: #ddd;
}

/* INTRO */

.intro {
  padding: 130px 12% 100px;
}

.intro-top {
  display: flex;
  align-items: center;
  gap: 25px;
}

.section-no {
  font: 10px 'DM Sans', sans-serif;
  letter-spacing: 3px;
  color: var(--gold);
}

.small-line {
  height: 1px;
  width: 80px;
  background: var(--gold);
}

.intro-layout {
  display: grid;
  grid-template-columns: 1.3fr 1fr;
  gap: 90px;
  margin-top: 60px;
}

.intro-layout h2 {
  font: 600 clamp(42px, 5vw, 65px)/1.3 'Playfair Display', serif;
}

.intro-layout h2 span {
  color: var(--gold);
  font-style: italic;
}

.intro-description {
  padding-top: 10px;
}

.gold-label {
  font: 10px 'DM Sans', sans-serif;
  letter-spacing: 3px;
  color: var(--gold);
}

.intro-description p {
  margin-top: 25px;
  font-size: 14px;
  line-height: 2.3;
  color: var(--muted);
}

.stats {
  margin-top: 85px;
  padding-top: 30px;
  border-top: 1px solid #dedacc;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}

.stats div {
  display: flex;
  align-items: center;
  gap: 18px;
}

.stats strong {
  font: 40px 'Playfair Display', serif;
  color: var(--gold);
}

.stats span {
  font-size: 12px;
  color: var(--muted);
}

/* DESTINATION */

.destination {
  padding: 100px 9%;
  background: #eae8dd;
}

.destination-head {
  display: flex;
  justify-content: space-between;
  align-items: end;
  margin-bottom: 55px;
}

.destination-head h2 {
  font: 600 65px 'Playfair Display', serif;
  margin-top: 20px;
}

.destination-head h2 i {
  color: var(--gold);
}

.destination-head p {
  font-size: 13px;
  color: var(--muted);
}

.total {
  font: 9px 'DM Sans', sans-serif;
  letter-spacing: 2px;
  color: var(--gold);
}

.places {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 25px;
}

.place {
  background: var(--cream);
  transition: .4s;
}

.place:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(36,48,37,.1);
}

.place-image {
  height: 340px;
  position: relative;
  overflow: hidden;
}

.place-image img {
  height: 100%;
  width: 100%;
  object-fit: cover;
  transition: .7s;
}

.place:hover img {
  transform: scale(1.08);
}

.place-no {
  position: absolute;
  top: 20px;
  left: 20px;
  color: white;
  font: 22px 'Playfair Display', serif;
}

.place-type {
  position: absolute;
  right: 15px;
  bottom: 15px;
  background: var(--cream);
  padding: 8px 12px;
  font: 9px 'DM Sans', sans-serif;
  letter-spacing: 2px;
}

.place-content {
  padding: 30px 25px;
}

.place-location {
  font-size: 11px;
  color: var(--muted);
}

.place-location span {
  display: block;
  font: 9px 'DM Sans', sans-serif;
  color: var(--gold);
  letter-spacing: 2px;
  margin-bottom: 8px;
}

.place-content h3 {
  font-size: 27px;
  font-weight: 500;
  margin-top: 22px;
}

.english-name {
  font: 10px 'DM Sans', sans-serif;
  letter-spacing: 2px;
  color: var(--gold);
}

.place-content p {
  font-size: 12px;
  line-height: 2.1;
  color: var(--muted);
  margin-top: 22px;
  min-height: 78px;
}

.place-bottom {
  border-top: 1px solid #dedacc;
  padding-top: 20px;
  margin-top: 25px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font: 9px 'DM Sans', sans-serif;
  letter-spacing: 2px;
}

.round-arrow {
  width: 36px;
  height: 36px;
  display: grid;
  place-items: center;
  border: 1px solid var(--gold);
  border-radius: 50%;
  font-size: 18px;
  color: var(--gold);
  transition: .3s;
}

.place:hover .round-arrow {
  background: var(--green);
  color: white;
  border-color: var(--green);
}

/* BANNER */

.banner {
  height: 580px;
  position: relative;
  display: flex;
  align-items: center;
  color: white;
  overflow: hidden;
}

.banner-bg {
  position: absolute;
  inset: 0;
  background: url('https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1800') center/cover;
}

.banner-overlay {
  position: absolute;
  inset: 0;
  background: rgba(20,35,26,.5);
}

.banner-content {
  position: relative;
  margin-left: 13%;
}

.banner-content span {
  font: 10px 'DM Sans', sans-serif;
  letter-spacing: 4px;
  color: #e3d5aa;
}

.banner-content h2 {
  font: 75px/1.2 'Playfair Display', serif;
  margin: 25px 0;
}

.banner-content h2 i {
  color: #d4c59b;
}

.banner-content p {
  font-size: 12px;
  color: #e0e0d9;
}

.banner-caption {
  position: absolute;
  right: 8%;
  bottom: 30px;
  font: 9px 'DM Sans', sans-serif;
  letter-spacing: 2px;
}

/* QUOTE */

.quote {
  padding: 120px 20px;
  text-align: center;
}

.quote h2 {
  font-size: clamp(26px, 4vw, 43px);
  line-height: 1.8;
  margin: 40px 0 20px;
  font-weight: 400;
}

.quote p {
  color: var(--muted);
  font-size: 13px;
}

.quote-line {
  display: block;
  width: 50px;
  height: 1px;
  background: var(--gold);
  margin: 35px auto;
}

.quote strong {
  font: 10px 'DM Sans', sans-serif;
  letter-spacing: 4px;
}

/* FOOTER */

footer {
  background: var(--dark);
  color: white;
  padding: 75px 9% 25px;
}

.footer-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 60px;
}

.footer-top h2 {
  font: 55px 'Playfair Display', serif;
  letter-spacing: 3px;
}

.footer-top h2 span {
  color: var(--gold);
}

.footer-top p {
  font: 9px 'DM Sans', sans-serif;
  letter-spacing: 2px;
  color: #9da89d;
  margin-top: 8px;
}

.footer-menu {
  display: flex;
  gap: 30px;
}

.footer-menu a {
  font: 9px 'DM Sans', sans-serif;
  letter-spacing: 2px;
  color: #c0c8be;
}

.footer-bottom {
  padding: 25px 0;
  border-top: 1px solid #39493e;
  display: flex;
  justify-content: space-between;
  font: 9px 'DM Sans', sans-serif;
  letter-spacing: 2px;
  color: #89968a;
}

.credit {
  text-align: center;
  font-size: 11px;
  color: #9da89d;
  padding-top: 20px;
}

/* RESPONSIVE */

@media (max-width: 900px) {
  .navbar {
    padding: 0 5%;
  }

  .intro {
    padding: 90px 7%;
  }

  .intro-layout {
    gap: 40px;
  }

  .destination {
    padding: 80px 5%;
  }

  .places {
    gap: 15px;
  }

  .place-image {
    height: 260px;
  }

  .place-content {
    padding: 20px;
  }
}

@media (max-width: 650px) {
  .navbar {
    height: 75px;
  }

  .navbar nav {
    display: none;
    position: absolute;
    top: 75px;
    left: 0;
    right: 0;
    background: var(--cream);
    padding: 25px;
    flex-direction: column;
    gap: 25px;
  }

  .navbar nav.active {
    display: flex;
  }

  .nav-cta {
    display: none;
  }

  .menu-btn {
    display: block;
    font-size: 11px;
    letter-spacing: 2px;
  }

  .hero {
    min-height: 680px;
    height: calc(100vh - 75px);
  }

  .hero-text {
    left: 7%;
    right: 7%;
  }

  .hero h1 {
    font-size: 65px;
  }

  .hero-side {
    display: none;
  }

  .hero-bottom {
    left: 7%;
    right: 7%;
    font-size: 7px;
  }

  .intro {
    padding: 85px 7%;
  }

  .intro-layout {
    grid-template-columns: 1fr;
    gap: 30px;
  }

  .intro-layout h2 {
    font-size: 45px;
  }

  .stats {
    gap: 20px;
  }

  .stats div {
    display: block;
  }

  .stats strong {
    display: block;
    font-size: 30px;
  }

  .stats span {
    font-size: 10px;
  }

  .destination-head {
    display: block;
  }

  .destination-head h2 {
    font-size: 48px;
  }

  .total {
    display: block;
    margin-top: 20px;
  }

  .places {
    grid-template-columns: 1fr;
    gap: 25px;
  }

  .place-image {
    height: 300px;
  }

  .place-content p {
    min-height: auto;
  }

  .banner {
    height: 450px;
  }

  .banner-content {
    margin-left: 8%;
    margin-right: 5%;
  }

  .banner-content h2 {
    font-size: 60px;
  }

  .footer-top {
    flex-direction: column;
    align-items: flex-start;
    gap: 35px;
  }

  .footer-menu {
    flex-wrap: wrap;
    gap: 20px;
  }

  .footer-bottom {
    gap: 20px;
    flex-direction: column;
  }
}
</style>
