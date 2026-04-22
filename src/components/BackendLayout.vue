<template>
  <div class="backend-layout">
    <el-container class="main-container">
      <sidebar />
      <el-container>
        <el-header>
          <navbar />
        </el-header>
        <el-main class="main-contentr">
          <router-view class="content-container"></router-view>
        </el-main>
      </el-container>
    </el-container>
  </div>
</template>
<script setup>
import Sidebar from './Sidebar.vue'
import Navbar from './Navbar.vue'

</script>
<style lang="scss" scoped>
.backend-layout {
  height: 100%;
  .el-header {
    height: 74px !important;
  }
  .main-container {
    height: 100%;
    .content-container {
      min-height: calc(100% - 74px);
      padding: 20px;
      background: #fff;
    }
  }
}
</style>
