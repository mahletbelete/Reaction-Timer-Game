<script>
export default{
     data(){
    return{
  startgame:true,
    }
    },  
  methods:{
    start(){
     if( this.startgame){
      console.log('')
     }
    }
  
  }
}
</script>

<template>   
<div>
  <h1>Reaction Timer Game</h1>
  <button @click="start">Play</button><br><br>
  <div class="box" ></div>
</div>
</template>

<style scoped>
.box{
  width:300px;
  height:150px;
  background-color:rgb(104, 115, 236);
  border-radius:10px;

}
</style>
