<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const myLucky = ref()
// 5x5 grid = 25 cells
const cols = 5
const rows = 5

// 立即计算视口尺寸
const gridWidth = ref(typeof window !== 'undefined' ? `${window.innerWidth}px` : '800px')
const gridHeight = ref(typeof window !== 'undefined' ? `${window.innerHeight}px` : '800px')

const blocks = ref([
    { padding: '5px', background: '#1c1c1e' },
    { padding: '5px', background: '#2c2c2e' },
])

const prizes = ref<any[]>([])
const buttons = ref<any[]>([])

// helper to generate random name
const familyNames = ['赵', '钱', '孙', '李', '周', '吴', '郑', '王', '冯', '陈', '褚', '卫', '蒋', '沈', '韩', '杨', '朱', '秦', '尤', '许', '何', '吕', '施', '张', '孔', '曹', '严', '华', '金', '魏', '陶', '姜']
const givenNames = ['伟', '芳', '娜', '敏', '静', '秀', '强', '磊', '军', '洋', '勇', '艳', '杰', '娟', '涛', '明', '超', '秀云', '桂英', '云', '桂', '林']

function getRandomName() {
    const family = familyNames[Math.floor(Math.random() * familyNames.length)]
    const given = givenNames[Math.floor(Math.random() * givenNames.length)]
    return (family || '赵') + (given || '伟')
}

const updateSize = () => {
    gridWidth.value = `${window.innerWidth}px`
    gridHeight.value = `${window.innerHeight}px`
}

onMounted(() => {
    updateSize()
    window.addEventListener('resize', updateSize)

    const prizesArr = []

    for (let x = 0; x < cols; x++) {
        for (let y = 0; y < rows; y++) {
            // Skip center for button (2, 2)
            if (x === 2 && y === 2) continue

            const name = getRandomName()
            prizesArr.push({
                x, y,
                borderRadius: '10px',
                fonts: [{ text: name, top: '35%', fontSize: '14px', fontColor: '#fff', fontWeight: 'bold' }],
                background: '#3a3a3c'
            })
        }
    }
    prizes.value = prizesArr

    buttons.value = [{
        x: 2, y: 2,
        background: 'linear-gradient(270deg, #FF4E50, #F9D423)',
        borderRadius: '10px',
        fonts: [{ text: '开始', top: '35%', fontSize: '24px', fontWeight: '800', fontColor: '#fff' }]
    }]
})

onUnmounted(() => {
    window.removeEventListener('resize', updateSize)
})

const defaultConfig = ref({
    speed: 20,
})

const activeStyle = ref({
    background: 'linear-gradient(270deg, #FE2C55, #fe2c55cc)',
    fontColor: '#fff',
})

const startCallback = () => {
    myLucky.value.play()
    setTimeout(() => {
        // 24 prizes total
        const index = Math.floor(Math.random() * 24)
        myLucky.value.stop(index)
    }, 2500)
}


const endCallback = (prize: any) => {
    console.log(prize)
    alert('恭喜获得: ' + prize.fonts[0].text)
}
</script>

<template>
    <div class="douyin-container">
        <LuckyGrid ref="myLucky" :width="gridWidth" :height="gridHeight" :rows="5" :cols="5" :blocks="blocks"
            :prizes="prizes" :buttons="buttons" :default-config="defaultConfig" :active-style="activeStyle"
            @start="startCallback" @end="endCallback" />
    </div>
</template>

<style scoped>
.douyin-container {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: #000;
    width: 100vw;
    height: 100vh;
    margin: 0;
    padding: 0;
    overflow: hidden;
    position: fixed;
    top: 0;
    left: 0;
}
</style>
