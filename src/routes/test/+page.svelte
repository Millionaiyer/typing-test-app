<script lang="ts">
	import Checkbox from '$lib/components/Checkbox.svelte';

	let selectedNotifications: [] = $state([]);
	let selectedFeatures = $state(['feature1']);

	const notificationOptions = [
		{ label: 'Marketing emails', value: 'marketing' },
		{ label: 'Promotional offers', value: 'promotions' },
		{ label: 'News updates', value: 'news' },
		{ label: 'Product announcements', value: 'products', disabled: true }
	];

	const featureOptions = [
		{ label: 'Feature A', value: 'feature1' },
		{ label: 'Feature B', value: 'feature2' },
		{ label: 'Feature C', value: 'feature3' }
	];

	function handleNotificationChange(value) {
		console.log('Notifications changed:', value);
	}

	function handleFeatureChange(value) {
		console.log('Features changed:', value);
	}
</script>

<div class="max-w-md space-y-8 p-6">
	<h1 class="text-2xl font-bold">Checkbox Group Examples</h1>

	<!-- Basic Usage -->
	<Checkbox
		name="notifications"
		label="Email Notifications"
		options={notificationOptions}
		bind:value={selectedNotifications}
		onValueChange={handleNotificationChange}
		required
	/>

	<!-- Horizontal Layout -->
	<Checkbox
		name="features"
		label="Features"
		options={featureOptions}
		bind:value={selectedFeatures}
		onValueChange={handleFeatureChange}
		orientation="horizontal"
		size="sm"
		variant="outline"
	/>

	<!-- Small Size -->
	<Checkbox
		name="preferences"
		label="Preferences"
		options={[
			{ label: 'Dark mode', value: 'dark' },
			{ label: 'Compact view', value: 'compact' }
		]}
		size="sm"
	/>

	<!-- Results -->
	<div class="mt-6 rounded-lg bg-gray-100 p-4">
		<h3 class="mb-2 font-semibold">Selected Values:</h3>
		<p><strong>Notifications:</strong> {selectedNotifications.join(', ') || 'None'}</p>
		<p><strong>Features:</strong> {selectedFeatures.join(', ') || 'None'}</p>
	</div>
</div>
