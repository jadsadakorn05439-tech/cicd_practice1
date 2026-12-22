
<script setup>
import PlaceCard from './components/PlaceCard.vue'

const places = [
  {
    name: 'วัดภูมินทร์',
    category: 'วัฒนธรรมและประวัติศาสตร์',
    description: 'ชมความงดงามของวัดเก่าแก่แห่งเมืองน่าน และภาพจิตรกรรมฝาผนังชื่อดัง ปู่ม่าน ย่าม่าน หรือภาพกระซิบรัก',
    image: 'https://images.unsplash.com/photo-1606293926075-69a00dbfde81?w=900',
    number: '01',
    location: 'อำเภอเมืองน่าน'
  },
  {
    name: 'ดอยเสมอดาว',
    category: 'ธรรมชาติและภูเขา',
    description: 'สัมผัสธรรมชาติบนยอดเขา ชมทะเลหมอกในยามเช้า และท้องฟ้าที่เต็มไปด้วยดวงดาวในยามค่ำคืน',
    image: 'https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=900',
    number: '02',
    location: 'อำเภอนาน้อย'
  },
  {
    name: 'บ่อเกลือ',
    category: 'วิถีชีวิตชุมชน',
    description: 'เรียนรู้วิถีชีวิตชุมชนบ่อเกลือโบราณ ชมภูมิปัญญาการผลิตเกลือสินเธาว์จากน้ำเกลือใต้ดิน',
    image: 'https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=900',
    number: '03',
    location: 'อำเภอบ่อเกลือ'
  }
]
</script>

<template>
  <div class="website">

    <!-- Navbar -->
    <nav class="navbar">
      <a href="#" class="logo">NAN<span>.</span></a>

      <div class="nav-links">
        <a href="#home">หน้าแรก</a>
        <a href="#places">สถานที่ท่องเที่ยว</a>
        <a href="#about">เกี่ยวกับน่าน</a>
      </div>

      <a href="#places" class="nav-btn">Explore Nan ↗</a>
    </nav>

    <!-- Hero -->
    <section class="hero" id="home">
      <div class="hero-overlay"></div>

      <div class="hero-content">
        <span class="eyebrow">WELCOME TO NORTHERN THAILAND</span>

        <h1>
          สัมผัสเสน่ห์เมืองน่าน<br />
          <span>เมืองแห่งขุนเขา</span>
        </h1>

        <p>
          ออกเดินทางไปค้นพบความงดงามของธรรมชาติ
          วัฒนธรรม และวิถีชีวิตที่เรียบง่าย
          ณ จังหวัดน่าน
        </p>

        <a href="#places" class="hero-btn">
          ค้นพบสถานที่ท่องเที่ยว
          <span>→</span>
        </a>
      </div>

      <div class="hero-bottom">
        <span>18° 46' N / 100° 46' E</span>
        <span>THE BEAUTY OF NAN, THAILAND</span>
      </div>
    </section>

    <!-- Intro -->
    <section class="intro" id="about">
      <div class="intro-label">01 / ABOUT NAN</div>

      <div class="intro-content">
        <h2>เมืองเล็ก ๆ ที่เต็มไปด้วย<br />ความทรงจำอันยิ่งใหญ่</h2>

        <p>
          จังหวัดน่าน ตั้งอยู่ทางภาคเหนือของประเทศไทย
          เป็นเมืองที่มีเอกลักษณ์ทั้งด้านศิลปวัฒนธรรม
          ธรรมชาติ และวิถีชีวิตของผู้คน
          เต็มไปด้วยสถานที่สวยงามที่รอให้ทุกคนมาสัมผัส
        </p>
      </div>
    </section>

    <!-- Places -->
    <section class="places" id="places">
      <div class="section-heading">
        <div>
          <span class="eyebrow dark">02 / DESTINATIONS</span>
          <h2>สถานที่ท่องเที่ยวแนะนำ</h2>
          <p>3 จุดหมายที่ไม่ควรพลาดเมื่อมาเยือนเมืองน่าน</p>
        </div>

        <span class="place-count">03 PLACES</span>
      </div>

      <div class="place-grid">
        <div
          class="place-card"
          v-for="place in places"
          :key="place.number"
        >
          <div class="image-wrap">
            <img :src="place.image" :alt="place.name" />

            <span class="place-number">{{ place.number }}</span>
          </div>

          <div class="place-info">
            <span class="category">{{ place.category }}</span>

            <h3>{{ place.name }}</h3>

            <p>{{ place.description }}</p>

            <div class="place-footer">
              <span>📍 {{ place.location }}</span>
              <span class="arrow">↗</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Quote -->
    <section class="quote">
      <div class="quote-overlay"></div>
      <div class="quote-content">
        <span>THE CHARM OF NAN</span>
        <h2>บางครั้งความสุข<br />ก็อยู่ในสถานที่ที่เรียบง่าย</h2>
        <p>Discover • Experience • Remember</p>
      </div>
    </section>

    <!-- Footer -->
    <footer>
      <div>
        <h2>NAN<span>.</span></h2>
        <p>Discover the beauty of Nan, Thailand.</p>
      </div>

      <div class="footer-right">
        <p>จัดทำโดย</p>
        <strong>เจษฎากรณ์ อายุยืน</strong>
        <p>เว็บไซต์แนะนำสถานที่ท่องเที่ยวจังหวัดน่าน</p>
      </div>
    </footer>

  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;600;700&family=Prompt:wght@300;400;500;600;700&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: 'Prompt', sans-serif;
  background: #f8f7f2;
  color: #25352c;
}

a {
  text-decoration: none;
  color: inherit;
}

.navbar {
  height: 75px;
  padding: 0 8%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #fff;
}

.logo {
  font-size: 30px;
  font-weight: 700;
  letter-spacing: 2px;
}

.logo span,
footer h2 span {
  color: #a5a66a;
}

.nav-links {
  display: flex;
  gap: 35px;
  font-size: 14px;
  color: #626c63;
}

.nav-links a:hover {
  color: #a5a66a;
}

.nav-btn {
  padding: 11px 22px;
  background: #293d32;
  color: white;
  border-radius: 30px;
  font-size: 13px;
}

.hero {
  min-height: 610px;
  height: 78vh;
  position: relative;
  display: flex;
  align-items: center;
  background-image: url('https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=2000');
  background-size: cover;
  background-position: center;
  color: white;
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    90deg,
    rgba(15, 31, 24, .85),
    rgba(15, 31, 24, .35),
    rgba(15, 31, 24, .05)
  );
}

.hero-content {
  position: relative;
  z-index: 1;
  margin-left: 11%;
  max-width: 650px;
}

.eyebrow {
  color: #d3d7aa;
  letter-spacing: 3px;
  font-size: 12px;
}

.hero h1 {
  font-size: clamp(40px, 6vw, 72px);
  line-height: 1.35;
  margin: 22px 0;
  font-weight: 600;
}

.hero h1 span {
  color: #d6d6a1;
}

.hero-content p {
  font-size: 16px;
  line-height: 2;
  color: #e0e6df;
  max-width: 480px;
}

.hero-btn {
  display: inline-flex;
  gap: 25px;
  align-items: center;
  background: #d0d0a0;
  color: #26392e;
  padding: 15px 25px;
  border-radius: 40px;
  margin-top: 35px;
  font-size: 14px;
  transition: .3s;
}

.hero-btn:hover {
  background: white;
  transform: translateY(-3px);
}

.hero-bottom {
  position: absolute;
  bottom: 25px;
  left: 8%;
  right: 8%;
  display: flex;
  justify-content: space-between;
  font-size: 11px;
  letter-spacing: 2px;
  color: #eee;
}

.intro {
  padding: 110px 11%;
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 50px;
}

.intro-label {
  color: #9b9d6c;
  font-size: 12px;
  letter-spacing: 2px;
}

.intro-content h2 {
  font-size: 38px;
  line-height: 1.5;
  margin-bottom: 20px;
}

.intro-content p {
  color: #777e75;
  line-height: 2;
  max-width: 650px;
}

.places {
  background: #eeeee5;
  padding: 90px 8%;
}

.section-heading {
  display: flex;
  align-items: end;
  justify-content: space-between;
  margin-bottom: 45px;
}

.dark {
  color: #999b69;
}

.section-heading h2 {
  font-size: 36px;
  margin-top: 12px;
}

.section-heading p {
  color: #81877e;
  margin-top: 8px;
}

.place-count {
  font-size: 12px;
  letter-spacing: 2px;
  color: #999b69;
}

.place-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 25px;
}

.place-card {
  background: white;
  border-radius: 10px;
  overflow: hidden;
  transition: .35s;
}

.place-card:hover {
  transform: translateY(-9px);
  box-shadow: 0 20px 40px rgba(0,0,0,.09);
}

.image-wrap {
  height: 270px;
  position: relative;
  overflow: hidden;
}

.image-wrap img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: .5s;
}

.place-card:hover img {
  transform: scale(1.08);
}

.place-number {
  position: absolute;
  top: 18px;
  left: 18px;
  background: white;
  padding: 7px 13px;
  border-radius: 30px;
  font-size: 12px;
}

.place-info {
  padding: 25px;
}

.category {
  color: #a0a16c;
  font-size: 12px;
}

.place-info h3 {
  font-size: 25px;
  margin: 10px 0;
}

.place-info p {
  color: #81877e;
  font-size: 13px;
  line-height: 1.9;
  min-height: 75px;
}

.place-footer {
  border-top: 1px solid #eee;
  padding-top: 18px;
  margin-top: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: #8a9187;
  font-size: 12px;
}

.arrow {
  font-size: 22px;
  color: #9b9d6c;
}

.quote {
  min-height: 400px;
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  color: white;
  background: url('https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1800') center/cover;
}

.quote-overlay {
  position: absolute;
  inset: 0;
  background: rgba(22, 39, 29, .65);
}

.quote-content {
  position: relative;
  padding: 40px;
}

.quote-content span {
  color: #d6d6a1;
  letter-spacing: 4px;
  font-size: 12px;
}

.quote-content h2 {
  font-size: 40px;
  line-height: 1.6;
  margin: 20px 0;
}

.quote-content p {
  letter-spacing: 3px;
  color: #ddd;
  font-size: 12px;
}

footer {
  padding: 55px 9%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #20362b;
  color: white;
}

footer h2 {
  font-size: 35px;
  letter-spacing: 3px;
}

footer p {
  color: #b5c0b5;
  font-size: 12px;
  margin-top: 8px;
}

.footer-right {
  text-align: right;
  line-height: 1.8;
}

/* Responsive */
@media (max-width: 850px) {
  .navbar {
    padding: 0 5%;
  }

  .nav-links {
    gap: 12px;
    font-size: 12px;
  }

  .nav-btn {
    display: none;
  }

  .intro {
    padding: 70px 7%;
    grid-template-columns: 1fr;
    gap: 20px;
  }

  .place-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .hero-content {
    margin-left: 7%;
    margin-right: 7%;
  }
}

@media (max-width: 550px) {
  .navbar {
    height: auto;
    padding: 18px 5%;
    flex-wrap: wrap;
    gap: 12px;
  }

  .nav-links {
    width: 100%;
    justify-content: space-between;
    font-size: 11px;
  }

  .hero {
    height: 650px;
    min-height: 0;
  }

  .hero h1 {
    font-size: 42px;
  }

  .hero-content p {
    font-size: 13px;
  }

  .hero-bottom {
    font-size: 8px;
  }

  .places {
    padding: 65px 6%;
  }

  .section-heading {
    display: block;
  }

  .section-heading h2 {
    font-size: 28px;
  }

  .place-count {
    display: block;
    margin-top: 15px;
  }

  .place-grid {
    grid-template-columns: 1fr;
  }

  .image-wrap {
    height: 250px;
  }

  .quote-content h2 {
    font-size: 28px;
  }

  footer {
    flex-direction: column;
    align-items: flex-start;
    gap: 30px;
  }

  .footer-right {
    text-align: left;
  }
}
</style>
