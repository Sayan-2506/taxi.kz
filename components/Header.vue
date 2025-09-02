<script setup>
const isOpen = ref(false);
// Инициализируем currentLang из текущей локали
const currentLang = ref();

const languages = [
  { code: "RU", name: "Русский", flag: "🇷🇺" },
  { code: "EN", name: "English", flag: "🇺🇸" },
  { code: "KK", name: "Қазақша", flag: "🇰🇿" },
];

// Вычисляемое свойство для текущего языка
const currentLanguage = computed(() => {
  return (
    languages.find((lang) => lang.code === currentLang.value) || languages[0]
  );
});

const toggle = () => {
  isOpen.value = !isOpen.value;
};

const select = (code) => {
  currentLang.value = code;
  isOpen.value = false;
};
</script>

<template>
  <header class="w-full">
    <!-- Верхняя полоса (только десктоп) -->
    <div class="block bg-gray-300/30">
      <div class="container">
        <div class="flex items-center justify-between h-10 text-xs">
          <!-- Левая часть - адрес -->
          <div class="flex items-center space-x-1">
            <NuxtImg src="/icon/map-marker.svg" width="20" alt="map" />
            <span class="text-gray-600"
              >Астана, ул.Кабанбай батыра 6/1 , 17 этаж</span
            >
          </div>

          <!-- Правая часть - настройки -->
          <div class="flex items-center space-x-6">
            <!-- Язык -->
            <div class="flex items-center space-x-1 relative">
              <!-- Кнопка -->
              <button
                @click="toggle"
                class="flex items-end space-x-1 text-gray-700 cursor-pointer"
              >
                <!-- Показываем флаг текущего языка -->
                <span class="text-sm mr-1">{{ currentLanguage.flag }}</span>
                <span style="line-height: normal" class="font-bold">{{
                  currentLanguage.code
                }}</span>
                <NuxtImg
                  width="18"
                  src="/icon/down-icon.svg"
                  class="text-gray-500 transform transition-transform duration-200"
                  :class="{ 'rotate-180': isOpen }"
                />
              </button>

              <!-- Выпадающее меню -->
              <div
                v-show="isOpen"
                class="absolute top-full right-0 mt-1 w-40 bg-white rounded-lg shadow-lg border border-gray-200 py-1 z-50"
              >
                <button
                  v-for="lang in languages"
                  :key="lang.code"
                  @click="select(lang.code)"
                  class="w-full px-4 py-2 text-left text-sm hover:bg-gray-50 transition-colors flex items-center space-x-3 cursor-pointer"
                  :class="
                    currentLang === lang.code
                      ? 'bg-red-50 text-red-600 font-medium'
                      : 'text-gray-700'
                  "
                >
                  <span class="text-base">{{ lang.flag }}</span>
                  <div class="flex flex-col">
                    <span class="font-medium">{{ lang.code }}</span>
                    <span class="text-xs text-gray-500 font-bold">{{
                      lang.name
                    }}</span>
                  </div>
                  <svg
                    v-if="currentLang === lang.code"
                    class="w-4 h-4 text-red-500 ml-auto"
                    fill="currentColor"
                    viewBox="0 0 20 20"
                  >
                    <path
                      fill-rule="evenodd"
                      d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
                      clip-rule="evenodd"
                    />
                  </svg>
                </button>
              </div>

              <!-- Overlay -->
              <div
                v-if="isOpen"
                @click="isOpen = false"
                class="fixed inset-0 z-40"
              ></div>
            </div>

            <!-- Кнопка работы -->
            <NuxtLink to="/careers">
              <button
                style="background-color: #f0d6ca"
                class="cursor-pointer font-helvetica font-bold text-orange-600 text-sm px-3 py-1 rounded shadow"
              >
                Работа в Taxi.kz
              </button>
            </NuxtLink>
          </div>
        </div>
      </div>
    </div>

    <!-- Основная навигация -->
    <div class="bg-black">
      <div class="container">
        <div class="flex items-center justify-between h-16">
          <!-- Логотип (десктоп) -->
          <div class="flex items-center">
            <NuxtLink to="/">
              <NuxtImg src="/logo.svg" alt="Taxi.kz" class="h-6" />
            </NuxtLink>
          </div>

          <!-- Навигация (десктоп) -->
          <nav
            class="flex items-center space-x-5 2xl:space-x-8 ml-12 font-bold"
          >
            <a
              href="/"
              class="text-gray-300 hover:text-white text-sm transition-colors"
            >
              Аренда авто
            </a>
            <a
              href="/"
              class="text-gray-300 hover:text-white text-sm transition-colors"
            >
              Инвестиции
            </a>
            <a
              href="/"
              class="text-gray-300 hover:text-white text-sm transition-colors"
            >
              Автопарки
            </a>
            <a
              href="#franchise"
              class="text-gray-300 hover:text-white text-sm transition-colors"
            >
              Франшиза
            </a>
          </nav>

          <!-- Кнопка консультации (десктоп) -->
          <div class="hidden lg:block ml-2">
            <a
              href="#"
              target="_blank"
              rel="noopener noreferrer"
              class="block text-center font-bold cursor-pointer bg-orange-500 text-white px-4 py-2 rounded-lg text-sm"
            >
              <div class="flex gap-1">
                <NuxtImg src="/icon/phone.svg" width="20" />
                Связаться с нами
              </div>
            </a>
          </div>
        </div>
      </div>
    </div>
  </header>
</template>
