<script setup lang="ts">
import {ref, computed, nextTick} from 'vue';
const perspective = ref(730 );
const isCopied = ref(false);
// const changePersp = (v: number) => perspective.value = v;

const boxClass = computed(() => ({
  perspective: `${perspective.value}px`,
}))

const copy = async () => {
  try {
    await navigator.clipboard.writeText(JSON.stringify(boxClass.value));
    isCopied.value = true;
  }
  finally {
    setTimeout(() => {
      isCopied.value = false;
    }, 3000)
  }

};

</script>

<template>
  <div>
    <label>
      Perspective {{ perspective }}
      <input
          type="range"
          min="0"
          max="999"
          v-model="perspective"
      />
    </label>
    <div class="container" :style="boxClass">
      <div class="box"></div>
    </div>
    <button @click="copy">Copy {{ isCopied ? ' - COPIED!' : '' }}</button>
  </div>
</template>

<style scoped>
  .container {
    --box: 250px;

    border: 1px solid black;

    .box {
      width: var(--box);
      height: var(--box);
      background-color: pink;
      margin: 10px;
      transform: rotateY(45deg);
    }
  }
</style>