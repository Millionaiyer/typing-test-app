<!-- CheckboxGroup.svelte -->
<script lang="ts">
	import { Checkbox } from 'bits-ui';

	interface CheckboxOption {
		label: string;
		value: string;
		disabled?: boolean;
	}

	interface Props {
		name: string;
		label?: string;
		options: CheckboxOption[];
		value?: string[];
		onValueChange?: (value: string[]) => void;
		disabled?: boolean;
		required?: boolean;
		orientation?: 'horizontal' | 'vertical';
		size?: 'sm' | 'md' | 'lg';
		variant?: 'default' | 'outline';
	}

	let {
		name,
		label,
		options,
		value = $bindable([]),
		onValueChange,
		disabled = false,
		required = false,
		orientation = 'vertical',
		size = 'md',
		variant = 'default'
	}: Props = $props();

	// Handle value changes
	function handleValueChange(newValue: string[]) {
		value = newValue;
		if (onValueChange) {
			onValueChange(newValue);
		}
	}

	// Dynamic classes based on props
	const groupClasses = $derived(() => {
		const base = 'flex gap-3';
		const orientationClass = orientation === 'horizontal' ? 'flex-row flex-wrap' : 'flex-col';
		return `${base} ${orientationClass}`;
	});

	const sizeClasses = $derived(() => {
		switch (size) {
			case 'sm':
				return 'size-4';
			case 'lg':
				return 'size-6';
			default:
				return 'size-5';
		}
	});

	const checkboxClasses = $derived(() => {
		const base = `inline-flex items-center justify-center rounded-md border transition-all duration-150 ease-in-out active:scale-[0.98] ${sizeClasses}`;

		if (variant === 'outline') {
			return `${base} border-2 border-gray-300 bg-transparent data-[state=checked]:border-blue-500 data-[state=checked]:bg-blue-500 hover:border-gray-400 disabled:opacity-50 disabled:cursor-not-allowed`;
		}

		return `${base} border-gray-300 bg-white data-[state=checked]:border-blue-500 data-[state=checked]:bg-blue-500 hover:border-gray-400 disabled:opacity-50 disabled:cursor-not-allowed`;
	});

	const labelClasses = $derived(() => {
		const base = 'font-medium select-none';
		switch (size) {
			case 'sm':
				return `${base} text-sm`;
			case 'lg':
				return `${base} text-lg`;
			default:
				return `${base} text-base`;
		}
	});

	const iconSize = $derived(() => {
		switch (size) {
			case 'sm':
				return 'size-3';
			case 'lg':
				return 'size-4';
			default:
				return 'size-3.5';
		}
	});
</script>

<Checkbox.Group
	{name}
	bind:value
	onValueChange={handleValueChange}
	{disabled}
	{required}
	class="space-y-2"
>
	{#if label}
		<Checkbox.GroupLabel class="mb-3 text-sm font-semibold text-gray-900">
			{label}
			{#if required}
				<span class="mt-2 text-red-500">*</span>
			{/if}
		</Checkbox.GroupLabel>
	{/if}

	<div class={groupClasses}>
		{#each options as option}
			<div class="flex items-center space-x-2">
				<Checkbox.Root value={option.value} class={checkboxClasses} id={`${name}-${option.value}`}>
					{#snippet children({ checked })}
						<div class="inline-flex items-center justify-center text-white">
							{#if checked}
								+
							{:else}
								-
							{/if}
						</div>
					{/snippet}
				</Checkbox.Root>

				<label
					for={`${name}-${option.value}`}
					class={`${labelClasses} ${disabled || option.disabled ? 'cursor-not-allowed opacity-50' : 'cursor-pointer'}`}
				>
					{option.label}
				</label>
			</div>
		{/each}
	</div>
</Checkbox.Group>
