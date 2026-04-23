<template>
  <view class="container">
	<!-- 顶部搜索栏 -->
	<view class="search-container">
	  <view class="search-bar">
	    <image src="../../static/icon/search.png" class="search-icon"></image>
	    <input
	      v-model="searchKeyword"
	      class="search-input"
	      placeholder="搜索视频内容..."
	      placeholder-class="placeholder-style"
	      @confirm="searchVideo"
	    />
	    <button class="search-button" @click="searchVideo">搜索</button>
	  </view>
	</view>
		
    <!-- 视频列表 -->
    <view class="video-list">
      <view
        v-for="(video, index) in videoList"
        :key="index"
        class="video-card"
        @click="goToVideoPage(video)"
      >
        <view class="cover-container">
          <image
            :src="require('../../static/images/' + video.videoImg)"
            mode="aspectFill"
            class="cover-image"
          ></image>
          <view class="video-duration" v-if="video.duration">00:30</view>
          <view class="cover-overlay"></view>
          <view class="cover-data">
            <view class="data-item">
              <image src="../../static/icon/like-icon.png" class="data-icon"></image>
              <text>{{ video.likesNum || 0 }}</text>
            </view>
            <view class="data-item">
              <image src="../../static/icon/comment-icon.png" class="data-icon"></image>
              <text>{{ video.commentsNum || 0 }}</text>
            </view>
            <view class="data-item">
              <image src="../../static/icon/collect-icon.png" class="data-icon"></image>
              <text>{{ video.collectNum || 0 }}</text>
            </view>
          </view>
        </view>
        
        <view class="video-info">
          <text class="video-title">{{ video.videoName }}</text>
          <view class="video-meta">
            <text class="meta-item">{{ video.author || '未知作者' }}</text>
            <text class="meta-divider">|</text>
            <text class="meta-item">{{ video.createTime || '未知时间' }}</text>
          </view>
        </view>
      </view>
      
      <!-- 空状态 -->
      <view v-if="videoList.length === 0" class="empty-state">
        <image src="../../static/icon/empty-icon.png" class="empty-icon"></image>
        <text class="empty-text">还没有收藏视频哦~</text>
      </view>
    </view>
    
    <!-- 分页组件 -->
    <view class="pagination">
      <button
        class="pagination-button prev"
        :disabled="currentPage === 1"
        @click="goToPage(currentPage - 1)"
      >
        上一页
      </button>
      
      <view class="page-numbers">
        <text
          v-for="page in visiblePages"
          :key="page"
          :class="['page-number', { active: page === currentPage }]"
          @click="goToPage(page)"
        >
          {{ page }}
        </text>
        <text v-if="totalPages > 3 && currentPage < totalPages - 1" class="page-ellipsis">...</text>
        <text
          v-if="totalPages > 3 && currentPage < totalPages - 1"
          class="page-number"
          :class="{ active: currentPage === totalPages }"
          @click="goToPage(totalPages)"
        >
          {{ totalPages }}
        </text>
      </view>
      
      <button
        class="pagination-button next"
        :disabled="currentPage === totalPages"
        @click="goToPage(currentPage + 1)"
      >
        下一页
      </button>
    </view>
  </view>
</template>

<script>
import {getStorage, setStorage} from '@/utils/storage'
export default {
  data() {
    return {
	  userId: '',
      videoList: [], // 用于存储获取到的视频列表
	  searchKeyword: '', // 搜索关键字
	  selectedGrade: '', // 选择的年级
	  selectedSubject: '', // 选择的学科
	  gradeOptions: ['一年级', '二年级', '三年级', '四年级', '五年级', '六年级', '其他'], // 年级选项
	  subjectOptions: ['语文', '数学', '英语', '其他'] // 学科选项
    };
  },
  computed: {
	  // 根据搜索关键字和筛选条件过滤视频列表
	  filteredVideoList() {
		return this.videoList.filter(video => {
		  const matchesKeyword = video.videoName.includes(this.searchKeyword);
		  return matchesKeyword;
		});
	  }
	},
  onShow() {
    this.fetchVideoList(); // 页面加载时调用获取视频列表的方法
  },
  methods: {
    async fetchVideoList() {
		var userInfo=getStorage('user');
		console.log("userId ============   " + userInfo.id);
		this.userId = userInfo.id;
      try {
        // 使用 uni.request 发送请求
        await uni.request({
          url: 'http://localhost:8080/collect/queryMyCollection', // 替换为你的后端API地址
          method: 'POST',
		  data: {
		     userId: this.userId
		  },
		   success: (res) => {
		          console.log('res', res); // 打印响应数据，检查格式
				  if (res.data.data && Array.isArray(res.data.data)) {
				    // 过滤掉 null 或无效数据
				    this.videoList = res.data.data.filter(item => item && item.videoName && item.videoUrl);
				  } else {
				    console.error('请求失败或数据格式不正确:', res);
				    this.videoList = []; // 如果数据格式不正确，设置为空数组
				  }
		      }
        });

      } catch (error) {
        console.error('请求出错:', error);
        this.videoList = []; // 如果请求出错，设置为空数组
      }
    },
	goToVideoPage(video) {
		console.log('跳转');
		console.log("id  " + video.id);
		uni.navigateTo({
			url: `/pages/videoPlayer/index?videoUrl=${encodeURIComponent(video.videoUrl)}&videoName=${encodeURIComponent(video.videoName)}&videoId=${encodeURIComponent(video.id)}&likesNum=${encodeURIComponent(video.likesNum)}&commentsNum=${encodeURIComponent(video.commentsNum)}&collectNum=${encodeURIComponent(video.collectNum)}`
		});
	},
	handleGradeChange(event) {
	  // 选择年级
	  const index = event.detail.value;
	  this.selectedGrade = this.gradeOptions[index]; // 更新选择的年级
	  this.sendFilterRequest(); // 发送筛选请求
	},
	handleSubjectChange(event) {
	  // 选择学科
	  const index = event.detail.value;
	  this.selectedSubject = this.subjectOptions[index]; // 更新选择的学科
	  this.sendFilterRequest(); // 发送筛选请求
	},
	resetFilters() {
	  // 恢复默认
	  this.selectedGrade = '';
	  this.selectedSubject = '';
	  this.fetchVideoList(); // 发送筛选请求
	},
	sendFilterRequest() {
	  // 映射年级和学科为数字
	  const gradeMap = {
		'一年级': 1,
		'二年级': 2,
		'三年级': 3,
		'四年级': 4,
		'五年级': 5,
		'六年级': 6,
		'其他': 0
	  };
	  const subjectMap = {
		'语文': 1,
		'数学': 2,
		'英语': 3,
		'其他': 0
	  };

	  const grade = this.selectedGrade ? gradeMap[this.selectedGrade] : -1;
	  const subject = this.selectedSubject ? subjectMap[this.selectedSubject] : -1;

	  // 向后端发送请求
	  uni.request({
		url: 'http://localhost:8080/video/queryVideo', // 替换为你的后端API地址
		method: 'POST',
		data: {
		  grade: grade,
		  subject: subject
		},
		success: (res) => {
		  if (res.statusCode === 200) {
			  console.log("res === " + res.data.data)
			this.videoList = res.data.data.filter(item => item && item.videoName && item.videoUrl);
			console.log('筛选请求成功:', res.data);
		  } else {
			console.error('筛选请求失败:', res.data);
			this.videoList = []; // 如果数据格式不正确，设置为空数组
		  }
		},
		fail: (error) => {
		  console.error('筛选请求出错:', error);
		}
	  });
	}
  }
};
</script>

<style>
/* 全局样式 */
.video-page {
  padding: 20rpx 24rpx;
  background-color: #f5f5f5;
  min-height: 100vh;
}

/* 搜索栏样式 */
.search-container {
  margin-bottom: 24rpx;
}

.search-bar {
  display: flex;
  align-items: center;
  background-color: #fff;
  border-radius: 48rpx;
  padding: 0 24rpx;
  height: 80rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
}

.search-icon {
  width: 36rpx;
  height: 36rpx;
  margin-right: 16rpx;
}

.search-input {
  flex: 1;
  height: 100%;
  font-size: 28rpx;
}

.placeholder-style {
  color: #999;
}

.search-button {
  background-color: #1989fa;
  color: #fff;
  border-radius: 40rpx;
  padding: 0 32rpx;
  height: 64rpx;
  line-height: 64rpx;
  font-size: 28rpx;
  margin-left: 16rpx;
}

/* 筛选工具栏 */
.filter-container {
  display: flex;
  align-items: center;
  margin-bottom: 24rpx;
  flex-wrap: wrap;
  gap: 16rpx;
}

.filter-picker {
  flex: 1;
  min-width: 200rpx;
  max-width: 300rpx;
}

.filter-item {
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #fff;
  border-radius: 40rpx;
  padding: 16rpx 24rpx;
  font-size: 26rpx;
  color: #333;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
}

.arrow-icon {
  width: 32rpx;
  height: 32rpx;
  margin-left: 8rpx;
}

.reset-button {
  display: flex;
  align-items: center;
  background-color: #fff;
  border-radius: 40rpx;
  padding: 16rpx 24rpx;
  font-size: 26rpx;
  color: #666;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
}

.reset-icon {
  width: 28rpx;
  height: 28rpx;
  margin-right: 8rpx;
}

/* 视频列表 */
.video-list {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24rpx;
  margin-bottom: 40rpx;
}

.video-card {
  background-color: #fff;
  border-radius: 16rpx;
  overflow: hidden;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.08);
}

.cover-container {
  position: relative;
  width: 100%;
  aspect-ratio: 16/9;
}

.cover-image {
  width: 100%;
  height: 100%;
  display: block;
}

.cover-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 80rpx;
  background: linear-gradient(transparent, rgba(0, 0, 0, 0.6));
}

.video-duration {
  position: absolute;
  top: 12rpx;
  right: 12rpx;
  background-color: rgba(0, 0, 0, 0.6);
  color: #fff;
  font-size: 22rpx;
  padding: 4rpx 12rpx;
  border-radius: 20rpx;
}

.cover-data {
  position: absolute;
  bottom: 12rpx;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-around;
  padding: 0 20rpx;
  z-index: 2;
}

.data-item {
  display: flex;
  align-items: center;
  color: #fff;
  font-size: 22rpx;
}

.data-icon {
  width: 32rpx;
  height: 32rpx;
  margin-right: 6rpx;
}

.video-info {
  padding: 20rpx;
}

.video-title {
  font-size: 28rpx;
  color: #333;
  font-weight: 500;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  text-overflow: ellipsis;
  margin-bottom: 12rpx;
  line-height: 1.4;
}

.video-meta {
  display: flex;
  align-items: center;
  font-size: 22rpx;
  color: #999;
}

.meta-item {
  max-width: 120rpx;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.meta-divider {
  margin: 0 12rpx;
}

/* 空状态 */
.empty-state {
  grid-column: 1 / -1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 80rpx 0;
}

.empty-icon {
  width: 180rpx;
  height: 180rpx;
  margin-bottom: 32rpx;
  opacity: 0.6;
}

.empty-text {
  font-size: 28rpx;
  color: #999;
}

/* 分页组件 */
.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  margin: 40rpx 0;
}

.pagination-button {
  padding: 12rpx 24rpx;
  background-color: #fff;
  color: #1989fa;
  border: 1rpx solid #1989fa;
  border-radius: 8rpx;
  font-size: 26rpx;
  margin: 0 12rpx;
}

.pagination-button:disabled {
  opacity: 0.5;
}

.page-numbers {
  display: flex;
  align-items: center;
  margin: 0 12rpx;
}

.page-number {
  padding: 12rpx 20rpx;
  margin: 0 4rpx;
  font-size: 26rpx;
  color: #333;
  border-radius: 8rpx;
  min-width: 40rpx;
  text-align: center;
}

.page-number.active {
  background-color: #1989fa;
  color: #fff;
}

.page-ellipsis {
  padding: 0 8rpx;
  color: #999;
}
</style>