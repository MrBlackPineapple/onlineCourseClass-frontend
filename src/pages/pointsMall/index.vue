<template>
  <view class="points-mall-container">
    <!-- 顶部积分信息 -->
    <view class="points-header">
      <view class="points-balance">
        <text class="balance-title">我的积分</text>
        <text class="balance-value">{{userPoints}}</text>
      </view>
      <view class="points-rule" @click="showRules">积分规则 ></view>
    </view>

    <!-- 商品分类选项卡 -->
    <van-tabs :active="activeTab" @change="onTabChange" color="#1989fa" line-width="20px">
      <van-tab title="全部商品"></van-tab>
      <van-tab title="热门兑换"></van-tab>
      <van-tab title="虚拟商品"></van-tab>
      <van-tab title="实物商品"></van-tab>
    </van-tabs>

    <!-- 商品列表 -->
    <view class="goods-list">
      <view class="goods-item" v-for="(item, index) in goodsList" :key="index" @click="showGoodsDetail(item)">
        <view class="goods-image-container">
          <image class="goods-image" :src="item.image" mode="aspectFill"></image>
          <view class="hot-tag" v-if="item.isHot">热销</view>
        </view>
        <view class="goods-info">
          <text class="goods-name">{{item.name}}</text>
          <view class="goods-points">
            <text class="points-text">{{item.points}}</text>
            <text class="points-unit">积分</text>
          </view>
          <view class="goods-action">
            <van-button 
              size="mini" 
              round 
              type="info" 
              :disabled="userPoints < item.points"
              @click.stop="exchangeGoods(item)"
            >
              立即兑换
            </van-button>
          </view>
        </view>
      </view>
    </view>

    <!-- 积分规则弹窗 -->
    <van-popup :show="showRulesPopup" @close="hideRules" round position="bottom" custom-style="height: 60%">
      <view class="rules-popup">
        <view class="popup-header">
          <text class="popup-title">积分规则</text>
          <van-icon name="close" size="18px" @click="hideRules" />
        </view>
        <scroll-view class="rules-content" scroll-y>
          <view class="rule-item" v-for="(rule, index) in pointRules" :key="index">
            <text class="rule-title">{{rule.title}}</text>
            <text class="rule-desc">{{rule.desc}}</text>
          </view>
        </scroll-view>
      </view>
    </van-popup>

    <!-- 商品详情弹窗 -->
    <van-popup :show="showDetailPopup" @close="hideDetail" round>
      <view class="detail-popup" v-if="currentGoods">
        <image class="detail-image" :src="currentGoods.image" mode="widthFix"></image>
        <view class="detail-content">
          <text class="detail-name">{{currentGoods.name}}</text>
          <text class="detail-points">{{currentGoods.points}}积分</text>
          <text class="detail-desc">{{currentGoods.description}}</text>
          
          <view class="detail-stock">库存: {{currentGoods.stock}}件</view>
          
          <view class="detail-buttons">
            <van-button 
              block 
              round 
              type="info" 
              :disabled="userPoints < currentGoods.points || currentGoods.stock <= 0"
              @click="exchangeGoods(currentGoods)"
            >
              {{currentGoods.stock <= 0 ? '已售罄' : '立即兑换'}}
            </van-button>
          </view>
        </view>
      </view>
    </van-popup>
  </view>
</template>

<script>
import {getStorage, setStorage} from '@/utils/storage'	
export default {
  data() {
    return {
	  userId: "",
      userPoints: "", // 用户当前积分
      activeTab: 0, // 当前选中的标签页
      showRulesPopup: false, // 是否显示规则弹窗
      showDetailPopup: false, // 是否显示详情弹窗
      currentGoods: null, // 当前查看的商品
      pointRules: [
        {
          title: "积分获取",
          desc: "每日签到可获得10积分，连续签到7天额外奖励50积分"
        },
        {
          title: "积分兑换",
          desc: "1积分=1元人民币价值，兑换商品后积分将相应扣除"
        },
        {
          title: "积分有效期",
          desc: "积分有效期为1年，过期未使用的积分将自动清零"
        },
        {
          title: "兑换说明",
          desc: "虚拟商品兑换后将在24小时内发放，实物商品将在3个工作日内发货"
        }
      ],
      goodsList: [
        {
          id: 1,
          name: "星巴克电子券",
          points: 300,
          image: "https://via.placeholder.com/300x200?text=Starbucks",
          description: "价值30元的星巴克电子代金券，可在全国门店使用",
          stock: 15,
          isHot: true,
          category: ["虚拟商品"]
        },
        {
          id: 2,
          name: "腾讯视频月卡",
          points: 500,
          image: "https://via.placeholder.com/300x200?text=Tencent",
          description: "腾讯视频VIP会员月卡，享受无广告观影体验",
          stock: 8,
          isHot: true,
          category: ["虚拟商品"]
        },
        {
          id: 3,
          name: "品牌保温杯",
          points: 800,
          image: "https://via.placeholder.com/300x200?text=Thermos",
          description: "高品质不锈钢保温杯，保热保冷12小时",
          stock: 5,
          category: ["实物商品"]
        },
        {
          id: 4,
          name: "网易云音乐月卡",
          points: 400,
          image: "https://via.placeholder.com/300x200?text=NetEase",
          description: "网易云音乐VIP会员月卡，享受无损音质",
          stock: 10,
          category: ["虚拟商品"]
        },
        {
          id: 5,
          name: "无线蓝牙耳机",
          points: 1500,
          image: "https://via.placeholder.com/300x200?text=Earphone",
          description: "高品质无线蓝牙耳机，续航时间长达8小时",
          stock: 3,
          category: ["实物商品"]
        },
        {
          id: 6,
          name: "京东电子卡",
          points: 1000,
          image: "https://via.placeholder.com/300x200?text=JD",
          description: "价值100元的京东电子礼品卡，全场通用",
          stock: 20,
          isHot: true,
          category: ["虚拟商品"]
        }
      ]
    }
  },
  onShow() {
      this.queryUserPoints();
  },
  methods: {
	async queryUserPoints() {
		var userInfo=getStorage('user');
		console.log("userId ============   " + userInfo.id);
		this.userId = userInfo.id;
		console.log("videoId" + this.videoId);
		
	    try {
	      // 使用 uni.request 发送请求
	      await uni.request({
	        url: 'http://localhost:8080/user/getUserInfo', // 替换为你的后端API地址
	        method: 'POST',
			data: {
				userId: this.userId
			},
	  	   success: (res) => {
	  	          console.log('res', res.data.data); // 打印响应数据，检查格式
	  			  if (res.statusCode === 200) {
					this.userPoints = res.data.data.point; // 假设返回的数据是评论列表
				  } else {
					console.error('获取用户积分信息失败:', res.data.data);
				  }
	  	      }
	      });
	  
	    } catch (error) {
	      console.error('获取用户积分信息时出错:', error);
	    }
	}, 
    onTabChange(event) {
      this.activeTab = event.detail.index;
      // 这里可以根据选中的标签筛选商品
    },
    showRules() {
      this.showRulesPopup = true;
    },
    hideRules() {
      this.showRulesPopup = false;
    },
    showGoodsDetail(item) {
      this.currentGoods = item;
      this.showDetailPopup = true;
    },
    hideDetail() {
      this.showDetailPopup = false;
    },
    exchangeGoods(item) {
      uni.showModal({
        title: '确认兑换',
        content: `确定要兑换【${item.name}】吗？将扣除${item.points}积分`,
        success: (res) => {
          if (res.confirm) {
            // 这里应该是调用兑换接口
            this.userPoints -= item.points;
            item.stock -= 1;
            uni.showToast({
              title: '兑换成功',
              icon: 'success'
            });
            this.hideDetail();
          }
        }
      });
    }
  }
}
</script>

<style>
.points-mall-container {
  background-color: #f7f8fa;
  min-height: 100vh;
  padding-bottom: 20px;
}

/* 顶部积分信息 */
.points-header {
  background: linear-gradient(135deg, #1989fa, #46a3ff);
  color: white;
  padding: 20px 15px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.points-balance {
  display: flex;
  flex-direction: column;
}

.balance-title {
  font-size: 14px;
  opacity: 0.9;
}

.balance-value {
  font-size: 28px;
  font-weight: bold;
  margin-top: 5px;
}

.points-rule {
  font-size: 13px;
  padding: 5px 10px;
  background-color: rgba(255,255,255,0.2);
  border-radius: 15px;
}

/* 商品列表 */
.goods-list {
  display: flex;
  flex-wrap: wrap;
  padding: 10px;
  justify-content: space-between;
}

.goods-item {
  width: 48%;
  background-color: white;
  border-radius: 8px;
  overflow: hidden;
  margin-bottom: 15px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
}

.goods-image-container {
  position: relative;
  width: 100%;
  height: 0;
  padding-bottom: 70%;
}

.goods-image {
  position: absolute;
  width: 100%;
  height: 100%;
}

.hot-tag {
  position: absolute;
  top: 5px;
  right: 5px;
  background-color: #ff4444;
  color: white;
  font-size: 12px;
  padding: 2px 6px;
  border-radius: 10px;
}

.goods-info {
  padding: 10px;
}

.goods-name {
  font-size: 14px;
  color: #333;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  overflow: hidden;
  height: 40px;
  line-height: 20px;
}

.goods-points {
  margin-top: 8px;
  display: flex;
  align-items: baseline;
}

.points-text {
  color: #ff4444;
  font-size: 18px;
  font-weight: bold;
}

.points-unit {
  color: #999;
  font-size: 12px;
  margin-left: 2px;
}

.goods-action {
  margin-top: 10px;
  text-align: center;
}

/* 弹窗样式 */
.rules-popup {
  padding: 20px;
}

.popup-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.popup-title {
  font-size: 18px;
  font-weight: bold;
}

.rules-content {
  height: calc(100% - 40px);
}

.rule-item {
  margin-bottom: 20px;
}

.rule-title {
  display: block;
  font-size: 16px;
  font-weight: bold;
  margin-bottom: 8px;
  color: #1989fa;
}

.rule-desc {
  display: block;
  font-size: 14px;
  color: #666;
  line-height: 1.6;
}

.detail-popup {
  width: 280px;
}

.detail-image {
  width: 100%;
  display: block;
}

.detail-content {
  padding: 15px;
}

.detail-name {
  font-size: 18px;
  font-weight: bold;
  display: block;
  margin-bottom: 10px;
}

.detail-points {
  color: #ff4444;
  font-size: 20px;
  font-weight: bold;
  display: block;
  margin-bottom: 15px;
}

.detail-desc {
  color: #666;
  font-size: 14px;
  line-height: 1.6;
  display: block;
  margin-bottom: 20px;
}

.detail-stock {
  color: #999;
  font-size: 13px;
  margin-bottom: 20px;
}

.detail-buttons {
  margin-top: 20px;
}
</style>