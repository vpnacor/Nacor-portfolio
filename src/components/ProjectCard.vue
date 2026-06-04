<script setup>
defineProps({
  projectcard: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <div class="col-12 col-md-6 col-lg-4 d-flex justify-content-center">
    <a :href="projectcard.link" class="text-decoration-none text-reset w-100 d-flex" target="_blank">
      <div class="card project-card w-100">
        
        <div class="card-img-wrapper">
          <img :src="projectcard.image" class="card-img-top" :alt="projectcard.title">
        </div>

        <div class="card-body text-start d-flex flex-column justify-content-between">
          <div>
            <h5 class="card-title">{{ projectcard.title }}</h5>
            <p class="card-text">{{ projectcard.description }}</p>
          </div>
          
          <div class="card-footer-action mt-3">
            <span class="view-project-text">View Project 
              <span class="arrow-icon">→</span>
            </span>
          </div>
        </div>

      </div>
    </a>
  </div>
</template>

<style scoped>

</style>