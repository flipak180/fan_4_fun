<template>
    <ion-page>
        <ion-content :fullscreen="true">
            <div id="container">
                <SpinningFan :blades="2" :maxSpeed="60" :speedBoost="8" blade-color="salmon" />
            </div>
        </ion-content>
    </ion-page>
</template>

<script setup lang="ts">
import {IonContent, IonPage} from '@ionic/vue';
import SpinningFan from "@/components/SpinningFan.vue";
</script>

<style scoped>
#container {
    text-align: center;

    position: absolute;
    left: 0;
    right: 0;
    top: 50%;
    transform: translateY(-50%);
    display: flex;
    align-items: center;
    justify-content: center;
}
</style>
