<template>
  <view class="reply-page">
    <!-- 顶部导航 -->
    <view class="nav-bar">
      <image 
        src="/static/back-icon.png" 
        class="nav-icon"
        @click="navigateBack"
      ></image>
      <text class="nav-title">回复详情</text>
    </view>
    
    <!-- 回复列表 -->
    <view class="reply-list">
      <view 
        v-for="reply in replies" 
        :key="reply.id" 
        class="reply-card"
      >
        <view class="reply-header">
          <view class="user-avatar">
            <image 
              :src="userAvatarUrl(reply)" 
              class="avatar-image"
              mode="aspectFill"
            ></image>
          </view>
          
          <view class="user-info">
            <text class="user-name">{{ reply.userName }}</text>
			<text></text>
            <text class="reply-time">{{ formatTime(reply.addTime) }}</text>
          </view>
          
          <view 
            v-if="reply.userId === userId"
            class="delete-action" 
            @click="deleteReply(reply)"
          >
            <image 
              src="../../static/icon/delete-icon.png" 
              class="action-icon"
            ></image>
          </view>
        </view>
        
        <view class="reply-content-container">
          <text class="reply-target" v-if="reply.towardsUserName">
            回复 @{{ reply.towardsUserName }}：
          </text>
          <text class="reply-content">{{ reply.content }}</text>
        </view>
        
        <view class="reply-footer">
          <view class="like-action" @click="replyAddLikes(reply)">
            <image 
              src="../../static/icon/like-icon.png" 
              class="footer-icon"
            ></image>
            <text class="footer-text">{{ reply.likes }}</text>
          </view>
          
          <view class="reply-action" @click="showReplyInput(reply)">
            <image 
              src="../../static/icon/reply-icon.png" 
              class="footer-icon"
            ></image>
            <text class="footer-text">回复</text>
          </view>
        </view>
      </view>
      
      <!-- 空状态 -->
      <view v-if="replies.length === 0" class="empty-state">
        <image src="../../static/icon/empty-comment.png" class="empty-icon"></image>
        <text class="empty-text">暂无回复，快来发表你的看法吧~</text>
      </view>
    </view>
    
    <!-- 回复输入框 -->
    <view class="input-container">
      <input
        v-model="newReply"
        class="reply-input"
        placeholder="写下你的回复..."
        placeholder-class="placeholder"
        :focus="isInputFocus"
        @focus="handleInputFocus"
        @blur="handleInputBlur"
      />
      <button 
        class="submit-button"
        :disabled="!newReply.trim()"
        @click="submitReply"
      >
        发送
      </button>
    </view>
    
    <!-- 回复弹窗 -->
    <view v-if="showReplyBox" class="reply-dialog">
      <view class="dialog-header">
        <text class="dialog-title">回复 @{{ replyToUserName }}</text>
        <image 
          src="../../static/icon/close-icon.png" 
          class="close-icon"
          @click="cancelReply"
        ></image>
      </view>
      <textarea
        v-model="replyContent"
        class="dialog-input"
        placeholder="写下你的回复..."
        placeholder-class="placeholder"
        auto-height
      ></textarea>
      <button 
        class="dialog-submit"
        :disabled="!replyContent.trim()"
        @click="submitReply"
      >
        发送
      </button>
    </view>
  </view>
</template>

<script>
import { getStorage } from '@/utils/storage';

export default {
  data() {
    return {
      commentId: '',
      replies: [],
      newReply: '',
      currentReplyId: '',
      userId: '',
      replyContent: '',
      replyToUserName: '',
      showReplyBox: false,
      isInputFocus: false
    };
  },
  onLoad(options) {
    this.commentId = options.commentId;
    const userInfo = getStorage('user');
    this.userId = userInfo.id;
    this.fetchReplies();
  },
  methods: {
    async fetchReplies() {
      try {
        await uni.request({
          url: 'http://localhost:8080/reply/allReply',
          method: 'POST',
          data: { commentId: this.commentId },
          success: (res) => {
            if (res.statusCode === 200) {
              this.replies = res.data.data;
            } else {
              console.error('获取回复失败:', res.data);
            }
          }
        });
      } catch (error) {
        console.error('请求回复时出错:', error);
      }
    },
    
    async submitReply() {
      if (!this.replyContent.trim()) {
        uni.showToast({ title: '回复内容不能为空', icon: 'none' });
        return;
      }
      
      try {
        const userInfo = getStorage('user');
        await uni.request({
          url: 'http://localhost:8080/reply/addReply',
          method: 'POST',
          data: {
            userId: userInfo.id,
            commentId: this.commentId,
            content: this.replyContent,
            replyId: this.currentReplyId
          },
          success: (res) => {
            if (res.statusCode === 200) {
              uni.showToast({ title: '回复成功', icon: 'success' });
              this.replyContent = '';
              this.showReplyBox = false;
              this.fetchReplies();
            } else {
              uni.showToast({ title: '回复失败', icon: 'none' });
            }
          }
        });
      } catch (error) {
        console.error('提交回复时出错:', error);
        uni.showToast({ title: '提交回复失败', icon: 'none' });
      }
    },
    
    async deleteReply(reply) {
      uni.showModal({
        title: '提示',
        content: '确定要删除该回复吗？',
        success: async (res) => {
          if(res.confirm) {
            try {
              await uni.request({
                url: 'http://localhost:8080/reply/deleteReply',
                method: 'POST',
                data: { replyId: reply.id },
                success: (res) => {
                  if (res.statusCode === 200) {
                    uni.showToast({ title: '回复删除成功', icon: 'success' });
                    this.fetchReplies();
                  } else {
                    uni.showToast({ title: '回复删除失败', icon: 'none' });
                  }
                }
              });
            } catch (error) {
              console.error('删除回复时出错:', error);
              uni.showToast({ title: '回复删除失败', icon: 'none' });
            }
          }
        }
      })
    },
    
    async replyAddLikes(reply) {
      try {
        const userInfo = getStorage('user');
        await uni.request({
          url: 'http://localhost:8080/reply/addLikes',
          method: 'POST',
          data: {
            replyId: reply.id,
            towardsUserId: reply.userId,
            userId: userInfo.id
          },
          success: (res) => {
            if (res.data.data === true) {
              uni.showToast({ title: '点赞成功', icon: 'success' });
            } else {
              uni.showToast({ title: '取消点赞', icon: 'none' });
            }
            this.fetchReplies();
          }
        });
      } catch (error) {
        console.error('点赞时出错:', error);
        uni.showToast({ title: '点赞失败', icon: 'none' });
      }
    },
    
    showReplyInput(reply) {
      this.showReplyBox = true;
      this.currentReplyId = reply.id;
      this.replyToUserName = reply.userName;
    },
    
    cancelReply() {
      this.showReplyBox = false;
      this.replyContent = '';
    },
    navigateBack() {
      uni.navigateBack();
    },
    
    formatTime(timestamp) {
      const date = new Date(timestamp);
      const now = new Date();
      const diff = now - date;
      
      if (diff < 60000) return '刚刚';
      if (diff < 3600000) return `${Math.floor(diff / 60000)}分钟前`;
      if (diff < 86400000) return `${Math.floor(diff / 3600000)}小时前`;
      if (diff < 2592000000) return `${Math.floor(diff / 86400000)}天前`;
      
      return `${date.getFullYear()}-${date.getMonth()+1}-${date.getDate()}`;
    },
    
    userAvatarUrl(reply) {
      return reply.userAvatar || '/static/default-avatar.png';
    },
    
    handleInputFocus() {
      this.isInputFocus = true;
    },
    
    handleInputBlur() {
      this.isInputFocus = false;
    }
  }
};
</script>

<style>
.reply-page {
  padding-bottom: 120rpx;
  background-color: #f8f8f8;
  min-height: 100vh;
}

/* 导航栏 */
.nav-bar {
  display: flex;
  align-items: center;
  padding: 20rpx 24rpx;
  background-color: #fff;
  border-bottom: 1rpx solid #f0f0f0;
}

.nav-icon {
  width: 40rpx;
  height: 40rpx;
  margin-right: 20rpx;
}

.nav-title {
  font-size: 32rpx;
  font-weight: bold;
  color: #333;
}

/* 回复列表 */
.reply-list {
  padding: 24rpx;
}

.reply-card {
  background-color: #fff;
  border-radius: 16rpx;
  padding: 24rpx;
  margin-bottom: 24rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
}

.reply-header {
  display: flex;
  align-items: center;
  margin-bottom: 20rpx;
}

.user-avatar {
  width: 64rpx;
  height: 64rpx;
  border-radius: 50%;
  overflow: hidden;
  margin-right: 16rpx;
}

.avatar-image {
  width: 100%;
  height: 100%;
}

/* 修改用户信息区域样式 */
.user-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 8rpx; /* 增加用户名和时间之间的垂直间距 */
}

.user-name {
  font-size: 30rpx;
  font-weight: 500;
  color: #333;
  /* 移除原来的 margin-bottom */
}

.reply-time {
  font-size: 22rpx;
  color: #999;
}

.delete-action {
  width: 50rpx;
  height: 50rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.action-icon {
  width: 48rpx;
  height: 48rpx;
}

/* 回复内容 */
.reply-content-container {
  margin-bottom: 20rpx;
}

.reply-target {
  font-size: 26rpx;
  color: #1989fa;
  margin-right: 8rpx;
}

.reply-content {
  font-size: 28rpx;
  color: #333;
  line-height: 1.5;
}

/* 回复底部操作 */
.reply-footer {
  display: flex;
  align-items: center;
  padding-top: 16rpx;
  border-top: 1rpx solid #f5f5f5;
}

.like-action, .reply-action {
  display: flex;
  align-items: center;
  margin-right: 32rpx;
}

.footer-icon {
  width: 32rpx;
  height: 32rpx;
  margin-right: 8rpx;
}

.footer-text {
  font-size: 24rpx;
  color: #666;
}

.view-replies {
  margin-left: auto;
  display: flex;
  align-items: center;
  font-size: 24rpx;
  color: #999;
}

.arrow-icon {
  width: 24rpx;
  height: 24rpx;
  margin-left: 8rpx;
}

/* 输入框 */
.input-container {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  display: flex;
  align-items: center;
  padding: 16rpx 24rpx;
  background-color: #fff;
  border-top: 1rpx solid #f0f0f0;
  z-index: 10;
}

.reply-input {
  flex: 1;
  height: 72rpx;
  padding: 0 24rpx;
  background-color: #f5f5f5;
  border-radius: 36rpx;
  font-size: 28rpx;
  margin-right: 16rpx;
}

.placeholder {
  color: #ccc;
}

.submit-button {
  width: 120rpx;
  height: 72rpx;
  line-height: 72rpx;
  background-color: #1989fa;
  color: #fff;
  border-radius: 36rpx;
  font-size: 28rpx;
}

.submit-button[disabled] {
  background-color: #ccc;
}

/* 回复弹窗 */
.reply-dialog {
  position: fixed;
  bottom: 120rpx;
  left: 24rpx;
  right: 24rpx;
  background-color: #fff;
  border-radius: 16rpx;
  padding: 24rpx;
  box-shadow: 0 4rpx 24rpx rgba(0, 0, 0, 0.1);
  z-index: 20;
}

.dialog-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20rpx;
}

.dialog-title {
  font-size: 28rpx;
  font-weight: 500;
  color: #333;
}

.close-icon {
  width: 50rpx;
  height: 50rpx;
}

.dialog-input {
  width: 100%;
  min-height: 160rpx;
  padding: 16rpx;
  background-color: #f5f5f5;
  border-radius: 8rpx;
  font-size: 28rpx;
  margin-bottom: 20rpx;
}

.dialog-submit {
  width: 100%;
  height: 80rpx;
  line-height: 80rpx;
  background-color: #1989fa;
  color: #fff;
  border-radius: 8rpx;
  font-size: 28rpx;
}

.dialog-submit[disabled] {
  background-color: #ccc;
}

/* 空状态 */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 80rpx 0;
}

.empty-icon {
  width: 180rpx;
  height: 180rpx;
  opacity: 0.5;
  margin-bottom: 24rpx;
}

.empty-text {
  font-size: 26rpx;
  color: #999;
}
</style>