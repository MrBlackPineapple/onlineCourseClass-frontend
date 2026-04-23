<template>
    <view class="register-container">
        <view class="header">
            <image src="/static/H(F)PN8E{W])9JSYRE6XYWT.png" mode="aspectFit" class="logo"></image>
            <text class="title">用户注册</text>
        </view>

        <view class="form-container">
            <van-cell-group inset>
                <van-field
                    :value="formData.name"
                    placeholder="请输入用户名"
                    label="用户名"
                    left-icon="user-o"
                    clearable
                    required
                    @change="onUserNameChange"
                    class="form-field"
                />
                
                <van-field
                    :value="formData.userNum"
                    placeholder="请输入学号"
                    label="学号"
                    left-icon="idcard"
                    clearable
                    required
                    @change="onUserNumChange"
                    class="form-field"
                />
                
                <van-field
                    :value="formData.password"
                    placeholder="请输入密码"
                    label="密码"
                    left-icon="lock"
                    password
                    clearable
                    required
                    @change="onPasswordChange"
                    class="form-field"
                />
            </van-cell-group>

            <view class="role-selection">
                <text class="role-label">身份选择</text>
                <van-radio-group :value="formData.roleId" @change="onRoleChange">
                    <van-row>
                        <van-col span="12">
                            <van-radio name="1" checked-color="#1989fa" icon-size="18px">
                                <view class="role-option">
                                    <image src="/static/student.png" class="role-icon"></image>
                                    <text>学生</text>
                                </view>
                            </van-radio>
                        </van-col>
                        <van-col span="12">
                            <van-radio name="2" checked-color="#1989fa" icon-size="18px">
                                <view class="role-option">
                                    <image src="/static/teacher.png" class="role-icon"></image>
                                    <text>教师</text>
                                </view>
                            </van-radio>
                        </van-col>
                    </van-row>
                </van-radio-group>
            </view>

            <view class="action-buttons">
                <van-button 
                    @click="register" 
                    type="primary" 
                    block
                    round
                    class="register-btn"
                >
                    立即注册
                </van-button>
                
                <view class="login-link">
                    <text>已有账号？</text>
                    <text class="link-text" @click="login">立即登录</text>
                </view>
            </view>
        </view>
    </view>
</template>

<script>
    import {doRegister} from "@/api/user"

    export default {
        data() {
            return {
                formData: {
                    name: "",
                    userNum: "",
                    password: "",
                    roleId: "1"
                }
            }
        },
        methods: {
            login() {
                uni.navigateTo({ url: '/pages/user/login/index' });
            },
            register() {
                // 添加表单验证
                if (!this.formData.name || !this.formData.userNum || !this.formData.password) {
                    uni.showToast({
                        title: '请填写完整信息',
                        icon: 'none'
                    });
                    return;
                }

                doRegister(this.formData).then(resp => {
                    if(resp === true) {
                        this.successAlert("注册成功");
                        setTimeout(() => {
                            uni.navigateTo({ url: '/pages/user/login/index' });
                        }, 1500);
                    } else {
                        uni.showToast({
                            title: '该用户名已存在，请更换',
                            icon: 'none'
                        });
                    }
                }).catch(err => {
                    uni.showToast({
                        title: '注册失败，请重试',
                        icon: 'none'
                    });
                });
            },
            onUserNameChange(event) {
                this.formData.name = event.detail;
            },
            onUserNumChange(event) {
                this.formData.userNum = event.detail;
            },
            onPasswordChange(event) {
                this.formData.password = event.detail;
            },
            onRoleChange(event) {
                this.formData.roleId = event.detail;
            },
            successAlert(message) {
                uni.showToast({
                    title: message,
                    icon: 'success',
                    duration: 1500
                });
            }
        }
    }
</script>

<style>
.register-container {
    min-height: 100vh;
    background-color: #f8f8f8;
    padding: 30rpx;
    display: flex;
    flex-direction: column;
}

.header {
    display: flex;
    flex-direction: column;  /* 垂直排列 */
    align-items: center;    /* 水平居中 */
    justify-content: center; /* 垂直居中（可选） */
    text-align: center;     /* 文本居中 */
    margin-bottom: 80rpx;
}

.logo {
    width: 150rpx;
    height: 150rpx;
    margin-bottom: 30rpx;  /* 图片和文字之间的间距 */
}

.title {
    font-size: 48rpx;
    font-weight: bold;
    color: #333;
}

.form-container {
    background-color: #fff;
    border-radius: 16rpx;
    padding: 30rpx;
    box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
}

.form-field {
    margin-bottom: 30rpx;
    padding: 20rpx 0;
    border-bottom: 1rpx solid #f0f0f0;
}

.role-selection {
    margin: 40rpx 0;
}

.role-label {
    display: block;
    margin-bottom: 20rpx;
    font-size: 28rpx;
    color: #666;
}

.role-option {
    display: flex;
    align-items: center;
    padding: 15rpx 0;
}

.role-icon {
    width: 40rpx;
    height: 40rpx;
    margin-right: 15rpx;
}

.action-buttons {
    margin-top: 60rpx;
}

.register-btn {
    height: 90rpx;
    line-height: 90rpx;
    font-size: 32rpx;
    background-color: #1989fa;
    border: none;
}

.login-link {
    text-align: center;
    margin-top: 40rpx;
    font-size: 28rpx;
    color: #999;
}

.link-text {
    color: #1989fa;
    margin-left: 10rpx;
}
</style>