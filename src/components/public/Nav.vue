<script setup >
import Features from '@/views/Features.vue'
import Login from '@/views/Login.vue'
</script>
<template>
    <nav class="navbar navbar-expand-lg navbar-dark sticky-top">
        <div class="container">
            <a class="navbar-brand" href="#">
                <i class="fas fa-book-open me-2"></i>Scholar's Library
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <RouterLink  class="nav-link text-light" to="/">Home</RouterLink>
                    </li>
                    <li class="nav-item">
                        <RouterLink  class="nav-link text-light" to="/about">About Us</RouterLink>
                    </li>
                     <li class="nav-item">
                        <RouterLink  class="nav-link text-light" to="/features">Features</RouterLink>
                    </li>
                </ul>
                <RouterLink  class="nav-link text-light" to="/login"> 
                    <a class="btn btn-outline-light ms-lg-3 mt-2 mt-lg-0">
                        <i class="fas fa-sign-in-alt me-1"></i> Login
                    </a>
            </RouterLink>
               
            </div>
        </div>
    </nav>
</template>

