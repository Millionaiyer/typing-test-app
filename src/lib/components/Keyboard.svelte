<script lang="ts">
	import Button from './Button.svelte';

	const rows = [
		['`', '1', '2', '3', '4', '5', '6', '7', '8', '9', '0', '-', '=', 'Backspace'],
		['Tab', 'q', 'w', 'e', 'r', 't', 'y', 'u', 'i', 'o', 'p', '[', ']', '\\'],
		['Caps', 'a', 's', 'd', 'f', 'g', 'h', 'j', 'k', 'l', ';', "'", 'Enter'],
		['Shift', 'z', 'x', 'c', 'v', 'b', 'n', 'm', ',', '.', '/', 'Shift'],
		['Space']
	];

	const keySizes: Record<string, string> = {
		Backspace: 'wide',
		Tab: 'medium',
		'\\': 'medium',
		Caps: 'medium',
		Enter: 'wide',
		Shift: 'extra-wide',
		Space: 'ultra-wide'
	};
	let { uppercase, pressedKey } = $props();

	const keydown = (event) => {
		if (event.key === 'Shift') {
			uppercase = !uppercase;
		}
	};
</script>

<div class="flex flex-col gap-2">
	{#each rows as row}
		<div class="flex justify-center gap-2">
			{#each row as key}
				{#if pressedKey === key}
					<button
						class={` active:bg-gray-60 min-w-[2.5rem] scale-105  rounded-md border border-white bg-gray-800 px-2 py-2 text-center text-base font-medium text-gray-100 shadow-md transition-transform duration-200 select-none `}
						class:wide={keySizes[key] === `wide`}
						class:medium={keySizes[key] === 'medium'}
						class:extra-wide={keySizes[key] === 'extra-wide'}
						class:ultra-wide={keySizes[key] === 'ultra-wide'}
						onkeydown={keydown}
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
						class:ultra-wide={keySizes[key] === 'ultra-wide'}>{key}</button
					>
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
