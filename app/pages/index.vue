<!-- pages/index.vue -->
<script setup lang="ts">
import { ref } from "vue";

const keyword = ref("");
const results = ref<any[]>([]);

const search = async () => {
  if (!keyword.value) {
    results.value = [];
    return;
  }

  const { data } = await useFetch<any[]>("/postal/search", {
    baseURL: useRuntimeConfig().public.apiBase as string,
    params: { q: keyword.value } as Record<string, string>,
  });

  results.value = data.value || [];
};
</script>

<template>
  <div class="container">
    <h1>🇱🇦 Laos Postal Code Search</h1>

    <input
      v-model="keyword"
      @input="search"
      placeholder="Search district or postal code"
    />

    <SearchResult :items="results" />
  </div>
</template>

<style>
.container {
  max-width: 600px;
  margin: 50px auto;
  font-family: system-ui;
}
input {
  width: 100%;
  padding: 12px;
  font-size: 16px;
}
</style>
