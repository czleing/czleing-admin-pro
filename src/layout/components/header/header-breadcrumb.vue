<!-- 面包屑 -->
<template>
  <a-breadcrumb :items="items">
    <template #itemRender="{ route }">
      <a-icon v-if="route.icon" :type="route.icon" />
      {{ route.title }}
    </template>
  </a-breadcrumb>
</template>

<script setup>
const route = useRoute()

const items = computed(() => route.matched.filter(item => item.path !== '/').map(item => ({
  path: item.path,
  title: item.meta?.title,
  icon: item.meta?.icon
})))
</script>

