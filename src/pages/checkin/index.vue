<template>
  <view class="checkin-page">
    <!-- 顶部标题 -->
    <view class="header">
      <text class="title">每日打卡</text>
      <text class="subtitle">坚持学习，收获成长</text>
    </view>
    
	<!-- 排行榜入口按钮 -->
	<view class="ranking-button-container">
	  <button class="ranking-button" @click="goToRankingPage">
		<text class="icon">🏆</text>
		<text class="text">查看排行榜</text>
		<text class="arrow">→</text>
	  </button>
	</view>
	
    <!-- 打卡日历 -->
    <view class="calendar-container">
      <view class="month-title">{{ currentMonth }}月</view>
      <view class="weekdays">
        <text v-for="day in weekdays" :key="day" class="weekday">{{ day }}</text>
      </view>
      <view class="days">
        <view v-for="(day, index) in calendarDays" :key="index" class="day-container">
          <view 
            :class="['day', 
              { 'today': day.isToday, 
                'checked': day.checked,
                'current-month': day.isCurrentMonth
              }]"
            @click="handleDayClick(day)"
          >
            <text class="day-number">{{ day.day }}</text>
            <view v-if="day.checked" class="check-icon">✓</view>
            <view v-if="day.hasPoints" class="points">+{{ day.points }}</view>
          </view>
        </view>
      </view>
    </view>
    
    <!-- 打卡统计 -->
    <view class="stats-container">
      <view class="stat-item">
        <text class="stat-value">{{ checkedDays }}</text>
        <text class="stat-label">累计打卡</text>
      </view>
      <view class="stat-item">
        <text class="stat-value">{{ currentStreak }}</text>
        <text class="stat-label">连续打卡</text>
      </view>
      <view class="stat-item">
        <text class="stat-value">{{ totalPoints }}</text>
        <text class="stat-label">累计积分</text>
      </view>
    </view>
    
    <!-- 打卡按钮 -->
    <view class="checkin-button-container">
      <button 
        :class="['checkin-button', { 'checked': todayChecked }]"
        @click="handleCheckin"
      >
        {{ todayChecked ? '今日已打卡' : '立即打卡' }}
      </button>
      <text class="checkin-tip" v-if="!todayChecked">观看任意视频完成打卡</text>
      <button 
        class="go-to-video-button"
        @click="goToVideoPage"
      >
        去观看视频
      </button>
    </view>
    
    <!-- 积分规则 -->
    <view class="rules-container">
      <view class="section-title">积分规则</view>
      <view class="rule-item">
        <text class="rule-dot">•</text>
        <text class="rule-text">连续打卡1 - 3天每天奖励5积分</text>
      </view>
      <view class="rule-item">
        <text class="rule-dot">•</text>
        <text class="rule-text">连续打卡4 - 7天每天奖励8积分</text>
      </view>
	  <view class="rule-item">
	    <text class="rule-dot">•</text>
	    <text class="rule-text">连续打卡超过7天每天奖励10积分</text>
	  </view>
      <view class="rule-item">
        <text class="rule-dot">•</text>
        <text class="rule-text">积分可在积分商城兑换物品</text>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
	  return {
		weekdays: ['日', '一', '二', '三', '四', '五', '六'],
		currentDate: new Date(),
		checkinRecords: [], // 存储从后端获取的打卡记录
		todayChecked: false,
		checkedDays: 0,
		currentStreak: 0, // 连续打卡天数
		totalPoints: 0,
		currentUserId: null,
		checkinInfo: {
			checkinNum: 0,  // 连续签到天数
			isTodayChecked: false, // 今日是否签到
			lastCheckinDate: null  // 最后签到日期
		  },
		  markedDates: [] // 需要标记为已签到的日期
	  };
	},
  computed: {
    currentMonth() {
      return this.currentDate.getMonth() + 1;
    },
    calendarDays() {
      const year = this.currentDate.getFullYear();
      const month = this.currentDate.getMonth();
      const firstDay = new Date(year, month, 1);
      const lastDay = new Date(year, month + 1, 0);
      
      // 获取上个月最后几天
      const prevMonthDays = firstDay.getDay();
      const prevMonthLastDay = new Date(year, month, 0).getDate();
      
      // 获取下个月前几天
      const nextMonthDays = 6 - lastDay.getDay();
      
      const days = [];
      
      // 添加上个月日期
      for (let i = prevMonthDays - 1; i >= 0; i--) {
        const day = prevMonthLastDay - i;
        days.push({
          day,
          date: new Date(year, month - 1, day),
          isCurrentMonth: false,
          isToday: false,
          checked: this.isDateChecked(new Date(year, month - 1, day)),
          points: this.getPointsForDate(new Date(year, month - 1, day))
        });
      }
      
      // 添加本月日期
      for (let i = 1; i <= lastDay.getDate(); i++) {
		  const date = new Date(year, month, i);
		  const isToday = this.isSameDay(date, new Date());
		  const isChecked = this.isDateChecked(date); // 使用修复后的方法
		  
		  days.push({
			day: i,
			date,
			isCurrentMonth: true,
			isToday,
			checked: isChecked, // 直接使用比较结果
			points: isChecked ? this.calculatePoints(date) : 0,
			hasPoints: isChecked
		  });
		}
      
      // 添加下个月日期
      for (let i = 1; i <= nextMonthDays; i++) {
        days.push({
          day: i,
          date: new Date(year, month + 1, i),
          isCurrentMonth: false,
          isToday: false,
          checked: this.isDateChecked(new Date(year, month + 1, i)),
          points: this.getPointsForDate(new Date(year, month + 1, i))
        });
      }
      
      return days;
    }
  },
  onShow() {
    this.loadUserData();
    this.loadCheckinData();
  },
  methods: {
	  loadUserData() {
	        const user = uni.getStorageSync('user');
	        this.currentUserId = user ? user.id : null;
	      },
    async loadCheckinData() {
	  try {
		uni.request({
		  url: 'http://localhost:8080/checkin/getNum',
		  method: 'POST',
		  data: { userId: this.currentUserId },
		  success: (res) => {
		    if (res.statusCode === 200) {
		      // 同步后端数据到前端状态
				this.checkinInfo = {
				  checkinNum: res.data.data.checkinNum,
				  isTodayChecked: res.data.data.isTodayChecked,
				  lastCheckinDate: res.data.data.lastCheckinDate
				};
				
				this.todayChecked = this.checkinInfo.isTodayChecked; // 同步今日打卡状态
				this.currentStreak = this.checkinInfo.checkinNum; // 同步连续打卡天数
				this.checkedDays = res.data.data.checkinSum;
				this.totalPoints = res.data.data.checkinPoint;
				
				this.generateMarkedDates();
				this.$forceUpdate(); // 强制更新视图
		    } else {
		      uni.showToast({ title: '打卡失败', icon: 'none' });
		    }
		  }
		});
	  } catch (error) {
		console.error('获取签到信息失败:', error);
	  }
	},
	generateMarkedDates() {
	  this.markedDates = [];
	  if (!this.checkinInfo.checkinNum || !this.checkinInfo.lastCheckinDate) return;
	
	  // 转换后端日期格式为标准化格式（YYYY-MM-DD）
	  const lastDateStr = this.checkinInfo.lastCheckinDate.split(' ')[0];
	  const lastDate = new Date(lastDateStr.replace(/-/g, '/'));
	  
	  // 生成连续签到日期数组（包含最后打卡日往前推算）
	  //for (let i = 0; i < this.checkinInfo.checkinNum; i++) {
	  for (let i = this.checkinInfo.checkinNum - 1; i >= 0; i--) {
	    const date = new Date(lastDate);
	    date.setDate(date.getDate() - i);
	    const dateStr = [
	      date.getFullYear(),
	      String(date.getMonth() + 1).padStart(2, '0'),
	      String(date.getDate()).padStart(2, '0')
	    ].join('-');
	    this.markedDates.push(dateStr);
	  }
	  
	  console.log('Generated marked dates:', this.markedDates); // 调试用
	},
	 isDateChecked(date) {
	   if (!this.markedDates || !this.markedDates.length) return false;
	   
	   // 标准化日期格式为 YYYY-MM-DD
	   const dateStr = [
	     date.getFullYear(),
	     String(date.getMonth() + 1).padStart(2, '0'),
	     String(date.getDate()).padStart(2, '0')
	   ].join('-');
	   
	   return this.markedDates.includes(dateStr);
	 },
	// processCheckinData() {
	//   // 计算统计数据
	//   this.checkedDays = this.checkinRecords.length;
	//   this.totalPoints = this.checkinRecords.reduce((sum, record) => sum + (record.points || 0), 0);
	  
	//   // 检查今天是否已打卡
	//   const today = new Date();
	//   today.setHours(0, 0, 0, 0);
	//   this.todayChecked = this.checkinRecords.some(record => {
	// 	const recordDate = new Date(record.date);
	// 	recordDate.setHours(0, 0, 0, 0);
	// 	return recordDate.getTime() === today.getTime();
	//   });
	  
	//   // 计算连续打卡天数
	//   this.calculateStreak();
	// },
	async completeCheckin() {
	  try {
		const res = await uni.request({
		  url: 'http://localhost:8080/checkin/addNum',
		  method: 'POST',
		  data: { userId: this.currentUserId }
		});
		
		if (res[1].statusCode === 200) {
		  this.checkinInfo = res[1].data.data;
		  this.generateMarkedDates();
		  uni.showToast({
			title: `打卡成功！连续签到${this.checkinInfo.checkinNum}天`,
			icon: 'success'
		  });
		  this.loadCheckinData();
		}
	  } catch (error) {
		console.error('打卡失败:', error);
	  }
	},
	calculateStreak() {
	  this.currentStreak = 0;
	  if (this.checkinRecords.length > 0) {
		const sortedRecords = [...this.checkinRecords].sort((a, b) => new Date(b.date) - new Date(a.date));
		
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
		
		const today = new Date();
		today.setHours(0, 0, 0, 0);
		
		const yesterday = new Date(today);
		yesterday.setDate(yesterday.getDate() - 1);
		
		if (latestRecordDate.getTime() === today.getTime() || 
			latestRecordDate.getTime() === yesterday.getTime()) {
		  this.currentStreak = streak + 1;
		}
	  }
	},
    isSameDay(date1, date2) {
      return date1.getFullYear() === date2.getFullYear() &&
             date1.getMonth() === date2.getMonth() &&
             date1.getDate() === date2.getDate();
    },
    isDateChecked(date) {
      if (!this.markedDates || this.markedDates.length === 0) return false;
      
      // 将日期对象格式化为 YYYY-MM-DD
      const formatDate = (d) => {
        return [
          d.getFullYear(),
          String(d.getMonth() + 1).padStart(2, '0'),
          String(d.getDate()).padStart(2, '0')
        ].join('-');
      };
      
      const dateStr = formatDate(date);
      return this.markedDates.includes(dateStr);
    },
    // getPointsForDate(date) {
    //   if (!this.isDateChecked(date)) return 0;
      
    //   // 标准化日期格式
    //   const dateStr = [
    //     date.getFullYear(),
    //     String(date.getMonth() + 1).padStart(2, '0'),
    //     String(date.getDate()).padStart(2, '0')
    //   ].join('-');
      
    //   // 计算该日期在连续签到中的位置
    //   const index = this.markedDates.indexOf(dateStr);
    //   const consecutiveDays = this.checkinInfo.checkinNum - index;
      
    //   // 根据规则返回积分
    //   if (consecutiveDays <= 3) return 5;
    //   if (consecutiveDays <= 7) return 8;
    //   return 10;
    // },
	async handleCheckin() {
	  if (this.todayChecked) {
		uni.showToast({ title: '今日已打卡', icon: 'none' });
		return;
	  }
	  
	  uni.showModal({
		title: '提示',
		content: '请观看任意视频完成打卡',
		confirmText: '已观看',
		success: async (res) => {
		  if (res.confirm) {
			await this.completeCheckin();
		  }
		}
	  });
	},
    handleDayClick(day) {
      if (day.checked) {
        // 获取点击日期的打卡记录
        const record = this.checkinRecords.find(record => {
          const recordDate = new Date(record.date);
          return this.isSameDay(recordDate, day.date);
        });
        
        if (record) {
          // 计算连续打卡天数
          let consecutiveDays = 1;
          const clickedDate = new Date(day.date);
          clickedDate.setHours(0, 0, 0, 0);
          
          // 按日期排序（从早到晚）
          const sortedRecords = [...this.checkinRecords].sort((a, b) => 
            new Date(a.date) - new Date(b.date)
          );
          
          // 查找点击日期之前的连续打卡天数
          for (let i = sortedRecords.length - 1; i >= 0; i--) {
            const currentDate = new Date(sortedRecords[i].date);
            currentDate.setHours(0, 0, 0, 0);
            
            // 如果是同一天，跳过
            if (this.isSameDay(currentDate, clickedDate)) continue;
            
            // 计算日期差
            const diffDays = Math.floor(
              (clickedDate - currentDate) / (1000 * 60 * 60 * 24)
            );
            
            if (diffDays === 1) {
              consecutiveDays++;
              clickedDate.setDate(clickedDate.getDate() - 1);
            } else {
              break;
            }
          }
          
          // 根据连续天数确定积分规则
          let pointsRule = "";
          if (consecutiveDays <= 3) {
            pointsRule = "1-3天：+5积分";
          } else if (consecutiveDays <= 7) {
            pointsRule = "4-7天：+8积分";
          } else {
            pointsRule = ">7天：+10积分";
          }
          
          uni.showToast({
            title: `${day.day}日打卡（连续${consecutiveDays}天）\n获得${day.points}积分\n规则：${pointsRule}`,
            icon: 'none',
            duration: 3000
          });
        }
      }
    },
 //    // 修改handleDayClick方法
	// handleDayClick(day) {
	//   if (this.isDateChecked(day.date)) {
	// 	const points = this.calculatePoints(day.date);
	// 	uni.showToast({
	// 	  title: `${day.day}日打卡\n获得${points}积分`,
	// 	  icon: 'none',
	// 	  duration: 2000
	// 	});
	//   }
	// },
	
	calculatePoints(date) {
		console.log("date === " + date);
	  
	  // 计算该日期对应的积分
	  const dateStr = [
	    date.getFullYear(),
	    String(date.getMonth() + 1).padStart(2, '0'),
	    String(date.getDate()).padStart(2, '0')
	  ].join('-');
	  
	  // 找到该日期在markedDates中的索引
	  const index = this.markedDates.indexOf(dateStr);
	  console.log("markedDates === " + this.markedDates);
	  // 如果日期不在markedDates中，返回0
	  if (index === -1) return 0;
	  
	  // 计算连续签到天数（从该日期开始往前数连续的天数）
	  let consecutiveDays = 1;
	  const currentDate = new Date(dateStr);
	  
	  // 从当前日期往前查找连续签到的天数
	  for (let i = index - 1; i >= 0; i--) {
	    const prevDate = new Date(this.markedDates[i]);
	    const diffDays = Math.floor((currentDate - prevDate) / (1000 * 60 * 60 * 24));
	    console.log("currentDate === " + currentDate);
		console.log("prevDate === " + prevDate);
		console.log("diffDays === " + diffDays);
		console.log("consecutiveDays === " + consecutiveDays);
		
	    if (diffDays === 1) {
	      consecutiveDays++;
	      currentDate.setDate(currentDate.getDate() - 1);
	    } else {
	      break;
	    }
	  }
	  
	  // 根据连续天数应用积分规则
	  if (consecutiveDays <= 3) return 5;
	  if (consecutiveDays <= 7) return 7;  // 修改这里从8改为7
	  return 10;
	},
	
	// 修改 getPointsForDate 方法
	getPointsForDate(date) {
	  return this.calculatePoints(date);
	},
	
	// 修改 handleDayClick 方法中的积分规则提示
	handleDayClick(day) {
	  if (this.isDateChecked(day.date)) {
	    const points = this.calculatePoints(day.date);
	    let ruleText = "";
	    if (points === 5) ruleText = "1-3天：+5积分";
	    else if (points === 7) ruleText = "4-7天：+7积分";
	    else ruleText = ">7天：+10积分";
	    
	    uni.showToast({
	      title: `${day.day}日打卡\n获得${points}积分\n规则：${ruleText}`,
	      icon: 'none',
	      duration: 2000
	    });
	  }
	},
    goToVideoPage() {
      uni.switchTab({
        url: '/pages/video/index'
      });
    },
	// 新增前往排行榜页面的方法
	goToRankingPage() {
	  uni.navigateTo({
		url: '/pages/rank/index'
	  });
	},
  }
};
</script>

<style>
.checkin-page {
  padding: 30rpx;
  background-color: #f5f9ff;
  min-height: 100vh;
}

.header {
  margin-bottom: 40rpx;
  text-align: center;
}

.title {
  font-size: 40rpx;
  font-weight: bold;
  color: #333;
  display: block;
  margin-bottom: 10rpx;
}

.subtitle {
  font-size: 26rpx;
  color: #666;
}

.calendar-container {
  background-color: #fff;
  border-radius: 20rpx;
  padding: 30rpx;
  margin-bottom: 30rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
}

.month-title {
  font-size: 32rpx;
  font-weight: bold;
  color: #333;
  text-align: center;
  margin-bottom: 30rpx;
}

.weekdays {
  display: flex;
  margin-bottom: 20rpx;
}

.weekday {
  flex: 1;
  text-align: center;
  font-size: 28rpx;
  color: #666;
}

.days {
  display: flex;
  flex-wrap: wrap;
}

.day-container {
  width: 14.28%;
  aspect-ratio: 1;
  padding: 8rpx;
  box-sizing: border-box;
}

.day {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: relative;
}

.day.current-month {
  background-color: #fff;
}

.day.today {
  border: 2rpx solid #1989fa;
}

.day.checked {
  background-color: #e6f2ff;
}

.day-number {
  font-size: 28rpx;
  color: #333;
}

.day:not(.current-month) .day-number {
  color: #ccc;
}

.day.checked .day-number {
  color: #1989fa;
  font-weight: bold;
}

.check-icon {
  position: absolute;
  top: 10rpx;
  right: 10rpx;
  width: 30rpx;
  height: 30rpx;
  background-color: #1989fa;
  color: #fff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20rpx;
}

.points {
  font-size: 20rpx;
  color: #ff9500;
  margin-top: 4rpx;
}

.stats-container {
  display: flex;
  justify-content: space-around;
  background-color: #fff;
  border-radius: 20rpx;
  padding: 30rpx 0;
  margin-bottom: 30rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-value {
  font-size: 40rpx;
  font-weight: bold;
  color: #1989fa;
  margin-bottom: 10rpx;
}

.stat-label {
  font-size: 26rpx;
  color: #666;
}

.checkin-button-container {
  background-color: #fff;
  border-radius: 20rpx;
  padding: 40rpx 30rpx;
  margin-bottom: 30rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
}

.checkin-button {
  width: 80%;
  height: 90rpx;
  line-height: 90rpx;
  background: linear-gradient(135deg, #1989fa, #36b5ff);
  color: #fff;
  font-size: 32rpx;
  border-radius: 45rpx;
  margin-bottom: 20rpx;
  border: none;
}

.checkin-button.checked {
  background: #e6f2ff;
  color: #1989fa;
}

.checkin-tip {
  font-size: 26rpx;
  color: #666;
  margin-bottom: 30rpx;
}

.go-to-video-button {
  width: 80%;
  height: 80rpx;
  line-height: 80rpx;
  background-color: #fff;
  color: #1989fa;
  font-size: 30rpx;
  border-radius: 40rpx;
  border: 1rpx solid #1989fa;
}

.rules-container {
  background-color: #fff;
  border-radius: 20rpx;
  padding: 30rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
}

.section-title {
  font-size: 32rpx;
  font-weight: bold;
  color: #333;
  margin-bottom: 20rpx;
}

.rule-item {
  display: flex;
  align-items: center;
  margin-bottom: 15rpx;
}

.rule-dot {
  color: #1989fa;
  margin-right: 10rpx;
}

.rule-text {
  font-size: 26rpx;
  color: #666;
}
/* 新增排行榜按钮样式 */
.ranking-button-container {
  margin: 20rpx 30rpx 30rpx;
}

.ranking-button {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  height: 90rpx;
  line-height: 90rpx;
  background: linear-gradient(135deg, #ffd700, #ffcc00);
  color: #8b4513;
  font-size: 32rpx;
  border-radius: 45rpx;
  border: none;
  padding: 0 30rpx;
  box-shadow: 0 4rpx 12rpx rgba(255, 204, 0, 0.3);
}

.ranking-button .icon {
  font-size: 36rpx;
  margin-right: 15rpx;
}

.ranking-button .text {
  flex: 1;
  text-align: left;
  font-weight: bold;
}

.ranking-button .arrow {
  font-size: 36rpx;
  margin-left: 15rpx;
}
</style>