<template>
  <main
    class="mt-10 md:mt-1 flex flex-col-reverse gap-8 items-center md:flex-row md:gap-16 md:justify-center min-h-[65vh] md:min-h-[80vh]">
    <div class="space-y-2 text-center md:text-left px-10">
      <p class="text-[#007BFF]">Hello World, I'm</p>
      <h1 class="text-4xl font-bold md:text-5xl text-[#007BFF] fadein-up">Reinaldy Dwi</h1>
      <div class="py-2">
        <h1
          class="typewrite text-xl font-semibold text-transparent bg-clip-text bg-gradient-to-r from-[#007BFF] to-[#3E92CC] md:text-2xl fadein-up"
          ref="typewriter">
          <span class="wrap">{{ txt }}</span>
        </h1>
      </div>
      <p class="text-[#212529] pr-4 fade-in-from-left">
        Welcome to My personal website. <span class="wave">👋🏼</span>
      </p>
    </div>

    <!-- Foto Profil -->
    <div class="flex justify-center md:justify-start fadein-right">
      <img alt="avatar" fetchpriority="high" width="300" height="300" decoding="async" data-nimg="1"
        class="w-10/12 md:h-auto rounded-full border-4 border-[#007BFF] pict"
        :src="profilePicture"> 
      </div>
  </main>

  <AboutSummary />
  <PortfolioSummary />
  <SkillSummary />

  <!-- Section Collaboration -->
  <section
    class="bg-white text-center text-[#212529] rounded-3xl px-6 py-12 mt-10 mb-10 shadow-lg border border-gray-200">

    <h2 class="text-3xl md:text-4xl font-bold mb-6 fadein-bot">
      Open for <span class="text-[#007BFF]">Collaboration</span>
    </h2>

    <p class="max-w-2xl mx-auto text-lg md:text-xl mb-8 leading-relaxed fadein-up text-[#212529]">
      If you’re looking for a partner to build your website, design a system, 
      or develop a project, I’m here to help. Let’s talk about your ideas!
    </p>

    <!-- WhatsApp Button -->
    <a href="https://wa.me/6287739701544" target="_blank" rel="noopener"
      class="inline-flex items-center gap-2 px-6 py-3 bg-green-500 hover:bg-green-600 hover:shadow-[0_0_20px_#22c55e] text-white font-semibold rounded-full transition duration-300 mb-10 fadein-bot">
      <img src="https://cdn-icons-png.flaticon.com/512/733/733585.png" alt="WhatsApp" class="w-6 h-6">
      Hubungi Saya
    </a>

    <!-- Social Links -->
    <div class="flex justify-center gap-6 fadein-up">
      <a href="https://instagram.com/reinaldydwij" target="_blank" class="p-2 rounded-full hover:bg-[#007BFF] hover:bg-opacity-20 transition">
        <img src="https://cdn-icons-png.flaticon.com/512/2111/2111463.png" alt="Instagram" class="w-8 h-8" />
      </a>
      <a href="https://github.com/username" target="_blank" class="p-2 rounded-full hover:bg-[#007BFF] hover:bg-opacity-20 transition">
        <img src="https://cdn-icons-png.flaticon.com/512/733/733553.png" alt="Github" class="w-8 h-8" />
      </a>
      <a href="https://www.linkedin.com/in/reinaldydwi/" target="_blank" class="p-2 rounded-full hover:bg-[#007BFF] hover:bg-opacity-20 transition">
        <img src="https://cdn-icons-png.flaticon.com/512/3536/3536505.png" alt="LinkedIn" class="w-8 h-8" />
      </a>
    </div>
  </section>
</template>

<script>
import AboutSummary from "@/components/AboutSummary.vue"
import SkillSummary from "@/components/SkillSummary.vue"
import PortfolioSummary from "@/components/PortfolioSummary.vue"
import myProfilePic from '@/assets/foto-profil.png'; // <-- TAMBAHKAN BARIS INI



export default {
  name: "HomeView",
  components: {
    AboutSummary,
    SkillSummary,
    PortfolioSummary
  },
  data() {
    return {
      profilePicture: myProfilePic, // <-- TAMBAHKAN BARIS INI
      toRotate: ["Web Developer", "Full-stack Engineer", "Informatics Student", "Tech Enthusiast"],
      period: 2000,
      txt: '',
      loopNum: 0,
      isDeleting: false,
    };
  },
  mounted() {
    this.$nextTick(() => {
      this.tick();
    });
  },
  methods: {
    tick() {
      let typewriter = this.$refs.typewriter;

      if (!typewriter) {
        return;
      }

      let i = this.loopNum % this.toRotate.length;
      let fullTxt = this.toRotate[i];

      this.txt = this.isDeleting ? fullTxt.substring(0, this.txt.length - 1) : fullTxt.substring(0, this.txt.length + 1);
      typewriter.innerHTML = `<span class="wrap">${this.txt}</span>`;

      let that = this;
      let delta = 200 - Math.random() * 100;

      if (this.isDeleting) {
        delta /= 2;
      }

      if (!this.isDeleting && this.txt === fullTxt) {
        delta = this.period;
        this.isDeleting = true;
      } else if (this.isDeleting && this.txt === '') {
        this.isDeleting = false;
        this.loopNum++;
        delta = 500;
      }

      setTimeout(() => {
        that.tick();
      }, delta);
    },
  }
}
</script>

<style>
body {
  overflow-y: scroll;
  overflow-x: hidden;
}

.typewrite>.wrap {
  border-right: 0.08em solid #007BFF;
}

.wave {
  animation-name: wave-animation;
  animation-duration: 2.5s;
  animation-iteration-count: infinite;
  transform-origin: 70% 70%;
  display: inline-block
}

@keyframes wave-animation {
  0% {
    transform: rotate(0deg)
  }

  10% {
    transform: rotate(14deg)
  }

  20% {
    transform: rotate(-8deg)
  }

  30% {
    transform: rotate(14deg)
  }

  40% {
    transform: rotate(-4deg)
  }

  50% {
    transform: rotate(10deg)
  }

  60% {
    transform: rotate(0deg)
  }

  to {
    transform: rotate(0deg)
  }
}

.pict {
  box-shadow: 0px 0px 73px -9px rgba(0,123,255,0.44);
  -webkit-box-shadow: 0px 0px 73px -9px rgba(0,123,255,0.44);
  -moz-box-shadow: 0px 0px 73px -9px rgba(0,123,255,0.44);
}

.fadein-up {
  opacity: 0;
  animation-name: fadeInUp;
  animation-duration: 0.5s;
  animation-fill-mode: forwards;
  animation-delay: 500ms;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translate3d(0, 100%, 0);
  }

  to {
    opacity: 1;
    transform: translate3d(0, 0, 0);
  }
}

.fade-in-from-left {
  opacity: 0;
  animation: fadeInLeft 0.5s ease-out forwards;
  animation-delay: 500ms;
}

@keyframes fadeInLeft {
  0% {
    opacity: 0;
    transform: translateX(-100%);
  }
  100% {
    opacity: 1;
    transform: translateX(0);
  }
}

.fadein-right {
  opacity: 0;
  animation: fadeInRight 0.5s ease-out forwards;
  animation-delay: 500ms;
}

@keyframes fadeInRight {
  0% {
    opacity: 0;
    transform: translateX(100%);
  }
  100% {
    opacity: 1;
    transform: translateX(0);
  }
}

.fadein-bot {
  opacity: 0;
  animation: fadeInBot 0.5s forwards;
}

@keyframes fadeInBot {
  from {
    opacity: 0;
    transform: translate3d(0, -100%, 0);
  }

  to {
    opacity: 1;
    transform: translate3d(0, 0, 0);
  }
}

.fadein-1 {
  animation-delay: 200ms;
}
.fadein-2 {
  animation-delay: 400ms;
}
.fadein-3 {
  animation-delay: 600ms;
}
.fade-500 {
  animation-delay: 500ms;
}
</style>
