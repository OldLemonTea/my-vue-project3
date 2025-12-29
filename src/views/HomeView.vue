<template>
  <div class="home-container">
    <!-- 状态1：已登录 -->
    <div v-if="isLogin" class="state-1">
      <h1>已经登录！</h1>
    </div>
    
    <!-- 状态2：未登录 -->
    <div v-else class="state-2">
      <h1>尚未登录，请前往登录 
        <router-link to="/login" class="login-link">Login</router-link>
      </h1>
    </div>
  </div>
</template>

<script>
export default {
  name: 'HomeView',
  computed: {
    isLogin() {
      return this.$store.state.isLogin
    }
  }
}
</script>

<style scoped>
.home-container {
  text-align: center;
  padding: 50px 20px;
}

h1 {
  color: #333;
  font-size: 24px;
  margin-bottom: 20px;
}

.login-link {
  color: #409EFF;
  text-decoration: none;
  font-weight: normal;
}

.login-link:hover {
  text-decoration: underline;
}
</style>