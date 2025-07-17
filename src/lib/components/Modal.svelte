<script lang="ts">
	import Close from '$lib/assets/icons/Close.svelte';
	import { Dialog, Label, Separator } from 'bits-ui';
	type ModalProps = {
		wordsPerMinute: number;
		accuracy: number;
		open: boolean;
		onReset?: () => void;
	};

	let { wordsPerMinute, accuracy, open, onReset }: ModalProps = $props();
</script>

<Dialog.Root bind:open>
	<Dialog.Portal>
		<Dialog.Overlay class="data-[state=open]:animate-in fixed inset-0 z-50 bg-gray-900/90" />
		<Dialog.Content
			interactOutsideBehavior="ignore"
			class="rounded-card-lg shadow-popover fixed top-[50%]  left-[50%] z-50 w-full max-w-[calc(100%-2rem)] translate-x-[-50%] translate-y-[-50%] rounded border bg-gray-900 p-5 outline-hidden sm:max-w-[490px] md:w-full"
		>
			<Dialog.Title
				class="flex  w-full items-center justify-center text-lg font-semibold tracking-tight"
			>
				Result
				<div class="flex w-full items-center justify-end">
					<Dialog.Close
						class="cursor-pointer outline-0 rounded px-3 py-1 text-gray-500 transition-all hover:rotate-90  hover:transform hover:text-white active:scale-90"
						onclick={onReset}
					>
						<Close />
					</Dialog.Close>
				</div>
			</Dialog.Title>
			<Separator.Root class="bg-muted -mx-5 mt-5 mb-6 block h-px" />
			<Dialog.Description class="text-foreground-alt grid grid-cols-2 gap-2 text-sm">
				<p class="text-xl">Words Per Minute :</p>
				<p class="text-xl">{wordsPerMinute} Words</p>
				<p class="text-xl">Accuracy in (%) :</p>
				<p class="text-xl">{accuracy} %</p>
			</Dialog.Description>
		</Dialog.Content>
	</Dialog.Portal>
</Dialog.Root>
