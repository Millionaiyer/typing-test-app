<script lang="ts">
	import Group from '$lib/components/Group.svelte';

	let selectedValues: [] = $state([]);

	const options = [
		{ label: 'Marketing', value: 'marketing' },
		{ label: 'Promotions', value: 'promotions' },
		{ label: 'News', value: 'news' },
		{ label: 'Special Offers', value: 'special' }
	];
</script>

<div class="max-w-md space-y-4 p-6">
	<Group name="notifications" {options} bind:value={selectedValues} disabled={true} />
	<Group name="notifications" {options} bind:value={selectedValues} />
</div>
