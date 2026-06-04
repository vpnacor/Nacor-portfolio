<script setup>
import projects from '../data/projects.json'
import ProjectCard from './ProjectCard.vue';
</script>

<template>
  <div class="container-fluid wrapper-projects" id="projects"> 
    <div class="container">
      
      <div class="text-center mb-4">
        <h2 class="section-title fw-bold">My Projects</h2> 
        <p class="col-12 col-md-6 mx-auto text-muted-light mt-2 mb-0">
          My website projects showcase my ability to design and develop responsive, functional, and user-friendly web applications.
        </p>     
      </div>
      
      <div class="row g-4 justify-content-center">
        <ProjectCard 
          v-for="project in projects" 
          :key="project.id" 
          :projectcard="project" 
        />
      </div>

    </div>
  </div>
</template>

<style scoped>

</style>