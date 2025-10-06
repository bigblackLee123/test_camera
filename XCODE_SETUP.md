# 🛠️ Xcode 配置指南

## 📋 当前状态

✅ iOS 项目已成功初始化  
✅ 原生文件已创建在正确位置  
✅ 相机权限已配置  
✅ Xcode 已打开  

## 🎯 下一步：将原生文件添加到 Xcode 项目

### 步骤 1: 在 Xcode 中找到 App 文件夹

1. 在 Xcode 左侧的项目导航器中
2. 展开 `App` 项目
3. 找到 `App` 文件夹（蓝色图标）

### 步骤 2: 添加原生文件

原生文件已经在这个位置：
```
ios/App/App/CameraPlugin.swift
ios/App/App/CameraPlugin.m
ios/App/App/CameraService.swift
ios/App/App/CameraHostView.swift
```

**添加方法（两种方式任选其一）：**

#### 方式 1: 拖拽添加（推荐）

1. 在 Finder 中打开 `ios/App/App/` 文件夹
2. 找到这 4 个文件：
   - `CameraPlugin.swift`
   - `CameraPlugin.m`
   - `CameraService.swift`
   - `CameraHostView.swift`

3. 将这 4 个文件一起拖拽到 Xcode 的 `App` 文件夹中

4. 在弹出的对话框中：
   - ✅ **勾选** "Copy items if needed"
   - ✅ **勾选** "Create groups"
   - ✅ 确保 "Add to targets" 选中了 "App"
   - 点击 "Finish"

#### 方式 2: 右键添加

1. 右键点击 Xcode 中的 `App` 文件夹
2. 选择 "Add Files to 'App'..."
3. 导航到 `ios/App/App/` 目录
4. 按住 Command 键，选中 4 个文件
5. 点击 "Add"

### 步骤 3: 验证文件已添加

检查这些文件：

1. **在项目导航器中**：
   - 应该能看到 4 个新文件
   - 文件名不是灰色的

2. **在 Build Phases 中**：
   - 点击项目根节点 "App"
   - 选择 "App" target
   - 点击 "Build Phases" 标签
   - 展开 "Compile Sources"
   - 确认看到：
     - `CameraPlugin.swift`
     - `CameraPlugin.m`
     - `CameraService.swift`
     - `CameraHostView.swift`

### 步骤 4: 创建 Bridging Header（如果需要）

当你添加 `.m` 文件时，Xcode 可能会问：

> "Would you like to configure an Objective-C bridging header?"

**选择 "Create Bridging Header"**

这会创建一个 `App-Bridging-Header.h` 文件，用于 Swift 和 Objective-C 的互操作。

### 步骤 5: 运行项目

1. 选择目标设备：
   - **真机测试**：选择连接的 iPhone（相机功能需要真机）
   - **模拟器测试**：选择 iPhone 模拟器（相机会报错，但可以测试其他功能）

2. 点击运行按钮 ▶️ (或按 ⌘+R)

3. 等待构建完成

4. 应用启动后：
   - 看到 Vue.js 渐变紫色界面
   - 点击"打开原生相机"按钮
   - 如果是真机，会弹出相机权限请求，点击"允许"
   - 相机界面应该正常显示

## ✅ 成功标志

如果一切正常，您会看到：

1. **Web 界面**：
   - 紫色渐变背景
   - "📷 混合相机应用" 标题
   - "打开原生相机" 按钮

2. **点击按钮后**：
   - 全屏原生相机界面
   - 实时预览画面
   - 左上角关闭按钮
   - 底部白色拍照按钮

3. **点击屏幕**：
   - 显示黄色对焦框
   - 框会缩小并消失

4. **点击拍照按钮**：
   - 相机自动关闭
   - 照片显示在主界面

## 🐛 常见问题

### 问题 1: 找不到文件

**症状**: 拖拽时找不到文件

**解决**:
```bash
# 确认文件存在
ls -la /Applications/dev/test/SimpleCameraTest/HybridCameraApp/ios/App/App/*.swift
ls -la /Applications/dev/test/SimpleCameraTest/HybridCameraApp/ios/App/App/*.m
```

### 问题 2: 构建错误

**症状**: 编译时出现错误

**解决**:
1. 清理构建：Product → Clean Build Folder (⌘+Shift+K)
2. 重新构建：Product → Build (⌘+B)

### 问题 3: 插件未注册

**症状**: 点击按钮没反应

**解决**:
1. 确认 `CameraPlugin.m` 已添加到项目
2. 确认在 "Compile Sources" 中能看到它
3. 检查控制台是否有错误信息

### 问题 4: 相机黑屏

**症状**: 相机界面是黑色的

**原因**: 模拟器不支持相机

**解决**: 使用真实 iPhone 设备测试

### 问题 5: 权限被拒绝

**症状**: 点击按钮后直接返回错误

**解决**:
1. 检查 `Info.plist` 中是否有 `NSCameraUsageDescription`
2. 在 iPhone 设置中允许应用访问相机
3. 删除应用重新安装

## 📝 文件说明

### CameraPlugin.swift
- Capacitor 插件主文件
- 接收 JavaScript 调用
- 呈现相机界面
- 返回照片数据

### CameraPlugin.m
- Objective-C 桥接文件
- 注册插件方法
- 必须添加到项目才能被 Capacitor 识别

### CameraService.swift
- 相机服务核心逻辑
- 封装 AVFoundation
- 管理相机会话
- 处理拍照和对焦

### CameraHostView.swift
- SwiftUI 相机界面
- 相机预览视图
- 拍照按钮
- 对焦指示器

## 🎉 完成后

一切配置完成后，您就拥有了一个完整的混合应用：

- ✅ Vue.js 提供灵活的 Web 界面
- ✅ SwiftUI 提供原生性能的相机
- ✅ Capacitor 提供无缝的通信桥梁

现在可以：
- 📸 在真机上测试完整的相机功能
- 🎨 修改 `src/App.vue` 自定义 Web 界面
- 🔧 修改 `CameraHostView.swift` 自定义相机界面
- 🚀 添加更多原生功能

---

**祝您开发愉快！** 🎊

如有问题，请查看 `README.md` 或 `QUICKSTART.md` 获取更多帮助。

