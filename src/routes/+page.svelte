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
<header class="fixed top-0 left-0 right-0 z-50 shadow-sm" style="background-color: #eef4ff;">
	<nav class="container mx-auto px-6 py-4">
		<div class="flex items-center justify-between">
			<!-- Logo -->
			<div class="flex items-center gap-2">
				<img src="/image14.png" alt="Habibah Kreasi" style="width: 150px; height: 23px;" />
			</div>

			<!-- Desktop Navigation -->
			<div class="hidden md:flex items-center gap-8">
				<a href="#top" class="text-gray-700 hover:text-blue-600 transition-colors font-medium">Profil</a>
				<a href="#produk" class="text-gray-700 hover:text-blue-600 transition-colors font-medium">Produk</a>
				<a href="#layanan" class="text-gray-700 hover:text-blue-600 transition-colors font-medium">Layanan</a>
				<a href="#portofolio" class="text-gray-700 hover:text-blue-600 transition-colors font-medium">Portofolio</a>
				<a href="#hubungi" class="px-6 py-2.5 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors">HUBUNGI KAMI</a>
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

<!-- Hero Section - Full Screen -->
<section id="top" class="min-h-screen flex items-center justify-center bg-white relative overflow-hidden pt-20">
	<!-- Grid Pattern Background -->
	<div class="absolute inset-0" style="opacity: 0.4;">
		<div class="absolute inset-0" style="background-image: linear-gradient(#d1d5db 1px, transparent 1px), linear-gradient(90deg, #d1d5db 1px, transparent 1px); background-size: 40px 40px;"></div>
	</div>
	
	<div class="container mx-auto px-4 relative z-10">
		<div class="max-w-5xl mx-auto text-center">
			<!-- Badge -->
			<div class="inline-block mb-8">
				<div class="px-6 py-2.5 border-2 border-blue-600 text-blue-600 rounded-lg font-semibold text-sm uppercase tracking-wide">
					HABIBAH KREASI INDONESIA
				</div>
			</div>
			
			<h1 class="text-3xl md:text-4xl lg:text-5xl xl:text-6xl font-bold text-gray-900 mb-6 leading-tight">
				Menghadirkan Pengalaman<br />
				Hiburan yang <span class="text-blue-600">Imersif</span> dan <span class="text-blue-600">Inovatif</span>
			</h1>

			<p class="text-base md:text-lg text-gray-600 max-w-4xl mx-auto leading-relaxed">
				PT Habibah Kreasi Indonesia adalah perusahaan entertainment yang menghadirkan konser, pertunjukan, dan
				solusi ticketing digital untuk menciptakan pengalaman event yang berkelas, aman, dan berkesan.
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
				<div class="relative h-80 md:h-[500px] lg:h-[700px]">
					<img src="/image1.jpg" alt="Concert 1" class="w-full h-full object-cover" />
				</div>
			</div>
			
			<!-- Image 2 -->
			<div class="flex-shrink-0 w-full">
				<div class="relative h-80 md:h-[500px] lg:h-[700px]">
					<img src="/image2.jpg" alt="Concert 2" class="w-full h-full object-cover" />
				</div>
			</div>
			
			<!-- Image 3 -->
			<div class="flex-shrink-0 w-full">
				<div class="relative h-80 md:h-[500px] lg:h-[700px]">
					<img src="/image3.jpg" alt="Concert 3" class="w-full h-full object-cover" />
				</div>
			</div>
		</div>
	</div>
	
	<!-- Dots Indicator - Outside image -->
	<div class="py-4 bg-white flex justify-center gap-2">
		{#each Array(3) as _, i}
			<button 
				class="w-2.5 h-2.5 md:w-3 md:h-3 rounded-sm transition-all duration-300" 
				class:bg-blue-600={currentSlide === i}
				class:bg-gray-300={currentSlide !== i}
				onclick={() => scrollToSlide(i)}
				aria-label="Slide {i + 1}"
			></button>
		{/each}
	</div>
</section>

<!-- Two Column Section - Text & Image (FIXED VERSION) -->
<section class="py-12 md:py-20 bg-white">
	<div class="container mx-auto px-4">
		<div class="mx-auto grid md:grid-cols-2 gap-8 lg:gap-16 items-stretch" style="max-width: 90rem;">
			<!-- Left Column - Text -->
			<div class="bg-white flex flex-col justify-center">
				<div class="mb-4 md:mb-6">
					<div class="inline-block px-4 py-2 border-2 border-blue-600 text-blue-600 rounded-md font-semibold text-xs uppercase tracking-wide">
						TENTANG KAMI
					</div>
				</div>
				
				<h2 class="text-2xl md:text-3xl lg:text-4xl font-bold text-gray-900 mb-4 md:mb-6" style="line-height: 1.2;">
					<span class="block">Mitra Strategis Industri</span>
					<span class="block">Hiburan Modern di Indonesia</span>
				</h2>
				
				<p class="text-gray-600 mb-4 md:mb-6 leading-relaxed text-sm md:text-base">
					PT Habibah Kreasi Indonesia adalah perusahaan integrasi layanan hiburan yang bergerak pada dua pilar utama Promosi Acara dan Solusi Manajemen Tiket.
				</p>
				
				<p class="text-gray-600 mb-6 md:mb-8 leading-relaxed text-sm md:text-base">
					Kami percaya bahwa kesuksesan sebuah event tidak hanya diukur dari siapa yang tampil di atas panggung, tetapi juga seberapa mulus pengalaman audiens sejak klik pertama pembelian tiket. Melalui infrastruktur teknologi yang adaptif dan tim produksi yang berpengalaman, kami menjawab tantangan industri akan kebutuhan sistem yang aman serta eksekusi lapangan yang presisi.
				</p>
				
				<div>
					<button class="bg-blue-600 text-white px-6 md:px-8 py-3 rounded-md font-semibold hover:bg-blue-700 transition-colors text-sm md:text-base inline-block">
						Pelajari Lebih Lanjut
					</button>
				</div>
			</div>
			
			<!-- Right Column - Image with Blue Border Effect (LEFT SIDE) -->
			<div class="relative order-first md:order-last min-h-[500px] md:min-h-[600px]">
				<!-- Blue border background - positioned to the LEFT and slightly down -->
				<div class="absolute inset-0 bg-blue-600 rounded-lg transform -translate-x-4 translate-y-4 md:-translate-x-6 md:translate-y-6"></div>
				<!-- Image - taller with better aspect ratio -->
				<div class="relative rounded-lg overflow-hidden shadow-xl h-full">
					<img 
						src="/image2.jpg" 
						alt="Event Habibah Kreasi" 
						class="w-full h-full rounded-lg object-cover object-center" 
					/>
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

		<div class="grid md:grid-cols-2 gap-6 md:gap-8 mx-auto" style="max-width: 90rem;">
			<!-- FASTicket Card -->
			<div class="bg-blue-600 text-white rounded-2xl p-6 md:p-10 hover:shadow-xl transition-shadow">
				<div class="mb-4 md:mb-6">
					<img src="/image4.png" alt="FASTicket" style="width: 152px; height: 23.74px;" />
				</div>
				<h3 class="text-2xl md:text-3xl font-bold mb-4 md:mb-6">Smart Ticketing<br />Ecosystem</h3>
				<p class="text-blue-50 mb-6 md:mb-8 leading-relaxed text-sm md:text-base">
					Kami membangun platform ticketing yang dirancang untuk menangani lonjakan trafik masif tanpa mengorbankan kenyamanan pengguna.
				</p>
				<a href="#" class="inline-flex items-center text-white hover:gap-3 transition-all text-sm md:text-base">
					Pelajari Selengkapnya
					<svg class="w-5 h-5 ml-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"></path>
					</svg>
				</a>
			</div>

			<!-- Concert Promotion Card -->
			<div class="bg-blue-600 text-white rounded-2xl p-6 md:p-10 hover:shadow-xl transition-shadow">
				<div class="mb-4 md:mb-6">
					<img src="/image5.png" alt="Habibah Kreasi Entertainment" style="width: 152px; height: 35px;" />
				</div>
				<h3 class="text-2xl md:text-3xl font-bold mb-4 md:mb-6">Concert Promotion<br />& Production</h3>
				<p class="text-blue-50 mb-6 md:mb-8 leading-relaxed text-sm md:text-base">
					Dari festival musik berskala masif hingga konser intim yang eksklusif, setiap detail produksi diperhitungkan untuk menciptakan memori kolektif yang mendalam.
				</p>
				<a href="#" class="inline-flex items-center text-white hover:gap-3 transition-all text-sm md:text-base">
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
<section id="layanan" class="py-12 md:py-20 bg-white">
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

		<div class="grid sm:grid-cols-2 gap-6 md:gap-8 mx-auto" style="max-width: 90rem;">
			<!-- Service 1: Event Management -->
			<div class="rounded-2xl p-6 md:p-8 hover:shadow-lg transition-shadow" style="background-color: #eef4ff;">
				<div class="mb-4">
					<img src="/image6.png" alt="Event Management" style="width: 64px; height: 64px;" />
				</div>
				<h3 class="text-base md:text-lg font-bold text-gray-900 mb-3">Event Management & Production</h3>
				<p class="text-gray-600 text-sm leading-relaxed" style="display: -webkit-box; -webkit-line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden; line-height: 1.6;">
					Manajemen operasional acara yang presisi untuk mengubah konsep menjadi realitas panggung yang megah. Kami memastikan setiap detail teknis berjalan sesuai standar keselamatan dan kualitas artistik tertinggi.
				</p>
			</div>

			<!-- Service 2: Digital Ticketing -->
			<div class="rounded-2xl p-6 md:p-8 hover:shadow-lg transition-shadow" style="background-color: #eef4ff;">
				<div class="mb-4">
					<img src="/image7.png" alt="Digital Ticketing" style="width: 64px; height: 64px;" />
				</div>
				<h3 class="text-base md:text-lg font-bold text-gray-900 mb-3">Digital Ticketing System</h3>
				<p class="text-gray-600 text-sm leading-relaxed" style="display: -webkit-box; -webkit-line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden; line-height: 1.6;">
					Solusi manajemen tiket berbasis teknologi yang aman, stabil, dan terintegrasi secara real-time. Sistem kami dirancang tangguh menangani trafik tinggi sekaligus mencegah praktik pemalsuan tiket melalui validasi canggih.
				</p>
			</div>

			<!-- Service 3: Promotional Branding -->
			<div class="rounded-2xl p-6 md:p-8 hover:shadow-lg transition-shadow" style="background-color: #eef4ff;">
				<div class="mb-4">
					<img src="/image8.png" alt="Promotional Branding" style="width: 64px; height: 64px;" />
				</div>
				<h3 class="text-base md:text-lg font-bold text-gray-900 mb-3">Promotional Branding & Activation</h3>
				<p class="text-gray-600 text-sm leading-relaxed" style="display: -webkit-box; -webkit-line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden; line-height: 1.6;">
					Membangun identitas visual yang kuat agar event Anda menancap di benak penonton sejak pandangan pertama. Kami merancang strategi branding kreatif yang diterjemahkan ke dalam materi promosi digital maupun aktivasi fisik.
				</p>
			</div>

			<!-- Service 4: Partnership -->
			<div class="rounded-2xl p-6 md:p-8 hover:shadow-lg transition-shadow" style="background-color: #eef4ff;">
				<div class="mb-4">
					<img src="/image9.png" alt="Partnership" style="width: 64px; height: 64px;" />
				</div>
				<h3 class="text-base md:text-lg font-bold text-gray-900 mb-3">Partnership & Sponsorship</h3>
				<p class="text-gray-600 text-sm leading-relaxed" style="display: -webkit-box; -webkit-line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden; line-height: 1.6;">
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
						src="https://www.youtube.com/embed/xeI6xrcZrIc?rel=0&modestbranding=1
"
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
						src="https://www.youtube.com/embed/WdVTlcMVHYE?rel=0&modestbranding=1"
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
						src="https://www.youtube.com/embed/N09cQp1ylLU?rel=0&modestbranding=1"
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
						src="https://www.youtube.com/embed/1_rMvezqnUQ?rel=0&modestbranding=1"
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
<section id="portofolio" class="py-16 md:py-24 bg-white">
	<div class="container mx-auto px-4">
		<div class="text-center mb-8 md:mb-12">
			<div class="inline-block mb-4">
				<div class="px-4 py-2 border border-blue-600 text-blue-600 rounded font-medium text-xs md:text-sm">
					MITRA KAMI
				</div>
			</div>
			<h2 class="text-2xl md:text-3xl lg:text-4xl font-bold text-gray-900 px-4">
				Mitra Kami di Dunia Hiburan
			</h2>
		</div>

		<div class="grid grid-cols-2 md:grid-cols-4 gap-4 md:gap-6 mx-auto" style="max-width: 90rem;">
			{#each Array(4) as _, i}
				<div class="bg-blue-50 rounded-xl p-6 md:p-8 flex items-center justify-center hover:shadow-md transition-shadow">
					<img src="/image10.png" alt="FASTicket" style="width: 166.46px; height: 26px;" />
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- CTA Section -->
<section id="hubungi" class="py-16 md:py-32 bg-blue-600 text-white">
	<div class="container mx-auto px-4 text-center">
		<h2 class="text-2xl md:text-4xl lg:text-5xl mb-8 md:mb-12 leading-tight px-4 font-bold">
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
			<div class="text-xs md:text-sm text-white text-center md:text-left">
				Copyright © 2026 Habibah Kreasi
			</div>

			<!-- Links -->
			<div class="flex flex-col sm:flex-row items-center gap-4 sm:gap-6 text-xs md:text-sm">
				<a href="#" class="text-white hover:text-blue-100 transition-colors">Ikuti Kami</a>
				<a href="#" class="flex items-center gap-2 text-white hover:text-blue-100 transition-colors">
					<div class="w-6 h-6 bg-white rounded-full flex items-center justify-center">
						<svg class="w-4 h-4" fill="#1e3a8a" viewBox="0 0 24 24">
							<path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
						</svg>
					</div>
					FASTicket
				</a>
				<a href="#" class="flex items-center gap-2 text-white hover:text-blue-100 transition-colors">
					<div class="w-6 h-6 bg-white rounded-full flex items-center justify-center">
						<svg class="w-4 h-4" fill="#1e3a8a" viewBox="0 0 24 24">
							<path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
						</svg>
					</div>
					Habibah Kreasi
				</a>
			</div>
		</div>
	</div>
</footer>

<style>
	html {
		scroll-behavior: smooth;
	}
	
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