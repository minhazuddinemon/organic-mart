<script>
	import CategoryCarousel from '$lib/CategoryCarousel.svelte';
	import FeatureCard from '$lib/FeatureCard.svelte';
	import Footer from '$lib/Footer.svelte';
</script>

<section class="relative min-h-150 w-full overflow-hidden md:min-h-175">
	<!-- Background Image -->
	<img
		src="/banner-1.jpg"
		alt="Fresh Vegetables"
		class="absolute inset-0 h-full w-full object-cover"
	/>

	<!-- Overlay for better text readability -->
	<div class=""></div>

	<!-- Content floating over the banner -->
	<div class="relative z-10 mx-auto flex h-full min-h-150 max-w-7xl items-center px-6 md:min-h-175">
		<div class="max-w-xl space-y-6 text-center md:text-left">
			<h1 class="text-5xl leading-tight font-bold text-gray-900 md:text-6xl">
				<span class="font-extrabold text-green-600">Organic</span> Foods at <br />
				your <span class="text-black">Doorsteps</span>
			</h1>

			<p class="text-lg text-gray-700 md:text-xl">
				Dignissim massa diam elementum. Get fresh, healthy organic food delivered straight to you.
			</p>

			<div class="flex flex-col gap-4 sm:flex-row sm:justify-center md:justify-start">
				<button
					class="rounded-full bg-green-500 px-8 py-4 text-lg font-bold text-white shadow-lg transition hover:bg-green-600"
				>
					START SHOPPING
				</button>
				<button
					class="rounded-full bg-gray-800 px-8 py-4 text-lg font-bold text-white shadow-lg transition hover:bg-gray-700"
				>
					JOIN NOW
				</button>
			</div>

			<div class="mt-8 flex justify-center gap-8 md:justify-start">
				<div>
					<p class="text-3xl font-bold text-gray-900">14k+</p>
					<p class="text-xs font-semibold text-gray-600">PRODUCT<br />VARIETIES</p>
				</div>
				<div>
					<p class="text-3xl font-bold text-gray-900">50k+</p>
					<p class="text-xs font-semibold text-gray-600">HAPPY<br />CUSTOMERS</p>
				</div>
				<div>
					<p class="text-3xl font-bold text-gray-900">10+</p>
					<p class="text-xs font-semibold text-gray-600">STORE<br />LOCATIONS</p>
				</div>
			</div>
		</div>
	</div>
</section>

<div class="grid grid-cols-1 md:grid-cols-3">
	<div
		class="flex items-center justify-center gap-4 bg-green-500 p-8 text-white transition hover:bg-green-600"
	>
		<svg
			xmlns="http://www.w3.org/2000/svg"
			class="h-10 w-10"
			fill="none"
			viewBox="0 0 24 24"
			stroke="currentColor"
			><path
				stroke-linecap="round"
				stroke-linejoin="round"
				stroke-width="2"
				d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"
			/></svg
		>
		<div>
			<h3 class="text-lg font-bold uppercase">Fresh from farm</h3>
			<p class="text-sm opacity-90">Lorem ipsum dolor sit amet.</p>
		</div>
	</div>

	<div
		class="flex items-center justify-center gap-4 bg-gray-800 p-8 text-white transition hover:bg-gray-900"
	>
		<svg
			xmlns="http://www.w3.org/2000/svg"
			class="h-10 w-10"
			fill="none"
			viewBox="0 0 24 24"
			stroke="currentColor"
			><path
				stroke-linecap="round"
				stroke-linejoin="round"
				stroke-width="2"
				d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"
			/></svg
		>
		<div>
			<h3 class="text-lg font-bold uppercase">100% Organic</h3>
			<p class="text-sm opacity-90">Lorem ipsum dolor sit amet.</p>
		</div>
	</div>

	<div
		class="flex items-center justify-center gap-4 bg-orange-600 p-8 text-white transition hover:bg-orange-700"
	>
		<svg
			xmlns="http://www.w3.org/2000/svg"
			class="h-10 w-10"
			fill="none"
			viewBox="0 0 24 24"
			stroke="currentColor"
			><path
				stroke-linecap="round"
				stroke-linejoin="round"
				stroke-width="2"
				d="M8 7h12m0 0l-4-4m4 4l-4 4m0 6H4m0 0l4 4m-4-4l4-4"
			/></svg
		>
		<div>
			<h3 class="text-lg font-bold uppercase">Free delivery</h3>
			<p class="text-sm opacity-90">Lorem ipsum dolor sit amet.</p>
		</div>
	</div>
</div>

<CategoryCarousel />

<section class="mx-auto my-10 max-w-7xl px-4 sm:px-6 lg:px-8">
	<div class="grid grid-cols-1 gap-6 md:grid-cols-2">
		<a href="/shop?sale=true" class="group relative block h-full overflow-hidden rounded-2xl">
			<img
				src="/banner-ad-1.jpg"
				alt="Items on Sale"
				class="h-full w-full object-cover transition duration-500 group-hover:scale-105"
			/>

			<div
				class="absolute top-6 left-6 flex flex-col items-start gap-3 text-white md:top-10 md:left-10"
			>
				<h3 class="text-3xl font-bold md:text-4xl">Items on SALE</h3>
				<p class="text-lg opacity-90">Discounts up to 30%</p>
				<span
					class="mt-2 border-b-2 border-white pb-1 text-sm font-bold tracking-wider uppercase hover:border-green-500 hover:text-green-500"
				>
					Shop Now
				</span>
			</div>
		</a>

		<div class="flex flex-col gap-6">
			<a href="/shop?combo=true" class="group relative block flex-1 overflow-hidden rounded-2xl">
				<img
					src="/banner-ad-2.jpg"
					alt="Combo Offers"
					class="h-full w-full object-cover transition duration-500 group-hover:scale-105"
				/>
				<div class="absolute top-6 left-6 flex flex-col items-start gap-2 text-white">
					<h3 class="text-2xl font-bold">Combo offers</h3>
					<p class="text-base opacity-90">Discounts up to 50%</p>
					<span
						class="hover: mt-2 border-b-2 border-white pb-1 text-sm font-bold tracking-wider uppercase hover:border-green-800 hover:text-green-800"
					>
						Shop Now
					</span>
				</div>
			</a>

			<a href="/shop?coupons=true" class="group relative block flex-1 overflow-hidden rounded-2xl">
				<img
					src="/banner-ad-3.jpg"
					alt="Discount Coupons"
					class="h-full w-full object-cover transition duration-500 group-hover:scale-105"
				/>
				<div class="absolute top-6 left-6 flex flex-col items-start gap-2 text-white">
					<h3 class="text-2xl font-bold">Discount Coupons</h3>
					<p class="text-base opacity-90">Discounts up to 40%</p>
					<span
						class="mt-2 border-b-2 border-white pb-1 text-sm font-bold tracking-wider uppercase hover:border-green-500 hover:text-green-500"
					>
						Shop Now
					</span>
				</div>
			</a>
		</div>
	</div>
</section>

<section class="mx-auto my-16 max-w-7xl px-4 sm:px-6 lg:px-8">
	<div class="grid grid-cols-1 gap-6 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-5">
		<FeatureCard
			title="Free delivery"
			description="Lorem ipsum dolor sit amet, consectetur adipi elit."
		>
			<svg
				slot="icon"
				xmlns="http://www.w3.org/2000/svg"
				fill="none"
				viewBox="0 0 24 24"
				stroke-width="1.5"
				stroke="currentColor"
				class="h-8 w-8"
			>
				<path
					stroke-linecap="round"
					stroke-linejoin="round"
					d="M8.25 18.75a1.5 1.5 0 01-3 0m3 0a1.5 1.5 0 00-3 0m3 0h6m-9 0H3.375a1.125 1.125 0 01-1.125-1.125V14.25m17.25 4.5a1.5 1.5 0 01-3 0m3 0a1.5 1.5 0 00-3 0m3 0h1.125c.621 0 1.129-.504 1.09-1.124a17.902 17.902 0 00-3.213-9.193 2.056 2.056 0 00-1.58-.86H14.25M16.5 18.75h-2.25m0-11.177v-.958c0-.568-.422-1.048-.987-1.106a48.554 48.554 0 00-10.026 0 1.106 1.106 0 00-.987 1.106v7.635m12-6.677v6.677m0 4.5v-4.5m0 0h-12"
				/>
			</svg>
		</FeatureCard>

		<FeatureCard
			title="100% secure payment"
			description="Lorem ipsum dolor sit amet, consectetur adipi elit."
		>
			<svg
				slot="icon"
				xmlns="http://www.w3.org/2000/svg"
				fill="none"
				viewBox="0 0 24 24"
				stroke-width="1.5"
				stroke="currentColor"
				class="h-8 w-8"
			>
				<path
					stroke-linecap="round"
					stroke-linejoin="round"
					d="M9 12.75L11.25 15 15 9.75M21 12c0 1.268-.63 2.39-1.593 3.068a3.745 3.745 0 01-1.043 3.296 3.745 3.745 0 01-3.296 1.043A3.745 3.745 0 0112 21c-1.268 0-2.39-.63-3.068-1.593a3.746 3.746 0 01-3.296-1.043 3.745 3.745 0 01-1.043-3.296A3.745 3.745 0 013 12c0-1.268.63-2.39 1.593-3.068a3.745 3.745 0 011.043-3.296 3.746 3.746 0 013.296-1.043A3.746 3.746 0 0112 3c1.268 0 2.39.63 3.068 1.593a3.746 3.746 0 013.296 1.043 3.746 3.746 0 011.043 3.296A3.745 3.745 0 0121 12z"
				/>
			</svg>
		</FeatureCard>

		<FeatureCard
			title="Quality guarantee"
			description="Lorem ipsum dolor sit amet, consectetur adipi elit."
		>
			<svg
				slot="icon"
				xmlns="http://www.w3.org/2000/svg"
				fill="none"
				viewBox="0 0 24 24"
				stroke-width="1.5"
				stroke="currentColor"
				class="h-8 w-8"
			>
				<path
					stroke-linecap="round"
					stroke-linejoin="round"
					d="M9 12.75L11.25 15 15 9.75m-3-7.036A11.959 11.959 0 013.598 6 11.99 11.99 0 003 9.749c0 5.592 3.824 10.29 9 11.623 5.176-1.332 9-6.03 9-11.622 0-1.31-.21-2.571-.598-3.751h-.152c-3.196 0-6.1-1.248-8.25-3.285z"
				/>
			</svg>
		</FeatureCard>

		<FeatureCard
			title="Guaranteed savings"
			description="Lorem ipsum dolor sit amet, consectetur adipi elit."
		>
			<svg
				slot="icon"
				xmlns="http://www.w3.org/2000/svg"
				fill="none"
				viewBox="0 0 24 24"
				stroke-width="1.5"
				stroke="currentColor"
				class="h-8 w-8"
			>
				<path
					stroke-linecap="round"
					stroke-linejoin="round"
					d="M12 6v12m-3-2.818l.879.659c1.171.879 3.07.879 4.242 0 1.172-.879 1.172-2.303 0-3.182C13.536 12.219 12.768 12 12 12c-.725 0-1.45-.22-2.003-.659-1.106-.879-1.106-2.303 0-3.182s2.9-.879 4.006 0l.415.33M21 12a9 9 0 11-18 0 9 9 0 0118 0z"
				/>
			</svg>
		</FeatureCard>

		<FeatureCard
			title="Daily offers"
			description="Lorem ipsum dolor sit amet, consectetur adipi elit."
		>
			<svg
				slot="icon"
				xmlns="http://www.w3.org/2000/svg"
				fill="none"
				viewBox="0 0 24 24"
				stroke-width="1.5"
				stroke="currentColor"
				class="h-8 w-8"
			>
				<path
					stroke-linecap="round"
					stroke-linejoin="round"
					d="M21 11.25v8.25a1.5 1.5 0 01-1.5 1.5H4.5a1.5 1.5 0 01-1.5-1.5v-8.25M21 11.25c0-1.105-.895-2.002-2.002-2.002H16.5v-1.5a1.5 1.5 0 00-1.5-1.5h-3a1.5 1.5 0 00-1.5 1.5v1.5H4.502C3.397 9.248 2.5 10.145 2.5 11.25m18.5 0h-18.5"
				/>
			</svg>
		</FeatureCard>
	</div>
</section>

<section class="mx-auto my-16 max-w-7xl px-4 sm:px-6 lg:px-8">
	<div
		class="relative flex flex-col items-center justify-between overflow-hidden rounded-3xl bg-[#ffc824] p-8 md:flex-row md:px-16 md:py-0"
	>
		<div
			class="z-10 mb-8 flex max-w-md flex-col items-center text-center md:mb-0 md:items-start md:text-left"
		>
			<h2 class="mb-4 text-3xl font-extrabold text-gray-900 md:text-4xl">Download Organic App</h2>
			<p class="mb-8 text-lg text-gray-800">Online Orders made easy, fast and reliable</p>

			<div class="flex gap-4">
				<!-- svelte-ignore a11y_invalid_attribute -->
				<a href="#" class="transition hover:scale-105">
					<img src="/img-app-store.png" alt="" />
				</a>
				<!-- svelte-ignore a11y_invalid_attribute -->
				<a href="#" class="transition hover:scale-105">
					<!-- svelte-ignore a11y_img_redundant_alt -->
					<img src="/img-google-play.png" alt="google playstore image" />
				</a>
			</div>
		</div>

		<div class="relative mt-8 h-75 w-full md:mt-0 md:h-112.5 md:w-1/2">
			<img
				src="/banner-onlineapp.png"
				alt="Organic App"
				class="absolute right-0 bottom-0 h-auto max-h-full w-auto object-contain"
			/>

			<!-- TODO: Add app-hand-mockup.png to static folder -->
			<!-- <img
				src="/app-hand-mockup.png"
				alt="Organic App on phone"
				class="absolute bottom-0 left-1/2 z-10 h-auto max-h-full w-auto -translate-x-1/2 translate-y-8 object-contain md:right-20 md:left-auto md:translate-x-0"
			/> -->
		</div>
	</div>
</section>

<Footer></Footer>
