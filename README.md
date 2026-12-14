<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AME SUMI ART - Portfolio</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
        },
      },
    };
  </script>
  <style>
    /* Base black minimalist canvas */
    html, body {
      background-color: #000000;
      color: #ffffff;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      margin: 0;
      padding: 0;
      overflow-x: hidden;
    }

    /* Splash screen entrance & exit animations */
    @keyframes splashFadeOut {
      0% {
        opacity: 1;
        visibility: visible;
      }
      78% {
        opacity: 1;
        visibility: visible;
      }
      100% {
        opacity: 0;
        visibility: hidden;
      }
    }

    @keyframes titleReveal {
      0% {
        opacity: 0;
        transform: translateY(6px) scale(0.98);
      }
      35% {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
      100% {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    @keyframes starPop {
      0% {
        opacity: 0;
        transform: translate(-50%, -50%) scale(0.1) rotate(-25deg);
      }
      45% {
        opacity: 1;
        transform: translate(-50%, -50%) scale(1.15) rotate(8deg);
      }
      100% {
        opacity: 0.92;
        transform: translate(-50%, -50%) scale(1) rotate(0deg);
      }
    }

    @keyframes glintPulse {
      0%, 100% {
        opacity: 0;
        transform: translate(-50%, -50%) scale(0.3);
      }
      50% {
        opacity: 1;
        transform: translate(-50%, -50%) scale(1.25);
      }
    }

    @keyframes hoverStarFloat {
      0% {
        opacity: 0;
        transform: translate(-50%, -50%) scale(0.2) rotate(0deg);
      }
      50% {
        opacity: 1;
        transform: translate(calc(-50% + var(--dx)), calc(-50% + var(--dy))) scale(1.1) rotate(22deg);
      }
      100% {
        opacity: 0.85;
        transform: translate(calc(-50% + calc(var(--dx) * 1.15)), calc(-50% + calc(var(--dy) * 1.15))) scale(0.95) rotate(40deg);
      }
    }

    .splash-screen {
      animation: splashFadeOut 2.05s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .splash-title {
      animation: titleReveal 1.3s ease-out forwards;
    }

    .splash-star {
      position: absolute;
      pointer-events: none;
      opacity: 0;
      animation: starPop 0.95s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    .splash-glint {
      position: absolute;
      pointer-events: none;
      opacity: 0;
      animation: glintPulse 1.1s ease-in-out infinite;
    }

    /* Strictly visual commission button with star cursor on hover */
    .commission-btn {
      position: relative;
      background-color: #090909;
      border: 1px solid #262626;
      color: #ffffff;
      transition: box-shadow 0.25s ease, border-color 0.25s ease, background-color 0.25s ease;
      user-select: none;
    }

    .commission-btn:hover {
      background-color: #121212;
      border-color: #ffffff;
      box-shadow: 0 0 22px rgba(255, 255, 255, 0.32), 0 0 42px rgba(255, 255, 255, 0.14);
      cursor: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='28' height='28' viewBox='0 0 28 28'><polygon points='14,2 17.5,10.2 26.5,11 19.6,17 21.7,25.8 14,21.1 6.3,25.8 8.4,17 1.5,11 10.5,10.2' fill='%23ffffff' stroke='%23000000' stroke-width='1.2'/></svg>") 14 14, auto;
    }

    .commission-stars-layer {
      position: absolute;
      inset: -28px;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.22s ease;
      overflow: visible;
    }

    .commission-btn:hover .commission-stars-layer {
      opacity: 1;
    }

    .commission-btn:hover .hover-star {
      animation: hoverStarFloat 1.15s ease-out infinite alternate;
    }

    /* Next step button with luminous glow and multi-colored stars on hover */
    .next-step-btn {
      position: relative;
      background-color: #ffffff;
      border: 1px solid #ffffff;
      color: #000000;
      transition: box-shadow 0.25s ease, background-color 0.25s ease, transform 0.2s ease;
      user-select: none;
    }

    .next-step-btn:hover {
      background-color: #f5f5f5;
      box-shadow: 0 0 24px rgba(255, 255, 255, 0.45), 0 0 46px rgba(255, 255, 255, 0.18);
    }

    .next-stars-layer {
      position: absolute;
      inset: -26px;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.22s ease;
      overflow: visible;
    }

    .next-step-btn:hover .next-stars-layer {
      opacity: 1;
    }

    .next-step-btn:hover .hover-star {
      animation: hoverStarFloat 1.15s ease-out infinite alternate;
    }

    /* Smooth stage fade-in */
    @keyframes stageFadeIn {
      from {
        opacity: 0;
        transform: translateY(6px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .commission-stage-animate {
      animation: stageFadeIn 0.28s ease-out forwards;
    }

    /* Individual illustration viewer with side fade */
    .lightbox-backdrop {
      background: radial-gradient(ellipse at center, rgba(16, 16, 18, 0.72) 0%, rgba(0, 0, 0, 0.96) 58%, #000000 100%);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
    }

    .lightbox-side-fade {
      pointer-events: none;
      background: linear-gradient(
        to right,
        #000000 0%,
        rgba(0, 0, 0, 0.65) 18%,
        rgba(0, 0, 0, 0) 38%,
        rgba(0, 0, 0, 0) 62%,
        rgba(0, 0, 0, 0.65) 82%,
        #000000 100%
      );
    }
    .lightbox-artwork-frame > svg,
    .lightbox-artwork-frame > img {
      display: block;
      width: auto;
      height: auto;
      max-width: 100%;
      max-height: 100%;
      object-fit: contain;
    }
  </style>
</head>
<body class="bg-black text-white min-h-screen selection:bg-white selection:text-black">
  <!-- 1. SPLASH / WELCOME SCREEN -->
  <div
    id="splash-screen"
    class="splash-screen fixed inset-0 z-50 bg-black flex items-center justify-center px-4"
    aria-hidden="true"
  >
    <div id="splash-stage" class="relative flex items-center justify-center w-full max-w-xl h-56">
      <h1 class="splash-title text-2xl sm:text-4xl font-medium tracking-[0.26em] text-white text-center uppercase select-none">
        AME SUMI ART
      </h1>
      <!-- Multi-colored stars and luminous glints injected via JS -->
    </div>
  </div>

  <!-- MAIN PORTFOLIO CONTAINER -->
  <div id="main-portfolio" class="min-h-screen flex flex-col bg-black text-white">
    <!-- 2. TOP BAR (3 PARTS) -->
    <header class="w-full border-b border-neutral-900 bg-black">
      <div class="w-full max-w-[1600px] mx-auto px-4 sm:px-6 lg:px-8 py-4 sm:py-5 grid grid-cols-1 md:grid-cols-3 items-center gap-4">
        <!-- Top Left: Non-interactive status indicator -->
        <div class="flex items-center justify-center md:justify-start select-none pointer-events-none" aria-label="Estado de comisiones">
          <span class="inline-flex items-center gap-2.5 px-3 py-1.5 rounded-md border border-neutral-800 bg-neutral-950 text-[11px] sm:text-xs font-medium tracking-[0.16em] text-neutral-200 uppercase">
            <span class="w-2 h-2 rounded-full bg-emerald-400 inline-block" aria-hidden="true"></span>
            COMISIONES ABIERTAS
          </span>
        </div>

        <!-- Top Center: Brand Name -->
        <div class="flex items-center justify-center">
          <span class="text-sm sm:text-base font-medium tracking-[0.24em] text-white uppercase text-center select-none">
            AME SUMI ART
          </span>
        </div>

        <!-- Top Right: Commission request button -->
        <div class="flex items-center justify-center md:justify-end">
          <button
            id="open-commissions-btn"
            type="button"
            aria-label="Solicitar comisión"
            class="commission-btn inline-flex items-center gap-2.5 px-4 py-2 rounded-md text-[11px] sm:text-xs font-medium tracking-[0.14em] uppercase"
          >
            <!-- Many multi-colored stars around button on hover -->
            <span id="commission-stars-layer" class="commission-stars-layer" aria-hidden="true"></span>

            <!-- Small thin brush icon next to text -->
            <svg
              class="w-3.5 h-3.5 text-white shrink-0"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.5"
              stroke-linecap="round"
              stroke-linejoin="round"
              aria-hidden="true"
            >
              <path d="M18.5 2.5a2.12 2.12 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z" />
              <path d="M8.5 14.5c-2.2 0-4.5 1.3-4.5 3.5 0 1.4-1 2.5-2.5 2.5 1.8 1.5 4.2 1.5 6 0 1.3-1.1 2-2.6 2-4.2" />
            </svg>
            <span>SOLICITAR COMISIÓN</span>
          </button>
        </div>
      </div>
    </header>

    <!-- 3. MAIN GALLERY & CATEGORY FILTERS -->
    <main class="flex-1 w-full max-w-7xl mx-auto px-4 sm:px-8 pt-8 sm:pt-12 pb-16">
      <!-- Category Filter Buttons -->
      <nav
        aria-label="Categorías de ilustraciones"
        class="flex flex-wrap items-center justify-center gap-2 sm:gap-3 mb-8 sm:mb-10"
      >
        <button
          type="button"
          data-filter="Todo"
          class="filter-btn px-4 py-2 rounded-md text-xs sm:text-sm tracking-[0.1em] uppercase border border-white bg-white text-black font-medium transition-colors"
        >
          Todo
        </button>
        <button
          type="button"
          data-filter="Fanart"
          class="filter-btn px-4 py-2 rounded-md text-xs sm:text-sm tracking-[0.1em] uppercase border border-neutral-800 bg-black text-neutral-300 hover:border-neutral-500 hover:text-white transition-colors"
        >
          Fanart
        </button>
        <button
          type="button"
          data-filter="Estilo FHS"
          class="filter-btn px-4 py-2 rounded-md text-xs sm:text-sm tracking-[0.1em] uppercase border border-neutral-800 bg-black text-neutral-300 hover:border-neutral-500 hover:text-white transition-colors"
        >
          Estilo FHS
        </button>
        <button
          type="button"
          data-filter="Mi estilo"
          class="filter-btn px-4 py-2 rounded-md text-xs sm:text-sm tracking-[0.1em] uppercase border border-neutral-800 bg-black text-neutral-300 hover:border-neutral-500 hover:text-white transition-colors"
        >
          Mi estilo
        </button>
        <button
          type="button"
          data-filter="Selfship"
          class="filter-btn px-4 py-2 rounded-md text-xs sm:text-sm tracking-[0.1em] uppercase border border-neutral-800 bg-black text-neutral-300 hover:border-neutral-500 hover:text-white transition-colors"
        >
          Selfship
        </button>
        <button
          type="button"
          data-filter="Diseños de personajes"
          class="filter-btn px-4 py-2 rounded-md text-xs sm:text-sm tracking-[0.1em] uppercase border border-neutral-800 bg-black text-neutral-300 hover:border-neutral-500 hover:text-white transition-colors"
        >
          Diseños de personajes
        </button>
        <button
          type="button"
          data-filter="Ficha de personajes"
          class="filter-btn px-4 py-2 rounded-md text-xs sm:text-sm tracking-[0.1em] uppercase border border-neutral-800 bg-black text-neutral-300 hover:border-neutral-500 hover:text-white transition-colors"
        >
          Ficha de personajes
        </button>
      </nav>

      <!-- Illustration Grid (No text/captions/descriptions underneath images) -->
      <section
        id="gallery-grid"
        aria-label="Galería de ilustraciones"
        class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5 sm:gap-7"
      >
        <!-- Artwork cards are rendered cleanly without captions or descriptions -->
      </section>
    </main>

    <!-- Individual Illustration Lightbox Viewer -->
    <div
      id="illustration-lightbox"
      role="dialog"
      aria-modal="true"
      aria-label="Visor de ilustración"
      class="lightbox-backdrop fixed inset-0 z-50 hidden items-center justify-center p-4 sm:p-8"
    >
      <!-- Subtle fade toward the left and right sides -->
      <div class="lightbox-side-fade absolute inset-0 z-0" aria-hidden="true"></div>

      <!-- Close Button -->
      <button
        id="lightbox-close"
        type="button"
        aria-label="Cerrar visor"
        class="fixed top-4 right-4 sm:top-6 sm:right-6 z-20 p-2.5 rounded-md border border-neutral-800 bg-black/80 text-neutral-300 hover:text-white hover:border-white transition-colors"
      >
        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <line x1="18" y1="6" x2="6" y2="18" />
          <line x1="6" y1="6" x2="18" y2="18" />
        </svg>
      </button>

      <!-- Previous Illustration Arrow (Left) -->
      <button
        id="lightbox-prev"
        type="button"
        aria-label="Ilustración anterior"
        class="fixed left-2 sm:left-6 top-1/2 -translate-y-1/2 z-20 p-2.5 sm:p-3 rounded-md border border-neutral-800 bg-black/75 text-neutral-200 hover:text-white hover:border-white transition-colors"
      >
        <svg class="w-5 h-5 sm:w-6 sm:h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <polyline points="15 18 9 12 15 6" />
        </svg>
      </button>

      <!-- Artwork Container (Preserves natural aspect ratio and fits viewport) -->
      <div
        id="lightbox-stage"
        class="relative z-10 w-full h-full max-w-5xl max-h-[85vh] flex items-center justify-center pointer-events-none"
      >
        <div
          id="lightbox-artwork-frame"
          class="lightbox-artwork-frame flex items-center justify-center max-w-full max-h-full pointer-events-auto"
        ></div>
      </div>

      <!-- Next Illustration Arrow (Right) -->
      <button
        id="lightbox-next"
        type="button"
        aria-label="Siguiente ilustración"
        class="fixed right-2 sm:right-6 top-1/2 -translate-y-1/2 z-20 p-2.5 sm:p-3 rounded-md border border-neutral-800 bg-black/75 text-neutral-200 hover:text-white hover:border-white transition-colors"
      >
        <svg class="w-5 h-5 sm:w-6 sm:h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <polyline points="9 18 15 12 9 6" />
        </svg>
      </button>
    </div>

    <!-- 4. SOCIAL MEDIA SECTION AT BOTTOM -->
    <footer class="w-full border-t border-neutral-900 bg-black py-12 sm:py-14 px-4 sm:px-8">
      <div class="max-w-4xl mx-auto flex flex-col items-center text-center">
        <h2 class="text-xs sm:text-sm font-medium tracking-[0.22em] text-neutral-200 uppercase mb-7">
          ENCUENTRAME EN OTRAS PLATAFORMAS
        </h2>

        <div class="flex flex-wrap items-center justify-center gap-6 sm:gap-9">
          <!-- Instagram -->
          <a
            href="https://www.instagram.com/ame_sumi_7u7/"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Instagram"
            title="Instagram"
            class="p-3 rounded-md border border-neutral-800 bg-neutral-950 text-white hover:border-white hover:bg-neutral-900 transition-colors"
          >
            <svg class="w-5 h-5 sm:w-6 sm:h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <rect x="2" y="2" width="20" height="20" rx="5" ry="5" />
              <path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z" />
              <line x1="17.5" y1="6.5" x2="17.51" y2="6.5" />
            </svg>
          </a>

          <!-- X -->
          <a
            href="https://x.com/AmeSumi585"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="X"
            title="X"
            class="p-3 rounded-md border border-neutral-800 bg-neutral-950 text-white hover:border-white hover:bg-neutral-900 transition-colors"
          >
            <svg class="w-5 h-5 sm:w-6 sm:h-6" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
              <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z" />
            </svg>
          </a>

          <!-- YouTube -->
          <a
            href="https://www.youtube.com/@amesumi9814"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="YouTube"
            title="YouTube"
            class="p-3 rounded-md border border-neutral-800 bg-neutral-950 text-white hover:border-white hover:bg-neutral-900 transition-colors"
          >
            <svg class="w-5 h-5 sm:w-6 sm:h-6" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
              <path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z" />
            </svg>
          </a>

          <!-- TikTok -->
          <a
            href="https://www.tiktok.com/@ame_sumi"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="TikTok"
            title="TikTok"
            class="p-3 rounded-md border border-neutral-800 bg-neutral-950 text-white hover:border-white hover:bg-neutral-900 transition-colors"
          >
            <svg class="w-5 h-5 sm:w-6 sm:h-6" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
              <path d="M19.59 6.69a4.83 4.83 0 0 1-3.77-4.25V2h-3.45v13.67a2.89 2.89 0 0 1-5.2 1.74 2.89 2.89 0 0 1 2.31-4.64 2.93 2.93 0 0 1 .88.13V9.4a6.84 6.84 0 0 0-1-.05A6.33 6.33 0 0 0 5 20.1a6.34 6.34 0 0 0 10.86-4.43v-7a8.16 8.16 0 0 0 4.77 1.52v-3.4a4.85 4.85 0 0 1-1-.1z" />
            </svg>
          </a>
        </div>

        <p class="mt-9 text-xs text-neutral-500 text-center">
          2026 Ame Sumi. Todos los derechos reservados.
        </p>
      </div>
    </footer>
  </div>

  <!-- INDEPENDENT COMMISSIONS INTERFACE: AME SUMI — COMISIONES -->
  <div id="commissions-view" class="hidden min-h-screen flex-col bg-black text-white">
    <!-- Commissions Top Header -->
    <header class="w-full border-b border-neutral-900 bg-black">
      <div class="max-w-5xl mx-auto px-4 sm:px-8 py-4 sm:py-5 flex flex-col sm:flex-row items-center justify-between gap-3">
        <span class="text-xs sm:text-sm font-medium tracking-[0.24em] text-white uppercase select-none">
          AME SUMI — COMISIONES
        </span>
        <div id="commissions-step-indicator" class="text-[11px] sm:text-xs tracking-[0.18em] text-neutral-400 uppercase">
          ETAPA 01 / 05
        </div>
      </div>
    </header>

    <!-- Dynamic Stage Content Container -->
    <main id="commissions-stage-container" class="flex-1 w-full max-w-5xl mx-auto px-4 sm:px-8 py-8 sm:py-12">
      <!-- Rendered dynamically step by step -->
    </main>

    <!-- Subtle Minimal Footer -->
    <footer class="w-full border-t border-neutral-900 bg-black py-6 px-4 text-center">
      <p class="text-xs text-neutral-500">
        2026 Ame Sumi. Todos los derechos reservados.
      </p>
    </footer>
  </div>

  <script>
    (function () {
      'use strict';

      // Multi-colored star palette for splash and hover effects
      const STAR_COLORS = [
        '#FF5E7E',
        '#FFD166',
        '#4CC9F0',
        '#72EFDD',
        '#C77DFF',
        '#FF9F1C',
        '#80ED99',
        '#FF70A6'
      ];

      /**
       * Centralized configuration for the commissions flow (AME SUMI — COMISIONES).
       * Edit texts, terms, prices, reference images, or contact links here without changing HTML structure.
       */
      const COMMISSIONS_CONFIG = {
        stage1: {
          title: 'TÉRMINOS Y CONDICIONES',
          intro: 'Por favor, lee detenidamente cada apartado antes de solicitar una ilustración.',
          terms: [
            {
              num: '01',
              title: 'Métodos y momentos de pago',
              paragraphs: [
                '<strong>Mercado Pago:</strong> El trabajo comienza una vez recibido el 50 % del total; el 50 % restante se abona al aprobar el avance final, antes de enviar el archivo sin marca de agua o en máxima calidad.',
                '<strong>PayPal:</strong> El abono es del 100 % por adelantado para iniciar el encargo. Las comisiones de la plataforma corren por mi cuenta, así que no tienes que preocuparte por ese cálculo.'
              ]
            },
            {
              num: '02',
              title: 'Tipo de ilustración y referencias',
              paragraphs: [
                'Al solicitar la comisión, debes especificar qué estilo o formato de mi portafolio quieres.',
                'Si buscas algo distinto a lo que suelo trabajar, lo conversaremos antes para confirmar si es viable y ajustar el presupuesto.',
                'Además, es obligatorio enviar referencias visuales claras (poses, paletas de colores, vestimenta y detalles del personaje). Los pedidos enviados únicamente como descripciones largas de texto pueden demorar más y perder precisión en el resultado final.'
              ]
            },
            {
              num: '03',
              title: 'Modificaciones de los pedidos',
              paragraphs: [
                'Durante el boceto se pueden hacer ajustes generales. Una vez aprobada esa etapa e iniciada la fase de pintado, no se admiten cambios grandes en pose, estructura o diseño.',
                'Las modificaciones mayores en etapas avanzadas tendrán un costo adicional.'
              ]
            },
            {
              num: '04',
              title: 'Límite de personajes',
              paragraphs: [
                'Todos los encargos incluyen hasta un máximo de 3 personajes dentro del precio estándar, sin importar el tipo de comisión.',
                'Si deseas agregar más de 3 personajes en una misma ilustración, cada personaje adicional tendrá un costo extra que se cotizará al momento del pedido.'
              ]
            },
            {
              num: '05',
              title: 'Cancelaciones y reembolsos',
              paragraphs: [
                'No se realizan reembolsos una vez iniciado el proceso.',
                'Si se cancela antes de empezar y aún no se trabajó en el encargo, se puede evaluar el caso.'
              ]
            },
            {
              num: '06',
              title: 'Créditos y firma',
              paragraphs: [
                'La firma del artista no se elimina ni se oculta bajo ninguna circunstancia.',
                'Se permite compartir la ilustración en redes citando la autoría. El uso comercial o promocional requiere acuerdo previo.'
              ]
            },
            {
              num: '07',
              title: 'Plazos estimados de entrega',
              paragraphs: [
                'Hasta 3 semanas o menos, desde que envíes el pago y las referencias.',
                'Si es para una fecha especial, avisa antes para ver si llego. Los pedidos urgentes pueden tener un costo extra.'
              ]
            },
            {
              num: '08',
              title: 'Entrega',
              paragraphs: [
                'El archivo final se envía exclusivamente por correo electrónico.'
              ]
            }
          ]
        },
        stage2: {
          title: '¿QUÉ PUEDO DIBUJAR?',
          willDrawTitle: 'Lo que sí dibujo',
          willDraw: [
            'Personajes originales (OC).',
            'Personajes de series y videojuegos.',
            'Fondos simples.',
            'Ships.',
            'Fanarts.'
          ],
          wontDrawTitle: 'Lo que no dibujo',
          wontDraw: [
            'Gore / NSFW.',
            'Realismo.',
            'Fetiches.',
            'Mecha / robots.'
          ]
        },
        stage3: {
          title: 'MÉTODOS DE PAGO',
          methods: [
            {
              id: 'mercadopago',
              name: 'Mercado Pago',
              description: 'Para pagos realizados en Argentina.'
            },
            {
              id: 'paypal',
              name: 'PayPal',
              description: 'Para pagos internacionales en dólares estadounidenses.'
            }
          ]
        },
        stage4: {
          title: 'LISTA DE PRECIOS',
          modalities: [
            {
              id: 'standard',
              label: 'A. ILUSTRACIONES ESTÁNDAR',
              subtitle: 'Tarifas base según encuadre y nivel de acabado.',
              referenceImage: 'https://i.postimg.cc/15gdy1fm/Presentacion-Tablas-Comparativas-Simple-Gris-Verde-y-Rosa.png',
              referenceAlt: 'Referencia de Ilustraciones Estándar: Lineart, Lineart + Base y Detallado en Busto, Medio cuerpo y Cuerpo entero',
              categories: [
                {
                  name: 'Busto',
                  description: 'Retrato desde los hombros hacia arriba.',
                  rows: [
                    { type: 'Lineart', ars: '$3.000 ARS', usd: '2 USD' },
                    { type: 'Lineart + Base', ars: '$11.000 ARS', usd: '7 USD' },
                    { type: 'Detallado', ars: '$16.000 ARS', usd: '10 USD' }
                  ]
                },
                {
                  name: 'Medio cuerpo',
                  description: 'Ilustración hasta la cintura / cadera.',
                  rows: [
                    { type: 'Lineart', ars: '$6.000 ARS', usd: '4 USD' },
                    { type: 'Lineart + Base', ars: '$12.000 ARS', usd: '8 USD' },
                    { type: 'Detallado', ars: '$22.000 ARS', usd: '14 USD' }
                  ]
                },
                {
                  name: 'Cuerpo completo',
                  description: 'Personaje de cuerpo entero.',
                  rows: [
                    { type: 'Lineart', ars: '$9.000 ARS', usd: '6 USD' },
                    { type: 'Lineart + Base', ars: '$16.000 ARS', usd: '10 USD' },
                    { type: 'Detallado', ars: '$24.000 ARS', usd: '15 USD' }
                  ]
                }
              ]
            },
            {
              id: 'watercolor',
              label: 'B. PINTADO: TIPO ACUARELA',
              title: '',
              subtitle: 'Este tipo de pintado tiene una tarifa diferente a la de las ilustraciones estándar. Por eso, sus precios se muestran en una sección independiente.',
              referenceImage: 'https://i.postimg.cc/N0tC8ybc/OK.png',
              referenceAlt: 'Referencia de Pintado Tipo Acuarela: Sketch + Base, Sketch + Detallado y Lineart + Detallado',
              categories: [
                {
                  name: 'Busto',
                  description: 'Retrato desde los hombros hacia arriba.',
                  rows: [
                    { type: 'Sketch + base', ars: '$8.000 ARS', usd: '5 USD' },
                    { type: 'Sketch + Detallado', ars: '$16.000 ARS', usd: '10 USD' },
                    { type: 'Lineart + Detallado', ars: '$19.000 ARS', usd: '12 USD' }
                  ]
                },
                {
                  name: 'Medio cuerpo',
                  description: 'Ilustración hasta la cintura / cadera.',
                  rows: [
                    { type: 'Sketch + base', ars: '$11.000 ARS', usd: '7 USD' },
                    { type: 'Sketch + Detallado', ars: '$24.000 ARS', usd: '15 USD' },
                    { type: 'Lineart + Detallado', ars: '$27.000 ARS', usd: '17 USD' }
                  ]
                },
                {
                  name: 'Cuerpo completo',
                  description: 'Personaje de cuerpo entero.',
                  rows: [
                    { type: 'Sketch + base', ars: '$16.000 ARS', usd: '10 USD' },
                    { type: 'Sketch + Detallado', ars: '$29.000 ARS', usd: '18 USD' },
                    { type: 'Lineart + Detallado', ars: '$32.000 ARS', usd: '20 USD' }
                  ]
                }
              ]
            }
          ]
        },
        stage5: {
          title: 'CONTACTO DIRECTO',
          subtitle: '¿Quieres encargar una ilustración?',
          intro: 'Envíame tu idea, referencias visuales y el tipo de ilustración que deseas a través de mi correo o redes sociales habilitadas.',
          emailSectionTitle: 'Correo electrónico',
          emailAddress: 'amesumi585@gmail.com',
          emailComposeUrl: 'https://mail.google.com/mail/u/0/#inbox?compose=DmwnWsCSnnbMRgSlLSlwPRMxrbxlKPPPRMCjgcHkKztvnfVxHsfcTZJrjTPsCljlGdwLwwqBmbQB',
          socials: [
            {
              id: 'instagram',
              name: 'Instagram',
              username: '@ame_sumi_7u7',
              url: 'https://www.instagram.com/ame_sumi_7u7/',
              buttonLabel: 'Enviar consulta por MD →'
            },
            {
              id: 'x',
              name: 'X (Twitter)',
              username: '@AmeSumi585',
              url: 'https://x.com/AmeSumi585',
              buttonLabel: 'Enviar consulta por DM →'
            }
          ]
        }
      };

      let currentCommissionStage = 1;
      const TOTAL_STAGES = 5;

      /**
       * Creates an inline SVG 5-point star element.
       */
      function createStarSvg(color, size, extraClasses = '') {
        const svg = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
        svg.setAttribute('width', String(size));
        svg.setAttribute('height', String(size));
        svg.setAttribute('viewBox', '0 0 24 24');
        svg.setAttribute('fill', color);
        svg.setAttribute('aria-hidden', 'true');
        if (extraClasses) {
          svg.setAttribute('class', extraClasses);
        }

        const polygon = document.createElementNS('http://www.w3.org/2000/svg', 'polygon');
        polygon.setAttribute(
          'points',
          '12,2 14.9,8.6 22,9.3 16.6,14 18.2,21 12,17.3 5.8,21 7.4,14 2,9.3 9.1,8.6'
        );
        svg.appendChild(polygon);
        return svg;
      }

      /**
       * Creates a 4-point luminous sparkle/glint SVG element.
       */
      function createGlintSvg(size, delaySeconds) {
        const svg = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
        svg.setAttribute('width', String(size));
        svg.setAttribute('height', String(size));
        svg.setAttribute('viewBox', '0 0 24 24');
        svg.setAttribute('fill', '#FFFFFF');
        svg.setAttribute('aria-hidden', 'true');
        svg.classList.add('splash-glint');
        svg.style.animationDelay = `${delaySeconds}s`;

        const path = document.createElementNS('http://www.w3.org/2000/svg', 'path');
        path.setAttribute(
          'd',
          'M12 1L14.6 9.4L23 12L14.6 14.6L12 23L9.4 14.6L1 12L9.4 9.4L12 1Z'
        );
        svg.appendChild(path);
        return svg;
      }

      /**
       * Populates the splash screen around "AME SUMI ART" with multi-colored stars and glints.
       */
      function initSplashScreen() {
        const stage = document.getElementById('splash-stage');
        const splash = document.getElementById('splash-screen');
        if (!stage || !splash) return;

        const starPositions = [
          { left: '12%', top: '24%', size: 18, delay: 0.12 },
          { left: '24%', top: '76%', size: 15, delay: 0.24 },
          { left: '36%', top: '16%', size: 14, delay: 0.18 },
          { left: '52%', top: '82%', size: 19, delay: 0.30 },
          { left: '68%', top: '20%', size: 16, delay: 0.22 },
          { left: '84%', top: '34%', size: 20, delay: 0.28 },
          { left: '79%', top: '74%', size: 15, delay: 0.36 },
          { left: '16%', top: '55%', size: 14, delay: 0.32 },
          { left: '89%', top: '56%', size: 14, delay: 0.16 },
          { left: '45%', top: '26%', size: 12, delay: 0.40 }
        ];

        starPositions.forEach((pos, index) => {
          const color = STAR_COLORS[index % STAR_COLORS.length];
          const star = createStarSvg(color, pos.size, 'splash-star');
          star.style.left = pos.left;
          star.style.top = pos.top;
          star.style.animationDelay = `${pos.delay}s`;
          stage.appendChild(star);
        });

        const glintPositions = [
          { left: '20%', top: '36%', size: 16, delay: 0.15 },
          { left: '60%', top: '15%', size: 14, delay: 0.45 },
          { left: '74%', top: '58%', size: 18, delay: 0.30 },
          { left: '31%', top: '68%', size: 15, delay: 0.55 },
          { left: '85%', top: '18%', size: 12, delay: 0.25 }
        ];

        glintPositions.forEach((g) => {
          const glint = createGlintSvg(g.size, g.delay);
          glint.style.left = g.left;
          glint.style.top = g.top;
          stage.appendChild(glint);
        });

        // Remove splash element after animation finishes so it never blocks interactions
        setTimeout(() => {
          if (splash && splash.parentNode) {
            splash.remove();
          }
        }, 2100);
      }

      /**
       * Populates multi-colored stars inside any target star layer container.
       */
      function populateStarLayer(layer) {
        if (!layer) return;
        layer.innerHTML = '';

        const hoverStars = [
          { left: '4%', top: '15%', size: 12, dx: '-6px', dy: '-6px', delay: '0s' },
          { left: '16%', top: '-8%', size: 10, dx: '2px', dy: '-8px', delay: '0.08s' },
          { left: '32%', top: '102%', size: 11, dx: '-3px', dy: '7px', delay: '0.14s' },
          { left: '48%', top: '-12%', size: 13, dx: '0px', dy: '-9px', delay: '0.05s' },
          { left: '64%', top: '104%', size: 12, dx: '4px', dy: '7px', delay: '0.18s' },
          { left: '80%', top: '-10%', size: 11, dx: '6px', dy: '-7px', delay: '0.10s' },
          { left: '96%', top: '18%', size: 13, dx: '8px', dy: '-4px', delay: '0.03s' },
          { left: '98%', top: '82%', size: 11, dx: '7px', dy: '6px', delay: '0.16s' },
          { left: '2%', top: '84%', size: 11, dx: '-7px', dy: '6px', delay: '0.12s' },
          { left: '24%', top: '-14%', size: 9, dx: '-4px', dy: '-6px', delay: '0.20s' },
          { left: '56%', top: '106%', size: 10, dx: '-2px', dy: '8px', delay: '0.07s' },
          { left: '88%', top: '100%', size: 12, dx: '5px', dy: '6px', delay: '0.22s' },
          { left: '10%', top: '48%', size: 9, dx: '-8px', dy: '0px', delay: '0.11s' },
          { left: '92%', top: '50%', size: 9, dx: '8px', dy: '1px', delay: '0.19s' }
        ];

        hoverStars.forEach((s, idx) => {
          const color = STAR_COLORS[idx % STAR_COLORS.length];
          const star = createStarSvg(color, s.size, 'hover-star');
          star.style.position = 'absolute';
          star.style.left = s.left;
          star.style.top = s.top;
          star.style.setProperty('--dx', s.dx);
          star.style.setProperty('--dy', s.dy);
          star.style.animationDelay = s.delay;
          layer.appendChild(star);
        });
      }

      /**
       * Populates many multi-colored stars around the "SOLICITAR COMISIÓN" button for hover state.
       */
      function initCommissionHoverStars() {
        const layer = document.getElementById('commission-stars-layer');
        populateStarLayer(layer);
      }

      /**
       * Thin brush SVG icon used on Stage 4 "Volver a galería" button.
       */
      function getThinBrushIconSvg() {
        return `
          <svg
            class="w-3.5 h-3.5 text-neutral-300 shrink-0"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.5"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <path d="M18.5 2.5a2.12 2.12 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z" />
            <path d="M8.5 14.5c-2.2 0-4.5 1.3-4.5 3.5 0 1.4-1 2.5-2.5 2.5 1.8 1.5 4.2 1.5 6 0 1.3-1.1 2-2.6 2-4.2" />
          </svg>
        `;
      }

      /**
       * Official-style vector logos for Payment Methods and Social Platforms.
       */
      function getPaymentLogoSvg(id) {
        if (id === 'mercadopago') {
          return `
            <div class="w-12 h-12 rounded-md border border-neutral-800 bg-neutral-950 flex items-center justify-center shrink-0">
              <svg class="w-9 h-9" viewBox="0 0 64 44" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                <!-- Outer dark blue outline & lower shadow -->
                <ellipse cx="32" cy="23.5" rx="28" ry="17.5" fill="#0B1B7A" />
                <!-- Main cyan oval -->
                <ellipse cx="32" cy="21" rx="27" ry="16" fill="#00B1EA" stroke="#0B1B7A" stroke-width="2.4" />
                <!-- Left & right white cuffs / sleeves -->
                <path d="M8.5 14.2L19.5 18.2L16.8 25.6L6.2 21.2C6.6 18.6 7.4 16.2 8.5 14.2Z" fill="#FFFFFF" stroke="#0B1B7A" stroke-width="2.1" stroke-linejoin="round" />
                <path d="M55.5 14.2L44.5 18.2L47.2 25.6L57.8 21.2C57.4 18.6 56.6 16.2 55.5 14.2Z" fill="#FFFFFF" stroke="#0B1B7A" stroke-width="2.1" stroke-linejoin="round" />
                <!-- Clasped hands -->
                <path d="M19.2 18.4C22.4 16.4 26.2 15.2 29.8 15.4L34.5 15.2C38.2 15.1 41.5 16.5 44.5 18.4L46.8 24.8L41.8 29.8C40.7 30.9 39 30.8 38 29.7L36.2 27.8L34.2 29.8C33.1 30.9 31.4 30.9 30.3 29.8L28.5 28L26.7 29.8C25.6 30.9 23.9 30.9 22.8 29.8L17.2 24.4L19.2 18.4Z" fill="#FFFFFF" stroke="#0B1B7A" stroke-width="2.2" stroke-linejoin="round" />
                <!-- Thumb & interlocking fingers detail -->
                <path d="M35.2 15.4C31.8 15.3 28.4 16.8 25.8 19.3C24.7 20.4 24.8 22.1 26 23C27.1 23.8 28.7 23.6 29.7 22.6L32.4 20.1L40.4 27.6" stroke="#0B1B7A" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round" />
                <!-- Bottom finger knuckles -->
                <circle cx="21.2" cy="27.2" r="2.2" fill="#FFFFFF" stroke="#0B1B7A" stroke-width="1.9" />
                <circle cx="24.5" cy="29.4" r="2.2" fill="#FFFFFF" stroke="#0B1B7A" stroke-width="1.9" />
                <circle cx="28" cy="31.1" r="2.1" fill="#FFFFFF" stroke="#0B1B7A" stroke-width="1.9" />
              </svg>
            </div>
          `;
        }
        return `
          <div class="w-12 h-12 rounded-md border border-neutral-800 bg-neutral-950 flex items-center justify-center shrink-0">
            <svg class="w-6 h-6 text-[#0079C1]" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
              <path d="M7.076 21.337H2.47a.641.641 0 0 1-.633-.74L4.944 3.72a.77.77 0 0 1 .76-.65h6.55c2.24 0 3.914.55 4.84 1.59.86.966 1.15 2.275.86 3.89-.02.11-.04.22-.07.34-.65 3.35-2.86 5.14-6.41 5.14H9.33a.77.77 0 0 0-.76.65l-.88 5.56a.64.64 0 0 1-.614.537zm12.48-13.28c-.03.16-.06.32-.1.49-.84 4.3-3.68 5.79-7.32 5.79h-1.85a.64.64 0 0 0-.63.54l-.97 6.13a.56.56 0 0 0 .55.65h3.88a.67.67 0 0 0 .66-.57l.03-.14.53-3.36.03-.18a.67.67 0 0 1 .66-.57h.42c2.71 0 4.83-1.1 5.45-4.29.26-1.33.13-2.44-.56-3.22-.21-.24-.47-.44-.79-.6z" />
            </svg>
          </div>
        `;
      }

      function getSocialLogoSvg(id) {
        if (id === 'instagram') {
          return `
            <svg class="w-6 h-6 text-white shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <rect x="2" y="2" width="20" height="20" rx="5" ry="5" />
              <path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z" />
              <line x1="17.5" y1="6.5" x2="17.51" y2="6.5" />
            </svg>
          `;
        }
        return `
          <svg class="w-6 h-6 text-white shrink-0" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
            <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z" />
          </svg>
        `;
      }

      /**
       * Renders the unified bottom navigation bar for every stage of AME SUMI — COMISIONES.
       */
      function renderBottomNavigation(stageNum) {
        const showBackStageBtn = stageNum > 1;
        const showNextStageBtn = stageNum < TOTAL_STAGES;
        const includeBrushOnGalleryBtn = stageNum === 4;

        return `
          <div class="mt-12 pt-8 border-t border-neutral-900 flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-4">
            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3">
              <button
                type="button"
                data-action="back-to-gallery"
                class="inline-flex items-center justify-center gap-2.5 px-5 py-3 rounded-md border border-neutral-800 bg-neutral-950 text-neutral-200 hover:border-white hover:text-white transition-colors text-xs sm:text-sm font-medium tracking-[0.12em] uppercase cursor-pointer"
              >
                <span>← Volver a galería</span>
                ${includeBrushOnGalleryBtn ? getThinBrushIconSvg() : ''}
              </button>

              ${
                showBackStageBtn
                  ? `
                    <button
                      type="button"
                      data-action="prev-stage"
                      class="inline-flex items-center justify-center gap-2 px-5 py-3 rounded-md border border-neutral-800 bg-black text-neutral-300 hover:border-neutral-500 hover:text-white transition-colors text-xs sm:text-sm font-medium tracking-[0.12em] uppercase cursor-pointer"
                    >
                      <span>← Volver</span>
                    </button>
                  `
                  : ''
              }
            </div>

            ${
              showNextStageBtn
                ? `
                  <button
                    type="button"
                    data-action="next-stage"
                    class="next-step-btn inline-flex items-center justify-center gap-2 px-6 py-3 rounded-md text-xs sm:text-sm font-medium tracking-[0.14em] uppercase cursor-pointer"
                  >
                    <span class="next-stars-layer" aria-hidden="true"></span>
                    <span>Siguiente →</span>
                  </button>
                `
                : ''
            }
          </div>
        `;
      }

      /**
       * Stage 01: Términos y condiciones
       */
      function renderStage1Html() {
        const { title, intro, terms } = COMMISSIONS_CONFIG.stage1;
        const termsHtml = terms
          .map(
            (item) => `
              <article class="p-5 sm:p-6 rounded-md border border-neutral-900 bg-neutral-950/60 hover:border-neutral-800 transition-colors">
                <div class="flex items-baseline gap-3 mb-3">
                  <span class="text-xs font-medium tracking-[0.18em] text-neutral-500 uppercase">${item.num}.</span>
                  <h3 class="text-sm sm:text-base font-medium tracking-[0.06em] text-white">
                    ${item.title}
                  </h3>
                </div>
                <div class="space-y-2.5 text-xs sm:text-sm leading-relaxed text-neutral-300 pl-0 sm:pl-7">
                  ${item.paragraphs.map((p) => `<p>${p}</p>`).join('')}
                </div>
              </article>
            `
          )
          .join('');

        return `
          <section class="commission-stage-animate">
            <div class="mb-8 sm:mb-10">
              <p class="text-[11px] sm:text-xs tracking-[0.2em] text-neutral-500 uppercase mb-2">ETAPA 01</p>
              <h1 class="text-xl sm:text-3xl font-medium tracking-[0.16em] text-white uppercase mb-3">
                ${title}
              </h1>
              <p class="text-sm sm:text-base text-neutral-300 leading-relaxed">
                «${intro}»
              </p>
            </div>

            <div class="space-y-4">
              ${termsHtml}
            </div>

            ${renderBottomNavigation(1)}
          </section>
        `;
      }

      /**
       * Stage 02: Qué dibujo y qué no dibujo
       */
      function renderStage2Html() {
        const { title, willDrawTitle, willDraw, wontDrawTitle, wontDraw } = COMMISSIONS_CONFIG.stage2;

        return `
          <section class="commission-stage-animate">
            <div class="mb-8 sm:mb-10">
              <p class="text-[11px] sm:text-xs tracking-[0.2em] text-neutral-500 uppercase mb-2">ETAPA 02</p>
              <h1 class="text-xl sm:text-3xl font-medium tracking-[0.16em] text-white uppercase">
                ${title}
              </h1>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6 sm:gap-8">
              <!-- Column 1: Lo que sí dibujo -->
              <div class="p-6 sm:p-8 rounded-md border border-neutral-800 bg-neutral-950">
                <div class="flex items-center gap-2.5 mb-6 pb-4 border-b border-neutral-900">
                  <span class="w-2 h-2 rounded-full bg-emerald-400 inline-block" aria-hidden="true"></span>
                  <h2 class="text-sm sm:text-base font-medium tracking-[0.12em] text-white uppercase">
                    ${willDrawTitle}
                  </h2>
                </div>
                <ul class="space-y-3.5 text-sm sm:text-base text-neutral-200">
                  ${willDraw
                    .map(
                      (item) => `
                        <li class="flex items-start gap-3">
                          <span class="text-emerald-400 font-medium mt-0.5 select-none">✓</span>
                          <span>${item}</span>
                        </li>
                      `
                    )
                    .join('')}
                </ul>
              </div>

              <!-- Column 2: Lo que no dibujo -->
              <div class="p-6 sm:p-8 rounded-md border border-neutral-900 bg-black">
                <div class="flex items-center gap-2.5 mb-6 pb-4 border-b border-neutral-900">
                  <span class="w-2 h-2 rounded-full bg-neutral-500 inline-block" aria-hidden="true"></span>
                  <h2 class="text-sm sm:text-base font-medium tracking-[0.12em] text-neutral-300 uppercase">
                    ${wontDrawTitle}
                  </h2>
                </div>
                <ul class="space-y-3.5 text-sm sm:text-base text-neutral-400">
                  ${wontDraw
                    .map(
                      (item) => `
                        <li class="flex items-start gap-3">
                          <span class="text-neutral-600 font-medium mt-0.5 select-none">✕</span>
                          <span>${item}</span>
                        </li>
                      `
                    )
                    .join('')}
                </ul>
              </div>
            </div>

            ${renderBottomNavigation(2)}
          </section>
        `;
      }

      /**
       * Stage 03: Métodos de pago
       */
      function renderStage3Html() {
        const { title, methods } = COMMISSIONS_CONFIG.stage3;

        return `
          <section class="commission-stage-animate">
            <div class="mb-8 sm:mb-10">
              <p class="text-[11px] sm:text-xs tracking-[0.2em] text-neutral-500 uppercase mb-2">ETAPA 03</p>
              <h1 class="text-xl sm:text-3xl font-medium tracking-[0.16em] text-white uppercase">
                ${title}
              </h1>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              ${methods
                .map(
                  (method) => `
                    <div class="p-6 sm:p-8 rounded-md border border-neutral-800 bg-neutral-950 flex items-start gap-4 sm:gap-5">
                      ${getPaymentLogoSvg(method.id)}
                      <div>
                        <h2 class="text-base sm:text-lg font-medium tracking-[0.06em] text-white mb-1.5">
                          ${method.name}
                        </h2>
                        <p class="text-xs sm:text-sm text-neutral-300 leading-relaxed">
                          ${method.description}
                        </p>
                      </div>
                    </div>
                  `
                )
                .join('')}
            </div>

            ${renderBottomNavigation(3)}
          </section>
        `;
      }

      /**
       * Stage 04: Lista de precios (A. Ilustraciones estándar & B. Pintado — Tipo acuarela)
       */
      function renderStage4Html() {
        const { title, modalities } = COMMISSIONS_CONFIG.stage4;

        const modalitiesHtml = modalities
          .map((mod, modIndex) => {
            const categoriesHtml = mod.categories
              .map(
                (cat) => `
                  <div class="rounded-md border border-neutral-900 bg-neutral-950/70 overflow-hidden">
                    <div class="px-5 py-4 border-b border-neutral-900 bg-neutral-950">
                      <h4 class="text-sm sm:text-base font-medium tracking-[0.08em] text-white uppercase">
                        ${cat.name}
                      </h4>
                      <p class="text-xs sm:text-sm text-neutral-400 italic mt-1">
                        ${cat.description}
                      </p>
                    </div>
                    <div class="overflow-x-auto">
                      <table class="w-full text-left border-collapse">
                        <thead>
                          <tr class="border-b border-neutral-900 text-[11px] sm:text-xs tracking-[0.12em] text-neutral-400 uppercase bg-black/40">
                            <th class="py-3 px-4 sm:px-5 font-medium">Tipo de dibujo</th>
                            <th class="py-3 px-4 sm:px-5 font-medium text-right whitespace-nowrap">Mercado Pago</th>
                            <th class="py-3 px-4 sm:px-5 font-medium text-right whitespace-nowrap">PayPal</th>
                          </tr>
                        </thead>
                        <tbody class="divide-y divide-neutral-900 text-xs sm:text-sm">
                          ${cat.rows
                            .map(
                              (row) => `
                                <tr class="hover:bg-neutral-900/40 transition-colors">
                                  <td class="py-3.5 px-4 sm:px-5 text-neutral-200 font-medium">${row.type}</td>
                                  <td class="py-3.5 px-4 sm:px-5 text-right text-white font-medium whitespace-nowrap">${row.ars}</td>
                                  <td class="py-3.5 px-4 sm:px-5 text-right text-neutral-300 whitespace-nowrap">${row.usd}</td>
                                </tr>
                              `
                            )
                            .join('')}
                        </tbody>
                      </table>
                    </div>
                  </div>
                `
              )
              .join('');

            return `
              <section class="${modIndex > 0 ? 'mt-16 pt-14 border-t border-neutral-800' : ''}">
                <div class="mb-6">
                  <span class="inline-block text-[11px] sm:text-xs font-medium tracking-[0.18em] text-neutral-400 uppercase mb-2">
                    ${mod.label}
                  </span>
                  ${
                    mod.title
                      ? `<h2 class="text-lg sm:text-2xl font-medium tracking-[0.14em] text-white uppercase">${mod.title}</h2>`
                      : ''
                  }
                  ${
                    mod.subtitle
                      ? `<p class="text-xs sm:text-sm text-neutral-300 mt-1.5">«${mod.subtitle}»</p>`
                      : ''
                  }
                </div>

                <!-- Reference Image above pricing tables -->
                <div class="mb-8 rounded-md overflow-hidden border border-neutral-800 bg-neutral-950">
                  <img
                    src="${mod.referenceImage}"
                    alt="${mod.referenceAlt}"
                    class="w-full h-auto block object-contain"
                    onerror="this.onerror=null;this.src='https://placehold.co/1200x675/0d0d10/ffffff?text=REFERENCIA+DE+TARIFAS';"
                  />
                </div>

                <!-- Pricing Category Tables -->
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-5 sm:gap-6">
                  ${categoriesHtml}
                </div>
              </section>
            `;
          })
          .join('');

        return `
          <section class="commission-stage-animate">
            <div class="mb-8 sm:mb-10">
              <p class="text-[11px] sm:text-xs tracking-[0.2em] text-neutral-500 uppercase mb-2">ETAPA 04</p>
              <h1 class="text-xl sm:text-3xl font-medium tracking-[0.16em] text-white uppercase">
                ${title}
              </h1>
            </div>

            ${modalitiesHtml}

            ${renderBottomNavigation(4)}
          </section>
        `;
      }

      /**
       * Stage 05: Contacto directo
       */
      function renderStage5Html() {
        const { title, subtitle, intro, emailSectionTitle, emailAddress, emailComposeUrl, socials } = COMMISSIONS_CONFIG.stage5;

        const socialsHtml = socials
          .map(
            (social) => `
              <div class="p-6 sm:p-7 rounded-md border border-neutral-800 bg-neutral-950 flex flex-col justify-between gap-6">
                <div class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-md border border-neutral-800 bg-black flex items-center justify-center shrink-0">
                    ${getSocialLogoSvg(social.id)}
                  </div>
                  <div>
                    <h3 class="text-base font-medium tracking-[0.06em] text-white">
                      ${social.name}
                    </h3>
                    <p class="text-xs sm:text-sm text-neutral-400 mt-0.5">
                      ${social.username}
                    </p>
                  </div>
                </div>

                <a
                  href="${social.url}"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center px-4 py-3 rounded-md border border-white bg-white text-black hover:bg-neutral-200 transition-colors text-xs sm:text-sm font-medium tracking-[0.1em] uppercase text-center"
                >
                  ${social.buttonLabel}
                </a>
              </div>
            `
          )
          .join('');

        return `
          <section class="commission-stage-animate">
            <div class="mb-8 sm:mb-10">
              <p class="text-[11px] sm:text-xs tracking-[0.2em] text-neutral-500 uppercase mb-2">ETAPA 05</p>
              <h1 class="text-xl sm:text-3xl font-medium tracking-[0.16em] text-white uppercase mb-4">
                ${title}
              </h1>
              <h2 class="text-base sm:text-xl font-medium text-neutral-100 mb-2">
                ${subtitle}
              </h2>
              <p class="text-xs sm:text-sm text-neutral-300 leading-relaxed max-w-2xl">
                «${intro}»
              </p>
            </div>

            <!-- Email Status Section -->
            <div class="mb-6 p-5 sm:p-6 rounded-md border border-neutral-800 bg-neutral-950 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
              <div>
                <h3 class="text-xs sm:text-sm font-medium tracking-[0.14em] text-neutral-400 uppercase mb-1">
                  ${emailSectionTitle}
                </h3>
                <a
                  href="${emailComposeUrl}"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-sm sm:text-base font-medium text-white hover:underline break-all"
                >
                  ${emailAddress}
                </a>
              </div>
              <div class="flex flex-wrap items-center gap-2.5 shrink-0">
                <button
                  type="button"
                  data-action="copy-email"
                  class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-md border border-neutral-700 bg-neutral-900 text-neutral-200 hover:border-white hover:text-white transition-colors text-xs font-medium tracking-[0.1em] uppercase cursor-pointer"
                >
                  <span>Copiar</span>
                </button>
                <a
                  href="${emailComposeUrl}"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-4 py-2.5 rounded-md border border-white bg-white text-black hover:bg-neutral-200 transition-colors text-xs font-medium tracking-[0.1em] uppercase"
                >
                  Enviar correo →
                </a>
              </div>
            </div>

            <!-- Social Media Contact Cards -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              ${socialsHtml}
            </div>

            ${renderBottomNavigation(5)}
          </section>
        `;
      }

      /**
       * Copies the configured email address using a temporary input fallback compatible with iframes.
       */
      function copyEmailToClipboard(text, btnEl) {
        try {
          const tempInput = document.createElement('input');
          tempInput.value = text;
          document.body.appendChild(tempInput);
          tempInput.select();
          tempInput.setSelectionRange(0, 99999);
          document.execCommand('copy');
          document.body.removeChild(tempInput);

          if (btnEl) {
            const labelSpan = btnEl.querySelector('span');
            if (labelSpan) {
              labelSpan.textContent = '¡Copiado!';
              setTimeout(() => {
                labelSpan.textContent = 'Copiar';
              }, 2000);
            }
          }
        } catch (err) {
          // Silent fallback if copy is blocked
        }
      }

      /**
       * Renders the requested stage inside #commissions-stage-container and attaches navigation listeners.
       */
      function renderCommissionStage(stageNumber) {
        const container = document.getElementById('commissions-stage-container');
        const indicator = document.getElementById('commissions-step-indicator');
        if (!container) return;

        currentCommissionStage = Math.min(Math.max(1, stageNumber), TOTAL_STAGES);

        if (indicator) {
          const padded = String(currentCommissionStage).padStart(2, '0');
          indicator.textContent = `ETAPA ${padded} / 0${TOTAL_STAGES}`;
        }

        let html = '';
        switch (currentCommissionStage) {
          case 1:
            html = renderStage1Html();
            break;
          case 2:
            html = renderStage2Html();
            break;
          case 3:
            html = renderStage3Html();
            break;
          case 4:
            html = renderStage4Html();
            break;
          case 5:
            html = renderStage5Html();
            break;
          default:
            html = renderStage1Html();
        }

        container.innerHTML = html;

        // Populate multi-colored stars on the "Siguiente →" button if present
        const nextStarsLayer = container.querySelector('.next-stars-layer');
        if (nextStarsLayer) {
          populateStarLayer(nextStarsLayer);
        }

        // Bind bottom navigation actions
        const copyEmailBtn = container.querySelector('[data-action="copy-email"]');
        if (copyEmailBtn) {
          copyEmailBtn.addEventListener('click', () => {
            copyEmailToClipboard(COMMISSIONS_CONFIG.stage5.emailAddress, copyEmailBtn);
          });
        }

        const backToGalleryBtn = container.querySelector('[data-action="back-to-gallery"]');
        if (backToGalleryBtn) {
          backToGalleryBtn.addEventListener('click', closeCommissionsView);
        }

        const prevStageBtn = container.querySelector('[data-action="prev-stage"]');
        if (prevStageBtn) {
          prevStageBtn.addEventListener('click', () => {
            renderCommissionStage(currentCommissionStage - 1);
            window.scrollTo({ top: 0, behavior: 'smooth' });
          });
        }

        const nextStageBtn = container.querySelector('[data-action="next-stage"]');
        if (nextStageBtn) {
          nextStageBtn.addEventListener('click', () => {
            renderCommissionStage(currentCommissionStage + 1);
            window.scrollTo({ top: 0, behavior: 'smooth' });
          });
        }
      }

      /**
       * Switches from main portfolio gallery to the independent AME SUMI — COMISIONES interface.
       */
      function openCommissionsView() {
        const portfolio = document.getElementById('main-portfolio');
        const commissions = document.getElementById('commissions-view');
        if (!portfolio || !commissions) return;

        portfolio.classList.add('hidden');
        commissions.classList.remove('hidden');
        commissions.classList.add('flex');

        renderCommissionStage(1);
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }

      /**
       * Returns from AME SUMI — COMISIONES back to the main portfolio gallery.
       */
      function closeCommissionsView() {
        const portfolio = document.getElementById('main-portfolio');
        const commissions = document.getElementById('commissions-view');
        if (!portfolio || !commissions) return;

        commissions.classList.add('hidden');
        commissions.classList.remove('flex');
        portfolio.classList.remove('hidden');

        window.scrollTo({ top: 0, behavior: 'smooth' });
      }

      /**
       * Binds the header "SOLICITAR COMISIÓN" button to open the commissions experience.
       */
      function initCommissionsTrigger() {
        const openBtn = document.getElementById('open-commissions-btn');
        if (openBtn) {
          openBtn.addEventListener('click', openCommissionsView);
        }
      }

      /**
       * Artwork data representing all gallery categories.
       * Each artwork supports multiple categories while appearing once in "Todo".
       */
      const ARTWORKS = [
        {
          id: 'art-1',
          categories: ['Estilo FHS'],
          imageUrl: 'https://i.postimg.cc/HkYBVGLB/bvvvb.jpg',
          alt: 'Ilustración Estilo FHS 1'
        },
        {
          id: 'art-2',
          categories: ['Estilo FHS'],
          imageUrl: 'https://i.postimg.cc/yxCTKt5Y/Captura-de-pantalla-(115).png',
          alt: 'Ilustración Estilo FHS 2'
        },
        {
          id: 'art-3',
          categories: ['Estilo FHS'],
          imageUrl: 'https://i.postimg.cc/kMWcsM62/poster-tresm.png',
          alt: 'Ilustración Estilo FHS 3'
        },
        {
          id: 'art-4',
          categories: ['Estilo FHS', 'Fanart'],
          imageUrl: 'https://i.postimg.cc/VLRFy7FM/pudin-duplicate-1.png',
          alt: 'Ilustración Estilo FHS y Fanart'
        },
        {
          id: 'art-5',
          categories: ['Estilo FHS'],
          imageUrl: 'https://i.postimg.cc/dVNm3Lpc/marta-audiciones.png',
          alt: 'Ilustración Estilo FHS 5'
        },
        {
          id: 'art-6',
          categories: ['Fanart', 'Estilo FHS'],
          imageUrl: 'https://i.postimg.cc/XJvH04SG/pn-lo.jpg',
          alt: 'Ilustración Fanart y Estilo FHS'
        },
        {
          id: 'art-7',
          categories: ['Mi estilo', 'Selfship', 'Diseños de personajes'],
          imageUrl: 'https://i.postimg.cc/m2VPPs0V/comi.png',
          alt: 'Ilustración Mi estilo, Selfship y Diseños de personajes'
        },
        {
          id: 'art-8',
          categories: ['Mi estilo', 'Diseños de personajes'],
          imageUrl: 'https://i.postimg.cc/mkmTgbtQ/reina-victoria.png',
          alt: 'Ilustración Reina Victoria'
        },
        {
          id: 'art-9',
          categories: ['Diseños de personajes'],
          imageUrl: 'https://i.postimg.cc/gjm00Ss1/my-man-2.png',
          alt: 'Diseño de personaje'
        },
        {
          id: 'art-10',
          categories: ['Ficha de personajes'],
          imageUrl: 'https://i.postimg.cc/QMZZsB0S/fiicha-1.jpg',
          alt: 'Ficha de personaje'
        }
      ];

      let activeCategory = 'Todo';
      let visibleArtworks = ARTWORKS.slice();
      let currentLightboxIndex = -1;

      /**
       * Fits the image inside the available viewport box while strictly preserving its natural aspect ratio.
       */
      function applyNaturalAspectFit(artwork) {
        const frame = document.getElementById('lightbox-artwork-frame');
        const stage = document.getElementById('lightbox-stage');
        if (!frame || !stage || !artwork) return;

        frame.innerHTML = '';
        const img = document.createElement('img');
        img.src = artwork.imageUrl;
        img.alt = artwork.alt || 'Ilustración';
        img.className = 'rounded-md block';

        const sizeImageToStage = () => {
          const natW = img.naturalWidth || 800;
          const natH = img.naturalHeight || 800;
          const stageRect = stage.getBoundingClientRect();
          const availW = Math.max(120, stageRect.width - 16);
          const availH = Math.max(120, stageRect.height - 16);
          const scale = Math.min(availW / natW, availH / natH);
          const finalW = Math.round(natW * scale);
          const finalH = Math.round(natH * scale);

          img.style.width = `${finalW}px`;
          img.style.height = `${finalH}px`;
          img.style.maxWidth = 'none';
          img.style.maxHeight = 'none';
        };

        img.onload = sizeImageToStage;
        img.onerror = () => {
          img.onerror = null;
          img.src = 'https://placehold.co/800x800/0d0d10/ffffff?text=AME+SUMI+ART';
        };

        frame.appendChild(img);
        if (img.complete && img.naturalWidth > 0) {
          sizeImageToStage();
        }
      }

      function openLightbox(index) {
        if (index < 0 || index >= visibleArtworks.length) return;
        const lightbox = document.getElementById('illustration-lightbox');
        if (!lightbox) return;

        currentLightboxIndex = index;
        lightbox.classList.remove('hidden');
        lightbox.classList.add('flex');
        document.body.style.overflow = 'hidden';

        requestAnimationFrame(() => {
          applyNaturalAspectFit(visibleArtworks[currentLightboxIndex]);
        });
      }

      function closeLightbox() {
        const lightbox = document.getElementById('illustration-lightbox');
        const frame = document.getElementById('lightbox-artwork-frame');
        if (!lightbox) return;

        lightbox.classList.add('hidden');
        lightbox.classList.remove('flex');
        if (frame) frame.innerHTML = '';
        currentLightboxIndex = -1;
        document.body.style.overflow = '';
      }

      function showPrevIllustration() {
        if (!visibleArtworks.length || currentLightboxIndex < 0) return;
        currentLightboxIndex = (currentLightboxIndex - 1 + visibleArtworks.length) % visibleArtworks.length;
        applyNaturalAspectFit(visibleArtworks[currentLightboxIndex]);
      }

      function showNextIllustration() {
        if (!visibleArtworks.length || currentLightboxIndex < 0) return;
        currentLightboxIndex = (currentLightboxIndex + 1) % visibleArtworks.length;
        applyNaturalAspectFit(visibleArtworks[currentLightboxIndex]);
      }

      function initLightboxControls() {
        const lightbox = document.getElementById('illustration-lightbox');
        const closeBtn = document.getElementById('lightbox-close');
        const prevBtn = document.getElementById('lightbox-prev');
        const nextBtn = document.getElementById('lightbox-next');

        if (closeBtn) {
          closeBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            closeLightbox();
          });
        }

        if (prevBtn) {
          prevBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            showPrevIllustration();
          });
        }

        if (nextBtn) {
          nextBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            showNextIllustration();
          });
        }

        if (lightbox) {
          lightbox.addEventListener('click', (e) => {
            if (e.target === lightbox || e.target.id === 'lightbox-stage') {
              closeLightbox();
            }
          });
        }

        document.addEventListener('keydown', (e) => {
          if (currentLightboxIndex < 0) return;
          if (e.key === 'Escape') {
            closeLightbox();
          } else if (e.key === 'ArrowLeft') {
            showPrevIllustration();
          } else if (e.key === 'ArrowRight') {
            showNextIllustration();
          }
        });

        window.addEventListener('resize', () => {
          if (currentLightboxIndex >= 0 && currentLightboxIndex < visibleArtworks.length) {
            applyNaturalAspectFit(visibleArtworks[currentLightboxIndex]);
          }
        });
      }

      /**
       * Renders the gallery grid filtered by category.
       */
      function renderGallery(selectedCategory) {
        const grid = document.getElementById('gallery-grid');
        if (!grid) return;

        activeCategory = selectedCategory;
        visibleArtworks =
          selectedCategory === 'Todo'
            ? ARTWORKS.slice()
            : ARTWORKS.filter((item) => Array.isArray(item.categories) && item.categories.includes(selectedCategory));

        grid.innerHTML = '';
        visibleArtworks.forEach((artwork, idx) => {
          const card = document.createElement('button');
          card.type = 'button';
          card.setAttribute('aria-label', 'Ver ilustración');
          card.className = 'aspect-[4/5] w-full rounded-md overflow-hidden border border-neutral-900 bg-neutral-950 hover:border-neutral-600 transition-colors cursor-pointer block p-0 text-left';

          const img = document.createElement('img');
          img.src = artwork.imageUrl;
          img.alt = artwork.alt || 'Ilustración';
          img.loading = 'lazy';
          img.className = 'w-full h-full object-cover block transition-transform duration-300 hover:scale-[1.02]';
          img.onerror = () => {
            img.onerror = null;
            img.src = 'https://placehold.co/600x750/0d0d10/ffffff?text=AME+SUMI+ART';
          };

          card.appendChild(img);
          card.addEventListener('click', () => openLightbox(idx));
          grid.appendChild(card);
        });
      }

      /**
       * Sets up category filter button click handlers.
       */
      function initCategoryFilters() {
        const buttons = document.querySelectorAll('.filter-btn');
        if (!buttons.length) return;

        buttons.forEach((btn) => {
          btn.addEventListener('click', () => {
            const category = btn.getAttribute('data-filter') || 'Todo';
            buttons.forEach((b) => {
              const isActive = b === btn;
              b.className = isActive
                ? 'filter-btn px-4 py-2 rounded-md text-xs sm:text-sm tracking-[0.1em] uppercase border border-white bg-white text-black font-medium transition-colors'
                : 'filter-btn px-4 py-2 rounded-md text-xs sm:text-sm tracking-[0.1em] uppercase border border-neutral-800 bg-black text-neutral-300 hover:border-neutral-500 hover:text-white transition-colors';
            });
            renderGallery(category);
          });
        });
      }

      document.addEventListener('DOMContentLoaded', () => {
        initSplashScreen();
        initCommissionHoverStars();
        initCommissionsTrigger();
        initCategoryFilters();
        initLightboxControls();
        renderGallery('Todo');
      });
    })();
  </script>
</body>
</html>
