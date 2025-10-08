<template>
    <ion-page>
        <ion-content :fullscreen="true">
            <SpinningFan :blades="2" :maxSpeed="60" :speedBoost="8" blade-color="salmon" />
        </ion-content>
    </ion-page>
</template>

<script setup lang="ts">
import {IonContent, IonPage} from '@ionic/vue';
import SpinningFan from "@/components/SpinningFan.vue";
</script>

<style scoped>
ion-content {
    --overflow: hidden;
}
</style>
