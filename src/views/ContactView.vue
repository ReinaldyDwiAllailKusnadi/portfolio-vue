<template>
  <div
    class="bg-white px-5 py-10 md:px-12 md:py-16 text-center border border-gray-200 rounded-3xl text-gray-800 mx-3 mb-5 shadow-sm">

    <article data-page="contact">
      <header>
        <div class="text-2xl font-bold text-gray-800 mb-8 fadein-bot title-section flex justify-center items-center">
          Contact &nbsp;
          <div class="h-[1px] w-32 bg-blue-500 md:w-64 aos-init aos-animate"
            data-aos="zoom-in-left"
            data-aos-duration="600"></div>
        </div>
      </header>

      <section class="flex flex-col items-center space-y-8">
        <!-- Icon WhatsApp besar -->
        <img 
          src="https://cdn-icons-png.flaticon.com/512/733/733585.png" 
          alt="WhatsApp Logo"
          class="w-24 h-24 md:w-32 md:h-32 drop-shadow-xl fadein-up"
        />

        <!-- Teks -->
        <p class="text-lg md:text-xl fadein-up text-gray-700">
          Hubungi Saya Melalui <span class="text-blue-500 font-semibold">Whatsapp</span> <br>
          Jika Anda Ingin <span class="italic">Berkolaborasi</span> Atau Butuh <span class="underline">Jasa Pembuatan Website</span>
        </p>

        <!-- Tombol Chat -->
        <a href="https://wa.me/6287739701544" target="_blank" rel="noopener"
          class="flex items-center gap-3 px-6 py-3 bg-blue-500 text-white font-medium rounded-full shadow-lg hover:bg-[#3E92CC] transition duration-300 fadein-bot">
          <img src="https://cdn-icons-png.flaticon.com/512/733/733585.png" alt="WhatsApp" class="w-6 h-6">
          Chat via WhatsApp
        </a>
      </section>
    </article>
  </div>
</template>

<script>
export default {
  name: "ContactView",
}
</script>
