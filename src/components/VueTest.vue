<script setup>
import axios from 'axios';
import { reactive, ref } from 'vue';


const data = ref([]);


const baseURL = 'https://picsum.photos/v2/list';



const info = reactive({
    page : 1,
    limit : 3
})

  
function getPicsum(){
  try{

    // 연결부분

    const config = {
        params: {
            limit,
            page
        }
    };
    
    const res = await axios.get(baseURL, config);
    // data의 뒤에 추가.

  } catch(error){
    console.log(error);
  }
}


</script>

<template>
    <!-- 1. 다음버튼을 누르면, 다음 페이지 3개를 가져옴 -->
    <!-- 1-1. 다음 페이지를 가져올 때 기존 데이터는 지워지지 않습니다. -->
	<!-- 1-2. 새로 가져온 데이터는 가장 뒤에 순서대로 삽입됩니다. -->
    <button type="button" @click="">다음</button>

    

    <!-- 3. 리셋 버튼을 누르면 모든 카드가 초기화 됩니다.
	2-1. 리셋 후 다음 버튼을 누르면 첫 페이지부터 불러옵니다. -->
    <button type="button" @click="">리셋</button>



</template>

<style>

.container {
    padding: 20px;
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 10px;
}

.card{
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 10px;
}

.card-Img{
    padding-top: 60%;
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
}

</style>