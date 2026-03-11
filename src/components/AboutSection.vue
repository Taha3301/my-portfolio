<script setup>
import { Shield, Brain, Sparkles } from 'lucide-vue-next'

const interests = [
  {
    title: 'Artificial Intelligence',
    description: 'Fascinated by the potential of AI to solve complex problems and create intelligent systems.',
    icon: Brain
  },
  {
    title: 'Cyber Security',
    description: 'Committed to building secure applications and exploring defensive security strategies.',
    icon: Shield
  },
  {
    title: 'Continuous Innovation',
    description: 'Always open to discovering new things and exploring emerging technologies across the stack.',
    icon: Sparkles
  }
]
</script>

<template>
  <section id="about" class="about-section">
    <div class="container">
      <div class="about-content grid">
        <div class="about-text-container">
          <h2 class="hero-text text-gradient">About My Journey</h2>
          <p class="about-lead">
            I am a Developer specializing in <strong>Systeme d'Information</strong>, driven by the desire to build robust and scalable digital solutions.
          </p>
          <p class="about-description">
            With a strong foundation in both backend and frontend technologies, I've successfully delivered various website services ranging from healthcare platforms to logistics solutions. My approach combines technical excellence with a keen eye for user experience.
          </p>
          <div class="about-interests">
            <div v-for="interest in interests" :key="interest.title" class="interest-item">
              <div class="interest-icon-box">
                <component :is="interest.icon" :size="24" />
              </div>
              <div class="interest-text">
                <h4>{{ interest.title }}</h4>
                <p>{{ interest.description }}</p>
              </div>
            </div>
          </div>
        </div>
        <div class="about-visual glass-morphism">
          <div class="stats-grid">
            <div class="stat-card">
              <span class="stat-value">Many</span>
              <span class="stat-label">Services Created</span>
            </div>
            <div class="stat-card">
              <span class="stat-value">4+</span>
              <span class="stat-label">Frameworks</span>
            </div>
            <div class="stat-card">
              <span class="stat-value">100%</span>
              <span class="stat-label">Open Minded</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about-section {
  padding: 100px 20px;
}

.grid {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 4rem;
  align-items: center;
}

.about-lead {
  font-size: clamp(1.2rem, 4vw, 1.5rem);
  margin: 1.5rem 0;
  line-height: 1.4;
}

.about-description {
  opacity: 0.7;
  font-size: 1.1rem;
  margin-bottom: 3rem;
}

.about-interests {
  display: grid;
  gap: 2rem;
}

.interest-item {
  display: flex;
  gap: 1.2rem;
}

.interest-icon-box {
  flex-shrink: 0;
  width: 50px;
  height: 50px;
  border-radius: 12px;
  background: rgba(6, 182, 212, 0.1);
  color: var(--accent-secondary);
  display: flex;
  align-items: center;
  justify-content: center;
}

.interest-text h4 {
  font-size: 1.1rem;
  margin-bottom: 0.3rem;
}

.interest-text p {
  font-size: 0.95rem;
  opacity: 0.6;
}

.about-visual {
  padding: 3rem;
  border-radius: 32px;
  height: 100%;
  display: flex;
  align-items: center;
}

.stats-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2.5rem;
  width: 100%;
}

.stat-card {
  display: flex;
  flex-direction: column;
}

.stat-value {
  font-size: 2.5rem;
  font-weight: 800;
  color: var(--accent-secondary);
}

.stat-label {
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  opacity: 0.5;
  font-weight: 600;
}

@media (max-width: 968px) {
  .grid {
    grid-template-columns: 1fr;
    gap: 3rem;
  }
  
  .about-visual {
    order: -1;
    padding: 2rem;
  }

  .stats-grid {
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    text-align: center;
  }
}

@media (max-width: 480px) {
  .about-interests {
    gap: 1.5rem;
  }
  
  .interest-item {
    flex-direction: column;
    align-items: center;
    text-align: center;
  }
}
</style>
