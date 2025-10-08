<template>
    <div class="fan-container" @click="spin">
        <div class="fan-wrapper" :style="{ '--blade-color': bladeColor }">
            <svg :width="size" :height="size" viewBox="0 0 200 200" role="img" :aria-label="`Вентилятор: ${blades} лопасти`">
                <!-- все лопасти -->
                <g :transform="`translate(100,100) rotate(${angle})`">
                    <g v-for="i in blades" :key="i" :transform="`rotate(${(i-1) * (360 / blades)})`">
                        <path d="M0,-12 L80,-30 Q95,0 80,30 L0,12 Z" :fill="bladeColor" stroke="#1e293b" stroke-width="1" :opacity="0.98"/>
                    </g>
                </g>

                <!-- ступица -->
                <circle cx="100" cy="100" r="18" :fill="hubColor" stroke="#0f172a" stroke-width="2"/>
                <circle cx="100" cy="100" r="6" fill="#f8fafc"/>
            </svg>

            <!-- отображение скорости (опционально) -->
            <div class="speed-indicator">{{ speed.toFixed(1) }}</div>
        </div>
    </div>
</template>

<script setup lang="ts">
import {ref} from 'vue'

// 🔧 Настройки через props
const props = defineProps({
    blades: {type: Number, default: 2, validator: v => v >= 1 && v <= 64},
    bladeColor: {type: String, default: '#2563eb'},
    hubColor: {type: String, default: '#111827'},
    size: {type: [Number, String], default: 350},
    speedBoost: {type: Number, default: 5},
    maxSpeed: {type: Number, default: 50},
    friction: {type: Number, default: 0.98}
})

// ⚙️ Состояния анимации
const angle = ref(0)
const speed = ref(0)
let animationRunning = false

// 🔄 Анимация вращения
function animate() {
    animationRunning = true
    angle.value += speed.value
    speed.value *= props.friction

    if (Math.abs(speed.value) > 0.01) {
        requestAnimationFrame(animate)
    } else {
        speed.value = 0
        animationRunning = false
    }
}

// 🖱️ Обработчик клика — добавляем скорость
function spin() {
    speed.value += props.speedBoost
    if (speed.value > props.maxSpeed) speed.value = props.maxSpeed

    if (!animationRunning) {
        requestAnimationFrame(animate)
    }
}
</script>

<style scoped>
.fan-container {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
}

.fan-wrapper {
    display: flex;
    flex-direction: column;
    align-items: center;
    user-select: none;
    cursor: pointer;
    gap: 30px;
}

svg {
    transition: filter 0.2s;
}

svg:hover {
    filter: drop-shadow(0 0 8px color-mix(in srgb, var(--blade-color) 80%, black 20%));
}

.speed-indicator {
    font-family: monospace;
    font-size: 14px;
    color: #64748b;
}
</style>
