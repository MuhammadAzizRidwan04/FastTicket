<svelte:head>
	<script src="https://cdn.tailwindcss.com"></script>
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
</svelte:head>

<script>
	// Navigation state
	let mobileMenuOpen = $state(false);
	
	// Image Carousel state
	let currentSlide = $state(0);
	let carouselElement;
	
	// Video Carousel state
	let currentVideoSlide = $state(0);
	let videoCarouselElement;
	
	function scrollToSlide(index) {
		currentSlide = index;
		if (carouselElement) {
			const slideWidth = carouselElement.offsetWidth;
			carouselElement.scrollTo({
				left: slideWidth * index,
				behavior: 'smooth'
			});
		}
	}
	
	function handleScroll(e) {
		if (carouselElement) {
			const slideWidth = carouselElement.offsetWidth;
			const scrollLeft = carouselElement.scrollLeft;
			currentSlide = Math.round(scrollLeft / slideWidth);
		}
	}
	
	function scrollToVideoSlide(index) {
		currentVideoSlide = index;
		if (videoCarouselElement) {
			const slideWidth = videoCarouselElement.offsetWidth;
			videoCarouselElement.scrollTo({
				left: slideWidth * index,
				behavior: 'smooth'
			});
		}
	}
	
	function handleVideoScroll(e) {
		if (videoCarouselElement) {
			const slideWidth = videoCarouselElement.offsetWidth;
			const scrollLeft = videoCarouselElement.scrollLeft;
			currentVideoSlide = Math.round(scrollLeft / slideWidth);
		}
	}
</script>

<!-- Header/Navigation -->
<header class="fixed top-0 left-0 right-0 z-50" style="background-color: #eef4ff; box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06);">
	<nav class="container mx-auto px-4 py-3 md:py-4">
		<div class="flex items-center justify-between">
			<!-- Logo -->
			<div class="flex items-center gap-2">
				<span class="text-xl md:text-2xl font-bold text-blue-600">Habibah Kreasi</span>
			</div>

			<!-- Desktop Navigation -->
			<div class="hidden md:flex items-center gap-6 lg:gap-8">
				<a href="#top" class="text-gray-700 hover:text-blue-600 transition-colors text-sm lg:text-base">Profil</a>
				<a href="#produk" class="text-gray-700 hover:text-blue-600 transition-colors text-sm lg:text-base">Produk</a>
				<a href="#layanan" class="text-gray-700 hover:text-blue-600 transition-colors text-sm lg:text-base">Layanan</a>
				<a href="#portofolio" class="text-gray-700 hover:text-blue-600 transition-colors text-sm lg:text-base">Portofolio</a>
				<a href="#hubungi" class="px-4 lg:px-6 py-2 bg-blue-600 text-white rounded-md font-medium hover:bg-blue-700 transition-colors text-sm lg:text-base">HUBUNGI KAMI</a>
			</div>

			<!-- Mobile Menu Button -->
			<button
				class="md:hidden p-2"
				onclick={() => (mobileMenuOpen = !mobileMenuOpen)}
				aria-label="Toggle menu"
			>
				<svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
				</svg>
			</button>
		</div>

		<!-- Mobile Menu -->
		{#if mobileMenuOpen}
			<div class="md:hidden pt-4 pb-2 space-y-2">
				<a href="#top" class="block px-4 py-2 text-gray-700 hover:bg-blue-50 rounded" onclick={() => (mobileMenuOpen = false)}>Profil</a>
				<a href="#produk" class="block px-4 py-2 text-gray-700 hover:bg-blue-50 rounded" onclick={() => (mobileMenuOpen = false)}>Produk</a>
				<a href="#layanan" class="block px-4 py-2 text-gray-700 hover:bg-blue-50 rounded" onclick={() => (mobileMenuOpen = false)}>Layanan</a>
				<a href="#portofolio" class="block px-4 py-2 text-gray-700 hover:bg-blue-50 rounded" onclick={() => (mobileMenuOpen = false)}>Portofolio</a>
				<a href="#hubungi" class="block px-4 py-2 bg-blue-600 text-white rounded text-center" onclick={() => (mobileMenuOpen = false)}>HUBUNGI KAMI</a>
			</div>
		{/if}
	</nav>
</header>

<!-- Hero Section -->
<section id="top" class="pt-24 md:pt-32 pb-12 md:pb-20 bg-white relative overflow-hidden">
	<!-- Grid Pattern Background -->
	<div class="absolute inset-0" style="opacity: 0.5;">
		<div class="absolute inset-0" style="background-image: linear-gradient(#d1d5db 1px, transparent 1px), linear-gradient(90deg, #d1d5db 1px, transparent 1px); background-size: 40px 40px;"></div>
	</div>
	
	<div class="container mx-auto px-4 relative z-10">
		<div class="max-w-6xl mx-auto text-center">
			<!-- Badge -->
			<div class="inline-block mb-6 md:mb-8">
				<div class="px-4 md:px-6 py-2 border-2 border-blue-600 text-blue-600 rounded-full font-medium text-xs md:text-sm uppercase tracking-wide">
					HABIBAH KREASI INDONESIA
				</div>
			</div>
			
			<h1 class="text-3xl sm:text-4xl md:text-5xl lg:text-7xl font-bold text-gray-900 mb-6 md:mb-8 leading-tight">
				Menghadirkan Pengalaman<br>
				Hiburan yang <span class="text-blue-600">Imersif</span> dan <span class="text-blue-600">Inovatif</span>
			</h1>

			<p class="text-sm md:text-base lg:text-lg text-gray-600 max-w-4xl mx-auto leading-relaxed px-4">
				PT Habibah Kreasi Indonesia adalah perusahaan entertainment yang menghadirkan konser, pertunjukan, dan solusi ticketing digital untuk menciptakan pengalaman event yang berkelas, aman, dan berkesan.
			</p>
		</div>
	</div>
</section>

<!-- Full Width Image Carousel Section -->
<section class="w-full bg-black relative">
	<div class="overflow-hidden">
		<div class="flex overflow-x-auto carousel-container" bind:this={carouselElement} onscroll={handleScroll}>
			<!-- Image 1 -->
			<div class="flex-shrink-0 w-full">
				<div class="relative h-64 md:h-96 lg:h-[600px]">
					<img src="https://images.unsplash.com/photo-1540039155733-5bb30b53aa14?w=1920&q=80" alt="Concert 1" class="w-full h-full object-cover" />
					<div class="absolute inset-0 carousel-overlay"></div>
				</div>
			</div>
			
			<!-- Image 2 -->
			<div class="flex-shrink-0 w-full">
				<div class="relative h-64 md:h-96 lg:h-[600px]">
					<img src="https://images.unsplash.com/photo-1501281668745-f7f57925c3b4?w=1920&q=80" alt="Concert 2" class="w-full h-full object-cover" />
					<div class="absolute inset-0 carousel-overlay"></div>
				</div>
			</div>
			
			<!-- Image 3 -->
			<div class="flex-shrink-0 w-full">
				<div class="relative h-64 md:h-96 lg:h-[600px]">
					<img src="https://images.unsplash.com/photo-1470229722913-7c0e2dbbafd3?w=1920&q=80" alt="Concert 3" class="w-full h-full object-cover" />
					<div class="absolute inset-0 carousel-overlay"></div>
				</div>
			</div>
			
			<!-- Image 4 -->
			<div class="flex-shrink-0 w-full">
				<div class="relative h-64 md:h-96 lg:h-[600px]">
					<img src="https://images.unsplash.com/photo-1429962714451-bb934ecdc4ec?w=1920&q=80" alt="Concert 4" class="w-full h-full object-cover" />
					<div class="absolute inset-0 carousel-overlay"></div>
				</div>
			</div>
			
			<!-- Image 5 -->
			<div class="flex-shrink-0 w-full">
				<div class="relative h-64 md:h-96 lg:h-[600px]">
					<img src="https://images.unsplash.com/photo-1506157786151-b8491531f063?w=1920&q=80" alt="Concert 5" class="w-full h-full object-cover" />
					<div class="absolute inset-0 carousel-overlay"></div>
				</div>
			</div>
		</div>
	</div>
	
	<!-- Dots Indicator -->
	<div class="absolute bottom-4 md:bottom-6 left-0 right-0 flex justify-center gap-2">
		{#each Array(5) as _, i}
			<button 
				class="w-2 h-2 rounded-full bg-white transition-opacity duration-300" 
				class:opacity-100={currentSlide === i}
				class:opacity-50={currentSlide !== i}
				onclick={() => scrollToSlide(i)}
				aria-label="Slide {i + 1}"
			></button>
		{/each}
	</div>
</section>

<!-- Two Column Section - Text & Image -->
<section class="py-12 md:py-20 bg-gray-50">
	<div class="container mx-auto px-4">
		<div class="max-w-7xl mx-auto grid md:grid-cols-2 gap-8 lg:gap-16 items-center">
			<!-- Left Column - Text -->
			<div class="bg-white p-6 md:p-8 lg:p-12 rounded-lg shadow-sm">
				<div class="inline-block mb-4 md:mb-6">
					<div class="px-4 py-2 border border-blue-600 text-blue-600 rounded-md font-medium text-xs uppercase tracking-wide">
						TENTANG KAMI
					</div>
				</div>
				
				<h2 class="text-2xl md:text-3xl lg:text-5xl font-bold text-gray-900 mb-4 md:mb-6 leading-tight">
					Mitra Strategis Industri Hiburan Modern di Indonesia
				</h2>
				
				<p class="text-gray-600 mb-4 md:mb-6 leading-relaxed text-sm md:text-base">
					PT Habibah Kreasi Indonesia adalah perusahaan integrasi layanan hiburan yang bergerak pada dua pilar utama Promosi Acara dan Solusi Manajemen Tiket.
				</p>
				
				<p class="text-gray-600 mb-6 md:mb-8 leading-relaxed text-sm md:text-base">
					Kami percaya bahwa kesuksesan sebuah event tidak hanya diukur dari siapa yang tampil di atas panggung, tetapi juga seberapa mulus pengalaman audiens sejak klik pertama pembelian tiket. Melalui infrastruktur teknologi yang adaptif dan tim produksi yang berpengalaman, kami menjawab tantangan industri akan kebutuhan sistem yang aman serta eksekusi lapangan yang presisi.
				</p>
				
				<button class="bg-blue-600 text-white px-6 md:px-8 py-2 md:py-3 rounded-md font-semibold hover:bg-blue-700 transition-colors text-sm md:text-base w-full md:w-auto">
					Pelajari Lebih Lanjut
				</button>
			</div>
			
			<!-- Right Column - Image with Blue Border Effect -->
			<div class="relative order-first md:order-last">
				<!-- Blue border background -->
				<div class="absolute inset-0 bg-blue-600 rounded-lg transform translate-x-3 translate-y-3 md:translate-x-4 md:translate-y-4"></div>
				<!-- White frame for image -->
				<div class="relative bg-white p-2 rounded-lg shadow-xl">
					<img src="https://images.unsplash.com/photo-1540039155733-5bb30b53aa14?w=800&q=80" alt="Event Habibah Kreasi" class="w-full h-auto rounded-lg" />
				</div>
			</div>
		</div>
	</div>
</section>

<!-- Products Section - 2 Blue Cards -->
<section id="produk" class="py-12 md:py-20 bg-white">
	<div class="container mx-auto px-4">
		<div class="text-center mb-12 md:mb-16">
			<div class="inline-block mb-4">
				<div class="px-4 py-2 border border-blue-600 text-blue-600 rounded font-medium text-xs md:text-sm">
					PRODUK KAMI
				</div>
			</div>
			<h2 class="text-2xl md:text-3xl lg:text-4xl font-bold text-gray-900 px-4">
				Solusi Inovatif untuk Industri Hiburan
			</h2>
		</div>

		<div class="grid md:grid-cols-2 gap-6 md:gap-8 max-w-6xl mx-auto">
			<!-- FASTicket Card -->
			<div class="bg-blue-600 text-white rounded-2xl p-6 md:p-10 hover:shadow-xl transition-shadow">
				<div class="mb-4 md:mb-6">
					<span class="text-2xl md:text-3xl font-bold italic">FASTicket</span>
				</div>
				<h3 class="text-2xl md:text-3xl font-bold mb-4 md:mb-6">Smart Ticketing<br />Ecosystem</h3>
				<p class="text-blue-50 mb-6 md:mb-8 leading-relaxed text-sm md:text-base">
					Kami membangun platform ticketing yang dirancang untuk menangani lonjakan trafik masif tanpa mengorbankan kenyamanan pengguna.
				</p>
				<a href="#" class="inline-flex items-center text-white font-semibold hover:gap-3 transition-all text-sm md:text-base">
					Pelajari Selengkapnya
					<svg class="w-5 h-5 ml-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"></path>
					</svg>
				</a>
			</div>

			<!-- Concert Promotion Card -->
			<div class="bg-blue-600 text-white rounded-2xl p-6 md:p-10 hover:shadow-xl transition-shadow">
				<div class="mb-4 md:mb-6">
					<span class="text-base md:text-lg font-bold">Habibah Kreasi</span>
					<div class="text-xs md:text-sm">Entertainment</div>
				</div>
				<h3 class="text-2xl md:text-3xl font-bold mb-4 md:mb-6">Concert Promotion<br />& Production</h3>
				<p class="text-blue-50 mb-6 md:mb-8 leading-relaxed text-sm md:text-base">
					Dari festival musik berskala masif hingga konser intim yang eksklusif, setiap detail produksi diperhitungkan untuk menciptakan memori kolektif yang mendalam.
				</p>
				<a href="#" class="inline-flex items-center text-white font-semibold hover:gap-3 transition-all text-sm md:text-base">
					Pelajari Selengkapnya
					<svg class="w-5 h-5 ml-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"></path>
					</svg>
				</a>
			</div>
		</div>
	</div>
</section>

<!-- Services Section - 4 Cards Grid -->
<section id="layanan" class="py-12 md:py-20 bg-gray-50">
	<div class="container mx-auto px-4">
		<div class="text-center mb-12 md:mb-16">
			<div class="inline-block mb-4">
				<div class="px-4 py-2 border border-blue-600 text-blue-600 rounded font-medium text-xs md:text-sm">
					LAYANAN KAMI
				</div>
			</div>
			<h2 class="text-2xl md:text-3xl lg:text-4xl font-bold text-gray-900 px-4">
				Layanan Unggulan Kami di Industri Hiburan
			</h2>
		</div>

		<div class="grid sm:grid-cols-2 gap-6 md:gap-8 max-w-6xl mx-auto">
			<!-- Service 1: Event Management -->
			<div class="rounded-2xl p-6 md:p-8 hover:shadow-lg transition-shadow" style="background-color: #eef4ff;">
				<div class="w-12 h-12 bg-blue-600 rounded-lg flex items-center justify-center mb-4 md:mb-6">
					<svg class="w-6 md:w-7 h-6 md:h-7 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
					</svg>
				</div>
				<h3 class="text-lg md:text-xl font-bold text-gray-900 mb-3 md:mb-4">Event Management & Production</h3>
				<p class="text-gray-600 leading-relaxed text-sm md:text-base">
					Manajemen operasional acara yang presisi untuk mengubah konsep menjadi realitas panggung yang megah. Kami memastikan setiap detail teknis berjalan sesuai standar keselamatan dan kualitas artistik tertinggi.
				</p>
			</div>

			<!-- Service 2: Digital Ticketing -->
			<div class="rounded-2xl p-6 md:p-8 hover:shadow-lg transition-shadow" style="background-color: #eef4ff;">
				<div class="w-12 h-12 bg-blue-600 rounded-lg flex items-center justify-center mb-4 md:mb-6">
					<svg class="w-6 md:w-7 h-6 md:h-7 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 5v2m0 4v2m0 4v2M5 5a2 2 0 00-2 2v3a2 2 0 110 4v3a2 2 0 002 2h14a2 2 0 002-2v-3a2 2 0 110-4V7a2 2 0 00-2-2H5z"></path>
					</svg>
				</div>
				<h3 class="text-lg md:text-xl font-bold text-gray-900 mb-3 md:mb-4">Digital Ticketing System</h3>
				<p class="text-gray-600 leading-relaxed text-sm md:text-base">
					Solusi manajemen tiket berbasis teknologi yang aman, stabil, dan terintegrasi secara real time. Sistem kami dirancang tangguh menangani trafik tinggi sekaligus mencegah praktik pemalsuan tiket melalui validasi canggih.
				</p>
			</div>

			<!-- Service 3: Promotional Branding -->
			<div class="rounded-2xl p-6 md:p-8 hover:shadow-lg transition-shadow" style="background-color: #eef4ff;">
				<div class="w-12 h-12 bg-blue-600 rounded-lg flex items-center justify-center mb-4 md:mb-6">
					<svg class="w-6 md:w-7 h-6 md:h-7 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5.882V19.24a1.76 1.76 0 01-3.417.592l-2.147-6.15M18 13a3 3 0 100-6M5.436 13.683A4.001 4.001 0 017 6h1.832c4.1 0 7.625-1.234 9.168-3v14c-1.543-1.766-5.067-3-9.168-3H7a3.988 3.988 0 01-1.564-.317z"></path>
					</svg>
				</div>
				<h3 class="text-lg md:text-xl font-bold text-gray-900 mb-3 md:mb-4">Promotional Branding & Activation</h3>
				<p class="text-gray-600 leading-relaxed text-sm md:text-base">
					Membangun identitas visual yang kuat agar event Anda menancap di benak penonton sejak pandangan pertama. Kami merancang strategi branding kreatif yang diterjemahkan ke dalam materi promosi digital maupun aktivasi fisik.
				</p>
			</div>

			<!-- Service 4: Partnership -->
			<div class="rounded-2xl p-6 md:p-8 hover:shadow-lg transition-shadow" style="background-color: #eef4ff;">
				<div class="w-12 h-12 bg-blue-600 rounded-lg flex items-center justify-center mb-4 md:mb-6">
					<svg class="w-6 md:w-7 h-6 md:h-7 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path>
					</svg>
				</div>
				<h3 class="text-lg md:text-xl font-bold text-gray-900 mb-3 md:mb-4">Partnership & Sponsorship</h3>
				<p class="text-gray-600 leading-relaxed text-sm md:text-base">
					Membuka peluang kolaborasi strategis antara penyelenggara acara dan sponsor potensial. Kami menciptakan ekosistem bisnis yang saling menguntungkan untuk memaksimalkan nilai komersial dan dukungan finansial acara.
				</p>
			</div>
		</div>
	</div>
</section>

<!-- Video Carousel Section -->
<section class="w-full bg-black relative">
	<div class="overflow-hidden">
		<div class="flex overflow-x-auto carousel-container" bind:this={videoCarouselElement} onscroll={handleVideoScroll}>
			<!-- Video 1 -->
			<div class="flex-shrink-0 w-full">
				<div class="relative w-full" style="padding-bottom: 56.25%; height: 0;">
					<iframe
						class="absolute top-0 left-0 w-full h-full"
						src="https://www.youtube.com/embed/dQw4w9WgXcQ?rel=0&modestbranding=1"
						title="Video 1"
						frameborder="0"
						allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
						allowfullscreen
						loading="lazy"
						style="border: none;"
					></iframe>
				</div>
			</div>
			
			<!-- Video 2 -->
			<div class="flex-shrink-0 w-full">
				<div class="relative w-full" style="padding-bottom: 56.25%; height: 0;">
					<iframe
						class="absolute top-0 left-0 w-full h-full"
						src="https://www.youtube.com/embed/9bZkp7q19f0?rel=0&modestbranding=1"
						title="Video 2"
						frameborder="0"
						allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
						allowfullscreen
						loading="lazy"
						style="border: none;"
					></iframe>
				</div>
			</div>
			
			<!-- Video 3 -->
			<div class="flex-shrink-0 w-full">
				<div class="relative w-full" style="padding-bottom: 56.25%; height: 0;">
					<iframe
						class="absolute top-0 left-0 w-full h-full"
						src="https://www.youtube.com/embed/jNQXAC9IVRw?rel=0&modestbranding=1"
						title="Video 3"
						frameborder="0"
						allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
						allowfullscreen
						loading="lazy"
						style="border: none;"
					></iframe>
				</div>
			</div>
			
			<!-- Video 4 -->
			<div class="flex-shrink-0 w-full">
				<div class="relative w-full" style="padding-bottom: 56.25%; height: 0;">
					<iframe
						class="absolute top-0 left-0 w-full h-full"
						src="https://www.youtube.com/embed/L_jWHffIx5E?rel=0&modestbranding=1"
						title="Video 4"
						frameborder="0"
						allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
						allowfullscreen
						loading="lazy"
						style="border: none;"
					></iframe>
				</div>
			</div>
		</div>
	</div>
	
	<!-- Dots Indicator -->
	<div class="absolute bottom-4 md:bottom-6 left-0 right-0 flex justify-center gap-2 z-10">
		{#each Array(4) as _, i}
			<button 
				class="w-2 h-2 rounded-full bg-white transition-opacity duration-300" 
				class:opacity-100={currentVideoSlide === i}
				class:opacity-50={currentVideoSlide !== i}
				onclick={() => scrollToVideoSlide(i)}
				aria-label="Video {i + 1}"
			></button>
		{/each}
	</div>
</section>

<!-- Partners Section -->
<section id="portofolio" class="py-12 md:py-20 bg-white">
	<div class="container mx-auto px-4">
		<div class="text-center mb-12 md:mb-16">
			<div class="inline-block mb-4">
				<div class="px-4 py-2 border border-blue-600 text-blue-600 rounded font-medium text-xs md:text-sm">
					MITRA KAMI
				</div>
			</div>
			<h2 class="text-2xl md:text-3xl lg:text-4xl font-bold text-gray-900 px-4">
				Mitra Kami di Dunia Hiburan
			</h2>
		</div>

		<div class="grid grid-cols-2 md:grid-cols-4 gap-4 md:gap-6 max-w-5xl mx-auto">
			{#each Array(4) as _, i}
				<div class="bg-blue-50 rounded-xl p-6 md:p-8 flex items-center justify-center hover:shadow-md transition-shadow">
					<span class="text-xl md:text-3xl font-bold text-blue-600 italic">FASTicket</span>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- CTA Section -->
<section id="hubungi" class="py-16 md:py-32 bg-blue-600 text-white">
	<div class="container mx-auto px-4 text-center">
		<h2 class="text-2xl md:text-4xl lg:text-5xl font-bold mb-8 md:mb-12 leading-tight px-4">
			Wujudkan Acara Anda yang<br />Inovatif Bersama Habibah Kreasi
		</h2>
		<button class="bg-white text-blue-600 px-6 md:px-8 py-3 md:py-4 rounded-lg font-semibold hover:bg-gray-100 transition-colors text-base md:text-lg w-full sm:w-auto">
			Hubungi Kami
		</button>
	</div>
</section>

<!-- Footer -->
<footer class="bg-blue-900 text-white py-6 md:py-8">
	<div class="container mx-auto px-4">
		<div class="flex flex-col md:flex-row justify-between items-center gap-4">
			<!-- Copyright -->
			<div class="text-xs md:text-sm text-blue-200 text-center md:text-left">
				Copyright © 2026 Habibah Kreasi
			</div>

			<!-- Links -->
			<div class="flex flex-col sm:flex-row items-center gap-4 sm:gap-6 text-xs md:text-sm">
				<a href="#" class="text-blue-200 hover:text-white transition-colors">Ikuti Kami</a>
				<a href="#" class="flex items-center gap-2 text-blue-200 hover:text-white transition-colors">
					<svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
						<path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
					</svg>
					FASTicket
				</a>
				<a href="#" class="flex items-center gap-2 text-blue-200 hover:text-white transition-colors">
					<svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
						<path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
					</svg>
					Habibah Kreasi
				</a>
			</div>
		</div>
	</div>
</footer>

<style>
	.carousel-container {
		scroll-behavior: smooth;
		scrollbar-width: none;
		-ms-overflow-style: none;
		scroll-snap-type: x mandatory;
		-webkit-overflow-scrolling: touch;
	}
	
	.carousel-container::-webkit-scrollbar {
		display: none;
	}
	
	.carousel-container > div {
		scroll-snap-align: start;
	}
	
	.carousel-overlay {
		background: linear-gradient(to top, rgba(0,0,0,0.4), transparent);
	}
</style>