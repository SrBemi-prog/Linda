<template>
  <div id="app">
    <NavBar />
    <HeroSection />
    <AboutSection />
    <SkillsSection />
    <ProjectsSection />
    <ExperienceSection />
    <ChatIA />
    <ContactSection />
    <FooterBar />
  </div>
</template>

<script setup lang="ts">
import NavBar            from './components/NavBar.vue'
import HeroSection       from './components/HeroSection.vue'
import AboutSection      from './components/AboutSection.vue'
import SkillsSection     from './components/SkillsSection.vue'
import ProjectsSection   from './components/ProjectsSection.vue'
import ExperienceSection from './components/ExperienceSection.vue'
import ChatIA            from './components/ChatIA.vue'
import ContactSection    from './components/ContactSection.vue'
import FooterBar         from './components/FooterBar.vue'
</script>

<style>
#app { min-height: 100vh; }
</style>