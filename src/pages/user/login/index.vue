<template>
    <view class="login-container">
        <view class="header">
            <image src="/static/H(F)PN8E{W])9JSYRE6XYWT.png" mode="aspectFit" class="logo"></image>
            <text class="title">欢迎登录公益网课平台</text>
        </view>
        
        <view class="form-container">
            <van-cell-group inset>
                <van-field
                    :value="formData.userAccount"
                    placeholder="请输入用户名/学号"
                    label="账号"
                    left-icon="user-o"
                    clearable
                    @change="onUserAccountChange"
                    class="form-field"
                    required
                />

                <van-field
                    :value="formData.password"
                    placeholder="请输入密码"
                    password
                    label="密码"
                    left-icon="lock"
                    clearable
                    @change="onPasswordChange"
                    class="form-field"
                    required
                />
            </van-cell-group>

            <view class="action-buttons">
                <van-button 
                    @click="login" 
                    type="primary" 
                    block
                    round
                    class="login-btn"
					style="background-color: #1989fa; border-color: #1989fa;"
                >
                    登录
                </van-button>
                
                <view class="register-link">
                    <text>还没有账号？</text>
                    <text class="link-text" @click="register">立即注册</text>
                </view>
            </view>
            
            <view class="divider">
                <view class="divider-line"></view>
                <text class="divider-text">或</text>
                <view class="divider-line"></view>
            </view>
            
            <button 
                class="wx-login-btn" 
                open-type="getUserInfo" 
                withCredentials="true" 
                lang="zh_CN" 
                @click="onWxLoginClick"
            >
                <image src="../../../static/icon/wechat.png" class="wx-icon"></image>
                微信授权登录
            </button>
        </view>
    </view>
</template>

<script>
    import {doLogin,getAndSaveUserInfoStore} from "@/api/user"
    import {setToken} from '@/utils/tokenUtil'
    import { mapMutations } from 'vuex'
    
    export default {
        data() {
            return {
                formData: {
                    userAccount: "",
                    password: ""
                },
                isWxLogin: false,
                code: "",
                SessionKey: '',
                encryptedData: "",
                iv: "",
                OpenId: '',
                nickName: null,
                avatarUrl: null,
                isCanUse: uni.getStorageSync('isCanUse')
            }
        },
        methods: {
            login() {
                if (this.isWxLogin) {
                    uni.request({
                      url: 'http://localhost:8080/user/wxLogin',
                      method: 'POST',
                      data: { code: this.code },
                      success: (res) => {
                        if (res.statusCode === 200) {
                            const token = res.data.data.token;
                            if (token != null && token != '') {
                                this.successAlert("登录成功")
                                setToken(token)
                                getAndSaveUserInfoStore();
                                if (!res.data.data.isUserDataCompleted) {
                                    this.showSetUsernamePasswordDialog();
                                } else {
                                    setTimeout(() => {
                                        uni.switchTab({ url: '/pages/video/index' })
                                    }, 1500)
                                }
                            }
                        } else {
                            uni.showToast({ title: '微信登录异常', icon: 'none' });
                        }
                      }
                    });
                } else {
					// 新增空值校验
					if (!this.formData.userAccount || this.formData.userAccount.trim() === '') {
						uni.showToast({
							title: '请输入用户名/学号',
							icon: 'none',
							duration: 2000
						});
						return;
					}
					
					if (!this.formData.password || this.formData.password.trim() === '') {
						uni.showToast({
							title: '请输入密码',
							icon: 'none',
							duration: 2000
						});
						return;
					}
                    doLogin(this.formData).then(resp => {
                        const token = resp
                        if (token != null && token != '') {
                            this.successAlert("登录成功")
                            setToken(token)
                            getAndSaveUserInfoStore();
                            setTimeout(() => {
                                uni.switchTab({ url: '/pages/video/index' })
                            }, 1500)
                        }
                    })
                }
            },
            register() {
                uni.redirectTo({ url: '/pages/user/register/index' });
            },
            onUserAccountChange(event) {
                this.formData.userAccount = event.detail
            },
            onPasswordChange(event) {
                this.formData.password = event.detail
            },
			// 新增微信登录点击处理方法
			onWxLoginClick() {
				uni.showModal({
					title: '微信登录确认',
					content: '我们将获取您的微信头像、昵称等信息，是否继续？',
					confirmText: '确认登录',
					cancelText: '取消',
					success: (res) => {
						if (res.confirm) {
							// 用户点击确认，执行微信登录
							this.wxLogin();
						} else if (res.cancel) {
							console.log('用户取消了微信登录');
							uni.hideLoading();
						}
					}
				});
			},
            async wxLogin() {
              this.isWxLogin = true;
              await this.getWxCode();
              this.login();
            },
            getWxCode() {
                return new Promise((resolve, reject) => {
                    uni.login({
                      provider: 'weixin',
                      success: (loginRes) => {
                        this.code = loginRes.code;
                        uni.getUserInfo({
                            success(userInfo) {
                                console.log('用户信息：', userInfo)
                            }
                        });
                        resolve('suc');
                      },
                      fail: (err) => {
                        console.error('登录失败', err);
                        reject('err')
                      }
                    });
                })
            },
            showSetUsernamePasswordDialog() {
                uni.showModal({
                    title: '提示',
                    content: '是否要设置用户名和密码？',
                    confirmText: '去设置',
                    cancelText: '下次再说',
                    success: (res) => {
                        if (res.confirm) {
                            uni.navigateTo({ url: '/pages/user/userInfo/index' });
                        } else if (res.cancel) {
                            uni.switchTab({ url: '/pages/index/index' });
                        }
                    }
                });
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
.login-container {
    min-height: 100vh;
    background-color: #f8f8f8;
    padding: 40rpx;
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
    border-radius: 24rpx;
    padding: 40rpx;
    box-shadow: 0 10rpx 30rpx rgba(0, 0, 0, 0.05);
}
    
.form-field {
    margin-bottom: 30rpx;
    padding: 20rpx 0;
    border-bottom: 1rpx solid #f0f0f0;
}
    
.action-buttons {
    margin-top: 60rpx;
}
    
.login-btn {
    height: 90rpx;
	line-height: 90rpx;
	font-size: 32rpx;
	/* 移除原有的渐变背景 */
	background-color: #1989fa !important;  /* 使用Vant的默认蓝色 */
	border-color: #1989fa !important;
	/* 添加悬停效果 */
	transition: background-color 0.3s;
}
    
.login-btn:hover {
    background-color: #1a7de6 !important;  /* 悬停时稍深的蓝色 */
    border-color: #1a7de6 !important;
}
	
.register-link {
    text-align: center;
    margin-top: 40rpx;
    font-size: 28rpx;
    color: #999;
}
    
.link-text {
    color: #4facfe;
    margin-left: 10rpx;
}
    
.divider {
    display: flex;
    align-items: center;
    margin: 60rpx 0;
}
    
.divider-line {
    flex: 1;
    height: 1rpx;
    background-color: #eee;
}
    
.divider-text {
    padding: 0 30rpx;
    color: #999;
    font-size: 28rpx;
}
    
.wx-login-btn {
    width: 100%;
    height: 90rpx;
    line-height: 90rpx;
    border-radius: 45rpx;
    background-color: #07C160;
    color: white;
    font-size: 32rpx;
    display: flex;
    align-items: center;
    justify-content: center;
    border: none;
}
    
.wx-icon {
    width: 40rpx;
    height: 40rpx;
    margin-right: 20rpx;
}
</style>