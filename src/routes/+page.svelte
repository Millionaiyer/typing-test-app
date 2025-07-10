<script lang="ts">
	import Button from '$lib/components/Button.svelte';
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
	let hasStarted = $state(false);

	let wordsPerMinute = $derived.by(() => {
		if (typedArr.length === 0) return 0;
		const numChars = typedText.length;
		const timeInMinutes = count / 60;
		return Math.floor(numChars / 5 / timeInMinutes);
	});

	let accuracy = $derived.by(() => {
		if (typedArr.length === 0) return 0;
		let correctCount = 0;
		for (let i = 0; i < typedArr.length; i++) {
			if (typedArr[i] === displayArr[i]) {
				correctCount++;
			}
		}
		return Math.floor((correctCount / typedArr.length) * 100);
	});


	// Reset test
	function onReset() {
		count = 0;
		clearInterval(clearFunction);
		typedText = '';
		hasStarted = false;
		paragraphValue = Math.floor(Math.random() * paragraph.length);
		displayText = paragraph[paragraphValue];
	}


	const onStart = () => {
		if (!hasStarted) {
			hasStarted = true;
			clearFunction = setInterval(() => {
				count++;
			}, interval);
		}
	};

	$effect(() => {
		if (typedText.length === displayText.length) {
			count = 0;
			clearInterval(clearFunction);
		}
	});

	
</script>

<div class="flex min-h-screen flex-col items-center justify-center gap-8 bg-gray-900">
	<h1 class="mb-8 text-4xl font-semibold text-white drop-shadow-lg">Speed Typing Test</h1>

	<div class="relative mb-8 w-2/4 text-center">
		<div class="inline-block whitespace-pre-wrap">
			{#each displayArr as item, i}
				<span
					class={`inline-block text-xl font-normal ${i < typedArr.length ? (typedArr[i] === item ? 'text-green-400' : 'text-red-400') : 'text-gray-400'}`}
					class:space={item === ' '}
				>
					{item === ' ' ? ' ' : item}
				</span>
			{/each}
		</div>
	</div>
	<div class="flex w-full flex-col items-center justify-center gap-4">
		<Timer {count} />

		<input
			type="text"
			class="w-full max-w-2xl rounded-lg border-2 border-gray-700 bg-gray-800 p-4 text-xl text-gray-100 placeholder-gray-400 shadow-lg transition-shadow duration-200 outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-500"
			bind:value={typedText}
			placeholder="Start typing here..."
			onfocus={onStart}
			disabled={count === 30 || displayText.length === typedText.length ? true : false}
		/>
	</div>
	<ProgressBar {displayText} {typedText} {progress} />

	<div class="flex gap-4">
		<Button
			loading={false}
			onclick={onReset}
			class="mt-4 rounded bg-blue-500 px-4 py-2 text-white hover:bg-blue-600"
		>
			Reset
		</Button>
	</div>
	<div class="grid grid-cols-2 items-center justify-center gap-2">
		<p class="text-2xl">Words Per Minute :</p>
		<p class="text-2xl">{wordsPerMinute} Words</p>
		<p class="text-2xl">Accuracy in (%) :</p>
		<p class="text-2xl">{accuracy} %</p>
	</div>
	<!-- <Keyboard/> -->
</div>

<style>
	span.space {
		margin-right: 1rem;
		position: relative;
	}
</style>
