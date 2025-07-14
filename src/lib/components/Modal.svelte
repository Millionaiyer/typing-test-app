<script lang="ts">
	import { Dialog, Label, Separator } from 'bits-ui';
	type ModalProps = {
		wordsPerMinute: number;
		accuracy: number;
		open: boolean;
		onReset?:() => void
	};

	let { wordsPerMinute, accuracy, open ,onReset }: ModalProps = $props();
</script>

<button onclick={() => (open = !open)}>click me</button>
<Dialog.Root bind:open>
	<Dialog.Portal>
		<Dialog.Overlay class="data-[state=open]:animate-in fixed inset-0 z-50 bg-gray-900/90" />
		<Dialog.Content
			class="rounded-card-lg shadow-popover fixed top-[50%]  left-[50%] z-50 w-full max-w-[calc(100%-2rem)] translate-x-[-50%] translate-y-[-50%] rounded border bg-gray-900 p-5 outline-hidden sm:max-w-[490px] md:w-full"
		>
			<Dialog.Title
				class="flex  w-full items-center justify-center text-lg font-semibold tracking-tight"
			>
				Result
				<div class="flex w-full items-center justify-end">
					<Dialog.Close
						class="rounded-lg border-2 border-gray-700 bg-gray-800 px-2 py-0 text-xl text-gray-100 placeholder-gray-400 shadow-lg transition-shadow duration-200 outline-none cursor-pointer"
						onclick={onReset}
					>
						x
					</Dialog.Close>
				</div>
			</Dialog.Title>
			<Separator.Root class="bg-muted -mx-5 mt-5 mb-6 block h-px" />
			<Dialog.Description class="text-foreground-alt grid grid-cols-2 text-sm gap-2">
				<p class="text-xl">Words Per Minute :</p>
				<p class="text-xl">{wordsPerMinute} Words</p>
				<p class="text-xl">Accuracy in (%) :</p>
				<p class="text-xl">{accuracy} %</p>
			</Dialog.Description>
		</Dialog.Content>
	</Dialog.Portal>
</Dialog.Root>
