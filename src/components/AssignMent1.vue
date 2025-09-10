<template>
  <!-- Header -->
  <div class="navbar bg-green-700 shadow-sm px-4">
    <div class="flex">
      <a class="btn btn-ghost text-2xl text-white">HelloZed</a>
    </div>
  </div>

  <!-- Main Section: Clock + Todo -->
  <section class="mt-5 flex flex-col md:flex-row justify-center gap-10 px-4 items-stretch">

    <!-- Clock Section -->
    <div class="grid grid-cols-2 gap-4 h-full w-auto">
      <div class="bg-white rounded-2xl shadow p-6 text-center h-full flex flex-col justify-center">
        <h2 class="font-semibold mb-2 text-xl">Dhaka</h2>
        <div class="text-3xl font-mono" id="clock-dhaka">--:--:--</div>
      </div>
      <div class="bg-white rounded-2xl shadow p-6 text-center h-full flex flex-col justify-center">
        <h2 class="font-semibold mb-2 text-xl">New York</h2>
        <div class="text-3xl font-mono" id="clock-ny">--:--:--</div>
      </div>
      <div class="bg-white rounded-2xl shadow p-6 text-center h-full flex flex-col justify-center">
        <h2 class="font-semibold mb-2 text-xl">London</h2>
        <div class="text-3xl font-mono" id="clock-london">--:--:--</div>
      </div>
      <div class="bg-white rounded-2xl shadow p-6 text-center h-full flex flex-col justify-center">
        <h2 class="font-semibold mb-2 text-xl">Tokyo</h2>
        <div class="text-3xl font-mono" id="clock-tokyo">--:--:--</div>
      </div>
    </div>

    <!-- Todo Section -->
    <div class="bg-white rounded shadow p-6 flex flex-col w-96">
      <div class="flex justify-between items-center mb-4">
        <h1 class="font-bold text-3xl">Tasks</h1>
        <button class="btn bg-green-700 p-2 text-white font-bold" @click="showModal = true">Add New Task</button>
      </div>

      <!-- Modal -->
      <div v-if="showModal" class="fixed inset-0 flex items-center justify-center bg-black bg-opacity-50 z-50">
        <div class="bg-white rounded-2xl p-6 w-96">
          <h3 class="text-lg font-bold">Add New Task</h3>
          <div class="flex flex-col gap-3 mt-3">
            <input v-model="newTaskTitle" class="input w-full border-2 rounded-2xl px-2" placeholder="Task Name" />
            <input v-model="newTaskDesc" class="input w-full border-2 rounded-2xl px-2" placeholder="Short Description" />
          </div>
          <div class="flex justify-between mt-4">
            <button class="btn bg-green-700 p-3 font-semibold text-white" @click="addTask">Add</button>
            <button class="btn bg-gray-400 p-3 font-semibold text-white" @click="showModal = false">Close</button>
          </div>
        </div>
      </div>

      <!-- Task List -->
      <div class="space-y-4 mt-6">
        <div v-for="task in tasks" :key="task.id" class="border border-gray-300 rounded bg-white shadow flex items-start">
          <input type="checkbox" v-model="task.completed" @change="reorderTasks" class="m-4 mt-5">
          <div class="flex-1">
            <div class="flex justify-between items-center px-4 py-3">
              <div class="font-semibold" :class="{ 'line-through text-gray-400': task.completed }">{{ task.title }}</div>
              <div class="flex gap-2">
                <button @click="toggleDropdown(task.id)" class="px-2 py-1 bg-gray-200 rounded hover:bg-gray-300 focus:outline-none">▼</button>
                <button class="px-2 py-1 bg-red-600 text-white rounded hover:bg-red-700">Delete</button>
              </div>
            </div>
            <div class="px-4 py-3" :class="{ hidden: !task.show }" v-html="task.description"></div>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<script>
export default {
  name: "AssignMent1",
  data() {
    return {
      showModal: false,
      newTaskTitle: "",
      newTaskDesc: "",
      tasks: [
        { id: 1, title: "Grocery Shopping", description: "Plan groceries and check discounts.<br>Include fresh fruits, vegetables, dairy.", show: false, completed: false },
        { id: 2, title: "Workout Session", description: "Complete 45-minute cardio and strength training.<br>Track progress.", show: false, completed: false },
        { id: 3, title: "Read Book", description: "Finish next two chapters.<br>Take notes on key ideas.", show: false, completed: false },
        { id: 4, title: "Project Report", description: "Draft report summary.<br>Review formatting and proofread.", show: false, completed: false },
        { id: 5, title: "Call Family", description: "Catch up over phone.<br>Discuss plans and share updates.", show: false, completed: false },
      ]
    };
  },
  methods: {
    toggleDropdown(id) {
      const task = this.tasks.find(t => t.id === id);
      if (task) task.show = !task.show;
    },
    addTask() {
      if (!this.newTaskTitle.trim()) return alert("Task Name cannot be empty!");
      this.tasks.push({
        id: Date.now(),
        title: this.newTaskTitle,
        description: this.newTaskDesc.replace(/\n/g, "<br>"),
        show: false,
        completed: false
      });
      this.newTaskTitle = "";
      this.newTaskDesc = "";
      this.showModal = false;
    },
    reorderTasks() {
      // Move completed tasks to the end
      this.tasks.sort((a, b) => a.completed - b.completed);
    }
  },
  mounted() {
    // Simple client-side clocks
    const timezones = {
      dhaka: "Asia/Dhaka",
      ny: "America/New_York",
      london: "Europe/London",
      tokyo: "Asia/Tokyo"
    };
    const updateClock = () => {
      const now = new Date();
      for (const key in timezones) {
        const el = document.getElementById(`clock-${key}`);
        if (el) {
          el.textContent = now.toLocaleTimeString("en-US", { timeZone: timezones[key], hour12: false });
        }
      }
    };
    updateClock();
    setInterval(updateClock, 1000);
  }
};
</script>
