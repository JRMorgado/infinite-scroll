<script setup>
import { onBeforeUnmount, onMounted, ref } from "vue";

const props = defineProps({
  options: Object,
});

const emit = defineEmits(["intersect"]);

const ObserverElement = ref(null);
let observer = null;

onMounted(() => {
  const options = props.options || {};

  observer = new IntersectionObserver(([entry]) => {
    console.log(entry);
    if (entry && entry.isIntersecting) {
      emit("intersect");
    }
  }, options);

  if (ObserverElement.value) {
    observer.observe(ObserverElement.value);
  }
});

onBeforeUnmount(() => {
  if (observer) {
    observer.disconnect();
  }
});
</script>

<template>
  <div ref="ObserverElement" class="observer"></div>
</template>
