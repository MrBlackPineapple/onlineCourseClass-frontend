<template>
  <view class="result-container">
    <!-- 顶部装饰元素 -->
    <view class="decoration-top"></view>
    
    <!-- 结果图标 -->
        <view class="result-icon">
          <image class="avatar-img" :src="avatar" mode="aspectFill"></image>
        </view>
    
    <!-- 结果提示 -->
    <view class="result-message">
      <text v-if="allCorrect" class="success-text">恭喜你，全部答对了！</text>
      <text v-else class="warning-text">再接再厉，继续加油！</text>
    </view>
    
    <!-- 正确率展示 -->
    <view class="accuracy-container">
      <view class="accuracy-progress">
        <view class="progress-bar" :style="{width: accuracy + '%'}"></view>
      </view>
      <text class="accuracy-text">正确率: {{ correctCount }}/{{ totalCount }} ({{ accuracy }}%)</text>
    </view>
    
    <!-- 结果总结卡片 -->
    <view class="summary-card">
      <view class="summary-item correct">
        <text class="summary-count">{{ correctCount }}</text>
        <text class="summary-label">正确</text>
      </view>
      <view class="summary-item wrong">
        <text class="summary-count">{{ totalCount - correctCount }}</text>
        <text class="summary-label">错误</text>
      </view>
      <view class="summary-item total">
        <text class="summary-count">{{ totalCount }}</text>
        <text class="summary-label">总计</text>
      </view>
    </view>
    
    <!-- 按钮区域 -->
    <view class="button-group">
      <button class="action-button view-detail" @click="viewAnalysis">
        <text>查看解析</text>
      </button>
      <button class="action-button go-back" @click="goBack">
        <text>返回首页</text>
      </button>
    </view>
    
    <!-- 底部装饰元素 -->
    <view class="decoration-bottom"></view>
  </view>
</template>

<script>
import { getStorage, setStorage } from '@/utils/storage';

export default {
  data() {
    return {
      allCorrect: false,
      correctCount: 0,
      totalCount: 0,
      accuracy: 0,
      resultData: null,
      questions: [],
      answers: [],
	  avatar: '',
	  userId: ''
    };
  },
  onLoad() {
    const res = getStorage('exerciseResult');
    if (res) {
      this.resultData = res.data;
      this.totalCount = this.resultData.length;
      this.correctCount = this.resultData.filter(item => item.isRight === 1).length;
      this.accuracy = Math.round((this.correctCount / this.totalCount) * 100);
      this.allCorrect = this.correctCount === this.totalCount;
      this.getUserInfo();
      setStorage('exerciseAnalysisData', {
        questions: this.resultData,
        sessionId: this.resultData[0]?.deepseekQuestion?.sessionId || ''
      });
    }
  },
  methods: {
    viewAnalysis() {
      uni.navigateTo({
        url: `/pages/exercise/exerciseAnalysis/index`
      });
    },
    goBack() {
      uni.switchTab({
        url: `/pages/exercise/index`
      });
    },
	getUserInfo() {
	  const userInfo = getStorage('user');
	  console.log("userId ============   " + userInfo.id);
	  this.userId = userInfo.id;
	  
	  uni.request({
	    url: "http://localhost:8080/user/getUserInfo",
	    method: "POST",
	    data: {
	      userId: this.userId
	    },
	    success: (r) => {  // 使用箭头函数保持this上下文
	      console.log("rrrrrrrrr" + r.data.data);
	      this.avatar = r.data.data.userAvatar;
	      console.log("avatar" + this.avatar);
	      
	      // 强制更新视图（可选）
	      this.$forceUpdate();
	    },
	    fail: () => {
	      uni.showToast({
	        title: "网络错误",
	        icon: "error",
	      });
	    },
	  });
	}
  }
};
</script>

<style scoped>
.result-container {
  padding: 40rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: 100vh;
  background: linear-gradient(to bottom, #f8faff, #ffffff);
  position: relative;
}

.decoration-top {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 200rpx;
  background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
  border-bottom-left-radius: 50% 30%;
  border-bottom-right-radius: 50% 30%;
  z-index: 0;
}

.decoration-bottom {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 150rpx;
  background: linear-gradient(135deg, #2575fc 0%, #6a11cb 100%);
  border-top-left-radius: 50% 30%;
  border-top-right-radius: 50% 30%;
  z-index: 0;
}

.result-icon {
  width: 180rpx;
  height: 180rpx;
  margin: 40rpx 0 30rpx;
  background-color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 10rpx 30rpx rgba(37, 117, 252, 0.2);
  z-index: 1;
}

.result-icon image {
  width: 100rpx;
  height: 100rpx;
}

.result-message {
  margin-bottom: 40rpx;
  text-align: center;
  z-index: 1;
}

.success-text {
  font-size: 38rpx;
  color: #4CAF50;
  font-weight: bold;
  letter-spacing: 1rpx;
}

.warning-text {
  font-size: 38rpx;
  color: #FF9800;
  font-weight: bold;
  letter-spacing: 1rpx;
}

.accuracy-container {
  width: 100%;
  margin-bottom: 60rpx;
  z-index: 1;
}

.accuracy-progress {
  width: 100%;
  height: 20rpx;
  background-color: #e0e0e0;
  border-radius: 10rpx;
  margin-bottom: 20rpx;
  overflow: hidden;
}

.progress-bar {
  height: 100%;
  background: linear-gradient(to right, #4CAF50, #8BC34A);
  border-radius: 10rpx;
  transition: width 0.5s ease;
}

.accuracy-text {
  font-size: 32rpx;
  color: #555;
  text-align: center;
  display: block;
}

.summary-card {
  display: flex;
  justify-content: space-around;
  width: 100%;
  background-color: white;
  border-radius: 20rpx;
  padding: 30rpx 0;
  margin-bottom: 60rpx;
  box-shadow: 0 10rpx 30rpx rgba(0, 0, 0, 0.05);
  z-index: 1;
}

.summary-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 0 30rpx;
}

.summary-count {
  font-size: 44rpx;
  font-weight: bold;
  margin-bottom: 10rpx;
}

.summary-label {
  font-size: 28rpx;
  color: #777;
}

.correct .summary-count {
  color: #4CAF50;
}

.wrong .summary-count {
  color: #F44336;
}

.total .summary-count {
  color: #2196F3;
}

.button-group {
  display: flex;
  flex-direction: column;
  width: 100%;
  gap: 30rpx;
  z-index: 1;
}

.action-button {
  color: white;
  padding: 25rpx;
  border-radius: 50rpx;
  font-size: 32rpx;
  width: 100%;
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: center;
  border: none;
  box-shadow: 0 5rpx 15rpx rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.action-button:active {
  transform: translateY(2rpx);
  box-shadow: 0 2rpx 5rpx rgba(0, 0, 0, 0.1);
}

.action-button text {
  margin-right: 15rpx;
}

.action-button image {
  width: 36rpx;
  height: 36rpx;
}

.view-detail {
  background: linear-gradient(to right, #2196F3, #21CBF3);
}

.go-back {
  background: linear-gradient(to right, #FF9800, #FFC107);
}

.avatar-img {
  width: 300rpx;
  height: 300rpx;
  border-radius: 50%;
  background-color: #eeeeee;
}

</style>