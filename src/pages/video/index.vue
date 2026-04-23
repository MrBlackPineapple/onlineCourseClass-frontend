<template>
  <view class="video-page">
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

    <!-- 筛选工具栏 -->
    <view class="filter-container">
      <picker
        mode="selector"
        :range="gradeOptions"
        @change="handleGradeChange"
        class="filter-picker"
      >
        <view class="filter-item">
          <text>{{ selectedGrade || '全部年级' }}</text>
          <image src="../../static/icon/arrow-down.png" class="arrow-icon"></image>
        </view>
      </picker>
      
      <picker
        mode="selector"
        :range="subjectOptions"
        @change="handleSubjectChange"
        class="filter-picker"
      >
        <view class="filter-item">
          <text>{{ selectedSubject || '全部学科' }}</text>
          <image src="../../static/icon/arrow-down.png" class="arrow-icon"></image>
        </view>
      </picker>
      
      <button
        v-if="selectedGrade || selectedSubject"
        class="reset-button"
        @click="resetFilters"
      >
        <image src="../../static/icon/reset-icon.png" class="reset-icon"></image>
        重置
      </button>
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
        <text class="empty-text">暂无相关视频，换个条件试试吧~</text>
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
	<floating-checkin></floating-checkin>
  </view>
</template>

<script>
import floatingCheckin from '@/components/floating-checkin/floating-checkin.vue';

export default {
	components: {
	    floatingCheckin
	  },
  data() {
    return {
      videoList: [], // 用于存储获取到的视频列表
	  searchKeyword: '', // 搜索关键字
	  selectedGrade: '', // 选择的年级
	  selectedSubject: '', // 选择的学科
	  gradeOptions: ['一年级上册', '一年级下册', '二年级上册', '二年级下册', '三年级上册', '三年级下册', '四年级上册', '四年级下册', '五年级上册', '五年级下册', '六年级上册', '六年级下册', '其他'], // 年级选项
	  subjectOptions: ['语文', '数学', '英语', '道德与法治', '科学', '其他'] ,// 学科选项
	  currentPage: 1, // 当前页码
	  pageSize: 100, // 每页大小
      totalPages: 1, // 总页数
	  isFiltered: false,
	  isSearched: false,
	  backToFirstPage: false
    };
  },
  computed: {
	  //根据搜索关键字和筛选条件过滤视频列表
	  handleIsSearched() {
		if(this.searchKeyword != '') {
			this.isSearched = true;
		} else {
			this.isSearched = false;
		}

		console.log(this.isSearched);
		
		// if (this.searchKeyword === '') {
		// 	this.currentPage = 1;
		// 	console.log("currentPage == " + this.currentPage);
		// 	//this.backToFirstPage = true;
			// if (this.isFiltered) {
			// 	this.sendFilterRequest();
			// } else {
			// 	this.fetchVideoList();
			// }
		// }
	  },
	  //可见的页码（固定为三个）
	  visiblePages() {
		const pages = [];
		if (this.totalPages <= 3) {
		  // 如果总页数小于等于 3，直接显示所有页码
		  for (let i = 1; i <= this.totalPages; i++) {
			pages.push(i);
		  }
		} else if (this.currentPage === 1) {
		  // 当前页为第一页
		  pages.push(1, 2, 3);
		} else if (this.currentPage === this.totalPages) {
		  // 当前页为最后一页
		  pages.push(this.totalPages - 2, this.totalPages - 1, this.totalPages);
		} else {
		  // 当前页在中间
		  pages.push(this.currentPage - 1, this.currentPage, this.currentPage + 1);
		}
		console.log("pages === " + pages);
		return pages;
	  },
	},
	
  watch: {
	  searchKeyword(newVal, oldVal) {
		  if (oldVal !== '' && newVal === '') {
			  this.currentPage = 1;
			  if (this.isFiltered) {
			  	this.sendFilterRequest();
			  } else {
			  	this.fetchVideoList();
			  }
		  }
	  }
  },
  onShow() {
    this.fetchVideoList(); // 页面加载时调用获取视频列表的方法
  },
  methods: {
    async fetchVideoList() {
	 //  if (this.backToFirstPage) {
		// this.currentPage = 1;
		// this.backToFirstPage = false;
	 //  } 
      try {
        // 使用 uni.request 发送请求
		uni.showLoading({ title: '加载中' });
        await uni.request({
          url: 'http://localhost:8080/video/page', // 替换为你的后端API地址
          method: 'GET',
		  data: {
			  pageNum: this.currentPage,
			  pageSize: this.pageSize,
			},
		   success: (res) => {
		          console.log('res', res); // 打印响应数据，检查格式
				  if (res.statusCode === 200) {
					this.videoList = res.data.data.records;
					this.totalPages = res.data.data.pages; // 更新总页数
					this.scrollToTop(); // 滚动到页面顶部
				  } else {
				    console.error('请求失败或数据格式不正确:', res);
				    this.videoList = []; // 如果数据格式不正确，设置为空数组
				  }
				  uni.hideLoading();
		      }
        });
      } catch (error) {
        console.error('请求出错:', error);
        this.videoList = []; // 如果请求出错，设置为空数组
		uni.hideLoading();
      } finally {
		  uni.hideLoading();
	  }
    },
	goToPage(page) {
		console.log("页面page ==== " + page);
	  if (page < 1 || page > this.totalPages) return;
	  console.log("页面page ==== " + page);
	  this.currentPage = page;
	  if (this.isFiltered && !this.isSearched) {
		  this.sendFilterRequest();
	  } else if (this.isSearched && !this.isFiltered) {
		  this.handleSearch();
	  } else if (this.isSearched && this.isFiltered) {
		  this.handleFilteredSearch();
	  } else {
		  this.fetchVideoList();
	  }
	},
	// 滚动到页面顶部
	scrollToTop() {
	  uni.pageScrollTo({
		scrollTop: 0, // 滚动到顶部
		duration: 300, // 动画时长（单位：ms）
	  });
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
	  this.selectedGrade = this.gradeOptions[index];// 更新选择的年级
	  this.isFiltered = true;
	  this.currentPage = 1;
	  this.sendFilterRequest(); // 发送筛选请求
	},
	handleSubjectChange(event) {
	  // 选择学科
	  const index = event.detail.value;
	  this.selectedSubject = this.subjectOptions[index]; // 更新选择的学科
	  this.isFiltered = true;
	  this.currentPage = 1;
	  this.sendFilterRequest(); // 发送筛选请求
	},
	resetFilters() {
	  // 恢复默认
	  this.selectedGrade = '';
	  this.selectedSubject = '';
	  this.isFiltered = false;
	  this.currentPage = 1;
	  this.fetchVideoList(); // 发送筛选请求
	},
	sendFilterRequest() {
	  // 映射年级和学科为数字
	  const gradeMap = {
		'一年级上册': 1,
		'一年级下册': 2,
		'二年级上册': 3,
		'二年级下册': 4,
		'三年级上册': 5,
		'三年级下册': 6,
		'四年级上册': 7,
		'四年级下册': 8,
		'五年级上册': 9,
		'五年级下册': 10,
		'六年级上册': 11,
		'六年级下册': 12,
		'其他': 0
	  };
	  const subjectMap = {
		'语文': 1,
		'数学': 2,
		'英语': 3,
		'道德与法治': 4,
		'科学': 5,
		'其他': 0
	  };

	  const grade = this.selectedGrade ? gradeMap[this.selectedGrade] : -1;
	  const subject = this.selectedSubject ? subjectMap[this.selectedSubject] : -1;
	  // if (this.backToFirstPage) {
	  // 		this.currentPage = 1;
	  // 		this.backToFirstPage = false;
	  // } 
	  // 向后端发送请求
	  uni.request({
		url: 'http://localhost:8080/video/queryVideo/page', // 替换为你的后端API地址
		method: 'POST',
		data: {
		  grade: grade,
		  subject: subject,
		  pageNum: this.currentPage,
		  pageSize: this.pageSize,
		},
		success: (res) => {
		  if (res.statusCode === 200) {
			  console.log("res === " + res.data.data)
			this.videoList = res.data.data.records;
			this.totalPages = res.data.data.pages; // 更新总页数
			this.scrollToTop(); // 滚动到页面顶部
		  } else {
			console.error('筛选请求失败:', res.data);
			this.videoList = []; // 如果数据格式不正确，设置为空数组
		  }
		},
		fail: (error) => {
		  console.error('筛选请求出错:', error);
		}
	  });
	  if (this.backToFirstPage) {
		  this.backToFirstPage = false;
	  }
	},
	searchVideo() {
		if (this.searchKeyword === '') {
			uni.showToast({
				title: '请输入搜索关键词',
				icon: 'none',
			});
		}
		this.currentPage = 1;
		if (this.isFiltered) {
			this.handleFilteredSearch();
		} else {
			this.handleSearch();
		}
	},
	handleSearch() {
		uni.request({
			url: 'http://localhost:8080/video/search', // 替换为你的后端API地址
			method: 'POST',
			data: {
			  searchContent: this.searchKeyword,
			  pageNum: this.currentPage,
			  pageSize: this.pageSize,
			},
			success: (res) => {
			  if (res.statusCode === 200) {
				  console.log("res === " + res.data.data)
				this.videoList = res.data.data.records;
				this.totalPages = res.data.data.pages; // 更新总页数
				this.scrollToTop(); // 滚动到页面顶部
			  } else {
				console.error('筛选请求失败:', res.data);
				this.videoList = []; // 如果数据格式不正确，设置为空数组
			  }
			},
			fail: (error) => {
			  console.error('筛选请求出错:', error);
			}
		});
	},
	handleFilteredSearch() {
		// 映射年级和学科为数字
		const gradeMap = {
				'一年级上册': 1,
				'一年级下册': 2,
				'二年级上册': 3,
				'二年级下册': 4,
				'三年级上册': 5,
				'三年级下册': 6,
				'四年级上册': 7,
				'四年级下册': 8,
				'五年级上册': 9,
				'五年级下册': 10,
				'六年级上册': 11,
				'六年级下册': 12,
				'其他': 0
		};
		const subjectMap = {
				'语文': 1,
				'数学': 2,
				'英语': 3,
				'道德与法治': 4,
				'科学': 5,
				'其他': 0
		};
		
		const grade = this.selectedGrade ? gradeMap[this.selectedGrade] : -1;
		const subject = this.selectedSubject ? subjectMap[this.selectedSubject] : -1;
		
		uni.request({
			url: 'http://localhost:8080/video/search/filter', // 替换为你的后端API地址
			method: 'POST',
			data: {
			  searchContent: this.searchKeyword,
			  grade: grade,
			  subject: subject,
			  pageNum: this.currentPage,
			  pageSize: this.pageSize,
			},
			success: (res) => {
			  if (res.statusCode === 200) {
				  console.log("res === " + res.data.data)
				this.videoList = res.data.data.records;
				this.totalPages = res.data.data.pages; // 更新总页数
				this.scrollToTop(); // 滚动到页面顶部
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