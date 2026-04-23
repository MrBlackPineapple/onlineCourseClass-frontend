<template>
  <view class="history-container">
    <!-- 标题 -->
    <view class="header">
      <text class="title">提问历史</text>
    </view>

     <!-- 历史会话列表 -->
	<view class="session-list">
	  <view v-for="(session, index) in sessions" :key="index" class="session-item" @click="goToSessionDetail(session.id)">
		<!-- 左侧内容 -->
		<view class="session-info">
		  <text class="session-id"> {{ session.sessionName }} </text>
		  <text class="session-time">创建时间: {{ formatDate(session.addTime) }}</text>
		</view>
		<!-- 右侧删除按钮 -->
		<button class="delete-button" @click.stop="deleteSession(session.id)">删除</button>
	  </view>
	</view>

    <!-- 加载状态 -->
    <view v-if="loading" class="loading">
      <text>加载中...</text>
    </view>

    <!-- 空状态 -->
    <view v-if="!loading && sessions.length === 0" class="empty">
      <text>暂无提问历史</text>
    </view>
	
	<!-- 清空历史提问按钮 -->
	<view class="clear-history-button">
	  <button class="clear-button" @click="clearHistory">清空所有历史提问</button>
	</view>
  </view>
</template>

<script>
import { getStorage } from '@/utils/storage';

export default {
  data() {
    return {
      sessions: [], // 会话历史列表
      loading: true, // 加载状态
      userId: '', // 用户ID
    };
  },
  onLoad() {
	  //显示加载框
	  uni.showLoading({
	  						  title: '加载中'
	  					  });
    // 获取用户ID并加载历史会话
    const userInfo = getStorage('user');
    this.userId = userInfo.id;
    this.queryHistorySession();
	uni.hideLoading();
  },
  methods: {
    // 查询历史会话
    async queryHistorySession() {
      try {
		  uni.request({
		    url: 'http://localhost:8080/chat/queryHistorySession', // 替换为你的后端API地址
		    method: 'POST',
		    data: {
				userId: this.userId
		    },
		    success: (res) => {
		      if (res.statusCode === 200) {
				console.log("res === " + res.data.data);
		    	this.sessions = res.data.data;
		      } else {
		    	uni.showToast({
		    	  title: '加载失败，请重试',
		    	  icon: 'none',
		    	});
		      }
		    }
		  });
      } catch (error) {
        console.error('请求出错:', error);
        uni.showToast({
          title: '请求出错，请检查网络',
          icon: 'none',
        });
      } finally {
        this.loading = false;
      }
    },
	// 删除会话
	async deleteSession(sessionId) {
	  uni.showModal({
		title: '提示',
		content: '确定要删除该会话吗？',
		success: async (res) => {
		  if (res.confirm) {
			try {
			  const userInfo = getStorage('user');
			  uni.request({
				url: 'http://localhost:8080/chat/deleteHistorySession', // 替换为你的后端API地址
				method: 'POST',
				data: {
				  sessionId: sessionId,
				  userId: userInfo.id // 确保后端验证用户权限
				},
				success: (res) => {
				  if (res.statusCode === 200) {
					uni.showToast({
					  title: '提问删除成功',
					  icon: 'success'
					});
					// 从会话列表中移除该会话
					this.queryHistorySession();
				  } else {
					uni.showToast({
					  title: '提问删除失败',
					  icon: 'none'
					});
				  }
				}
			  });
			} catch (error) {
			  console.error('删除会话时出错:', error);
			  uni.showToast({
				title: '删除失败，请重试',
				icon: 'none'
			  });
			}
		  }
		}
	  });
	},

	// 清空历史提问
	async clearHistory() {
	  uni.showModal({
		title: '提示',
		content: '确定要清空所有历史提问吗？此操作不可恢复！',
		success: async (res) => {
		  if (res.confirm) {
			try {
			  const userInfo = getStorage('user');
			  uni.request({
				url: 'http://localhost:8080/chat/deleteAllHistorySession', // 替换为你的后端API地址
				method: 'POST',
				data: {
				  userId: userInfo.id // 确保后端验证用户权限
				},
				success: (res) => {
				  if (res.statusCode === 200) {
					uni.showToast({
					  title: '历史提问已清空',
					  icon: 'success'
					});
					// 清空本地会话列表
					this.queryHistorySession();
				  } else {
					uni.showToast({
					  title: '清空失败，请重试',
					  icon: 'none'
					});
				  }
				}
			  });
			} catch (error) {
			  console.error('清空历史提问时出错:', error);
			  uni.showToast({
				title: '清空失败，请重试',
				icon: 'none'
			  });
			}
		  }
		}
	  });
	},
    // 格式化日期
    formatDate(timestamp) {
      const date = new Date(timestamp);
      return `${date.getFullYear()}-${date.getMonth() + 1}-${date.getDate()} ${date.getHours()}:${date.getMinutes()}`;
    },

    // 跳转到会话详情页面
    goToSessionDetail(sessionId) {
      uni.navigateTo({
        url: `/pages/historyChat/historyChatDetail/index?sessionId=${encodeURIComponent(sessionId)}`,
      });
    }
  }
};
</script>

<style scoped>
.history-container {
  padding: 20px;
  background-color: #f8f8f8;
  height: 100vh;
}

.header {
  margin-bottom: 20px;
}

.title {
  font-size: 18px;
  font-weight: bold;
  color: #333;
}

.session-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.session-item {
  background-color: #fff;
    padding: 15px;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    display: flex;
    justify-content: space-between; /* 内容分布在左右两侧 */
    align-items: center; /* 垂直居中 */
    position: relative;
}

.session-id {
  font-size: 14px;
  color: #333;
  display: -webkit-box;
  -webkit-line-clamp: 1; /* 最多显示两行 */
  -webkit-box-orient: vertical;
  overflow: hidden;
  text-overflow: ellipsis;
}

.session-info {
  display: flex;
  flex-direction: column;
  gap: 5px; /* 设置标题和时间的间距 */
}

.session-time {
  font-size: 12px;
  color: #666;
}

.loading,
.empty {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100px;
  font-size: 14px;
  color: #666;
}

.delete-button {
  padding: 0 16px; /* 移除上下内边距 */
  background-color: #ff3b30;
  color: #fff;
  border: none;
  border-radius: 4px;
  height: 30px; /* 统一高度 */
  line-height: 30px; /* 使文字垂直居中 */
  box-sizing: border-box; /* 确保内边距和边框包含在高度内 */
  font-size: 14px; /* 统一字体大小 */
  cursor: pointer;
  margin-left: 20px; /* 与左侧内容保持间距 */
}

.clear-history-button {
  position: fixed;
  bottom: 0; /* 固定在屏幕底部 */
  left: 0;
  right: 0;
  background-color: #fff; /* 背景色为白色 */
  padding: 10px 20px; /* 增加内边距 */
  box-shadow: 0 -2px 4px rgba(0, 0, 0, 0.1); /* 添加阴影 */
  z-index: 1000; /* 确保按钮在最上层 */
}

.clear-button {
  width: 100%;
  padding: 8px;
  background-color: #ff3b30;
  color: #fff;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  height: 40px; /* 设置固定高度 */
  line-height: 24px; /* 使文字垂直居中 */
}
</style>