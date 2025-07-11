<script lang="ts">
	import Keyboard from '$lib/components/Keyboard.svelte';
	import Modal from '$lib/components/Modal.svelte';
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

	let wordsPerMinute = $derived.by(() => {
		if (typedArr.length === 0 || count === 0) return 0;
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

	$effect(() => {
		if (typedText.length === displayText.length) {
			open = true
			count = 0;
			clearInterval(clearFunction);
		}
	});

	let open = $state(false);
</script>

<div class="flex min-h-screen flex-col items-center justify-center gap-6 bg-gray-900 px-4 py-10">
	<h1 class="text-3xl font-bold text-white drop-shadow-lg">Speed Typing Test</h1>

	<!-- Display Area -->
	<div class="w-full max-w-4xl rounded-lg bg-gray-800 p-6 text-center shadow-lg">
		<div class="inline-block text-left whitespace-pre-wrap">
			{#each displayArr as item, i}
				<span
					class={`inline-block text-xl font-medium md:text-2xl ${
						i < typedArr.length
							? typedArr[i] === item
								? 'text-green-400'
								: 'text-red-400'
							: 'text-gray-400'
					}`}
					class:space={item === ' '}
				>
					{item === ' ' ? ' ' : item}
				</span>
			{/each}
		</div>
	</div>

	<!-- Input, Timer, Progress -->
	<div class="flex w-full max-w-4xl flex-col items-center gap-4">
		<Timer {count} />

		<input
			type="text"
			class="w-full rounded-lg border-2 border-gray-700 bg-gray-800 p-4 text-xl text-white placeholder-gray-500 shadow-md focus:border-blue-500 focus:ring-2 focus:ring-blue-500"
			bind:value={typedText}
			placeholder="Start typing here..."
			onfocus={onStart}
			disabled={count >= 30 || typedText.length === displayText.length}
		/>

		<ProgressBar {displayText} {typedText} {progress} />

		<!-- Actions -->
		<div class="mt-4 flex gap-4">
			<button
				class="rounded bg-blue-500 px-6 py-2 text-white shadow transition-all hover:bg-blue-600"
				onclick={onReset}
			>
				Reset
			</button>
		</div>
	</div>

	<!-- Optional Virtual Keyboard -->
	<Keyboard />

	<!-- Modal on completion -->
	{#if typedText.length === displayText.length}
		<Modal {wordsPerMinute} {accuracy} open={open}  />
	{/if}
</div>

<style>
	span.space {
		margin-right: 1rem;
		position: relative;
	}
</style>
