<script>
	let { typedArr, displayArr } = $props();
</script>

<div class="w-full max-w-xl rounded-lg bg-gray-800 p-6 text-center shadow-lg">
	<div class="relative text-left leading-relaxed break-words whitespace-pre-wrap">
		{#each displayArr as item, i}
			<span
				class={`${displayArr[i] === typedArr[i] ? 'bg-red-500' :''} text-xl font-medium md:text-2xl ${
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
</div>
