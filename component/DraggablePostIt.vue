<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import postIt from "/assets/post-it.png";

const props = defineProps({
  id: { type: Number, required: true },
  initialX: { type: Number, default: 50 },
  initialY: { type: Number, default: 50 },
  content: { type: String, required: true }
});

const emit = defineEmits(['delete', 'update']);

const x = ref(props.initialX);
const y = ref(props.initialY);
const isDragging = ref(false);
const isEditing = ref(false);
const editContent = ref(props.content);
let initialMouseX = 0;
let initialMouseY = 0;
let dragTimer = null;

function dragStart(event) {
  if (isEditing.value) return;

  isDragging.value = true;
  initialMouseX = event.clientX;
  initialMouseY = event.clientY;
}

function dragMove(event) {
  if (!isDragging.value) return;

  const dx = event.clientX - initialMouseX;
  const dy = event.clientY - initialMouseY;

  x.value += dx;
  y.value += dy;

  initialMouseX = event.clientX;
  initialMouseY = event.clientY;
}

function dragEnd() {
  isDragging.value = false;
  emit('update', props.id, editContent.value, x.value, y.value);
}

function startEditing() {
  isEditing.value = true;
  editContent.value = props.content;
}

function saveEdit() {
  isEditing.value = false;
  emit('update', props.id, editContent.value, x.value, y.value);
}

function cancelEdit() {
  isEditing.value = false;
  editContent.value = props.content;
}

function deleteThis() {
  emit('delete', props.id);
}

onMounted(() => {
  document.addEventListener('mousemove', dragMove);
  document.addEventListener('mouseup', dragEnd);
  document.addEventListener('touchmove', dragMove);
  document.addEventListener('touchend', dragEnd);
});

onUnmounted(() => {
  document.removeEventListener('mousemove', dragMove);
  document.removeEventListener('mouseup', dragEnd);
  document.removeEventListener('touchmove', dragMove);
  document.removeEventListener('touchend', dragEnd);
});
</script>

<template>
  <div
      class="draggable-post-it absolute w-48 h-48 cursor-move transition-shadow duration-150"
      :class="{ 'shadow-2xl scale-105 z-20': isDragging, 'z-10': !isDragging }"
      :style="{ top: `${y}px`, left: `${x}px` }"
      @mousedown="dragStart"
      @touchstart="dragStart"
  >
    <img :src="postIt" alt="Post-it" class="w-full h-full object-contain pointer-events-none">

    <div class="absolute inset-0 p-3 flex flex-col">
      <div v-if="!isEditing" class="flex-1 flex flex-col">
        <p class="font-bold text-sm pt-6 flex-1 break-words">{{ content }}</p>
        <div class="flex gap-1 justify-end mt-auto">
          <button
              @click.stop="startEditing"
              title="Düzenle"
              class="text-xs bg-blue-400 hover:bg-blue-500 text-white px-2 py-1 rounded transition-colors"
          >
            ✏️
          </button>
          <button
              @click.stop="deleteThis"
              title="Sil"
              class="text-xs bg-red-400 hover:bg-red-500 text-white px-2 py-1 rounded transition-colors"
          >
            🗑️
          </button>
        </div>
      </div>

      <!-- Düzenleme Modu -->
      <div v-else class="flex-1 flex flex-col">
        <textarea
            v-model="editContent"
            @click.stop
            @keydown.stop
            class="flex-1 text-xs p-1 border border-gray-400 rounded resize-none focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
        <div class="flex gap-1 justify-end mt-2">
          <button
              @click.stop="saveEdit"
              class="text-xs bg-green-400 hover:bg-green-500 text-white px-2 py-1 rounded transition-colors"
          >
            ✓
          </button>
          <button
              @click.stop="cancelEdit"
              class="text-xs bg-gray-400 hover:bg-gray-500 text-white px-2 py-1 rounded transition-colors"
          >
            ✕
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.draggable-post-it img {
  pointer-events: none;
}
</style>