<template>
  <span>
    <el-icon>
      <component :is="icon"/>
    </el-icon>
    <span v-if="title" class="sidebar-title">{{ title }}</span>
  </span>
</template>

<script>

export default {
  props: {
    icon: {
      type: String,
      default: ''
    },
    title: {
      type: String,
      default: ''
    }
  }
}
</script>

<style scoped>
.sidebar-title {
  margin-left: 6px;
}
</style>
