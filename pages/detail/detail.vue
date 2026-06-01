<template>
    <view class="container" v-if="newsDetail">
        <image :src="newsDetail.image" class="detail-image" mode="widthFix"></image>
        <view class="detail-content">
            <text class="detail-title">{{ newsDetail.title }}</text>
            <view class="detail-meta">
                <text class="detail-source">{{ newsDetail.source }}</text>
                <text class="detail-time">{{ newsDetail.time }}</text>
            </view>
            <view class="detail-text">
                <text>{{ newsDetail.content }}</text>
            </view>
            <view class="detail-text">
                <text>这是新闻的更多内容，展示了UniApp中详情页的完整布局。你可以在这里添加更多的内容，包括图片、视频、引用等等。</text>
            </view>
            <view class="detail-text">
                <text>UniApp是一个使用Vue.js开发所有前端应用的框架，开发者编写一套代码，可以发布到iOS、Android、Web（响应式）、以及各种小程序（微信/支付宝/百度/头条/QQ/钉钉/淘宝）、快应用等多个平台。</text>
            </view>
            <view class="detail-text">
                <text>希望这个简单的案例能够帮助你快速了解UniApp的开发流程！</text>
            </view>
        </view>
        <view class="back-btn" @click="goBack">
            <text class="back-text">返回列表</text>
        </view>
    </view>
    <view class="loading" v-else>
        <text>加载中...</text>
    </view>
</template>

<script>
export default {
    data() {
        return {
            newsDetail: null
        }
    },
    onLoad(options) {
        this.loadNewsDetail(options.id)
    },
    methods: {
        loadNewsDetail(id) {
            const newsList = [
                {
                    id: 1,
                    title: '2026年科技发展趋势展望',
                    source: '科技日报',
                    time: '2026-06-01',
                    image: 'https://picsum.photos/seed/tech2/800/400',
                    content: '随着人工智能、区块链、量子计算等技术的快速发展，2026年将迎来科技领域的重大突破。本文将详细介绍本年度最值得关注的技术趋势，包括AI的商业化应用、元宇宙的发展、以及可持续能源技术的革新...'
                },
                {
                    id: 2,
                    title: '移动应用开发新框架介绍',
                    source: '开发者周刊',
                    time: '2026-05-30',
                    image: 'https://picsum.photos/seed/code2/800/400',
                    content: 'UniApp作为新一代跨平台开发框架，凭借其一次编写、多端运行的特性，正逐渐成为开发者的首选。本文将深入分析UniApp的技术架构和最佳实践，帮助开发者快速上手...'
                },
                {
                    id: 3,
                    title: '数字化转型助力企业发展',
                    source: '商业评论',
                    time: '2026-05-29',
                    image: 'https://picsum.photos/seed/biz2/800/400',
                    content: '在数字经济时代，企业的数字化转型已成为必然趋势。从云计算到大数据分析，从物联网到智能制造，数字化正在重塑企业的运营模式和竞争格局...'
                },
                {
                    id: 4,
                    title: '远程办公新趋势解读',
                    source: '职场观察',
                    time: '2026-05-28',
                    image: 'https://picsum.photos/seed/work2/800/400',
                    content: '后疫情时代，远程办公已经成为很多企业的常态化选择。混合办公模式、虚拟协作工具的创新，正在改变着我们的工作方式...'
                },
                {
                    id: 5,
                    title: '健康生活方式指南',
                    source: '健康时报',
                    time: '2026-05-27',
                    image: 'https://picsum.photos/seed/health2/800/400',
                    content: '在快节奏的现代生活中，保持健康的生活方式越来越重要。本文将从饮食、运动、睡眠等多个维度，为读者提供科学的健康建议...'
                }
            ]
            
            setTimeout(() => {
                this.newsDetail = newsList.find(item => item.id === parseInt(id))
            }, 300)
        },
        goBack() {
            uni.navigateBack()
        }
    }
}
</script>

<style scoped>
.container {
    padding-bottom: 120rpx;
}

.detail-image {
    width: 100%;
    height: 400rpx;
}

.detail-content {
    padding: 40rpx 30rpx;
    background-color: #fff;
}

.detail-title {
    font-size: 40rpx;
    font-weight: bold;
    color: #333;
    line-height: 1.5;
    display: block;
}

.detail-meta {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin: 30rpx 0;
    padding-bottom: 30rpx;
    border-bottom: 1rpx solid #eee;
}

.detail-source {
    font-size: 26rpx;
    color: #007aff;
}

.detail-time {
    font-size: 26rpx;
    color: #999;
}

.detail-text {
    margin-bottom: 30rpx;
    line-height: 1.8;
}

.detail-text text {
    font-size: 30rpx;
    color: #444;
}

.back-btn {
    position: fixed;
    bottom: 40rpx;
    left: 50%;
    transform: translateX(-50%);
    width: 300rpx;
    height: 80rpx;
    background: linear-gradient(135deg, #007aff, #0056b3);
    border-radius: 40rpx;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 8rpx 20rpx rgba(0, 122, 255, 0.3);
}

.back-text {
    color: #fff;
    font-size: 28rpx;
    font-weight: 500;
}

.loading {
    display: flex;
    align-items: center;
    justify-content: center;
    height: 100vh;
    font-size: 30rpx;
    color: #999;
}
</style>
