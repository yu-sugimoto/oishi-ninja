<script setup lang="ts">
import { ref } from "vue";
import { AvailableCountryCode, getFlagImageByAvailableCountryCodes } from "../constants/flags.ts"
import { useCountryStore } from "../store/useCountryStore.ts"

const store = useCountryStore()

const modalOpen = ref(false)
const pendingCountry = ref<AvailableCountryCode | null>(null)

const regionZones = [
  {
    name: "東アジア",
    bg: "#EFF6FF",
    border: "#2563EB",
    countries: [
      { code: "JPN" as AvailableCountryCode, label: "日本" },
      { code: "CHN" as AvailableCountryCode, label: "中国" },
      { code: "KOR" as AvailableCountryCode, label: "韓国" },
      { code: "TWN" as AvailableCountryCode, label: "台湾" },
      { code: "MNG" as AvailableCountryCode, label: "モンゴル" },
    ],
  },
  {
    name: "東南アジア",
    bg: "#FFF7ED",
    border: "#F97316",
    countries: [
      { code: "VNM" as AvailableCountryCode, label: "ベトナム" },
      { code: "IDN" as AvailableCountryCode, label: "インドネシア" },
      { code: "MMR" as AvailableCountryCode, label: "ミャンマー" },
    ],
  },
  {
    name: "南アジア",
    bg: "#F0FDF4",
    border: "#22C55E",
    countries: [
      { code: "NPL" as AvailableCountryCode, label: "ネパール" },
      { code: "LKA" as AvailableCountryCode, label: "スリランカ" },
      { code: "BGD" as AvailableCountryCode, label: "バングラデシュ" },
    ],
  },
]

function getZoneForCountry(code: AvailableCountryCode): string {
  for (const zone of regionZones) {
    if (zone.countries.some(c => c.code === code)) return zone.name
  }
  return ""
}

function openModal(code: AvailableCountryCode) {
  pendingCountry.value = code
  modalOpen.value = true
}

function closeModal() {
  modalOpen.value = false
  pendingCountry.value = null
}

function confirmSelection() {
  if (pendingCountry.value) {
    store.useSetCountry(pendingCountry.value)
  }
  modalOpen.value = false
  pendingCountry.value = null
}

function getLabelForCode(code: AvailableCountryCode): string {
  for (const zone of regionZones) {
    const found = zone.countries.find(c => c.code === code)
    if (found) return found.label
  }
  return code
}
</script>

<template>
  <div class="zones-wrapper">
    <div v-for="zone in regionZones" :key="zone.name" class="zone-section">
      <div
        class="zone-header"
        :style="{ background: zone.bg, borderLeft: `4px solid ${zone.border}` }"
      >
        {{ zone.name }}
      </div>
      <div class="tile-grid">
        <button
          v-for="country in zone.countries"
          :key="country.code"
          class="country-tile"
          @click="openModal(country.code)"
        >
          <img
            class="tile-flag"
            :src="getFlagImageByAvailableCountryCodes(country.code)"
            :alt="country.label"
          />
          <span class="tile-label">{{ country.label }}</span>
        </button>
      </div>
    </div>
  </div>

  <Teleport to="body">
    <div v-if="modalOpen" class="modal-backdrop" @click.self="closeModal">
      <div class="modal-card">
        <img
          v-if="pendingCountry"
          class="modal-flag"
          :src="getFlagImageByAvailableCountryCodes(pendingCountry)"
          :alt="pendingCountry ? getLabelForCode(pendingCountry) : ''"
        />
        <p class="modal-country-name">{{ pendingCountry ? getLabelForCode(pendingCountry) : '' }}</p>
        <p class="modal-zone-label">{{ pendingCountry ? getZoneForCountry(pendingCountry) : '' }}</p>
        <button class="modal-confirm-btn" @click="confirmSelection">選択する</button>
        <button class="modal-cancel-link" @click="closeModal">キャンセル</button>
      </div>
    </div>
  </Teleport>
</template>

<style lang="css" scoped>
.zones-wrapper {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.zone-section {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.zone-header {
  padding: 6px 12px;
  font-size: 13px;
  font-weight: 600;
  font-family: 'Inter', sans-serif;
  color: #1e293b;
  border-radius: 4px;
}

.tile-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.country-tile {
  width: 72px;
  height: 72px;
  border-radius: 12px;
  border: 1px solid #e2e8f0;
  background: #ffffff;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 4px;
  cursor: pointer;
  padding: 0;
  transition: box-shadow 0.15s ease, transform 0.15s ease;
}

.country-tile:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transform: translateY(-1px);
}

.tile-flag {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  object-fit: cover;
}

.tile-label {
  font-family: 'Inter', sans-serif;
  font-size: 11px;
  font-weight: 600;
  color: #334155;
  text-align: center;
  line-height: 1.2;
  word-break: keep-all;
  max-width: 68px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-card {
  backdrop-filter: blur(16px);
  background: rgba(255, 255, 255, 0.85);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 16px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.12);
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 32px 28px 24px;
  gap: 8px;
  min-width: 260px;
  animation: modalEnter 200ms ease both;
}

@keyframes modalEnter {
  from {
    opacity: 0;
    transform: scale(0.9);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.modal-flag {
  width: 96px;
  height: 72px;
  object-fit: cover;
  border-radius: 8px;
  margin-bottom: 4px;
}

.modal-country-name {
  font-family: 'Inter', sans-serif;
  font-size: 24px;
  font-weight: 700;
  color: #0f172a;
  margin: 0;
  text-align: center;
}

.modal-zone-label {
  font-family: 'Inter', sans-serif;
  font-size: 13px;
  font-weight: 500;
  color: #64748b;
  margin: 0;
  text-align: center;
}

.modal-confirm-btn {
  margin-top: 12px;
  width: 100%;
  height: 48px;
  background: #F97316;
  border: none;
  border-radius: 10px;
  font-family: 'Inter', sans-serif;
  font-size: 16px;
  font-weight: 600;
  color: #ffffff;
  cursor: pointer;
  transition: background 0.15s ease;
}

.modal-confirm-btn:hover {
  background: #ea6c0a;
}

.modal-cancel-link {
  background: none;
  border: none;
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  font-weight: 500;
  color: #64748b;
  cursor: pointer;
  text-decoration: underline;
  padding: 4px 0;
}
</style>
