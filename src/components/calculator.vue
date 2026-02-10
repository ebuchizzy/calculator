<template>
  <div class="min-h-screen bg-linear-to-br from-slate-900 via-purple-900 to-slate-900 flex items-center justify-center p-4">
    <div class="w-full max-w-sm">
      <div class="bg-white/10 backdrop-blur-lg rounded-3xl p-6 shadow-2xl border border-white/20">
        <!-- Display -->
        <div class="bg-black/30 rounded-2xl p-6 mb-6 backdrop-blur-sm">
          <div class="text-right">
            <div class="text-purple-300 text-sm mb-1 h-5">
              {{ operation && prevValue !== null ? `${prevValue} ${operation}` : '' }}
            </div>
            <div class="text-white text-5xl font-light break-all">
              {{ formattedDisplay }}
            </div>
          </div>
        </div>

        <!-- Buttons -->
        <div class="grid grid-cols-4 gap-3">
          <button @click="handleClear" class="bg-red-500/80 hover:bg-red-500 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            AC
          </button>
          <button @click="handleSign" class="bg-gray-500/80 hover:bg-gray-500 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            +/-
          </button>
          <button @click="handlePercent" class="bg-gray-500/80 hover:bg-gray-500 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            %
          </button>
          <button @click="handleOperator('÷')" class="bg-purple-500/80 hover:bg-purple-500 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            ÷
          </button>

          <button @click="handleNumber('7')" class="bg-gray-700/80 hover:bg-gray-600 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            7
          </button>
          <button @click="handleNumber('8')" class="bg-gray-700/80 hover:bg-gray-600 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            8
          </button>
          <button @click="handleNumber('9')" class="bg-gray-700/80 hover:bg-gray-600 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            9
          </button>
          <button @click="handleOperator('×')" class="bg-purple-500/80 hover:bg-purple-500 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            ×
          </button>

          <button @click="handleNumber('4')" class="bg-gray-700/80 hover:bg-gray-600 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            4
          </button>
          <button @click="handleNumber('5')" class="bg-gray-700/80 hover:bg-gray-600 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            5
          </button>
          <button @click="handleNumber('6')" class="bg-gray-700/80 hover:bg-gray-600 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            6
          </button>
          <button @click="handleOperator('-')" class="bg-purple-500/80 hover:bg-purple-500 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            -
          </button>

          <button @click="handleNumber('1')" class="bg-gray-700/80 hover:bg-gray-600 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            1
          </button>
          <button @click="handleNumber('2')" class="bg-gray-700/80 hover:bg-gray-600 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            2
          </button>
          <button @click="handleNumber('3')" class="bg-gray-700/80 hover:bg-gray-600 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            3
          </button>
          <button @click="handleOperator('+')" class="bg-purple-500/80 hover:bg-purple-500 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            +
          </button>

          <button @click="handleNumber('0')" class="col-span-2 bg-gray-700/80 hover:bg-gray-600 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            0
          </button>
          <button @click="handleDecimal" class="bg-gray-700/80 hover:bg-gray-600 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            .
          </button>
          <button @click="handleEquals" class="bg-green-500/80 hover:bg-green-500 text-white h-16 rounded-2xl font-semibold text-lg transition-all duration-200 hover:scale-105 active:scale-95 shadow-lg hover:shadow-xl">
            =
          </button>
        </div>
      </div>

      
      <div class="text-center mt-6 text-white/60 text-sm">
        Modern Calculator • Built with Vue 3 by CEA
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed } from 'vue';

export default {
  name: 'Calculator',
  setup() {
    const display = ref('0');
    const prevValue = ref(null);
    const operation = ref(null);
    const newNumber = ref(true);

    const formattedDisplay = computed(() => {
      return display.value.length > 12 
        ? parseFloat(display.value).toExponential(6) 
        : display.value;
    });

    const handleNumber = (num) => {
      if (newNumber.value) {
        display.value = num;
        newNumber.value = false;
      } else {
        display.value = display.value === '0' ? num : display.value + num;
      }
    };

    const handleDecimal = () => {
      if (newNumber.value) {
        display.value = '0.';
        newNumber.value = false;
      } else if (!display.value.includes('.')) {
        display.value += '.';
      }
    };

    const calculate = (a, b, op) => {
      switch (op) {
        case '+': return a + b;
        case '-': return a - b;
        case '×': return a * b;
        case '÷': return b !== 0 ? a / b : 0;
        default: return b;
      }
    };

    const handleOperator = (nextOp) => {
      const current = parseFloat(display.value);
      
      if (prevValue.value === null) {
        prevValue.value = current;
      } else if (operation.value) {
        const result = calculate(prevValue.value, current, operation.value);
        display.value = String(result);
        prevValue.value = result;
      }
      
      newNumber.value = true;
      operation.value = nextOp;
    };

    const handleEquals = () => {
      if (operation.value && prevValue.value !== null) {
        const current = parseFloat(display.value);
        const result = calculate(prevValue.value, current, operation.value);
        display.value = String(result);
        prevValue.value = null;
        operation.value = null;
        newNumber.value = true;
      }
    };

    const handleClear = () => {
      display.value = '0';
      prevValue.value = null;
      operation.value = null;
      newNumber.value = true;
    };

    const handleSign = () => {
      display.value = String(parseFloat(display.value) * -1);
    };

    const handlePercent = () => {
      display.value = String(parseFloat(display.value) / 100);
    };

    return {
      display,
      prevValue,
      operation,
      newNumber,
      formattedDisplay,
      handleNumber,
      handleDecimal,
      handleOperator,
      handleEquals,
      handleClear,
      handleSign,
      handlePercent
    };
  }
};
</script>