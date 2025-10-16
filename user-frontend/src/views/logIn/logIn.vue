<template>
  <div class="login-container">
    <div class="login-background">
      <div class="background-overlay"></div>
    </div>

    <div class="login-card">
      <div class="card-header">
        <h1 class="system-title">旅游信息推荐系统</h1>
        <p class="system-subtitle">探索世界，从一次登录开始</p>
      </div>

      <div class="card-body">
        <el-form :model="loginForm" :rules="rules" ref="loginForm" class="login-form">
          <el-form-item prop="loginAccount">
            <el-input
                prefix-icon="el-icon-user"
                v-model="loginAccount"
                placeholder="请输入登录账号"
                size="large"
                class="custom-input"
            ></el-input>
          </el-form-item>

          <el-form-item prop="password">
            <el-input
                prefix-icon="el-icon-lock"
                type="password"
                v-model="password"
                placeholder="请输入用户密码"
                size="large"
                class="custom-input"
                show-password
            ></el-input>
          </el-form-item>

          <div class="button-group">
            <el-button
                class="login-btn"
                type="primary"
                @click="login"
                size="large"
            >
              登 录
            </el-button>
            <el-button
                class="register-btn"
                @click="toRegister"
                size="large"
            >
              注 册
            </el-button>
          </div>
        </el-form>
      </div>
    </div>

    <el-dialog
        title="用户注册"
        :visible.sync="dialogVisible"
        width="500px"
        :before-close="handleClose"
        custom-class="custom-dialog"
    >
      <div class="register-form">
        <el-form :model="registerForm" :rules="registerRules" ref="registerForm">
          <el-form-item prop="loginAccount">
            <el-input
                prefix-icon="el-icon-user"
                v-model="loginAccount"
                placeholder="请输入登录账号"
                class="dialog-input"
            ></el-input>
          </el-form-item>

          <el-form-item prop="password">
            <el-input
                prefix-icon="el-icon-lock"
                type="password"
                v-model="password"
                placeholder="请输入用户密码"
                class="dialog-input"
                show-password
            ></el-input>
          </el-form-item>

          <el-form-item prop="userName">
            <el-input
                prefix-icon="el-icon-s-custom"
                v-model="userName"
                placeholder="请输入用户名"
                class="dialog-input"
            ></el-input>
          </el-form-item>

          <el-form-item prop="email">
            <el-input
                prefix-icon="el-icon-message"
                v-model="email"
                placeholder="请输入邮箱"
                class="dialog-input"
            ></el-input>
          </el-form-item>

          <el-form-item prop="tel">
            <el-input
                prefix-icon="el-icon-mobile-phone"
                v-model="tel"
                placeholder="请输入联系电话"
                class="dialog-input"
            ></el-input>
          </el-form-item>
        </el-form>
      </div>

      <span slot="footer" class="dialog-footer">
        <el-button @click="dialogVisible = false" size="medium">取 消</el-button>
        <el-button type="primary" @click="saveUser" size="medium">提 交</el-button>
      </span>
    </el-dialog>
  </div>
</template>

<script>
import {login, getUser, saveUser} from '../../api/api'
export default {
  data() {
    return{
      loginAccount: "",
      password: "",
      userName: "",
      type: "1",
      email: "",
      tel: "",
      dialogVisible: false,
      loginForm: {
        loginAccount: "",
        password: ""
      },
      registerForm: {
        loginAccount: "",
        password: "",
        userName: "",
        email: "",
        tel: ""
      },
      rules: {
        loginAccount: [
          { required: true, message: '请输入登录账号', trigger: 'blur' }
        ],
        password: [
          { required: true, message: '请输入密码', trigger: 'blur' }
        ]
      },
      registerRules: {
        loginAccount: [
          { required: true, message: '请输入登录账号', trigger: 'blur' }
        ],
        password: [
          { required: true, message: '请输入密码', trigger: 'blur' }
        ],
        userName: [
          { required: true, message: '请输入用户名', trigger: 'blur' }
        ],
        email: [
          { required: true, message: '请输入邮箱', trigger: 'blur' },
          { type: 'email', message: '请输入正确的邮箱地址', trigger: ['blur', 'change'] }
        ],
        tel: [
          { required: true, message: '请输入联系电话', trigger: 'blur' },
          { pattern: /^1[3-9]\d{9}$/, message: '请输入正确的手机号码', trigger: 'blur' }
        ]
      }
    }
  },
  methods: {
    handleClose(done) {
      this.$confirm('确认关闭？')
          .then(_ => {
            done();
          })
          .catch(_ => {});
    },
    toLogin() {
      this.dialogVisible=false;
    },
    saveUser() {
      this.$refs.registerForm.validate((valid) => {
        if (valid) {
          this.submitRegister();
        } else {
          return false;
        }
      });
    },

    submitRegister() {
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
            this.dialogVisible=false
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
    },
    toRegister() {
      window.location.href = 'http://127.0.0.1:3001/register';
    },
    login() {
      this.$refs.loginForm.validate((valid) => {
        if (valid) {
          this.submitLogin();
        } else {
          return false;
        }
      });
    },

    submitLogin() {
      var params = {
        loginAccount: this.loginAccount,
        password: this.password,
        clientType: "user"
      }
      login(params).then(res => {
        if(res.code == 1000) {
          this.$message({
            message: '登录成功',
            type: 'success'
          });
          var that = this
          var token = res.data.token
          window.localStorage.setItem("user_token",token)
          this.getUserInfo()
          setTimeout(function() {
            that.$router.push("/")
          },500)
        } else {
          this.$message.error(res.message);
        }
      })
    },
    getUserInfo() {
      getUser().then(res => {
        if(res.code == 1000) {
          window.localStorage.setItem("user_info",JSON.stringify(res.data))
          // 将用户信息同步到Vuex store
          this.$store.commit('SET_USER', res.data)
        }
      })
    },
  },
  created() {
  },
  mounted() {
    // 在挂载时同步表单数据
    this.loginForm.loginAccount = this.loginAccount;
    this.loginForm.password = this.password;

    this.registerForm.loginAccount = this.loginAccount;
    this.registerForm.password = this.password;
    this.registerForm.userName = this.userName;
    this.registerForm.email = this.email;
    this.registerForm.tel = this.tel;
  },
  watch: {
    // 双向绑定loginForm和原始变量
    'loginAccount': function(val) {
      this.loginForm.loginAccount = val;
    },
    'password': function(val) {
      this.loginForm.password = val;
    },
    'loginForm.loginAccount': function(val) {
      this.loginAccount = val;
    },
    'loginForm.password': function(val) {
      this.password = val;
    },

    // 双向绑定registerForm和原始变量
    'registerForm.loginAccount': function(val) {
      this.loginAccount = val;
    },
    'registerForm.password': function(val) {
      this.password = val;
    },
    'registerForm.userName': function(val) {
      this.userName = val;
    },
    'registerForm.email': function(val) {
      this.email = val;
    },
    'registerForm.tel': function(val) {
      this.tel = val;
    }
  }
}
</script>

<style scoped>
.login-container {
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
  font-family: 'PingFang SC', 'Microsoft YaHei', sans-serif;
}

/* 背景容器：去掉浅蓝色渐变，仅作为背景图的父容器 */
.login-background {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  /* 1. 移除浅蓝色渐变背景（原 background-image: linear-gradient(...) ） */
  background: transparent; /* 设为透明，避免遮挡背景图 */
  z-index: -2;
}

/* 背景图层：提高透明度+调整层级，让背景图清晰显示 */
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

.login-card {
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

/* 3. 优化 hover 状态：上浮+强化阴影，层次感更明显 */
.login-card:hover {
  transform: translateY(-5px); /* 保持原有上浮效果，增强交互感 */
  /* hover 时加深阴影，突出“激活”状态，与静态阴影形成对比 */
  box-shadow:
      0 12px 28px rgba(0, 0, 0, 0.12), /* 外层阴影加深+扩大 */
      0 4px 12px rgba(0, 0, 0, 0.07);  /* 内层阴影加深，立体感更强 */
}

.card-header {
  padding: 35px 35px 20px;
  text-align: center;
  background: linear-gradient(135deg, #63c6d8 0%, #7191cd 100%);
  color: white;
}

.system-title {
  font-size: 26px;
  font-weight: 600;
  margin-bottom: 8px;
  letter-spacing: 1px;
}

.system-subtitle {
  font-size: 14px;
  opacity: 0.9;
  margin: 0;
}

.card-body {
  padding: 30px 35px 40px;
}

.login-form {
  margin-top: 20px;
}

.button-group {
  display: flex;
  justify-content: space-between;
  margin-top: 30px;
  gap: 15px;
}

.login-btn {
  flex: 1;
  background: linear-gradient(135deg, #7191cd 0%, #63c6d8 100%);
  border: none;
  height: 44px;
  font-weight: 500;
  letter-spacing: 1px;
  transition: all 0.3s;
}

.login-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(37, 117, 252, 0.4);
}

.register-btn {
  flex: 1;
  background: transparent;
  color: #2575fc;
  border: 1px solid #2575fc;
  height: 44px;
  font-weight: 500;
  letter-spacing: 1px;
  transition: all 0.3s;
}

.register-btn:hover {
  background: rgba(37, 117, 252, 0.1);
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
  border-color: #2575fc;
  box-shadow: 0 0 0 2px rgba(37, 117, 252, 0.2);
}

::v-deep .custom-input .el-input__icon {
  color: #7191cd;
  font-size: 18px;
}

/* 对话框样式 */
::v-deep .custom-dialog {
  border-radius: 12px;
  overflow: hidden;
}

::v-deep .custom-dialog .el-dialog__header {
  background: linear-gradient(135deg, #63c6d8 0%, #7191cd 100%);
  padding: 15px 20px;
}

::v-deep .custom-dialog .el-dialog__title {
  color: white;
  font-weight: 500;
}

::v-deep .custom-dialog .el-dialog__headerbtn {
  top: 15px;
}

::v-deep .custom-dialog .el-dialog__headerbtn .el-dialog__close {
  color: white;
}

::v-deep .custom-dialog .el-dialog__body {
  padding: 25px 30px;
}

::v-deep .custom-dialog .el-dialog__footer {
  padding: 15px 30px 25px;
  border-top: 1px solid #ebeef5;
}

.register-form {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

::v-deep .dialog-input .el-input__inner {
  height: 42px;
  border-radius: 6px;
  padding-left: 40px;
}

::v-deep .dialog-input .el-input__icon {
  color: #7191cd;
}

@media (max-width: 768px) {
  .login-card {
    width: 85%;
    max-width: 400px;
  }

  .card-header, .card-body {
    padding: 25px;
  }
}
</style>