<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { Menu, X, Github, Linkedin, Mail } from 'lucide-vue-next'

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 20
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})

const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'Skills', href: '#skills' },
  { name: 'Projects', href: '#projects' },
  { name: 'About', href: '#about' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <nav 
    class="navbar" 
    :class="{ 'navbar-scrolled': isScrolled || isMobileMenuOpen }"
  >
    <div class="nav-container">
      <a href="#home" class="nav-logo">
        <img src="../assets/icon.png" alt="Taha Logo" class="logo-img">
        <span class="logo-name text-gradient">Taha</span>
      </a>

      <!-- Desktop Links -->
      <div class="nav-links">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" class="nav-link">
          {{ link.name }}
        </a>
        <div class="nav-socials">
          <a href="#" class="social-link"><Github :size="20" /></a>
          <a href="https://www.linkedin.com/in/taha-daoud-805317229" target="_blank" class="social-link"><Linkedin :size="20" /></a>
        </div>
      </div>

      <!-- Mobile Menu Toggle -->
      <button class="mobile-toggle" @click="isMobileMenuOpen = !isMobileMenuOpen">
        <Menu v-if="!isMobileMenuOpen" />
        <X v-else />
      </button>
    </div>

    <!-- Mobile Menu -->
    <Transition name="fade">
      <div v-if="isMobileMenuOpen" class="mobile-menu glass-morphism">
        <a 
          v-for="link in navLinks" 
          :key="link.name" 
          :href="link.href" 
          class="mobile-link"
          @click="isMobileMenuOpen = false"
        >
          {{ link.name }}
        </a>
      </div>
    </Transition>
  </nav>
</template>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  padding: 1.5rem 2rem;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.navbar-scrolled {
  padding: 1rem 2rem;
  background: rgba(5, 5, 5, 0.8);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.nav-container {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.nav-logo {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  text-decoration: none;
}

.logo-name {
  font-size: 1.5rem;
  font-weight: 800;
  letter-spacing: -0.02em;
}

.logo-img {
  height: 45px;
  width: auto;
  transition: transform 0.3s ease;
}

.logo-img:hover {
  transform: scale(1.05);
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 2.5rem;
}

@media (max-width: 768px) {
  .nav-links {
    display: none;
  }
}

.nav-link {
  color: var(--text-color);
  text-decoration: none;
  font-weight: 500;
  opacity: 0.8;
  transition: opacity 0.3s ease;
  font-size: 0.95rem;
}

.nav-link:hover {
  opacity: 1;
}

.nav-socials {
  display: flex;
  gap: 1.2rem;
  margin-left: 1rem;
  padding-left: 2rem;
  border-left: 1px solid rgba(255, 255, 255, 0.1);
}

.social-link {
  color: var(--text-color);
  opacity: 0.7;
  transition: all 0.3s ease;
}

.social-link:hover {
  opacity: 1;
  color: var(--accent-secondary);
  transform: translateY(-2px);
}

.mobile-toggle {
  display: none;
  background: none;
  border: none;
  color: var(--text-color);
  cursor: pointer;
}

@media (max-width: 768px) {
  .mobile-toggle {
    display: block;
  }
}

.mobile-menu {
  position: absolute;
  top: 100%;
  left: 1rem;
  right: 1rem;
  margin-top: 1rem;
  padding: 2rem;
  border-radius: 20px;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  align-items: center;
}

.mobile-link {
  color: var(--text-color);
  text-decoration: none;
  font-size: 1.2rem;
  font-weight: 600;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
