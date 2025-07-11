<script>
	const rows = [
		['`', '1', '2', '3', '4', '5', '6', '7', '8', '9', '0', '-', '=', 'Backspace'],
		['Tab', 'q', 'w', 'e', 'r', 't', 'y', 'u', 'i', 'o', 'p', '[', ']', '\\'],
		['Caps', 'a', 's', 'd', 'f', 'g', 'h', 'j', 'k', 'l', ';', "'", 'Enter'],
		['Shift', 'z', 'x', 'c', 'v', 'b', 'n', 'm', ',', '.', '/', 'Shift'],
		['Space']
	];
	
</script>



<div class="flex flex-col gap-2">
	{#each rows as row}
		<div class="flex justify-center gap-2">
			{#each row as key}
				<button
					class="bg-gray-800 text-gray-100 px-2 py-2 rounded-md border border-gray-700 font-medium text-base shadow-md min-w-[2.5rem] text-center transition-transform duration-200 hover:bg-gray-700 hover:scale-105 active:bg-gray-600 active:scale-95 select-none"
				
					>
					{key}
				</button>
			{/each}
		</div>
	{/each}
</div>


<style>
  
</style>