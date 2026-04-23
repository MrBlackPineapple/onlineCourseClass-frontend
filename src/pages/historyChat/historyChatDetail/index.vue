<template>
  <view class="chat-container">
    <!-- 消息展示区域 -->
    <scroll-view class="message-area" scroll-y="true" scroll-with-animation :scroll-top="scrollTop">
      <view v-for="(message, index) in messages" :key="index" class="message-item">
        <view :class="['message-bubble', message.sender === 'user' ? 'user-message' : 'bot-message']">
          <text >{{ message.text }}</text>
          <text class="message-time">{{ formatMessageTime(message.timestamp) }}</text>
        </view>
      </view>
    </scroll-view>
	
	
	<!-- 底部按钮区域 -->
	<view class="bottom-area">
	  <!-- 输入框和发送/取消按钮 -->
	  <view class="input-group">
	    <input
	      v-model="inputText"
	      class="input-box"
	      placeholder="请输入消息..."
	      placeholder-class="placeholder"
	      confirm-type="send"
	      @confirm="sendMessage"
	    />
	    <button class="send-button" @click="sendMessage" :disabled="!inputText.trim()">
	      <image src="../../../static/icon/send-active.png" v-if="inputText.trim()" class="send-icon"></image>
	      <image src="../../../static/icon/send.png" v-else class="send-icon"></image>
	    </button>
	    <button class="cancel-button" @click="endSession">结束</button>
	  </view>
	</view>
  </view>
</template>

<script>
import {getStorage, setStorage} from '@/utils/storage'
export default {
  data() {
    return {
      inputText: '', // 用户输入的文本
      messages: [] ,// 消息列表，包含用户和机器人的消息
	  userId: '',
	  sessionId: ''
    };
  },
  onLoad(options) {
	  //显示加载框
	  uni.showLoading({
	  						  title: '加载中'
	  					  });
      // 获取传递的 sessionId
      this.sessionId = decodeURIComponent(options.sessionId);
      // 获取用户ID
      const userInfo = getStorage('user');
      this.userId = userInfo.id;
      // 加载会话消息
      this.loadSessionMessages();
	  uni.hideLoading();
    },
  methods: {
    async sendMessage() {
      if (!this.inputText.trim()) {
        uni.showToast({
          title: '消息不能为空',
          icon: 'none'
        });
        return;
      }

      // 将用户消息添加到消息列表
      this.messages.push({ text: this.inputText, sender: 'user' });

      // 清空输入框
      const userMessage = this.inputText;
      this.inputText = '';
	  this.scrollToBottom();	
		
      try {
        uni.request({
          url: 'http://localhost:8080/chat/deepseekAnswer', // 替换为你的后端API地址
          method: 'POST',
          data: {
            message: userMessage,
			userId: this.userId,
			sessionId: this.sessionId
          },
		  success: (res) => {
		  	console.log("1111111111111res === " + res)
		    if (res.statusCode === 200) {
		  	console.log("res.data.data === " + res.data.data)
		  	// 将机器人回复添加到消息列表
		  	// 解析返回的 data 字段
		      const data = JSON.parse(res.data.data);
		  	console.log("data ===== " + data);
		      const content = data.choices[0].message.content;
		  	console.log("content ===== " + content);
		  	this.messages.push({ text: content, sender: 'AI小助手' });
			this.scrollToBottom();
		    } else {
		  	uni.showToast({
		  	  title: '发送失败',
		  	  icon: 'none'
		  	});
		    }
		  }
        });
      } catch (error) {
        console.error('发送消息时出错:', error);
        uni.showToast({
          title: '发送失败',
          icon: 'none'
        });
      }
    },
	async endSession(){
		//清空消息列表
		this.showInput = false;
		try {
			uni.request({
			  url: 'http://localhost:8080/chat/endSession', // 替换为你的后端API地址
			  method: 'POST',
			  data: {
				sessionId: this.sessionId,
			  },
			  success: (res) => {
				if (res.statusCode === 200) {
				uni.showToast({
				  title: '本次提问结束',
				  icon: 'none'
				});
				this.messages = [];
				this.sessionId = '';
				}
				this.goBack();
			  }
			});
		}catch (error) {
			console.error('请求出错:', error);
		}
	},
	// 加载会话消息
	async loadSessionMessages() {
	  try {
		uni.request({
		  url: 'http://localhost:8080/chat/querySessionMessages', // 替换为你的后端API地址
		  method: 'POST',
		  data: {
			sessionId: this.sessionId,
			userId: this.userId
		  },
		  success: (res) => {
			if (res.statusCode === 200) {
				// 解析后端返回的数据
				const dataList = res.data.data;
				// 遍历数据列表
				dataList.forEach((item) => {
					// 提取 userMessage
					const userMessage = item.userMessage;
					console.log("item=== " + item);
					console.log("=== " + userMessage);
					// 提取并解析 deepseekMessage
					const deepseekMessage = JSON.parse(item.deepseekMessage);
					const deepseekContent = deepseekMessage.choices[0].message.content;
		  
					// 将 userMessage 和 deepseekContent 添加到 messages 数组
					this.messages.push({ text: userMessage, sender: 'user' });
					this.messages.push({ text: deepseekContent, sender: 'AI小助手' });
				});
			} else {
			  uni.showToast({
				title: '加载消息失败',
				icon: 'none',
			  });
			}
		  }
		});
	  } catch (error) {
		console.error('加载消息出错:', error);
		uni.showToast({
		  title: '加载消息出错，请检查网络',
		  icon: 'none',
		});
	  }
	},
	// 返回历史提问页面
	goBack() {
	  uni.navigateBack();
	},
	scrollToBottom() {
	  this.$nextTick(() => {
	    setTimeout(() => {
	      this.scrollTop = 99999; // 确保滚动到底部
	    }, 100);
	  });
	},
	
	formatMessageTime(timestamp) {
	  if (!timestamp) return '';
	  const date = new Date(timestamp);
	  return `${date.getHours()}:${date.getMinutes().toString().padStart(2, '0')}`;
	}
  }
};
</script>

<style scoped>
.chat-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  padding: 20px 20px 10px;
  box-sizing: border-box;
}

/* 消息区域 */
.message-area {
  flex: 1;
  padding: 20rpx 24rpx;
  overflow-y: auto;
  box-sizing: border-box;
}

.message-item {
  margin-bottom: 24rpx;
  display: flex;
}

.message-bubble {
  max-width: 70%;
  padding: 16rpx 24rpx;
  border-radius: 16rpx;
  word-break: break-word;
  position: relative;
  line-height: 1.6;
}

.user-message {
  background-color: #1989fa;
  color: #fff;
  margin-left: auto;
  border-bottom-right-radius: 4rpx;
   font-size: 32rpx;
}

.bot-message {
  background-color: #fff;
  color: #333;
  margin-right: auto;
  border-bottom-left-radius: 4rpx;
  box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.05);
   font-size: 32rpx;
}

.message-time {
  display: block;
  font-size: 20rpx;
  color: rgba(255, 255, 255, 0.7);
  margin-top: 8rpx;
  text-align: right;
}

.bot-message .message-time {
  color: #999;
}

/* 底部区域 */
.bottom-area {
  padding: 16rpx 24rpx;
  background-color: #fff;
  border-top: 1rpx solid #eee;
  box-shadow: 0 -4rpx 12rpx rgba(0, 0, 0, 0.02);
}

.button-group {
  display: flex;
  gap: 20rpx;
}

.action-button {
  flex: 1;
  height: 80rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 40rpx;
  font-size: 28rpx;
  border: none;
}

.action-button.primary {
  background-color: #1989fa;
  color: #fff;
}

.action-button.secondary {
  background-color: #fff;
  color: #1989fa;
  border: 1rpx solid #1989fa;
}

.button-icon {
  width: 40rpx;
  height: 40rpx;
  margin-right: 8rpx;
}

.input-group {
  display: flex;
  align-items: center;
  gap: 12rpx;
}

.input-box {
  flex: 1;
  height: 80rpx;
  padding: 0 24rpx;
  background-color: #f5f5f5;
  border-radius: 40rpx;
  font-size: 28rpx;
}

.placeholder {
  color: #ccc;
}

.send-button {
  width: 80rpx;
  height: 80rpx;
  border-radius: 50%;
  background-color: #ffffff;
  border: none;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0;
}

.send-icon {
  width: 72rpx;
  height: 72rpx;
}

.cancel-button {
  width: 120rpx;
  height: 80rpx;
  border-radius: 40rpx;
  background-color: #ff5500;
  color: #ffffff;
  font-size: 28rpx;
  border: none;
}
</style>