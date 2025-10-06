<template>
  <div class="app-container">
    <header class="app-header">
      <h1>📷 混合相机应用</h1>
      <p>Vue.js + SwiftUI 原生相机</p>
    </header>

    <main class="app-main">
      <!-- 照片显示区域 -->
      <div class="photo-display" v-if="photoData">
        <img :src="photoData" alt="拍摄的照片" />
        <button @click="clearPhoto" class="btn-clear">清除照片</button>
      </div>

      <!-- 占位符 -->
      <div class="photo-placeholder" v-else>
        <div class="placeholder-icon">📸</div>
        <p>点击下方按钮打开相机</p>
      </div>

      <!-- 相机按钮 -->
      <button @click="openCamera" class="btn-camera" :disabled="loading">
        {{ loading ? '正在打开相机...' : '打开原生相机' }}
      </button>

      <!-- 状态信息 -->
      <div class="status-info" v-if="statusMessage">
        <p :class="{ 'error': isError }">{{ statusMessage }}</p>
      </div>
    </main>

    <footer class="app-footer">
      <p>架构: Vue.js (Web) ↔ Capacitor ↔ SwiftUI (Native)</p>
    </footer>
  </div>
</template>

<script>
import { ref } from 'vue'
import { registerPlugin } from '@capacitor/core'

// 注册原生相机插件
const CameraPlugin = registerPlugin('CameraPlugin')

export default {
  name: 'App',
  setup() {
    const photoData = ref(null)
    const loading = ref(false)
    const statusMessage = ref('')
    const isError = ref(false)

    // 打开原生相机
    const openCamera = async () => {
      try {
        loading.value = true
        statusMessage.value = '正在启动原生相机...'
        isError.value = false

        // 调用原生插件
        const result = await CameraPlugin.start()
        
        if (result.image) {
          photoData.value = `data:image/jpeg;base64,${result.image}`
          statusMessage.value = '照片拍摄成功！'
          isError.value = false
        } else {
          statusMessage.value = '未获取到照片'
          isError.value = true
        }
      } catch (error) {
        console.error('相机错误:', error)
        statusMessage.value = `错误: ${error.message || '无法打开相机'}`
        isError.value = true
      } finally {
        loading.value = false
      }
    }

    // 清除照片
    const clearPhoto = () => {
      photoData.value = null
      statusMessage.value = ''
    }

    return {
      photoData,
      loading,
      statusMessage,
      isError,
      openCamera,
      clearPhoto
    }
  }
}
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.app-header {
  padding: env(safe-area-inset-top, 20px) 20px 20px;
  text-align: center;
  background: rgba(0, 0, 0, 0.2);
}

.app-header h1 {
  font-size: 28px;
  margin-bottom: 8px;
}

.app-header p {
  font-size: 14px;
  opacity: 0.9;
}

.app-main {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 20px;
  gap: 20px;
}

.photo-display {
  width: 100%;
  max-width: 500px;
  background: white;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

.photo-display img {
  width: 100%;
  height: auto;
  display: block;
}

.btn-clear {
  width: 100%;
  padding: 16px;
  background: #f44336;
  color: white;
  border: none;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s;
}

.btn-clear:hover {
  background: #d32f2f;
}

.photo-placeholder {
  text-align: center;
  padding: 60px 20px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 16px;
  border: 2px dashed rgba(255, 255, 255, 0.3);
}

.placeholder-icon {
  font-size: 80px;
  margin-bottom: 20px;
}

.photo-placeholder p {
  font-size: 16px;
  opacity: 0.9;
}

.btn-camera {
  padding: 16px 48px;
  background: linear-gradient(135deg, #00c6ff 0%, #0072ff 100%);
  color: white;
  border: none;
  border-radius: 50px;
  font-size: 18px;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
}

.btn-camera:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.4);
}

.btn-camera:active:not(:disabled) {
  transform: translateY(0);
}

.btn-camera:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.status-info {
  margin-top: 10px;
  padding: 12px 20px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 8px;
  text-align: center;
}

.status-info p {
  font-size: 14px;
}

.status-info .error {
  color: #ffcdd2;
}

.app-footer {
  padding: 20px 20px calc(env(safe-area-inset-bottom, 20px) + 20px);
  text-align: center;
  background: rgba(0, 0, 0, 0.2);
  font-size: 12px;
  opacity: 0.8;
}
</style>




