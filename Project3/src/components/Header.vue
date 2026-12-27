<template>
  <header class="hero" id="home">
    <nav class="hero-nav" aria-label="Wedding navigation">
      <ul class="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#our-story">Our Story</a></li>
        <li><a href="#venue">Venue</a></li>
        <li><a href="#itinerary">Itinerary</a></li>
        <li><a href="#registry">Registry</a></li>
        <li><a href="#rsvp">RSVP</a></li>
      </ul>

      <div class="hero-copy" >
        <h1>Alicia &amp; Andres</h1>
        <p>July 15, 2022 <span>—</span> Boise, Idaho</p>
      </div>
    </nav>
  </header>
</template>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  background-image: url('/images/couple%20image.jpg');
  background-size: cover;
  background-position: center;
}

.hero-nav {
  position: relative;
  min-height: 100vh;
}

.nav-links {
  position: absolute;
  top: 34%;
  left: 28px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin: 0;
  padding: 0;
  list-style: none;
  text-align: left;
}

.nav-links a {
  color: #594b40;
  font-family: "Montaga", serif;
  font-size: 14px;
  text-decoration: none;
}

.hero-copy {
  position: absolute;
  right: 16px;
  bottom: 26px;
  left: 16px;
  color: white;
  text-align: center;
  text-shadow: 0 1px 5px rgb(0 0 0 / 35%);
}

.hero-copy h1 {
  margin: 0 0 8px;
  color: white;
  font-family: "Montaga", serif;
  font-size: clamp(40px, 7vw, 56px);
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.1;
}

.hero-copy p {
  margin: 0;
  font-family: "Montaga", serif;
  font-size: 14px;
}

.hero-copy p span {
  margin: 0 8px;
}

@media (max-width: 500px) {
  .hero {
    background-position: center;
  }

  .nav-links {
    left: 18px;
    top: 25%;
    gap: 10px;
  }

  .nav-links a {
    font-size: 12px;
  }

  .hero-copy {
    left: 12px;
    right: 12px;
    bottom: 20px;
  }

  .hero-copy h1 {
    font-size: 32px;
  }

  .hero-copy p {
    font-size: 12px;
  }

  .hero-copy p span {
    margin: 0 4px;
  }
}
@media (max-width: 768px) {
  .nav-links {
    left: 20px;
    top: 30%;
    gap: 10px;
  }

  .nav-links a {
    font-size: 13px;
  }

  .hero-copy h1 {
    font-size: 42px;
  }

  .hero-copy {
    bottom: 24px;
  }
}
</style>