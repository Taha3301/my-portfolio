<script setup>
import { Github, ExternalLink } from 'lucide-vue-next'
</script>

<template>
  <section id="home" class="hero">
    <div class="hero-content">
      <div class="hero-badge glass-morphism">
        Available for new projects
      </div>
      <div class="hero-profile-container">
        <img src="../assets/me.jpg" alt="Profile Photo" class="hero-profile-img glass-morphism">
      </div>
      <h1 class="hero-text">
        <span class="text-gradient">Developer</span> <br> Systeme d'Information
      </h1>
      <p class="hero-description">
        Full Stack Developer specializing in <strong>ASP.NET</strong>, <strong>NestJS</strong>, <strong>Vue.js</strong>, and <strong>React.js</strong>. 
        Passionate about crafting premium digital services and exploring the frontiers of <strong>AI</strong> and <strong>Cyber Security</strong>.
      </p>
      <div class="hero-btns">
        <a href="#projects" class="btn-primary">View My Work</a>
        <a href="#contact" class="btn-secondary glass-morphism">Get in Touch</a>
      </div>
    </div>
    <div class="hero-background">
      <div class="blob blob-1"></div>
      <div class="blob blob-2"></div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  position: relative;
  overflow: hidden;
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

.hero-badge {
  display: inline-block;
  padding: 0.5rem 1.2rem;
  border-radius: 100px;
  font-size: 0.85rem;
  font-weight: 600;
  margin-bottom: 2rem;
  color: var(--accent-secondary);
}

.hero-description {
  font-size: 1.25rem;
  opacity: 0.7;
  margin: 1.5rem 0 2.5rem;
  max-width: 600px;
}

.hero-btns {
  display: flex;
  gap: 1.5rem;
  align-items: center;
}

.hero-profile-container {
  margin-bottom: 2rem;
}

.hero-profile-img {
  width: 140px;
  height: 140px;
  border-radius: 50%;
  object-fit: cover;
  padding: 5px;
  transition: transform 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.hero-profile-img:hover {
  transform: scale(1.05) rotate(2deg);
}

.btn-secondary {
  padding: 0.8rem 2rem;
  border-radius: 50px;
  color: var(--text-color);
  text-decoration: none;
  font-weight: 600;
  transition: all 0.3s ease;
}

.btn-secondary:hover {
  background: rgba(255, 255, 255, 0.08);
  transform: translateY(-2px);
}

.hero-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 1;
}

.blob {
  position: absolute;
  width: 500px;
  height: 500px;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.15;
  animation: float 20s infinite alternate;
}

.blob-1 {
  background: var(--accent-primary);
  top: -200px;
  right: -200px;
}

.blob-2 {
  background: var(--accent-secondary);
  bottom: -200px;
  left: -200px;
  animation-delay: -5s;
}

@keyframes float {
  0% { transform: translate(0, 0) scale(1); }
  33% { transform: translate(30px, -50px) scale(1.1); }
  66% { transform: translate(-20px, 20px) scale(0.9); }
  100% { transform: translate(0, 0) scale(1); }
}

@media (max-width: 768px) {
  .hero-content {
    text-align: center;
    padding-top: 2rem;
  }

  .hero-description {
    margin: 1.5rem auto 2.5rem;
  }

  .hero-profile-img {
    width: 120px;
    height: 120px;
  }

  .hero-btns {
    flex-direction: column;
    align-items: stretch;
    max-width: 300px;
    margin: 0 auto;
  }
  
  .hero-btns a {
    text-align: center;
  }
}
</style>
