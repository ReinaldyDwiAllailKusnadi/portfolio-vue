<template>
  <nav class="w-full px-5 md:fixed top-0 z-[98] backdrop-blur-md bg-white bg-opacity-90 border-b border-gray-200">
    <div class="container mx-auto flex flex-wrap items-center justify-between">
      <button @click="redirectToHome" class="flex">
        <span class="self-center text-lg text-[#007BFF] font-semibold whitespace-nowrap fadein-bot hover:text-[#3E92CC]">
          Portfolio
        </span>
      </button>
      <div class="flex md:order-2 fadein-bot">
        <a href="https://github.com/username">
          <img class="w-9 rounded-full" src="https://seeklogo.com/images/G/github-logo-2E3852456C-seeklogo.com.png" alt="github">
        </a>
      </div>
      <div class="hidden md:flex justify-between items-center w-full md:w-auto md:order-1" id="mobile-menu-3">
        <ul class="flex-col md:flex-row flex md:space-x-8 mt-4 md:mt-0 md:text-sm md:font-medium">
          <li>
            <router-link to="/" class="fadein-bot text-[#212529] hover:text-[#007BFF] block pl-3 pr-4 py-2 md:p-0">Home</router-link>
          </li>
          <li>
            <router-link to="/about" class="fadein-bot fadein-1 text-[#212529] hover:text-[#007BFF] block pl-3 pr-4 py-2 md:p-0">About</router-link>
          </li>
          <li>
            <router-link to="/portfolio" class="fadein-bot fadein-2 text-[#212529] hover:text-[#007BFF] block pl-3 pr-4 py-2 md:p-0">Portfolio</router-link>
          </li>
          <li>
            <router-link to="/contact" class="fadein-bot fadein-3 text-[#212529] hover:text-[#007BFF] block pl-3 pr-4 py-2 md:p-0">Contact</router-link>
          </li>
        </ul>
      </div>
    </div>
  </nav>

  <div class="max-w-7xl mx-auto flex flex-col relative">
    <div class="md:mt-[100px]">
      <router-view />
    </div>
  </div>

  <footer class="block md:hidden fixed bottom-0 left-0 right-0 rounded-t-3xl border border-gray-200 bg-white bg-opacity-95 backdrop-blur-md backdrop-opacity-90">
    <nav class="flex justify-around py-4 text-xs">
      <router-link to="/" class="text-[#212529] hover:text-[#007BFF]">Home</router-link>
      <router-link to="/about" class="text-[#212529] hover:text-[#007BFF]">About</router-link>
      <router-link to="/portfolio" class="text-[#212529] hover:text-[#007BFF]">Portfolio</router-link>
      <router-link to="/contact" class="text-[#212529] hover:text-[#007BFF]">Contact</router-link>
    </nav>
  </footer>
</template>

<script>
export default {
  methods: {
    redirectToHome() {
      this.$router.push('/')
    }
  },
}
</script>

<style>
*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* Scrollbar */
::-webkit-scrollbar {
  width: 5px;
  height: 5px;
}
::-webkit-scrollbar-track {
  background: #F8F9FA;
  border-radius: 5px;
}
::-webkit-scrollbar-thumb {
  background: #007BFF;
  border-radius: 5px;
}
::-webkit-scrollbar-button { width: 20px; }

/* Body */
body {
  font-family: 'Poppins', sans-serif;
  background: #F8F9FA; /* off-white */
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #212529; /* abu gelap */
  height: 100vh;
}

nav {
  padding: 30px;
}

nav a {
  font-weight: bold;
  color: #212529;
  transition: color 0.3s;
}

nav a.router-link-exact-active {
  display: inline-flex;
  flex-direction: column;
  color: #007BFF;
  transition: color 0.3s;
}

nav a.router-link-exact-active::after {
  display: inline-block;
  content: "";
  margin-top: 0.08em;
  width: 100%;
  height: 4px;
  border-radius: 2px;
  background-color: #007BFF;
}

nav a.router-link-exact-active:hover {
  color: #3E92CC;
}

/* Animasi */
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
</style>
