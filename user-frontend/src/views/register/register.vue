<template>
  <div class="register-container">
    <div class="register-background">
      <div class="background-overlay"></div>
    </div>

    <div class="register-card">
      <div class="card-header">
        <img src="../../assets/image/new-logo.svg" class="logo">
        <h1 class="register-title">创建账户</h1>
        <p class="register-subtitle">加入我们，开始探索世界</p>
      </div>

      <div class="card-body">
        <el-form class="register-form">
          <el-input
              prefix-icon="el-icon-user"
              v-model="loginAccount"
              placeholder="请输入登录账号"
              class="custom-input"
          ></el-input>

          <el-input
              prefix-icon="el-icon-lock"
              type="password"
              v-model="password"
              placeholder="请输入用户密码"
              class="custom-input"
              show-password
          ></el-input>

          <el-input
              prefix-icon="el-icon-s-custom"
              v-model="userName"
              placeholder="请输入用户名"
              class="custom-input"
          ></el-input>

          <el-input
              prefix-icon="el-icon-message"
              v-model="email"
              placeholder="请输入邮箱"
              class="custom-input"
          ></el-input>

          <el-input
              prefix-icon="el-icon-mobile-phone"
              v-model="tel"
              placeholder="请输入联系电话"
              class="custom-input"
          ></el-input>

          <div class="button-group">
            <el-button
                class="register-submit-btn"
                @click="saveUser"
            >
              注册
            </el-button>

            <el-button
                class="login-redirect-btn"
                @click="toLogin"
            >
              已有账号？去登录
            </el-button>
          </div>
        </el-form>
      </div>
    </div>
  </div>
</template>

<script>
import {saveUser} from '../../api/api'
export default {
  data() {
    return{
      loginAccount: "",
      password: "",
      userName: "",
      type: "1",
      email: "",
      tel: "",
    }
  },
  methods: {
    toLogin() {
      this.$router.push("/login")
    },
    saveUser() {
      if(!this.loginAccount) {
        this.$message({
          message: '请输入登录账号',
          type: 'warning'
        });
        return;
      }
      if(!this.password) {
        this.$message({
          message: '请输入密码',
          type: 'warning'
        });
        return;
      }
      if(!this.userName) {
        this.$message({
          message: '请输入用户名',
          type: 'warning'
        });
        return;
      }
      if(!this.email) {
        this.$message({
          message: '请输入邮箱',
          type: 'warning'
        });
        return;
      }
      var regex = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/; // 邮箱正则表达式
      if (!regex.test(this.email)) {
        this.$message({
          message: '请输入正确的邮箱格式',
          type: 'warning'
        });
        return;
      }
      if(!this.tel) {
        this.$message({
          message: '请输入联系方式',
          type: 'warning'
        });
        return;
      }
      var param = {
        loginAccount: this.loginAccount,
        password: this.password,
        userName: this.userName,
        email: this.email,
        tel: this.tel,
        userType: 1,
      }
      saveUser(param).then(res => {
        if (res.code == 1000) {
          if (this.type == 2) {
            this.$message({
              message: '正在审核，审核完成后会将结果发送到您的邮箱，请注意查收',
              type: 'success'
            });
          } else {
            this.$message({
              message: '注册成功',
              type: 'success'
            });
          }
          var that = this
          setTimeout(function() {
            that.$router.push("/login")
          },500)
        } else {
          this.$message({
            message: res.message,
            type: 'warning'
          });
        }
      })
    }
  },
  created() {

  },
  mounted() {

  }
}
</script>

<style scoped>
.register-container {
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
  font-family: 'PingFang SC', 'Microsoft YaHei', sans-serif;
}

.register-background {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: transparent; /* 设为透明，避免遮挡背景图 */
  z-index: -2;
}

.background-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: url("../../assets/image/6.png") center/cover no-repeat;
  /* 2. 提高透明度（原 opacity: 0.1 改为 1 完全不透明，可根据需求微调，如 0.9） */
  opacity: 1;
  /* 3. 保持层级在登录卡片之下，避免遮挡内容 */
  z-index: -1;
}

.register-card {
  width: 420px;
  background: rgba(255, 255, 255, 0.95); /* 保持白色背景透明度，确保内容清晰 */
  border-radius: 12px; /* 保留圆角，避免尖锐感 */
  /* 1. 移除白色描边：删除原 border 属性 */
  /* 2. 优化阴影：用「多层阴影叠加」增强层次感（外层柔色阴影+内层深色阴影） */
  box-shadow:
      0 8px 20px rgba(0, 0, 0, 0.08), /* 外层浅阴影：营造“悬浮感”，弱化生硬边缘 */
      0 2px 8px rgba(0, 0, 0, 0.05);   /* 内层浅阴影：增强窗口立体感，不刺眼 */
  overflow: hidden;
  backdrop-filter: blur(10px); /* 保留毛玻璃效果，与背景融合更自然 */
  transition: all 0.3s ease; /* 保留过渡动画，hover 效果更流畅 */
}

.register-card:hover {
  transform: translateY(-5px); /* 保持原有上浮效果，增强交互感 */
  /* hover 时加深阴影，突出“激活”状态，与静态阴影形成对比 */
  box-shadow:
      0 12px 28px rgba(0, 0, 0, 0.12), /* 外层阴影加深+扩大 */
      0 4px 12px rgba(0, 0, 0, 0.07);  /* 内层阴影加深，立体感更强 */
}

.card-header {
  padding: 30px 30px 20px;
  text-align: center;
  background: linear-gradient(135deg, #63c6d8 0%, #7191cd 100%);
  color: white;
}

.logo {
  width: 60px;
  margin-bottom: 15px;
}

.register-title {
  font-size: 24px;
  font-weight: 600;
  margin-bottom: 8px;
}

.register-subtitle {
  font-size: 14px;
  opacity: 0.9;
  margin: 0;
}

.card-body {
  padding: 25px 35px 35px;
}

.register-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-top: 15px;
}

.button-group {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-top: 10px;
}

.register-submit-btn {
  background: linear-gradient(135deg, #63c6d8 0%, #7191cd 100%);
  border: none;
  color: white;
  height: 44px;
  font-size: 16px;
  font-weight: 500;
  border-radius: 8px;
  transition: all 0.3s;
}

.register-submit-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(245, 87, 108, 0.4);
}

.login-redirect-btn {
  background: transparent;
  color: #63c6d8;
  border: 1px solid #63c6d8;
  height: 44px;
  font-weight: 500;
  border-radius: 8px;
  transition: all 0.3s;
}

.login-redirect-btn:hover {
  background: rgba(245, 87, 108, 0.1);
  transform: translateY(-2px);
}

/* 输入框样式 */
::v-deep .custom-input .el-input__inner {
  height: 46px;
  border-radius: 8px;
  border: 1px solid #dcdfe6;
  padding-left: 40px;
  font-size: 15px;
  transition: all 0.3s;
}

::v-deep .custom-input .el-input__inner:focus {
  border-color: #63c6d8;
  box-shadow: 0 0 0 2px rgba(245, 87, 108, 0.2);
}

::v-deep .custom-input .el-input__icon {
  color: #63c6d8;
  font-size: 18px;
}

@media (max-width: 768px) {
  .register-card {
    width: 85%;
    max-width: 400px;
  }

  .card-header, .card-body {
    padding: 20px;
  }
}
</style>