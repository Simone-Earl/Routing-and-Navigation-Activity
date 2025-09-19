<template>
  <div class="contact">
    <h1>{{ title }}</h1>
    <p>If you’d like to reach us, please send an email to: <b>vue@app.com</b></p>
    <form>
      <div>
        <label>Name:</label>
        <input type="text" placeholder="Enter your name" />
      </div>
      <div>
        <label>Message:</label>
        <textarea placeholder="Enter your message"></textarea>
      </div>
      <button type="submit">Send</button>
    </form>
  </div>
</template>

<script>
export default {
  name: 'contact',
  data() {
    return {
      title: 'Contact Us'
    }
  }
}
</script>

<style scoped>
.contact {
  padding: 20px;
}
.contact form {
  margin-top: 15px;
}
.contact input, .contact textarea {
  width: 100%;
  margin-bottom: 10px;
}
</style>
<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
</style>