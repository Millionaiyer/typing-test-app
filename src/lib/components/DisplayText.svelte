<!-- <script>
	let { typedArr, displayArr } = $props();
</script>

<div class="w-full max-w-xl rounded-lg bg-gray-800 p-3 text-center shadow-lg">
	<div class="text-left leading-relaxed break-words whitespace-pre-wrap">
		{#each displayArr as item, i}
			<span
				class={`text-md font-medium md:text-lg ${
					i < typedArr.length
						? typedArr[i] === item
							? 'text-green-400'
							: 'text-red-400'
						: 'text-gray-400'
				}`}
			>
				{item}
			</span>
		{/each}
		
	</div>
</div> -->



<script>
	let { typedArr, displayArr } = $props();
</script>

<div class="w-full max-w-xl rounded-lg bg-gray-800 p-3 text-center shadow-lg">
	<div class="text-left leading-relaxed break-words whitespace-pre-wrap ">
		{#each displayArr as item, i}
			<span
				class={`text-lg font-medium md:text-lg ${
					i < typedArr.length
						? typedArr[i] === item
							? 'text-green-400'
							: 'text-red-400'
						: 'text-gray-400'
				}`}
			>
				{item}
			</span>

			{#if i === typedArr.length - 1 && typedArr.length < displayArr.length}
				<span class="caret" aria-hidden="true"></span>
			{/if}
		{/each}

		{#if typedArr.length === 0}
			<!-- Caret at beginning -->
			<span class="caret" aria-hidden="true"></span>
		{/if}
	</div>
</div>

<style>
	.caret {
		display: inline-block;
		width: 1px;
		height: 1.25em;
		background-color: deeppink;
		margin-left: 1px;
		animation: blink 1s step-end infinite;
	}

	@keyframes blink {
		0%, 100% {
			opacity: 1;
		}
		50% {
			opacity: 0;
		}
	}
</style>
