<script setup lang="ts">

import {ref,watch} from 'vue'
import {useRoute} from 'vue-router'

const route = useRoute()
const posts = ref<{title:string,url:string}>({title:"",url:""})

watch(() => route.params.id, async (id) => {
    const res = await fetch('https://jsonplaceholder.typicode.com/photos/'+id);
    const data = await res.json();
    posts.value = data;
    
},{immediate:true})




</script>

<template>
    <div> {{posts.title}}</div>

</template>