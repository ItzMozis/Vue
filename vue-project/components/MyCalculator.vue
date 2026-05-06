<script>
export default {
  data() {
    return {
      current: 'Muraho',
      previous: '',
      operator: '',
      operationClicked: false
    };
  },
  methods: {
      clear() {
          this.current = '';
      },
      percent() {
          let num;
          num = this.current / 100;
          this.current = num;
      },
      addition() {
          let num;
          num = this.previous + this.current;
          this.current = num;
          this.operationClicked = true;
      }
      
  }
}
</script>

<template>
<div class="calculator">
  <div class="display">{{ current }}</div>
  <div class="btn">C</div>
  <div class="btn">+/-</div>
  <div class="btn">%</div>
  <div class="operator">/</div>
  <div class="btn">7</div>
  <div class="btn">8</div>
  <div class="btn">9</div>
  <div class="operator">x</div>
  <div class="btn">4</div>
  <div class="btn">5</div>
  <div class="btn">6</div>
  <div class="operator">-</div>
  <div class="btn">1</div>
  <div class="btn">2</div>
  <div class="btn">3</div>
  <div class="operator">+</div>
  <div class="zero">0</div>
  <div class="btn">.</div>
  <div class="operator">=</div>
</div>
</template>

<style scoped>
.calculator {
  margin: auto;
  width: 400px;
  display: grid;
  grid-template-columns: repeat(4,1fr);
  grid-template-rows: auto;
}
.display{
  grid-column: 1/5;
  background-color: rgb(255, 255, 255);
}
.zero{
  grid-column: 1/3;
  background-color: gray;
  border: 1px solid black;
}
.operator{
  background-color: orange;
  border: 1px solid black;
}
.btn{
  background-color: gray;
  border: 1px solid black;
}
</style>
