<script setup>
import { ref, onMounted } from 'vue';
import pinBoard from "/assets/pin-board.jpg";
import DraggablePostIt from '/component/DraggablePostIt.vue';

const postIts = ref([
  {id: 1, content: 'Güçlü Yönler (Strengths)', x: 100, y: 50, isEditable: false},
  {id: 2, content: 'Zayıf Yönler (Weaknesses)', x: 400, y: 50, isEditable: false},
  {id: 3, content: 'Fırsatlar (Opportunities)', x: 100, y: 300, isEditable: false},
  {id: 4, content: "Tehditler (Threats)", x: 400, y: 300, isEditable: false},
]);

let nextId = postIts.value.length + 1;
const newPostItContent = ref('');
const showAddInput = ref(false);

onMounted(() => {
  const saved = localStorage.getItem('swotPostIts');
  if (saved) {
    try {
      postIts.value = JSON.parse(saved);
      nextId = Math.max(...postIts.value.map(p => p.id)) + 1;
    } catch (e) {
      console.error('LocalStorage yükleme hatası:', e);
    }
  }
});

function saveToLocalStorage() {
  localStorage.setItem('swotPostIts', JSON.stringify(postIts.value));
}

function addNewPostIt() {
  if (newPostItContent.value.trim() === '') {
    alert('Lütfen bir not yazınız');
    return;
  }

  const newPostIt = {
    id: nextId++,
    content: newPostItContent.value,
    x: 250 + (nextId * 10) % 50,
    y: 250 + (nextId * 10) % 50,
    isEditable: false,
  };

  postIts.value.push(newPostIt);
  newPostItContent.value = '';
  showAddInput.value = false;
  saveToLocalStorage();
}

function deletePostIt(id) {
  if (confirm('Bu post-it\'i silmek istediğinizden emin misiniz?')) {
    postIts.value = postIts.value.filter(p => p.id !== id);
    saveToLocalStorage();
  }
}

function updatePostIt(id, newContent, x, y) {
  const postIt = postIts.value.find(p => p.id === id);
  if (postIt) {
    postIt.content = newContent;
    postIt.x = x;
    postIt.y = y;
    saveToLocalStorage();
  }
}

function clearAll() {
  if (confirm('Tüm notları silmek istediğinizden emin misiniz? Bu işlem geri alınamaz!')) {
    postIts.value = postIts.value.filter(p => p.id <= 4); // Başlangıç 4 adet kal
    postIts.value.forEach(p => {
      p.content = '';
      p.x = [100, 400, 100, 400][p.id - 1];
      p.y = [50, 50, 300, 300][p.id - 1];
    });
    saveToLocalStorage();
  }
}

function exportData() {
  const dataStr = JSON.stringify(postIts.value, null, 2);
  const dataBlob = new Blob([dataStr], { type: 'application/json' });
  const url = URL.createObjectURL(dataBlob);
  const link = document.createElement('a');
  link.href = url;
  link.download = 'swot-analiz.json';
  link.click();
}
</script>

<template>
  <main class="w-full min-h-dvh bg-gradient-to-br from-blue-400 to-blue-300 p-8">
    <div class="max-w-7xl mx-auto">
      <h1 class="text-4xl font-bold text-white mb-6 drop-shadow-lg">SWOT Analiz Panosu</h1>

      <div class="flex flex-wrap gap-3 mb-6">
        <button
            @click="showAddInput = !showAddInput"
            class="bg-green-600 hover:bg-green-700 text-white font-bold py-2 px-4 rounded shadow-lg transition-colors"
        >
          ➕ Yeni Post-it Ekle
        </button>

        <button
            @click="clearAll"
            class="bg-red-600 hover:bg-red-700 text-white font-bold py-2 px-4 rounded shadow-lg transition-colors"
        >
          🗑️ Tümünü Temizle
        </button>

        <button
            @click="exportData"
            class="bg-blue-600 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded shadow-lg transition-colors"
        >
          💾 Dışa Aktar
        </button>
      </div>

      <div v-if="showAddInput" class="bg-white p-4 rounded-lg shadow-lg mb-6 max-w-md">
        <label class="block text-sm font-medium text-gray-700 mb-2">Yeni Not Ekle:</label>
        <input
            v-model="newPostItContent"
            type="text"
            placeholder="Post-it içeriğini yazınız..."
            @keyup.enter="addNewPostIt"
            class="w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-green-500 focus:border-green-500"
        />
        <div class="flex gap-2 mt-3">
          <button
              @click="addNewPostIt"
              class="bg-green-600 hover:bg-green-700 text-white font-bold py-1 px-3 rounded transition-colors"
          >
            Ekle
          </button>
          <button
              @click="showAddInput = false"
              class="bg-gray-400 hover:bg-gray-500 text-white font-bold py-1 px-3 rounded transition-colors"
          >
            İptal
          </button>
        </div>
      </div>

      <div class="relative inline-block border-4 border-gray-700 shadow-2xl rounded-lg overflow-hidden">
        <img :src="pinBoard" alt="SWOT Analiz Panosu" class="max-w-full h-auto">

        <DraggablePostIt
            v-for="postItData in postIts"
            :key="postItData.id"
            :id="postItData.id"
            :initialX="postItData.x"
            :initialY="postItData.y"
            :content="postItData.content"
            @delete="deletePostIt"
            @update="updatePostIt"
        />
      </div>
    </div>
  </main>
</template>