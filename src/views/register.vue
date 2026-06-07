<template>
    <div class="container">
        
        <div class="title">
            <div class="title-text">
                <h2>创建您的账户</h2>
            <p>请填写注册信息</p>
            </div>
            
        </div>
        <div class="form-container">
            <el-form label-position="top" :model="formData" :rules="rules" ref="submitFormRef" label-width="120px">
                   <el-form-item prop="username" label="请输入用户名">
                        <el-input v-model="formData.username" placeholder="请输入用户名" size="large"></el-input>
                   </el-form-item>
                   <el-form-item prop="email" label="请输入邮箱">
                        <el-input v-model="formData.email" placeholder="请输入邮箱" size="large"></el-input>
                   </el-form-item>
                   <el-form-item prop="nickname" label="请输入昵称">
                        <el-input v-model="formData.nickname" placeholder="请输入昵称(可选)" size="large"></el-input>
                   </el-form-item>
                   <el-form-item prop="phone" label="请输入手机号">
                        <el-input v-model="formData.phone" placeholder="请输入手机号(可选)" size="large"></el-input>
                   </el-form-item>
                   <el-form-item prop="password" label="请输入密码">
                        <el-input v-model="formData.password" placeholder="请输入密码" size="large" type="password" show-password></el-input>
                   </el-form-item>
                   <el-form-item prop="confirmPassword" label="请再次输入密码">
                        <el-input v-model="formData.confirmPassword" placeholder="请再次输入密码" size="large" type="password" show-password></el-input>
                   </el-form-item>
                   <el-form-item>
                        <el-button class="btn" type="primary" @click="submitForm(submitFormRef)">注册</el-button>
                   </el-form-item>
            </el-form>
        </div>
    </div>
</template>
<script setup>
import {ref,reactive} from 'vue'
import {register} from '@/api/frontend'
import {ElMessage} from 'element-plus'
import {useRouter} from 'vue-router'

const formData=reactive({
    "username": "",
    "email": "",
    "nickname": "",
    "phone": "",
    "password": "",
    "confirmPassword": "",
    "gender": 0,
    "userType": 1 //1为普通用户
})

const rules=reactive({
    username: [
        { required: true, message: '请输入用户名', trigger: 'blur' }
    ],
    email: [
        { required: true, message: '请输入邮箱', trigger: 'blur' }
    ],
    
    password: [
        { required: true, message: '请输入密码', trigger: 'blur' }
    ],
    confirmPassword: [
        { required: true, message: '请确认密码', trigger: 'blur' }
    ]
    
    
})

//表单提交
const router=useRouter()
const submitFormRef=ref(null)
const submitForm=async(formEl)=>{
   if(!formEl) return
   formEl.validate(async (valid)=>{
       register(formData).then(({data})=>{
        if(!data) {
            ElMessage.success('注册成功')
            router.push('/auth/login')
        }
        if(data.code==='BUSINESS_ERROR'){
            ElMessage.error(data.msg||'注册失败')
            
        }
       })
   })
}
</script>

<style scoped lang="scss">
.container {
    
    width: 384px;
    .flex-box {
        display: flex;
        align-items: center;
    }
    .title {
        margin-top: 20px;
        .title-text {
            text-align: center;
            h2 {
                font-size: 36px;
                margin-bottom: 10px;
            }
            p {
                font-size: 18px;
                color: #6b7280;
            }
        }
    }
    .form-container {
        margin-top: 30px;
        .btn {
            margin-top: 25px;
            width: 100%;
        }
        .footer {
            padding: 30px;
            text-align: center;
        }
    }
}
</style>