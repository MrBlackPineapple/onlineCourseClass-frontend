<template>
  <view class="analysis-container">
    <!-- 题目导航栏 -->
    <view class="question-nav">
      <view 
        class="nav-item" 
        v-for="(q, index) in questions" 
        :key="index"
        :class="{ 
          'current': index === currentIndex,
          'correct': q.isRight === 1,
          'wrong': q.isRight !== 1
        }"
        @click="jumpToQuestion(index)"
      >
        <text>{{ index + 1 }}</text>
      </view>
    </view>
    
    <!-- 题目内容 -->
    <view class="question-content">
      <text>{{ currentQuestion.deepseekQuestion.content }}</text>
    </view>
    
    <!-- 选项区域 -->
    <view class="options-container">
      <view 
        class="option-item" 
        v-for="(option, index) in options" 
        :key="index"
        :class="{
          'correct-answer': index === currentQuestion.rightAnswer,
          'wrong-answer': !currentQuestion.isRight && index === currentQuestion.selectedOption
        }"
      >
        <text>{{ String.fromCharCode(65 + index) }}. {{ option }}</text>
      </view>
    </view>
    
    <!-- 解析区域 - 现在位于按钮上方 -->
	<view class="analysis-area">
	  <text class="analysis-title">解析：</text>
	  <text class="analysis-content">{{ currentQuestion.analysis }}</text>
	</view>
	
	<!-- 底部按钮 - 添加了上方边距 -->
	<view class="action-button-container" style="margin-top: 40rpx;">
	  <button 
		class="action-button prev-btn" 
		@click="prevQuestion"
		:disabled="currentIndex === 0"
	  >
		上一题
	  </button>
	  
	  <button 
		class="action-button" 
		:class="{ 'next-btn': !isLastQuestion, 'exit-btn': isLastQuestion }"
		@click="handleButtonClick"
	  >
		{{ isLastQuestion ? '退出' : '下一题' }}
	  </button>
	</view>
  </view>
</template>

<script>
import { getStorage } from '@/utils/storage';

export default {
  data() {
    return {
      questions: [],
      currentIndex: 0,
	  sessionId: ''
    };
  },
  computed: {
    currentQuestion() {
      return this.questions[this.currentIndex];
    },
    options() {
      const q = this.currentQuestion.deepseekQuestion;
      return [q.option1, q.option2, q.option3, q.option4].filter(opt => opt);
    }
  },
  onLoad() {
    const analysisData = getStorage('exerciseAnalysisData');
        if (analysisData) {
          this.questions = analysisData.questions || [];
          this.sessionId = analysisData.sessionId || '';
        }
  },
  methods: {
    jumpToQuestion(index) {
      this.currentIndex = index;
    },
    prevQuestion() {
      if (this.currentIndex > 0) {
        this.currentIndex--;
      }
    },
    nextQuestion() {
      if (this.currentIndex < this.questions.length - 1) {
        this.currentIndex++;
      }
    },
	handleButtonClick() {
	  if (this.isLastQuestion) {
		// 跳转到结果页面
		uni.redirectTo({
		  url: `/pages/exercise/exerciseResult`
		});
	  } else {
		this.nextQuestion();
	  }
	}
  }
};
</script>

<style scoped>
.analysis-container {
  padding: 20rpx 30rpx; /* 上下边距减小 */
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  padding-bottom: 160rpx; /* 增加底部内边距给按钮留空间 */
}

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

.nav-item.correct {
  background-color: #52c41a;
  color: white;
}

.nav-item.wrong {
  background-color: #ff4d4f;
  color: white;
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

/* 选项区域与解析区域间距 */
.options-container {
  margin-bottom: 15rpx; /* 从30rpx减小到15rpx */
}

.option-item {
  background: #fff;
  padding: 25rpx 30rpx;
  margin-bottom: 20rpx;
  border-radius: 12rpx;
  font-size: 30rpx;
  border: 1rpx solid #eee;
}

.correct-answer {
  background: #d9f7be;
  border-color: #52c41a;
  color: #389e0d;
}

.wrong-answer {
  background: #ffccc7;
  border-color: #ff4d4f;
  color: #cf1322;
}

/* 解析区域样式 - 调整位置和间距 */
.analysis-area {
  background: #f6ffed;
  padding: 30rpx;
  border-radius: 12rpx;
  margin-bottom: 30rpx; /* 从40rpx减小到30rpx */
  margin-top: 10rpx; /* 新增上边距 */
  border-left: 6rpx solid #52c41a;
}

.analysis-title {
  font-size: 30rpx;
  font-weight: bold;
  color: #52c41a;
  margin-bottom: 15rpx;
  display: block;
}

.analysis-content {
  font-size: 28rpx;
  line-height: 1.6;
  color: #666;
}

/* 调整按钮容器样式 */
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
</style>