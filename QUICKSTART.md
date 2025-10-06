# 🚀 快速开始指南

## 📋 前置要求

在开始之前，请确保您的开发环境满足以下要求：

- ✅ **macOS** (必需，用于 iOS 开发)
- ✅ **Xcode 14+** (从 App Store 安装)
- ✅ **Node.js 18+** (建议使用 LTS 版本)
- ✅ **iOS 15+** 设备或模拟器

## ⚡ 30 秒快速启动

### 步骤 1: 安装依赖

```bash
cd HybridCameraApp
npm install
```

### 步骤 2: 初始化 iOS 项目

```bash
npx cap add ios
```

### 步骤 3: 构建并同步

```bash
npm run build
npx cap sync
```

### 步骤 4: 打开 Xcode

```bash
npx cap open ios
```

### 步骤 5: 添加原生文件

在 Xcode 中：

1. 找到项目导航器中的 `App` 文件夹
2. 在 Finder 中打开 `ios/App/` 目录
3. 将以下 4 个文件拖拽到 Xcode 的 `App` 文件夹中：
   - ✅ `CameraPlugin.swift`
   - ✅ `CameraPlugin.m`
   - ✅ `CameraService.swift`
   - ✅ `CameraHostView.swift`

4. 在弹出的对话框中：
   - ✅ 勾选 "Copy items if needed"
   - ✅ 确保 "Add to targets" 选中了 "App"
   - 点击 "Finish"

### 步骤 6: 运行应用

在 Xcode 中：
1. 选择目标设备（iPhone 模拟器或真机）
2. 点击运行按钮 ▶️
3. 等待应用启动

## 🎉 成功！

现在您应该看到：
- 📱 一个漂亮的 Vue.js 界面
- 🔵 一个"打开原生相机"按钮
- 点击按钮后，会弹出原生 SwiftUI 相机界面

## 📸 测试相机功能

1. 点击"打开原生相机"按钮
2. 在弹出的相机界面中：
   - 点击屏幕进行对焦（会显示黄色对焦框）
   - 点击底部白色圆形按钮拍照
3. 照片会自动显示在主界面上
4. 点击"清除照片"可以重新拍摄

## 🔄 开发工作流

### 修改 Web 界面后

```bash
npm run build      # 构建 Vue.js 应用
npx cap sync       # 同步到 iOS
```

然后在 Xcode 中重新运行应用

### 修改原生代码后

直接在 Xcode 中修改 Swift 文件，然后重新运行（⌘+R）

## 🛠️ 常用命令

```bash
# 开发模式（Web 预览）
npm run dev

# 构建生产版本
npm run build

# 同步到 iOS
npx cap sync

# 一键构建并打开 Xcode
npm run ios

# 清理并重新构建
rm -rf dist node_modules
npm install
npm run build
npx cap sync
```

## 🐛 遇到问题？

### 问题 1: 无法找到 CameraPlugin

**症状**: 应用启动后点击按钮没反应，控制台显示 "Plugin CameraPlugin not found"

**解决方案**:
1. 确认 4 个原生文件都已添加到 Xcode 项目
2. 检查文件是否在 "Compile Sources" 中（Build Phases → Compile Sources）
3. 清理并重新构建项目（⌘+Shift+K 然后 ⌘+B）

### 问题 2: 相机权限被拒绝

**症状**: 点击相机按钮后直接返回错误

**解决方案**:
1. 检查 `Info.plist` 中是否有 `NSCameraUsageDescription`
2. 在设备设置中允许应用访问相机
3. 删除应用重新安装

### 问题 3: 模拟器无相机

**症状**: 在模拟器上相机黑屏或报错

**解决方案**:
- iOS 模拟器不支持真实相机
- 请使用真实 iOS 设备进行测试
- 或者在代码中添加模拟器检测，显示占位图

## 📝 下一步

- 📖 阅读完整的 [README.md](./README.md) 了解架构细节
- 🎨 自定义 Vue.js 界面样式
- 🔧 添加更多原生功能（如闪光灯、前置摄像头切换）
- 📱 部署到 App Store

## 💡 提示

1. **开发效率**: 大部分 UI 修改可以在 `src/App.vue` 中完成，无需重新编译原生代码
2. **调试**: 使用 Safari 的 Web Inspector 调试 WebView 内容
3. **真机测试**: 相机功能必须在真实设备上测试
4. **权限**: 首次运行会请求相机权限，请允许

---

🎉 **祝您开发愉快！** 如有问题，请查看 README.md 或提交 Issue。




