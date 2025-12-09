<template>
  <div class="card" :class="{ unavailable: !available }">
    <img :src="image" class="property-img" />

    <p v-if="!available" class="badge">Not Available</p>

    <h2>{{ title }}</h2>
    <p>{{ location }} • {{ type }}</p>
    <h3>R{{ price }}</h3>

    <button @click="$emit('bookmark')">Bookmark</button>
  </div>
</template>

<script>
export default {
  props: ["title", "location", "price", "type", "image", "available"]
};
</script>

<style>
.card {
  border: 1px solid #ccc;
  padding: 15px;
  border-radius: 10px;
  background: #fff;
  position: relative;
}
.property-img {
  width: 100%;
  border-radius: 10px;
}
.badge {
  position: absolute;
  top: 10px;
  left: 10px;
  background: red;
  color: #fff;
  padding: 4px 8px;
  font-size: 12px;
  font-weight: bold;
  border-radius: 5px;
}
.unavailable {
  opacity: 0.7;
}
button {
  margin-top: 10px;
  padding: 8px 12px;
  cursor: pointer;
}
</style>
