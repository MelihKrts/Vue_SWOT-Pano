<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';
import postIt from "/assets/post-it.png";

const props = defineProps({
  id: { type: Number, required: true },
  initialX: { type: Number, default: 50 },
  initialY: { type: Number, default: 50 },
  title: { type: String, required: true },
  body: { type: String, default: '' },
  boardWidth: { type: Number, default: 800 },
  boardHeight: { type: Number, default: 600 },
});

const emit = defineEmits(['delete', 'update']);

const x = ref(props.initialX);
const y = ref(props.initialY);
const isDragging = ref(false);
const isEditing = ref(false);
const editTitle = ref(props.title);
const editBody = ref(props.body);
const windowWidth = ref(0);

const isHeader = computed(() => props.id <= 4);

const postItWidth = computed(() => {
  if (windowWidth.value < 640) return 140; // sm
  if (windowWidth.value < 1024) return 160; // md
  return 192; // lg (w-48)
});

const postItHeight = computed(() => {
  if (windowWidth.value < 640) return 140;
  if (windowWidth.value < 1024) return 160;
  return 192;
});

let initialMouseX = 0;
let initialMouseY = 0;

function updateWindowWidth() {
  windowWidth.value = window.innerWidth;
}

function dragStart(event) {
  if (isEditing.value) return;
  isDragging.value = true;
  const clientX = event.touches ? event.touches[0].clientX : event.clientX;
  const clientY = event.touches ? event.touches[0].clientY : event.clientY;
  initialMouseX = clientX;
  initialMouseY = clientY;
}

function dragMove(event) {
  if (!isDragging.value) return;
  if (event.cancelable) {
    event.preventDefault();
  }
  const clientX = event.touches ? event.touches[0].clientX : event.clientX;
  const clientY = event.touches ? event.touches[0].clientY : event.clientY;
  const dx = clientX - initialMouseX;
  const dy = clientY - initialMouseY;

  x.value = Math.max(0, Math.min(x.value + dx, props.boardWidth - postItWidth.value));
  y.value = Math.max(0, Math.min(y.value + dy, props.boardHeight - postItHeight.value));

  initialMouseX = clientX;
  initialMouseY = clientY;
}

function dragEnd() {
  if (!isDragging.value) return;
  isDragging.value = false;
  emit('update', props.id, editTitle.value, editBody.value, x.value, y.value);
}

function startEditing() {
  if (isHeader.value) return;
  isEditing.value = true;
  editTitle.value = props.title;
  editBody.value = props.body;
}

function saveEdit() {
  isEditing.value = false;
  emit('update', props.id, editTitle.value, editBody.value, x.value, y.value);
}

function cancelEdit() {
  isEditing.value = false;
  editTitle.value = props.title;
  editBody.value = props.body;
}

function deleteThis() {
  emit('delete', props.id);
}

onMounted(() => {
  updateWindowWidth();
  window.addEventListener('resize', updateWindowWidth);
  document.addEventListener('mousemove', dragMove);
  document.addEventListener('mouseup', dragEnd);
  document.addEventListener('touchmove', dragMove, { passive: false });
  document.addEventListener('touchend', dragEnd);
});

onUnmounted(() => {
  window.removeEventListener('resize', updateWindowWidth);
  document.removeEventListener('mousemove', dragMove);
  document.removeEventListener('mouseup', dragEnd);
  document.removeEventListener('touchmove', dragMove);
  document.removeEventListener('touchend', dragEnd);
});
</script>

<template>
  <div
      class="draggable-post-it absolute transition-shadow  cursor-move"
      :class="{
          'scale-105 z-20 ': isDragging,
          'z-10 hover:z-15': !isDragging,
      }"
      :style="{
          top: `${y}px`,
          left: `${x}px`,
          width: `${postItWidth}px`,
          height: `${postItHeight}px`
      }"
      @mousedown.stop="dragStart"
      @touchstart.stop="dragStart"
  >
    <img :src="postIt" alt="Post-it" class="w-full h-full object-contain pointer-events-none">

    <div class="absolute inset-0 flex flex-col p-2 sm:p-3 md:p-4">
      <!-- Görüntüleme Modu -->
      <div v-if="!isEditing" class="flex-1 flex flex-col">
        <!-- Header Post-it'ler -->
        <h2
            v-if="isHeader"
            class="text-sm sm:text-base md:text-lg lg:text-xl font-extrabold text-gray-800 text-center break-words flex items-center justify-center leading-tight mt-6 sm:mt-8 md:mt-10"
        >
          {{ title }}
        </h2>

        <!-- Normal Post-it'ler -->
        <template v-else>
          <h3 class="font-bold text-sm sm:text-base md:text-base break-words mb-0.5 sm:mb-1 text-center line-clamp-2 leading-snug mt-5 sm:mt-6 md:mt-7">
            {{ title }}
          </h3>
          <p class="text-lg sm:text-sm md:text-sm lg:text-lg px-2 break-words flex-1 overflow-auto line-clamp-5 leading-relaxed">
            {{ body }}
          </p>
        </template>

        <!-- Düzenle/Sil Butonları -->
        <div class="flex gap-1 justify-center mt-auto" :class="{ 'justify-center': isHeader }">
          <button
              v-if="!isHeader"
              @click.stop="startEditing"
              title="Düzenle"
              class="text-xs bg-blue-400 hover:bg-blue-500 text-white px-1.5 sm:px-2 py-1 rounded transition-colors flex-shrink-0"
          >
            ✏️
          </button>
          <button
              @click.stop="deleteThis"
              title="Sil"
              class="text-xs bg-red-400 hover:bg-red-500 text-white px-1.5 sm:px-2 py-1 rounded transition-colors flex-shrink-0"
          >
            🗑️
          </button>
        </div>
      </div>

      <!-- Düzenleme Modu -->
      <div v-else class="flex-1 flex flex-col mt-6 sm:mt-8">
        <input
            v-model="editTitle"
            @click.stop
            @keydown.stop
            type="text"
            placeholder="Başlık..."
            class="w-full text-xs sm:text-sm p-2 border-b border-gray-400 rounded-t resize-none focus:outline-none focus:ring-1 focus:ring-blue-500 mb-2"
        />
        <textarea
            v-model="editBody"
            @click.stop
            @keydown.stop
            placeholder="İçerik..."
            class="flex-1 text-xs sm:text-sm md:text-sm p-2 border border-gray-400 rounded-b resize-none focus:outline-none focus:ring-2 focus:ring-blue-500 overflow-auto"
        />
        <div class="flex gap-1 justify-end mt-2 flex-shrink-0">
          <button
              @click.stop="saveEdit"
              class="text-xs bg-green-400 hover:bg-green-500 text-white px-1.5 py-0.5 rounded transition-colors"
          >
            ✓
          </button>
          <button
              @click.stop="cancelEdit"
              class="text-xs bg-gray-400 hover:bg-gray-500 text-white px-1.5 py-0.5 rounded transition-colors"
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

/* Metin sınırlandırması */
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.line-clamp-4 {
  display: -webkit-box;
  -webkit-line-clamp: 4;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
</style>