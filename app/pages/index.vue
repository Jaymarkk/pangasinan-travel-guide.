<script setup>
useHead({
  title: 'Discover Pangasinan',
  meta: [
    {
      name: 'description',
      content:
        'Discover the culture, heritage, and natural attractions of Pangasinan.'
    }
  ]
})

const config = useRuntimeConfig()

const destinations = [
  {
    name: 'Hundred Islands',
    location: 'Alaminos City',
    description:
      'Explore the famous Hundred Islands, a spectacular collection of islands surrounded by clear waters.',
    image: `${config.app.baseURL}images/hundred-islands.png`
  },
  {
    name: 'Cape Bolinao Lighthouse',
    location: 'Bolinao',
    description:
      'Visit one of Pangasinan’s iconic landmarks and enjoy beautiful coastal views.',
    image: `${config.app.baseURL}images/bolinao-lighthouse.png`
  },
  {
    name: 'Balungao Hot Spring',
    location: 'Balungao',
    description:
      'Relax and experience the natural warm waters of Balungao surrounded by scenic landscapes.',
    image: `${config.app.baseURL}images/balungao-hot-spring.png`
  }


]
</script>

<template>
  <main>

    <!-- Hero Section -->
    <HeroSection />

    <!-- Destinations Section -->
    <section id="destinations" class="section">
      <div class="container">

        <div class="section-heading">
          <p class="eyebrow">
            EXPLORE
          </p>

          <h2>
            Iconic Destinations
          </h2>

          <p>
            Discover some of Pangasinan's most remarkable
            natural and cultural attractions.
          </p>
        </div>

        <div class="destination-grid">
          <DestinationCard
            v-for="destination in destinations"
            :key="destination.name"
            :name="destination.name"
            :location="destination.location"
            :description="destination.description"
            :image="destination.image"
          />
        </div>

      </div>
    </section>

    <!-- Culture Section -->
    <CultureSection />

    <!-- About Section -->
    <section id="about" class="section about-section">
      <div class="container about-content">

        <p class="eyebrow">
          ABOUT THE PLATFORM
        </p>

        <h2>
          Your Gateway to Pangasinan
        </h2>

        <p>
          Discover Pangasinan is a lightweight tourism platform
          created to make information about the province's
          destinations, heritage, and culture accessible to everyone.
        </p>

        <div class="features">

          <!-- Lightning Fast -->
          <div class="feature">
            <span aria-hidden="true">⚡</span>

            <div>
              <h3>
                Lightning Fast
              </h3>

              <p>
                Designed to minimize unnecessary resources
                and work well on mobile data connections.
              </p>
            </div>
          </div>

          <!-- Mobile First -->
          <div class="feature">
            <span aria-hidden="true">📱</span>

            <div>
              <h3>
                Mobile First
              </h3>

              <p>
                Responsive layouts provide a comfortable
                experience on phones, tablets, and desktops.
              </p>
            </div>
          </div>

          <!-- Accessibility -->
          <div class="feature">
            <span aria-hidden="true">♿</span>

            <div>
              <h3>
                Accessible
              </h3>

              <p>
                Uses semantic HTML, keyboard-friendly navigation,
                readable contrast, and accessible labels.
              </p>
            </div>
          </div>

          <!-- Deployment -->
          <div class="feature">
            <span aria-hidden="true">🚀</span>

            <div>
              <h3>
                Deployable
              </h3>

              <p>
                Built with Nuxt and suitable for modern
                static and JAMstack-style hosting.
              </p>
            </div>
          </div>

        </div>

      </div>
    </section>

  </main>
</template>

<style scoped>
.section {
  padding: 72px 0;
}

.container {
  width: min(1120px, calc(100% - 32px));
  margin: auto;
}

.section-heading {
  max-width: 650px;
  margin-bottom: 36px;
}

.eyebrow {
  margin: 0 0 10px;
  color: #087f5b;
  font-size: 0.8rem;
  font-weight: 800;
  letter-spacing: 0.12em;
}

h2 {
  margin: 0 0 14px;
  font-size: clamp(2rem, 6vw, 3.2rem);
  line-height: 1.1;
}

.section-heading p:last-child {
  color: #5f706a;
}

.about-content > p:not(.eyebrow) {
  color: #5f706a;
}

.destination-grid {
  display: grid;
  gap: 20px;
}

.about-section {
  background: white;
}

.about-content {
  max-width: 900px;
}

.features {
  display: grid;
  gap: 18px;
  margin-top: 35px;
}

.feature {
  display: flex;
  gap: 15px;
  padding: 20px;
  border: 1px solid #dce7e3;
  border-radius: 14px;
}

.feature > span {
  font-size: 1.7rem;
}

.feature h3 {
  margin: 0 0 5px;
}

.feature p {
  margin: 0;
  color: #5f706a;
}

@media (min-width: 700px) {
  .destination-grid {
    grid-template-columns: repeat(3, 1fr);
  }

  .features {
    grid-template-columns: 1fr 1fr;
  }
}
</style>