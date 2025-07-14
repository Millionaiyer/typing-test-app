<script>
   let {displayText,typedText,progress} =  $props()
</script>

<div class="flex justify-center items-center w-full gap-4">
		<progress
			id="typing-progress"
			max={displayText.length}
			value={typedText.length}
			class="progress-bar block"
		></progress>
		<p class="">{progress} %</p>
	</div>

    <style>
        progress.progress-bar {
		width: 100%;
		max-width: 32rem; /* matches max-w-2xl */
		height: 0.75rem;
		border-radius: 0.75rem;
		background-color: #2d3748; /* Tailwind's gray-800 */
		border: 2px solid #4a5568; /* Tailwind's gray-700 */
		overflow: hidden;
		box-shadow: 0 0 10px rgba(0, 0, 0, 0.3);
	}

	progress.progress-bar::-webkit-progress-bar {
		background-color: #2d3748;
		border-radius: 0.75rem;
	}

	progress.progress-bar::-webkit-progress-value {
		background-color: #3b82f6; /* Tailwind's blue-500 */
		border-radius: 0.75rem;
		transition: width 0.3s ease-in-out;
	}

	progress.progress-bar::-moz-progress-bar {
		background-color: #3b82f6;
		border-radius: 0.75rem;
		transition: width 0.3s ease-in-out;
	}
    </style>