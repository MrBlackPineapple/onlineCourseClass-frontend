<template>
	<view class="container">
		<!-- 轮播图区域 -->
		<view class="swiper-container">
			<swiper class="swiper" indicator-dots="true" autoplay="true" interval="3000" duration="500" circular="true">
				<swiper-item v-for="(item, index) in 3" :key="index">
					<image class="swiper-image" :src="`/static/images/swaper${index+1}.jpg`" mode="aspectFill"/>
				</swiper-item>
			</swiper>
		</view>

		<!-- 快捷入口 -->
		<view class="quick-access">
			<navigator url="/pages/index/courseware/courseware" class="access-item">
				<view class="access-icon">
					<image src="/static/icon/kj.png" mode="aspectFit"></image>
				</view>
				<text class="access-text">课件库</text>
			</navigator>
			<navigator url="/pages/index/paper/paper" class="access-item">
				<view class="access-icon">
					<image src="/static/icon/paper.png" mode="aspectFit"></image>
				</view>
				<text class="access-text">试卷库</text>
			</navigator>
		</view>

		<!-- 课程标题区域 -->
		<view class="section-header">
			<text class="section-title">{{message}}</text>
			<view class="add-button" @click="addKcShow=true">
				<image src="/static/icon/add.png" mode="aspectFit"></image>
			</view>
		</view>

		<!-- 课程列表 -->
		<scroll-view scroll-y="true" class="course-list">
			<view v-for="(item,i) in mCourse" :key="i" class="course-card">
				<view class="course-header">
					<text class="course-title">{{item.courseName}}</text>
					<view class="course-menu" @click.stop="clsIsShow=true">
						<van-icon name="bars" size="18px" color="#666"/>
					</view>
				</view>
				
				<template v-if="!roleId">
					<view class="class-item" @click="managerCls(item)">
						<view class="class-info">
							<text class="class-name">{{item.className}}</text>
							<text class="class-count">{{item.classNum}}人</text>
						</view>
						<van-icon name="arrow" size="16px" color="#999"/>
					</view>
				</template>
				
				<template v-else>
					<view v-for="(item2, j) in item.classList" :key="j" class="class-item" @click="managerCls(item.courseId,item2)">
						<view class="class-info">
							<text class="class-name">{{item2.className}}</text>
							<text class="class-count">{{item2.classNum}}人</text>
						</view>
						<van-icon name="arrow" size="16px" color="#999"/>
					</view>
				</template>
			</view>
		</scroll-view>

		<!-- 底部悬浮签到按钮 -->
		<floating-checkin></floating-checkin>

		<!-- 弹窗组件保持不变 -->
		<van-action-sheet
			:show="addKcShow"
			:actions="actions"
			@select="onSelect"
			@cancel="addKcShow=false"
			round
			cancel-text="取消"
		/>
		<!-- 其他弹窗组件... -->
	</view>
</template>

<script>
	// 原有导入保持不变
	export default {
		// 原有数据和方法保持不变
	}
</script>

<style>
	.container {
		background-color: #f5f7fa;
		min-height: 100vh;
		padding-bottom: 100rpx;
	}

	/* 轮播图样式 */
	.swiper-container {
		padding: 20rpx;
	}
	.swiper {
		height: 300rpx;
		border-radius: 16rpx;
		overflow: hidden;
		box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.1);
	}
	.swiper-image {
		width: 100%;
		height: 100%;
	}

	/* 快捷入口样式 */
	.quick-access {
		display: flex;
		justify-content: space-around;
		padding: 30rpx 0;
		background-color: #fff;
		margin: 20rpx;
		border-radius: 16rpx;
		box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
	}
	.access-item {
		display: flex;
		flex-direction: column;
		align-items: center;
	}
	.access-icon {
		width: 100rpx;
		height: 100rpx;
		background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		margin-bottom: 10rpx;
	}
	.access-icon image {
		width: 60rpx;
		height: 60rpx;
	}
	.access-text {
		font-size: 28rpx;
		color: #333;
	}

	/* 课程标题区域 */
	.section-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 30rpx;
		background-color: #fff;
		margin-top: 20rpx;
	}
	.section-title {
		font-size: 36rpx;
		font-weight: bold;
		color: #333;
	}
	.add-button {
		width: 60rpx;
		height: 60rpx;
		background-color: #2575fc;
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
	}
	.add-button image {
		width: 30rpx;
		height: 30rpx;
	}

	/* 课程列表样式 */
	.course-list {
		height: calc(100vh - 600rpx);
		padding: 0 20rpx;
	}
	.course-card {
		background-color: #fff;
		border-radius: 16rpx;
		padding: 20rpx;
		margin-bottom: 20rpx;
		box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.05);
	}
	.course-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 20rpx;
		padding-bottom: 20rpx;
		border-bottom: 1rpx solid #eee;
	}
	.course-title {
		font-size: 32rpx;
		font-weight: bold;
		color: #333;
	}
	.course-menu {
		padding: 10rpx;
	}

	/* 班级项样式 */
	.class-item {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 20rpx 0;
	}
	.class-info {
		display: flex;
		flex-direction: column;
	}
	.class-name {
		font-size: 28rpx;
		color: #333;
		margin-bottom: 10rpx;
	}
	.class-count {
		font-size: 24rpx;
		color: #ff5722;
	}
</style>