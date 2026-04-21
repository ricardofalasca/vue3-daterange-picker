<template>
  <main class="playground">
    <h1>Vue3 DateRangePicker Playground</h1>
    <p class="hint">Use this page for local component development.</p>

    <DateRangePicker
      :date-range="dateRange"
      @update:modelValue="onDateRangeUpdate"
      :opens="'left'"
      :show-dropdowns="true"
      :auto-apply="false"
    >
      <template #input="picker">
        <button class="demo-input" type="button">
          {{ picker.rangeText || 'Select date range' }}
        </button>
      </template>
    </DateRangePicker>

    <pre>{{ serializedRange }}</pre>
  </main>
</template>

<script setup>
import { computed, ref } from 'vue'
import DateRangePicker from '../src/components/DateRangePicker.vue'

const now = new Date()
const sevenDaysAgo = new Date(now)
sevenDaysAgo.setDate(now.getDate() - 7)

const dateRange = ref({
  startDate: sevenDaysAgo,
  endDate: now
})

const onDateRangeUpdate = (value) => {
  dateRange.value = value
}

const serializedRange = computed(() => {
  const value = dateRange.value
  return JSON.stringify(
    {
      startDate: value?.startDate ? new Date(value.startDate).toISOString() : null,
      endDate: value?.endDate ? new Date(value.endDate).toISOString() : null
    },
    null,
    2
  )
})
</script>

<style scoped>
.playground {
  max-width: 720px;
  margin: 2rem auto;
  padding: 1rem;
  font-family: Avenir, Helvetica, Arial, sans-serif;
}

h1 {
  margin: 0 0 0.5rem;
}

.hint {
  margin: 0 0 1rem;
  color: #666;
}

.demo-input {
  border: 1px solid #d0d7de;
  background: #fff;
  border-radius: 6px;
  padding: 8px 12px;
  cursor: pointer;
}

pre {
  margin-top: 1rem;
  padding: 0.75rem;
  background: #f6f8fa;
  border-radius: 6px;
  overflow-x: auto;
}
</style>
