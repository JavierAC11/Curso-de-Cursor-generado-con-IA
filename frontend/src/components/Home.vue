<template>
  <div class="home">
    <header class="header">
      <div class="container">
        <h1 class="logo">💪 FitAI</h1>
        <nav class="nav">
          <a href="#" class="nav-link">Inicio</a>
          <a href="#" class="nav-link">Entrenamientos</a>
          <a href="#" class="nav-link">Progreso</a>
          <a href="#" class="nav-link">Perfil</a>
          <router-link to="/login" class="nav-link btn-login">Iniciar Sesión</router-link>
        </nav>
      </div>
    </header>

    <main class="main">
      <section class="hero">
        <div class="container">
          <div class="hero-content">
            <h2 class="hero-title">Tu Entrenador Personal con Inteligencia Artificial</h2>
            <p class="hero-subtitle">
              Planes de entrenamiento personalizados, análisis inteligente de tu progreso 
              y recomendaciones adaptadas a tus objetivos. Todo en un solo lugar.
            </p>
            <div class="hero-actions">
              <button class="btn btn-primary">Comenzar Gratis</button>
              <button class="btn btn-secondary">Ver Demo</button>
            </div>
            <div class="hero-stats">
              <div class="stat">
                <div class="stat-number">50K+</div>
                <div class="stat-label">Usuarios Activos</div>
              </div>
              <div class="stat">
                <div class="stat-number">1M+</div>
                <div class="stat-label">Entrenamientos Completados</div>
              </div>
              <div class="stat">
                <div class="stat-number">95%</div>
                <div class="stat-label">Satisfacción</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section class="features">
        <div class="container">
          <h3 class="section-title">Potenciado por IA</h3>
          <p class="section-subtitle">
            Tecnología de vanguardia para maximizar tus resultados
          </p>
          <div class="features-grid">
            <div class="feature-card">
              <div class="feature-icon">🤖</div>
              <h4 class="feature-title">Entrenamiento Personalizado</h4>
              <p class="feature-description">
                Nuestra IA analiza tu nivel, objetivos y preferencias para crear 
                planes de entrenamiento únicos adaptados a ti.
              </p>
            </div>
            <div class="feature-card">
              <div class="feature-icon">📊</div>
              <h4 class="feature-title">Análisis Inteligente</h4>
              <p class="feature-description">
                Seguimiento avanzado de tu progreso con análisis predictivo 
                y recomendaciones en tiempo real.
              </p>
            </div>
            <div class="feature-card">
              <div class="feature-icon">🎯</div>
              <h4 class="feature-title">Objetivos Adaptativos</h4>
              <p class="feature-description">
                Los objetivos se ajustan automáticamente según tu evolución, 
                manteniéndote siempre motivado y desafiado.
              </p>
            </div>
            <div class="feature-card">
              <div class="feature-icon">💬</div>
              <h4 class="feature-title">Coach Virtual</h4>
              <p class="feature-description">
                Asistente IA disponible 24/7 para responder tus preguntas, 
                ajustar rutinas y darte motivación cuando la necesites.
              </p>
            </div>
            <div class="feature-card">
              <div class="feature-icon">📱</div>
              <h4 class="feature-title">Sincronización Multi-dispositivo</h4>
              <p class="feature-description">
                Accede a tus entrenamientos desde cualquier dispositivo. 
                Tu progreso se sincroniza automáticamente.
              </p>
            </div>
            <div class="feature-card">
              <div class="feature-icon">🏆</div>
              <h4 class="feature-title">Gamificación</h4>
              <p class="feature-description">
                Sistema de logros, desafíos y rankings para mantenerte 
                motivado y comprometido con tus objetivos.
              </p>
            </div>
          </div>
        </div>
      </section>

      <section class="cta-section">
        <div class="container">
          <h3 class="cta-title">¿Listo para transformar tu cuerpo?</h3>
          <p class="cta-subtitle">
            Únete a miles de personas que ya están alcanzando sus objetivos con FitAI
          </p>
          <router-link to="/register" class="btn btn-cta">Empezar Ahora - Es Gratis</router-link>
        </div>
      </section>
    </main>

    <footer class="footer">
      <div class="container">
        <div class="footer-content">
          <div class="footer-section">
            <h4>FitAI</h4>
            <p>Tu entrenador personal con inteligencia artificial. Transforma tu cuerpo con tecnología de vanguardia.</p>
          </div>
          <div class="footer-section">
            <h4>Producto</h4>
            <a href="#">Entrenamientos</a>
            <a href="#">Progreso</a>
            <a href="#">Precios</a>
            <a href="#">Características</a>
          </div>
          <div class="footer-section">
            <h4>Soporte</h4>
            <a href="#">Centro de Ayuda</a>
            <a href="#">Contacto</a>
            <a href="#">FAQ</a>
            <a href="#">Comunidad</a>
          </div>
          <div class="footer-section">
            <h4>Legal</h4>
            <a href="#">Términos y Condiciones</a>
            <a href="#">Política de Privacidad</a>
            <a href="#">Aviso Legal</a>
          </div>
        </div>
        <p class="footer-copyright">&copy; 2026 FitAI. Todos los derechos reservados.</p>
      </div>
    </footer>
  </div>
</template>

<style scoped>
.home {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
  width: 100%;
}

/* Header */
.header {
  background: #fff;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  padding: 1rem 0;
}

.header .container {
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

.nav-link:hover {
  color: #ff6b6b;
}

.btn-login {
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
  color: white !important;
  padding: 0.5rem 1.5rem;
  border-radius: 25px;
  font-weight: 600;
}

.btn-login:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(255, 107, 107, 0.3);
  color: white !important;
}

/* Main */
.main {
  flex: 1;
}

/* Hero */
.hero {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #ff6b6b 100%);
  color: white;
  padding: 6rem 0;
  text-align: center;
  position: relative;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: url('data:image/svg+xml,<svg width="100" height="100" xmlns="http://www.w3.org/2000/svg"><circle cx="50" cy="50" r="2" fill="rgba(255,255,255,0.1)"/></svg>');
  opacity: 0.3;
}

.hero-content {
  position: relative;
  z-index: 1;
}

.hero-title {
  font-size: 3.5rem;
  font-weight: 800;
  margin-bottom: 1.5rem;
  line-height: 1.2;
}

.hero-subtitle {
  font-size: 1.3rem;
  margin-bottom: 2.5rem;
  opacity: 0.95;
  max-width: 700px;
  margin-left: auto;
  margin-right: auto;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-bottom: 4rem;
}

.hero-stats {
  display: flex;
  justify-content: center;
  gap: 4rem;
  margin-top: 3rem;
}

.stat {
  text-align: center;
}

.stat-number {
  font-size: 2.5rem;
  font-weight: 800;
  margin-bottom: 0.5rem;
}

.stat-label {
  font-size: 0.9rem;
  opacity: 0.9;
}

/* Buttons */
.btn {
  padding: 0.75rem 2rem;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  display: inline-block;
  text-decoration: none;
  text-align: center;
}

.btn-primary {
  background: white;
  color: #667eea;
  font-weight: 700;
}

.btn-primary:hover,
.btn-primary:focus {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
  text-decoration: none;
}

.btn-secondary {
  background: transparent;
  color: white;
  border: 2px solid white;
  font-weight: 700;
}

.btn-secondary:hover {
  background: white;
  color: #667eea;
}

/* Features */
.features {
  padding: 6rem 0;
  background: #f8f9fa;
}

.section-title {
  text-align: center;
  font-size: 2.8rem;
  margin-bottom: 1rem;
  color: #333;
  font-weight: 800;
}

.section-subtitle {
  text-align: center;
  font-size: 1.2rem;
  color: #666;
  margin-bottom: 4rem;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.feature-card {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s, box-shadow 0.3s;
}

.feature-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
}

.feature-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.feature-title {
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
  color: #333;
}

.feature-description {
  color: #666;
  line-height: 1.6;
}

/* CTA Section */
.cta-section {
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
  color: white;
  padding: 5rem 0;
  text-align: center;
}

.cta-title {
  font-size: 2.5rem;
  font-weight: 800;
  margin-bottom: 1rem;
}

.cta-subtitle {
  font-size: 1.2rem;
  margin-bottom: 2rem;
  opacity: 0.95;
}

.btn-cta {
  background: white;
  color: #ff6b6b;
  padding: 1rem 3rem;
  font-size: 1.1rem;
  font-weight: 700;
  border-radius: 50px;
}

.btn-cta:hover,
.btn-cta:focus {
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.3);
  text-decoration: none;
}

/* Footer */
.footer {
  background: #1a1a1a;
  color: white;
  padding: 3rem 0 1.5rem;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 2rem;
  margin-bottom: 2rem;
}

.footer-section h4 {
  margin-bottom: 1rem;
  font-size: 1.1rem;
}

.footer-section p {
  opacity: 0.9;
  line-height: 1.6;
}

.footer-section a {
  display: block;
  color: white;
  text-decoration: none;
  opacity: 0.8;
  margin-bottom: 0.5rem;
  transition: opacity 0.3s;
}

.footer-section a:hover {
  opacity: 1;
}

.footer-copyright {
  text-align: center;
  margin: 1rem 0;
  opacity: 0.8;
  font-size: 0.9rem;
}

.footer-disclaimer {
  text-align: center;
  margin-top: 1rem;
  opacity: 0.7;
  font-size: 0.85rem;
  font-style: italic;
}

/* Responsive */
@media (max-width: 768px) {
  .hero-title {
    font-size: 2rem;
  }

  .hero-subtitle {
    font-size: 1rem;
  }

  .hero-stats {
    flex-direction: column;
    gap: 2rem;
  }

  .cta-title {
    font-size: 1.8rem;
  }

  .cta-subtitle {
    font-size: 1rem;
  }

  .hero-actions {
    flex-direction: column;
    align-items: center;
  }

  .btn {
    width: 100%;
    max-width: 300px;
  }

  .nav {
    gap: 1rem;
  }

  .features-grid {
    grid-template-columns: 1fr;
  }
}
</style>
