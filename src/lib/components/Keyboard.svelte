<script lang="ts">
	import { rows } from '$lib/constants';
	let { uppercase, pressedKey, keyboardVisible } = $props();

	const keySizes: Record<string, string> = {
		Backspace: 'wide',
		Tab: 'medium',
		'\\': 'medium',
		Caps: 'medium',
		Enter: 'wide',
		Shift: 'extra-wide',
		Space: 'ultra-wide'
	};

	function getKeyLabel(key: string): string {
		if (key === 'Space') return '\u00A0';
		if (key === 'Shift') return uppercase ? '⇧' : 'Shift';
		return uppercase && key.length === 1 ? key.toUpperCase() : key;
	}
</script>

<div
	class={`transition-all transform duration-500 ease-in-out ${
		keyboardVisible ? 'translate-y-0 opacity-100' : 'translate-y-4 opacity-0 duration-100 pointer-events-none'
	} flex flex-col gap-2`}
>
	{#each rows as row}
		<div class="flex justify-center gap-2">
			{#each row as key}
				<button
					class={`rounded-md px-2 py-2 text-center text-base font-medium text-gray-100 ${
						pressedKey === key
							? 'active:bg-gray-60 scale-105 border border-white bg-gray-800 shadow-md'
							: 'border border-gray-700 bg-gray-800'
					} transition-transform duration-200 min-w-[2.5rem]`}
					class:wide={keySizes[key] === 'wide'}
					class:medium={keySizes[key] === 'medium'}
					class:extra-wide={keySizes[key] === 'extra-wide'}
					class:ultra-wide={keySizes[key] === 'ultra-wide'}
				>
					{@html getKeyLabel(key)}
				</button>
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
