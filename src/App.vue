<template>
  <div id="app">
    <div class="navbar">
      <router-link to="/" class="nav-item">Home</router-link>
      <span class="nav-separator">|</span>
      <router-link to="/about" class="nav-item">About</router-link>
      <span class="nav-separator">|</span>
      <template v-if="!isLogin">
        <router-link to="/login" class="nav-item">Login</router-link>
      </template>
      <template v-else>
        <a href="#" class="nav-item" @click.prevent="logout">Logout</a>
      </template>
    </div>
    
    <router-view/>
  </div>
</template>

<script>
export default {
  name: 'App',
  computed: {
    isLogin() {
      return this.$store.state.isLogin
    }
  },
  methods: {
    logout() {
      this.$store.commit('logout')
    }
  }
}
</script>

<style scoped>
.navbar {
  padding: 20px;
  text-align: center;
  border-bottom: 1px solid #eee;
  margin-bottom: 20px;
}

.nav-item {
  color: #333;
  text-decoration: none;
  font-size: 16px;
  padding: 0 10px;
}

.nav-item:hover {
  color: #409EFF;
}

.nav-separator {
  color: #ccc;
  padding: 0 5px;
}

a.nav-item {
  cursor: pointer;
}
</style>