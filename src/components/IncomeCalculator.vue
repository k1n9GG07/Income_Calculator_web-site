<script setup>
import { computed, ref } from 'vue'

const MAX_HOURS_PER_WEEK = 168

const hoursPerWeek = ref(40)
const payPerHour = ref(15)

const hoursValue = computed(() => {
  const hours = Number(hoursPerWeek.value)
  return Number.isFinite(hours) ? hours : 0
})

const payValue = computed(() => {
  const pay = Number(payPerHour.value)
  return Number.isFinite(pay) ? pay : 0
})

const hoursError = computed(() => hoursValue.value > MAX_HOURS_PER_WEEK)

const weeklyIncome = computed(() => {
  if (hoursError.value) return 0
  return Math.max(0, hoursValue.value) * Math.max(0, payValue.value)
})

const monthlyIncome = computed(() => weeklyIncome.value * 4)
const annualIncome = computed(() => weeklyIncome.value * 52)

const incomeCategory = computed(() => {
  const weekly = weeklyIncome.value
  if (weekly < 500) return 'Part-time job'
  if (weekly <= 2000) return 'Good income'
  return 'Full employment rate'
})

const formatMoney = (value) =>
  new Intl.NumberFormat(undefined, { style: 'currency', currency: 'USD' }).format(value)
</script>

<template>
  <section class="card">
    <h1 class="title">Income Calculator</h1>

    <div class="grid">
      <label class="field">
        <span class="label">Hours worked per week</span>
        <input
          v-model.number="hoursPerWeek"
          type="number"
          min="0"
          :max="MAX_HOURS_PER_WEEK"
          step="0.25"
          class="input"
          :aria-invalid="hoursError || undefined"
        />
        <span v-if="hoursError" class="error">
          Error: hours per week cannot exceed {{ MAX_HOURS_PER_WEEK }}.
        </span>
      </label>

      <label class="field">
        <span class="label">Pay per hour</span>
        <input v-model.number="payPerHour" type="number" min="0" step="0.01" class="input" />
      </label>
    </div>

    <div class="results">
      <div class="row">
        <span>Weekly income</span>
        <strong>{{ formatMoney(weeklyIncome) }}</strong>
      </div>
      <div class="row">
        <span>Monthly income</span>
        <strong>{{ formatMoney(monthlyIncome) }}</strong>
      </div>
      <div class="row">
        <span>Annual income</span>
        <strong>{{ formatMoney(annualIncome) }}</strong>
      </div>
    </div>

    <p class="category">
      <span class="label">Category:</span>
      <strong v-if="weeklyIncome < 500">Part-time job</strong>
      <strong v-else-if="weeklyIncome <= 2000">Good income</strong>
      <strong v-else>Full employment rate</strong>
    </p>

    <p class="hint">Monthly = weekly × 4, Annual = weekly × 52</p>
  </section>
</template>

<style scoped>
.card {
  width: 100%;
  border: 1px solid rgba(84, 84, 84, 0.3);
  border-radius: 16px;
  padding: 1.25rem;
  background: rgba(255, 255, 255, 0.02);
  color: rgba(245, 248, 247, 0.92);
}

.title {
  margin: 0 0 1rem;
  font-size: 1.25rem;
}

.grid {
  display: grid;
  gap: 0.75rem;
  grid-template-columns: 1fr;
}

.field {
  display: grid;
  gap: 0.4rem;
}

.label {
  opacity: 0.85;
  font-size: 0.9rem;
}

.error {
  font-size: 0.85rem;
  color: rgba(255, 210, 140, 0.95);
}

.input {
  width: 100%;
  padding: 0.65rem 0.75rem;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.22);
  background: rgba(10, 14, 12, 0.25);
  color: inherit;
  outline: none;
}

.input[aria-invalid='true'] {
  border-color: rgba(255, 210, 140, 0.9);
  box-shadow: 0 0 0 3px rgba(255, 210, 140, 0.2);
}

.input:focus {
  border-color: hsla(160, 100%, 37%, 0.7);
  box-shadow: 0 0 0 3px hsla(160, 100%, 37%, 0.15);
}

.results {
  margin-top: 1rem;
  border-top: 1px solid rgba(84, 84, 84, 0.2);
  padding-top: 1rem;
  display: grid;
  gap: 0.5rem;
}

.row {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
}

.category {
  margin: 1rem 0 0;
}

.hint {
  margin: 0.75rem 0 0;
  opacity: 0.75;
  font-size: 0.9rem;
}

@media (min-width: 1024px) {
  .grid {
    grid-template-columns: 1fr 1fr;
  }
}
</style>
