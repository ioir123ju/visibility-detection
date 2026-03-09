<template>
  <div class="home-container">
    <el-container>
      <el-header>
        <h1>图像能见度识别系统</h1>
      </el-header>
      <el-main>
        <el-card>
          <template #header>
            <span>欢迎使用</span>
          </template>
          <p>请上传图片进行能见度分析</p>
          <el-button type="primary" size="large">上传图片</el-button>
        </el-card>
      </el-main>
    </el-container>
  </div>
</template>

<script setup lang="ts">
// HomeView - 首页
</script>

<style scoped>
.home-container {
  min-height: 100vh;
}

.el-header {
  background-color: #409eff;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
}

.el-header h1 {
  margin: 0;
  font-size: 24px;
}

.el-main {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 40px;
}

.el-card {
  width: 100%;
  max-width: 600px;
}
</style>
