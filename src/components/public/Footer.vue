<script setup lang="ts">
import { onMounted } from 'vue'
</script>
<template>
    <footer id="contact">
        <div class="container">
            <div class="row">
                <div class="col-md-4 mb-4 mb-md-0">
                    <h5 class="mb-3">Scholar's Library</h5>
                    <p>Providing academic resources and research support to scholars worldwide.</p>
                    <div class="social-icons">
                        <a href="#"><i class="fab fa-facebook"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-linkedin"></i></a>
                    </div>
                </div>
                <div class="col-md-4 mb-4 mb-md-0">
                    <h5 class="mb-3">Contact Us</h5>
                    <p><i class="fas fa-map-marker-alt me-2"></i> 123 Academic Avenue, Scholar City</p>
                    <p><i class="fas fa-phone me-2"></i> (123) 456-7890</p>
                    <p><i class="fas fa-envelope me-2"></i> info@scholarslibrary.edu</p>
                </div>
                <div class="col-md-4">
                    <h5 class="mb-3">Newsletter</h5>
                    <p>Subscribe to our newsletter for updates on new resources and events.</p>
                    <div class="input-group">
                        <input type="email" class="form-control" placeholder="Your email">
                        <button class="btn btn-primary" type="button">Subscribe</button>
                    </div>
                </div>
            </div>
            <hr class="mt-4 mb-3">
            <div class="row">
                <div class="col-md-6">
                    <p class="mb-0">&copy; 2023 Scholar's Library. All rights reserved.</p>
                </div>
                <div class="col-md-6 text-md-end">
                    <a href="#" class="text-light me-3">Privacy Policy</a>
                    <a href="#" class="text-light">Terms of Use</a>
                </div>
            </div>
        </div>
    </footer>
</template>