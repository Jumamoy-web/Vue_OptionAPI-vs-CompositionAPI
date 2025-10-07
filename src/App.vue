<template>
  <div>
    <h1>OPTION API AND COMPOSITION API</h1>
    <div>
     
      <div>
        <h2>Options API</h2>
        <p>Counter: {{ OptionCount }}</p>
        <button @click="increment">Increment</button>
      </div>

    
      <div>
        <h2>Composition API</h2>
        <p>Counter: {{ CompositionCount }}</p>
        <button @click="compIncrement">Increment</button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref } from 'vue';

export default {
  data() {
    return {
      OptionCount: 0
    };
  },
  methods: {
    increment() {
      this.OptionCount++;
    }
  },


  setup() {
    const CompositionCount = ref(0);

    const compIncrement = () => {
      CompositionCount.value++;
    };

    return {
      CompositionCount,
      compIncrement
    };
  }
};
</script>
