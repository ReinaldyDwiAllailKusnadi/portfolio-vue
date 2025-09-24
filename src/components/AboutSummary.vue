<template>
  <section class="container mx-auto p-6 bg-white text-[#212529] rounded-2xl shadow-sm">
    <h2 class="text-2xl font-bold mb-6 text-center md:text-left text-[#212529]">
      Tentang Saya
    </h2>

    <div class="flex flex-col md:flex-row items-center md:items-start gap-6">
      <div class="flex-shrink-0">
        <img 
          class="w-40 h-40 rounded-full border-4 border-[#007BFF] object-cover shadow-md"
          :src="profilePicture"
          alt="Foto Profil"
        >
      </div>

      <div class="md:w-2/3 text-center md:text-left">
        <p class="text-gray-700 mb-4">
          Hi, saya <span class="text-[#007BFF] font-semibold">Reinaldy</span>, 
          seorang web developer dari Banyumas. 
          Saya sudah berpengalaman sekitar 2 tahun di bidang back-end development. 
          Buat saya, bikin program itu bukan sekadar pekerjaan, tapi juga seni.
        </p>
        <p class="text-gray-600 hidden md:block">
          Misi saya adalah menciptakan website yang fungsional, user-friendly, dan tetap estetik.  
          Kalau kamu butuh partner buat bikin proyek digital, yuk ngobrol!
        </p>
        <router-link 
          to="/about" 
          class="mt-4 inline-block text-[#007BFF] underline hover:text-[#3E92CC]"
        >
          Baca selengkapnya →
        </router-link>
      </div>
    </div>
  </section>
</template>

<script>
import myProfilePic from '@/assets/foto-profil.png'; // 1. Impor gambar

export default {
  name: "AboutSummary",
  data() { // 2. Tambahkan data
    return {
      profilePicture: myProfilePic
    }
  }
};
</script>
