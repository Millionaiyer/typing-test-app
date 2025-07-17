<script lang="ts">

	type InputProps = {
		typedText: string;
		handleKeydown: (e: KeyboardEvent) => void;
		handleKeyup: (e: KeyboardEvent) => void;
		onStart: () => void;
		class?:string;
	};

	let { class: className, typedText=$bindable(), handleKeydown, handleKeyup, onStart }: InputProps = $props();
</script>

<input
	type="text"
	class={`w-full rounded-lg border-2 border-gray-700 bg-gray-800 p-4 text-xl text-white placeholder-gray-500 shadow-md focus:border-blue-500 focus:ring-2 focus:ring-blue-500 ${className}`}
	bind:value={typedText}
	onkeydown={handleKeydown}
	onkeyup={handleKeyup}
	onfocus={onStart}
/>


