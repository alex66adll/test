# UniApp 新闻列表 + 详情页案例

这是一个简单的 UniApp 学习案例，包含新闻列表和详情页两个页面。

## 项目结构

```
test/
├── App.vue              # 应用入口文件
├── manifest.json        # 应用配置文件
├── pages.json           # 页面路由配置
├── uni.scss             # 全局样式变量
├── pages/
│   ├── index/
│   │   └── index.vue    # 新闻列表页面
│   └── detail/
│       └── detail.vue   # 新闻详情页面
└── README.md            # 项目说明
```

## 功能说明

### 1. 新闻列表页
- 展示多条新闻卡片
- 包含标题、来源、时间和图片
- 点击卡片跳转到详情页

### 2. 新闻详情页
- 展示新闻完整内容
- 包含大图、标题、来源、时间和正文
- 返回按钮

## 运行方法

1. 安装 HBuilderX 编辑器
2. 用 HBuilderX 打开此项目
3. 点击运行 → 运行到浏览器 → 选择浏览器（Chrome等）
4. 或者运行到手机模拟器/真机

## 核心技术点

- **页面路由**：使用 `uni.navigateTo()` 和 `uni.navigateBack()` 进行页面跳转
- **列表渲染**：使用 `v-for` 循环渲染新闻列表
- **数据传递**：通过 URL 参数传递新闻 ID
- **条件渲染**：使用 `v-if` 和 `v-else` 处理加载状态
- **样式布局**：使用 Flex 布局和 rpx 单位

## 学习建议

1. 先看 `pages.json` 了解页面配置
2. 再看 `pages/index/index.vue` 学习列表页面实现
3. 最后看 `pages/detail/detail.vue` 学习详情页实现
4. 尝试修改新闻数据和样式，熟悉 UniApp 开发
# test
