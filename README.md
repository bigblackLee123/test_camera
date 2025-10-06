# 📷 混合相机应用 (Hybrid Camera App)

一个结合 **Vue.js** 和 **SwiftUI** 的混合移动应用，展示如何在 Web 界面中无缝调用原生相机功能。

## 🎯 项目目标

实现一个在 iOS 设备上运行的混合应用：
- **主界面**：使用 Vue.js 开发，运行在 WKWebView 中
- **相机功能**：使用原生 SwiftUI 实现，提供最佳性能和用户体验
- **桥接层**：通过 Capacitor 实现 JavaScript 和 Swift 之间的通信

## 🏗️ 架构设计

```
┌────────────────────────────────┐
│     Vue.js Web App             │ (运行在 WKWebView 中)
│                                │
│  • 界面展示                     │
│  • 用户交互                     │
│  • 照片显示                     │
└────────────────────────────────┘
              ↕️
        (JavaScript 调用)
              ↕️
┌────────────────────────────────┐
│    Capacitor Bridge            │ (桥接层)
└────────────────────────────────┘
              ↕️
         (Swift 调用)
              ↕️
┌────────────────────────────────┐
│   Native iOS App               │
│                                │
│  ┌──────────────────────────┐  │
│  │  CameraPlugin.swift      │  │ 接收调用、返回数据
│  └──────────────────────────┘  │
│                                │
│  ┌──────────────────────────┐  │
│  │  CameraService.swift     │  │ AVFoundation 封装
│  └──────────────────────────┘  │
│                                │
│  ┌──────────────────────────┐  │
│  │  SwiftUI Views           │  │ 原生相机界面
│  └──────────────────────────┘  │
└────────────────────────────────┘
```

## 📁 项目结构

```
HybridCameraApp/
├── src/                          # Vue.js 源代码
│   ├── main.js                   # 应用入口
│   └── App.vue                   # 主界面组件
│
├── ios/App/                      # iOS 原生代码
│   ├── CameraPlugin.swift        # Capacitor 插件（桥接层）
│   ├── CameraPlugin.m            # Objective-C 桥接文件
│   ├── CameraService.swift       # 相机服务（AVFoundation 封装）
│   ├── CameraHostView.swift      # SwiftUI 相机界面
│   └── Info.plist                # iOS 配置文件
│
├── package.json                  # 项目依赖
├── vite.config.js               # Vite 配置
├── capacitor.config.json        # Capacitor 配置
└── index.html                   # HTML 入口
```

## 🔑 核心组件

### 1. Vue.js App (`src/App.vue`)
- **职责**：提供用户界面（按钮、图片显示区域）
- **功能**：
  - 通过 `registerPlugin('CameraPlugin')` 获取原生插件引用
  - 调用 `CameraPlugin.start()` 打开相机
  - 接收并显示拍摄的照片（Base64 格式）

### 2. Capacitor Bridge
- **职责**：在 JavaScript 和 Swift 之间传递消息和数据
- **特点**：由 Capacitor 框架提供，无需手动实现

### 3. CameraPlugin (`CameraPlugin.swift`)
- **职责**：信使/调度中心，轻量级桥接层
- **工作流程**：
  1. 接收来自 Vue 的 `start()` 调用
  2. 在主线程上呈现 SwiftUI 相机界面
  3. 监听照片拍摄完成
  4. 将照片转换为 Base64 并返回给 JavaScript

### 4. CameraService (`CameraService.swift`)
- **职责**：封装所有 AVFoundation 核心逻辑
- **功能**：
  - 启动/停止相机会话
  - 对焦控制
  - 拍照功能
  - 提供预览图层

### 5. SwiftUI Views (`CameraHostView.swift`)
- **职责**：提供原生相机用户界面
- **功能**：
  - 相机预览
  - 拍照按钮
  - 对焦指示器
  - 取消按钮

## 🚀 快速开始

### 环境要求

- **Node.js**: 18+ 
- **Xcode**: 14+
- **iOS Simulator/Device**: iOS 15+
- **macOS**: 需要 macOS 系统来运行 iOS 开发工具

### 安装步骤

1. **安装依赖**
   ```bash
   cd HybridCameraApp
   npm install
   ```

2. **初始化 Capacitor iOS 项目**
   ```bash
   npx cap add ios
   ```

3. **构建 Web 应用**
   ```bash
   npm run build
   ```

4. **同步到 iOS**
   ```bash
   npx cap sync
   ```

5. **添加原生文件到 Xcode 项目**
   
   a. 打开 Xcode 项目：
   ```bash
   npx cap open ios
   ```
   
   b. 在 Xcode 中，将以下文件拖拽到 `App` 目录下：
   - `CameraPlugin.swift`
   - `CameraPlugin.m`
   - `CameraService.swift`
   - `CameraHostView.swift`
   
   c. 确保选中 "Copy items if needed" 和 "Add to targets: App"

6. **配置权限**
   
   确保 `Info.plist` 中包含相机权限说明：
   ```xml
   <key>NSCameraUsageDescription</key>
   <string>需要访问相机以拍摄照片</string>
   ```

7. **运行应用**
   
   在 Xcode 中选择目标设备或模拟器，然后点击运行按钮 ▶️

## 💡 使用方法

1. **开发模式**
   ```bash
   npm run dev      # 启动 Vite 开发服务器
   ```

2. **构建生产版本**
   ```bash
   npm run build    # 构建 Web 应用
   npx cap sync     # 同步到 iOS
   ```

3. **在 iOS 上运行**
   ```bash
   npm run ios      # 一键构建并打开 Xcode
   ```

## 🔧 关键技术点

### JavaScript 调用原生代码

```javascript
import { registerPlugin } from '@capacitor/core'

const CameraPlugin = registerPlugin('CameraPlugin')

// 调用原生相机
const result = await CameraPlugin.start()
const base64Image = result.image
```

### Swift 返回数据给 JavaScript

```swift
@objc func start(_ call: CAPPluginCall) {
    // ... 拍摄照片 ...
    
    let base64String = imageData.base64EncodedString()
    call.resolve([
        "image": base64String
    ])
}
```

### SwiftUI 集成 AVFoundation

```swift
// 在 SwiftUI 中使用 UIViewControllerRepresentable
struct CameraPreviewView: UIViewControllerRepresentable {
    func makeUIViewController(context: Context) -> CameraPreviewViewController {
        // 返回自定义 UIViewController
    }
}
```

## ✨ 核心优势

1. **极致性能** ⚡
   - 相机功能使用原生代码，无性能损失
   - 实时预览流畅，响应迅速

2. **开发效率** 🚀
   - 非核心界面使用 Vue.js 快速开发
   - 丰富的 Web 生态系统和组件库

3. **完美适配** 📱
   - 原生相机自动适配所有 iOS 设备
   - 完美支持刘海屏、安全区域

4. **清晰架构** 🏗️
   - 职责分离，易于维护
   - Web 层和原生层解耦

## 🛠️ 自定义开发

### 添加新的原生功能

1. 在 `CameraPlugin.swift` 中添加新方法：
   ```swift
   @objc func yourMethod(_ call: CAPPluginCall) {
       // 实现逻辑
       call.resolve(["result": "data"])
   }
   ```

2. 在 `CameraPlugin.m` 中注册方法：
   ```objc
   CAP_PLUGIN_METHOD(yourMethod, CAPPluginReturnPromise);
   ```

3. 在 Vue.js 中调用：
   ```javascript
   const result = await CameraPlugin.yourMethod()
   ```

### 修改相机界面

编辑 `CameraHostView.swift` 文件，自定义 SwiftUI 界面：
```swift
VStack {
    // 添加你的自定义 UI
    Text("我的相机")
    // ...
}
```

## 📝 注意事项

1. **权限管理**：确保在 `Info.plist` 中正确配置相机权限
2. **真机测试**：某些功能（如相机）需要在真实设备上测试
3. **文件同步**：每次修改 Web 代码后需要运行 `npx cap sync`
4. **Xcode 配置**：原生文件需要手动添加到 Xcode 项目中

## 🐛 常见问题

### 问题：相机无法启动
**解决方案**：
1. 检查 `Info.plist` 中是否配置了相机权限
2. 确认是否在真实设备上运行（模拟器可能不支持相机）

### 问题：插件未注册
**解决方案**：
1. 确认 `CameraPlugin.m` 文件已添加到 Xcode 项目
2. 检查插件名称是否匹配：`CameraPlugin`

### 问题：照片无法显示
**解决方案**：
1. 检查 Base64 数据格式：`data:image/jpeg;base64,${base64}`
2. 查看浏览器控制台是否有错误信息

## 📚 相关资源

- [Capacitor 官方文档](https://capacitorjs.com/)
- [Vue.js 官方文档](https://vuejs.org/)
- [SwiftUI 官方文档](https://developer.apple.com/xcode/swiftui/)
- [AVFoundation 官方文档](https://developer.apple.com/av-foundation/)

## 📄 许可证

MIT License

---

**开发者**: 混合应用架构示例项目  
**版本**: 1.0.0  
**最后更新**: 2025-10-03




