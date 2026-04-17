<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

// 語言切換邏輯 (中/英)
const isEnglish = ref(false)
const t = (ch, en) => isEnglish.value ? en : ch

// 主題切換邏輯 (黑底白字 / 白底黑字)
const isDarkMode = ref(false)
const toggleTheme = () => {
  isDarkMode.value = !isDarkMode.value
}

// 時間與倒數計時邏輯
const isCountdown = ref(false)
const currentTime = ref(new Date())
const countdownSeconds = ref(3600) // 預設倒數 60 分鐘

let timerInterval = null

onMounted(() => {
  timerInterval = setInterval(() => {
    currentTime.value = new Date()
    if (isCountdown.value && countdownSeconds.value > 0) {
      countdownSeconds.value--
    }
  }, 1000)
})

onUnmounted(() => {
  if (timerInterval) clearInterval(timerInterval)
})

// 格式化顯示時間
const displayTime = computed(() => {
  if (isCountdown.value) {
    const m = Math.floor(countdownSeconds.value / 60).toString().padStart(2, '0')
    const s = (countdownSeconds.value % 60).toString().padStart(2, '0')
    return `${m}:${s}`
  }
  return currentTime.value.toLocaleTimeString('zh-TW', { hour12: false })
})

const toggleTimer = () => {
  isCountdown.value = !isCountdown.value
}

const toggleLanguage = () => {
  isEnglish.value = !isEnglish.value
}

// 考試資料綁定
const examTime = ref('')
const examSubject = ref('')
const proctorName = ref('')
</script>

<template>
  <div :class="['app-container', { 'dark-mode': isDarkMode }]">
    <!-- 頂部標題與連結按鈕 -->
    <header class="header">
      <a href="https://www.et.tku.edu.tw/" target="_blank" class="link-btn">
        {{ t('淡江教科系', 'TKU ET Dept.') }}
      </a>
      <h1 class="title">{{ t('互動程式設計期中試做', 'Interactive Programming Midterm Prototype') }}</h1>
    </header>

    <!-- 三個工具按鈕 -->
    <div class="toolbar">
      <button class="tool-btn" @click="toggleTimer">
        {{ t('切換 倒數/現在時間', 'Toggle Countdown/Time') }}
      </button>
      <button class="tool-btn" @click="toggleLanguage">
        {{ t('切換 中文/英文', 'Toggle CH/EN') }}
      </button>
      <button class="tool-btn" @click="toggleTheme">
        {{ t('切換 黑底白字/白底黑字', 'Toggle Dark/Light Mode') }}
      </button>
    </div>

    <!-- 時間顯示區域 -->
    <div class="time-display">
      <h2>{{ isCountdown ? t('倒數計時', 'Countdown Timer') : t('現在時間', 'Current Time') }}</h2>
      <div class="clock">{{ displayTime }}</div>
    </div>

    <!-- 資料輸入區域 -->
    <div class="form-section">
      <h3>{{ t('輸入考試資訊', 'Enter Exam Information') }}</h3>
      <div class="input-group">
        <label>{{ t('考試時間', 'Exam Time') }}:</label>
        <input v-model="examTime" type="text" :placeholder="t('例如: 10:00 - 12:00', 'e.g. 10:00 - 12:00')" />
      </div>
      <div class="input-group">
        <label>{{ t('科目', 'Subject') }}:</label>
        <input v-model="examSubject" type="text" :placeholder="t('例如: 互動程式設計', 'e.g. Interactive Programming')" />
      </div>
      <div class="input-group">
        <label>{{ t('監考老師', 'Proctor') }}:</label>
        <input v-model="proctorName" type="text" :placeholder="t('例如: 王小明', 'e.g. Wang Xiao Ming')" />
      </div>
    </div>

    <!-- 資料顯示區域 -->
    <div class="info-display">
      <h3>{{ t('考試資訊', 'Exam Details') }}</h3>
      <p><strong>{{ t('考試時間', 'Exam Time') }}:</strong> <span class="data-text">{{ examTime || t('尚未輸入', 'Not entered') }}</span></p>
      <p><strong>{{ t('科目', 'Subject') }}:</strong> <span class="data-text">{{ examSubject || t('尚未輸入', 'Not entered') }}</span></p>
      <p><strong>{{ t('監考老師', 'Proctor') }}:</strong> <span class="data-text">{{ proctorName || t('尚未輸入', 'Not entered') }}</span></p>
    </div>
  </div>
</template>

<style scoped>
/* 基礎容器樣式 (預設白底黑字) */
.app-container {
  min-height: 100vh;
  width: 100%;
  padding: 30px 20px;
  box-sizing: border-box;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  transition: background-color 0.3s, color 0.3s, border-color 0.3s;
  /* 淡黃色背景 */
  background-color: #FFFDE7;
  /* 稍微深的黃色邊框 */
  border: 8px solid #FBC02D;
  color: #222222;
  display: flex;
  flex-direction: column;
  align-items: center;
  position: relative;
}

/* 像素牛番茄背景 */
.app-container::before {
  content: "";
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  /* 使用 SVG 繪製的像素牛番茄作為背景 (符合番茄鐘概念) */
  background-image: url("data:image/svg+xml;charset=utf-8,%3Csvg xmlns='http://www.w3.org/2000/svg' width='48' height='48' viewBox='0 0 16 16'%3E%3Crect x='7' y='1' width='2' height='2' fill='%231b5e20'/%3E%3Crect x='5' y='2' width='6' height='2' fill='%234caf50'/%3E%3Crect x='3' y='4' width='10' height='9' fill='%23d32f2f'/%3E%3Crect x='2' y='5' width='12' height='7' fill='%23d32f2f'/%3E%3Crect x='1' y='6' width='14' height='5' fill='%23d32f2f'/%3E%3Crect x='4' y='5' width='2' height='2' fill='%23ffcdd2'/%3E%3C/svg%3E");
  background-size: 80px 80px;
  opacity: 0.1; /* 浮水印效果，不影響閱讀 */
  pointer-events: none;
  z-index: 0;
}

/* 黑底白字主題 */
.dark-mode {
  background-color: #1a1a1a;
  border-color: #444444;
  color: #f0f0f0;
}

.dark-mode::before {
  opacity: 0.05;
}

/* 頂部標題區域 */
.header {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  max-width: 800px;
  position: relative;
  z-index: 1;
  margin-bottom: 30px;
}

.title {
  font-size: 28px;
  text-align: center;
  margin: 0;
}

.link-btn {
  position: absolute;
  left: 0;
  padding: 8px 16px;
  background-color: #0066cc;
  color: #ffffff;
  text-decoration: none;
  border-radius: 6px;
  font-size: 14px;
  font-weight: bold;
  transition: background-color 0.2s;
}

.link-btn:hover {
  background-color: #004c99;
}

/* 工具按鈕區 */
.toolbar {
  display: flex;
  gap: 15px;
  margin-bottom: 40px;
  flex-wrap: wrap;
  justify-content: center;
  position: relative;
  z-index: 1;
}

.tool-btn {
  padding: 10px 20px;
  cursor: pointer;
  border: 1px solid #cccccc;
  border-radius: 6px;
  background-color: #f8f9fa;
  color: #333333;
  font-size: 15px;
  font-weight: 600;
  transition: all 0.2s ease;
}

.tool-btn:hover {
  background-color: #e2e6ea;
}

.dark-mode .tool-btn {
  background-color: #333333;
  color: #ffffff;
  border-color: #555555;
}

.dark-mode .tool-btn:hover {
  background-color: #444444;
}

/* 時間顯示 */
.time-display {
  text-align: center;
  margin-bottom: 40px;
  position: relative;
  z-index: 1;
}

.time-display h2 {
  margin-bottom: 10px;
}

.clock {
  font-size: 64px;
  font-weight: bold;
  font-family: monospace;
  letter-spacing: 2px;
}

/* 表單區與資訊顯示區 */
.form-section, .info-display {
  width: 100%;
  max-width: 500px;
  border: 1px solid #e0e0e0;
  padding: 25px;
  border-radius: 10px;
  margin-bottom: 25px;
  background-color: #fafafa;
  position: relative;
  z-index: 1;
}

.dark-mode .form-section, .dark-mode .info-display {
  background-color: #2a2a2a;
  border-color: #444444;
}

.input-group {
  display: flex;
  flex-direction: column;
  margin-bottom: 15px;
}

.input-group label {
  margin-bottom: 8px;
  font-weight: 600;
}

.input-group input {
  padding: 10px;
  border: 1px solid #cccccc;
  border-radius: 6px;
  font-size: 16px;
}

.dark-mode .input-group input {
  background-color: #222222;
  color: #ffffff;
  border-color: #555555;
}

.data-text {
  color: #0066cc;
  font-weight: bold;
}

.dark-mode .data-text {
  color: #66b2ff;
}

/* RWD 響應式網頁設計 - 手機版適應 */
@media (max-width: 768px) {
  .header {
    flex-direction: column;
    gap: 20px;
  }
  
  .link-btn {
    position: static;
  }
  
  .title {
    font-size: 24px;
  }

  .toolbar {
    flex-direction: column;
    width: 100%;
    max-width: 400px;
  }
  
  .tool-btn {
    width: 100%;
  }

  .clock {
    font-size: 48px;
  }
}
</style>
