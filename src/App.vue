<template>
  <div class="container">
    <header>
      <h1>Cape Town Properties Ltd</h1>
      <p>Explore our amazing properties around Cape Town!</p>

      <h3>Total Properties: {{ filteredProperties.length }}</h3>
      <h4>Bookmarked: {{ bookmarks }}</h4>
    </header>

    <search-bar
      :search="search"
      :sort="sort"
      @updateSearch="search = $event"
      @updateSort="sort = $event"
    />

    <property-list
      :properties="filteredProperties"
      @bookmark="bookmarked"
    />
  </div>
</template>

<script>
import SearchBar from "./components/SearchBar.vue";
import PropertyList from "./components/PropertyList.vue";

export default {
  components: { SearchBar, PropertyList },

  data() {
    return {
      search: "",
      sort: "none",
      bookmarks: 0,

      properties: [
        {
          id: 1,
          title: "Luxury Sea View Apartment",
          price: 7490,
          location: "Camps Bay",
          type: "Apartment",
          available: true,
          image: "https://picsum.photos/id/1084/400/250"
        },
        {
          id: 2,
          title: "Cosy Garden Cottage",
          price: 5999,
          location: "Rondebosch",
          type: "Cottage",
          available: false,
          image: "https://picsum.photos/id/1062/400/250"
        },
        {
          id: 3,
          title: "Modern Loft Studio",
          price: 4800,
          location: "Woodstock",
          type: "Studio",
          available: true,
          image: "https://picsum.photos/id/1025/400/250"
        },
        {
          id: 4,
          title: "Family Home",
          price: 8350,
          location: "Claremont",
          type: "House",
          available: true,
          image: "https://picsum.photos/id/1043/400/250"
        }
      ]
    };
  },

  computed: {
    filteredProperties() {
      let result = this.properties.filter((p) =>
        p.title.toLowerCase().includes(this.search.toLowerCase()) ||
        p.location.toLowerCase().includes(this.search.toLowerCase())
      );

      if (this.sort === "low") {
        result.sort((a, b) => a.price - b.price);
      }
      if (this.sort === "high") {
        result.sort((a, b) => b.price - a.price);
      }

      return result;
    }
  },

  methods: {
    bookmarked() {
      this.bookmarks++;
    }
  }
};
</script>

<style>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

header {
  text-align: center;
  margin-bottom: 20px;
}
</style>
