<template>
  <div class="min-h-screen w-full bg-[#FDF6E3] font-sans p-6 md:p-10">
    <nav class="w-full bg-white/70 backdrop-blur-md rounded-full px-8 py-4 flex items-center justify-between mb-6 shadow-sm border border-white/50">
      <div class="text-2xl font-semibold italic text-black">orden</div>
      <div class="hidden md:flex items-center gap-10 text-base font-medium text-stone-600">
        <router-link to="/" class="hover:text-black">Dashboard</router-link>
        <router-link to="/tasks" class="text-[#826DEE] font-bold underline underline-offset-8">Tasks</router-link>
      </div>
      <div class="bg-white px-6 py-2 rounded-full shadow-sm font-medium text-sm text-[#826DEE]">
        Global Progress: {{ totalProgress }}%
      </div>
    </nav>

    <div class="flex items-center gap-2 text-sm text-stone-400 mb-8 px-4">
      <span>Home</span> / <span>Folders</span> / <span class="text-stone-600 font-medium">Orden v1 Project</span>
    </div>

    <div class="max-w-[1600px] mx-auto mb-12 bg-white/50 p-3 rounded-full border border-white flex gap-4">
      <div class="flex-grow bg-white rounded-full px-6 py-3 flex items-center gap-4">
        <SearchIcon class="w-6 h-6 text-stone-300" />
        <input v-model="searchQuery" type="text" placeholder="Find a task..." class="bg-transparent outline-none w-full font-medium" />
      </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-8 max-w-[1600px] mx-auto">
     <div v-for="col in columns" :key="col.status" class="flex flex-col gap-6">
  <div class="flex items-center justify-between px-2">
    <h2 class="text-3xl font-medium text-black">{{ col.name }}</h2>
    <span class="bg-white/60 px-3 py-1 rounded-full text-xs font-bold text-stone-500">
      {{ getColTasks(col.status).length }}
    </span>
  </div>

        <div v-for="task in getColTasks(col.status)" :key="task.id" 
          class="bg-white p-8 rounded-[35px] shadow-sm border border-white/50 hover:shadow-md transition-all group relative">
          
          <h4 class="text-lg font-medium mb-2">{{ task.title }}</h4>
          <p class="text-sm text-stone-400 mb-6">{{ task.time }} · {{ task.team }}</p>
          
          <div class="flex flex-wrap gap-2">
            <button v-for="st in ['Pending', 'In Progress', 'Completed']" :key="st"
              @click="updateStatus(task, st)"
              :class="task.status === st ? getMiniBadgeClass(st) : 'bg-stone-50 text-stone-400'"
              class="text-[12px] uppercase font-semibold px-3 py-1 rounded-full transition-colors">
              {{ st }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { Search as SearchIcon } from 'lucide-vue-next'
import { ref, computed, onMounted, watch } from 'vue'

const tasks = ref([])
onMounted(() => {
  const saved = localStorage.getItem('my_tasks_v2')
  if (saved) tasks.value = JSON.parse(saved)
})
watch(tasks, (v) => localStorage.setItem('my_tasks_v2', JSON.stringify(v)), { deep: true })

const searchQuery = ref('')
const columns = [
  { name: 'Pending', status: 'Pending' },
  { name: 'In Progress', status: 'In Progress' },
  { name: 'Completed', status: 'Completed' }
]

const getColTasks = (status) => {
  return tasks.value.filter(t => t.status === status && t.title.toLowerCase().includes(searchQuery.value.toLowerCase()))
}

const totalProgress = computed(() => {
  if (!tasks.value.length) return 0
  return Math.round((tasks.value.filter(t => t.status === 'Completed').length / tasks.value.length) * 100)
})

const updateStatus = (task, newStatus) => {
  const t = tasks.value.find(item => item.id === task.id)
  if (t) t.status = newStatus
}

const getMiniBadgeClass = (s) => {
  if (s === 'Pending') return 'bg-[#EB4213] text-white shadow-sm'
  if (s === 'In Progress') return 'bg-[#D8F382] text-black shadow-sm'
  return 'bg-[#826DEE] text-white shadow-sm'
}
</script>