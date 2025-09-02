<script setup>
defineProps(["car"]);
</script>

<template>
  <div class="p-6 border-2 border-gray-300 rounded-xl shadow-xl">
    <div class="mb-6">
      <NuxtImg
        class="bg-cover bg-no-repeat"
        :src="car.car_images[0].image_url"
        width="332"
        height="332"
      />
    </div>
    <div class="mb-6">
      <h3 class="mb-2 text-xl font-bold text-black">
        {{ car.brands.name }} {{ car.models.name }}
      </h3>
      <p class="text-gray-400 text-base">
        {{ car.engine_volume }} * {{ car.fuel_type }} *
        {{ car.transmission_type }}
      </p>
    </div>
    <div class="flex justify-between mb-6">
      <h4 class="text-gray-700">Цена за месяц</h4>
      <span class="text-orange-600 text-xl font-bold"
        >{{ new Intl.NumberFormat("ru-RU").format(car.price_per_day) }} ₸</span
      >
    </div>
    <div class="h-[1px] w-full mb-6 bg-gray-300"></div>
    <div class="flex justify-between gap-2 w-full mb-6">
      <div>
        <NuxtImg src="/icon/seat.svg" width="32" height="32" />
        <span>{{ car.seats_count }} мест</span>
      </div>
      <div>
        <NuxtImg src="/icon/briefcase.svg" width="32" height="32" />
        <span>{{ car.luggage_volume_l }} л</span>
      </div>
      <div>
        <NuxtImg src="/icon/fuel.svg" width="32" height="32" />
        <span>{{ car.fuel_consumption_l_per_100km }}.0 /100 км</span>
      </div>
    </div>
    <button
      class="text-center text-white bg-orange-500 py-3 w-full rounded-xl cursor-pointer"
    >
      Подробнее
    </button>
  </div>
</template>
