<template>
    <view class="container">
        <view class="header">
            <text class="title">新闻资讯</text>
        </view>
        <view class="news-list">
            <view 
                v-for="item in newsList" 
                :key="item.id" 
                class="news-item"
                @click="goToDetail(item)"
            >
                <image :src="item.image" class="news-image" mode="aspectFill"></image>
                <view class="news-content">
                    <text class="news-title">{{ item.title }}</text>
                    <view class="news-meta">
                        <text class="news-source">{{ item.source }}</text>
                        <text class="news-time">{{ item.time }}</text>
                    </view>
                </view>
            </view>
        </view>
    </view>
</template>

<script>
export default {
    data() {
        return {
            newsList: [
                {
                    id: 1,
                    title: '2026年科技发展趋势展望',
                    source: '科技日报',
                    time: '2026-06-01',
                    image: 'https://picsum.photos/seed/tech1/400/300',
                    content: '随着人工智能、区块链、量子计算等技术的快速发展，2026年将迎来科技领域的重大突破。本文将详细介绍本年度最值得关注的技术趋势，包括AI的商业化应用、元宇宙的发展、以及可持续能源技术的革新...'
                },
                {
                    id: 2,
                    title: '移动应用开发新框架介绍',
                    source: '开发者周刊',
                    time: '2026-05-30',
                    image: 'https://picsum.photos/seed/code1/400/300',
                    content: 'UniApp作为新一代跨平台开发框架，凭借其一次编写、多端运行的特性，正逐渐成为开发者的首选。本文将深入分析UniApp的技术架构和最佳实践，帮助开发者快速上手...'
                },
                {
                    id: 3,
                    title: '数字化转型助力企业发展',
                    source: '商业评论',
                    time: '2026-05-29',
                    image: 'https://picsum.photos/seed/biz1/400/300',
                    content: '在数字经济时代，企业的数字化转型已成为必然趋势。从云计算到大数据分析，从物联网到智能制造，数字化正在重塑企业的运营模式和竞争格局...'
                },
                {
                    id: 4,
                    title: '远程办公新趋势解读',
                    source: '职场观察',
                    time: '2026-05-28',
                    image: 'https://picsum.photos/seed/work1/400/300',
                    content: '后疫情时代，远程办公已经成为很多企业的常态化选择。混合办公模式、虚拟协作工具的创新，正在改变着我们的工作方式...'
                },
                {
                    id: 5,
                    title: '健康生活方式指南',
                    source: '健康时报',
                    time: '2026-05-27',
                    image: 'https://picsum.photos/seed/health1/400/300',
                    content: '在快节奏的现代生活中，保持健康的生活方式越来越重要。本文将从饮食、运动、睡眠等多个维度，为读者提供科学的健康建议...'
                }
            ]
        }
    },
    methods: {
        goToDetail(item) {
            uni.navigateTo({
                url: '/pages/detail/detail?id=' + item.id
            })
        }
    }
}
</script>

<style scoped>
.container {
    padding: 20rpx;
}

.header {
    padding: 30rpx 0;
    text-align: center;
}

.title {
    font-size: 40rpx;
    font-weight: bold;
    color: #333;
}

.news-list {
    display: flex;
    flex-direction: column;
    gap: 20rpx;
}

.news-item {
    display: flex;
    background-color: #fff;
    border-radius: 16rpx;
    padding: 24rpx;
    box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.08);
}

.news-image {
    width: 200rpx;
    height: 140rpx;
    border-radius: 12rpx;
    flex-shrink: 0;
}

.news-content {
    flex: 1;
    margin-left: 24rpx;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
}

.news-title {
    font-size: 30rpx;
    color: #333;
    font-weight: 500;
    line-height: 1.4;
    display: -webkit-box;
    -webkit-box-orient: vertical;
    -webkit-line-clamp: 2;
    overflow: hidden;
}

.news-meta {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 16rpx;
}

.news-source {
    font-size: 24rpx;
    color: #666;
}

.news-time {
    font-size: 24rpx;
    color: #999;
}
</style>
