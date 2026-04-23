<template>
  <view class="rank-page">
    <!-- 顶部导航 -->
    <!-- <view class="rank-header">
      <text class="title">学习排行榜</text>
    </view> -->
    
    <!-- 主选项卡 -->
    <view class="tabs">
      <view 
        :class="['tab', { active: activeTab === 'checkin' }]"
        @click="activeTab = 'checkin'"
      >
        打卡榜
      </view>
      <view 
        :class="['tab', { active: activeTab === 'points' }]"
        @click="activeTab = 'points'"
      >
        积分榜
      </view>
    </view>
    
    <!-- 打卡排行榜 -->
    <view v-if="activeTab === 'checkin'" class="rank-container">
      <!-- 打卡子选项卡 -->
      <view class="sub-tabs">
        <view 
          :class="['sub-tab', { active: checkinSubTab === 'consecutive' }]"
          @click="checkinSubTab = 'consecutive'"
        >
          <image src="../../static/icon/fire.png" class="tab-icon"></image>
          <text>连续打卡</text>
        </view>
        <view 
          :class="['sub-tab', { active: checkinSubTab === 'total' }]"
          @click="checkinSubTab = 'total'"
        >
          <image src="../../static/icon/calendar.png" class="tab-icon"></image>
          <text>总打卡</text>
        </view>
      </view>
      
      <!-- 连续打卡天数榜 -->
      <view v-if="checkinSubTab === 'consecutive'" class="rank-card">
        <view class="card-header">
          <text class="header-text">连续打卡榜</text>
          <text class="header-tip">坚持就是力量</text>
        </view>
        <view class="rank-list">
          <view 
            v-for="(item, index) in consecutiveRank" 
            :key="index"
            :class="['rank-item', { current: item.user.id === currentUserId }]"
          >
            <view class="rank-index">
              <text v-if="index < 3" class="medal-icon">{{ ['🔥', '🔥', '🔥'][index] }}</text>
              <text v-else>{{ index + 1 }}</text>
            </view>
            <image :src="getAvatarUrl(item.user.userAvatar)" class="avatar"></image>
            <view class="user-info">
              <text class="name">{{ item.user.name }}</text>
              <text class="sub-info">{{ item.user.userNum || '未知学号' }}</text>
            </view>
            <view class="rank-value">
              <text class="highlight">{{ item.checkin.checkinNum }}</text>
              <text class="sub-text">天</text>
            </view>
          </view>
        </view>
      </view>
      
      <!-- 总打卡天数榜 -->
      <view v-if="checkinSubTab === 'total'" class="rank-card">
        <view class="card-header">
          <text class="header-text">总打卡榜</text>
          <text class="header-tip">积跬步以至千里</text>
        </view>
        <view class="rank-list">
          <view 
            v-for="(item, index) in totalCheckinRank" 
            :key="index"
            :class="['rank-item', { current: item.user.id === currentUserId }]"
          >
            <view class="rank-index">
              <text v-if="index < 3" class="medal-icon">{{ ['🏆', '🥈', '🥉'][index] }}</text>
              <text v-else>{{ index + 1 }}</text>
            </view>
            <image :src="getAvatarUrl(item.user.userAvatar)" class="avatar"></image>
            <view class="user-info">
              <text class="name">{{ item.user.name }}</text>
              <text class="sub-info">已坚持{{ item.checkin.checkinSum }}天</text>
            </view>
            <view class="rank-value">
              <text class="highlight">{{ item.checkin.checkinSum }}</text>
              <text class="sub-text">天</text>
            </view>
          </view>
        </view>
      </view>
    </view>
    
    <!-- 积分排行榜 -->
    <view v-if="activeTab === 'points'" class="rank-container">
      <view class="rank-card">
        <view class="card-header">
          <image src="../../static/icon/rank-star.png" class="header-icon"></image>
          <text class="header-text">学习积分榜</text>
        </view>
        <view class="rank-list">
          <view 
            v-for="(item, index) in pointsRank" 
            :key="index"
            :class="['rank-item', { current: item.id === currentUserId }]"
          >
            <view class="rank-index">
              <text v-if="index < 3" class="medal-icon">{{ ['🥇', '🥈', '🥉'][index] }}</text>
              <text v-else>{{ index + 1 }}</text>
            </view>
            <image :src="getAvatarUrl(item.userAvatar)" class="avatar"></image>
            <view class="user-info">
              <text class="name">{{ item.name }}</text>
              <text class="sub-info">{{ item.userNum || '未知学号' }}</text>
            </view>
            <view class="rank-value">
              <text class="highlight">{{ item.point }}</text>
              <text class="sub-text">积分</text>
            </view>
          </view>
        </view>
      </view>
    </view>
	
	<!-- 固定在底部的当前用户信息 -->
	    <view class="current-user-footer">
	      <view class="current-user-card">
	        <view class="rank-index">
	          <text v-if="getCurrentUserRank() > 0 && getCurrentUserRank() <= 50">{{ getCurrentUserRank() }}</text>
	          <text v-else>未上榜</text>
	        </view>
	        <image :src="getAvatarUrl(currentUserAvatar)" class="avatar"></image>
	        <view class="user-info">
	          <text class="name">{{ currentUserName }}</text>
	          <text class="sub-info">{{ currentUserNum || '未知学号' }}</text>
	        </view>
	        <view class="rank-value">
			  <text class="highlight">
				{{ activeTab === 'checkin' ? 
				  (checkinSubTab === 'consecutive' ? currentConsecutiveDays : currentTotalDays) 
				  : currentPoints 
				}}
			  </text>
			  <text class="sub-text">
				{{ activeTab === 'checkin' ? '天' : '积分' }}
			  </text>
			</view>
	      </view>
	    </view>
	  </view>
  </view>
</template>

<script>
import { getStorage } from '@/utils/storage';
export default {
  data() {
    return {
      activeTab: 'checkin',
      checkinSubTab: 'consecutive', // 打卡榜子选项卡
      currentUserId: '',
	  currentUserName: '',
	  currentUserNum: '',
	  currentUserAvatar: '',
	  currentUserConsecutiveDaysRank: 0, // 当前用户排名
	  currentUserTotalDaysRank: 0,
	  currentUserPointsRank: 0,
	  currentConsecutiveDays: 0, // 当前用户连续打卡天数
	  currentTotalDays: 0, // 当前用户总打卡天数
	  currentPoints: 0, // 当前用户积分
      consecutiveRank: [], // 连续打卡天数榜
      totalCheckinRank: [], // 总打卡天数榜
      pointsRank: [], // 积分榜
    }
  },
  onLoad() {
    this.loadUserData();
    this.loadRankData();
  },
  methods: {// 获取当前用户在当前榜单的排名
    getCurrentUserRank() {		
      if (this.activeTab === 'checkin') {
        return this.checkinSubTab === 'consecutive' 
          ? this.currentUserConsecutiveDaysRank 
          : this.currentUserTotalDaysRank;
      } else {
        return this.currentUserPointsRank;
      }
    },
	// 获取当前用户在当前榜单的值
	getCurrentUserValue() {
		  if (this.activeTab === 'checkin') {
			return this.checkinSubTab === 'consecutive' 
			  ? this.currentConsecutiveDays 
			  : this.currentTotalDays;
		  } else {
			return this.currentPoints;
		  }
		},
    loadUserData() {
      const user = getStorage('user');
      this.currentUserId = user ? user.id : '';
	  if (user) {
		  this.currentUserId = user.id;
		  this.currentUserName = user.name;
		  this.currentUserNum = user.userNum;
		  this.currentUserAvatar = user.userAvatar;
		  console.log("111 === " + this.currentUserAvatar);
		}
    },
    getAvatarUrl(avatar) {
      if (!avatar) return '/static/images/user/default-avatar.png';
      return `${avatar}`;
    },
    async loadRankData() {
      uni.showLoading({ title: '加载中...' });
      try {
        // 获取连续打卡榜
        const consecutiveRes = await uni.request({
          url: 'http://localhost:8080/rank/getCheckinRankList',
          method: 'POST',
          data: {
            userId: this.currentUserId
          }
        });
        
        // 获取总打卡榜
        const totalRes = await uni.request({
          url: 'http://localhost:8080/rank/getCheckinSumRankList',
          method: 'POST',
          data: {
            userId: this.currentUserId
          }
        });
        
        // 获取积分排行榜
        const pointsRes = await uni.request({
          url: 'http://localhost:8080/rank/getPointRankList',
          method: 'POST',
          data: {
            userId: this.currentUserId
          }
        });
        
        if (consecutiveRes[1].statusCode === 200) {
          this.consecutiveRank = consecutiveRes[1].data.data.checkinRankVOList || [];
		  // 设置当前用户连续打卡数据
			if (consecutiveRes[1].data.data.selfCheckin) {
			  this.currentConsecutiveDays = consecutiveRes[1].data.data.selfCheckin.checkin.checkinNum || 0;
			  this.currentUserConsecutiveDaysRank = consecutiveRes[1].data.data.selfCheckin.userRankNum || 0;
			  this.currentUserName = consecutiveRes[1].data.data.selfCheckin.user.name;
			  this.currentUserNum = consecutiveRes[1].data.data.selfCheckin.user.userNum;
			  this.currentUserAvatar = consecutiveRes[1].data.data.selfCheckin.user.userAvatar;
			}
        }
        
        if (totalRes[1].statusCode === 200) {
          this.totalCheckinRank = totalRes[1].data.data.checkinRankVOList || [];
		  // 设置当前用户总打卡数据
			if (totalRes[1].data.data.selfCheckin) {
			  this.currentTotalDays = totalRes[1].data.data.selfCheckin.checkin.checkinSum || 0;
			  this.currentUserTotalDaysRank = totalRes[1].data.data.selfCheckin.userRankNum || 0;
			  this.currentUserName = consecutiveRes[1].data.data.selfCheckin.user.name;
			  this.currentUserNum = consecutiveRes[1].data.data.selfCheckin.user.userNum;
			  this.currentUserAvatar = consecutiveRes[1].data.data.selfCheckin.user.userAvatar;
			}
        }
        
        if (pointsRes[1].statusCode === 200) {
          this.pointsRank = pointsRes[1].data.data.userList || [];
		  // 设置当前用户积分数据
			if (pointsRes[1].data.data.selfUser) {
			  this.currentPoints = pointsRes[1].data.data.selfUser.point || 0;
			  this.currentUserPointsRank = pointsRes[1].data.data.userRankNum || 0;
			  this.currentUserName = pointsRes[1].data.data.selfUser.name;
			  this.currentUserNum = pointsRes[1].data.data.selfUser.userNum;
			  this.currentUserAvatar = pointsRes[1].data.data.selfUser.userAvatar;
			}
        }
      } catch (error) {
        console.error('加载排行榜失败:', error);
      } finally {
        uni.hideLoading();
      }
    }
  }
}
</script>

<style>
.rank-page {
  padding: 20rpx;
  background-color: #f5f9ff;
  min-height: 100vh;
  padding-bottom: 160rpx; /* 为底部固定区域留出空间 */
}
.rank-header {
  padding: 30rpx 0;
  text-align: center;
}

.title {
  font-size: 40rpx;
  font-weight: bold;
  color: #333;
}

.tabs {
  display: flex;
  margin: 20rpx 0 30rpx;
  background-color: #fff;
  border-radius: 50rpx;
  padding: 8rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
}

.tab {
  flex: 1;
  text-align: center;
  padding: 20rpx;
  font-size: 30rpx;
  color: #666;
  border-radius: 40rpx;
  transition: all 0.3s;
}

.tab.active {
  background: linear-gradient(135deg, #4b6cb7, #182848);
  color: #fff;
  font-weight: bold;
}

/* 打卡子选项卡样式 */
.sub-tabs {
  display: flex;
  margin: 0 0 20rpx;
  background-color: #fff;
  border-radius: 50rpx;
  padding: 8rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
}

.sub-tab {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 15rpx;
  font-size: 28rpx;
  color: #666;
  border-radius: 40rpx;
  transition: all 0.3s;
}

.sub-tab.active {
  background: linear-gradient(135deg, #6a11cb, #2575fc);
  color: #fff;
  font-weight: bold;
}

.tab-icon {
  width: 30rpx;
  height: 30rpx;
  margin-right: 10rpx;
}

.rank-card {
  background-color: #fff;
  border-radius: 20rpx;
  padding: 20rpx;
  margin-bottom: 30rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
}

.card-header {
  display: flex;
  align-items: center;
  padding: 15rpx 0;
  border-bottom: 1rpx solid #eee;
  margin-bottom: 20rpx;
}

.header-icon {
  width: 40rpx;
  height: 40rpx;
  margin-right: 15rpx;
}

.header-text {
  font-size: 32rpx;
  font-weight: bold;
  color: #333;
}

.header-tip {
  font-size: 24rpx;
  color: #999;
  margin-left: 15rpx;
}

.rank-list {
  padding: 0 10rpx;
}

.rank-item {
  display: flex;
  align-items: center;
  padding: 25rpx 0;
  border-bottom: 1rpx solid #f5f5f5;
}

.rank-item.current {
  background-color: #e6f2ff;
  border-radius: 12rpx;
  margin: 10rpx 0;
  padding: 25rpx 15rpx;
}

.rank-index {
  width: 60rpx;
  text-align: center;
  font-size: 34rpx;
  font-weight: bold;
  color: #666;
}

.medal-icon {
  font-size: 40rpx;
}

.avatar {
  width: 80rpx;
  height: 80rpx;
  border-radius: 50%;
  margin: 0 20rpx;
  border: 2rpx solid #eee;
}

.user-info {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.name {
  font-size: 30rpx;
  color: #333;
  margin-bottom: 5rpx;
  font-weight: 500;
}

.sub-info {
  font-size: 24rpx;
  color: #999;
}

.rank-value {
  text-align: right;
  min-width: 120rpx;
}

.highlight {
  font-size: 32rpx;
  font-weight: bold;
  color: #4b6cb7;
  display: block;
}

.sub-text {
  font-size: 22rpx;
  color: #999;
  display: block;
}

/* 固定在底部的当前用户信息 */
.current-user-footer {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 20rpx;
  background-color: #fff;
  box-shadow: 0 -4rpx 12rpx rgba(0, 0, 0, 0.1);
  z-index: 100;
}

.current-user-card {
  display: flex;
  align-items: center;
  padding: 20rpx;
  background-color: #e6f2ff;
  border-radius: 16rpx;
  border: 2rpx solid #4b6cb7;
}

.current-user-card .rank-index {
  color: #4b6cb7;
  font-weight: bold;
}

.current-user-card .avatar {
  border-color: #4b6cb7;
}

.current-user-card .name {
  color: #333;
  font-weight: bold;
}

.current-user-card .highlight {
  color: #4b6cb7;
  font-size: 36rpx;
}
</style>