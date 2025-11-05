<template>
  <div class="bg-white/80 backdrop-blur-lg shadow-xl rounded-2xl p-8 border border-gray-100">
    <h2 class="text-2xl font-semibold mb-4 text-gray-800">🔍 Predict Disease Progression</h2>

    <p class="text-sm text-gray-500 mb-6">
      Enter normalized feature values below (you can use up to 4 decimals). The model will output a predicted progression score.
    </p>

    <form @submit.prevent="getPrediction" class="grid grid-cols-2 gap-4">
      <div
        v-for="(value, key) in features"
        :key="key"
        class="flex flex-col space-y-1"
      >
        <label class="text-sm font-medium text-gray-600 capitalize">{{ key }}</label>
        <input
          v-model="features[key]"
          type="number"
          inputmode="decimal"
          step="any"
          class="border border-gray-300 rounded-lg px-3 py-1.5 text-right focus:ring-2 focus:ring-blue-400 focus:outline-none"
        />
      </div>

      <button
        type="submit"
        class="col-span-2 mt-6 w-full bg-gradient-to-r from-blue-600 to-indigo-700 text-white py-2.5 rounded-md hover:opacity-90 transition"
      >
        {{ loading ? "Predicting..." : "Get Prediction" }}
      </button>
    </form>

    <div
      v-if="prediction !== null"
      class="mt-8 p-6 rounded-xl bg-blue-50 border border-blue-200 text-center"
    >
      <h3 class="text-xl font-semibold text-gray-700 mb-2">Predicted Disease Progression</h3>
      <p class="text-4xl font-bold text-blue-700">{{ prediction.toFixed(2) }}</p>
      <p class="text-sm text-gray-500 mt-2">
        Higher scores indicate more severe disease progression.
      </p>
    </div>

    <div
      v-if="error"
      class="mt-4 p-4 bg-red-50 border border-red-300 text-red-700 rounded-md text-sm"
    >
      {{ error }}
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'

const features = ref({
  age: 0.0381,
  sex: 0.0507,
  bmi: 0.0617,
  bp: 0.0219,
  s1: -0.0442,
  s2: -0.0348,
  s3: -0.0434,
  s4: -0.0026,
  s5: 0.0199,
  s6: -0.0176
})

const prediction = ref(null)
const error = ref(null)
const loading = ref(false)

async function getPrediction() {
  prediction.value = null
  error.value = null
  loading.value = true
  try {
    const res = await axios.post('http://127.0.0.1:5000/predict', {
      instances: [features.value]
    })
    prediction.value = res.data.predictions[0]
  } catch (err) {
    error.value = err.response?.data?.error || 'Something went wrong.'
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
/* Add smooth animation for card appearance */
div[ v-cloak ] { display: none; }
</style>
