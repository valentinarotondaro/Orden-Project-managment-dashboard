<template>
  <div class="min-h-screen w-full bg-[#FDF6E3] font-sans text-stone-900 p-6 md:p-10 text-lg">
    <nav class="w-full bg-white/70 backdrop-blur-md rounded-full px-8 py-4 flex items-center justify-between mb-6 shadow-sm border border-white/50">
      <div class="text-2xl font-semibold tracking-tight text-black italic">orden</div>
      <div class="hidden md:flex items-center gap-10 text-base font-medium text-stone-600">
        <router-link to="/" class="text-[#826DEE] font-bold underline underline-offset-8">Dashboard</router-link>
        <router-link to="/tasks" class="hover:text-black transition-colors">Tasks</router-link>
      </div>
      <div class="flex items-center gap-5">
        <div class="flex items-center bg-stone-100 rounded-full p-1 text-sm font-medium">
          <span class="px-4 py-1.5 text-stone-500 cursor-pointer">Private</span>
          <span class="px-4 py-1.5 bg-[#826DEE] rounded-full text-white shadow-md">Team</span>
        </div>
        <button class="w-12 h-12 bg-[#FF99DC] rounded-full flex items-center justify-center relative">
          <BellIcon class="w-6 h-6 text-black" />
          <span class="absolute top-3 right-3 w-2.5 h-2.5 bg-black rounded-full border-2 border-[#FF99DC]"></span>
        </button>
      </div>
    </nav>

    <div class="flex items-center gap-2 text-sm text-stone-400 mb-8 px-4">
      <span>Home</span> / <span>Folders</span> / <span class="text-stone-600 font-medium">Orden v1 Project</span>
    </div>

    <main class="grid grid-cols-1 md:grid-cols-12 gap-10 max-w-[1600px] mx-auto w-full">
      <div class="md:col-span-3 flex flex-col gap-8">
        <div class="bg-[#D8F382] rounded-[40px] p-10 shadow-sm border border-white/20">
          <h1 class="text-4xl font-medium text-black mb-5 tracking-tight">Hi, Valen!</h1>
          <p class="text-base text-stone-700">Ready to conquer the day?</p>
        </div>
        <div class="bg-white/60 backdrop-blur-sm rounded-[40px] p-10 shadow-sm flex flex-col items-center border border-white">
          <div class="relative w-44 h-44 mb-6">
            <svg class="w-full h-full -rotate-90" viewBox="0 0 36 36">
              <circle cx="18" cy="18" r="16" fill="none" class="stroke-stone-100/50" stroke-width="2"></circle>
              <circle cx="18" cy="18" r="16" fill="none" class="stroke-[#826DEE] transition-all duration-1000" stroke-width="2.5" stroke-linecap="round" :stroke-dasharray="100" :stroke-dashoffset="100 - totalProgress"></circle>
            </svg>
            <div class="absolute inset-0 flex items-center justify-center text-5xl font-medium text-black tracking-tighter">{{ totalProgress }}%</div>
          </div>
          <p class="text-2xl font-medium text-black">Project progress</p>
        </div>
      </div>

      <div class="md:col-span-6 flex flex-col gap-8">
        <div class="flex items-center justify-between px-2">
          <div class="flex items-center gap-4">
            <h2 class="text-3xl font-medium text-black">Today's tasks</h2>
            <button @click="openModal()" class="w-10 h-10 rounded-full bg-[#826DEE] text-white flex items-center justify-center hover:scale-110 shadow-md transition-transform">
              <PlusIcon class="w-6 h-6" />
            </button>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
          <div v-for="task in filteredTasks" :key="task.id" class="bg-white rounded-[35px] p-8 shadow-sm border border-white/50 relative group">
            <button @click="openModal(task)" class="absolute top-6 right-6 p-2 rounded-full bg-stone-50 text-[#826DEE] border border-stone-100">
              <PencilIcon class="w-4 h-4" />
            </button>
            <div class="flex flex-col gap-3">
              <span :class="getStatusClass(task.status)" class="w-fit text-[12px] uppercase font-semibold px-4 py-1.5 rounded-full shadow-sm">
                {{ task.status }}
              </span>
              <h3 class="text-xl font-medium text-black">{{ task.title }}</h3>
              <div class="text-sm text-stone-400 space-y-1">
                <p v-if="task.time">Time: {{ task.time }}</p>
                <p v-if="task.team">Team: {{ task.team }}</p>
              </div>
            </div>
          </div>
        </div>

        <div class="bg-white/50 p-3 rounded-full flex flex-col lg:flex-row items-center gap-4 shadow-sm border border-white mt-auto">
          <div class="flex-grow bg-white rounded-full px-6 py-3 flex items-center gap-4 w-full lg:w-auto">
            <SearchIcon class="w-5 h-5 text-stone-300" />
            <input v-model="searchQuery" type="text" placeholder="Search tasks..." class="bg-transparent outline-none w-full text-base font-medium" />
          </div>
          <div class="flex items-center gap-1 overflow-x-auto no-scrollbar">
            <button v-for="f in ['All', 'Pending', 'In Progress', 'Completed']" 
              :key="f" @click="filterType = f" 
              :class="[filterType === f ? 'bg-[#826DEE] text-white shadow-md' : 'text-stone-500 hover:text-black', 'px-4 py-2 rounded-full font-medium text-sm transition-all whitespace-nowrap']">
              {{ f }}
            </button>
          </div>
        </div>
      </div>

      <div class="md:col-span-3 flex flex-col pt-2">
        <div class="flex justify-end items-center mb-6 pr-2">
          <div class="flex -space-x-3">
            <div class="w-10 h-10 rounded-full bg-cover bg-center border-3 border-[#FDF6E3] shadow-inner" style="background-image: url('https://randomuser.me/api/portraits/women/44.jpg')"></div>
            <div class="w-10 h-10 rounded-full bg-cover bg-center border-3 border-[#FDF6E3] shadow-inner" style="background-image: url('https://randomuser.me/api/portraits/men/32.jpg')"></div>
            <div class="w-10 h-10 rounded-full bg-cover bg-center border-3 border-[#FDF6E3] shadow-inner" style="background-image: url('https://randomuser.me/api/portraits/women/65.jpg')"></div>
            <div class="w-10 h-10 rounded-full bg-stone-800 border-3 border-[#FDF6E3] flex items-center justify-center text-xs text-white font-semibold">+8</div>
          </div>
        </div>

        <div class="bg-[#FF99DC] rounded-[45px] p-5 shadow-sm border border-white/20">
          <div class="bg-white rounded-[35px] py-8 text-center mb-4 shadow-inner">
            <span class="text-6xl font-medium text-black tabular-nums">{{ formattedTime }}</span>
          </div>

          <button @click="toggleTimer" 
            class="w-full py-4 rounded-full text-lg font-bold mb-4 shadow-md transition-all active:scale-95"
            :class="isTimerRunning ? 'bg-[#826DEE] text-white' : 'bg-[#826DEE] text-white'">
            {{ isTimerRunning ? 'Pause' : 'Start Timer' }}
          </button>

          <div class="bg-white/40 backdrop-blur-sm rounded-[30px] p-4 border border-white/20 text-center">
            <p class="text-sm font-bold text-black mb-0.5">{{ currentSong.title }}</p>
            <p class="text-[10px] text-black/60 mb-4">{{ currentSong.artist }}</p>
            
            <div class="flex items-center justify-center gap-5">
              <button @click="prevSong" class="text-black/60 hover:text-black">
                <SkipBackIcon class="w-5 h-5" />
              </button>
              
              <button @click="toggleMusic" 
                class="w-11 h-11 rounded-full bg-[#826DEE] text-white flex items-center justify-center shadow-lg hover:scale-105 transition-transform">
                <PlayIcon v-if="!isPlaying" class="w-5 h-5 fill-current" />
                <PauseIcon v-else class="w-5 h-5" />
              </button>
              
              <button @click="nextSong" class="text-black/60 hover:text-black">
                <SkipForwardIcon class="w-5 h-5" />
              </button>
            </div>
          </div>
        </div>
      </div>
    </main>

    <div v-if="showModal" class="fixed inset-0 bg-black/40 backdrop-blur-md flex items-center justify-center z-50 p-4">
      <div class="bg-white rounded-[40px] p-10 w-full max-w-lg border border-white shadow-2xl">
        <h3 class="text-2xl font-medium mb-8">{{ editingTask ? 'Edit Task' : 'New Task' }}</h3>
        <div class="space-y-4 mb-8">
          <input v-model="form.title" type="text" placeholder="Task name..." class="w-full bg-stone-50 p-4 rounded-2xl border outline-none focus:border-[#826DEE]" />
          <div class="grid grid-cols-2 gap-4">
            <input v-model="form.time" type="text" placeholder="Time (e.g. 10:00)" class="w-full bg-stone-50 p-4 rounded-2xl border outline-none" />
            <input v-model="form.team" type="text" placeholder="Team (e.g. Dev)" class="w-full bg-stone-50 p-4 rounded-2xl border outline-none" />
          </div>
          <select v-model="form.status" class="w-full bg-stone-50 p-4 rounded-2xl border outline-none">
            <option value="Pending">Pending</option>
            <option value="In Progress">In Progress</option>
            <option value="Completed">Completed</option>
          </select>
        </div>
        <div class="flex flex-col gap-3">
          <div class="flex gap-4">
            <button @click="showModal = false" class="flex-grow py-4 rounded-full font-medium text-stone-400">Cancel</button>
            <button @click="saveTask" class="flex-grow py-4 bg-[#826DEE] text-white rounded-full font-medium shadow-lg">Save</button>
          </div>
          <button v-if="editingTask" @click="deleteTask(editingTask.id)" class="w-full py-3 text-red-500 text-sm font-medium hover:underline">Delete Task</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { Bell as BellIcon, Search as SearchIcon, Plus as PlusIcon, Pencil as PencilIcon, Trash as TrashIcon, Play as PlayIcon, Pause as PauseIcon, SkipBack as SkipBackIcon, SkipForward as SkipForwardIcon } from 'lucide-vue-next'
import { ref, computed, onMounted, watch } from 'vue'

const tasks = ref([])
onMounted(() => {
  const saved = localStorage.getItem('my_tasks_v2')
  tasks.value = saved ? JSON.parse(saved) : [
    { id: 1, title: 'Meeting team', status: 'Pending', time: '10:00 AM', team: 'Dev' },
    { id: 2, title: 'Design review', status: 'In Progress', time: '14:00 PM', team: 'UX' }
  ]
})
watch(tasks, (v) => localStorage.setItem('my_tasks_v2', JSON.stringify(v)), { deep: true })

const searchQuery = ref('')
const filterType = ref('All')
const filteredTasks = computed(() => {
  return tasks.value.filter(t => {
    const matchesSearch = t.title.toLowerCase().includes(searchQuery.value.toLowerCase())
    const matchesFilter = filterType.value === 'All' || t.status === filterType.value
    return matchesSearch && matchesFilter
  })
})

const totalProgress = computed(() => {
  if (!tasks.value.length) return 0
  const completed = tasks.value.filter(t => t.status === 'Completed').length
  return Math.round((completed / tasks.value.length) * 100)
})

const showModal = ref(false)
const editingTask = ref(null)
const form = ref({ title: '', status: 'Pending', time: '', team: '' })

const openModal = (task = null) => {
  editingTask.value = task
  form.value = task ? { ...task } : { title: '', status: 'Pending', time: '', team: '' }
  showModal.value = true
}

const saveTask = () => {
  if (editingTask.value) {
    const idx = tasks.value.findIndex(t => t.id === editingTask.value.id)
    tasks.value[idx] = { ...form.value }
  } else {
    tasks.value.push({ id: Date.now(), ...form.value })
  }
  showModal.value = false
}

const deleteTask = (id) => {
  tasks.value = tasks.value.filter(t => t.id !== id)
  showModal.value = false
}

const getStatusClass = (s) => {
  if (s === 'Pending') return 'bg-[#EB4213] text-white'
  if (s === 'In Progress') return 'bg-[#D8F382] text-black'
  return 'bg-stone-200 text-stone-500'
}

// POMODORO
const timeLeft = ref(1500)
const isTimerRunning = ref(false)
let timer = null
const formattedTime = computed(() => {
  const mins = Math.floor(timeLeft.value / 60)
  const secs = timeLeft.value % 60
  return `${mins}:${secs.toString().padStart(2, '0')}`
})
const toggleTimer = () => {
  if (isTimerRunning.value) {
    clearInterval(timer)
  } else {
    timer = setInterval(() => {
      if (timeLeft.value > 0) timeLeft.value--
      else clearInterval(timer)
    }, 1000)
  }
  isTimerRunning.value = !isTimerRunning.value
}

// MÚSICA RELAJANTE
const isPlaying = ref(false)
const songIdx = ref(0)
const songs = [
  { 
    title: 'Lofi Relax', 
    artist: 'Study Session', 
    url: 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3' 
  },
  { 
    title: 'Smooth Jazz', 
    artist: 'Coffee Shop', 
    url: 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-8.mp3' 
  }
]
const currentSong = computed(() => songs[songIdx.value])
let audio = null

const toggleMusic = () => {
  if (!audio) audio = new Audio(currentSong.value.url)
  
  if (isPlaying.value) {
    audio.pause()
  } else {
    audio.src = currentSong.value.url
    audio.play().catch(e => console.log("Esperando interacción..."))
  }
  isPlaying.value = !isPlaying.value
}

const nextSong = () => {
  songIdx.value = (songIdx.value + 1) % songs.length
  if (audio) {
    audio.src = currentSong.value.url
    if (isPlaying.value) audio.play()
  }
}

const prevSong = () => {
  songIdx.value = (songIdx.value - 1 + songs.length) % songs.length
  if (audio) {
    audio.src = currentSong.value.url
    if (isPlaying.value) audio.play()
  }
}
</script>