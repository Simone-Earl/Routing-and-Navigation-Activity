<template>
  <div class="gallery">
    <h1>{{ title }}</h1>
    <p>Browse our amazing photo collection of VueJS projects!</p>
    <ul>
      <li>Image 1 - Vue Logo</li>
      <li>Image 2 - Project Showcase</li>
      <li>Image 3 - UI Components</li>
    </ul>
  </div>
</template>

<script>
export default {
  name: 'gallery',
  data() {
    return {
      title: 'Gallery'
    }
  }
}
</script>

<style scoped>
.gallery {
  padding: 20px;
}
</style>
<!-- Add "scoped" attribute to limit CSS to this component only -->

<style scoped>

</style>