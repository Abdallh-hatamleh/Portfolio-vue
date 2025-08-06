<script setup>
  
</script>

<template>
  <div class="bg-[#101010] text-white rounded-b-4xl flex items-center justify-between px-2 h-20 text-2xl text-center">
    <img src="../../public/Alogl.svg" alt="" class="w-20 h-20">
    <router-link to="/" class="px-12 rounded-[60px] h-full bg-[#6D5E54] flex justify-center items-center">Home</router-link>
    <router-link to="/education" class="px-12 rounded-[60px] h-full bg-[#6D5E54] flex justify-center items-center">Education</router-link>
    <h3 class="px-12 rounded-[60px] h-full bg-[#6D5E54] flex justify-center items-center">Abdullah Hatamleh</h3>
    <router-link to="/about" class="px-12 rounded-[60px] h-full bg-[#6D5E54] flex justify-center items-center">about</router-link>
    <router-link to="/projects" class="px-12 rounded-[60px] h-full bg-[#6D5E54] flex justify-center items-center">projects</router-link>
    <div class="relative w-24 h-24 overflow-hidden rounded-full border-black border-4 -bottom-4" >
    <img src="../../public/me.jpg" class="w-full relative  transform scale-110" alt="">
    </div>
  </div>
</template>
