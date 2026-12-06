# voice-chat

Capacitor Android appId: `com.skat.voicechat` appName: 语音聊天 webDir: `dist` npm install npm run sync:android npm run apk:debug 穿戴输入：按用途未要求则不加（本脚手架仅移动端）。

## 用途与 Target 判定

语音聊天原型

- 移动端：需要
- 智能硬件：可选（可搁置）

## 目标平台

| 平台 | 方式 | 产出 |
|------|------|------|
| 🤖 Android | Capacitor → Gradle | APK |
| 🍎 iOS | Capacitor（若已加 ios/） | IPA |
| 智能硬件 | 可选（非当前里程碑硬门槛） | 戒指/手杖/手表 |

## 技术栈信号

- 检测到：android, capacitor, node

## 命令

```bash
npm install
npm run build
npm run dev
npm run sync:android
npm run apk:debug
```

## 同步说明

原生工程变更后按各栈惯例同步（`cap sync` / `flutter build` / Gradle）。
