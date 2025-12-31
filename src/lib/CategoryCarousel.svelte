<script>
	const categories = [
		{ name: 'Fruits & Veg', icon: '🥦' },
		{ name: 'Dairy & Eggs', icon: '🥛' },
		{ name: 'Meat & Poultry', icon: '🍗' },
		{ name: 'Seafood', icon: '🍤' },
		{ name: 'Bakery', icon: '🍞' },
		{ name: 'Canned Goods', icon: '🥫' },
		{ name: 'Frozen Foods', icon: '❄️' },
		{ name: 'Pasta & Rice', icon: '🍝' },
		{ name: 'Breakfast', icon: '🥣' },
		{ name: 'Snacks', icon: '🍿' },
		{ name: 'Spices', icon: '🌶️' },
		{ name: 'Baby Food', icon: '🍼' },
		{ name: 'Health', icon: '💊' },
		{ name: 'Household', icon: '🧹' },
		{ name: 'Personal Care', icon: '🧴' },
		{ name: 'Pet Food', icon: '🐶' }
	];
</script>

<div class="border-b border-gray-100 bg-white py-8">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<h2 class="mb-6 text-3xl font-bold text-gray-900">Shop by Category</h2>

		<div class="scrollbar-hide flex gap-4 overflow-x-auto scroll-smooth pb-4">
			{#each categories as cat}
				<a
					href="/shop?category={cat.name}"
					class="group flex min-w-[150px] flex-shrink-0 flex-col items-center gap-3 rounded-xl border border-gray-100 bg-gray-100 p-4 transition hover:border-green-500 hover:bg-white hover:shadow-md"
				>
					<div
						class="flex h-16 w-16 items-center justify-center rounded-full bg-white text-5xl shadow-sm transition group-hover:scale-110 group-hover:bg-green-50"
					>
						{cat.icon}
					</div>

					<span class="text-md text-center font-medium text-gray-700 group-hover:text-green-700">
						{cat.name}
					</span>
				</a>
			{/each}
		</div>
	</div>
</div>

<style>
	.scrollbar-hide {
		-ms-overflow-style: none; /* IE and Edge */
		scrollbar-width: none; /* Firefox */
	}
	.scrollbar-hide::-webkit-scrollbar {
		display: none; /* Chrome, Safari, Opera */
	}
</style>
