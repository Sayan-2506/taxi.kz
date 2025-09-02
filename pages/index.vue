<script setup>
import {
  Select,
  SelectContent,
  SelectGroup,
  SelectItem,
  SelectLabel,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";

const selectCity = ref("");
const selectBrand = ref("");
const selectModel = ref("");

const { $supabase } = useNuxtApp();
const cars = ref([]);
const carCities = ref([]);
const carBrands = ref([]);
const carModels = ref([]);

async function getCarsCities() {
  const { data, error } = await $supabase.from("cities").select("name");

  if (error) {
    console.error("Ошибка при получении данных:", error);
    return;
  }

  carCities.value = data;
}

async function getCarsBrands() {
  const { data, error } = await $supabase.from("brands").select("name");

  if (error) {
    console.error("Ошибка при получении данных:", error);
    return;
  }

  carBrands.value = data;
}

async function getCarsModels() {
  const { data, error } = await $supabase.from("models").select("name");

  if (error) {
    console.error("Ошибка при получении данных:", error);
    return;
  }

  carModels.value = data;
}

onMounted(async () => {
  await getCarsCities();
  await getCarsBrands();
  await getCarsModels();

  if (carBrands.value.length > 0) {
    console.log(carBrands.value);
  }
});

watch([selectCity, selectBrand, selectModel], async (newValue) => {
  const selectCity = newValue[0];
  const selectedBrand = newValue[1];
  const selectModel = newValue[2];
  console.log(selectModel);

  if ((!selectCity, selectedBrand, selectModel)) {
    return;
  }

  const { data, error } = await $supabase
    .from("cars")
    .select(
      "*, car_images(image_url, alt_text, is_primary), cities(name), brands!inner(name), models(name)"
    )
    .in("cities.name", [selectCity])
    .in("brands.name", [selectedBrand])
    .in("models.name", [selectModel]);

  if (error) {
    console.error("Ошибка при получении данных:", error);
    return;
  }

  console.log(data);

  const processedCars = data.map((car) => {
    const primaryImage = car.car_images.find((img) => img.is_primary);

    return {
      ...car,
      image: primaryImage,
    };
  });

  cars.value = processedCars;
});
</script>

<template>
  <div>
    <div
      class="pt-[116px] h-screen bg-[url('/main-bg.jpg')] bg-cover bg-center bg-no-repeat"
    >
      <div class="container">
        <div class="flex flex-col justify-center items-center">
          <div class="text-center mb-10">
            <h1 class="text-4xl font-bold text-white mb-4">
              Аренда авто на долгий срок
            </h1>
            <p class="text-gray-400 font-regular">
              Более 100 автомобилей от проверенных партнеров в крупнейших
              городах Казахстана.
            </p>
          </div>
          <div
            class="flex items-center gap-4 max-w-[1100px] w-full bg-white h-[124px] rounded-4xl p-7.5"
          >
            <!-- Блок с селектами -->
            <div class="flex flex-1 justify-between items-center gap-4">
              <Select v-model="selectCity" class="flex-1">
                <SelectTrigger label="Город" class="w-full pt-8">
                  <SelectValue placeholder="Где искать" />
                </SelectTrigger>
                <SelectContent>
                  <SelectGroup>
                    <SelectLabel class="text-gray-400"
                      >Выберите город</SelectLabel
                    >
                    <SelectItem
                      v-for="city in carCities"
                      :key="city.name"
                      :value="city.name"
                      >{{ city.name }}</SelectItem
                    >
                  </SelectGroup>
                </SelectContent>
              </Select>

              <Select v-model="selectBrand" class="flex-1">
                <SelectTrigger label="Марка" class="w-full pt-8">
                  <SelectValue placeholder="Выберите марку" />
                </SelectTrigger>
                <SelectContent>
                  <SelectGroup>
                    <SelectLabel class="text-gray-400"
                      >Выберите бренд</SelectLabel
                    >
                    <SelectItem
                      v-for="brand in carBrands"
                      :key="brand.name"
                      :value="brand.name"
                      >{{ brand.name }}</SelectItem
                    >
                  </SelectGroup>
                </SelectContent>
              </Select>

              <Select v-model="selectModel" class="flex-1">
                <SelectTrigger label="Модель" class="w-full pt-8">
                  <SelectValue placeholder="Выберите модель" />
                </SelectTrigger>
                <SelectContent>
                  <SelectGroup>
                    <SelectLabel class="text-gray-400"
                      >Выберите модель</SelectLabel
                    >
                    <SelectItem
                      v-for="model in carModels"
                      :key="model.name"
                      :value="model.name"
                      >{{ model.name }}</SelectItem
                    >
                  </SelectGroup>
                </SelectContent>
              </Select>
            </div>
            <!-- Кнопка справа -->
            <button
              class="h-13 w-14 bg-orange-500 flex items-center justify-center rounded-xl cursor-pointer"
            >
              <NuxtImg src="/icon/look.svg" width="20" />
            </button>
          </div>
        </div>
      </div>
    </div>

    <section class="pt-12">
      <div class="container">
        <div class="flex gap-2 justify-center items-center mb-6">
          <NuxtImg src="/icon/trend.svg" width="28" height="28" />
          <h2 class="black text-center text-3xl font-bold">
            Найдено 1 692 объявлений
          </h2>
        </div>
        <div class="grid grid-cols-4 gap-5">
          <Cars />
        </div>
      </div>
    </section>
  </div>
</template>
