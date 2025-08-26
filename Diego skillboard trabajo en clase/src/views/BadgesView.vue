<template>
  <div class="badges-simple min-h-screen flex flex-col items-center justify-center py-10 px-2">
    <h1 class="badges-simple-title mb-8">Badges</h1>
    <div class="badges-simple-cards">
      <div class="badges-simple-card">
        <div class="badges-simple-icon">💎</div>
        <div>
          <h2 class="badges-simple-name">Diamante</h2>
          <p class="badges-simple-desc">Promedio ≥ 3.5</p>
          <span class="badges-simple-status">Bloqueado</span>
        </div>
      </div>
      <div class="badges-simple-card">
        <div class="badges-simple-icon">⭐</div>
        <div>
          <h2 class="badges-simple-name">Estrella</h2>
          <p class="badges-simple-desc">Promedio ≥ 4.5</p>
          <span class="badges-simple-status">Bloqueado</span>
        </div>
      </div>
      <div class="badges-simple-card">
        <div class="badges-simple-icon">❤️</div>
        <div>
          <h2 class="badges-simple-name">Corazón</h2>
          <p class="badges-simple-desc">5 habilidades nivel 5</p>
          <span class="badges-simple-status">Bloqueado</span>
        </div>
      </div>
    </div>
    <div class="badges-simple-nav">
      <router-link to="/skills" class="badges-simple-link">Skills</router-link>
      <router-link to="/" class="badges-simple-link">Inicio</router-link>
    </div>
  </div>
</template>

<style>
.badges-simple {
  background: #f5f6fa;
  font-family: 'Segoe UI', Arial, sans-serif;
}
.badges-simple-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: #22223b;
  text-align: center;
}
.badges-simple-cards {
  display: flex;
  gap: 2rem;
  margin-bottom: 2.5rem;
  flex-wrap: wrap;
  justify-content: center;
}
.badges-simple-card {
  background: #fff;
  border-radius: 1.2rem;
  box-shadow: 0 2px 12px rgba(44,62,80,0.08);
  display: flex;
  align-items: center;
  gap: 1.2rem;
  padding: 1.5rem 2rem;
  min-width: 220px;
  color: #22223b;
}
.badges-simple-icon {
  font-size: 2.2rem;
}
.badges-simple-name {
  font-size: 1.2rem;
  font-weight: 600;
  margin-bottom: 0.2rem;
}
.badges-simple-desc {
  font-size: 1rem;
  color: #4a4e69;
}
.badges-simple-status {
  display: inline-block;
  background: #e2e8f0;
  color: #a0aec0;
  font-size: 0.95rem;
  font-weight: 600;
  border-radius: 0.7rem;
  padding: 0.2rem 1rem;
  margin-top: 0.3rem;
}
.badges-simple-nav {
  display: flex;
  gap: 1.2rem;
  justify-content: center;
  margin-top: 1.5rem;
}
.badges-simple-link {
  background: #22223b;
  color: #fff;
  font-weight: 600;
  padding: 0.5rem 1.5rem;
  border-radius: 0.7rem;
  text-decoration: none;
  transition: background 0.2s;
}
.badges-simple-link:hover {
  background: #4a4e69;
}
@media (max-width: 700px) {
  .badges-simple-cards {
    flex-direction: column;
    gap: 1.2rem;
  }
  .badges-simple-card {
    min-width: 90vw;
    padding: 1.2rem 1rem;
  }
}
</style>
