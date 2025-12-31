<script>
	// This component accepts three props for content
	export let title = '';
	export let description = '';
	// The 'icon' prop will be an SVG passed from the parent
</script>

<div
	class="flex flex-col items-center rounded-lg border border-gray-200 bg-white p-6 text-center transition hover:shadow-md"
>
	<div class="mb-4 text-green-600">
		<slot name="icon" />
	</div>

	<h3 class="mb-2 text-lg font-bold text-gray-900">{title}</h3>

	<p class="text-sm text-gray-500">{description}</p>
</div>
