<template>
  <section>
    <div class="container">
      <div id="scene">
        <!-- <div class="layer" data-depth-x="-0.5" data-depth-y="0.25">
          <img src="@/assets/images/moon.png" class="moon" />
        </div>
        <div class="layer" data-depth-x="0.15">
          <img src="@/assets/images/mountains02.png" />
        </div>
        <div class="layer" data-depth-x="0.25">
          <img src="@/assets/images/mountains01.png" />
        </div>
        <div class="layer" data-depth-x="-0.25">
          <img src="@/assets/images/road.png" />
        </div> -->
        <div class="layer" data-depth-x="1.5" data-depth-y="0.75">
          <img src="@/assets/images/moon.png" class="moon" />
        </div>
        <div class="layer" data-depth-x="0.25">
          <img src="@/assets/images/mountains01.png" />
        </div>
        <div class="layer" data-depth-x="0.15">
          <img src="@/assets/images/mountains02.png" />
        </div>
        <div class="layer" data-depth-x="0.0">
          <img src="@/assets/images/mountains03.png" />
        </div>
        <div class="layer" data-depth-x="-0.25">
          <img src="@/assets/images/mountains04.png" />
        </div>
        <div class="layer" data-depth-x="-0.21">
          <img src="@/assets/images/mountains05.png" />
        </div>
      </div>
    </div>
    <div class="login" :class="{ 'login-mobile': isMobile }">
      <el-form ref="loginForm" :model="loginForm" :rules="loginRules" class="login-form">
        <h2 style="margin-bottom: 1.5vw;">ACCESS POINT</h2>
        <el-form-item class="inputBox" prop="username">
          <label style="font-family: 'PressStart2P', monospace; font-size: 0.56vw; color: #7fcfc2; letter-spacing: 0.06vw;">USERNAME</label>
          <el-input
            class="input_in"
            v-model="loginForm.username"
            type="text"
            auto-complete="off"
            placeholder="账号"
          >
            <!-- <svg-icon slot="prefix" icon-class="user" class="el-input__icon input-icon" /> -->
          </el-input>
        </el-form-item>
        <el-form-item class="inputBox" prop="password">
          <label style="font-family: 'PressStart2P', monospace; font-size: 0.56vw; color: #7fcfc2; letter-spacing: 0.06vw;">PASSWORD</label>
          <el-input
            class="input_in"
            v-model="loginForm.password"
            type="password"
            auto-complete="off"
            placeholder="密码"
            @keyup.enter.native="handleSubmit"
          >
            <!-- <svg-icon slot="prefix" icon-class="password" class="el-input__icon input-icon" /> -->
          </el-input>
        </el-form-item>
        <el-form-item class="inputBox" prop="confirmPassword" v-if="isRegisterMode">
          <label style="font-family: 'PressStart2P', monospace; font-size: 0.56vw; color: #7fcfc2; letter-spacing: 0.06vw;">CONFIRM PASSWORD</label>
          <el-input
            class="input_in"
            v-model="loginForm.confirmPassword"
            type="password"
            auto-complete="off"
            placeholder="确认密码"
            @keyup.enter.native="handleSubmit"
          >
            <!-- <svg-icon slot="prefix" icon-class="password" class="el-input__icon input-icon" /> -->
          </el-input>
        </el-form-item>
        <el-form-item prop="code" v-if="captchaOnOff">
          <div style="display: flex;">
            <el-input
              v-model="loginForm.code"
              auto-complete="off"
              placeholder="验证码"
              style="width: 63%;"
              @keyup.enter.native="handleSubmit"
            >
              <!-- <svg-icon slot="prefix" icon-class="validCode" class="el-input__icon input-icon" /> -->
            </el-input>
            <div class="login-code">
              <img :src="codeUrl" @click="getCode" class="login-code-img"/>
            </div>
          </div>
        </el-form-item>
        <el-checkbox v-model="loginForm.rememberMe" style="margin:0 0 1.56vw 0;color: #ffffff">Remember me</el-checkbox>
        <el-form-item style="width:100%;">
          <el-button
            :loading="loading"
            size="medium"
            type="primary"
            style="width:100%;"
            class="new-login-btn"
            @click.native.prevent="handleLogin"
          >
            <span v-if="!loading">{{ isRegisterMode ? 'REGISTER' : 'ENTER' }}</span>
            <span v-else>{{ isRegisterMode ? 'REGISTERING...' : 'ENTERING...' }}</span>
          </el-button>
          <div style="float: right;" v-if="register">
            <a class="link-type" @click="toggleRegisterMode">{{ isRegisterMode ? 'SIGN IN' : 'SIGN UP' }}</a>
          </div>
        </el-form-item>
      </el-form>
      <!-- <h2>登录</h2>
      <div class="inputBox"><input type="text" placeholder="用户名" /></div>
      <div class="inputBox"><input type="password" placeholder="密码" /></div>
      <div class="inputBox">
        <input type="submit" value="登入" id="btn" />
      </div> -->
      <!-- <div class="group">
        <a href="#">忘记密码</a>
        <a href="#">注册</a>
      </div> -->
    </div>
  </section>
</template>

<script>
import { getCodeImg, register } from "@/api/login";
import Cookies from "js-cookie";
import { encrypt, decrypt } from '@/utils/jsencrypt'
import Parallax from 'parallax-js';

export default {
  name: "Login",
  data() {
    return {
      codeUrl: "",
      isMobile: false,
      loginForm: {
        username: "",
        password: "",
        confirmPassword: "",
        rememberMe: false,
        code: "",
        uuid: ""
      },
      loginRules: {
        username: [
          { required: true, trigger: "blur"}
        ],
        password: [
          { required: true, trigger: "blur"}
        ],
        confirmPassword: [
          { required: true, trigger: "blur"},
          { validator: this.validatePassword, trigger: "blur" }
        ],
        code: [{ required: true, trigger: "change"}]
      },
      loading: false,
      // 验证码开关
      captchaOnOff: true,
      // 注册开关
      register: true,
      // 注册模式
      isRegisterMode: false,
      redirect: undefined
    };
  },
  watch: {
    $route: {
      handler: function(route) {
        this.redirect = route.query && route.query.redirect;
      },
      immediate: true
    }
  },
  created() {
    this.getCode();
    this.getCookie();
  },

  mounted() {
    const scene = document.getElementById("scene");
    const parallax = new Parallax(scene);
    // 初始化检查屏幕尺寸
    this.checkScreenSize();
    // 添加窗口大小变化监听
    window.addEventListener('resize', this.checkScreenSize);
  },
  
  methods: {
    // 检查屏幕尺寸和宽高比
    checkScreenSize() {
      // 考虑移动设备或宽高比小于1的情况
      const aspectRatio = window.innerWidth / window.innerHeight;
      // 宽高比小于1.2或宽度小于768px时视为移动设备
      this.isMobile = aspectRatio < 1.2 || window.innerWidth < 768;
    },
        validatePassword(rule, value, callback) {
          if (value !== this.loginForm.password) {
            callback(new Error('两次输入密码不一致'));
          } else {
            callback();
          }
        },
    getCode() {
      getCodeImg().then(res => {
        this.captchaOnOff = res.captchaOnOff === undefined ? true : res.captchaOnOff;
        if (this.captchaOnOff) {
          this.codeUrl = "data:image/gif;base64," + res.img;
          this.loginForm.uuid = res.uuid;
        }
      });
    },
    toggleRegisterMode() {
      this.isRegisterMode = !this.isRegisterMode;
    },
    getCookie() {
      const username = Cookies.get("username");
      const password = Cookies.get("password");
      const rememberMe = Cookies.get('rememberMe')
      this.loginForm = {
        username: username === undefined ? this.loginForm.username : username,
        password: password === undefined ? this.loginForm.password : decrypt(password),
        rememberMe: rememberMe === undefined ? false : Boolean(rememberMe)
      };
    },
    handleLogin() {
      this.$refs.loginForm.validate(valid => {
        if (valid) {
          if (this.isRegisterMode) {
            this.handleRegister();
          } else {
            this.doLogin();
          }
        }
      });
    },
    doLogin() {
      this.loading = true;
      if (this.loginForm.rememberMe) {
        Cookies.set("username", this.loginForm.username, { expires: 30 });
        Cookies.set("password", encrypt(this.loginForm.password), { expires: 30 });
        Cookies.set('rememberMe', this.loginForm.rememberMe, { expires: 30 });
      } else {
        Cookies.remove("username");
        Cookies.remove("password");
        Cookies.remove('rememberMe');
      }
      this.$store.dispatch("Login", this.loginForm).then(() => {
        this.$router.push({ path: this.redirect || "/" }).catch(()=>{});
      }).catch(() => {
        this.loading = false;
        if (this.captchaOnOff) {
          this.getCode();
        }
      });
    },
    handleRegister() {
      this.loading = true;
      register(this.loginForm).then(() => {
        this.$message.success("注册成功，请登录");
        this.isRegisterMode = false;
        this.loading = false;
        if (this.captchaOnOff) {
          this.getCode();
        }
      }).catch(() => {
        this.loading = false;
        if (this.captchaOnOff) {
          this.getCode();
        }
      });
    }
  },
  beforeDestroy() {
    // 清理 parallax 实例
    const scene = document.getElementById("scene");
    if (scene) {
      scene.parallaxInstance = null;
    }
    // 移除窗口大小变化监听
    window.removeEventListener('resize', this.checkScreenSize);
  }
};
</script>

<style rel="stylesheet/scss" lang="scss" scoped>
@import "~@/assets/styles/font-poppins.scss";

@font-face {
  font-family: 'PressStart2P';
  src: url('~@/assets/fonts/PressStart2P-Regular.ttf') format('truetype');
  font-weight: normal;
  font-style: normal;
  font-display: swap;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Poppins", sans-serif;
}

// 添加媒体查询，确保在移动设备上字体大小合适
@media (max-aspect-ratio: 1.2/1), (max-width: 768px) {
  .login h2 {
    font-size: 4vw !important;
  }
  
  .login label {
    font-size: 3vw !important;
  }
  
  ::v-deep .el-form-item__content {
    line-height: 2;
  }
  
  ::v-deep .el-input__inner {
    height: 8vw !important;
    font-size: 4vw !important;
  }
  
  ::v-deep .el-button--primary {
    height: 10vw !important;
  }
  
  ::v-deep .el-button--primary span {
    font-size: 4vw !important;
  }
  
  ::v-deep .el-checkbox__label {
    font-size: 3vw !important;
  }
  
  ::v-deep .el-checkbox__inner {
    width: 5vw !important;
    height: 5vw !important;
  }
  
  .login-code {
    height: 8vw !important;
  }
  
  .login-code-img {
    height: 100% !important;
    width: auto !important;
  }
  
  .link-type {
    font-size: 3vw !important;
  }
}
section {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  height: 100vh;
  overflow: hidden;
}
.container {
  position: absolute;
  // left: -10%;
  width: 120%;
  height: 100vh;
  background: url("~@/assets/images/bg.png");
  filter: brightness(0.7);
}
.container #scene .layer {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100vh;
}
.container .layer img {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.container .layer img.moon {
  background-blend-mode: screen;
}
.login {
  position: absolute;
  right: 10vw;
  top: 50%;
  transform: translateY(-50%);
  width: 20vw;
  padding: 1.5vw 1.5vw;
  background: rgba(8, 20, 22, 0.6);
  backdrop-filter: blur(6px);
  border: 1px solid rgba(120, 220, 200, 0.25);
  box-shadow: 0 0 3vw rgba(120, 220, 200, 0.15),  inset 0 0 1vw rgba(0, 0, 0, 0.6);
}
/* 移动设备样式 */
.login.login-mobile {
  right: 0;
  width: 100vw;
  height: 100vh;
  top: 0;
  transform: none;
  padding: 5vw;
  border: none;
  box-shadow: none;
}
.login h2 {
  // margin: 0 0 0.5vw;
  text-align: center;
  font-family: 'Press Start 2P', monospace;
  font-size: 0.75vw;
  color: #9fe8dc;
  letter-spacing: 0.06vw;
  font-family: 'PressStart2P', monospace;
}

::v-deep .el-input__prefix {
  left: 0.6vw;
}

::v-deep .svg-icon {
  height: 3.5vw;
}

::v-deep .el-form-item__error {
  top: 3.2vw;
}

.login-code-img {
  height: 1.9vw;
  width: 5.7vw;
}

/* Element UI 组件自定义样式 */
::v-deep .el-form {
  width: 100%;
}

::v-deep .el-form-item {
  margin-bottom: 1vw;
}

::v-deep .el-form-item__content {
  line-height: normal;
}

/* 输入框样式 */
::v-deep .el-input__inner {
  width: 100%;
  height: 2vw;
  padding: 0.5vw;
  background: #0b1b1d;
  color: #dffaf5;
  font-family: monospace;
  font-size: 1vw;
  border: 0.1vw solid #2f5c5a;
  box-shadow:
    inset -0.1vw -0.1vw 0 #0a1517,
    inset 0.1vw 0.1vw 0 #3a7a74;
  caret-color: #7fffd4;
  border-radius: 0vw;
}

::v-deep .el-input__inner::placeholder {
  color: rgba(255, 255, 255, 0.5) !important;
}

::v-deep .el-input__inner:focus {
  outline: none;
  border-color: #7fffd4;
  box-shadow:
    inset -0.1vw -0.1vw 0 #0a1517,
    inset 0.1vw 0.1vw 0 #7fffd4,
    0 0 0.8vw rgba(127, 255, 212, 0.6);
}

/* 复选框样式 */
::v-deep .el-checkbox {
  color: #7fcfc2 !important;
  // margin: 0 0 1.56vw 0 !important;
  display: flex;
  align-items: center;
}

::v-deep .el-checkbox__label {
  font-family: 'PressStart2P', monospace !important;
  font-size: 0.56vw !important;
  color: #7fcfc2 !important;
  letter-spacing: 0.06vw !important;
}

::v-deep .el-checkbox__input {
  display: inline-block;
  line-height: 0.1vw;
  white-space: nowrap;
  vertical-align: middle;
  cursor: pointer;
  outline: none;
}

::v-deep .el-checkbox__inner {
  display: inline-block;
  position: relative;
  border: 0.1vw solid rgba(120, 220, 200, 0.5) !important;
  border-radius: 0;
  box-sizing: border-box;
  width: 1.25vw !important;
  height: 1.25vw !important;
  background-color: rgba(0, 0, 0, 0.2) !important;
  cursor: pointer;
  transition: all 0.3s;
}

::v-deep .el-checkbox__inner:hover {
  border-color: rgba(120, 220, 200, 0.8) !important;
  box-shadow: 0 0 0.3vw rgba(120, 220, 200, 0.3);
}

::v-deep .el-checkbox__input.is-checked .el-checkbox__inner {
  background-color: rgba(120, 220, 200, 0.3) !important;
  border-color: #7fcfc2 !important;
}

::v-deep .el-checkbox__input.is-checked + .el-checkbox__label {
  color: #7fcfc2 !important;
}

::v-deep .el-checkbox__inner::after {
  box-sizing: content-box;
  content: "";
  border: 0.15vw solid #7fcfc2 !important;
  border-left: 0;
  border-top: 0;
  height: 0.6vw !important;
  left: 0.4vw !important;
  position: absolute;
  top: 0.15vw !important;
  transform: rotate(45deg) scaleY(1);
  width: 0.3vw !important;
  transform-origin: center;
  transition: transform 0.15s ease-in 0.05s;
}

::v-deep .el-checkbox__input.is-indeterminate .el-checkbox__inner {
  background-color: rgba(120, 220, 200, 0.3) !important;
  border-color: #7fcfc2 !important;
}

::v-deep .el-checkbox__input.is-indeterminate .el-checkbox__inner::before {
  content: "";
  position: absolute;
  display: block;
  background-color: #7fcfc2 !important;
  height: 0.15vw !important;
  transform: scale(0.5);
  left: 0;
  right: 0;
  top: 50%;
  margin-top: -0.075vw !important;
}

::v-deep .el-checkbox__input.is-disabled .el-checkbox__inner {
  background-color: rgba(0, 0, 0, 0.1) !important;
  border-color: rgba(120, 220, 200, 0.2) !important;
  cursor: not-allowed;
}

::v-deep .el-checkbox__input.is-disabled.is-checked .el-checkbox__inner::after {
  border-color: rgba(120, 220, 200, 0.4) !important;
}

/* 按钮样式 */
::v-deep .el-button--primary {
  width: 100%;
  height: 2vw;
  margin-top: 8px;
  // padding: 12px 0;
  font-family: 'PressStart2P', monospace !important;
  font-size: 1vw;
  background: #2b6f6a;
  color: #eafffa;
  border: 1px solid #7fffd4;
  cursor: pointer;
  box-shadow:
    inset -1px -1px 0 #1a3f3c,
    inset 1px 1px 0 #7fffd4,
    0 0 10px rgba(127, 255, 212, 0.4);
}

::v-deep .el-button--primary span {
  font-family: 'PressStart2P', monospace !important;
  font-size: 0.8vw;
}

::v-deep .el-button--primary:hover {
  background: #3a8f87;
  box-shadow:
    inset -1px -1px 0 #1a3f3c,
    inset 1px 1px 0 #7fffd4,
    0 0 18px rgba(127, 255, 212, 0.7);
}

::v-deep .el-button--primary:active span {
  font-family: 'PressStart2P', monospace !important;
}

::v-deep .el-button--primary:active {
  width: 100%;
  margin-top: 8px;
  padding: 12px 0;
  font-family: 'PressStart2P', monospace !important;
  font-size: 10px;
  background: #2b6f6a;
  color: #eafffa;
  border: 1px solid #7fffd4;
  cursor: pointer;
  box-shadow:
    inset -1px -1px 0 #1a3f3c,
    inset 1px 1px 0 #7fffd4,
    0 0 10px rgba(127, 255, 212, 0.4);
}

/* 验证码输入框容器 */
.login-code {
  width: 37%;
  height: 3vw;
  margin-left: 1.25vw;
  cursor: pointer;
}

/* 链接样式 */
.link-type {
  // color: #7fcfc2;
  // font-family: 'Press Start 2P', monospace;
  font-size: 1.25vw;
  font-family: 'PressStart2P', monospace;
  font-size: 0.56vw;
  color: #7fcfc2;
  letter-spacing: 0.06vw;
}

.link-type:hover {
  color: #00b0ff;
  text-decoration: underline;
}

</style>























