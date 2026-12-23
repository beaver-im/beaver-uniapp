# 🦫 Beaver IM - Instant Messaging (H5 / Mini Program)

> This repository targets **H5 and WeChat Mini Program**, built with Vue3 + UniApp.
> For the native mobile app see [beaver-flutter](https://github.com/beaver-im/beaver-flutter); for desktop see [beaver-desktop](https://github.com/beaver-im/beaver-desktop).

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Vue](https://img.shields.io/badge/vue-3.x-brightgreen.svg)](https://vuejs.org/)
[![UniApp](https://img.shields.io/badge/UniApp-3.x-orange.svg)](https://uniapp.dcloud.io/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue.svg)](https://www.typescriptlang.org/)
[![QQ群](https://img.shields.io/badge/QQ群-1013328597-blue.svg)](https://qm.qq.com/q/82rbf7QBzO)

> 🚀 **Modern Instant Messaging Application** - Built with Vue3 + UniApp for H5 and WeChat Mini Program, providing a complete social chat experience

[English](README_EN.md) | [中文](README.md)

---

## ✨ Core Features

- 🔐 **Secure Authentication** - User registration, login, password recovery
- 💬 **Instant Messaging** - Private chat, group chat with text, images, emojis
- 👥 **Social Features** - Friend management, QR code adding, moments
- 🖼️ **Multimedia Support** - Image sending, avatar upload (Qiniu Cloud)
- 📱 **Multi-platform Sync** - Real-time data sync with desktop and native mobile app
- 🔄 **Real-time Communication** - WebSocket long connection ensures message real-time
- 🎨 **Modern UI** - Clean and beautiful user interface

## 🛠️ Tech Stack

- **Vue 3** - Progressive JavaScript framework
- **UniApp** - Cross-platform app development framework
- **TypeScript** - Type safety
- **Pinia** - State management
- **WebSocket** - Real-time communication

## 📱 Feature Showcase

### 🔐 User Authentication
<div align="center">
  <img src="./static/mobile/login.jpg" width="200" alt="Login Interface"/>
  <img src="./static/mobile/register.jpg" width="200" alt="Register Interface"/>
  <img src="./static/mobile/find-password.jpg" width="200" alt="Password Recovery"/>
</div>

### 💬 Chat Features
<div align="center">
  <img src="./static/mobile/message.jpg" width="200" alt="Message Main Interface"/>
  <img src="./static/mobile/private-chat.jpg" width="200" alt="Private Chat"/>
  <img src="./static/mobile/group-chat.jpg" width="200" alt="Group Chat"/>
  <img src="./static/mobile/send-text.jpg" width="200" alt="Send Text"/>
  <img src="./static/mobile/send-emoji.jpg" width="200" alt="Send Emoji"/>
  <img src="./static/mobile/chat-details.jpg" width="200" alt="Chat Details"/>
</div>

### 👥 Social Features
<div align="center">
  <img src="./static/mobile/friend.jpg" width="200" alt="Friend List"/>
  <img src="./static/mobile/new-friends.jpg" width="200" alt="New Friends"/>
  <img src="./static/mobile/friend-info.jpg" width="200" alt="Friend Info"/>
  <img src="./static/mobile/edit-remark.jpg" width="200" alt="Edit Remark"/>
</div>

### 🏠 Moments & Groups
<div align="center">
  <img src="./static/mobile/moments.jpg" width="200" alt="Moments"/>
  <img src="./static/mobile/send-moments.jpg" width="200" alt="Post Moments"/>
  <img src="./static/mobile/group-list.jpg" width="200" alt="Group List"/>
  <img src="./static/mobile/create-group.jpg" width="200" alt="Create Group"/>
  <img src="./static/mobile/group-details.jpg" width="200" alt="Group Details"/>
  <img src="./static/mobile/add-members.jpg" width="200" alt="Add Members"/>
</div>

### 👤 Personal Center
<div align="center">
  <img src="./static/mobile/mine.jpg" width="200" alt="My Main Interface"/>
  <img src="./static/mobile/profile-edit.jpg" width="200" alt="Edit Profile"/>
  <img src="./static/mobile/qcode.jpg" width="200" alt="QR Code Feature"/>
</div>

### ⚙️ System Features
<div align="center">
  <img src="./static/mobile/settings.jpg" width="200" alt="Settings"/>
  <img src="./static/mobile/update.jpg" width="200" alt="Update"/>
  <img src="./static/mobile/feedback.jpg" width="200" alt="Feedback"/>
  <img src="./static/mobile/about.jpg" width="200" alt="About"/>
  <img src="./static/mobile/statement.jpg" width="200" alt="Statement"/>
</div>

## 🚀 Quick Start

### Requirements
- Node.js >= 20.0.0

### Installation Steps
```bash
# Clone project
git clone https://github.com/beaver-im/beaver-uniapp.git
cd beaver-uniapp

# Install dependencies
npm install

# Write environment config (dev | test | prod)
node upload.js test

# Run / build H5
npm run dev:h5
npm run build:h5

# Run / build WeChat Mini Program
npm run dev:mp-weixin
npm run build:mp-weixin
```

> Before building/uploading the WeChat Mini Program, set your own `mp-weixin.appid` in `src/manifest.json`.

## 🔗 Related Projects

All repositories are under the GitHub `beaver-im` organization:

| Project | Repository | Description |
|---------|------------|-------------|
| **beaver-uniapp** | [GitHub](https://github.com/beaver-im/beaver-uniapp) | H5 + WeChat Mini Program (this repository) |
| **beaver-flutter** | [GitHub](https://github.com/beaver-im/beaver-flutter) | Native mobile app (Android / iOS / Web) |
| **beaver-desktop** | [GitHub](https://github.com/beaver-im/beaver-desktop) | Desktop app (Electron, Windows / macOS / Linux) |
| **beaver-server** | [GitHub](https://github.com/beaver-im/beaver-server) | Backend service |

## 📚 Documentation & Help

- 📖 **Detailed Documentation**: [Beaver IM Docs](https://beaver-im.github.io/beaver-docs/)
- 🎥 **Video Tutorial**: [Bilibili Tutorial](https://www.bilibili.com/video/BV1HrrKYeEB4/)
- 📱 **Mobile Experience Package**: [Beaver IM Android Package](https://github.com/beaver-im/beaver-docs/releases/download/lastest/latest.apk) (native app: `beaver-flutter`)
- 💬 **QQ Group**: [1013328597](https://qm.qq.com/q/82rbf7QBzO)

## 🤝 Contributing

We welcome all forms of contributions!

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## ⭐ Support Project

If this project helps you, please give us a ⭐ Star!

## ☕ Buy Me a Coffee

If this project helps you, welcome to buy me a coffee ☕

<div align="center">
  <img src="./static/sponsor/wechat.jpg" width="200" alt="WeChat Sponsor Code"/>
  <img src="./static/sponsor/zhifubao.jpg" width="200" alt="Alipay Sponsor Code"/>
</div>

## 📄 License

This project is licensed under the [Apache-2.0](LICENSE) License.

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=beaver-im/beaver-uniapp&type=Date)](https://star-history.com/#beaver-im/beaver-uniapp&Date)

---

<div align="center">
  <strong>Made with ❤️ by Beaver IM Team</strong><br>
  <em>Enterprise Instant Messaging Platform</em>
</div> 