<template>
  <view class="exercise-page">
    <!-- 选择区域 -->
    <view class="selection-area">
      <!-- 年级选择卡片 -->
      <view class="selection-card">
        <text class="card-title">选择年级</text>
        <picker 
          mode="selector" 
          :range="gradeOptions" 
          :value="selectedGradeIndex"
          @change="onGradeChange"
        >
          <view class="picker-box">
            <text class="picker-text">{{ selectedGrade || '请选择年级' }}</text>
            <image src="../../static/icon/arrow-down.png" class="arrow-icon"></image>
          </view>
        </picker>
      </view>
      
      <!-- 学科选择卡片 -->
      <view class="selection-card">
        <text class="card-title">选择学科</text>
        <picker 
          mode="selector" 
          :range="subjectOptions" 
          :value="selectedSubjectIndex"
          @change="onSubjectChange"
        >
          <view class="picker-box">
            <text class="picker-text">{{ selectedSubject || '请选择学科' }}</text>
            <image src="../../static/icon/arrow-down.png" class="arrow-icon"></image>
          </view>
        </picker>
      </view>
    </view>
    
    <!-- 操作按钮区域 -->
    <view class="action-area">
      <view class="button-row">
        
        
        <button 
          class="action-button primary" 
          @click="loadQuestions"
          :disabled="!isSelectionValid"
        >
          <text>开始练习</text>
        </button>
		
		<button
		  class="action-button reset" 
		  @click="resetSelection"
		>
		  <image src="../../static/icon/reset-icon.png" class="button-icon"></image>
		  <text>重置</text>
		</button>
      </view>
      
      <button 
        class="action-button history" 
        @click="viewHistory"
      >
        <image src="../../static/icon/history.png" class="button-icon"></image>
        <text>练习历史</text>
      </button>
    </view>
    
    <!-- 底部提示 -->
    <view class="tips">
      <text class="tip-text">根据年级和学科智能生成练习题</text>
    </view>
	<floating-checkin></floating-checkin>
  </view>
</template>

<script>
import floatingCheckin from '@/components/floating-checkin/floating-checkin.vue';
import { getStorage, setStorage } from '@/utils/storage';

export default {
	components: {
	    floatingCheckin
	  },
  data() {
    return {
      gradeOptions: ['一年级上册', '一年级下册', '二年级上册', '二年级下册', '三年级上册', '三年级下册', '四年级上册', '四年级下册', '五年级上册', '五年级下册', '六年级上册', '六年级下册', '其他'],
      subjectOptions: ['语文', '数学', '英语', '道德与法治', '科学', '其他'],
      selectedGradeIndex: -1,
      selectedSubjectIndex: -1,
      selectedGrade: '',
      selectedSubject: '',
      questions: [],
      userId: '',
      sessionId: ''
    };
  },
  computed: {
    isSelectionValid() {
      return this.selectedGradeIndex !== -1 && this.selectedSubjectIndex !== -1;
    }
  },
  methods: {
    onGradeChange(e) {
      this.selectedGradeIndex = e.detail.value;
      this.selectedSubjectIndex = -1;
      this.selectedGrade = this.gradeOptions[this.selectedGradeIndex];
    },
    
    onSubjectChange(e) {
      this.selectedSubjectIndex = e.detail.value;
      this.selectedSubject = this.subjectOptions[this.selectedSubjectIndex];
    },
    
    resetSelection() {
      this.selectedGradeIndex = -1;
      this.selectedSubjectIndex = -1;
      this.selectedGrade = '';
      this.selectedSubject = '';
    },
    
    async loadQuestions() {
      if (!this.isSelectionValid) return;
      
      uni.showLoading({ title: '题目加载中', mask: true });
      
      const gradeMap = {
        '一年级上册': 1, '一年级下册': 2,
        '二年级上册': 3, '二年级下册': 4,
        '三年级上册': 5, '三年级下册': 6,
        '四年级上册': 7, '四年级下册': 8,
        '五年级上册': 9, '五年级下册': 10,
        '六年级上册': 11, '六年级下册': 12,
        '其他': 0
      };
      
      const subjectMap = {
        '语文': 1, '数学': 2, '英语': 3,
        '道德与法治': 4, '科学': 5, '其他': 0
      };
      
      const userInfo = getStorage('user');
      const grade = gradeMap[this.selectedGrade];
      const subject = subjectMap[this.selectedSubject];
      
      try {
        const res = await new Promise((resolve, reject) => {
          uni.request({
            url: 'http://localhost:8080/chat/getQuestion',
            method: 'POST',
            data: { userId: userInfo.id, grade, subject },
            success: (res) => res.statusCode === 200 ? resolve(res) : reject(new Error('加载失败')),
            fail: reject
          });
        });
        
        if (res.data.data?.length > 0) {
          this.sessionId = res.data.data[0].sessionId || '';
          this.questions = res.data.data.map(q => ({
            ...q,
            options: [q.option1 || '', q.option2 || '', q.option3 || '', q.option4 || ''],
            selected: null,
            correctAnswer: '',
            analysis: ''
          }));
          
          uni.hideLoading();
          this.showStartExerciseModal();
        } else {
          throw new Error('没有获取到题目');
        }
      } catch (error) {
        uni.hideLoading();
        uni.showToast({ title: '加载失败，请重试', icon: 'none', duration: 2000 });
      }
    },
    
    showStartExerciseModal() {
      uni.showModal({
        title: '题目加载成功',
        content: '是否立即开始练习？',
        confirmText: '开始练习',
        cancelText: '稍后再做',
        success: (res) => {
          if (res.confirm) {
            this.startExercise();
          }
        }
      });
    },
    
    viewHistory() {
      uni.navigateTo({ url: '/pages/exercise/exerciseHistory/index' });
    },
    
    startExercise() {
      setStorage('currentExercise', {
        questions: this.questions,
        currentIndex: 0,
        grade: this.selectedGrade,
        subject: this.selectedSubject,
        sessionId: this.sessionId
      });
      
      uni.navigateTo({ url: '/pages/exercise/exerciseDetail/index' });
    },
    
    navigateBack() {
      uni.navigateBack();
    }
  }
};
</script>

<style>
.exercise-page {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background-color: #f5f7fa;
  padding-bottom: 40rpx;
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

/* 选择区域 */
.selection-area {
  padding: 24rpx;
}

.selection-card {
  background-color: #fff;
  border-radius: 16rpx;
  padding: 24rpx;
  margin-bottom: 24rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
}

.card-title {
  font-size: 26rpx;
  color: #666;
  margin-bottom: 16rpx;
  display: block;
}

.picker-box {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16rpx;
  background-color: #f5f5f5;
  border-radius: 8rpx;
}

.picker-text {
  font-size: 28rpx;
  color: #333;
}

.arrow-icon {
  width: 40rpx;
  height: 40rpx;
}

/* 操作按钮区域 */
.action-area {
  padding: 0 24rpx;
}

.button-row {
  display: flex;
  gap: 20rpx;
  margin-bottom: 20rpx;
}

.action-button {
  flex: 1;
  height: 88rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 44rpx;
  font-size: 28rpx;
}

.action-button.reset {
  background-color: #fff;
  color: #ff9900;
  border: 1rpx solid #ff9900;
}

.action-button.primary {
  background-color: #1989fa;
  color: #fff;
  border: none;
}

.action-button.primary[disabled] {
  opacity: 0.6;
}

.action-button.history {
  width: 100%;
  background-color: #fff;
  color: #1989fa;
  border: 1rpx solid #1989fa;
}

.button-icon {
  width: 32rpx;
  height: 32rpx;
  margin-right: 8rpx;
}

/* 底部提示 */
.tips {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: 40rpx;
  padding: 0 24rpx;
}

.tip-icon {
  width: 32rpx;
  height: 32rpx;
  margin-right: 8rpx;
}

.tip-text {
  font-size: 24rpx;
  color: #999;
}
</style>