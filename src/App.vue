<script setup>
import Navbar from './components/Navbar.vue'
import HeroSection from './components/HeroSection.vue'
import SkillsSection from './components/SkillsSection.vue'
import ProjectsSection from './components/ProjectsSection.vue'
import AboutSection from './components/AboutSection.vue'
import ContactSection from './components/ContactSection.vue'
</script>

<template>
  <div class="app-wrapper">
    <Navbar />
    <main>
      <HeroSection />
      <SkillsSection />
      <ProjectsSection />
      <AboutSection />
      <ContactSection />
    </main>
    
    <footer class="glass-morphism" style="padding: 4rem 2rem; text-align: center; border-bottom: none; border-left: none; border-right: none; border-radius: 0;">
      <p style="opacity: 0.5;">&copy; 2026 My Portfolio. Built with Vue 3.</p>
    </footer>
  </div>
</template>

<style>
/* Global imports if needed, but we use index.css */
</style>
