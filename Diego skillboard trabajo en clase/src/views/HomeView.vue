<template>
  <div class="home-simple min-h-screen flex flex-col items-center justify-center py-10 px-2">
    <h1 class="home-simple-title mb-8">SkillBoard</h1>
    <div class="home-simple-cards">
      <router-link to="/skills" class="home-simple-card">
        <div class="home-simple-icon">🛠️</div>
        <div>
          <h2 class="home-simple-name">Skills</h2>
          <p class="home-simple-desc">Gestiona tus habilidades.</p>
        </div>
      </router-link>
      <router-link to="/badges" class="home-simple-card">
        <div class="home-simple-icon">🏆</div>
        <div>
          <h2 class="home-simple-name">Badges</h2>
          <p class="home-simple-desc">Tus logros y premios.</p>
        </div>
      </router-link>
    </div>
    <div class="home-simple-footer">
      <p>Visualiza tu progreso y celebra tus logros.</p>
    </div>
  </div>
</template>
<style>
.home-simple {
  background: #f5f6fa;
  font-family: 'Segoe UI', Arial, sans-serif;
}
.home-simple-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: #22223b;
  text-align: center;
}
.home-simple-cards {
  display: flex;
  gap: 2rem;
  margin-bottom: 2.5rem;
  flex-wrap: wrap;
  justify-content: center;
}
.home-simple-card {
  background: #fff;
  border-radius: 1.2rem;
  box-shadow: 0 2px 12px rgba(44,62,80,0.08);
  display: flex;
  align-items: center;
  gap: 1.2rem;
  padding: 1.5rem 2rem;
  min-width: 220px;
  text-decoration: none;
  color: #22223b;
  transition: box-shadow 0.2s, transform 0.2s;
}
.home-simple-card:hover {
  box-shadow: 0 6px 24px rgba(44,62,80,0.16);
  transform: translateY(-4px) scale(1.03);
}
.home-simple-icon {
  font-size: 2.2rem;
}
.home-simple-name {
  font-size: 1.2rem;
  font-weight: 600;
  margin-bottom: 0.2rem;
}
.home-simple-desc {
  font-size: 1rem;
  color: #4a4e69;
}
.home-simple-footer {
  color: #4a4e69;
  text-align: center;
  font-size: 1rem;
  opacity: 0.85;
}
@media (max-width: 700px) {
  .home-simple-cards {
    flex-direction: column;
    gap: 1.2rem;
  }
  .home-simple-card {
    min-width: 90vw;
    padding: 1.2rem 1rem;
  }
}
</style>