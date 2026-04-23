<template>
  <view class="video-player-container">
    <!-- 视频播放区域 -->
    <view class="video-container">
      <video
        :src="videoUrl"
        :controls="true"
        :autoplay="true"
        class="video-element"
        @timeupdate="handleTimeUpdate"
        @ended="handleVideoEnded"
        @seeked="handleSeeked"
      ></video>
    </view>
    
    <!-- 视频信息区域 -->
    <view class="video-info">
      <text class="video-title">{{ videoName }}</text>
      
      <!-- 视频数据统计 -->
      <view class="video-stats">
        <text class="stat-item">{{ likesNum }} 点赞</text>
        <text class="stat-divider">·</text>
        <text class="stat-item">{{ collectNum }} 收藏</text>
        <text class="stat-divider">·</text>
        <text class="stat-item">{{ comments.length }} 评论</text>
      </view>
    </view>
    
    <!-- 操作按钮 -->
    <view class="action-buttons">
      <view class="action-button" @click="handleLike">
        <image 
          :src="isVideoLiked ? '../../static/icon/like-icon.png' : '../../static/icon/like-icon-empty.png'" 
          class="action-icon"
        ></image>
        <text class="action-text">{{ likesNum }}</text>
      </view>
      
      <view class="action-button" @click="handleCollect">
        <image 
          :src="isVideoCollected ? '../../static/icon/star-active.png' : '../../static/icon/star.png'" 
          class="action-icon"
        ></image>
        <text class="action-text">{{ collectNum }}</text>
      </view>
      
      <view class="action-button" @click="scrollToComments">
        <image src="../../static/icon/comment-icon.png" class="action-icon"></image>
        <text class="action-text">{{ comments.length }}</text>
      </view>
    </view>
    
    <!-- 评论区 -->
    <view class="comments-section" id="comments">
      <view class="section-header">
        <text class="section-title">评论区</text>
        <text class="comment-count">({{ comments.length }})</text>
      </view>
      
      <view 
        v-for="comment in comments" 
        :key="comment.id" 
        class="comment-card"
      >
        <view class="comment-header">
          <view class="user-avatar">
            <image 
              :src="avatarUrl(comment)" 
              class="avatar-image"
              mode="aspectFill"
            ></image>
          </view>
          <view class="user-info">
            <text class="user-name">{{ comment.userName }}</text>
            <text class="comment-time">{{ formatTime(comment.addTime) }}</text>
          </view>
        </view>
        
        <text class="comment-content">{{ comment.content }}</text>
        
        <view class="comment-footer">
          <view class="like-action" @click="addLikes(comment)">
            <image 
              src="../../static/icon/like-icon.png" 
              class="footer-icon"
            ></image>
            <text class="footer-text">{{ comment.likes }}</text>
          </view>
          
          <view class="reply-action" @click="showReplyInput(comment)">
            <image 
              src="../../static/icon/reply-icon.png" 
              class="footer-icon"
            ></image>
            <text class="footer-text">回复</text>
          </view>
		  
          <!-- 查看回复按钮 -->
			<view 
			  class="view-replies"
			  v-if="comment.replyNum > 0"
			  @click="viewReplies(comment)"
			>
			  <image 
				src="../../static/icon/arrow-right.png" 
				class="footer-icon"
			  ></image>
			  <text>查看{{ comment.replyNum }}条回复</text>
			</view>
			
          <view 
            v-if="comment.userId === userId"
            class="delete-action" 
            @click="deleteComment(comment)"
          >
            <image 
              src="../../static/icon/delete-icon.png" 
              class="delete-icon"
            ></image>
          </view>
        </view>
      </view>
      
      <!-- 空状态 -->
      <view v-if="comments.length === 0" class="empty-state">
        <image src="../../static/icon/empty-comment.png" class="empty-icon"></image>
        <text class="empty-text">暂无评论，快来发表你的看法吧~</text>
      </view>
    </view>
    
    <!-- 评论输入框 -->
    <view class="input-container">
      <input
        v-model="newComments"
        class="comment-input"
        placeholder="写下你的评论..."
        placeholder-class="placeholder"
        :focus="isInputFocus"
        @focus="handleInputFocus"
        @blur="handleInputBlur"
      />
      <button 
        class="submit-button"
        :disabled="!newComments.trim()"
        @click="submitComments"
      >
        发送
      </button>
    </view>
    
    <!-- 回复输入框 -->
    <view v-if="showReplyBox" class="reply-container">
      <view class="reply-header">
        <text class="reply-title">回复 @{{ replyToUserName }}</text>
        <image 
          src="../../static/icon/close-icon.png" 
          class="close-icon"
          @click="cancelReply"
        ></image>
      </view>
      <textarea
        v-model="replyContent"
        class="reply-input"
        placeholder="写下你的回复..."
        placeholder-class="placeholder"
        auto-height
      ></textarea>
      <button 
        class="submit-reply"
        :disabled="!replyContent.trim()"
        @click="submitReply"
      >
        发送
      </button>
    </view>
  </view>
</template>

<script>
import {getStorage, setStorage} from '@/utils/storage'
export default {
  data() {
    return {
      videoUrl: '', // 视频链接
      videoName: '',// 视频名称
	  videoId: '',
	  comments: [],
	  newComments: '',
	  currentCommentId: '',
	  userId: '',
	  replyContent: '',
	  showReplyBox: false,
	  currentTime: 0, // 当前播放时间
	  duration: 0 ,// 视频总时长
	  watchedTime: 0, // 用户实际观看的时间
	  lastTime: 0, // 上一次记录的时间
	  isSeeking: false ,// 是否正在拖动进度条
	  likesNum: 0, // 点赞数
	  collectNum: 0, // 收藏数
	  isVideoLiked: false,
	  isVideoCollected: false,
	  isCommentLiked: false,
	  avatar: ''
	};
  },
  onLoad(options) {
	  //显示加载框
	  uni.showLoading({
						  title: '加载中'
					  });
    // 从跳转链接中获取视频信息
    this.videoUrl = decodeURIComponent(options.videoUrl);
    this.videoName = decodeURIComponent(options.videoName);
	this.videoId = decodeURIComponent(options.videoId);
	this.likesNum = decodeURIComponent(options.likesNum);
	this.collectNum = decodeURIComponent(options.collectNum);
	
	console.log(this.likesNum);
	uni.setNavigationBarTitle({
		title: this.videoName
	})
	//获取评论
	this.fetchComments();
	this.getVideoLikeAndCollectStatus();
	uni.hideLoading();
  },
  onShow() {
	  //获取评论
	  this.fetchComments();
	  this.getVideoLikeAndCollectStatus();
  },
  methods: {
	  async fetchComments() {
		var userInfo=getStorage('user');
		console.log("userId ============   " + userInfo.id);
		this.userId = userInfo.id;
		console.log("videoId" + this.videoId);
		
	    try {
	      // 使用 uni.request 发送请求
	      await uni.request({
	        url: 'http://localhost:8080/comments/allComments', // 替换为你的后端API地址
	        method: 'POST',
			data: {
				videoId: this.videoId
			},
	  	   success: (res) => {
	  	          console.log('res', res.data.data); // 打印响应数据，检查格式
	  			  if (res.statusCode === 200) {
					this.comments = res.data.data; // 假设返回的数据是评论列表
				  } else {
					console.error('获取评论失败:', res.data.data);
				  }
	  	      }
	      });
	  
	    } catch (error) {
	      console.error('请求评论时出错:', error);
	    }
	},
	async submitComments() {
		if (!this.newComments.trim()) {
			uni.showToast({
				title: '评论内容不能为空',
				icon: 'none'
			});
			return;
		}
		try {
			var userInfo=getStorage('user');
			console.log("userId ============   " + userInfo.id);
			this.userId = userInfo.id;
			await uni.request({
			  url: 'http://localhost:8080/comments/addComments', // 替换为你的后端API地址
			  method: 'POST',
				data: {
					userId: this.userId,
					videoId: this.videoId,
					content: this.newComments
				},
			 success: (res) => {
			      if (res.statusCode === 200) {
					  uni.showToast({
						  title: '评论发布成功',
						  icon: 'success'
					  });
					  this.newComments = '';
					  this.fetchComments();
				  }  else {
					  uni.showToast({
						  title: '评论发布失败',
						  icon: 'none'
					  });
				  }
			 }
			});
		} catch (error) {
			 console.error('发布评论时出错:', error);
			        uni.showToast({
			          title: '发布评论失败',
			          icon: 'none'
			        });
		}
 	},
	async deleteComment(comment) {
		uni.showModal({
			title: '提示',
			content: '确定要删除该评论吗？',
			success: async (res) => {
				if(res.confirm) {
					try {
					  const userInfo = getStorage('user');
					  await uni.request({
					    url: 'http://localhost:8080/comments/deleteComments', // 替换为你的后端API地址
					    method: 'POST',
					    data: {
					      commentId: comment.id,
					      userId: userInfo.id // 确保后端验证用户权限
					    },
					    success: (res) => {
					      if (res.statusCode === 200) {
					        uni.showToast({
					          title: '评论删除成功',
					          icon: 'success'
					        });
					        this.fetchComments(); // 刷新评论列表
					      } else {
					        uni.showToast({
					          title: '评论删除失败',
					          icon: 'none'
					        });
					      }
					    }
					  });
					} catch (error) {
					  console.error('删除评论时出错:', error);
					  uni.showToast({
					    title: '评论删除失败',
					    icon: 'none'
					  });
					}
				}
			}
		})
	  },
	async addLikes(comment) {
		var newIsCommentLiked = this.isCommentLiked;
		this.isCommentLiked = !newIsCommentLiked;
		console.log('点赞');
		var userInfo=getStorage('user');
		console.log("userId ============   " + userInfo.id);
		this.userId = userInfo.id;
		try {
			await uni.request({
			  url: 'http://localhost:8080/comments/addLikes', // 替换为你的后端API地址
			  method: 'POST',
				data: { 
					commentId: comment.id,
					towardsUserId: comment.userId,
					userId: this.userId
				},
			 success: (res) => {
			      if (res.data.data === true) {
					  uni.showToast({
						  title: '点赞成功',
						  icon: 'success'
					  });
					  this.fetchComments();
				  }  else {
					  uni.showToast({
						  title: '点赞取消',
						  icon: 'none',
					  });
					  this.fetchComments();
				  }
			 }
			});
		} catch (error) {
			 console.error('点赞时出错:', error);
			        uni.showToast({
			          title: '点赞失败',
			          icon: 'none'
			        });
		}
	},
	showReplyInput(comment) {
	  // 显示全局回复输入框，并记录当前评论ID
	  this.showReplyBox = true;
	  this.currentCommentId = comment.id;
	},
	async submitReply(comment) {
	  if (!this.replyContent.trim()) {
		uni.showToast({
		  title: '回复内容不能为空',
		  icon: 'none'
		});
		return;
	  }
	  try {
		const userInfo = getStorage('user');
		await uni.request({
		  url: 'http://localhost:8080/reply/addReply', // 替换为你的后端API地址
		  method: 'POST',
		  data: {
			userId: userInfo.id,
			commentId: this.currentCommentId,
			content: this.replyContent
		  },
		  success: (res) => {
			if (res.statusCode === 200) {
			  uni.showToast({
				title: '回复成功',
				icon: 'success'
			  });
			  comment.showReplyInput = false; // 隐藏回复输入框
			  comment.replyContent = ''; // 清空回复内容
			  this.fetchComments(); // 刷新评论列表
			} else {
			  uni.showToast({
				title: '回复失败',
				icon: 'none'
			  });
			}
		  }
		});
	  } catch (error) {
		console.error('回复时出错:', error);
		uni.showToast({
		  title: '回复失败',
		  icon: 'none'
		});
	  }
	},
	cancelReply() {
	  // 点击取消按钮时隐藏回复输入框
	  this.showReplyBox = false;
	  this.replyContent = ''; // 清空回复内容
	},
	viewReplies(comment) {
	  // 跳转到回复页面，传递评论ID
	  uni.navigateTo({
		url: `/pages/reply/index?commentId=${comment.id}`
	  });
	},
	handleTimeUpdate(event) {
	  // 监听视频播放进度
	  this.currentTime = event.detail.currentTime;
	  this.duration = event.detail.duration;
	  
	  // 如果没有拖动进度条，则累加实际观看时间
	  if (!this.isSeeking) {
		const delta = this.currentTime - this.lastTime;
		if (delta > 0 && delta < 1) { // 避免异常值
		  this.watchedTime += delta;
		}
		this.lastTime = this.currentTime;
	  }
	  // console.log("currentTime === " + this.currentTime);
	  // console.log("duration === " + this.duration);
	  // console.log("watchedTime === " + this.watchedTime);
	},
	handleSeeked() {
	  // 监听进度条拖动
	  this.isSeeking = false; // 拖动结束
	},
	async handleVideoEnded() {
	  // 监听视频播放完成
	  console.log('视频播放完成');
	  // 判断用户是否完整观看了视频
	  const isComplete = Math.abs(this.watchedTime - this.duration) < 60; // 允许 1 秒的误差
	  console.log("isComplete == " + isComplete);
	  if (isComplete) {
		try {
		  const userInfo = getStorage('user');
		  await uni.request({
			url: 'http://localhost:8080/video/complete', 
			method: 'POST',
			data: {
			  userId: userInfo.id,
			  videoId: this.videoId,
			  duration: this.duration
			},
			success: (res) => {
			  if (res.statusCode === 200) {
				uni.showToast({
				  title: '视频播放完成',
				  icon: 'success'
				});
			  } else {
				uni.showToast({
				  title: '通知播放完成失败',
				  icon: 'none'
				});
			  }
			}
		  });
		} catch (error) {
		  console.error('通知播放完成时出错:', error);
		  uni.showToast({
			title: '通知播放完成时出错',
			icon: 'none'
		  });
		}
	  } else {
		  uni.showToast({
				title: '请认真观看视频，不要拖动进度条哦~',
				icon: 'none'
		  });
	  }
	 //  else if (isComplete){
		// uni.showToast({
		//   title: '请完整观看视频',
		//   icon: 'none'
		// });
	 //  }
	},
	// 格式化时间显示
	formatTime(timestamp) {
	  const date = new Date(timestamp);
	  const now = new Date();
	  const diff = now - date;
	  
	  // 小于1分钟
	  if (diff < 60000) {
		return '刚刚';
	  }
	  
	  // 小于1小时
	  if (diff < 3600000) {
		return `${Math.floor(diff / 60000)}分钟前`;
	  }
	  
	  // 小于1天
	  if (diff < 86400000) {
		return `${Math.floor(diff / 3600000)}小时前`;
	  }
	  
	  // 小于1个月
	  if (diff < 2592000000) {
		return `${Math.floor(diff / 86400000)}天前`;
	  }
	  
	  // 显示完整日期
	  return `${date.getFullYear()}-${date.getMonth()+1}-${date.getDate()}`;
	},
	
	// 滚动到评论区
	scrollToComments() {
	  uni.pageScrollTo({
		selector: '#comments',
		duration: 300
	  });
	},
	
	// 处理输入框获取焦点
	handleInputFocus() {
	  this.isInputFocus = true;
	},
	
	// 处理输入框失去焦点
	handleInputBlur() {
	  this.isInputFocus = false;
	},
	async handleLike() {
	  var newIsVideoLiked = this.isVideoLiked;
	  this.isVideoLiked = !newIsVideoLiked;
	  try {
		const userInfo = getStorage('user');
		await uni.request({
		  url: 'http://localhost:8080/video/addLikes', // 替换为你的后端API地址
		  method: 'POST',
		  data: {
			userId: userInfo.id,
			videoId: this.videoId,
		  },
		  success: (res) => {
			if (res.data.data === true) {
			  uni.showToast({
				title: '点赞成功',
				icon: 'success',
			  });
			  var newLikesNum = Number(this.likesNum) + 1;
			  this.likesNum = newLikesNum;
			} else {
			  uni.showToast({
				title: '取消点赞',
				icon: 'none',
			  });
			  var newLikesNum = Number(this.likesNum) - 1;
			  this.likesNum = newLikesNum;
			}
		  },
		});
	  } catch (error) {
		console.error('点赞时出错:', error);
		uni.showToast({
		  title: '点赞失败',
		  icon: 'none',
		});
	  }
	},
	async handleCollect() {
		var newIsVideoCollected = this.isVideoCollected;
		this.isVideoCollected = !newIsVideoCollected;
	  try {
		const userInfo = getStorage('user');
		await uni.request({
		  url: 'http://localhost:8080/video/addCollect', // 替换为你的后端API地址
		  method: 'POST', 
		  data: {
			userId: userInfo.id,
			videoId: this.videoId,
		  },
		  success: (res) => {
			if (res.data.data === true) {
			  uni.showToast({
				title: '收藏成功',
				icon: 'success',
			  });
			  var newCollectNum = Number(this.collectNum) + 1;
			  this.collectNum = newCollectNum;
			} else {
			  uni.showToast({
				title: '取消收藏',
				icon: 'none',
			  });
			  var newCollectNum = Number(this.collectNum) - 1;
			  this.collectNum = newCollectNum;
			}
		  },
		});
	  } catch (error) {
		console.error('收藏时出错:', error);
		uni.showToast({
		  title: '收藏失败',
		  icon: 'none',
		});
	  }
	},
	async getVideoLikeAndCollectStatus() {
	  try {
		const userInfo = getStorage('user');
		await uni.request({
		  url: 'http://localhost:8080/video/queryLikesAndCollectStatus', // 替换为你的后端API地址
		  method: 'POST',
		  data: {
			userId: userInfo.id,
			videoId: this.videoId,
		  },
		  success: (res) => {
			  console.log(res.data.data);
			if (res.statusCode === 200) {
			   if (res.data.data.isLiked === true) {
				   this.isVideoLiked = true;
			    }
				if (res.data.data.isCollected === true){
					this.isVideoCollected = true;
				}
			} else {
				uni.showToast({
					title: '查询点赞和收藏状态失败',
					icon: 'none',
				});
			}
		  },
		});
	  } catch (error) {
		console.error('点赞时出错:', error);
		uni.showToast({
		  title: '点赞失败',
		  icon: 'none',
		});
	  }
	},
	avatarUrl(comment) {
		//console.log("---" + comment.userAvatar);
	    return comment.userAvatar || ''; // 如果 userAvatar 不存在，返回空字符串
	},
	// 视频播放完成时调用
	onVideoEnded() {
	  // 检查今天是否已打卡
	  const today = new Date();
	  today.setHours(0, 0, 0, 0);
	  
	  const records = uni.getStorageSync('checkinRecords') || [];
	  const todayChecked = records.some(record => {
		const recordDate = new Date(record.date);
		recordDate.setHours(0, 0, 0, 0);
		return recordDate.getTime() === today.getTime();
	  });
	  
	  if (!todayChecked) {
		uni.showModal({
		  title: '打卡提示',
		  content: '恭喜完成视频学习，是否立即打卡？',
		  success: (res) => {
			if (res.confirm) {
			  this.completeCheckin();
			}
		  }
		});
	  }
	},
	
	completeCheckin() {
	  const today = new Date();
	  today.setHours(0, 0, 0, 0);
	  
	  // 从缓存加载打卡记录计算连续天数
	  const records = uni.getStorageSync('checkinRecords') || [];
	  let currentStreak = 0;
	  
	  if (records.length > 0) {
		const sortedRecords = [...records].sort((a, b) => new Date(b.date) - new Date(a.date));
		let streak = 0;
		let prevDate = new Date();
		prevDate.setHours(0, 0, 0, 0);
		
		for (const record of sortedRecords) {
		  const recordDate = new Date(record.date);
		  recordDate.setHours(0, 0, 0, 0);
		  
		  const diffDays = Math.floor((prevDate - recordDate) / (1000 * 60 * 60 * 24));
		  
		  if (diffDays === 0) continue;
		  else if (diffDays === 1) streak++;
		  else break;
		  
		  prevDate = recordDate;
		}
		
		const latestRecordDate = new Date(sortedRecords[0].date);
		latestRecordDate.setHours(0, 0, 0, 0);
		
		const yesterday = new Date(today);
		yesterday.setDate(yesterday.getDate() - 1);
		
		if (latestRecordDate.getTime() === today.getTime() || 
			latestRecordDate.getTime() === yesterday.getTime()) {
		  currentStreak = streak + 1;
		}
	  }
	  
	  // 计算积分
	  let points = 10;
	  if (currentStreak > 0 && (currentStreak + 1) % 7 === 0) {
		points += 20;
	  }
	  
	  // 添加打卡记录
	  const newRecord = {
		date: today.toISOString(),
		points: points,
		videoId: this.videoId // 关联当前视频ID
	  };
	  
	  records.unshift(newRecord);
	  uni.setStorageSync('checkinRecords', records);
	  
	  uni.showToast({
		title: `打卡成功！获得${points}积分`,
		icon: 'success'
	  });
	  
	  // 通知打卡页面更新
	  uni.$emit('checkinCompleted');
	}
  }
};
</script>

<style>
/* 修改后的样式部分 */

/* 评论卡片样式 */
.comment-card {
  background-color: #fff;
  border-radius: 16rpx;
  padding: 24rpx;
  margin-bottom: 24rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
  position: relative; /* 为删除按钮定位做准备 */
}

/* 评论头部 */
.comment-header {
  display: flex;
  align-items: center;
  margin-bottom: 24rpx;
  position: relative; /* 为删除按钮定位做准备 */
}

/* 删除按钮样式 */
.delete-action {
  position: absolute;
  top: 0;
  right: 0;
  width: 50rpx;
  height: 50rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1;
}

/* 评论内容样式 */
.comment-content {
  font-size: 28rpx;
  color: #333;
  line-height: 1.6;
  margin-bottom: 32rpx; /* 增加与底部按钮的间距 */
  padding: 0 8rpx;
}

/* 评论底部操作区域 */
.comment-footer {
  display: flex;
  align-items: center;
  padding-top: 16rpx;
  border-top: 1rpx solid #f5f5f5;
  margin-top: 16rpx; /* 增加与内容的间距 */
}

/* 查看回复按钮样式 */
.view-replies {
  margin-left: auto;
  display: flex;
  align-items: center;
  font-size: 24rpx;
  color: #999;
}

.view-replies text {
  margin-right: 8rpx;
}

/* 其他保持不变的样式 */
.video-player-container {
  padding-bottom: 120rpx;
  background-color: #f8f8f8;
}

.video-container {
  position: relative;
  width: 100%;
  background-color: #000;
}

.video-element {
  width: 100%;
  height: 420rpx;
}

.video-info {
  padding: 24rpx;
  background-color: #fff;
  border-bottom: 1rpx solid #f0f0f0;
}

.video-title {
  font-size: 32rpx;
  font-weight: bold;
  color: #333;
  line-height: 1.4;
  margin-bottom: 16rpx;
}

.video-stats {
  display: flex;
  align-items: center;
  font-size: 24rpx;
  color: #999;
}

.stat-item {
  margin: 0 8rpx;
}

.stat-divider {
  margin: 0 4rpx;
}

.action-buttons {
  display: flex;
  justify-content: space-around;
  padding: 20rpx 0;
  background-color: #fff;
  border-bottom: 1rpx solid #f0f0f0;
}

.action-button {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.action-icon {
  width: 60rpx;
  height: 60rpx;
  margin-bottom: 8rpx;
}

.action-text {
  font-size: 24rpx;
  color: #666;
}

.comments-section {
  padding: 24rpx;
  background-color: #f8f8f8;
}

.section-header {
  display: flex;
  align-items: center;
  margin-bottom: 24rpx;
}

.section-title {
  font-size: 28rpx;
  font-weight: bold;
  color: #333;
}

.comment-count {
  font-size: 24rpx;
  color: #999;
  margin-left: 8rpx;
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

.comment-time {
  font-size: 22rpx;
  color: #999;
  /* 移除原来的 margin-top */
}

.footer-icon {
  width: 40rpx;
  height: 40rpx;
  margin-right: 8rpx;
}

.footer-text {
  font-size: 24rpx;
  color: #666;
}

.delete-icon {
	width: 50rpx;
	height: 50rpx;
	margin-right: 8rpx;
}

.like-action, .reply-action {
  display: flex;
  align-items: center;
  margin-right: 32rpx;
}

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

.comment-input {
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

.reply-container {
  position: fixed;
  bottom: 120rpx;
  left: 0;
  right: 0;
  background-color: #fff;
  padding: 24rpx;
  border-top: 1rpx solid #f0f0f0;
  z-index: 20;
  box-shadow: 0 -4rpx 12rpx rgba(0, 0, 0, 0.05);
}

.reply-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16rpx;
}

.reply-title {
  font-size: 26rpx;
  color: #666;
}

.close-icon {
  width: 32rpx;
  height: 32rpx;
}

.reply-input {
  width: 100%;
  min-height: 120rpx;
  padding: 16rpx;
  background-color: #f5f5f5;
  border-radius: 8rpx;
  font-size: 28rpx;
  margin-bottom: 16rpx;
}

.submit-reply {
  width: 100%;
  height: 80rpx;
  line-height: 80rpx;
  background-color: #1989fa;
  color: #fff;
  border-radius: 8rpx;
  font-size: 28rpx;
}

.submit-reply[disabled] {
  background-color: #ccc;
}

.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 80rpx 0;
}

.empty-icon {
  width: 160rpx;
  height: 160rpx;
  opacity: 0.5;
  margin-bottom: 24rpx;
}

.empty-text {
  font-size: 26rpx;
  color: #999;
}
</style>
