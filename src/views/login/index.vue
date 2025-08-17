<template>
  <div class="login-container">
    <el-form
      ref="loginForm"
      :model="loginForm"
      :rules="loginRules"
      class="login-form"
      auto-complete="on"
      label-position="left"
    >
      <div class="title-container">
        <h3 class="title">Login Form</h3>
      </div>

      <el-form-item prop="username">
        <el-icon><User /></el-icon>
        <el-input
          ref="username"
          v-model="loginForm.username"
          placeholder="Username"
          name="username"
          type="text"
          tabindex="1"
          auto-complete="on"
        />
      </el-form-item>

      <el-form-item prop="password">
        <el-icon><Lock /></el-icon>
        <el-input
          :key="passwordType"
          ref="password"
          v-model="loginForm.password"
          :type="passwordType"
          placeholder="Password"
          name="password"
          tabindex="2"
          auto-complete="on"
          show-password
          @keyup.enter="handleLogin"
        />

      </el-form-item>

      <el-button
        :loading="loading"
        type="primary"
        style="width: 100%; margin-bottom: 30px"
        @click.prevent="handleLogin"
      >Login</el-button>

      <div class="tips">
        <span style="margin-right: 20px">username: admin</span>
        <span> password: any</span>
      </div>
    </el-form>
  </div>
</template>

<script>
import { validUsername } from '@/utils/validate'
// import { setToken } from '@/utils/auth' // get token from cookie

export default {
  name: 'Login',
  data() {
    const validateUsername = (rule, value, callback) => {
      if (!validUsername(value)) {
        callback(new Error('Please enter the correct user name'))
      } else {
        callback()
      }
    }
    const validatePassword = (rule, value, callback) => {
      if (value.length < 6) {
        callback(new Error('The password can not be less than 6 digits'))
      } else {
        callback()
      }
    }
    return {
      loginForm: {
        username: 'admin',
        password: '111111'
      },
      loginRules: {
        username: [
          { required: true, trigger: 'blur', validator: validateUsername }
        ],
        password: [
          { required: true, trigger: 'blur', validator: validatePassword }
        ]
      },
      loading: false,
      passwordType: 'password',
      redirect: undefined
    }
  },
  watch: {
    $route: {
      deep: true,

      handler: function(route) {
        this.redirect = route.query && route.query.redirect
      },

      immediate: true
    }
  },
  methods: {

    handleLogin() {
      // setToken('fake-token')
      this.$router.push({ path: this.redirect || '/' })
      this.$refs.loginForm.validate((valid) => {
        if (valid) {
          this.loading = true
          this.$store
            .dispatch('user/login', this.loginForm)
            .then(() => {
              this.$router.push({ path: this.redirect || '/' })
              this.loading = false
            })
            .catch(() => {
              this.loading = false
            })
        } else {
          console.log('error submit!!')
          return false
        }
      })
    }
  }
}
</script>

<style lang="scss" scoped>
$bg: #2d3a4b;
$dark_gray: #889aa4;
$light_gray: #eee;

.login-container {
  min-height: 100vh;
  width: 100vw;
  background-color: $bg;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.login-form {
  width: 400px;
  max-width: 100%;
  padding: 40px 35px 30px;
  background: rgba(0, 0, 0, 0.08);
  border-radius: 8px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.2);
  position: relative;
}

.title-container .title {
  font-size: 26px;
  color: $light_gray;
  margin: 0px auto 40px auto;
  text-align: center;
  font-weight: bold;
}

.el-form-item {
  display: flex;
  align-items: center;
  margin-bottom: 24px;
  background: transparent;
  border-radius: 5px;
  padding: 0 12px;
  position: relative;
}

.el-icon {
  margin-right: 8px;
  color: $dark_gray;
  font-size: 20px;
}

.el-input {
  flex: 1;
  background: transparent;

  .el-input__wrapper {
    background: transparent !important;
    box-shadow: none !important;
    border: none !important;
    padding: 0 !important;
    min-height: 40px;
    height: 40px;
    display: flex;
    align-items: center;
  }

  input {
    background: transparent !important;
    color: $light_gray !important;
    border: none !important;
    padding-left: 0 !important;
    font-size: 16px !important;
    height: 40px !important;
    line-height: 40px !important;
    box-shadow: none !important;
  }
}

.show-pwd {
  position: absolute;
  right: 10px;
  top: 50%;
  transform: translateY(-40%);
  font-size: 18px;
  color: $dark_gray;
  cursor: pointer;
  user-select: none;
}

.tips {
  font-size: 14px;
  color: #fff;
  margin-bottom: 10px;
  text-align: center;
}
</style>
