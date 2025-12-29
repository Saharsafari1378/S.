<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>فروشگاه پوشاک اوریون</title>
  <link rel="stylesheet" href="styles.css" />
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
</head>
<body>
  <!-- Header -->
  <header class="site-header">
    <div class="container header-inner">
      <div class="logo">Oryon</div>
      <nav class="nav">
        <a href="#shop">فروشگاه</a>
        <a href="#new">جدیدترین‌ها</a>
        <a href="#sale">تخفیف‌ها</a>
        <a href="#contact">تماس</a>
      </nav>
      <div class="actions">
        <button class="icon-btn" id="searchBtn">🔍</button>
        <button class="icon-btn" id="cartBtn">🛒<span id="cartCount">0</span></button>
      </div>
      <button class="hamburger" id="menuToggle">☰</button>
    </div>
  </header>

  <!-- Hero -->
  <section class="hero">
    <div class="container hero-inner">
      <div class="hero-text">
        <h1>کشف ترندهای جدید پوشاک</h1>
        <p>استایل مینیمال، کیفیت عالی، ارسال سریع. همین حالا سبک خودت را بساز.</p>
        <a href="#shop" class="btn primary">مشاهده محصولات</a>
      </div>
      <div class="hero-media">
        <div class="hero-card">
          <div class="badge">۲۰٪ تخفیف</div>
          <div class="hero-placeholder">تصویر محصول شاخص</div>
        </div>
      </div>
    </div>
  </section>

  <!-- Featured Products -->
  <section id="shop" class="section">
    <div class="container">
      <div class="section-head">
        <h2>منتخب‌ها</h2>
        <div class="filters">
          <button class="chip active" data-filter="all">همه</button>
          <button class="chip" data-filter="tops">بالاپوش</button>
          <button class="chip" data-filter="shoes">کفش</button>
          <button class="chip" data-filter="bags">کیف</button>
        </div>
      </div>
      <div class="grid" id="productGrid">
        <!-- محصولات توسط script.js بارگذاری می‌شوند -->
      </div>
    </div>
  </section>

  <!-- Promo Banner -->
  <section id="sale" class="promo">
    <div class="container promo-inner">
      <div>
        <h3>۳۰٪ تخفیف کفش‌ها</h3>
        <p>فقط تا پایان هفته. فرصت را از دست نده!</p>
      </div>
      <a href="#shop" class="btn outline">مشاهده کفش‌ها</a>
    </div>
  </section>

  <!-- Testimonials -->
  <section class="section testimonials">
    <div class="container">
      <h2>نظرات مشتریان</h2>
      <div class="testimonial-card">
        <p class="quote">«کیفیت عالی و ارسال
