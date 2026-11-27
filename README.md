<!DOCTYPE html>

<html class="dark" lang="id"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Aprilia Santika Dharma | Portfolio</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Inter:wght@400;600&family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@100..900&family=Playfair+Display:wght@100..900&display=swap" rel="stylesheet"/>
<script id="tailwind-config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    "colors": {
                        "on-primary-container": "#554300",
                        "on-tertiary-fixed": "#1d182e",
                        "tertiary-container": "#b7afcb",
                        "primary-fixed": "#ffe088",
                        "on-error-container": "#ffdad6",
                        "surface-variant": "#333535",
                        "outline": "#99907c",
                        "inverse-primary": "#735c00",
                        "on-surface-variant": "#d0c5af",
                        "on-primary-fixed": "#241a00",
                        "surface-bright": "#38393a",
                        "on-surface": "#e2e2e2",
                        "primary": "#f2ca50",
                        "surface-container-low": "#1a1c1c",
                        "tertiary-fixed-dim": "#cbc2df",
                        "surface": "#121414",
                        "secondary": "#fff9ef",
                        "surface-dim": "#121414",
                        "on-secondary-container": "#725f00",
                        "background": "#0F0A1F",
                        "secondary-fixed-dim": "#e9c400",
                        "error": "#ffb4ab",
                        "surface-container-high": "#282a2b",
                        "primary-container": "#d4af37",
                        "on-secondary-fixed-variant": "#544600",
                        "on-tertiary": "#332d44",
                        "secondary-fixed": "#ffe16d",
                        "surface-container-lowest": "#0c0f0f",
                        "surface-container-highest": "#333535",
                        "on-tertiary-fixed-variant": "#49435b",
                        "on-secondary": "#3a3000",
                        "error-container": "#93000a",
                        "secondary-container": "#ffdb3c",
                        "on-tertiary-container": "#48425a",
                        "on-secondary-fixed": "#221b00",
                        "tertiary": "#d3cae8",
                        "outline-variant": "#4d4635",
                        "on-primary-fixed-variant": "#574500",
                        "surface-container": "#1e2020",
                        "inverse-on-surface": "#2f3131",
                        "surface-tint": "#e9c349",
                        "tertiary-fixed": "#e7defc",
                        "on-background": "#e2e2e2",
                        "on-primary": "#3c2f00",
                        "on-error": "#690005",
                        "inverse-surface": "#e2e2e2",
                        "primary-fixed-dim": "#e9c349"
                    },
                    "borderRadius": {
                        "DEFAULT": "0.125rem",
                        "lg": "0.25rem",
                        "xl": "0.5rem",
                        "full": "0.75rem"
                    },
                    "spacing": {
                        "margin-desktop": "64px",
                        "section-gap": "120px",
                        "container-max": "1280px",
                        "gutter": "32px",
                        "unit": "8px",
                        "margin-mobile": "24px"
                    },
                    "fontFamily": {
                        "headline-xl": ["Playfair Display"],
                        "label-sm": ["Inter"],
                        "display-lg": ["Playfair Display"],
                        "headline-lg": ["Playfair Display"],
                        "display-lg-mobile": ["Playfair Display"],
                        "body-lg": ["Inter"],
                        "body-md": ["Inter"]
                    },
                    "fontSize": {
                        "headline-xl": ["48px", {"lineHeight": "56px", "fontWeight": "600"}],
                        "label-sm": ["12px", {"lineHeight": "16px", "letterSpacing": "0.1em", "fontWeight": "600"}],
                        "display-lg": ["72px", {"lineHeight": "84px", "letterSpacing": "-0.02em", "fontWeight": "700"}],
                        "display-lg-mobile": ["48px", {"lineHeight": "56px", "fontWeight": "700"}],
                        "headline-lg": ["32px", {"lineHeight": "40px", "fontWeight": "600"}],
                        "body-lg": ["18px", {"lineHeight": "28px", "fontWeight": "400"}],
                        "body-md": ["16px", {"lineHeight": "24px", "fontWeight": "400"}]
                    }
                },
            },
        }
    </script>
<style>
        body {
            background-color: #0F0A1F;
            color: #e2e2e2;
            scroll-behavior: smooth;
        }
        .glass-panel {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(212, 175, 55, 0.1);
        }
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }
        .hide-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .hide-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="selection:bg-primary-container selection:text-on-primary-container">
<!-- TopAppBar -->
<header class="fixed top-0 w-full z-50 bg-surface/10 backdrop-blur-md border-b border-primary/20 flex justify-between items-center px-6 md:px-margin-desktop h-20">
<div class="font-headline-lg-mobile text-headline-lg-mobile font-bold tracking-widest text-primary">ASD</div>
<nav class="hidden md:flex gap-8">
<a class="font-label-sm text-label-sm text-on-surface-variant hover:text-primary transition-colors uppercase" href="#about">About</a>
<a class="font-label-sm text-label-sm text-on-surface-variant hover:text-primary transition-colors uppercase" href="#gallery">Dance</a>
<a class="font-label-sm text-label-sm text-on-surface-variant hover:text-primary transition-colors uppercase" href="#coding">Coding</a>
<a class="font-label-sm text-label-sm text-on-surface-variant hover:text-primary transition-colors uppercase" href="#contact">Contact</a>
</nav>
<button class="material-symbols-outlined text-primary md:hidden">menu</button>
<div class="hidden md:block">
<span class="material-symbols-outlined text-primary">person</span>
</div>
</header>
<!-- Hero Section -->
<section class="relative h-screen w-full flex items-center justify-center overflow-hidden">
<div class="absolute inset-0 z-0">
<div class="w-full h-full bg-cover bg-center" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuA9vNRv_qT_71qQ6uJb79ZLJ_mffdnmQyy9rs4TCP9F5TmFssHMn2_uCOCljNAvPAS_ybXJv_QTGL7jMDxh08k_BRuytyF-I_Z39xoI7ZlZ3TaNZtFPFsQKFUIWTIspBmqW-XpoBVM1RbYPKlMeBeta9PUyfwD_OB043lVx_6vN0q92pHxTHs6zyPq20xGEfauuXoM0Pr-dSv2h9XbGGS3IniklDYr0rPWdCjJOdf6yuDc2UA3UfUy5qY63xSX5Y8tCXfsNTscqajI')"></div>
<div class="absolute inset-0 bg-gradient-to-t from-[#0F0A1F] via-[#0F0A1F]/40 to-transparent"></div>
</div>
<div class="relative z-10 text-center px-margin-mobile">
<h1 class="font-display-lg-mobile md:font-display-lg text-display-lg-mobile md:text-display-lg text-primary mb-4 drop-shadow-2xl">
                Hi, I'm Aprilia Santika Dharma
            </h1>
<p class="font-headline-lg text-headline-lg text-secondary opacity-90 mb-12 italic">
                Dancer & Tech Learner
            </p>
<a class="inline-block bg-primary-container text-on-primary-container px-10 py-4 rounded-full font-label-sm text-label-sm uppercase tracking-widest hover:scale-105 transition-transform duration-300" href="#gallery">
                Lihat Karya Saya
            </a>
</div>
<div class="absolute bottom-10 left-1/2 -translate-x-1/2 animate-bounce">
<span class="material-symbols-outlined text-primary text-3xl">expand_more</span>
</div>
</section>
<!-- Section 2: About Me & Education -->
<section class="py-section-gap px-margin-mobile md:px-margin-desktop max-w-container-max mx-auto" id="about">
<div class="grid grid-cols-1 lg:grid-cols-2 gap-gutter items-center">
<div class="space-y-8">
<h2 class="font-headline-xl text-headline-xl text-primary border-l-4 border-primary pl-6">The Journey</h2>
<p class="font-body-lg text-body-lg text-on-surface leading-relaxed">
                    Menyeimbangkan ritme gerakan tari dengan logika pemrograman adalah hasrat saya. Sebagai siswi di <span class="text-primary font-bold">SMA Stella Duce 1</span>, saya mengeksplorasi dunia di mana ekspresi artistik bertemu dengan presisi teknis.
                </p>
<p class="font-body-md text-body-md text-on-surface-variant">
                    Bagi saya, setiap baris kode adalah koreografi yang harus dijalankan dengan sempurna, dan setiap gerakan tari adalah algoritma emosi yang kompleks.
                </p>
</div>
<div class="glass-panel p-8 rounded-xl">
<h3 class="font-headline-lg text-headline-lg text-primary mb-6">Education</h3>
<div class="space-y-4">
<div class="flex justify-between items-center border-b border-outline-variant/30 pb-4 hover:bg-white/5 transition-colors p-2 rounded">
<div>
<p class="font-body-lg text-body-lg font-semibold text-secondary">SMA Stella Duce 1</p>
<p class="font-label-sm text-label-sm text-on-surface-variant uppercase">Current Studies</p>
</div>
<span class="material-symbols-outlined text-primary-container">school</span>
</div>
<div class="flex justify-between items-center border-b border-outline-variant/30 pb-4 hover:bg-white/5 transition-colors p-2 rounded">
<div>
<p class="font-body-lg text-body-lg font-semibold text-secondary">SMP Pangudin Luhur 1</p>
<p class="font-label-sm text-label-sm text-on-surface-variant uppercase">Junior High School</p>
</div>
<span class="material-symbols-outlined text-on-surface-variant">check_circle</span>
</div>
<div class="flex justify-between items-center border-b border-outline-variant/30 pb-4 hover:bg-white/5 transition-colors p-2 rounded">
<div>
<p class="font-body-lg text-body-lg font-semibold text-secondary">SD Budi Utama</p>
<p class="font-label-sm text-label-sm text-on-surface-variant uppercase">Elementary School</p>
</div>
<span class="material-symbols-outlined text-on-surface-variant">check_circle</span>
</div>
</div>
</div>
</div>
</section>
<!-- Section 3: Dance Gallery -->
<section class="py-section-gap bg-surface-container-lowest" id="gallery">
<div class="px-margin-mobile md:px-margin-desktop max-w-container-max mx-auto">
<div class="flex flex-col md:flex-row justify-between items-end mb-16 gap-4">
<div>
<h2 class="font-headline-xl text-headline-xl text-primary">Dance Gallery</h2>
<p class="font-body-md text-body-md text-on-surface-variant mt-2">A record of movement and cultural expression.</p>
</div>
<div class="glass-panel px-6 py-3 rounded-full border-primary/40 flex items-center gap-3">
<span class="material-symbols-outlined text-primary">emoji_events</span>
<span class="font-label-sm text-label-sm uppercase tracking-tighter text-primary">Juara Tari Nasional</span>
</div>
</div>
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
<!-- Gallery Item 1 -->
<div class="group relative aspect-[3/4] overflow-hidden rounded-xl bg-surface-container">
<img class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700" data-alt="A cinematic medium shot of a traditional Indonesian dancer in mid-movement, wearing intricate golden headdress and vibrant batik costume. The background is a dark theatrical stage with a soft spotlight creating dramatic shadows. The mood is sophisticated and avant-garde, consistent with a premium deep purple and gold portfolio aesthetic." src="https://lh3.googleusercontent.com/aida-public/AB6AXuDxzLqXHI4HWOrq-VEaoCRBUx6SyHeEkNT9A7HFSz6Gu2ZE_-FljHvV7sJVL_vl7-pBfxOLxRdYKh6r6G1cRIHeY4ouMvdqOHYlg1mA2FIPZ5B_e6oDy4OFR6Y3H8ckRUNiOzUlSMpa7FrMVK4FKfTBl3l0s1fy8lw-N2ad8TPf16BrfkfLSItsFHS0Bcpdbip0wkFApjdLPV7zGP-nq6jw_XQuY704Tf86x7TgKd2ifPghPgdU5JsJx7qc8GzYv6Z3EqcQJr1NlXU"/>
<div class="absolute inset-0 bg-gradient-to-t from-background to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex flex-col justify-end p-6">
<p class="font-label-sm text-label-sm text-primary uppercase mb-1">Performance</p>
<h4 class="font-headline-lg text-headline-lg text-secondary">Cultural Soul</h4>
</div>
</div>
<!-- Gallery Item 2 -->
<div class="group relative aspect-[3/4] overflow-hidden rounded-xl bg-surface-container lg:mt-12">
<img class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700" data-alt="Dynamic shot of a dancer performing a contemporary routine, captured in a burst of motion blur. The lighting uses warm gold accents against a deep violet background. Minimalist studio setting with professional stage lighting reflecting off the polished floor. High contrast and theatrical atmosphere for a premium artistic feel." src="https://lh3.googleusercontent.com/aida-public/AB6AXuDsJs86BrrPeyuMmC4psjXSp0AnDVREgimyWiSJhs6ApM7TD6G5fy71PcF6321uSuoT3Wssh1sJdnmqmHpnlcgraN2hRjnzpSJtsZJSsWSXOTaifeOJa9LOSucWCAjtKkn8n1eiiz3jKYkIInjaWg8dpIP-OK8V2s8j6iLJCJLhSOULeIkR5OxjMYLrZeHrJGIh3K7E3etRSF5MYAVvZx5NBnH_B5uFvWFiX_tu7Pn9uBOBWps5zIjo34q8i_yqAZGTsP62Kbmr01k"/>
<div class="absolute inset-0 bg-gradient-to-t from-background to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex flex-col justify-end p-6">
<p class="font-label-sm text-label-sm text-primary uppercase mb-1">Contemporary</p>
<h4 class="font-headline-lg text-headline-lg text-secondary">Fluid Logic</h4>
</div>
</div>
<!-- Gallery Item 3 -->
<div class="group relative aspect-[3/4] overflow-hidden rounded-xl bg-surface-container">
<img class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700" data-alt="Close-up detail of a dancer's hand gestures, showing delicate movements and traditional rings. The lighting is low-key with golden highlights tracing the silhouette. A sophisticated and mysterious atmosphere that feels both technically precise and artistically profound. Dark, moody color palette of royal purples and golds." src="https://lh3.googleusercontent.com/aida-public/AB6AXuB1UHa_GohxpjnsxR8PzItQlE2nMhvAYtwYENjLIgI0obXde64iP2zkxhtxKjKS01VN8x0NDX7Qrm1RwVMnLMbPbUlK2A2jaEM_gubJCuSinOMWL6E0f6JgqWJaJ9ZIbZG95zc_oPe4TPG2tbS_zWug6WDlHP3OCbQ7AWywSi_VEDV74ZZLVIyhJfDGNAz04XJkBpyYHzMpMkisyCz4eX3geXgy2NhM44O21JQqYoE9Z17wH-H1KoKZx7fOSirJTA6J4_S9-bzCDJI"/>
<div class="absolute inset-0 bg-gradient-to-t from-background to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex flex-col justify-end p-6">
<p class="font-label-sm text-label-sm text-primary uppercase mb-1">National Stage</p>
<h4 class="font-headline-lg text-headline-lg text-secondary">Gold Winner</h4>
</div>
</div>
</div>
</div>
</section>
<!-- Section 4: Coding Showcase -->
<section class="py-section-gap px-margin-mobile md:px-margin-desktop overflow-hidden" id="coding">
<div class="max-w-container-max mx-auto">
<h2 class="font-headline-xl text-headline-xl text-primary mb-16 text-center">Coding Showcase</h2>
<div class="flex overflow-x-auto gap-8 pb-12 hide-scrollbar snap-x snap-mandatory">
<!-- Project Card 1 -->
<div class="min-w-[320px] md:min-w-[450px] snap-center">
<div class="glass-panel p-8 rounded-2xl h-full flex flex-col">
<div class="w-full aspect-video rounded-lg mb-6 overflow-hidden relative border border-outline-variant/20">
<img class="w-full h-full object-cover" data-alt="A clean, minimalist web development tribute page displayed on a high-end laptop screen. The screen shows structured HTML code and a beautiful UI layout with a deep purple theme and gold typography. Background consists of a blurred developer workstation with soft ambient lighting and code snippets projected on a glass surface." src="https://lh3.googleusercontent.com/aida-public/AB6AXuB2rrYJ0irh6cismkxI2lKtQVEaajUfPPkvGfZnADvewKHJlGCls8Jt8agTnUhpBziZBM7c-00jV23IOAJHtLUw7-T-HNwB11kt6J8w1tdLF3V5ptPuyXAhJWpviF0d72714PiG9hFwaYjxeUt_XEYm6htrjoyg_6MVcOuemhkhYud0A5Uy2zZCAxg9lX55DLyTaGgdJcp1MPKioOgp_nPrtRFjiWqbMShnetpAMefSrG7GVc9XS6KkHwgXOwYS9oIytlpgxoi4MrQ"/>
<div class="absolute inset-0 flex items-center justify-center opacity-0 hover:opacity-100 transition-opacity bg-background/60 backdrop-blur-sm">
<span class="material-symbols-outlined text-primary text-5xl">code</span>
</div>
</div>
<h3 class="font-headline-lg text-headline-lg text-primary mb-3">Tribute Page</h3>
<p class="font-body-md text-body-md text-on-surface-variant flex-grow mb-6">
                            A focused HTML/CSS project dedicated to a personal inspiration, utilizing clean semantics and responsive layout principles.
                        </p>
<button class="w-full border border-primary text-primary py-3 rounded-full font-label-sm text-label-sm uppercase tracking-widest hover:bg-primary hover:text-on-primary transition-all">Lihat Demo Live</button>
</div>
</div>
<!-- Project Card 2 -->
<div class="min-w-[320px] md:min-w-[450px] snap-center">
<div class="glass-panel p-8 rounded-2xl h-full flex flex-col">
<div class="w-full aspect-video rounded-lg mb-6 overflow-hidden relative border border-outline-variant/20">
<img class="w-full h-full object-cover" data-alt="UI design for a modern calculator application using HTML and Flexbox. The design features glassmorphic buttons, vibrant gold accents for operators, and a dark purple background. Sleek, minimalist interface inspired by premium luxury branding. Presented as a digital render on a mobile device mockup." src="https://lh3.googleusercontent.com/aida-public/AB6AXuAIQFh9aEsasKfTHK5JJt378sUsQ_DSzCDCC3L4azR50ZVfcWX07pfT2nkzIn0xtAo0XtUWY3FJXJ0tvTGhG6xWY5i9Ry21pipsoT6zAuzEm0zq25HevI8GxRZ2vgckDaEdxJXR5elB6mEyKTEsdaxBR99eIjNwlILHi0fqTwXL4atGkvSRksPhnQEvlsTHRGSCQER1nfKJIfww-OGbHWPD8XOZSfoIzBTe1RG1-7v-Uix9Y6xWZCP7UNxV4bAp0PVDL6Ihb0L93ak"/>
<div class="absolute inset-0 flex items-center justify-center opacity-0 hover:opacity-100 transition-opacity bg-background/60 backdrop-blur-sm">
<span class="material-symbols-outlined text-primary text-5xl">calculate</span>
</div>
</div>
<h3 class="font-headline-lg text-headline-lg text-primary mb-3">Simple Calculator UI</h3>
<p class="font-body-md text-body-md text-on-surface-variant flex-grow mb-6">
                            Mastering CSS Flexbox to create a pixel-perfect, interactive calculator interface with dark-mode glass styling.
                        </p>
<button class="w-full border border-primary text-primary py-3 rounded-full font-label-sm text-label-sm uppercase tracking-widest hover:bg-primary hover:text-on-primary transition-all">Lihat Demo Live</button>
</div>
</div>
<!-- Project Card 3 -->
<div class="min-w-[320px] md:min-w-[450px] snap-center">
<div class="glass-panel p-8 rounded-2xl h-full flex flex-col">
<div class="w-full aspect-video rounded-lg mb-6 overflow-hidden relative border border-outline-variant/20">
<img class="w-full h-full object-cover" data-alt="A premium landing page design for a high-end coffee brand named Kopi. The layout uses CSS Grid for asymmetric, gallery-style sections. The aesthetic features deep roasted coffee tones, gold accents, and high-resolution lifestyle imagery of brewing. Modern, sleek, and highly structured web design showcase." src="https://lh3.googleusercontent.com/aida-public/AB6AXuBt9D_KoyVQ3jWXVp7xhsbKT7Xjz6KrcufY0NMuhctfyfU2Hc05bfCiVxS8wY2Vs_K48OYC5ZU1TLcR7hcoZ6chy965DXmlwdgahAow7CK4LjkRdrh2XajulxiZTVpqZ2-VJjcbJmgGvd97KllncggbziYpnko6uTnHNvPLARaA88wP82UrJ4ZM6FsIDvUHtmhU0PMxnkDdKJo166jL0lvmzAZoiaoxYNx-3kBTVw_lRFJ2d3znWXH3f8bzxikFfjQURZRg0qrApU8"/>
<div class="absolute inset-0 flex items-center justify-center opacity-0 hover:opacity-100 transition-opacity bg-background/60 backdrop-blur-sm">
<span class="material-symbols-outlined text-primary text-5xl">web</span>
</div>
</div>
<h3 class="font-headline-lg text-headline-lg text-primary mb-3">Landing Page Kopi</h3>
<p class="font-body-md text-body-md text-on-surface-variant flex-grow mb-6">
                            An advanced layout utilizing CSS Grid to showcase product aesthetics through a sophisticated, multi-column story flow.
                        </p>
<button class="w-full border border-primary text-primary py-3 rounded-full font-label-sm text-label-sm uppercase tracking-widest hover:bg-primary hover:text-on-primary transition-all">Lihat Demo Live</button>
</div>
</div>
</div>
</div>
</section>
<!-- Section 5: Contact -->
<section class="py-section-gap px-margin-mobile md:px-margin-desktop bg-surface-container-low" id="contact">
<div class="max-w-4xl mx-auto">
<div class="text-center mb-16">
<h2 class="font-headline-xl text-headline-xl text-primary mb-4">Connect With Me</h2>
<p class="font-body-lg text-body-lg text-on-surface-variant">Whether for performances or tech collaborations, I'd love to hear from you.</p>
</div>
<div class="grid grid-cols-1 md:grid-cols-2 gap-12">
<form class="space-y-6">
<div>
<label class="block font-label-sm text-label-sm text-primary uppercase mb-2">Name</label>
<input class="w-full bg-surface-container-high border-none rounded-lg focus:ring-2 focus:ring-primary text-on-surface" placeholder="Your Name" type="text"/>
</div>
<div>
<label class="block font-label-sm text-label-sm text-primary uppercase mb-2">Email</label>
<input class="w-full bg-surface-container-high border-none rounded-lg focus:ring-2 focus:ring-primary text-on-surface" placeholder="email@example.com" type="email"/>
</div>
<div>
<label class="block font-label-sm text-label-sm text-primary uppercase mb-2">Message</label>
<textarea class="w-full bg-surface-container-high border-none rounded-lg focus:ring-2 focus:ring-primary text-on-surface" placeholder="How can I help you?" rows="4"></textarea>
</div>
<button class="w-full bg-primary text-on-primary py-4 rounded-full font-label-sm text-label-sm uppercase tracking-widest font-bold" type="submit">Send Message</button>
</form>
<div class="flex flex-col justify-between">
<div class="space-y-8">
<h4 class="font-headline-lg text-headline-lg text-secondary">Social Spaces</h4>
<div class="grid grid-cols-2 gap-4">
<a class="flex items-center gap-3 p-4 glass-panel rounded-xl hover:bg-primary/10 transition-colors" href="#">
<span class="material-symbols-outlined text-primary">camera_alt</span>
<span class="font-label-sm text-label-sm uppercase">Instagram</span>
</a>
<a class="flex items-center gap-3 p-4 glass-panel rounded-xl hover:bg-primary/10 transition-colors" href="#">
<span class="material-symbols-outlined text-primary">play_circle</span>
<span class="font-label-sm text-label-sm uppercase">TikTok</span>
</a>
<a class="flex items-center gap-3 p-4 glass-panel rounded-xl hover:bg-primary/10 transition-colors" href="#">
<span class="material-symbols-outlined text-primary">work</span>
<span class="font-label-sm text-label-sm uppercase">LinkedIn</span>
</a>
<a class="flex items-center gap-3 p-4 glass-panel rounded-xl hover:bg-primary/10 transition-colors" href="#">
<span class="material-symbols-outlined text-primary">terminal</span>
<span class="font-label-sm text-label-sm uppercase">GitHub</span>
</a>
</div>
</div>
<div class="p-8 glass-panel rounded-2xl border-primary/20 mt-8">
<div class="flex items-center gap-4 text-primary mb-4">
<span class="material-symbols-outlined">location_on</span>
<span class="font-label-sm text-label-sm uppercase">Based in Yogyakarta</span>
</div>
<p class="font-body-md text-body-md text-on-surface-variant">
                            Available for local performances and remote web projects. Let's create something extraordinary.
                        </p>
</div>
</div>
</div>
</div>
</section>
<!-- Footer -->
<footer class="bg-surface-container-lowest border-t border-outline-variant/5 py-12 px-margin-mobile flex flex-col items-center gap-4">
<div class="font-headline-lg text-headline-lg text-primary">ASD</div>
<div class="flex gap-6">
<a class="font-label-sm text-label-sm text-on-surface-variant hover:text-secondary opacity-90 transition-opacity" href="#">Privacy Policy</a>
<a class="font-label-sm text-label-sm text-on-surface-variant hover:text-secondary opacity-90 transition-opacity" href="#">Terms of Service</a>
<a class="font-label-sm text-label-sm text-on-surface-variant hover:text-secondary opacity-90 transition-opacity" href="#">Performance Bookings</a>
</div>
<p class="font-body-md text-body-md text-on-surface-variant mt-4">
            © 2024 Aprilia Santika Dharma. All rights reserved.
        </p>
</footer>
<!-- Mobile Navigation Bar -->
<div class="md:hidden fixed bottom-0 w-full z-50 bg-surface-dim/80 backdrop-blur-xl border-t border-outline-variant/10 flex justify-around items-center h-16 px-4 shadow-2xl">
<a class="bg-primary/20 text-primary rounded-full p-2 scale-110" href="#">
<span class="material-symbols-outlined">home</span>
</a>
<a class="text-on-surface-variant p-2 hover:text-primary transition-colors" href="#gallery">
<span class="material-symbols-outlined">palette</span>
</a>
<a class="text-on-surface-variant p-2 hover:text-primary transition-colors" href="#coding">
<span class="material-symbols-outlined">code</span>
</a>
<a class="text-on-surface-variant p-2 hover:text-primary transition-colors" href="#contact">
<span class="material-symbols-outlined">person</span>
</a>
</div>
<script>
        // Micro-interaction for gallery hover scaling
        document.querySelectorAll('.group').forEach(item => {
            item.addEventListener('mouseenter', () => {
                const img = item.querySelector('img');
                if (img) img.style.transform = 'scale(1.1)';
            });
            item.addEventListener('mouseleave', () => {
                const img = item.querySelector('img');
                if (img) img.style.transform = 'scale(1)';
            });
        });

        // Simple smooth scroll highlighting for nav
        window.addEventListener('scroll', () => {
            const sections = ['about', 'gallery', 'coding', 'contact'];
            let current = '';
            
            sections.forEach(section => {
                const element = document.getElementById(section);
                if (element) {
                    const sectionTop = element.offsetTop;
                    if (pageYOffset >= sectionTop - 100) {
                        current = section;
                    }
                }
            });

            document.querySelectorAll('nav a').forEach(a => {
                a.classList.remove('text-primary');
                a.classList.add('text-on-surface-variant');
                if (a.getAttribute('href').includes(current)) {
                    a.classList.add('text-primary');
                    a.classList.remove('text-on-surface-variant');
                }
            });
        });
    </script>
</body></html># firstproyek
