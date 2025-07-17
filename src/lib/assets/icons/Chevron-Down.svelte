<script lang="ts">
	type Props = {
		class?: string;
		keyboardVisible?:boolean
	};

	let { class: className,keyboardVisible }: Props = $props();
</script>

<svg
	xmlns="http://www.w3.org/2000/svg"
	width="24"
	height="24"
	viewBox="0 0 24 24"
	fill="none"
	stroke="currentColor"
	stroke-width="2"
	stroke-linecap="round"
	stroke-linejoin="round"
	class={`lucide lucide-chevron-down-icon lucide-chevron-down transition-transform duration-300 ${
		keyboardVisible ? 'rotate-180' : ''
	} ${className}`}
>
	<path d="m6 9 6 6 6-6" />
</svg>
