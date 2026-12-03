<script setup lang="ts">
import Post from './components/Post.vue'
import {ref, onMounted} from 'vue'

const posts = ref<{title:string, url:string}[]>([])

onMounted(async () => {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts')
  const data = await res.json()
  posts.value = data;
})
</script>

<template>
    <div v-for="post in posts" :key="post.url">
      <Post :title="post.title" :content="post.url" />
    </div>
</template>

