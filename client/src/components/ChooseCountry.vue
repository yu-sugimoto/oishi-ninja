<script setup lang="ts">
import { ref, watch } from "vue";
import { AVALIABLE_COUNTRY_CODES, COUNTRY_NAME_BY_CODE, CountryCode } from "../constants/country.ts"
import { AvailableCountryCode, imgFlagByAvailableCountryCodes } from "../constants/flags.ts"
import { useCountryStore } from "../store/useCountryStore.ts"
import { countryCodeT } from "../type/countryType.ts";

const store = useCountryStore()
const selectedCountry = ref<countryCodeT | "">("")

const isEmptyString = (value: string): value is "" => {
	return value === ""
}

function isAvailabelCountryCode(value: string): value is AvailableCountryCode {
	const countryCode = value as CountryCode
	return AVALIABLE_COUNTRY_CODES.includes(countryCode)
}

function selectCountry(code: string) {
	selectedCountry.value = code as countryCodeT
}

watch(selectedCountry, (newCountry) => {
	if (isEmptyString(newCountry)){
		return ;
	}

	if (!isAvailabelCountryCode(newCountry)) {
		console.error("Invalid country code")
		return ;
	}

	store.useSetCountry(newCountry)
})

</script>

<template>
	<div class="country-grid">
		<div
			v-for="code in AVALIABLE_COUNTRY_CODES"
			:key="code"
			class="country-card"
			:class="{ selected: selectedCountry === code }"
			@click="selectCountry(code)"
		>
			<img :src="imgFlagByAvailableCountryCodes[code]" :alt="COUNTRY_NAME_BY_CODE[code]" class="flag-image" />
			<span class="country-name">{{ COUNTRY_NAME_BY_CODE[code] }}</span>
		</div>
	</div>
</template>

<style lang="css" scoped>
.country-grid {
	display: grid;
	grid-template-columns: repeat(3, 1fr);
	gap: 12px;
	padding: 16px;
	max-width: 500px;
	margin: 0 auto;
}

.country-card {
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
	padding: 12px 8px;
	border-radius: 10px;
	background-color: var(--selectbox-color);
	cursor: pointer;
	border: 2px solid transparent;
	transition: border-color 0.2s, background-color 0.2s;
}

.country-card:hover {
	border-color: var(--theme-color);
	background-color: #f0eded;
}

.country-card.selected {
	border-color: var(--theme-color);
	background-color: #fff0d0;
}

.flag-image {
	width: 56px;
	height: 36px;
	object-fit: cover;
	border-radius: 4px;
}

.country-name {
	margin-top: 6px;
	font-size: 12px;
	font-weight: bold;
	text-align: center;
}
</style>
