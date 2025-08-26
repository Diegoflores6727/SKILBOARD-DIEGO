<template>
  <div class="skills-simple min-h-screen flex flex-col items-center py-10 px-2">
    <h1 class="skills-simple-title mb-8">Tus Skills</h1>
    <div class="skills-simple-form-card">
      <div class="skills-simple-icon">🛠️</div>
      <div>
        <h2 class="skills-simple-form-title">Agregar Skill</h2>
        <form class="skills-simple-form flex gap-2 items-center justify-center">
          <input type="text" placeholder="Ejemplo: CSS, Vue.js, etc." class="skills-simple-input" disabled />
          <select class="skills-simple-select" disabled>
            <option>Nivel 1</option>
            <option>Nivel 2</option>
            <option>Nivel 3</option>
            <option>Nivel 4</option>
            <option>Nivel 5</option>
          </select>
          <button type="button" class="skills-simple-btn" disabled>Agregar</button>
        </form>
      </div>
    </div>
    <div class="skills-simple-history-card">
      <div class="skills-simple-icon">📋</div>
      <div>
        <h2 class="skills-simple-history-title">Historial</h2>
        <ul class="skills-simple-list">
          <li class="skills-simple-list-item">
            <span class="skills-simple-list-name">Skill Example</span>
            <select class="skills-simple-list-select" disabled>
              <option>1</option>
              <option>2</option>
              <option>3</option>
              <option>4</option>
              <option>5</option>
            </select>
            <button type="button" class="skills-simple-list-remove" disabled>Eliminar</button>
          </li>
          <li class="skills-simple-list-item">
            <span class="skills-simple-list-name">Another Skill</span>
            <select class="skills-simple-list-select" disabled>
              <option>1</option>
              <option>2</option>
              <option>3</option>
              <option>4</option>
              <option>5</option>
            </select>
            <button type="button" class="skills-simple-list-remove" disabled>Eliminar</button>
          </li>
        </ul>
      </div>
    </div>
    <div class="skills-simple-nav">
      <router-link to="/badges" class="skills-simple-link">Ver Badges</router-link>
      <router-link to="/" class="skills-simple-link">Inicio</router-link>
    </div>
  </div>
</template>
<style>
.skills-simple {
  background: #f5f6fa;
  font-family: 'Segoe UI', Arial, sans-serif;
}
.skills-simple-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: #22223b;
  text-align: center;
}
.skills-simple-form-card, .skills-simple-history-card {
  background: #fff;
  border-radius: 1.2rem;
  box-shadow: 0 2px 12px rgba(44,62,80,0.08);
  display: flex;
  align-items: center;
  gap: 1.2rem;
  padding: 1.5rem 2rem;
  min-width: 220px;
  max-width: 600px;
  margin-bottom: 2rem;
}
.skills-simple-icon {
  font-size: 2rem;
}
.skills-simple-form-title, .skills-simple-history-title {
  font-size: 1.2rem;
  font-weight: 600;
  margin-bottom: 0.2rem;
}
.skills-simple-form {
  margin-top: 0.5rem;
}
.skills-simple-input, .skills-simple-select {
  border-radius: 0.7rem;
  border: 1px solid #e2e8f0;
  padding: 0.5rem 1rem;
  font-size: 1rem;
  background: #f7f7f7;
  color: #22223b;
  outline: none;
}
.skills-simple-btn {
  background: #22223b;
  color: #fff;
  font-weight: 600;
  padding: 0.5rem 1.2rem;
  border-radius: 0.7rem;
  border: none;
  transition: background 0.2s;
}
.skills-simple-btn:hover {
  background: #4a4e69;
}
.skills-simple-list {
  list-style: none;
  padding: 0;
  margin: 0;
}
.skills-simple-list-item {
  display: flex;
  align-items: center;
  gap: 0.7rem;
  background: #f7f7f7;
  border-radius: 0.7rem;
  padding: 0.7rem 1rem;
  margin-bottom: 0.7rem;
}
.skills-simple-list-name {
  font-weight: 600;
  color: #22223b;
}
.skills-simple-list-select {
  border-radius: 0.7rem;
  border: 1px solid #e2e8f0;
  padding: 0.3rem 0.7rem;
  font-size: 1rem;
  background: #fff;
  color: #22223b;
  outline: none;
}
.skills-simple-list-remove {
  background: none;
  color: #e63946;
  font-weight: 600;
  border: none;
  cursor: pointer;
  text-decoration: underline;
  font-size: 1rem;
}
.skills-simple-nav {
  display: flex;
  gap: 1.2rem;
  justify-content: center;
  margin-top: 1.5rem;
}
.skills-simple-link {
  background: #22223b;
  color: #fff;
  font-weight: 600;
  padding: 0.5rem 1.5rem;
  border-radius: 0.7rem;
  text-decoration: none;
  transition: background 0.2s;
}
.skills-simple-link:hover {
  background: #4a4e69;
}
@media (max-width: 700px) {
  .skills-simple-form-card, .skills-simple-history-card {
    min-width: 90vw;
    max-width: 98vw;
    padding: 1.2rem 1rem;
  }
}
</style>
