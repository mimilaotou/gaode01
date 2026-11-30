<template>
  <HelloWorld/>
</template>

<script>
import HelloWorld from './components/HelloWorld.vue'
export default {
  name: 'App',
  components: {
    HelloWorld
  }
}
</script>

<style>
*{margin:0; padding:0;}
@font-face {
  font-family: 'Bahnschrift';
  src: url('./assets/font/Bahnschrift.woff2.ttf') format('truetype');
  font-weight: normal;
  font-style: normal;
}
html,
body {
  background-color: #0f1825;
}

#app {
  width: 100%;
  font-family: "黑体", "Heiti SC", "Heiti TC", sans-serif;
 -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  min-height: 100vh;
  min-height: 100dvh;
  background-color: #0f1825;
  padding-top: calc(20px + env(safe-area-inset-top, 0px));
  box-sizing: border-box;
}
/* #app {
  
  font-family: "黑体", "Heiti SC", "Heiti TC", sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  padding-top: 25px;
  width: 100vw;
  min-height: 120vh;
  background-color:#0f1825;
} */
</style>
