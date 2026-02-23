<script setup lang="ts">
import { AVALIABLE_COUNTRY_CODES, COUNTRY_NAME_BY_CODE } from "../constants/country.ts"
import { imgFlagByAvailableCountryCodes, AvailableCountryCode } from "../constants/flags.ts"
import { useCountryStore } from "../store/useCountryStore.ts"

const store = useCountryStore()

function selectCountry(code: AvailableCountryCode) {
	store.useSetCountry(code)
}
</script>

<template>
	<div class="country-grid">
		<button
			v-for="code in AVALIABLE_COUNTRY_CODES"
			:key="code"
			class="country-card"
			:class="{ 'is-selected': store.countryName === code }"
			@click="selectCountry(code as AvailableCountryCode)"
		>
			<img
				:src="imgFlagByAvailableCountryCodes[code as AvailableCountryCode]"
				:alt="COUNTRY_NAME_BY_CODE[code]"
				class="country-flag"
			/>
			<span class="country-label">{{ COUNTRY_NAME_BY_CODE[code] }}</span>
			<span v-if="store.countryName === code" class="check-icon">✓</span>
		</button>
	</div>
</template>

<style lang="css" scoped>
.country-grid {
	display: grid;
	grid-template-columns: repeat(3, 1fr);
	gap: 12px;
	padding: 16px;
	width: 100%;
	box-sizing: border-box;
}

.country-card {
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
	gap: 6px;
	padding: 12px 8px;
	background-color: var(--selectbox-color);
	border: 2px solid transparent;
	border-radius: 10px;
	cursor: pointer;
	position: relative;
	transition: transform 0.15s ease, border-color 0.15s ease, background-color 0.15s ease;
}

.country-card:hover {
	background-color: #d4d0d0;
	transform: scale(1.03);
}

.country-card.is-selected {
	border-color: #2196F3;
	transform: scale(1.05);
	background-color: #e3f2fd;
}

.country-flag {
	width: 48px;
	height: 32px;
	object-fit: cover;
	border-radius: 4px;
}

.country-label {
	font-size: 11px;
	font-weight: bold;
	text-align: center;
	color: #333;
	line-height: 1.3;
}

.check-icon {
	position: absolute;
	bottom: 4px;
	right: 6px;
	font-size: 12px;
	color: #2196F3;
	font-weight: bold;
}
</style>
