<script>
import { portfolios } from "@/data/portfolioData";

export default {
  name: "PortfolioSummary",
  data() {
    return { portfolios }
  },
  computed: {
    preview() {
      return this.portfolios.slice(0, 3)
    }
  }
}
</script>

<template>
  <section class="container mx-auto p-6 bg-white text-[#212529] rounded-2xl shadow-sm">
    <h2 class="text-2xl font-bold mb-6 text-center md:text-left">
      Portofolio
    </h2>

    <div class="grid gap-6 md:grid-cols-3">
      <article 
        v-for="item in preview" 
        :key="item.id"
        class="bg-white border border-gray-200 rounded-xl hover:bg-[#F8F9FA] transition overflow-hidden shadow-sm"
      >
        <router-link :to="`/portfolio/${item.slug}`" class="block">
          <img 
            :src="'/img/portfolio-' + item.imageUrl + '.png'" 
            alt="" 
            class="w-full h-40 object-cover"
          >
          <div class="p-4">
            <h3 class="text-md font-semibold text-[#007BFF] mb-2 hover:text-[#3E92CC]">
              {{ item.title }}
            </h3>
            <p class="text-sm text-[#495057] paraf">{{ item.desc }}</p>
          </div>
        </router-link>
      </article>
    </div>

    <div class="mt-6 text-center">
      <router-link 
        to="/portfolio" 
        class="text-[#007BFF] underline hover:text-[#3E92CC]"
      >
        Lihat semua portofolio →
      </router-link>
    </div>
  </section>
</template>
