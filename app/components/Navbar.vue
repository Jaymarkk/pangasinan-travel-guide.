<template>
  <header class="navbar">
    <div class="nav-container">

      <!-- Logo -->
      <NuxtLink to="/" class="logo">
        Discover Pangasinan
      </NuxtLink>

      <!-- Navigation -->
      <nav aria-label="Main navigation">
        <NuxtLink to="/">
          Home
        </NuxtLink>

        <NuxtLink to="/#destinations">
          Destinations
        </NuxtLink>

        <NuxtLink to="/#culture">
          Culture
        </NuxtLink>

        <NuxtLink to="/#about">
          About
        </NuxtLink>

        <NuxtLink to="/contact">
          Contact
        </NuxtLink>
      </nav>

    </div>
  </header>
</template>

<style scoped>
.navbar {
  position: sticky;
  top: 0;
  z-index: 1000;
  width: 100%;
  background: rgba(255, 255, 255, 0.95);
  border-bottom: 1px solid #dce7e3;
  backdrop-filter: blur(8px);
}

.nav-container {
  width: min(1120px, calc(100% - 32px));
  min-height: 70px;
  margin: auto;
  display: flex;
  align-items: center;
  justify-content: space-between;

  gap: 20px;
}

/* Logo */
.logo {
  color: #087f5b;
  font-size: 1.1rem;
  font-weight: 800;
  text-decoration: none;

  white-space: nowrap;
}

/* Navigation */
nav {
  display: flex;
  align-items: center;

  gap: 24px;
}

nav a {
  color: #111111;

  font-size: 0.95rem;
  font-weight: 600;
  text-decoration: none;
  transition:
    color 0.2s ease,
    transform 0.2s ease;
}

/* Hover */
nav a:hover {
  color: #087f5b;
  transform: translateY(-1px);
}

/* Keyboard accessibility */
nav a:focus-visible {
  outline: 3px solid #f4b942;
  outline-offset: 4px;
  border-radius: 4px;
}

/* Mobile */
@media (max-width: 699px) {
  .nav-container {
    min-height: 60px;
    flex-direction: column;
    justify-content: center;
    padding: 12px 0;
  }
  .logo {
    font-size: 0.95rem;
  }

  nav {
    gap: 14px;
    flex-wrap: wrap;
    justify-content: center;
  }

  nav a {
    font-size: 0.78rem;
  }
}
</style>