<template>
  <section id="culture" class="culture-section">

    <div class="container culture-content">

      <div>

        <p class="eyebrow">
          HERITAGE & CULTURE
        </p>

        <h2>
          Experience the Spirit of Pangasinan
        </h2>

        <p>
          Pangasinan is home to diverse traditions,
          local communities, historic landmarks,
          delicious cuisine, and beautiful natural landscapes.
        </p>

        <p>
          Our tourism platform connects visitors with
          the province's heritage while promoting
          responsible and sustainable tourism.
        </p>

        <a href="#destinations" class="button">
          Start Exploring
        </a>

      </div>

      <div class="culture-card">

        <div>
          <strong>🌊</strong>
          <span>Natural Beauty</span>
        </div>

        <div>
          <strong>🏛️</strong>
          <span>Heritage</span>
        </div>

        <div>
          <strong>🍽️</strong>
          <span>Local Cuisine</span>
        </div>

        <div>
          <strong>🎭</strong>
          <span>Traditions</span>
        </div>

      </div>

    </div>

  </section>
</template>

<style scoped>
.culture-section {
  padding: 72px 0;
  background: #075b42;
  color: white;
}

.container {
  width: min(1120px, calc(100% - 32px));
  margin: auto;
}

.culture-content {
  display: grid;
  gap: 40px;
}

.eyebrow {
  color: #b9f0d9;
  font-size: 0.8rem;
  font-weight: 800;
  letter-spacing: 0.12em;
}

h2 {
  margin: 0 0 14px;
  font-size: clamp(2rem, 6vw, 3.2rem);
  line-height: 1.1;
}

.culture-section p {
  color: #d7e9e2;
}

.button {
  display: inline-block;
  margin-top: 15px;
  padding: 13px 20px;
  border-radius: 10px;
  background: white;
  color: #075b42;
  text-decoration: none;
  font-weight: 700;
}

.culture-card {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
}

.culture-card div {
  min-height: 130px;
  padding: 20px;
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 15px;
  background: rgba(255,255,255,0.08);

  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 8px;
}

.culture-card strong {
  font-size: 2rem;
}

.culture-card span {
  font-weight: 700;
}

@media (min-width: 700px) {
  .culture-content {
    grid-template-columns: 1.2fr 1fr;
    align-items: center;
  }
}
</style>