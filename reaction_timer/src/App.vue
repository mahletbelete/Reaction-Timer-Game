<template>
  <div>
    <h1>Reaction Timer Game</h1>
    <button @click="start" :disabled="isPlaying">Play</button>
    <Block v-if="isPlaying" :delay ="delay"/>
  </div>
</template>
<script>
import Block from './components/Block.vue'

export default {
  name:'app',
  components:{Block},
  data(){
return{
  isPlaying:false,
  delay:null
}
  },
  methods:{
    start(){
      this.delay=2000 + Math.random()*5000
      this.isPlaying=true      
  }
}}
</script>
<style>
#app{
  font-family:Avenir,Arial, Helvetica, sans-serif;
  -webkit-font-smoothing:antialiased;
  -moz-osx-font-smoothing:grayscale;
  text-align:center;
  color:#444;
  margin-top:60px;
}
</style>
