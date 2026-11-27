<script setup>
import {onMounted, ref} from 'vue'
import {ElMessage} from 'element-plus'
import {Key, Lock, User} from '@element-plus/icons-vue'
import AuthorizeConfirm from "@/components/authorizeConfirm.vue/authorizeConfirm.vue";
import githubLogo from '@/assets/image/github.png'
import giteeLogo from '@/assets/image/gitee.png'
import qqLogo from '@/assets/image/qq.png'
import googleLogo from '@/assets/image/google.png'

const loading = ref(false)

const loginForm = ref({
  userAccount: '',
  password: '',
  clientId: '',
  code: '',
  remember: true
})

// 验证码信息
const captchaInfo = ref({
  key: "",
  image: "",
})
// 获取验证码
const getCode = () => {
  let params = {}
  $https("/open-api/oauth2/getCode", "get", params, 1, {}).then(res => {
    captchaInfo.value.image = res.data.data.image
    captchaInfo.value.key = res.data.data.key
  })
}

/**
 * 第三方登录列表
 */
const oauthList = ref([
  {
    type: 'google',
    name: 'GOOGLE',
    logo: googleLogo,
    class: 'google'
  },
  {
    type: 'github',
    name: 'GitHub',
    logo: githubLogo,
    class: 'github'
  },
  {
    type: 'gitee',
    name: 'Gitee',
    logo: giteeLogo,
    class: 'gitee'
  },
  {
    type: 'qq',
    name: 'QQ',
    logo: qqLogo,
    class: 'qq'
  }
])


/**
 * 三方登录
 */
const thirdLogin = (type) => {
  let params = {
  //   回调地址
    redirectUri: redirectUri.value,
    type: type,
    clientId: loginForm.value.clientId
  }
  $https("/open-api/oauth2/login/oauth2","post",params,2,{}).then( res=> {
    if (res.data.code === 200){
      window.location.href = res.data.data
    }else{
      ElMessage.error(res.data.msg)
    }
  })
}
// 授权code
const oauthKey = ref("");
// 登录
const handleLogin = async () => {
  if (!loginForm.value.userAccount) {
    ElMessage.warning('请输入账号')
    return
  }
  if (!loginForm.value.password) {
    ElMessage.warning('请输入密码')
    return
  }
  if (!loginForm.value.code) {
    ElMessage.warning('请输入验证码')
    return
  }
  if (!loginForm.value.clientId) {
    ElMessage.warning('请输入客户端id')
    return
  }

  loading.value = true
  let params = {
    ...loginForm.value
  }

  let headers = {
    "Captcha-Key": captchaInfo.value.key,
    "Captcha-Code": loginForm.value.code,
  }
  $https("/open-api/oauth2/oauth2Authorize", "post", params, 2, headers).then(res => {
    if (res.data.code === 200) {
      ElMessage.success('登录成功')
      visible.value = true
      oauthKey.value = res.data.data.oauthKey
      appInfo.value = res.data.data.openAppid
      $setStore({
        name: "userInfo",
        content: res.data.data
      })
    } else {
      ElMessage.error(res.data.msg)
    }
  }).finally(() => {
    getCode()
    loading.value = false
  })
}


// 授权弹窗
const visible = ref(false)
const appInfo = ref(null)


const scopes = [
  '获取你的昵称',
  '获取你的头像',
  '读取你的基础资料'
]

const handleConfirm = () => {
  console.log('确认授权')

  window.location.href = redirectUri.value + "?oauthKey=" + oauthKey.value
}

const handleCancel = () => {
  console.log('取消授权')
  $clearStore({
    name: "userInfo",
  });
}

// 用户登录状态
const userInfo = ref(null)
// 获取用户登录状态
const getUserLogin = () => {
  userInfo.value = $getStore({
    name: "userInfo",
  });
  if (userInfo.value) {
    oauthKey.value = userInfo.value.oauthKey
    appInfo.value = userInfo.value.openAppid
    visible.value = true
  }
}

const redirectUri = ref("")
onMounted(() => {
  getCode()
  getUserLogin()
  // 获取参数
  const params = new URLSearchParams(window.location.search)
  loginForm.value.clientId = params.get('type') || "moment"
  redirectUri.value = params.get('redirectUri') || "https://oauth2.chrelyonly.cn/"

//   判断是否存在旧的授权信息，如果存在就直接登陆了
})
</script>

<template>
  <div class="login-page">

    <!-- 背景模糊圆 -->
    <div class="blur blur1"></div>
    <div class="blur blur2"></div>

    <div class="login-container">

      <!-- 左侧 -->
      <div class="left-content">
        <div class="logo-box">
          🍓
        </div>

        <h1>莓莓用户授权中心</h1>

        <p>
          统一管理用户信息
        </p>

        <div class="tips">
          OAuth 2.0 Authorization Service
        </div>
      </div>

      <!-- 右侧登录 -->
      <div class="login-card">

        <div class="card-title">
          欢迎登录
        </div>

        <div class="card-desc">
          使用您的账号继续授权
        </div>

        <el-form
            :model="loginForm"
            @keyup.enter="handleLogin"
        >

          <el-form-item>
            <el-input
                v-model="loginForm.userAccount"
                placeholder="账号"
                size="large"
                clearable
            >
              <template #prefix>
                <el-icon>
                  <User/>
                </el-icon>
              </template>
            </el-input>
          </el-form-item>

          <el-form-item>
            <el-input
                v-model="loginForm.password"
                type="password"
                placeholder="密码"
                size="large"
                show-password
                clearable
            >
              <template #prefix>
                <el-icon>
                  <Lock/>
                </el-icon>
              </template>
            </el-input>
          </el-form-item>

          <el-form-item>
            <el-input v-model="loginForm.code" maxlength="6" placeholder="请输入验证码" prefix-icon="el-icon-sunny">
              <template #append>
                <el-image :src="captchaInfo.image" @click="getCode" style="height: 100%"></el-image>
              </template>
            </el-input>
          </el-form-item>
          <el-form-item>
            <el-input
                v-model="loginForm.clientId"
                placeholder="Client ID"
                disabled
                size="large"
                clearable
            >
              <template #prefix>
                <el-icon>
                  <Key/>
                </el-icon>
              </template>
            </el-input>
          </el-form-item>

          <div class="login-options">
            <el-checkbox v-model="loginForm.remember">
              记住登录
            </el-checkbox>

            <span class="forget-text">
              忘记密码
            </span>
          </div>

          <el-button
              type="primary"
              class="login-btn"
              size="large"
              :loading="loading"
              @click="handleLogin"
          >
            登录授权
          </el-button>

        </el-form>
        <!-- 第三方登录 -->
        <div class="oauth-login">

          <div class="oauth-divider">
            <span>第三方登录</span>
          </div>

          <div class="oauth-list">

            <div
                v-for="item in oauthList"
                :key="item.type"
                class="oauth-item"
                :class="item.class"
                @click="thirdLogin(item.type)"
            >

              <img
                  :src="item.logo"
                  class="oauth-logo"
                  alt=""
              />

              <span>
                {{ item.name }}
              </span>

            </div>

          </div>

        </div>
      </div>
    </div>
  </div>
  <authorizeConfirm
      v-model="visible"
      :loading="loading"
      :appInfo="appInfo"
      :scopes="scopes"
      @confirm="handleConfirm"
      @cancel="handleCancel"
  />
</template>

<style scoped>
/* 三方登录 */
.oauth-login {
  margin-top: 28px;
}

.oauth-divider {
  position: relative;
  text-align: center;
  margin-bottom: 22px;
}

.oauth-divider::before {
  content: '';

  position: absolute;
  top: 50%;
  left: 0;

  width: 100%;
  height: 1px;

  background: #f0f0f0;
}

.oauth-divider span {
  position: relative;

  background: #fff;

  padding: 0 14px;

  font-size: 13px;
  color: #999;
}

.oauth-list {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

.oauth-item {
  flex: 1;
  min-width: calc(50% - 6px);
  height: 42px;

  padding: 0 16px;

  border-radius: 12px;

  border: 1px solid #f3f3f3;

  background: #fff;

  display: inline-flex;
  align-items: center;
  justify-content: center;

  gap: 8px;

  cursor: pointer;

  transition: all .2s ease;

  font-size: 14px;

  color: #555;
  box-sizing: border-box;
}

.oauth-item:hover {
  transform: translateY(-1px);

  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
}

.oauth-logo {
  width: 18px;
  height: 18px;

  object-fit: contain;
}

/* 品牌 hover */
.github:hover {
  border-color: #24292e;
}

.gitee:hover {
  border-color: #c71d23;
}

.qq:hover {
  border-color: #12b7f5;
}

.login-page {
  width: 100%;
  min-height: 100vh;
  min-height: 100dvh;
  position: relative;
  overflow-x: hidden;
  overflow-y: auto;
  box-sizing: border-box;

  display: flex;
  justify-content: center;
  align-items: center;
  padding: 24px 16px;

  background: linear-gradient(
      135deg,
      #fff7fb 0%,
      #fff 45%,
      #fff5f7 100%
  );
}

/* 模糊背景 */
.blur {
  position: absolute;
  border-radius: 50%;
  filter: blur(90px);
  opacity: 0.45;
  pointer-events: none;
}

.blur1 {
  width: 320px;
  height: 320px;
  max-width: 80vw;
  max-height: 80vw;
  background: #ff9ecf;
  top: -60px;
  left: -80px;
}

.blur2 {
  width: 260px;
  height: 260px;
  max-width: 70vw;
  max-height: 70vw;
  background: #ffc8dd;
  bottom: -80px;
  right: -50px;
}

.login-container {
  width: 980px;
  max-width: 100%;

  background: rgba(255, 255, 255, 0.75);

  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);

  border: 1px solid rgba(255, 255, 255, 0.7);

  border-radius: 32px;

  box-shadow: 0 10px 40px rgba(255, 182, 193, 0.15);

  display: flex;

  overflow: hidden;

  z-index: 2;
  margin: auto;
}

/* 左边 */
.left-content {
  width: 48%;
  background: linear-gradient(
      180deg,
      #ffeff6 0%,
      #fff7fa 100%
  );

  display: flex;
  flex-direction: column;
  justify-content: center;

  padding: 60px;
}

.logo-box {
  width: 78px;
  height: 78px;

  border-radius: 24px;

  background: white;

  display: flex;
  justify-content: center;
  align-items: center;

  font-size: 36px;

  box-shadow: 0 10px 25px rgba(255, 105, 180, 0.12);

  margin-bottom: 28px;
}

.left-content h1 {
  margin: 0;

  font-size: 42px;
  font-weight: 700;

  color: #303133;

  line-height: 1.3;
}

.left-content p {
  margin-top: 18px;

  color: #909399;

  font-size: 16px;

  letter-spacing: 1px;
}

.tips {
  margin-top: 40px;

  display: inline-flex;

  width: fit-content;

  padding: 10px 18px;

  border-radius: 999px;

  background: rgba(255, 255, 255, 0.7);

  color: #d63384;

  font-size: 14px;
}

/* 登录卡片 */
.login-card {
  flex: 1;

  display: flex;
  flex-direction: column;
  justify-content: center;

  padding: 70px;
}

.card-title {
  font-size: 30px;
  font-weight: 700;

  color: #303133;

  margin-bottom: 10px;
}

.card-desc {
  color: #909399;

  margin-bottom: 35px;

  font-size: 14px;
}

:deep(.el-form-item) {
  margin-bottom: 22px;
}

:deep(.el-input__wrapper) {
  height: 52px;

  border-radius: 16px;

  background: #fafafa;

  box-shadow: none !important;

  border: 1px solid #f0f0f0;

  transition: all 0.25s ease;
}

:deep(.el-input__wrapper:hover) {
  border-color: #ff9ecf;
}

:deep(.el-input__wrapper.is-focus) {
  border-color: #ff6ba6;
  background: white;
}

:deep(.el-input-group__append) {
  padding: 0;
  background: #fafafa;
  border-top-right-radius: 16px;
  border-bottom-right-radius: 16px;
  overflow: hidden;
  border: 1px solid #f0f0f0;
  border-left: none;
}

:deep(.el-input-group__append .el-image) {
  height: 100%;
  min-width: 100px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}

:deep(.el-input__inner) {
  font-size: 15px;
}

.login-options {
  display: flex;
  justify-content: space-between;
  align-items: center;

  margin-bottom: 28px;

  font-size: 14px;
}

.forget-text {
  color: #ff6ba6;
  cursor: pointer;
}

.login-btn {
  width: 100%;
  height: 52px;

  border: none;

  border-radius: 16px;

  font-size: 16px;
  font-weight: 600;

  background: linear-gradient(
      135deg,
      #ff7eb3 0%,
      #ff5c8d 100%
  );

  box-shadow: 0 12px 24px rgba(255, 105, 180, 0.22);

  transition: all 0.25s ease;
}

.login-btn:hover {
  transform: translateY(-2px);
}

/* 响应式适配 */
@media screen and (max-width: 900px) {
  .login-container {
    width: 100%;
    max-width: 540px;
    height: auto;
    flex-direction: column;
    border-radius: 24px;
  }

  .left-content {
    width: 100%;
    padding: 36px 28px;
    align-items: center;
    text-align: center;
    box-sizing: border-box;
  }

  .logo-box {
    width: 64px;
    height: 64px;
    font-size: 30px;
    border-radius: 20px;
    margin-bottom: 18px;
  }

  .left-content h1 {
    font-size: 28px;
  }

  .left-content p {
    font-size: 14px;
    margin-top: 10px;
  }

  .tips {
    margin-top: 20px;
    padding: 8px 16px;
    font-size: 13px;
  }

  .login-card {
    padding: 36px 28px;
    box-sizing: border-box;
  }

  .card-title {
    font-size: 24px;
  }

  .card-desc {
    font-size: 13px;
    margin-bottom: 24px;
  }
}

@media screen and (max-width: 576px) {
  .login-page {
    padding: 16px 12px;
  }

  .login-container {
    border-radius: 20px;
    box-shadow: 0 6px 24px rgba(255, 182, 193, 0.2);
  }

  .left-content {
    padding: 24px 20px 16px;
  }

  .logo-box {
    width: 52px;
    height: 52px;
    font-size: 24px;
    border-radius: 16px;
    margin-bottom: 12px;
  }

  .left-content h1 {
    font-size: 22px;
  }

  .left-content p {
    font-size: 13px;
    margin-top: 6px;
  }

  .tips {
    margin-top: 12px;
    padding: 6px 12px;
    font-size: 12px;
  }

  .login-card {
    padding: 20px 16px;
  }

  .card-title {
    font-size: 20px;
    margin-bottom: 6px;
  }

  .card-desc {
    font-size: 12px;
    margin-bottom: 20px;
  }

  :deep(.el-form-item) {
    margin-bottom: 16px;
  }

  :deep(.el-input__wrapper) {
    height: 46px;
    border-radius: 14px;
  }

  :deep(.el-input__inner) {
    font-size: 14px;
  }

  .login-options {
    margin-bottom: 20px;
    font-size: 13px;
  }

  .login-btn {
    height: 46px;
    border-radius: 14px;
    font-size: 15px;
  }

  .oauth-login {
    margin-top: 20px;
  }

  .oauth-divider {
    margin-bottom: 16px;
  }

  .oauth-list {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 8px;
  }

  .oauth-item {
    height: 38px;
    padding: 0 10px;
    font-size: 13px;
    border-radius: 10px;
  }
}
</style>