# 🏗️ 架构设计文档

## 📌 设计理念

本项目采用**混合应用架构**，将 Web 技术的开发效率与原生技术的性能优势完美结合：

- **Web 层 (Vue.js)**: 负责非性能敏感的 UI 展示和业务逻辑
- **原生层 (SwiftUI)**: 负责性能关键的相机功能
- **桥接层 (Capacitor)**: 实现两层之间的无缝通信

## 🔄 数据流向

### 1. 用户打开相机的完整流程

```
[用户点击按钮]
    ↓
[Vue.js: 调用 CameraPlugin.start()]
    ↓
[Capacitor Bridge: 将 JS 调用转换为 Swift 调用]
    ↓
[CameraPlugin.swift: 接收调用]
    ↓
[创建 CameraService 实例]
    ↓
[创建 SwiftUI CameraHostView]
    ↓
[UIHostingController 包装 SwiftUI 视图]
    ↓
[Present 模态窗口显示相机界面]
    ↓
[CameraService 启动 AVFoundation 会话]
    ↓
[显示实时相机预览]
    ↓
[用户点击拍照按钮]
    ↓
[CameraService 捕获照片]
    ↓
[UIImage 转换为 JPEG Data]
    ↓
[Data 转换为 Base64 字符串]
    ↓
[CameraPlugin: call.resolve() 返回数据]
    ↓
[Capacitor Bridge: 将数据返回给 JS]
    ↓
[Vue.js: 接收 Base64 数据]
    ↓
[显示照片在 <img> 标签中]
    ↓
[用户看到拍摄的照片]
```

## 📦 模块职责

### Web 层 (`src/App.vue`)

**职责**:
- 提供用户界面
- 处理用户交互
- 显示拍摄结果

**技术栈**:
- Vue.js 3 (Composition API)
- Vite (构建工具)

**关键代码**:
```javascript
import { registerPlugin } from '@capacitor/core'

const CameraPlugin = registerPlugin('CameraPlugin')

const openCamera = async () => {
    const result = await CameraPlugin.start()
    photoData.value = `data:image/jpeg;base64,${result.image}`
}
```

**依赖关系**:
- 依赖 `@capacitor/core` 提供的 Plugin 注册机制
- 不直接依赖任何原生代码

---

### 桥接层 (Capacitor)

**职责**:
- JavaScript ↔ Native 双向通信
- 消息序列化/反序列化
- Promise 管理

**工作原理**:
1. JS 调用插件方法 → 序列化为消息 → 传递给原生层
2. 原生层执行完毕 → 返回数据 → 反序列化为 JS 对象
3. 通过 Promise 机制处理异步调用

**配置文件**: `capacitor.config.json`
```json
{
  "appId": "com.hybridcamera.app",
  "appName": "HybridCameraApp",
  "webDir": "dist"
}
```

---

### 原生插件层 (`CameraPlugin.swift`)

**职责**:
- 接收 JS 调用
- 协调原生组件
- 返回数据给 JS

**关键代码**:
```swift
@objc(CameraPlugin)
public class CameraPlugin: CAPPlugin {
    
    @objc func start(_ call: CAPPluginCall) {
        DispatchQueue.main.async {
            let cameraService = CameraService()
            let cameraView = CameraHostView(cameraService: cameraService) { image in
                if let imageData = image?.jpegData(compressionQuality: 0.8) {
                    let base64 = imageData.base64EncodedString()
                    call.resolve(["image": base64])
                }
                viewController.dismiss(animated: true)
            }
            
            let hostingController = UIHostingController(rootView: cameraView)
            viewController.present(hostingController, animated: true)
        }
    }
}
```

**设计模式**:
- **Facade 模式**: 为复杂的相机系统提供简单接口
- **Callback 模式**: 通过闭包处理异步事件

---

### 相机服务层 (`CameraService.swift`)

**职责**:
- 封装 AVFoundation 复杂性
- 管理相机会话生命周期
- 提供对焦、拍照等功能

**核心功能**:

1. **会话管理**
```swift
private let captureSession = AVCaptureSession()

func startSession() {
    DispatchQueue.global(qos: .userInitiated).async {
        if !self.captureSession.isRunning {
            self.captureSession.startRunning()
        }
    }
}
```

2. **对焦控制**
```swift
func focus(at point: CGPoint) {
    guard let device = videoDevice else { return }
    try device.lockForConfiguration()
    device.focusPointOfInterest = point
    device.focusMode = .autoFocus
    device.unlockForConfiguration()
}
```

3. **拍照**
```swift
func takePicture() {
    let settings = AVCapturePhotoSettings()
    photoCaptureDelegate = PhotoCaptureDelegate { [weak self] image in
        self?.photo = image
    }
    photoOutput.capturePhoto(with: settings, delegate: delegate)
}
```

**设计模式**:
- **Observer 模式**: 使用 `@Published` 发布状态变化
- **Delegate 模式**: 处理照片捕获回调

---

### UI 层 (`CameraHostView.swift`)

**职责**:
- 提供原生相机用户界面
- 响应用户交互
- 显示相机预览

**SwiftUI 结构**:
```swift
struct CameraHostView: View {
    @ObservedObject var cameraService: CameraService
    var onPhotoTaken: (UIImage?) -> Void
    var onCancel: () -> Void
    
    var body: some View {
        ZStack {
            CameraPreviewView(cameraService: cameraService)
            
            VStack {
                // 取消按钮
                Button(action: onCancel) { /* ... */ }
                
                Spacer()
                
                // 拍照按钮
                Button(action: { cameraService.takePicture() }) { /* ... */ }
            }
        }
    }
}
```

**UIKit 集成**:
```swift
struct CameraPreviewView: UIViewControllerRepresentable {
    func makeUIViewController(context: Context) -> CameraPreviewViewController {
        let previewLayer = cameraService.getPreviewLayer()
        return CameraPreviewViewController(previewLayer: previewLayer)
    }
}
```

## 🔐 安全性考虑

### 1. 权限管理

**Info.plist 配置**:
```xml
<key>NSCameraUsageDescription</key>
<string>需要访问相机以拍摄照片</string>
```

**运行时检查**:
- AVFoundation 会自动处理权限请求
- 用户拒绝权限时，相机会话无法启动

### 2. 数据传输

**Base64 编码**:
- 图片数据通过 Base64 编码传输
- 确保二进制数据能安全通过 JS Bridge

**内存管理**:
- 使用 `[weak self]` 避免循环引用
- 及时释放大图片数据

### 3. 线程安全

**主线程操作**:
```swift
DispatchQueue.main.async {
    // UI 操作
}
```

**后台线程处理**:
```swift
DispatchQueue.global(qos: .userInitiated).async {
    // 相机会话启动
}
```

## 🎯 扩展性设计

### 添加新功能的步骤

**1. 在原生层添加方法**

```swift
// CameraService.swift
func toggleFlash() {
    // 实现闪光灯切换
}
```

**2. 在插件中暴露**

```swift
// CameraPlugin.swift
@objc func toggleFlash(_ call: CAPPluginCall) {
    // 调用 CameraService
    call.resolve()
}
```

**3. 在桥接文件注册**

```objc
// CameraPlugin.m
CAP_PLUGIN_METHOD(toggleFlash, CAPPluginReturnPromise);
```

**4. 在 Web 层调用**

```javascript
// App.vue
await CameraPlugin.toggleFlash()
```

## 📊 性能优化

### 1. 相机预览性能

- **硬件加速**: AVFoundation 使用 GPU 加速
- **异步启动**: 会话在后台线程启动
- **预览层**: 直接渲染到 CALayer，零拷贝

### 2. 图片传输优化

```swift
// 使用 JPEG 压缩减少数据量
let imageData = image.jpegData(compressionQuality: 0.8)
```

**权衡**:
- 质量 0.8 在文件大小和质量间取得平衡
- Base64 增加约 33% 数据量，但确保兼容性

### 3. 内存管理

```swift
// 使用 weak 引用避免循环引用
photoCaptureDelegate = PhotoCaptureDelegate { [weak self] image in
    self?.photo = image
}
```

## 🧪 测试策略

### 1. 单元测试

**Web 层**:
- 测试插件调用逻辑
- 测试数据转换（Base64）

**原生层**:
- 测试 CameraService 各个方法
- 测试权限处理

### 2. 集成测试

- 测试 JS → Native 通信
- 测试 Native → JS 数据返回
- 测试错误处理流程

### 3. UI 测试

- 测试相机界面显示
- 测试用户交互（点击、拍照）
- 测试不同设备适配

## 📱 设备兼容性

### 支持的 iOS 版本

- **最低版本**: iOS 15.0
- **推荐版本**: iOS 16.0+
- **测试覆盖**: iOS 15-17

### 设备特性

**刘海屏适配**:
```swift
.edgesIgnoringSafeArea(.all)  // 全屏显示
.padding(.top, env(safe-area-inset-top))  // 安全区域
```

**不同屏幕尺寸**:
- 自适应布局（SwiftUI 自动处理）
- 相机预览按比例缩放

## 🔄 未来改进方向

1. **功能扩展**
   - [ ] 视频录制
   - [ ] 多张连拍
   - [ ] 滤镜效果
   - [ ] 前置摄像头切换

2. **性能优化**
   - [ ] WebP 格式支持（更小文件）
   - [ ] 渐进式加载大图
   - [ ] 图片缓存策略

3. **用户体验**
   - [ ] 拍照动画效果
   - [ ] 网格辅助线
   - [ ] 缩放手势支持

4. **跨平台**
   - [ ] Android 支持
   - [ ] Web Camera API 降级方案

---

**版本**: 1.0.0  
**更新日期**: 2025-10-03  
**维护者**: Hybrid App Architecture Team




