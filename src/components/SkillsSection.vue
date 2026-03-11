<script setup>
import { Code, Server, Layout, Database } from 'lucide-vue-next'

const skillGroups = [
  {
    name: 'Backend Selection',
    icon: Server,
    skills: ['ASP.NET', 'NestJS', 'Node.js']
  },
  {
    name: 'Frontend Frameworks',
    icon: Layout,
    skills: ['Vue.js', 'React.js', 'Javascript']
  },
  {
    name: 'Special Interests',
    icon: Code,
    skills: ['AI Development', 'Cyber Security', 'System Architecture']
  }
]
</script>

<template>
  <section id="skills" class="skills-section">
    <div class="container">
      <div class="section-header">
        <h2 class="hero-text text-gradient">My Expertise</h2>
        <p class="section-subtitle">A collection of tools and technologies I use to bring ideas to life.</p>
      </div>
      
      <div class="skills-grid">
        <div v-for="group in skillGroups" :key="group.name" class="skill-card glass-morphism">
          <div class="skill-icon-container">
            <component :is="group.icon" :size="32" class="skill-icon" />
          </div>
          <h3>{{ group.name }}</h3>
          <div class="skill-tags">
            <span v-for="skill in group.skills" :key="skill" class="skill-tag">
              {{ skill }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.skills-section {
  padding: 100px 20px;
}

.section-header {
  text-align: center;
  margin-bottom: 4rem;
}

.section-subtitle {
  opacity: 0.6;
  font-size: 1.1rem;
  margin-top: 1rem;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
}

.skill-card {
  padding: 3rem 2rem;
  border-radius: 24px;
  text-align: center;
  transition: transform 0.3s ease, border-color 0.3s ease;
}

.skill-card:hover {
  transform: translateY(-10px);
  border-color: var(--accent-primary);
}

.skill-icon-container {
  display: inline-flex;
  padding: 1rem;
  border-radius: 16px;
  background: rgba(99, 102, 241, 0.1);
  color: var(--accent-primary);
  margin-bottom: 1.5rem;
}

.skill-card h3 {
  margin-bottom: 1.5rem;
  font-size: 1.5rem;
}

.skill-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.8rem;
  justify-content: center;
}

.skill-tag {
  padding: 0.5rem 1rem;
  border-radius: 100px;
  background: rgba(255, 255, 255, 0.05);
  font-size: 0.9rem;
  font-weight: 500;
  border: 1px solid rgba(255, 255, 255, 0.1);
  transition: all 0.3s ease;
}

.skill-card:hover .skill-tag {
  border-color: rgba(99, 102, 241, 0.3);
  background: rgba(99, 102, 241, 0.05);
}
@media (max-width: 768px) {
  .skill-card {
    padding: 2rem 1.5rem;
  }
  
  .skill-icon-container {
    padding: 0.8rem;
    margin-bottom: 1rem;
  }
}
</style>
