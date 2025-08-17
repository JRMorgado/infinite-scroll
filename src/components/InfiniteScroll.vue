<script setup>
import { ref } from "vue";
import Observer from "./Observer.vue";

let page = 1;
const items = ref([]);
const isLoading = ref(false);

let options = {
  rootMargin: "20% 0px 0px 0px",
};

async function intersected() {
  isLoading.value = true;
  setTimeout(async () => {
    try {
      const res = await fetch(
        `https://jsonplaceholder.typicode.com/comments?_page=${page}&_limit=50`
      );

      page++;
      const newItems = await res.json();
      items.value = [...items.value, ...newItems];
      // console.log(items.value);
    } catch (error) {
      console.log("Ups, something went wrong", error);
    } finally {
      isLoading.value = false;
    }
  }, 1000);
}
</script>

<template>
  <div>
    <ul>
      <li class="list-item" v-for="item in items" :key="items.id">
        {{ item.name }}
      </li>
    </ul>
    <Observer :options="options" @intersect="intersected" />
    <div class="loader" v-show="isLoading"></div>
  </div>
</template>

<style scoped>
/* HTML: <div class="loader"></div> */
.loader {
  width: 60px;
  aspect-ratio: 2;
  --_g: no-repeat radial-gradient(circle closest-side, #000 90%, #0000);
  background: var(--_g) 0% 50%, var(--_g) 50% 50%, var(--_g) 100% 50%;
  background-size: calc(100% / 3) 50%;
  animation: l3 1s infinite linear;
}
@keyframes l3 {
  20% {
    background-position: 0% 0%, 50% 50%, 100% 50%;
  }
  40% {
    background-position: 0% 100%, 50% 0%, 100% 50%;
  }
  60% {
    background-position: 0% 50%, 50% 100%, 100% 0%;
  }
  80% {
    background-position: 0% 50%, 50% 50%, 100% 100%;
  }
}
</style>
