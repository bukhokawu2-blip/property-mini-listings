<template>
  <div class="search-bar">
    <input
      type="text"
      placeholder="Search by title or location"
      v-model="localSearch"
      @input="$emit('updateSearch', localSearch)"
    />

    <select v-model="localSort" @change="$emit('updateSort', localSort)">
      <option value="none">Sort by Price</option>
      <option value="low">Low → High</option>
      <option value="high">High → Low</option>
    </select>
  </div>
</template>

<script>
export default {
  props: ["search", "sort"],
  data() {
    return {
      localSearch: this.search,
      localSort: this.sort
    };
  }
};
</script>

<style>
.search-bar {
  display: flex;
  gap: 20px;
  margin-bottom: 25px;
}
.search-bar input, select {
  padding: 8px;
}
</style>
