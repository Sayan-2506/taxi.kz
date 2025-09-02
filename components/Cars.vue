<script setup>
const { $supabase } = useNuxtApp();
const cars = ref([]);

async function getCarsWithImages() {
  const { data, error } = await $supabase
    .from("cars")
    .select(
      "*, car_images(image_url, alt_text, is_primary), brands(name), models(name)"
    )
    .gte("price_per_day", 150000)
    .lte("price_per_day", 300000); // Исправленная строка

  if (error) {
    console.error("Ошибка при получении данных:", error);
    return;
  }

  const processedCars = data.map((car) => {
    const primaryImage = car.car_images.find((img) => img.is_primary);

    return {
      ...car,
      image: primaryImage,
    };
  });

  cars.value = processedCars;
}

onMounted(async () => {
  await getCarsWithImages();
  if (cars.value.length > 0) {
    // console.log(cars.value[0]);
  }
});
</script>

<template>
  <Cart v-for="car in cars" :car="car" :key="car.title" />
</template>
