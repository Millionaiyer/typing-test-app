<script lang="ts">
	import type { Snippet } from 'svelte';
	type PropsType = {
		children: Snippet;
		primary?: boolean;
		disable?: boolean;
		outline?: boolean;
		danger?: boolean;
		class?: string;
		left?: Snippet;
		right?: Snippet;
		loading: boolean;
		onclick?: () => void;
	};
	let {
		children,
		primary,
		disable,
		outline,
		danger,
		class: className,
		left,
		right,
		loading,
		onclick
	}: PropsType = $props();

	let cn = [
		'py-3 px-3 rounded-md flex justify-center items-center gap-2 text-base font-medium active:scale-[0.97] active:transition-all ',
		//primary button
		{
			'bg-blue-500': primary && !outline && !disable,
			'border-2 border-blue-500': primary && outline && !disable
		},

		// disable
		{ 'bg-gray-100 border-2 border-coal-100 cursor-not-allowed text-white': disable },

		// Danger button
		{
			'bg-red-500': danger && !outline && !disable,
			'border-2 border-red-500': danger && outline && !disable
		},
		className
	];
</script>

{#snippet loader()}
	Loading ...x``
{/snippet}

<button aria-label="button" class={cn} {onclick}>
	{#if loading}
		{@render loader?.()}
		loading...
	{:else}
		{@render left?.()}
		{@render children?.()}
		{@render right?.()}
	{/if}
</button>
