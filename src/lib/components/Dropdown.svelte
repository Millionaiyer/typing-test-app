<script lang="ts">
	import ChevronDown from '$lib/assets/icons/Chevron-Down.svelte';
	import { Select } from 'bits-ui';
	let { placeholder='select an option',selectedTime = $bindable(), options } = $props();

	const selectedLabel = $derived(
		selectedTime
			? options.find((time: { value: number }) => time.value === selectedTime)?.label
			: placeholder
	);
</script>

<Select.Root
	type="single"
	onValueChange={(val) => {
		selectedTime = val;
		console.log(val, 'val');
	}}
	items={options}
>
	<Select.Trigger
		class="flex h-10 w-fit items-center gap-2 rounded-lg border border-gray-300 bg-white px-3 text-sm text-gray-700 shadow-sm transition-all outline-none focus:border-blue-500 focus:ring-1 focus:ring-blue-500 dark:border-gray-600 dark:bg-gray-800 dark:text-white dark:focus:border-blue-400"
		aria-label="Select a theme"
	>
		{selectedLabel}	<ChevronDown />
		
	</Select.Trigger>

	<Select.Portal>
		<Select.Content
			class="z-50 mt-2 max-h-96 w-72 overflow-auto rounded-lg border border-gray-200 bg-white p-2 shadow-lg dark:border-gray-700 dark:bg-gray-900"
			sideOffset={10}
		>
			<Select.ScrollUpButton
				class="flex items-center justify-center py-1 text-gray-500 dark:text-gray-400"
			>
				▲
			</Select.ScrollUpButton>

			<Select.Viewport class="space-y-1">
				{#each options as option, i (i + option.value)}
					<Select.Item
						class="flex h-fit w-full items-center rounded-md px-4 text-sm text-gray-800 capitalize transition-colors hover:bg-gray-100 focus:bg-blue-100 disabled:pointer-events-none disabled:opacity-40 dark:text-white dark:hover:bg-gray-800 dark:focus:bg-blue-900"
						value={option.value}
						label={option.label}
						disabled={option.disabled}
					>
						{#snippet children({ selected })}
							{option.label}
							{#if selected}
								<div class="ml-auto text-blue-500 dark:text-blue-400">✔</div>
							{/if}
						{/snippet}
					</Select.Item>
				{/each}
			</Select.Viewport>

			<Select.ScrollDownButton
				class="flex items-center justify-center py-1 text-gray-500 dark:text-gray-400"
			>
				▼
			</Select.ScrollDownButton>
		</Select.Content>
	</Select.Portal>
</Select.Root>
