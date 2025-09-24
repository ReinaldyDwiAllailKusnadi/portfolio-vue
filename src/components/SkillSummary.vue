<template>
  <section class="container mx-auto p-6 bg-white text-[#212529] rounded-2xl shadow-sm">
    <h2 class="text-2xl font-bold mb-6 text-center md:text-left">Skill</h2>

    <!-- Grid skill singkat -->
    <div class="grid grid-cols-2 gap-4 md:grid-cols-3 lg:grid-cols-6">
      <div 
        v-for="item in tech.slice(0,6)" 
        :key="item.id"
        class="flex flex-col items-center bg-white border border-gray-200 rounded-xl p-4 hover:bg-[#F8F9FA] transition shadow-sm"
      >
        <img 
          :src="item.imageUrl" 
          :alt="item.name" 
          class="w-12 h-12 object-contain mb-2"
        >
        <span class="text-sm font-semibold text-[#007BFF] hover:text-[#3E92CC]">
          {{ item.name }}
        </span>
        <span class="text-xs text-[#495057]">{{ item.status }}</span>
      </div>
    </div>

    <!-- Tombol lihat lebih banyak -->
    <div class="mt-6 text-center">
      <router-link 
        to="/about" 
        class="text-[#007BFF] underline hover:text-[#3E92CC]"
      >
        Lihat semua skill →
      </router-link>
    </div>
  </section>
</template>

<script>
export default {
  name: "SkillSummary",
  data() {
    return {
      tech: [
        {
          id: 1,
          name: "HTML",
          imageUrl: "https://cdn-icons-png.flaticon.com/512/1051/1051277.png",
          status: "Advanced"
        },
        {
          id: 2,
          name: "CSS",
          imageUrl: "https://cdn-icons-png.flaticon.com/512/732/732190.png",
          status: "Advanced"
        },
        {
          id: 3,
          name: "PHP",
          imageUrl: "https://cdn.iconscout.com/icon/free/png-256/free-php-2038871-1720084.png",
          status: "Advanced"
        },
        {
          id: 4,
          name: "Javascript",
          imageUrl: "https://cdn.icon-icons.com/icons2/2415/PNG/512/javascript_original_logo_icon_146455.png",
          status: "Advance"
        },
        {
          id: 5,
          name: "Laravel",
          imageUrl: "https://cdn.worldvectorlogo.com/logos/laravel-2.svg",
          status: "Advance"
        },
        {
          id: 6,
          name: "VueJS",
          imageUrl: "https://cdn.iconscout.com/icon/free/png-256/free-vue-282497.png?f=webp",
          status: "Intermediate"
        },
        {
          id: 7,
          name: "Tailwind",
          imageUrl: "https://upload.wikimedia.org/wikipedia/commons/d/d5/Tailwind_CSS_Logo.svg",
          status: "Advance"
        }
      ]
    }
  }
}
</script>
