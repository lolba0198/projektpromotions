<template>
    <div>
        <ProductTile v-for="product in promotionObject.items" :key="product.id" :product="product" />
    </div>
</template>

<script>
export default {
    created() {
        this.$store.dispatch("FETCH_PROMOTION", this.$route.params.id);
    }
}
</script>

<style lang="scss" scoped></style>