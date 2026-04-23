<template>
  <view class="floating-checkin" @tap="goToCheckin">
      <view class="checkin-button">
        <image src="../../static/icon/checkin.png" class="checkin-icon"></image>
        <text>去打卡</text>
      </view>
    </view>
</template>

<script>
export default {
	data() {
	    return {
	      showReminder: true
	    }
	  },
  methods: {
    goToCheckin() {
      uni.navigateTo({
        url: '/pages/checkin/index'
      });
    }
  }
};
</script>

<style>
.floating-checkin {
  position: fixed;
  right: 30rpx;
  bottom: 120rpx;
  z-index: 999;
}

.checkin-button {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 120rpx;
  height: 120rpx;
  background: linear-gradient(135deg, #1989fa, #36b5ff);
  border-radius: 50%;
  box-shadow: 0 8rpx 24rpx rgba(25, 137, 250, 0.3);
  color: #fff;
  font-size: 24rpx;
}

.checkin-icon {
  width: 48rpx;
  height: 48rpx;
  margin-bottom: 8rpx;
}

/* 新增小红点样式 */
.reminder-badge {
  position: absolute;
  top: 0;
  right: 0;
  width: 20rpx;
  height: 20rpx;
  background-color: #f56c6c;
  border-radius: 50%;
  border: 2rpx solid #fff;
}
</style>