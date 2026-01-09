<script setup lang="ts">
import { ref } from 'vue'

const myLucky = ref()

const blocks = ref([
    { padding: '10px', background: '#ff7f00', borderRadius: '10px' },
    { padding: '10px', background: '#fff9e6', borderRadius: '10px' },
])

const slots = ref([
    { speed: 10, direction: 1 },
    { speed: 10, direction: -1 },
    { speed: 10, direction: 1 },
])

const prizes = ref([
    { fonts: [{ text: '1元红包', top: '15%', fontSize: '16px' }], background: '#fff' },
    { fonts: [{ text: '5元红包', top: '15%', fontSize: '16px' }], background: '#fff' },
    { fonts: [{ text: '10元红包', top: '15%', fontSize: '16px' }], background: '#fff' },
    { fonts: [{ text: '谢谢参与', top: '15%', fontSize: '16px' }], background: '#fff' },
    { fonts: [{ text: '5折券', top: '15%', fontSize: '16px' }], background: '#fff' },
    { fonts: [{ text: '免单', top: '15%', fontSize: '16px' }], background: '#fff' },
])

const defaultConfig = ref({
    rowSpacing: '10px',
    colSpacing: '10px',
})

const startCallback = () => {
    myLucky.value.play()
    setTimeout(() => {
        // 假设三个数字一样才是中奖
        const res = [
            { index: 0 }, // 1元红包
            { index: 0 },
            { index: 0 }
        ]
        // 也可以随机
        // const res = [
        //   Math.floor(Math.random() * 6),
        //   Math.floor(Math.random() * 6),
        //   Math.floor(Math.random() * 6)
        // ]
        myLucky.value.stop(res.map(p => p.index))
    }, 2500)
}

const endCallback = (prize: object) => {
    console.log(prize)
    // 老虎机返回的是个数组
    alert('抽奖结束')
}
</script>

<template>
    <div class="didi-container">
        <h2 style="color: #333;">仿滴滴老虎机</h2>
        <SlotMachine ref="myLucky" width="300px" height="230px" :blocks="blocks" :slots="slots" :prizes="prizes"
            :default-config="defaultConfig" @start="startCallback" @end="endCallback" />
        <button class="start-btn" @click="startCallback">立即抽奖</button>
    </div>
</template>

<style scoped>
.didi-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    background-color: #f5f5f5;
    /* Light grey background */
    padding: 20px;
    min-height: 100vh;
}

.start-btn {
    margin-top: 20px;
    padding: 10px 40px;
    background-color: #ff7f00;
    color: white;
    border: none;
    border-radius: 20px;
    font-size: 18px;
    cursor: pointer;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.start-btn:hover {
    background-color: #e67200;
}
</style>
