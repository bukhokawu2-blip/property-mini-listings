<template>
  <div class="grid">
    <property-card
      v-for="p in properties"
      :key="p.id"
      :title="p.title"
      :location="p.location"
      :price="p.price"
      :type="p.type"
      :image="p.image"
      :available="p.available"
      @bookmark="$emit('bookmark')"
    />
  </div>
</template>

<script>
import PropertyCard from "./PropertyCard.vue";

export default {
  props: ["properties"],
  components: { PropertyCard }
};
</script>

<style>
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 20px;
}
</style>
