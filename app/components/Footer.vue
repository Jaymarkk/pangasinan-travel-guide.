<template>
  <footer class="footer">

    <div class="container footer-content">

      <div>
        <strong>
          Discover Pangasinan
        </strong>

        <p>
          Explore. Experience. Preserve.
        </p>
      </div>

      <p>
        © 2026 Pangasinan Provincial Tourism Office
      </p>

    </div>

  </footer>
</template>

<style scoped>
.footer {
  padding: 35px 0;
  background: #10251f;
  color: white;
}

.container {
  width: min(1120px, calc(100% - 32px));
  margin: auto;
}

.footer-content {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.footer p {
  margin: 4px 0 0;
  color: #b9c9c4;
}

@media (min-width: 700px) {
  .footer-content {
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
  }
}
</style>