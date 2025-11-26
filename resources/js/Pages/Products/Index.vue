<script setup>
defineProps({
    products: {
        type: Array,
        required: true,
    },
});
</script>

<template>
    <div class="container">
        <h1>Каталог товаров</h1>
        <div class="grid">
            <article v-for="product in products" :key="product.id" class="card">
                <figure>
                    <img class="card-image" :src="product.image_path" :alt="product.title"/>
                </figure>
                
                <div class="text">
                    <h2 class="card-title">{{ product.title }}</h2>

                    <p class="card-price">{{ product.price }} ₽</p>

                    <p class="card-stock">

                        Количество предоставляемых услуг/товара: {{ product.stock }} шт.
                    </p>
                </div>

            </article>
        </div>
    </div>
</template>