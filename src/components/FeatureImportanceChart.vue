<template>
  <div class="bg-white shadow-lg rounded-xl p-6 h-full">
    <h2 class="text-xl font-semibold mb-4 text-gray-700">📈 Feature Importance</h2>
    <p class="text-sm text-gray-500 mb-3">Shows which input features most influence the model's predictions.</p>

    <canvas id="featureChart" class="w-full h-64"></canvas>
  </div>
</template>

<script setup>
import { onMounted } from 'vue'
import { Chart, BarElement, CategoryScale, LinearScale, Tooltip } from 'chart.js'

Chart.register(BarElement, CategoryScale, LinearScale, Tooltip)

onMounted(() => {
  const ctx = document.getElementById('featureChart')
  new Chart(ctx, {
    type: 'bar',
    data: {
      labels: ['bmi', 'bp', 's5', 's1', 'age', 's2', 's3', 's4', 'sex', 's6'],
      datasets: [
        {
          label: 'Feature Importance',
          data: [0.35, 0.22, 0.20, 0.18, 0.15, 0.14, 0.13, 0.12, 0.10, 0.09],
          backgroundColor: '#4f46e5'
        }
      ]
    },
    options: {
      responsive: true,
      plugins: {
        legend: { display: false },
        tooltip: { enabled: true }
      },
      scales: {
        y: { beginAtZero: true, title: { display: true, text: 'Relative Importance' } },
        x: { title: { display: true, text: 'Features' } }
      }
    }
  })
})
</script>
