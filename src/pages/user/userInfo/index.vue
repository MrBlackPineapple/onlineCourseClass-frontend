<template>
    <view class="user-edit-container">
        <!-- 顶部标题 -->
        <view class="page-header">
            <text class="page-title">个人信息修改</text>
        </view>
        
        <!-- 表单区域 -->
        <view class="form-card">
            <van-cell-group inset>
                <van-field
                    :value="formData.name"
                    placeholder="请输入用户名"
                    label="用户名"
                    label-width="70px"
                    required
                    clearable
                    @change="onUserAccountChange"
                    class="form-field"
                />
                
                <van-field
                    :value="formData.userNum"
                    placeholder="学号"
                    label="学号"
                    label-width="70px"
                    disabled
                    class="form-field"
                />
                
                <van-field
                    :value="formData.password"
                    placeholder="请输入新密码"
                    label="密码"
                    label-width="70px"
                    type="password"
                    required
                    clearable
                    @change="onPasswordChange"
                    class="form-field"
                />
                
                <view class="role-section">
                    <text class="role-label">用户角色</text>
                    <van-radio-group :value="formData.roleId" @change="onRoleChange">
                        <van-radio name="1" checked-color="#1989fa" class="role-radio">学生</van-radio>
                        <van-radio name="2" checked-color="#1989fa" class="role-radio">教师</van-radio>
                    </van-radio-group>
                </view>
            </van-cell-group>
            
            <view class="button-group">
                <van-button 
                    type="primary" 
                    block 
                    round 
                    color="#1989fa"
                    @click="update"
                    class="action-button save-button"
                >
                    保存修改
                </van-button>
                
                <van-button 
                    plain 
                    block 
                    round 
                    color="#1989fa"
                    @click="reset"
                    class="action-button reset-button"
                >
                    重置信息
                </van-button>
            </view>
        </view>
    </view>
</template>

<script>
    import {updateUserInfo, getStoreUserInfo, getAndSaveUserInfoStore} from "@/api/user"

    export default {
        data() {
            return {
                formData: {
                    account: "",
                    password: "",
                    roleId: 1,
                    name: "",
                    userNum: ""
                }
            }
        },
        onShow() {
            this.getUserInfo()
        },
        methods: {
            async getUserInfo() {
                this.formData = await getStoreUserInfo()
            },
            update() {
                updateUserInfo(this.formData)
                this.successAlert("修改用户信息成功")
                getAndSaveUserInfoStore()

                setTimeout(() => {
                    uni.navigateBack({});
                }, 2000)
            },
            onUserAccountChange(event) {
                this.formData.name = event.detail
            },
            onPasswordChange(event) {
                this.formData.password = event.detail
            },
            onRoleChange(event) {
                this.formData.roleId = event.detail
            },
            reset() {
                this.getUserInfo()
                uni.showToast({
                    title: '已重置为原信息',
                    icon: 'success'
                });
            }
        }
    }
</script>

<style>
.user-edit-container {
    background-color: #f7f8fa;
    min-height: 100vh;
    padding: 20px 15px;
    box-sizing: border-box;
}

.page-header {
    margin-bottom: 25px;
    text-align: center;
}

.page-title {
    font-size: 20px;
    font-weight: bold;
    color: #333;
}

.form-card {
    background-color: #fff;
    border-radius: 12px;
    padding: 15px;
    box-shadow: 0 2px 12px rgba(0, 0, 0, 0.05);
}

.form-field {
    margin-bottom: 15px;
    border-radius: 8px;
    overflow: hidden;
}

.role-section {
    padding: 15px 10px;
    margin-top: 10px;
    background-color: #f7f8fa;
    border-radius: 8px;
}

.role-label {
    display: block;
    margin-bottom: 10px;
    font-size: 14px;
    color: #666;
}

.role-radio {
    margin-right: 20px;
}

.button-group {
    margin-top: 30px;
}

.action-button {
    height: 44px;
    font-size: 16px;
}

.save-button {
    background-color: #1989fa;
/*    border: 1px solid */;
    margin-bottom: 20px; /* 增加按钮间距 */
}

.reset-button {
    color: #1989fa;
    /* border: 1px solid; */
    background-color: #fff;
}

/* 调整Vant组件默认样式 */
.van-cell-group--inset {
    margin: 0;
}

.van-field__label {
    color: #333;
    font-weight: 500;
}

.van-field__control {
    color: #333;
}
</style>