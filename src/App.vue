<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import pinBoard from "/assets/pin-board.jpg";
import DraggablePostIt from '/component/DraggablePostIt.vue';

const postIts = ref([
  {id: 1, title: 'Güçlü Yönler (Strengths)', body: '', x: 100, y: 50, isEditable: false},
  {id: 2, title: 'Zayıf Yönler (Weaknesses)', body: '', x: 400, y: 50, isEditable: false},
  {id: 3, title: 'Fırsatlar (Opportunities)', body: '', x: 100, y: 300, isEditable: false},
  {id: 4, title: "Tehditler (Threats)", body: '', x: 400, y: 300, isEditable: false},
]);

let nextId = postIts.value.length + 1;
const newPostItTitle = ref('');
const newPostItBody = ref('');
const showAddInput = ref(false);
const boardWidth = ref(0);
const boardHeight = ref(0);
const boardElement = ref(null);

function updateBoardDimensions() {
  if (boardElement.value) {
    boardWidth.value = boardElement.value.offsetWidth;
    boardHeight.value = boardElement.value.offsetHeight;
  }
}

onMounted(() => {
  setTimeout(updateBoardDimensions, 100);
  window.addEventListener('resize', updateBoardDimensions);

  // localStorage yükleme
  try {
    const saved = localStorage.getItem('swotPostIts');
    if (saved) {
      postIts.value = JSON.parse(saved);
      nextId = Math.max(...postIts.value.map(p => p.id), 4) + 1;
    }
  } catch (e) {
    console.error('localStorage yükleme hatası:', e);
  }
});

onUnmounted(() => {
  window.removeEventListener('resize', updateBoardDimensions);
});

function saveToStorage() {
  try {
    localStorage.setItem('swotPostIts', JSON.stringify(postIts.value));
  } catch (e) {
    console.error('localStorage kaydetme hatası:', e);
  }
}

function addNewPostIt() {
  if (newPostItTitle.value.trim() === '') {
    alert('Lütfen bir başlık yazınız.');
    return;
  }

  const newPostIt = {
    id: nextId++,
    title: newPostItTitle.value,
    body: newPostItBody.value,
    x: Math.min(250, boardWidth.value * 0.4),
    y: Math.min(250, boardHeight.value * 0.4),
    isEditable: false,
  };

  postIts.value.push(newPostIt);
  newPostItTitle.value = '';
  newPostItBody.value = '';
  showAddInput.value = false;
  saveToStorage();
}

function deletePostIt(id) {
  if (confirm('Bu post-it\'i silmek istediğinizden emin misiniz?')) {
    if (id <= 4) {
      alert('Başlangıçtaki SWOT başlıkları silinemez.');
      return;
    }
    postIts.value = postIts.value.filter(p => p.id !== id);
    saveToStorage();
  }
}

function updatePostIt(id, newTitle, newBody, x, y) {
  const postIt = postIts.value.find(p => p.id === id);
  if (postIt) {
    postIt.title = newTitle;
    postIt.body = newBody;
    postIt.x = x;
    postIt.y = y;
    saveToStorage();
  }
}

function clearAll() {
  if (confirm('Tüm notları silmek istediğinizden emin misiniz? Bu işlem geri alınamaz!')) {
    postIts.value = postIts.value.filter(p => p.id <= 4);
    postIts.value.forEach(p => {
      if (p.id === 1) { p.title = 'Güçlü Yönler (Strengths)'; p.body = ''; }
      if (p.id === 2) { p.title = 'Zayıf Yönler (Weaknesses)'; p.body = ''; }
      if (p.id === 3) { p.title = 'Fırsatlar (Opportunities)'; p.body = ''; }
      if (p.id === 4) { p.title = "Tehditler (Threats)"; p.body = ''; }
      p.x = [50, 200, 50, 200][p.id - 1];
      p.y = [20, 20, 150, 150][p.id - 1];
    });
    saveToStorage();
  }
}
</script>

<template>
  <!-- Portrait Uyarısı -->
  <div class="fixed inset-0 z-50 bg-white/95 flex flex-col items-center justify-center p-4 text-center md:hidden landscape:hidden">
    <div class="text-4xl mb-4">🔄</div>
    <h2 class="text-2xl font-bold text-gray-800 mb-2">Lütfen Telefonunuzu Yan Çevirin</h2>
    <p class="text-gray-600">SWOT panosunu kullanabilmek için cihazınızı <strong>yatay (landscape)</strong> konuma getirmeniz gerekmektedir.</p>
    <p class="text-sm text-gray-400 mt-4">(Büyük ekranlarda bu uyarı görünmez.)</p>
  </div>

  <main class="w-full min-h-dvh bg-gradient-to-br from-blue-400 to-blue-300 p-2 md:p-4 flex flex-col items-center justify-center portrait:hidden">
    <div class="w-full max-w-7xl flex flex-col h-full">
      <h1 class="text-2xl md:text-3xl lg:text-4xl font-bold text-white mb-2 md:mb-3 drop-shadow-lg text-center flex-shrink-0">
        SWOT Analiz Panosu
      </h1>

      <!-- Kontrol Butonları -->
      <div class="flex flex-wrap gap-1.5 md:gap-2 mb-2 md:mb-3 justify-center flex-shrink-0">
        <button
            @click="showAddInput = !showAddInput"
            class="bg-green-600 hover:bg-green-700 text-white font-bold py-2 px-3 md:px-4 text-sm md:text-base rounded shadow-lg transition-colors"
        >
          ➕ Yeni Post-it
        </button>

        <button
            @click="clearAll"
            class="bg-red-600 hover:bg-red-700 text-white font-bold py-2 px-3 md:px-4 text-sm md:text-base rounded shadow-lg transition-colors"
        >
          🗑️ Temizle
        </button>
      </div>

      <!-- Yeni Post-it Ekleme Formu -->
      <div v-if="showAddInput" class="bg-white p-2 md:p-3 rounded-lg shadow-lg mb-2 md:mb-3 max-w-md mx-auto w-full flex-shrink-0">
        <label class="block text-xs md:text-sm font-medium text-gray-700 mb-2">Yeni Not Ekle:</label>
        <input
            v-model="newPostItTitle"
            type="text"
            placeholder="Post-it Başlığı..."
            class="w-full px-3 py-2 mb-2 border border-gray-300 rounded-md shadow-sm text-sm focus:outline-none focus:ring-green-500 focus:border-green-500"
        />
        <textarea
            v-model="newPostItBody"
            placeholder="Post-it İçeriği (isteğe bağlı)..."
            class="w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm text-sm focus:outline-none focus:ring-green-500 focus:border-green-500 resize-none h-20"
        ></textarea>
        <div class="flex gap-2 mt-3">
          <button
              @click="addNewPostIt"
              class="bg-green-600 hover:bg-green-700 text-white font-bold py-1 px-3 rounded text-sm transition-colors"
          >
            Ekle
          </button>
          <button
              @click="showAddInput = false"
              class="bg-gray-400 hover:bg-gray-500 text-white font-bold py-1 px-3 rounded text-sm transition-colors"
          >
            İptal
          </button>
        </div>
      </div>

      <!-- SWOT Panosu -->
      <div ref="boardElement" class="relative w-full bg-white rounded-lg shadow-2xl overflow-hidden border-4 border-gray-700 mx-auto"
           style="aspect-ratio: 16 / 9">
        <img :src="pinBoard" alt="SWOT Analiz Panosu" class="absolute inset-0 w-full h-full">

        <DraggablePostIt
            v-for="postItData in postIts"
            :key="postItData.id"
            :id="postItData.id"
            :initialX="postItData.x"
            :initialY="postItData.y"
            :title="postItData.title"
            :body="postItData.body"
            :boardWidth="boardWidth"
            :boardHeight="boardHeight"
            @delete="deletePostIt"
            @update="updatePostIt"
        />
      </div>
    </div>
  </main>
</template>
