<!--
 * @Author: DarkFox
 * @Date: 2025-01-13 23:33:40
 * @LastEditTime: 2026-12-12 18:55:00
 * @LastEditors: DarkFox
 * @Description: 更好的番茄钟 Demo V1 说明文档
 * @FilePath: \AI页面测试\README.md
 * Designed by DarkFox
 -->

# 🍅 更好的番茄钟 Demo V1

一个基于番茄工作法的游戏化计时工具：完成番茄钟赚取番茄币，购买和使用道具，解锁成就，还能和好友互动。

## 🌐 在线访问

访问地址：[https://darkfoxtechnology.github.io/Better-Pomodoro-V1/](https://darkfoxtechnology.github.io/Better-Pomodoro-V1/)

> 线上部署在组织账号 `DarkFoxTechnology`（主账号已用于博客部署）；源码主仓库位于 [godmid/Better-Pomodoro](https://github.com/godmid/Better-Pomodoro)。

## 📦 安装说明

1. 克隆仓库

   ```bash
   git clone https://github.com/DarkFoxTechnology/Better-Pomodoro-V1.git
   cd Better-Pomodoro-V1
   ```

   或从源码主仓库获取：`https://github.com/godmid/Better-Pomodoro`

2. 直接打开 `index.html` 运行本项目（纯静态页面，无需构建）

3. 使用本地服务器运行项目（推荐，更接近线上体验）

   - 使用 VS Code Live Server 插件
   - 或其他 HTTP 服务器

## 🎯 使用指南

### 基本功能
1. 点击"开始"按钮启动计时器
2. 使用模式切换按钮在工作/休息时间之间切换
3. 完成番茄钟获得番茄币奖励
4. 点击便贴获取随机鼓励语

### 道具使用
1. 在背包中查看已有道具
2. 使用番茄币在商店购买道具
3. 点击道具的"使用"按钮激活效果
4. 查看道具剩余数量和效果时间

### 成就系统
- 完成特定目标自动解锁成就
- 在成就面板查看解锁进度
- 获得成就时会显示特效和提示

## ⚙️ 配置说明

项目为纯静态页面，界面与逻辑集中在两个文件中：

- `index.html`：页面结构与元素 ID
- `script.js`：计时逻辑与道具/成就/好友/排行榜逻辑，通过 `getElementById()` / `querySelector()` 拉取页面元素

关键元素引用：

| 元素 | 选择器 | 说明 |
| --- | --- | --- |
| 计时显示 | `.time-display` | 倒计时数字 |
| 开始 / 暂停 / 重置 | `#start` / `#pause` / `#reset` | 计时控制按钮 |
| 工作 / 休息模式 | `#work-mode` / `#break-mode` | 模式切换按钮 |
| 进度环 | `.progress-ring-circle` | 环形进度条 |
| 番茄币 | `#coinAmount` | 当前番茄币数量 |
| 道具商店 | `#openShopBtn` / `#shopModal` | 商店入口与弹窗 |
| 成就横幅 | `#achievement-banner` | 解锁成就时弹出 |
| 好友系统 | `#addFriendBtn` / `#friendsList` / `#friendCode` | 好友入口、列表与输入框 |
| 排行榜 | `#leaderboard` | 好友排行榜 |
| 统计数据 | `#total-pomodoros` / `#total-focus-time` / `#current-streak` | 累计番茄数、专注时长、连胜 |

> `script.js` 已补齐 DOM 空值防护，个别元素缺失时页面会安全降级，不会整体崩溃。

时长可在 `script.js` 构造函数中调整：`workTime`（工作时长，默认 25 分钟）、`breakTime`（休息时长，默认 5 分钟）。

## 🔧 开发设置

- 环境要求：Node.js 14+（仅运行单元测试需要）
- 安装依赖：`npm install`
- 运行测试：`npm test`（Jest，共 6 个用例）
- 无构建步骤、无后端服务，数据保存在浏览器 localStorage

## 🔄 更新日志

### v1.2.0 (2026-12-12)
- 🐛 修复后台标签页计时漂移（改为截止时间锚定计时，切走标签页也不再丢时间）
- 🐛 修复时间冻结道具用后计时器永久卡死的 bug
- 🐛 修复"马拉松"成就因引用未定义变量导致进度条 NaN 的问题
- 🐛 修复"周末战士"成就永远无法解锁的问题（周末番茄钟从未被记录）
- 🐛 修复专注时长统计硬编码 25 分钟的问题
- 🐛 修复成就状态不持久化、刷新页面后重复弹横幅的问题
- 🐛 修复合成道具效果（双倍奖励/护盾/加速）刷新后丢失的问题
- ✨ 好友添加功能接入本机持久化（好友代码去重、列表持久保存）
- ✨ 排行榜并入本机用户数据，不再是纯静态假数据
- ✨ 专注护盾现在会在中断工作番茄钟时真正生效
- ✨ 补齐全部 DOM 空值防护，页面局部加载也不会崩溃
- ✅ 修复并跑通 Jest 单元测试（6 个用例全部通过）

### v1.1.0 (2024-01-14)
- ✨ 新增主题切换功能
- 🎨 优化字体大小和对比度
- 💄 改进视觉效果
- 🐛 修复已知问题

### v1.0.0 (2024-01-13)
- ✨ 实现基础计时功能
- 🎨 添加流畅动画和特效
- 🎮 引入游戏化系统
- 🏆 加入成就系统
- 🎒 实现道具系统
- 💝 添加鼓励语便贴
- 📊 加入数据统计功能

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开 Pull Request

## 📝 开源协议

本项目采用 MIT 协议 - 查看 [LICENSE](LICENSE) 文件了解详细信息

## 👤 作者

DarkFox

## 🙏 致谢

- 灵感来源：传统番茄工作法
- 设计参考：Material Design
- 动画效果：Animate.css

## 🐛 已知问题

- [ ] 移动端适配需要优化
- [ ] 社交功能需要后端支持（当前好友/排行榜为本机模拟数据）
- [ ] Safari 浏览器下毛玻璃效果兼容性问题
- [ ] 部分动画在低性能设备上可能卡顿

## 🚀 未来计划

- [ ] 添加更多成就和道具类型
- [ ] 实现数据云同步功能
- [x] 添加自定义主题功能
- [ ] 开发移动端应用
- [ ] 添加数据统计图表
- [ ] 引入任务管理系统