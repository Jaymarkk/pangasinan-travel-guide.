<script setup>
defineProps({
  name: String,
  location: String,
  description: String,
  image: String
})
</script>

<template>
  <article class="destination-card">

    <div class="destination-image">
      <img
        :src="image"
        :alt="`${name} in ${location}`"
        loading="lazy"
      />
    </div>

    <div class="card-content">

      <p class="location">
        {{ location }}
      </p>

      <h3>
        {{ name }}
      </h3>

      <p>
        {{ description }}
      </p>

      <a href="#about" class="learn-more">
        Learn more →
      </a>

    </div>

  </article>
</template>

<style scoped>
.destination-card {
  background: white;
  border: 1px solid #dce7e3;
  border-radius: 18px;
  overflow: hidden;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.04);
}

.destination-image {
  width: 100%;
  height: 220px;
  overflow: hidden;
}

.destination-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.card-content {
  padding: 24px;
}

.location {
  margin-bottom: 5px;
  color: #087f5b;
  font-size: 0.85rem;
  font-weight: 800;
  text-transform: uppercase;
}

h3 {
  margin: 0 0 10px;
  font-size: 1.5rem;
}

.card-content p {
  color: #5f706a;
}

.learn-more {
  display: inline-block;
  margin-top: 8px;
  color: #087f5b;
  font-weight: 700;
  text-decoration: none;
}

.learn-more:hover {
  text-decoration: underline;
}
</style>