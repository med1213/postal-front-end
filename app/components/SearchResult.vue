<!-- components/SearchResult.vue -->
<script setup>
defineProps({ items: Array });
</script>

<template>
  <ul>
    <li v-for="item in items" :key="item.id">
      <strong>{{ item.name_la }}</strong>
      <div>{{ item.name_en }}</div>
      <small>📮 {{ item.postal_code }}</small>
    </li>
  </ul>
</template>

<style>
li {
  padding: 10px;
  border-bottom: 1px solid #eee;
}
</style>
