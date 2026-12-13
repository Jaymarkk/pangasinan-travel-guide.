
<script setup>
const config = useRuntimeConfig()
const baseURL = config.app.baseURL

const heroImage = `${baseURL}images/balungao-hot-spring.png`
</script>

<template>
  <section class="hero">

    <div
      class="hero-background"
      :style="{
        backgroundImage: `
          linear-gradient(
            rgba(255, 255, 255, 0.25),
            rgba(255, 255, 255, 0.25)
          ),
          url('${heroImage}')
        `
      }"
    ></div>

    <div class="hero-content">
      <p class="eyebrow">
        DISCOVER PANGASINAN
      </p>

      <h1>
        Explore the Beauty of Pangasinan
      </h1>

      <p class="hero-description">
        Discover the culture, heritage, natural wonders,
        and unforgettable destinations of Pangasinan.
      </p>

      <a href="#destinations" class="hero-button">
        Explore Destinations
      </a>
    </div>

  </section>
</template>

<style scoped>
.hero {
  position: relative;
  min-height: 600px;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background: #f1fff6;
}

/* Background Image */
.hero-background {
  position: absolute;
  inset: 0;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  z-index: 0;
}

/* Content */
.hero-content {
  position: relative;
  z-index: 1;
  width: min(900px, calc(100% - 32px));
  padding: 50px 30px;
  text-align: center;
  background: rgba(255, 255, 255, 0.55);
  border-radius: 25px;
  border: 1px solid rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(5px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.12);
}

.eyebrow {
  margin: 0 0 12px;
  color: #087f5b;
  font-size: 0.85rem;
  font-weight: 800;
  letter-spacing: 0.15em;
}

h1 {
  margin: 0 auto 20px;
  color: #17352d;
  font-size: clamp(2.5rem, 8vw, 5rem);
  line-height: 1.05;
}

.hero-description {
  max-width: 650px;
  margin: 0 auto 30px;
  color: #5f706a;
  font-size: 1.1rem;
  line-height: 1.7;
}

.hero-button {
  display: inline-block;
  padding: 14px 26px;
  border-radius: 10px;
  background: #087f5b;
  color: white;
  font-weight: 700;
  text-decoration: none;
}

.hero-button:hover {
  background: #075b42;
}

/* Mobile */
@media (max-width: 699px) {
  .hero {
    min-height: 500px;
  }

  .hero-content {
    padding: 35px 20px;
  }

  h1 {
    font-size: 2.6rem;
  }

  .hero-description {
    font-size: 1rem;
  }
}
</style>
