<script setup lang="ts">
import { onMounted } from 'vue'
import { storeToRefs } from 'pinia'
import { RouterLink, RouterView } from 'vue-router'
import { useDeliveryStore } from './store'
const store = useDeliveryStore()
const { approvedShare, offers, urgent } = storeToRefs(store)
onMounted(store.load)
</script>

<template><div class="shell"><aside><div class="brand">ClearCampaignEU<span>public information for political advertising</span></div><nav><RouterLink to="/">Advertising notices</RouterLink><RouterLink to="/insights">Transparency guidance</RouterLink></nav><div class="health"><i /> Java transparency service connected</div></aside><main><header><div><span class="eyebrow">Coordinate political-advertising notices across Europe</span><h1>Political Ad Transparency Desk</h1></div><button @click="store.addOffer">Add transparency notice</button></header><section class="summary"><article><small>Notices approved</small><strong>{{ approvedShare }}%</strong><div class="bar"><span :style="{ width: `${approvedShare}%` }" /></div></article><article><small>Notices coordinated</small><strong>{{ offers.length }}</strong><p>Shared public-information view</p></article><article><small>High-priority reviews</small><strong>{{ urgent }}</strong><p>Needs attention</p></article></section><RouterView /></main></div></template>
