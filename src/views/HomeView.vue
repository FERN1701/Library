<script setup>
import Footer from '@/components/public/Footer.vue';
import Nav from '@/components/public/Nav.vue';
import '../assets/main.css'

</script>
<template>
    <div class="home">
        <Nav />
        <RouterView />
        <Footer />
    </div>
</template>
