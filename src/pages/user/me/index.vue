<template>
    <view class="container">
        <!-- 顶部用户信息区域 -->
        <view class="user-header">
            <view class="user-bg"></view>
            <view class="user-info-wrap">
                <view class="avatar-section" @tap="avatarChoose">
                    <view class="avatar-container">
                        <view class="avatar-img" :style="'background: url('+avatar+') no-repeat center/cover #eeeeee;'"></view>
                        <view class="avatar-edit">
                            <van-icon name="edit" size="14px" color="#fff" />
                        </view>
                    </view>
                    <text class="avatar-text">点击修改头像</text>
                </view>
                
                <view class="info-section">
                    <text class="user-name">{{userInfo.name}}</text>
                    <van-button 
                        type="info" 
                        size="small" 
                        round
                        @click="editUserInfo" 
                        class="edit-btn"
                    >
                        编辑资料
                    </van-button>
                </view>
            </view>
        </view>

        <!-- 功能菜单区域 -->
        <view class="menu-section">
            <view class="menu-card">
                <van-cell 
                    title="积分商城" 
                    is-link 
                    size="large" 
                    icon="shop-o"
                    @click="pointsMall"
                    :title-style="titleStyle"
                />
				<van-cell 
					title="我的打卡" 
					is-link 
					size="large" 
					icon="clock-o"
					@click="goToCheckin"
					:title-style="titleStyle"
				/>
				<van-cell 
				  title="学习排行榜" 
				  is-link 
				  size="large" 
				  icon="medal-o"
				  @click="goToRankPage"
				  :title-style="titleStyle"
				/>
                <van-cell 
                    title="我的收藏" 
                    is-link 
                    size="large" 
                    icon="star-o"
                    @click="myCollection"
                    :title-style="titleStyle"
                />
                <van-cell 
                    title="帮助中心" 
                    is-link 
                    size="large" 
                    icon="question-o"
                    :title-style="titleStyle"
                />
            </view>
            
			<view class="logout-wrap">
			    <van-button 
			        block 
			        round 
			        type="default" 
			        class="logout-btn"
			        @click="doLogout"
			        custom-style="color: #f56c6c; border-color: #fbc4c4; background-color: #fef0f0;"
			    >
			        退出登录
			    </van-button>
			</view>
        </view>
    </view>
</template>

<script>
    import {logout, saveUserInfoStore, getStoreUserInfo} from "@/api/user"
    import {clearStorageSync, getStorage} from '@/utils/storage'
    import {imgHttpBaseUrl, chooseAndUploadImage} from '@/utils/fileUpload'
    import { pathToBase64, base64ToPath } from '@/js_sdk/mmmm-image-tools'

    export default {
        data() {
            return {
                defaultAvatar: '/static/images/user/cat.jpeg',
                userInfo: {
                    name: 'test',
                    avatar: '/static/images/user/cat.jpeg',
                    role: "1"
                },
                avatar: '',
                userId: '',
                imgHttpBaseUrl: imgHttpBaseUrl,
                fileList: [],
                imgIsChange: false,
                titleStyle: "font-weight: 500;"
            }
        },
        onShow() {
            this.imgIsChange = false;
            this.getUserInfo()
            console.log(this.userInfo);
        },
        methods: {
            getUserInfo() {
                var userInfo=getStorage('user');
                console.log("userId ============   " + userInfo.id);
                this.userId = userInfo.id;
                let that = this;
                uni.request({
                  url: "http://localhost:8080/user/getUserInfo",        //传到后端
                  method: "POST",
                  data: {
                      userId: that.userId
                  },
                  success(r) {
                    console.log("rrrrrrrrr" + r.data.data);
                    that.userInfo.name = r.data.data.name;
                    if (!that.imgIsChange) {
                        that.avatar = r.data.data.userAvatar;
                        that.userInfo.avatar = that.avatar;
                    }
                    that.userInfo.role = r.data.data.role
                  },
                  fail() {
                    uni.showToast({
                      title: "网络错误",
                      icon: "error",
                    });
                  },
                });
            },
            avatarChoose() {
                let that = this;
                uni.chooseImage({
                    count: 1,
                    sizeType: ['original', 'compressed'],
                    sourceType: ['album', 'camera'],
                  success: function (res) {
                    that.imgIsChange = true;
                    var tempFilePaths = res.tempFilePaths;
                    pathToBase64(tempFilePaths[0])        //图像转base64工具
                      .then(base64 => {
                        console.log(base64);
                        console.log(typeof(base64));
                        that.avatar = base64;     //将文件转化为base64并显示
                        that.userInfo.avatar = that.avatar;
                        //saveUserInfoStore(this.userInfo)
                        that.avatarUpload(base64);        //同时将头像上传至数据库进行存储
                      })
                      .catch(error => {
                        console.error(error)
                      })
                  }
                });
            },
            avatarUpload(avatar) {
                var userInfo=getStorage('user');
                console.log("userId ============   " + userInfo.id);
                this.userId = userInfo.id;
                let that = this;
                uni.request({
                  url: "http://localhost:8080/user/updateUserAvatar",        //传到后端
                  method: "POST",
                  data: {
                    userId: that.userId,
                    avatar: avatar
                  },
                  success(r) {
                    console.log(r);
                    if (r.data.message == "操作成功") {
                      uni.showToast({
                        title: "设置成功"
                      });
                      this.getUserInfo();
                    } else {
                      uni.showToast({
                        title: r.data.message,
                        icon: "error",
                      });
                    }
                  },
                  fail() {
                    uni.showToast({
                      title: "网络错误",
                      icon: "error",
                    });
                  },
                });
            },
            async doGetStoreUserInfo() {
                this.userInfo = await getStoreUserInfo()
                this.avatar = this.userInfo.avatar
                console.log(this.userInfo)
            },
            doLogout() {
                logout()
                clearStorageSync()
                uni.navigateTo({
                    url: '/pages/user/login/index'
                });
            },
            editUserInfo() {
                uni.navigateTo({
                    url: '/pages/user/userInfo/index'
                });
            },
            changeImg() {
                chooseAndUploadImage().then(data => {
                    console.log("img === " + data)
                    this.userInfo.avatar = data
                    saveUserInfoStore(this.userInfo)
                })
            },
            myCollection(){
                uni.navigateTo({
                    url: '/pages/collectedVideo/index'
                });
            },
            pointsMall(){
                uni.navigateTo({
                    url: '/pages/pointsMall/index'
                })
            },
			// 新增打卡跳转方法
			goToCheckin() {
				uni.navigateTo({
					url: '/pages/checkin/index'
				});
			},
			goToRankPage() {
				uni.navigateTo({
				  url: '/pages/rank/index'
				});
		  }
        }
    }
</script>

<style>
.container {
    background-color: #f7f8fa;
    min-height: 100vh;
    padding-bottom: 30px;
}

/* 用户头部区域 */
.user-header {
    position: relative;
    height: 220px;
    overflow: hidden;
}

.user-bg {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 150px;
    background: linear-gradient(135deg, #4b6cb7, #182848);
    border-radius: 0 0 20px 20px;
}

.user-info-wrap {
    position: relative;
    z-index: 2;
    display: flex;
    align-items: center;
    padding: 20px 25px;
    margin-top: 30px;
}

.avatar-section {
    display: flex;
    flex-direction: column;
    align-items: center;
    margin-right: 25px;
}

.avatar-container {
    position: relative;
    width: 90px;
    height: 90px;
    border-radius: 50%;
    border: 3px solid #fff;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.avatar-img {
    width: 100%;
    height: 100%;
    border-radius: 50%;
}

.avatar-edit {
    position: absolute;
    right: 0;
    bottom: 0;
    width: 26px;
    height: 26px;
    background-color: #1989fa;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    border: 2px solid #fff;
}

.avatar-text {
    font-size: 12px;
    color: #666;
    margin-top: 8px;
}

.info-section {
    flex: 1;
    display: flex;
    flex-direction: column;
}

.user-name {
    font-size: 18px;
    font-weight: bold;
    color: #ffffff;
    margin-bottom: 5px;
}

.user-role {
    font-size: 13px;
    color: #666;
    margin-bottom: 12px;
}

.edit-btn {
    width: 100px;
    font-size: 13px;
}

/* 菜单区域 */
.menu-section {
    padding: 0 15px;
    margin-top: 20px;
}

.menu-card {
    background-color: #fff;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 2px 12px rgba(0, 0, 0, 0.05);
}

.menu-card .van-cell {
    padding: 15px 16px;
}

.menu-card .van-cell::after {
    left: 16px;
    right: 16px;
}

.menu-card .van-cell__left-icon {
    color: #4b6cb7;
    font-size: 18px;
    margin-right: 8px;
}

.logout-wrap {
    margin-top: 25px;
    padding: 0 10px;
}

.logout-btn {
    color: #f56c6c;
/*    border: 1px solid #fbc4c4 */;
    background-color: #fef0f0;
    font-size: 15px;
    height: 44px;
    /* 添加以下两行确保没有伪元素内容 */
    position: relative;
    overflow: hidden;
}

/* 确保没有伪元素内容 */
.logout-btn::before,
.logout-btn::after {
    display: none;
    content: none;
}
</style>