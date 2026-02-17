<script setup>
import IconPlane from './icons/IconPlane.vue';
</script>

<template>
    <RouterLink to="/" class="container logo">
        <IconPlane></IconPlane>
        АвиаБилеты
    </RouterLink>

    <hr>
</template>


<style scoped>

.logo {
    display: flex;
    flex-direction: row;
    align-items: center;
    height: 100px;
    font-size: 32px;
    gap: 16px;
}



@media (max-width: 1110px) {
    .logo {
        height: 80px;
        font-size: 28px;
        justify-content: center;
    }
}

</style>