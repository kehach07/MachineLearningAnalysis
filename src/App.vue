<template>
  <div class="min-h-screen flex flex-col items-center">
    <header class="bg-gradient-to-r from-blue-600 to-indigo-700 w-full py-6 text-center text-white shadow-md">
      <h1 class="text-3xl font-bold tracking-wide">Machine Learning Analytics Dashboard</h1>
      <p class="mt-2 text-blue-100">Real-time prediction & feature analysis using trained regression models</p>
    </header>

    <main class="flex flex-col md:flex-row justify-center items-start mt-10 gap-10 px-4 w-full max-w-6xl">
      <section class="w-full md:w-1/2">
        <PredictionForm />
      </section>
      <section class="w-full md:w-1/2">
        <FeatureImportanceChart />
      </section>
    </main>

    <footer class="mt-10 mb-6 text-gray-500 text-sm">
      © 2025 Keha Chandrakar | Built with Vue.js + Flask + Scikit-learn
    </footer>
  </div>
</template>

<script setup>
import PredictionForm from './components/PredictionForm.vue'
import FeatureImportanceChart from './components/FeatureImportanceChart.vue'
</script>
