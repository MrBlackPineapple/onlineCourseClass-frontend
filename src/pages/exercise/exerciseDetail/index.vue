<template>
  <view class="exercise-detail-container">
    <!-- 题目导航栏 -->
    <view class="question-nav">
      <view 
        class="nav-item" 
        v-for="(q, index) in questions" 
        :key="index"
        :class="{ 
          'current': index === currentIndex,
          'answered': q.selected !== null,
          'unanswered': q.selected === null
        }"
        @click="jumpToQuestion(index)"
      >
        <text>{{ index + 1 }}</text>
      </view>
    </view>
    
    <!-- 题目进度 -->
    <view class="progress">
      <text>第 {{ currentIndex + 1 }} 题 / 共 {{ questions.length }} 题</text>
    </view>
    
    <!-- 题目内容 -->
    <view class="question-content">
      <text>{{ currentQuestion.content }}</text>
    </view>
    
    <!-- 选项区域 -->
    <view class="options-container">
      <view 
        class="option-item" 
        v-for="(option, index) in currentQuestion.options" 
        :key="index"
        :class="{ selected: currentQuestion.selected === index }"
        @click="selectOption(index)"
      >
        <text>{{ String.fromCharCode(65 + index) }}. {{ option }}</text>
      </view>
    </view>
    
    <!-- 底部按钮 -->
    <view class="action-button-container">
      <button 
        class="action-button prev-btn" 
        @click="prevQuestion"
        :disabled="currentIndex === 0"
      >
        上一题
      </button>
      
      <button 
        class="action-button next-btn" 
        :class="{ 'submit-btn': isLastQuestion }"
        @click="handleButtonClick"
      >
        {{ isLastQuestion ? '提交答案' : '下一题' }}
      </button>
    </view>
    
    <!-- 未完成提示 -->
    <uni-popup ref="incompletePopup" type="message">
      <uni-popup-message type="warn" message="请完成所有题目后再提交" :duration="2000"></uni-popup-message>
    </uni-popup>
  </view>
</template>

<script>
import { getStorage, setStorage } from '@/utils/storage';

export default {
  data() {
    return {
      questions: [],
      currentIndex: 0,
      grade: '',
      subject: '',
      userId: '',
	  sessionId: ''
    };
  },
  computed: {
    currentQuestion() {
      return this.questions[this.currentIndex];
    },
    isLastQuestion() {
      return this.currentIndex === this.questions.length - 1;
    }
  },
  onLoad() {
    const exerciseData = getStorage('currentExercise');
    if (exerciseData) {
      this.questions = exerciseData.questions;
      this.currentIndex = exerciseData.currentIndex || 0;
      this.grade = exerciseData.grade;
      this.subject = exerciseData.subject;
	   this.sessionId = exerciseData.sessionId || ''; // 获取sessionId
    }
    
    const userInfo = getStorage('user');
    this.userId = userInfo.id;
  },
  methods: {
    selectOption(index) {
      this.questions[this.currentIndex].selected = index;
      // 手动触发更新
      this.$set(this.questions, this.currentIndex, {...this.currentQuestion});
      // 保存当前进度
      this.saveProgress();
    },
    
    jumpToQuestion(index) {
      this.currentIndex = index;
      // 保存当前进度
      this.saveProgress();
    },
    
    prevQuestion() {
      if (this.currentIndex > 0) {
        this.currentIndex--;
        // 保存当前进度
        this.saveProgress();
      }
    },
    
    nextQuestion() {
      if (this.currentIndex < this.questions.length - 1) {
        this.currentIndex++;
        // 保存当前进度
        this.saveProgress();
      }
    },
    
    saveProgress() {
      setStorage('currentExercise', {
        questions: this.questions,
        currentIndex: this.currentIndex,
        grade: this.grade,
        subject: this.subject
      });
    },
    
    handleButtonClick() {
      if (this.isLastQuestion) {
		  // 只有在最后一题才校验是否全部完成
		  const unanswered = this.questions.some(q => q.selected === null);
		  if (unanswered) {
			uni.showToast({
			  title: '还没有做完所有题目哦，再回去看看吧~',
			  icon: 'none'
			});
			return;
		  }
		  this.submitAnswers();
		} else {
		  this.nextQuestion();
		}
    },
    
    async submitAnswers() {
      // 检查是否所有题目都已作答
      const unanswered = this.questions.some(q => q.selected === null);
      if (unanswered) {
        this.$refs.incompletePopup.open();
        return;
      }
      
      uni.showLoading({ title: '提交中...' });
      
      try {     
        // 调用提交接口
        const res = await new Promise((resolve, reject) => {
          uni.request({
            url: 'http://localhost:8080/chat/submitAnswer',
            method: 'POST',
            data: {
				userId: this.userId,
				sessionId: this.sessionId,
				answers: this.questions.map((q, index) => ({
				  questionId: q.id,
				  selectedOption: q.selected,
				}))
			},
            success: (res) => resolve(res),
            fail: (err) => reject(err)
          });
        });
        
        uni.hideLoading();
        
        if (res.statusCode === 200) {
		  console.log("提交成功 ==" + res.data.data);
          // 跳转到结果页面
          setStorage('exerciseResult', {
            data: res.data.data, // 后端返回的完整结果数据
			questions: this.questions, // 原始题目数据
			grade: this.grade,
			subject: this.subject,
			sessionId: this.sessionId
          });
          console.log("存储成功 ==");
          uni.navigateTo({
            url: `/pages/exercise/exerciseResult/index`
          });
		  console.log("跳转exerciseResult成功 ==");
        } else {
          uni.showToast({
            title: '提交失败',
            icon: 'none'
          });
        }
      } catch (error) {
        uni.hideLoading();
        uni.showToast({
          title: '提交出错，请重试',
          icon: 'none'
        });
      }
    }
  }
};
</script>

<style scoped>
.exercise-detail-container {
  padding: 30rpx;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

/* 题目导航栏样式 */
.question-nav {
  display: flex;
  justify-content: center;
  margin-bottom: 30rpx;
  flex-wrap: wrap;
  gap: 15rpx;
}

.nav-item {
  width: 60rpx;
  height: 60rpx;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 28rpx;
  background-color: #f5f5f5;
  color: #666;
  border: 1rpx solid #eee;
}

.nav-item.current {
  background-color: #1890ff;
  color: white;
  border-color: #1890ff;
}

.nav-item.answered {
  background-color: #e6f7ff;
  color: #1890ff;
  border-color: #1890ff;
  font-weight: bold;
}

.nav-item.unanswered {
  background-color: #fff;
  color: #999;
}

.progress {
  text-align: center;
  margin-bottom: 40rpx;
  font-size: 28rpx;
  color: #666;
}

.question-content {
  background: #fff;
  padding: 30rpx;
  border-radius: 12rpx;
  margin-bottom: 40rpx;
  font-size: 32rpx;
  line-height: 1.6;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
}

.options-container {
  flex: 1;
  margin-bottom: 40rpx;
}

.option-item {
  background: #fff;
  padding: 25rpx 30rpx;
  margin-bottom: 20rpx;
  border-radius: 12rpx;
  font-size: 30rpx;
  border: 1rpx solid #eee;
  transition: all 0.3s;
}

.option-item.selected {
  background: #e6f7ff;
  border-color: #1890ff;
  color: #1890ff;
}

.action-button-container {
  position: fixed;
  bottom: 40rpx;
  left: 30rpx;
  right: 30rpx;
  display: flex;
  justify-content: space-between;
  gap: 20rpx;
}

.action-button {
  flex: 1;
  border-radius: 50rpx;
  padding: 20rpx;
  font-size: 32rpx;
  color: #fff;
}

.action-button[disabled] {
  opacity: 0.6;
}

.prev-btn {
  background: #ff9900;
}

.next-btn {
  background: #1890ff;
}

.submit-btn {
  background: #52c41a;
}
</style>