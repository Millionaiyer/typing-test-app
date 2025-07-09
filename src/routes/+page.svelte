<script lang="ts">
	import ProgressBar from '$lib/components/ProgressBar.svelte';
	import Timer from '$lib/components/Timer.svelte';
	import { typingSentences } from '$lib/constants';

	let paragraph = typingSentences;
	let paragraphValue = Math.floor(Math.random() * paragraph.length);

	let displayText: string = $state(paragraph[paragraphValue]);
	let typedText: string = $state('');

	let displayArr = $derived.by(() => displayText.split(''));
	let typedArr = $derived.by(() => typedText.split(''));

	// Progress Bar
	let progress = $derived.by(() => Math.floor((typedText.length / displayText.length) * 100));

	// Timer
	let count = $state(0);
	let interval = 1000;
	let clearFunction = $state(0);

	function clearCount() {
		count = 0;
		clearInterval(clearFunction);
	}

	const startCount = () => {
		clearFunction = setInterval(() => {
			count++;
		}, interval);
	};
</script>

<div class="flex min-h-screen flex-col items-center justify-center gap-8 bg-gray-900">
	<h1 class="mb-8 text-4xl font-semibold text-white drop-shadow-lg">Speed Typing Test</h1>

	<div class="relative mb-8 flex flex-wrap justify-center gap-2 text-xl font-medium w-2/4">
			{#each displayArr as item, i}
				<span
					class={ ` w-fit ${i < typedArr.length ? (typedArr[i] === item ? 'text-green-400' : 'text-red-400') : 'text-gray-400 '} `}
				>
					{item}
				</span>
			{/each}
	</div>
	<div class="flex w-full flex-col items-center justify-center gap-4">
		<Timer {count} />

		<input
			type="text"
			class="w-full max-w-2xl rounded-lg border-2 border-gray-700 bg-gray-800 p-4 text-xl text-gray-100 placeholder-gray-400 shadow-lg transition-shadow duration-200 outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-500"
			bind:value={typedText}
			placeholder="Start typing here..."
		/>
	</div>
	<ProgressBar {displayText} {typedText} {progress} />

	<div class="flex gap-4">
		<button
			onclick={clearCount}
			class="mt-4 rounded bg-blue-500 px-4 py-2 text-white hover:bg-blue-600"
		>
			Reset
		</button>

		<button
			onclick={startCount}
			class="mt-4 rounded bg-blue-500 px-4 py-2 text-white hover:bg-blue-600"
		>
			Start
		</button>
	</div>
</div>

<style>
</style>
