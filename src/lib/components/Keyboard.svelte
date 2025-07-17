<script lang="ts">
	import { rows } from '$lib/constants';

	const keySizes: Record<string, string> = {
		Backspace: 'wide',
		Tab: 'medium',
		'\\': 'medium',
		Caps: 'medium',
		Enter: 'wide',
		Shift: 'extra-wide',
		Space: 'ultra-wide'
	};
	let { uppercase, pressedKey, keyboardVisible } = $props();
	console.log(keyboardVisible,'visible')
</script>

<div
	class={`transform transition-all duration-500 ease-in-out ${
		keyboardVisible ? 'translate-y-0 opacity-100 ' : 'opacity-0 delay-100'
	} flex flex-col gap-2`}
>
	{#each rows as row}
		<div class="flex justify-center gap-2">
			{#each row as key}
				{#if pressedKey === key}
					<button
						class={` active:bg-gray-60 min-w-[2.5rem] scale-105  rounded-md border border-white bg-gray-800 px-2 py-1 text-center text-base font-medium text-gray-100 shadow-md transition-transform duration-200 select-none `}
						class:wide={keySizes[key] === `wide`}
						class:medium={keySizes[key] === 'medium'}
						class:extra-wide={keySizes[key] === 'extra-wide'}
						class:ultra-wide={keySizes[key] === 'ultra-wide'}
					>
						{#if pressedKey === 'Space'}
							&nbsp;
						{:else if key === 'Shift'}
							{uppercase ? '⇧' : 'Shift'}
						{:else}
							{uppercase && key.length === 1 ? key.toUpperCase() : key}
						{/if}
					</button>
				{:else}
					<button
						class=" min-w-[2.5rem] rounded-md border border-gray-700 bg-gray-800 px-2 py-2 text-center text-base font-medium text-gray-100"
						class:wide={keySizes[key] === `wide`}
						class:medium={keySizes[key] === 'medium'}
						class:extra-wide={keySizes[key] === 'extra-wide'}
						class:ultra-wide={keySizes[key] === 'ultra-wide'}
					>
						{#if pressedKey === 'Space'}
							&nbsp;
						{:else if key === 'Shift'}
							{uppercase ? '⇧' : 'Shift'}
						{:else}
							{uppercase && key.length === 1 ? key.toUpperCase() : key}
						{/if}
					</button>
				{/if}
			{/each}
		</div>
	{/each}
</div>

<style>
	.wide {
		width: 120px;
	}
	.medium {
		width: 75px;
	}
	.extra-wide {
		width: 110px;
	}
	.ultra-wide {
		width: 400px;
	}
</style>
