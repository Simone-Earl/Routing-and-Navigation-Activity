<template>
  <div class="about">
    <h1>{{ title }}</h1>
    <p>This VueJS app demonstrates routing and navigation using Vue Router.</p>
    <p>It includes Home, Blog, Gallery, About, and Contact pages.</p>
  </div>
</template>

<script>
export default {
  name: 'about',
  data() {
    return {
      title: 'About Us'
    }
  }
}
</script>

<style scoped>
.about {
  padding: 20px;
}
</style>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>

</style>