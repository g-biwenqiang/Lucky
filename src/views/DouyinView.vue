<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const myLucky = ref()
const cols = 7
const rows = 7

// 立即计算视口尺寸
const gridWidth = ref(typeof window !== 'undefined' ? `${window.innerWidth}px` : '800px')
const gridHeight = ref(typeof window !== 'undefined' ? `${window.innerHeight}px` : '800px')

const blocks = ref([
    { padding: '10px', background: '#667eea' },
    { padding: '5px', background: '#5a67d8' },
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
            if (x === 3 && y === 3) continue

            const name = getRandomName()
            prizesArr.push({
                x, y,
                borderRadius: '10px',
                fonts: [{ text: name, top: '35%', fontSize: '16px', fontColor: '#fff', fontWeight: 'bold' }],
                background: '#4299e1'
            })
        }
    }
    prizes.value = prizesArr

    buttons.value = [{
        x: 3, y: 3,
        background: '#e53e3e',
        borderRadius: '10px',
        fonts: [
            { text: '立即', top: '25%', fontSize: '22px', fontWeight: '800', fontColor: '#fff' },
            { text: '抽奖', top: '55%', fontSize: '22px', fontWeight: '800', fontColor: '#fff' }
        ]
    }]
})

onUnmounted(() => {
    window.removeEventListener('resize', updateSize)
})

const defaultConfig = ref({
    speed: 20,
    gutter: 5,
})

const activeStyle = ref({
    background: '#ffd54f',
    fontColor: '#333',
})

const startCallback = () => {
    myLucky.value.play()
    setTimeout(() => {
        const index = Math.floor(Math.random() * 48)
        myLucky.value.stop(index)
    }, 2500)
}

const endCallback = (prize: any) => {
    console.log(prize)
    alert('🎉 恭喜抽中: ' + prize.fonts[0].text)
}
</script>

<template>
    <div class="douyin-container">
        <LuckyGrid ref="myLucky" :width="gridWidth" :height="gridHeight" :rows="7" :cols="7" :blocks="blocks"
            :prizes="prizes" :buttons="buttons" :default-config="defaultConfig" :active-style="activeStyle"
            @start="startCallback" @end="endCallback" />
    </div>
</template>

<style scoped>
.douyin-container {
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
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
