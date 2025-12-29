<template>
  <div class="login-container">
    <h1>登录页面</h1>
    <el-button type="primary" size="large" @click="login">点击登录</el-button>
  </div>
</template>

<script>
export default {
  name: 'Login',
  methods: {
    login() {
      this.$store.commit('login')
      this.$router.push('/')
    }
  }
}
</script>

<style scoped>
.login-container {
  text-align: center;
  padding: 100px 20px;
}

h1 {
  color: #333;
  margin-bottom: 30px;
}
</style>