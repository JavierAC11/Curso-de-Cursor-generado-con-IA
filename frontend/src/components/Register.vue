<template>
  <div class="register-page">
    <div class="register-container">
      <div class="register-card">
        <div class="register-header">
          <h1 class="register-logo">💪 FitAI</h1>
          <h2 class="register-title">Crear Cuenta</h2>
          <p class="register-subtitle">Comienza tu transformación hoy</p>
        </div>

        <form @submit.prevent="handleRegister" class="register-form">
          <div class="form-row">
            <div class="form-group">
              <label for="name">Nombre</label>
              <input
                type="text"
                id="name"
                v-model="form.name"
                placeholder="Juan"
                required
                class="form-input"
              />
            </div>

            <div class="form-group">
              <label for="lastname">Apellidos</label>
              <input
                type="text"
                id="lastname"
                v-model="form.lastname"
                placeholder="Pérez"
                required
                class="form-input"
              />
            </div>
          </div>

          <div class="form-group">
            <label for="email">Email</label>
            <input
              type="email"
              id="email"
              v-model="form.email"
              placeholder="tu@email.com"
              required
              class="form-input"
            />
          </div>

          <div class="form-group">
            <label for="password">Contraseña</label>
            <input
              type="password"
              id="password"
              v-model="form.password"
              placeholder="••••••••"
              required
              minlength="8"
              class="form-input"
            />
            <small class="form-hint">Mínimo 8 caracteres</small>
          </div>

          <div class="form-group">
            <label for="password_confirmation">Confirmar Contraseña</label>
            <input
              type="password"
              id="password_confirmation"
              v-model="form.password_confirmation"
              placeholder="••••••••"
              required
              class="form-input"
            />
          </div>

          <div class="form-group">
            <label for="birthdate">Fecha de Nacimiento</label>
            <input
              type="date"
              id="birthdate"
              v-model="form.birthdate"
              required
              class="form-input"
            />
          </div>

          <div class="form-group">
            <label for="gender">Género</label>
            <select id="gender" v-model="form.gender" required class="form-input">
              <option value="">Selecciona...</option>
              <option value="male">Masculino</option>
              <option value="female">Femenino</option>
              <option value="other">Otro</option>
              <option value="prefer_not_to_say">Prefiero no decir</option>
            </select>
          </div>

          <div class="form-group">
            <label for="fitness_goal">Objetivo Principal</label>
            <select id="fitness_goal" v-model="form.fitness_goal" required class="form-input">
              <option value="">Selecciona tu objetivo...</option>
              <option value="lose_weight">Perder peso</option>
              <option value="gain_muscle">Ganar masa muscular</option>
              <option value="improve_endurance">Mejorar resistencia</option>
              <option value="general_fitness">Mantenimiento general</option>
              <option value="flexibility">Flexibilidad y movilidad</option>
            </select>
          </div>

          <div class="form-group checkbox-group">
            <label class="checkbox-label">
              <input type="checkbox" v-model="form.terms" required />
              <span>Acepto los <a href="#" class="link-terms">términos y condiciones</a></span>
            </label>
          </div>

          <div class="form-group checkbox-group">
            <label class="checkbox-label">
              <input type="checkbox" v-model="form.newsletter" />
              <span>Quiero recibir noticias y ofertas especiales</span>
            </label>
          </div>

          <button type="submit" class="btn-register-submit" :disabled="loading || !passwordsMatch">
            {{ loading ? 'Creando cuenta...' : 'Crear Cuenta' }}
          </button>

          <div v-if="error" class="error-message">
            {{ error }}
          </div>

          <div v-if="!passwordsMatch && form.password_confirmation" class="error-message">
            Las contraseñas no coinciden
          </div>
        </form>

        <div class="register-footer">
          <p>
            ¿Ya tienes una cuenta?
            <router-link to="/login" class="link-login">Inicia sesión aquí</router-link>
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import api from '../services/api'

const router = useRouter()

const form = ref({
  name: '',
  lastname: '',
  email: '',
  password: '',
  password_confirmation: '',
  birthdate: '',
  gender: '',
  fitness_goal: '',
  terms: false,
  newsletter: false
})

const loading = ref(false)
const error = ref('')

const passwordsMatch = computed(() => {
  return form.value.password === form.value.password_confirmation
})

const handleRegister = async () => {
  if (!passwordsMatch.value) {
    error.value = 'Las contraseñas no coinciden'
    return
  }

  loading.value = true
  error.value = ''

  try {
    const registerData = {
      name: form.value.name,
      lastname: form.value.lastname,
      email: form.value.email,
      password: form.value.password,
      password_confirmation: form.value.password_confirmation,
      birthdate: form.value.birthdate,
      gender: form.value.gender,
      fitness_goal: form.value.fitness_goal,
    }

    const response = await api.register(registerData)
    
    // Redirigir al dashboard después del registro
    router.push('/dashboard')
  } catch (err) {
    error.value = err.message || 'Error al crear la cuenta. Por favor, verifica los datos e intenta de nuevo.'
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.register-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #ff6b6b 100%);
  padding: 2rem;
}

.register-container {
  width: 100%;
  max-width: 600px;
}

.register-card {
  background: white;
  border-radius: 20px;
  padding: 3rem;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  max-height: 90vh;
  overflow-y: auto;
}

.register-header {
  text-align: center;
  margin-bottom: 2rem;
}

.register-logo {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.register-title {
  font-size: 2rem;
  font-weight: 800;
  color: #333;
  margin-bottom: 0.5rem;
}

.register-subtitle {
  color: #666;
  font-size: 1rem;
}

.register-form {
  margin-bottom: 1.5rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  color: #333;
  font-weight: 600;
  font-size: 0.9rem;
}

.form-input {
  width: 100%;
  padding: 0.875rem 1rem;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  font-size: 1rem;
  transition: all 0.3s;
  box-sizing: border-box;
  font-family: inherit;
}

.form-input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.form-hint {
  display: block;
  margin-top: 0.25rem;
  color: #999;
  font-size: 0.85rem;
}

.checkbox-group {
  margin-bottom: 1rem;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  gap: 0.5rem;
  color: #666;
  cursor: pointer;
  font-size: 0.9rem;
  line-height: 1.5;
}

.checkbox-label input[type="checkbox"] {
  margin-top: 0.2rem;
  cursor: pointer;
}

.link-terms {
  color: #667eea;
  text-decoration: none;
  font-weight: 600;
}

.link-terms:hover {
  text-decoration: underline;
}

.btn-register-submit {
  width: 100%;
  padding: 1rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s;
  margin-top: 1rem;
}

.btn-register-submit:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
}

.btn-register-submit:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.error-message {
  margin-top: 1rem;
  padding: 0.875rem;
  background: #fee;
  color: #c33;
  border-radius: 8px;
  font-size: 0.9rem;
  text-align: center;
}

.register-footer {
  text-align: center;
  padding-top: 1.5rem;
  border-top: 1px solid #e0e0e0;
}

.register-footer p {
  color: #666;
  font-size: 0.9rem;
}

.link-login {
  color: #667eea;
  text-decoration: none;
  font-weight: 700;
  transition: color 0.3s;
}

.link-login:hover {
  color: #764ba2;
}

@media (max-width: 640px) {
  .register-card {
    padding: 2rem 1.5rem;
  }

  .register-title {
    font-size: 1.5rem;
  }

  .form-row {
    grid-template-columns: 1fr;
  }

  .register-card {
    max-height: 95vh;
  }
}
</style>
