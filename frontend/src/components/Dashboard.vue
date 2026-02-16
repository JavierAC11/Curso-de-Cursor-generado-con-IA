<template>
  <div class="dashboard">
    <header class="dashboard-header">
      <div class="container">
        <h1 class="logo">💪 FitAI</h1>
        <nav class="nav">
          <router-link to="/" class="nav-link">Inicio</router-link>
          <a href="#" class="nav-link">Entrenamientos</a>
          <a href="#" class="nav-link">Progreso</a>
          <a href="#" class="nav-link">Perfil</a>
          <button @click="handleLogout" class="btn-logout">Cerrar Sesión</button>
        </nav>
      </div>
    </header>

    <main class="dashboard-main">
      <div class="container">
        <div v-if="loading" class="loading">Cargando...</div>
        <div v-else-if="user">
          <h2 class="dashboard-title">¡Bienvenido, {{ user.name }}!</h2>
          <p class="dashboard-subtitle">Aquí podrás ver tu progreso y entrenamientos personalizados</p>
          
          <div class="user-info-card">
            <h3>Tu Información</h3>
            <div class="info-grid">
              <div class="info-item">
                <strong>Nombre completo:</strong> {{ user.name }} {{ user.lastname }}
              </div>
              <div class="info-item">
                <strong>Email:</strong> {{ user.email }}
              </div>
              <div class="info-item" v-if="user.fitness_goal">
                <strong>Objetivo:</strong> {{ getFitnessGoalLabel(user.fitness_goal) }}
              </div>
            </div>
          </div>
          
          <div class="dashboard-grid">
            <div class="dashboard-card">
              <h3>Próximo Entrenamiento</h3>
              <p>Tu entrenamiento personalizado con IA estará disponible pronto.</p>
            </div>
            <div class="dashboard-card">
              <h3>Progreso</h3>
              <p>Visualiza tus estadísticas y avances aquí.</p>
            </div>
            <div class="dashboard-card">
              <h3>Objetivos</h3>
              <p>Gestiona tus objetivos de fitness.</p>
            </div>
          </div>
        </div>
        <div v-else class="error">
          <p>Error al cargar la información del usuario.</p>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import api from '../services/api'

const router = useRouter()
const user = ref(null)
const loading = ref(true)

const fitnessGoals = {
  lose_weight: 'Perder peso',
  gain_muscle: 'Ganar masa muscular',
  improve_endurance: 'Mejorar resistencia',
  general_fitness: 'Mantenimiento general',
  flexibility: 'Flexibilidad y movilidad'
}

const getFitnessGoalLabel = (goal) => {
  return fitnessGoals[goal] || goal
}

onMounted(async () => {
  try {
    const response = await api.getCurrentUser()
    user.value = response.user
  } catch (error) {
    console.error('Error al cargar usuario:', error)
    // Si no está autenticado, redirigir al login
    router.push('/login')
  } finally {
    loading.value = false
  }
})

const handleLogout = async () => {
  try {
    await api.logout()
    router.push('/login')
  } catch (error) {
    console.error('Error al cerrar sesión:', error)
    // Redirigir de todas formas
    api.setToken(null)
    router.push('/login')
  }
}
</script>

<style scoped>
.dashboard {
  min-height: 100vh;
  background: #f8f9fa;
}

.dashboard-header {
  background: white;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  padding: 1rem 0;
}

.dashboard-header .container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 1.5rem;
  font-weight: 700;
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin: 0;
}

.nav {
  display: flex;
  gap: 2rem;
  align-items: center;
}

.nav-link {
  color: #333;
  text-decoration: none;
  font-weight: 500;
  transition: color 0.3s;
}

.nav-link:hover,
.nav-link.router-link-active {
  color: #ff6b6b;
}

.btn-logout {
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
  color: white;
  border: none;
  padding: 0.5rem 1.5rem;
  border-radius: 25px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-logout:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(255, 107, 107, 0.3);
}

.dashboard-main {
  padding: 3rem 0;
}

.dashboard-title {
  font-size: 2.5rem;
  font-weight: 800;
  color: #333;
  margin-bottom: 0.5rem;
}

.dashboard-subtitle {
  font-size: 1.2rem;
  color: #666;
  margin-bottom: 3rem;
}

.dashboard-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.dashboard-card {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.dashboard-card h3 {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  color: #333;
}

.dashboard-card p {
  color: #666;
  line-height: 1.6;
}

.user-info-card {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  margin-bottom: 2rem;
}

.user-info-card h3 {
  font-size: 1.5rem;
  margin-bottom: 1.5rem;
  color: #333;
}

.info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
}

.info-item {
  padding: 0.75rem;
  background: #f8f9fa;
  border-radius: 8px;
  color: #666;
}

.info-item strong {
  color: #333;
  display: block;
  margin-bottom: 0.25rem;
}

.loading,
.error {
  text-align: center;
  padding: 3rem;
  color: #666;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
  width: 100%;
}
</style>
