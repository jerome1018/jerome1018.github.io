# 小可爱的健身打卡 🐶

一个可爱的健身打卡网页小程序，专为女朋友设计。追踪游泳和健身目标，计算奖励等级，线条小狗主题。

## 功能

- 🏊 游泳打卡 / 🏋️ 健身打卡（分开统计）
- 🐶 线条小狗 GIF：默认显示 normal，打卡后随机切换可爱表情包
- 📅 周状态：7天一览，标记全勤/缺勤
- 📊 月统计：奖励、罚金、赦免额度追踪
- 📆 日历视图：翻月查看历史打卡记录
- ⏳ 截止倒计时 + 终止罚金 ¥500 警示
- 🎉 月度全勤庆祝：confetti 特效 + 弹窗
- 💾 数据本地存储（localStorage）

## 规则

- 每周3次打卡 = 全勤 Level 1 → 奖励 ¥20 + 盲盒小礼品
- 每周超过3次，每多1次升1级 → 多赚 ¥20
- 每月3次赦免（缺勤不扣钱）
- 超过3次赦免后，每缺勤1次罚 ¥20（给我 😏）
- 9月1日前申请终止计划 → 罚金 ¥500
- 追踪起始日：2026年6月8日

## 技术

- 纯静态页面：HTML + CSS + JS，零依赖
- 数据存储在浏览器 localStorage
- 线条小狗 GIF 表情包（本地图片）
- 移动端优先（max-width 480px）

## 部署到 GitHub Pages

1. 在 GitHub 创建仓库 `jerome1018.github.io`（如果还没有）

2. 将本目录推送到仓库：
```bash
cd fitness-checkin
git init
git add index.html README.md
git commit -m "初始化健身打卡小程序"
git remote add origin https://github.com/jerome1018/jerome1018.github.io.git
git push -u origin main
```

3. 在 GitHub 仓库 Settings → Pages 中，确保 Source 设为 `main` 分支

4. 访问 `https://jerome1018.github.io` 即可使用

> 如果是部署到其他仓库（如 `fitness-checkin`），GitHub Pages URL 将是 `https://jerome1018.github.io/fitness-checkin/`

## 本地测试

```bash
cd fitness-checkin
python3 -m http.server 8080
# 打开浏览器访问 http://localhost:8080
```

## 清除数据

在浏览器开发者工具 Console 中执行：
```javascript
localStorage.removeItem('fitness_checkin_data');
location.reload();
```

---

💕 made with love for 小可爱
