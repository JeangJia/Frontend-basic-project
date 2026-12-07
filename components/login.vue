<script setup lang="ts">
import { useUserDataStore } from '@/stores/userData'
import { ElMessage } from 'element-plus'
import { computed, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const userStore = useUserDataStore()
const router = useRouter()
const route = useRoute()

const isLogin = ref(true)
const username = ref('')
const password = ref('')
const passwordSecond = ref('')

const leftTransform = computed(() => (isLogin.value ? 'translateX(0)' : 'translateX(480px)'))
const rightTransform = computed(() => (isLogin.value ? 'translateX(0)' : 'translateX(-320px)'))

/** 校验输入,没问题返回 null,有问题返回提示文案 */
function validate(): string | null {
    const name = username.value.trim()
    const pwd = password.value.trim()

    if (!name) return '请输入用户名!'
    if (name.length < 3) return '用户名至少 3 个字符!'
    if (!pwd) return '请输入密码!'
    if (pwd.length < 6) return '密码至少 6 位!'
    if (!isLogin.value && pwd !== passwordSecond.value.trim()) return '两次密码不一致!'

    return null
}

function toggleMode() {
    isLogin.value = !isLogin.value
    username.value = ''
    password.value = ''
    passwordSecond.value = ''
}

/** 登录 / 注册共用一个提交入口,回车和按钮都走这里 */
function submit() {
    const message = validate()
    if (message) {
        ElMessage.error(message)
        return
    }

    const name = username.value.trim()
    const pwd = password.value.trim()

    if (isLogin.value) {
        if (!userStore.login(name, pwd)) {
            ElMessage.error('用户名或密码错误!')
            return
        }
        ElMessage.success('登录成功!')
        username.value = ''
        password.value = ''
        // 从守卫跳过来时带了 redirect,登录后回到原来想去的页面
        const redirect = typeof route.query.redirect === 'string' ? route.query.redirect : '/home'
        router.replace(redirect)
        return
    }

    if (!userStore.register(name, pwd)) {
        ElMessage.error('用户名已存在!')
        return
    }
    // 注册成功:清掉密码,保留用户名,切回登录态
    password.value = ''
    passwordSecond.value = ''
    isLogin.value = true
    ElMessage.success('注册成功, 请登录!')
}
</script>

<template>
    <div class="box">
        <div class="left" :style="{ transform: leftTransform }">
            <div v-if="isLogin" class="panel-content">
                <h2>Welcome Back!</h2>
                <p>Please login to continue.</p>
                <button @click="toggleMode">Register</button>
            </div>
            <div v-else class="panel-content">
                <h2>Hello Friend!</h2>
                <p>注册一个账号,开始使用吧!</p>
                <button @click="toggleMode">Login</button>
            </div>
        </div>
        <div class="right" :style="{ transform: rightTransform }">
            <div class="form-panel">
                <h2>{{ isLogin ? '登录账号' : '创建账号' }}</h2>

                <div class="social-icons">
                    <span class="social-icon weibo-icon">
                        <svg viewBox="0 0 1024 1024" width="22" height="22">
                            <path
                                d="M512 64C264.6 64 64 264.6 64 512s200.6 448 448 448 448-200.6 448-448S759.4 64 512 64z m210.5 612.4c-11.5 1.4-44.9-52.7-44.9-52.7 0 31.3-16.2 72.2-51.1 101.8 16.9 5.2 54.9 19.2 45.9 34.4-7.3 12.3-125.6 7.9-159.8 4-34.2 3.8-152.5 8.3-159.8-4-9.1-15.2 28.9-29.2 45.8-34.4-35-29.5-51.1-70.4-51.1-101.8 0 0-33.4 54.1-44.9 52.7-5.4-0.7-12.4-29.6 9.4-99.7 10.3-33 22-60.5 40.2-105.8-3.1-116.9 45.3-215 160.4-215 113.9 0 163.3 96.1 160.4 215 18.1 45.2 29.9 72.8 40.2 105.8 21.7 70.1 14.6 99.1 9.3 99.7z"
                                fill="#C5C9CC"
                            />
                        </svg>
                    </span>
                    <span class="social-icon">
                        <svg viewBox="0 0 1025 1024" width="22" height="22">
                            <path
                                d="M511.8 63.9c-247.4 0-447.9 200.6-447.9 448 0 247.4 200.5 447.9 447.9 447.9 247.4 0 447.9-200.5 447.9-447.9 0-247.4-200.5-448-447.9-448zM427.2 625.4c-27 0-46.7-4.4-72.3-11.7l-73.7 37.2 21.2-62.8c-51.8-36.5-82.5-82.4-82.5-138.6 0-99.3 93.4-175.2 207.3-175.2 100.7 0 190.5 59.9 208 144.5-7.3-1.5-13.9-2.2-19.7-2.2-99.3 0-175.9 74.4-175.9 164.2 0 15.3 2.2 29.2 5.8 43.8-19-0.1-25.5-0.1-31.4-0.1zm304.3 71.5l14.6 52.5-55.5-31.4c-21.2 4.4-41.6 11-62.8 11-97.8 0-175.1-67.2-175.1-150.4 0-83.2 77.4-150.3 175.1-150.3 92.7 0 175.9 67.1 175.9 150.3 0 46.7-31.4 88.3-72.2 118.2zM359.3 361.9c-15.3 0-31.4 9.5-31.4 25.5 0 15.4 16.1 25.6 31.4 25.6 14.6 0 26.3-10.2 26.3-25.6 0-15.2-11.7-25.5-26.3-25.5zm326.2 149.6c-10.9 0-20.4 9.5-20.4 21.2 0 9.5 9.5 19 20.4 19 14.6 0 25.5-9.5 25.5-19 0-11.7-11-21.2-25.5-21.2z"
                                fill="#C5C9CC"
                            />
                        </svg>
                    </span>
                    <span class="social-icon">
                        <svg viewBox="0 0 1024 1024" width="22" height="22">
                            <circle cx="512" cy="512" r="512" fill="#C5C9CC" />
                            <path
                                d="M719.4 416c2 0.3 17.7-3.1 18.2-2 0.8 1.3 7.9 51.7 6.1 52-1.8 0.3-14.6 3.3-14.6 3.3-1-6.7-9.5-48.9-9.7-53.3m25.1-4.9l6.9 54h18.9c-2-20.5-5.4-52.7-5.4-52.7-6.9-1.3-13.8-1.3-20.5 0m-13.6 74.8s30.7-7.7 41.7-4.1c5.6 20.5 15.9 134.9 16.9 139.5-7.2 0.8-30 2.8-31.7 3.3-1.3-8.4-26.9-133.4-26.9-138.7M844.8 417.3c1.8 0.5 18.2-1.8 18.2-0.5 0.3 4.1 2 52.2 0 52.2l-14.8 1.3c-0.3-6.7-3.8-48.6-3.3-53m24.8-1.3l1.3 53.2h18.9c-0.3-20.5 0-52.7 0-52.7-6.7-1-13.3-1.5-20.2-1.3m-21.2 71.7s31.2-4.1 42 0.8c2.3 23.8 2 135.2 2.3 140-7.2 0-30 0.3-31.7 0.8-0.3-9-13.1-136.2-12.5-141.6m-73-137.2c18.2 92.2 32 249.9 32.3 260.1 0 0 14.3 0.3 30.5 1.3-9.5-99.3-21-258.3-21-263.2-3.8-4.4-41.7 2-41.7 1.8m-39.9 218.4c-3.6-25.9-96-55.3-148.2-45.8 0 0-6.4-56.8-9-112.4-2-47.4-0.3-93.7 0-101.1-3.6-2.6-41 15.4-61.2 22.8 0 0 24.3 102.7 41.7 315.4 0 0 28.2 3.1 76.3-6.4 48.1-9.2 105.2-38.1 100.4-72.4m-113.2 46.6l-8.2-58.6c2-1 52 17.7 57.3 21-0.8 3.6-49.2 37.6-49.2 37.6m-288.8-199.4c2 0.3 17.7-3.1 18.2-2 0.5 1.3 7.9 51.7 6.1 52-1.8 0.3-14.8 3.3-14.8 3.3-0.8-6.9-9.2-48.9-9.5-53.3m24.8-4.9l6.9 54h18.9c-2-20.5-5.4-52.7-5.4-52.7-6.9-1.5-13.8-1.5-20.5 0m-13.6 74.8s30.7-7.7 41.7-4.1c5.6 20.5 15.9 134.9 16.9 139.5-7.2 0.8-30 2.8-31.7 3.3-1-8.2-26.9-133.1-26.9-138.7m113.9-68.6c1.8 0.5 18.2-1.8 18.2-0.5 0.3 4.1 2 52.2 0.3 52.2l-14.8 1.3c-0.5-6.4-3.8-48.4-3.6-53m24.8-1.3l1.3 53.2h18.9c-0.3-20.5 0-52.7 0-52.7-6.7-1-13.3-1.5-20.2-1.3m-21.2 71.4s31.2-4.1 42 0.8c2.3 23.8 2 135.2 2.3 140-7.2 0-30 0.3-31.7 0.8 0-8.7-13.1-136.2-12.5-141.6m-73-136.9c18.2 92.2 32 249.9 32.3 260.1 0 0 14.3 0.3 30.5 1.3-9.5-99.3-21-258.3-21-263.7-3.8-4.1-41.7 2.3-41.7 2.3m-39.7 218.4c-3.6-25.9-96-55.3-148.2-45.8 0 0-6.4-56.8-9-112.4-2-47.4-0.3-93.7 0-101.1-3.3-2.3-41 15.4-61.2 22.8 0 0 24.3 102.7 41.7 315.4 0 0 28.2 3.1 76.3-6.4 48.1-9.2 105.2-38.1 100.4-72.4m-113.2 46.6l-8.2-58.6c2-1 52 17.7 57.3 21-1 3.6-49.2 37.6-49.2 37.6"
                                fill="#FFF"
                            />
                        </svg>
                    </span>
                </div>

                <span class="social-hint"
                    >也可以使用以上其他方式进行{{ isLogin ? '登录' : '注册' }}</span
                >

                <input type="text" placeholder="用户名" v-model="username" @keyup.enter="submit" />
                <input type="password" placeholder="密码" v-model="password" @keyup.enter="submit" />
                <input
                    v-if="!isLogin"
                    type="password"
                    placeholder="确认密码"
                    v-model="passwordSecond"
                    @keyup.enter="submit"
                />

                <el-button
                    v-if="isLogin"
                    type="primary"
                    class="login-btn"
                    :plain="true"
                    @click="submit"
                >
                    登录
                </el-button>
                <el-button v-else type="primary" class="login-btn" :plain="true" @click="submit">
                    注册
                </el-button>
            </div>
        </div>
    </div>
</template>
<style scoped lang="less">
.box {
    width: 800px;
    height: 400px;
    margin: 180px auto;
    border-radius: 18px;
    display: flex;
    box-shadow:
        6px 6px 16px #fff,
        -6px -6px 16px #fff;
    overflow: hidden;

    .left {
        width: 40%;
        height: 100%;
        background-color: #ecf0f3;
        position: relative;
        transition: 0.5s ease;
        z-index: 1;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        padding: 20px;
        box-sizing: border-box;

        .panel-content {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;

            h2 {
                font-size: 24px;
                font-weight: bold;
                margin-bottom: 20px;
            }
            p {
                font-size: 14px;
                color: #c5c9cc;
                text-align: center;
                line-height: 1.5;
            }
            button {
                width: 170px;
                height: 40px;
                margin-top: 20px;
                border-radius: 28px;
                background-color: #007bff;
                color: #fff;
                border: none;
                outline: none;
                box-shadow:
                    2px 2px 4px #d1d9e6,
                    -2px -2px 4px #fff;
                cursor: pointer;
                transition: 0.3s ease;
            }
            button:hover {
                transform: translateY(-4px);
            }
        }

        &::after {
            content: '';
            position: absolute;
            top: 0;
            right: -8px;
            width: 8px;
            height: 100%;
            background: linear-gradient(to right, rgba(209, 217, 230, 0.6), transparent);
        }
    }

    .right {
        width: 60%;
        height: 100%;
        background-color: #ecf0f3;
        display: flex;
        flex-direction: column;
        justify-content: start;
        padding: 20px;
        box-sizing: border-box;
        align-items: center;
        transition: 0.5s ease;
        box-shadow:
            6px 6px 16px #d1d9e6,
            -6px -6px 16px #fff;
        border-right: 1px solid #d1d1d1;

        .form-panel {
            display: flex;
            flex-direction: column;
            justify-content: start;
            align-items: center;

            h2 {
                font-size: 20px;
                font-weight: 600;
                color: #333;
                margin-bottom: 12px;
            }

            .social-icons {
                display: flex;
                gap: 8px;
                margin-bottom: 4px;

                .social-icon {
                    cursor: pointer;
                    transition: 0.2s ease;
                    display: flex;
                    align-items: center;
                    justify-content: center;
                    width: 32px;
                    height: 32px;

                    &:hover {
                        transform: scale(1.2);
                    }
                }
            }

            .social-hint {
                font-size: 12px;
                color: #c5c9cc;
                margin-bottom: 16px;
            }

            input {
                width: 250px;
                height: 35px;
                margin: 6px 0;
                padding-left: 18px;
                font-size: 14px;
                border: 1px solid transparent;
                outline: none;
                background-color: #ecf0f3;
                transition:
                    box-shadow 0.3s ease,
                    border-color 0.3s ease;
                border-radius: 8px;
                box-shadow:
                    inset 2px 2px 4px #d1d9e6,
                    inset -2px -2px 4px #d1d9e6;
            }

            input:focus {
                outline: none;
                box-shadow:
                    inset 4px 4px 4px #d1d9e6,
                    inset -2px -2px 4px #d1d9e6;
                border-color: #007bff;
            }

            .login-btn {
                width: 170px;
                height: 40px;
                margin-top: 20px;
                border-radius: 28px;
                box-shadow:
                    2px 2px 4px #d1d9e6,
                    -2px -2px 4px #fff;
            }
        }
    }
}
</style>
