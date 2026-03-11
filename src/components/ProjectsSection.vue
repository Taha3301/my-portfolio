<script setup>
import { ExternalLink, Github } from 'lucide-vue-next'

const projects = [
  {
    title: 'Daricare',
    description: 'A comprehensive healthcare platform providing various medical and welfare services.',
    link: 'https://taha3301.github.io/daricarefront/#/',
    tags: ['Vue.js', 'NestJS', 'Healthcare']
  },
  {
    title: 'Dsushi',
    description: 'Modern and interactive food delivery service web application with a sleek interface.',
    link: 'https://taha3301.github.io/dsushi/#/',
    tags: ['Vue.js', 'ASP.NET Core', 'E-commerce']
  },
  {
    title: 'Inaya Transports',
    description: 'Professional transport services website focusing on reliability and user booking experience.',
    link: 'https://www.inayatransports.fr/',
    tags: ['Web Application', 'Logistics', 'Professional']
  },
  {
    title: 'Proof Agency',
    description: 'Digital agency showcase website with dynamic elements and modern design principles.',
    link: 'https://www.proofagency.tn/',
    tags: ['UI/UX', 'Full Stack', 'Agency']
  }
]
</script>

<template>
  <section id="projects" class="projects-section">
    <div class="container">
      <div class="section-header">
        <h2 class="hero-text text-gradient">Featured Work</h2>
        <p class="section-subtitle">Specialized in creating high-quality website services for various industries.</p>
      </div>

      <div class="projects-grid">
        <div v-for="project in projects" :key="project.title" class="project-card glass-morphism">
          <div class="project-content">
            <div class="project-tag-list">
              <span v-for="tag in project.tags" :key="tag" class="project-tag">{{ tag }}</span>
            </div>
            <h3>{{ project.title }}</h3>
            <p>{{ project.description }}</p>
            <div class="project-links">
              <a :href="project.link" target="_blank" class="project-link">
                Visit Project <ExternalLink :size="18" />
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.projects-section {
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

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2.5rem;
}

.project-card {
  border-radius: 24px;
  overflow: hidden;
  padding: 2.5rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.project-card:hover {
  transform: translateY(-8px);
  border-color: var(--accent-secondary);
}

.project-tag-list {
  display: flex;
  gap: 0.8rem;
  margin-bottom: 1.5rem;
}

.project-tag {
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  color: var(--accent-secondary);
  letter-spacing: 0.05em;
}

.project-content h3 {
  font-size: 1.8rem;
  margin-bottom: 1rem;
}

.project-content p {
  opacity: 0.7;
  margin-bottom: 2rem;
  font-size: 1.05rem;
  line-height: 1.6;
}

.project-links {
  margin-top: auto;
}

.project-link {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  color: var(--text-color);
  text-decoration: none;
  font-weight: 600;
  transition: color 0.3s ease;
}

.project-link:hover {
  color: var(--accent-secondary);
}

@media (max-width: 768px) {
  .project-card {
    padding: 1.5rem;
  }
  
  .project-content h3 {
    font-size: 1.5rem;
  }
}

@media (max-width: 480px) {
  .projects-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
}
</style>
