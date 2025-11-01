<script setup lang="ts">
import Layout from './components/layouts/LayoutApp.vue'
import Dashboard from './components/pages/DashboardPage.vue'
import Welcome from './components/pages/WelcomePage.vue'
import WorkoutPage from './components/pages/WorkoutPage.vue'
import { ref, computed, onMounted } from 'vue'
import { workoutProgram } from './utils'

const defaultData = {}
for (let workoutIdx in workoutProgram) {
  const workoutData = workoutProgram[workoutIdx]
  defaultData[workoutIdx] = {}
  for (let e of workoutData.workout) {
    defaultData[workoutIdx][e.name] = ''
  }
}

const selectedDisplay = ref(1)
const data = ref(defaultData)
const selectedWorkout = ref(-1)

const isWorkoutComplete = computed(() => {
  const currWorkout = data.value?.[selectedWorkout.value]
  if (!currWorkout) {
    return false
  }

  const isCompleteCheck = Object.values(currWorkout).every((ex) => !!ex)

  return isCompleteCheck
})

const firstIncompleteWorkoutIndex = computed(() => {
  const allWorkouts = data.value
  if (!allWorkouts) {
    return -1
  }

  for (const [index, workout] of Object.entries(allWorkouts)) {
    const isComplete = Object.values(workout).every((ex) => !!ex)
    if (!isComplete) {
      return parseInt(index)
    }
  }
  return -1
})

function handledChangeDisplay(idx) {
  selectedDisplay.value = idx
}

function handleSelectedWorkout(idx) {
  selectedDisplay.value = 3
  selectedWorkout.value = idx
}

function handleSaveWorkout() {
  //Save
  localStorage.setItem('workouts', JSON.stringify(data.value))
  //Return
  selectedDisplay.value = 2
  //Reset selection
  selectedWorkout.value = -1
}

function handleResetPlan() {
  selectedDisplay.value = 2
  selectedWorkout.value = -1
  data.value = defaultData
  localStorage.removeItem('workouts')
}

onMounted(() => {
  if (!localStorage) {
    return
  }
  if (localStorage.getItem('workouts')) {
    const savedData = JSON.parse(localStorage.getItem('workouts'))
    data.value = savedData
    selectedDisplay.value = 2
  }
})
</script>

<template>
  <Layout>
    <!--PAGE 1 -->
    <Welcome :handledChangeDisplay="handledChangeDisplay" v-if="selectedDisplay == 1" />
    <!--PAGE 2 -->
    <Dashboard
      :handleResetPlan="handleResetPlan"
      :firstIncompleteWorkoutIndex="firstIncompleteWorkoutIndex"
      :handleSelectedWorkout="handleSelectedWorkout"
      v-if="selectedDisplay == 2"
    />
    <!--PAGE 3 -->
    <WorkoutPage
      :handleSaveWorkout="handleSaveWorkout"
      :isWorkoutComplete="isWorkoutComplete"
      :data="data"
      :selectedWorkout="selectedWorkout"
      v-if="workoutProgram?.[selectedWorkout]"
    />
  </Layout>
</template>

<style scoped>


</style>
