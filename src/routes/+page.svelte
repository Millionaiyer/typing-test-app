<script lang="ts">
	import Keyboard from '$lib/components/Keyboard.svelte';

	let displayText: string = $state('The quick brown fox jumps over the lazy dog.');
	let typedText: string = $state('');

	// Reactive arrays for display and typed texts
	let displayArr = $derived.by(() => displayText.split(''));
	let typedArr = $derived.by(() => typedText.split(''));

</script>

<div class="flex min-h-screen flex-col items-center justify-center gap-8 bg-gray-900">
	<h1 class="mb-8 text-4xl font-semibold text-white drop-shadow-lg">Speed Typing Test</h1>

	<!-- Display Text Area -->
	<div class="relative mb-8 flex flex-wrap justify-center gap-2 text-xl font-medium">
		{#each displayArr as item, i}
			<span
				class={`${i < typedArr.length ? (typedArr[i] === item ? 'text-green-400' : 'text-red-400') : 'text-gray-400'}`}
			>
				{item}
			</span>
		{/each}
	</div>

	<!-- Input Field -->
	<input
		type="text"
		class="w-full max-w-2xl rounded-lg border-2 border-gray-700 bg-gray-800 p-4 text-xl text-gray-100 placeholder-gray-400 shadow-lg transition-shadow duration-200 outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-500"
		bind:value={typedText}
		placeholder="Start typing here..."
	/>

	<!-- Virtual Keyboard -->
	<!-- <div id="keyboard" class="mb-8 grid grid-cols-10 gap-2">
		<button
			class="key rounded bg-gray-700 px-4 py-2 text-white transition-all duration-300 hover:bg-gray-600">a</button
		>
	</div> -->

<Keyboard/>	
</div>
