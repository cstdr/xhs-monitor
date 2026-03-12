# 📕 小红书竞品监控系统

自动采集小红书竞品账号的笔记，解析有价值内容，推送到飞书。

## ✨ 功能特点

- ✅ 自动采集多个竞品账号的笔记
- ✅ 本地去重（避免重复推送）
- ✅ 智能解析（提取标题、正文、商品、直播时间）
- ✅ 飞书卡片推送
- ✅ 定时自动运行（14:06 / 18:06 / 21:06）
- ✅ 支持手动触发

## 🚀 快速开始

### 方式一：通过 ClawHub 安装（推荐 ✅）

```bash
# 安装 Skill
npx clawhub@latest install xhs-monitor

# 或使用 clawhub CLI
clawhub install xhs-monitor
```

[了解 ClawHub →](https://clawhub.com)

### 方式二：手动安装

#### 1. 克隆项目

```bash
git clone https://github.com/cstdr/xhs-monitor.git
cd xhs-monitor
```

#### 2. 安装依赖

```bash
npm install puppeteer-core
```

#### 3. 配置账号

```bash
cp config.example.js config.js
cp notify.example.js notify.js
```

编辑 `config.js`：

```javascript
const ACCOUNTS = [
  { name: '账号名1', id: '用户ID1' },
  { name: '账号名2', id: '用户ID2' },
];

const ACCOUNT_URLS = {
  '账号名1': 'https://www.xiaohongshu.com/user/profile/用户ID1',
  '账号名2': 'https://www.xiaohongshu.com/user/profile/用户ID2',
};
```

#### 4. 启动浏览器

```bash
# Mac
export CHROMIUM_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
"$CHROMIUM_PATH" \
  --remote-debugging-port=9223 \
  --user-data-dir="$HOME/xhs-monitor/data/browser" \
  "https://www.xiaohongshu.com/"
```

扫码登录后，保持浏览器打开。

#### 5. 运行

```bash
node main.js
```

## 📁 项目结构

```
xhs-monitor/
├── main.js            # 主程序入口
├── config.js         # 账号配置（需复制 config.example.js）
├── config.example.js # 配置模板
├── notify.js         # 飞书推送（需复制 notify.example.js）
├── notify.example.js # 推送模板
├── parser.js         # 内容解析
├── dedupe.js         # 去重模块
├── scraper.js        # 浏览器采集
├── scheduler.js     # 定时任务
├── daemon.js        # 守护进程
├── interactive.js   # 交互模式
├── run.sh           # 启动脚本
└── data/
    └── history.csv  # 历史记录
```

## ⏰ 定时任务（Mac）

```bash
crontab -e

# 添加：
6 14 * * * /usr/bin/node /path/to/xhs-monitor/main.js
6 18 * * * /usr/bin/node /path/to/xhs-monitor/main.js
6 21 * * * /usr/bin/node /path/to/xhs-monitor/main.js
```

## ❓ 常见问题

**Q: 浏览器需要一直开着吗？**
A: 是的，首次登录后保持浏览器打开，程序会复用会话。

**Q: 为什么抓不到内容？**
A: 检查浏览器调试端口是否为 9223。

**Q: 遇到 xxx 问题？**
A: 可以提交 issues。

## � License

MIT License
