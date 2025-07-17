<script lang="ts">
	import ChevronDown from '$lib/assets/icons/Chevron-Down.svelte';
	import Refresh from '$lib/assets/icons/Refresh.svelte';
	import DisplayText from '$lib/components/DisplayText.svelte';
	import InputText from '$lib/components/InputText.svelte';
	import Keyboard from '$lib/components/Keyboard.svelte';
	import Modal from '$lib/components/Modal.svelte';
	import ProgressBar from '$lib/components/ProgressBar.svelte';
	import Timer from '$lib/components/Timer.svelte';
	import { rows, typingSentences } from '$lib/constants';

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
		if (typedText?.length === displayText.length || count === 30) {
			open = true;
			clearInterval(clearFunction);
		}
	});

	let open = $state(false);

	// Keyboard
	let pressedKey = $state('');
	let uppercase = $state(false);
	const validKeys = rows.flat();
	let keyboardVisible = $state(false);

	function handleKeydown(e: KeyboardEvent) {
		let key = e.key;

		// Space
		if (key === ' ') key = 'Space';

		// Uppercase when Shift
		if (key === 'Shift') {
			uppercase = true;
		}

		// compare and check
		if (validKeys.includes(key)) {
			pressedKey = key;
		} else {
			pressedKey = '';
		}
	}

	function handleKeyup(e: KeyboardEvent) {
		pressedKey = '';
		if (e.key === 'Shift') {
			uppercase = false;
		}
	}
	function onShowKeyboard() {
		keyboardVisible = !keyboardVisible;
	}

	let inputText = $derived(typedText)
</script>

<div class="flex min-h-screen flex-col items-center py-4 justify-center gap-6 bg-gray-900">
	<h1 class="text-2xl font-bold text-white drop-shadow-lg">Speed Typing Test</h1>

	<!-- Display Area -->
	<DisplayText {typedArr} {displayArr} />

	<!-- Input, Timer, Progress -->
	<div class="flex w-full max-w-xl flex-col items-center gap-2">
		<Timer {count} />

		<!-- <input
			type="text"
			class="w-full rounded-lg border-2  border-gray-700 bg-gray-800 p-4 text-xl text-white placeholder-gray-500 shadow-md focus:border-blue-500 focus:ring-2 focus:ring-blue-500"
			placeholder="Start typing here..."
			bind:value={typedText}
			onkeydown={handleKeydown}
			onkeyup={handleKeyup}
			onfocus={onStart}
		/> -->
		<InputText {typedText} {handleKeydown} {handleKeyup} {onStart} />

		<ProgressBar {displayText} {typedText} {progress} />

		<div class="mt-4 flex gap-4">
			<button
				class="cursor-pointer rounded px-3 py-1 text-gray-500 shadow transition-all hover:text-white active:scale-90"
				onclick={onReset}
			>
				<Refresh />
			</button>
		</div>
	</div>

	<!-- Optional Virtual Keyboard -->
	<button
		onclick={onShowKeyboard}
		class="flex cursor-pointer items-center gap-2 rounded px-3 py-1 text-gray-500 shadow transition-all hover:text-white active:scale-90"
		>Keyboard <ChevronDown {keyboardVisible} />
	</button>
	<Keyboard {keyboardVisible} {pressedKey} {uppercase} />

	<!-- Modal on completion -->
	{#if typedText.length === displayText.length || typedText.length > displayText.length || count === 30}
		<Modal {wordsPerMinute} {accuracy} {open} {onReset} />
	{/if}
</div>
