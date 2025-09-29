<script setup>
import Header from './header.vue'
import Menu from './menu.vue'
</script>
<template>
<div class="common-layout">
    <el-container>
      <el-header>
          <Header></Header>
      </el-header>
      <el-main>
        <router-view></router-view>
      </el-main>
    </el-container>
</div>
</template>
<style scoped >
</style>
