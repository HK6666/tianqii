# Weather Cards

高端手表表盘风格的天气卡片组件，纯 HTML/CSS/JavaScript 实现，无依赖框架。

## 效果预览

- **四种天气状态**：晴天 ☀️、多云 ☁️、雨天 🌧️、雪天 ❄️
- **动态背景**：点击卡片切换整个页面的天气背景
- **精致交互**：弹跳、涟漪、3D倾斜、发光效果

## 特性

### 视觉设计
- 精密刻度圆环（48个刻度）
- 精密温度条（40段动态显示）
- 圆形湿度指示器
- 克制配色，高端质感
- 纯黑/暗色背景，单色系设计

### 交互动画
- **悬停效果**：卡片上浮 + 3D倾斜
- **点击效果**：弹性弹跳 + 涟漪扩散
- **按下反馈**：微缩放
- **激活状态**：彩色光晕边框

### 天气特效

#### 晴天
- 12道太阳光芒旋转动画
- 金色光晕脉动
- 20个浮动粒子
- 背景温暖渐变

#### 多云
- 三层云层漂移
- 柔和灰蓝色调
- 云层缓慢流动（25秒循环）

#### 雨天
- 背景雨滴下落（100个）
- 卡片顶部溅起效果（模拟雨滴打在卡片）
- 卡片内部雨滴（25个）
- 触底反弹溅起3-6个小水滴
- 冷蓝色调

#### 雪天
- 80片雪花飘落旋转
- 冰白色调
- 雪花大小随机

### 技术特点
- 纯 CSS 动画，性能优化
- 弹性缓动曲线 `cubic-bezier(0.34, 1.56, 0.64, 1)`
- 响应式布局，自适应屏幕
- 模块化 JavaScript，易于扩展

## 使用方法

直接在浏览器中打开 `weather-card.html` 即可预览。

```bash
# 方法1：双击打开
weather-card.html

# 方法2：使用命令行
start weather-card.html  # Windows
open weather-card.html   # macOS
xdg-open weather-card.html  # Linux
```

## 文件结构

```
.
├── weather-card.html    # 主文件（包含HTML、CSS、JavaScript）
└── README.md           # 项目说明
```

## 自定义配置

### 修改温度数据

在 HTML 中找到对应天气的卡片，修改温度值：

```html
<div class="temperature">32<span class="temperature-unit">°</span></div>
```

### 调整动画速度

在 CSS 中修改 `animation-duration`：

```css
.raindrop {
    animation: rainDropFall 2s ease-in infinite;  /* 修改这里 */
}
```

### 修改颜色主题

在 CSS 的 `/* 天气特定样式 */` 部分修改渐变色：

```css
.weather-card.sunny .precision-bar-segment.active {
    background: rgba(255, 200, 100, 0.4);  /* 修改这里 */
}
```

## 浏览器兼容性

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 许可证

MIT License

## 作者

Created with ❤️ using Claude Code
