<script setup>
import { ref } from 'vue'
import { Send, CheckCircle, AlertCircle } from 'lucide-vue-next'
import emailjs from '@emailjs/browser'

const form = ref({
  name: '',
  email: '',
  subject: '',
  message: ''
})

const isSubmitting = ref(false)
const isSubmitted = ref(false)
const error = ref(null)

// Use environment variables for EmailJS keys
const EMAILJS_PUBLIC_KEY = import.meta.env.VITE_EMAILJS_PUBLIC_KEY
const EMAILJS_SERVICE_ID = import.meta.env.VITE_EMAILJS_SERVICE_ID
const EMAILJS_TEMPLATE_ID = import.meta.env.VITE_EMAILJS_TEMPLATE_ID

const handleSubmit = async () => {
  isSubmitting.value = true
  error.value = null
  
  try {
    const templateParams = {
      title: form.value.subject,
      name: form.value.name,
      time: new Date().toLocaleString(),
      message: form.value.message,
      email: form.value.email,
    }

    await emailjs.send(
      EMAILJS_SERVICE_ID,
      EMAILJS_TEMPLATE_ID,
      templateParams,
      EMAILJS_PUBLIC_KEY
    )

    isSubmitted.value = true
    form.value = { name: '', email: '', subject: '', message: '' }
    
    setTimeout(() => {
      isSubmitted.value = false
    }, 5000)
  } catch (err) {
    console.error('EmailJS Error:', err)
    error.value = "Failed to send message. Please try again later."
  } finally {
    isSubmitting.value = false
  }
}
</script>

<template>
  <section id="contact" class="contact-section">
    <div class="container">
      <div class="section-header">
        <h2 class="hero-text text-gradient">Get In Touch</h2>
        <p class="section-subtitle">If you need me or wana build project just tel me.</p>
      </div>

      <div class="contact-container">
        <div v-if="isSubmitted" class="success-message glass-morphism">
          <CheckCircle :size="48" class="success-icon" />
          <h3>Message Sent!</h3>
          <p>Thank you for reaching out. I'll get back to you as soon as possible.</p>
        </div>

        <form v-else @submit.prevent="handleSubmit" class="contact-form glass-morphism">
          <div v-if="error" class="error-banner">
            <AlertCircle :size="18" />
            <span>{{ error }}</span>
          </div>
          
          <div class="form-grid">
            <div class="form-group">
              <label for="name">Your Name</label>
              <input 
                v-model="form.name" 
                type="text" 
                id="name" 
                required 
                placeholder="John Doe"
                class="form-input"
              >
            </div>
            <div class="form-group">
              <label for="email">Email Address</label>
              <input 
                v-model="form.email" 
                type="email" 
                id="email" 
                required 
                placeholder="john@example.com"
                class="form-input"
              >
            </div>
          </div>
          
          <div class="form-group">
            <label for="subject">Subject</label>
            <input 
              v-model="form.subject" 
              type="text" 
              id="subject" 
              required 
              placeholder="Project Inquiry"
              class="form-input"
            >
          </div>

          <div class="form-group">
            <label for="message">Message</label>
            <textarea 
              v-model="form.message" 
              id="message" 
              rows="5" 
              required 
              placeholder="Tell me about your project..."
              class="form-input"
            ></textarea>
          </div>

          <button type="submit" class="btn-primary submit-btn" :disabled="isSubmitting">
            <span v-if="!isSubmitting">Send Message</span>
            <span v-else>Sending...</span>
            <Send v-if="!isSubmitting" :size="20" />
          </button>
        </form>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact-section {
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

.contact-container {
  max-width: 800px;
  margin: 0 auto;
}

.contact-form {
  padding: 3rem;
  border-radius: 24px;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.error-banner {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  padding: 1rem 1.5rem;
  background: rgba(239, 68, 68, 0.1);
  border: 1px solid rgba(239, 68, 68, 0.2);
  border-radius: 12px;
  color: #ef4444;
  font-size: 0.95rem;
  font-weight: 500;
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-group label {
  font-size: 0.9rem;
  font-weight: 600;
  opacity: 0.8;
}

.form-input {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  padding: 0.8rem 1.2rem;
  color: var(--text-color);
  font-family: inherit;
  font-size: 1rem;
  transition: all 0.3s ease;
}

.form-input:focus {
  outline: none;
  border-color: var(--accent-secondary);
  background: rgba(255, 255, 255, 0.08);
}

.submit-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.8rem;
  margin-top: 1rem;
}

.submit-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.success-message {
  padding: 4rem 2rem;
  border-radius: 24px;
  text-align: center;
  animation: fadeIn 0.5s ease;
}

.success-icon {
  color: var(--accent-secondary);
  margin-bottom: 1.5rem;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (max-width: 768px) {
  .contact-form {
    padding: 2rem 1.5rem;
  }
}

@media (max-width: 600px) {
  .form-grid {
    grid-template-columns: 1fr;
  }
}
</style>
