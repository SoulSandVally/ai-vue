<template>
    <div class="container">
        <div class="back-home">
            <router-link to="/">
            <el-icon style="color: #000;"><Back /></el-icon>
            <span style="color: #000;">返回首页</span>
            </router-link>
        </div>
        <div class="title">
            <div class="title-text">
                <h2>登录您的账户</h2>
                <p>请登录您的账户以继续</p>
            </div>
        </div>
        <div class="form-container">
            <!-- 登录表单 -->
            <el-form ref="ruleFormRef" :model="formData" :rules="rules" label-position="top">
                <el-form-item label="用户名或邮箱" size="large" prop="username">
                    <el-input v-model="formData.username" placeholder="请输入用户名" />
                </el-form-item>
                <el-form-item label="密码" prop="password">
                    <el-input v-model="formData.password" size="large" placeholder="请输入密码" type="password" show-password />
                </el-form-item>
                <!-- 登录按钮 -->
                <el-button class="btn" type="primary" size="large" @click="submitForm(ruleFormRef)">登录</el-button>
            </el-form>
            <div class="footer">
                <p>还没有账户？<router-link to="/auth/register">去注册</router-link></p>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import { login } from '@/api/admin'
import { useRouter } from 'vue-router'

const ruleFormRef = ref()
// 登录表单数据
const formData = reactive({
    username: '',
    password: ''
})
// 登录表单验证规则
const rules = ref({
    username: [
        { required: true, message: '请输入用户名', trigger: 'blur' }
    ],
    password: [
        { required: true, message: '请输入密码', trigger: 'blur' }
    ]
})
const router = useRouter()
// 提交登录表单
const submitForm = async (formEl) => {
    if (!formEl) return
    await formEl.validate((valid, fields) => {
        if (valid) {
            login(formData).then(data => {
                //判断token是否存在
                if(!data.token){
                    return ElMessage.error('登录失败')
                }
                //登录成功，将token存储到localStorage
                localStorage.setItem('token', data.token)
                localStorage.setItem('userInfo', JSON.stringify(data.userInfo))
                //根据用户角色跳转到不同的页面
                if(data.userInfo.userType === 2){
                    router.push({ path: '/back/dashboard' })
                }else{
                    router.push({ path: '/' })
                }
            })
        }
    })
}

</script>



<style scoped lang="scss">
.container {
    display: flex;
    flex-direction: column;
    width: 460px;
    height: 500px;
    background: #fff;
    border-radius: 20px;
    padding: 40px 30px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
    .back-home {
        display: flex;
        justify-content: flex-start;
        align-items: center;
        margin-bottom: 20px;
        font-size: 16px;
        color: #999;
        cursor: pointer;
        &:hover {
            color: #666;
        }
    }
    .title {
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        margin-bottom: 30px;
        .title-text {
            text-align: center;
            h2 {
                margin-bottom: 10px;
                font-size: 24px;
                font-weight: bold;
                color: #333;
            }
            p {
                font-size: 16px;
                color: #999;
            }
        }
    }
    .form-container {
        .btn {
            margin-top: 20px;
            width: 100%;
        }
        .footer {
            margin-top: 20px;
            font-size: 16px;
            color: #999;
            text-align: center;
        }
    }
}
</style>
