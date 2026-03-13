<template>
    <div>
        <RouterLink :to="`/product/${product.id}`">
            <img />
            <div>{{ product.name }}</div>
            <div>{{ product.price }}</div>
        </RouterLink>
    </div>
</template>

<script>
export default {

}
</script>

<style lang="scss" scoped></style>