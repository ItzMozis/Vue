<script>
export default {
  data() {
    return {
      current: '0',
      previous: null,
      operator: null,
      waitingForNewNumber: false
    };
  },
  methods: {
    clear() {
      this.current = '0';
      this.previous = null;
      this.operator = null;
      this.waitingForNewNumber = false;
    },
    toggleSign() {
      if (this.current === '0' || this.current === 'Error') {
        return;
      }
      this.current = this.current.startsWith('-')
        ? this.current.slice(1)
        : `-${this.current}`;
    },
    percent() {
      if (this.current === 'Error') {
        return;
      }
      const value = parseFloat(this.current);
      this.current = (value / 100).toString();
    },
    inputDigit(digit) {
      if (this.current === 'Error' || this.waitingForNewNumber) {
        this.current = digit;
        this.waitingForNewNumber = false;
        return;
      }
      if (this.current === '0') {
        this.current = digit;
      } else {
        this.current += digit;
      }
    },
    inputDecimal() {
      if (this.current === 'Error' || this.waitingForNewNumber) {
        this.current = '0.';
        this.waitingForNewNumber = false;
        return;
      }
      if (!this.current.includes('.')) {
        this.current += '.';
      }
    },
    chooseOperator(op) {
      if (this.current === 'Error') {
        return;
      }
      if (this.operator && !this.waitingForNewNumber) {
        this.calculate();
      }
      this.previous = this.current;
      this.operator = op;
      this.waitingForNewNumber = true;
    },
    calculate() {
      if (!this.operator || this.previous === null || this.current === 'Error') {
        return;
      }
      const prev = parseFloat(this.previous);
      const current = parseFloat(this.current);
      let result = 0;

      switch (this.operator) {
        case '+':
          result = prev + current;
          break;
        case '-':
          result = prev - current;
          break;
        case '*':
          result = prev * current;
          break;
        case '/':
          if (current === 0) {
            this.current = 'Error';
            this.previous = null;
            this.operator = null;
            this.waitingForNewNumber = false;
            return;
          }
          result = prev / current;
          break;
        default:
          return;
      }

      this.current = result.toString();
      this.operator = null;
      this.previous = null;
      this.waitingForNewNumber = true;
    }
  }
};
</script>

<template>
<div class="calculator">
  <div class="display">{{ current }}</div>
  <div class="btn" @click="clear">C</div>
  <div class="btn" @click="toggleSign">+/-</div>
  <div class="btn" @click="percent">%</div>
  <div class="operator" @click="chooseOperator('/')">/</div>
  <div class="btn" @click="inputDigit('7')">7</div>
  <div class="btn" @click="inputDigit('8')">8</div>
  <div class="btn" @click="inputDigit('9')">9</div>
  <div class="operator" @click="chooseOperator('*')">x</div>
  <div class="btn" @click="inputDigit('4')">4</div>
  <div class="btn" @click="inputDigit('5')">5</div>
  <div class="btn" @click="inputDigit('6')">6</div>
  <div class="operator" @click="chooseOperator('-')">-</div>
  <div class="btn" @click="inputDigit('1')">1</div>
  <div class="btn" @click="inputDigit('2')">2</div>
  <div class="btn" @click="inputDigit('3')">3</div>
  <div class="operator" @click="chooseOperator('+')">+</div>
  <div class="zero btn" @click="inputDigit('0')">0</div>
  <div class="btn" @click="inputDecimal">.</div>
  <div class="operator" @click="calculate">=</div>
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
