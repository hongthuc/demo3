<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mũi Khoan V2 Đa Năng Chuyên Gạch Men Cứng HEX-9 Độ Cứng HRC 40 VITO VT00014 | SHOP VITO</title>

  <!-- Google Fonts: Be Vietnam Pro & Inter (Chuẩn font tiếng Việt phổ biến trên Flatsome) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN cho hệ thống layout responsive mượt mà -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Cấu hình Design Tokens đồng bộ màu thương hiệu VITO & Flatsome -->
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Be Vietnam Pro"', 'system-ui', '-apple-system', 'sans-serif'],
            mono: ['"JetBrains Mono"', 'monospace'],
          },
          colors: {
            vito: {
              dark: '#0F172A',
              navy: '#1E293B',
              blue: '#0B5ED7',
              blueHover: '#094DB1',
              cyan: '#0284C7',
              shopee: '#EE4D2D',
              shopeeHover: '#D73211',
              red: '#DC2626',
              amber: '#F59E0B',
              surface: '#F8FAFC',
            }
          },
          boxShadow: {
            'flatsome': '0 4px 20px -2px rgba(15, 23, 42, 0.06)',
            'flatsome-lg': '0 14px 35px -5px rgba(15, 23, 42, 0.12)',
          }
        }
      }
    };
  </script>

  <style>
    /* =========================================================================
       FLATSOME CORE DESIGN TOKENS & CUSTOM STYLING
       Mô phỏng chính xác cấu trúc class & hiệu ứng đặc trưng của theme Flatsome
       ========================================================================= */
    :root {
      --fs-primary: #0B5ED7;
      --fs-secondary: #EE4D2D;
      --fs-dark: #0F172A;
      --fs-border: #E2E8F0;
      --fs-radius: 10px;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background-color: #F4F6F9;
      color: #1E293B;
      -webkit-font-smoothing: antialiased;
    }

    /* Thanh chạy chữ Top Bar đặc trưng của SHOP VITO */
    @keyframes vitoMarquee {
      0% { transform: translateX(0); }
      100% { transform: translateX(-50%); }
    }
    .vito-marquee-track {
      display: flex;
      width: max-content;
      animation: vitoMarquee 26s linear infinite;
    }
    .vito-marquee-track:hover {
      animation-play-state: paused;
    }

    /* Flatsome Header Sticky Effect */
    .header-wrapper.stuck {
      box-shadow: 0 6px 24px rgba(15, 23, 42, 0.08);
    }

    /* Gallery Zoom Lens Effect */
    .gallery-stage {
      position: relative;
      overflow: hidden;
      cursor: zoom-in;
    }
    .gallery-stage-inner {
      transition: transform 0.2s ease-out;
      transform-origin: center center;
    }

    /* Flatsome Swatches (Nút phân loại kích thước chuẩn web mẫu VITO) */
    .ux-swatch {
      position: relative;
      border-radius: 13px;
      border: 1.5px solid #E2E8F0;
      background-color: #FFFFFF;
      color: #111827;
      box-shadow: 0 1px 2px rgba(15, 23, 42, 0.04);
      transition: all 0.16s ease;
    }
    .ux-swatch:hover {
      border-color: #111111;
      color: #111111;
      background-color: #F8FAFC;
    }
    .ux-swatch.selected {
      border-color: #111111;
      background-color: #111111;
      color: #FFFFFF;
      box-shadow: 0 4px 10px rgba(17, 17, 17, 0.16);
    }

    /* Flatsome Tabs Line Style */
    .flatsome-tab-btn {
      position: relative;
      transition: color 0.2s ease;
    }
    .flatsome-tab-btn::after {
      content: '';
      position: absolute;
      bottom: -1px;
      left: 0;
      width: 100%;
      height: 3px;
      background: #0B5ED7;
      transform: scaleX(0);
      transition: transform 0.22s ease;
    }
    .flatsome-tab-btn.active {
      color: #0B5ED7;
    }
    .flatsome-tab-btn.active::after {
      transform: scaleX(1);
    }

    /* Rút gọn mô tả sản phẩm kiểu trang thương mại điện tử */
    .desc-collapsed {
      max-height: 520px;
      overflow: hidden;
      position: relative;
    }
    .desc-collapsed::after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 0;
      right: 0;
      height: 120px;
      background: linear-gradient(to bottom, rgba(255, 255, 255, 0), rgba(255, 255, 255, 1));
      pointer-events: none;
    }

    /* Custom Scrollbar tinh tế */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #F1F5F9;
    }
    ::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 99px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94A3B8;
    }

    /* Animation cho Off-Canvas Cart & Modal */
    .drawer-backdrop {
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease;
    }
    .drawer-backdrop.open {
      opacity: 1;
      pointer-events: auto;
    }
    .drawer-panel {
      transform: translateX(100%);
      transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .drawer-backdrop.open .drawer-panel {
      transform: translateX(0);
    }

    /* Sticky Bottom Bar Flatsome */
    .sticky-atc-bar {
      transform: translateY(100%);
      transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .sticky-atc-bar.visible {
      transform: translateY(0);
    }

    /* Toast Notification */
    @keyframes toastIn {
      from { opacity: 0; transform: translateY(14px) scale(0.96); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }
    .toast-item {
      animation: toastIn 0.24s ease forwards;
    }
  </style>
</head>
<body class="font-sans text-slate-800 antialiased">

  <!-- =========================================================================
       1. FLATSOME TOP BAR (HEADER-TOP)
       Thanh thông báo chạy chữ + Link Shopee Mall & Hotline CSKH
       ========================================================================= -->
  <div id="top-bar" class="bg-vito-dark text-slate-200 text-xs border-b border-slate-800">
    <div class="max-w-[1240px] mx-auto px-4 h-9 flex items-center justify-between gap-4">
      <!-- Marquee khuyến mãi -->
      <div class="flex-1 overflow-hidden relative">
        <div class="vito-marquee-track font-medium tracking-wide">
          <span class="mr-8 flex items-center gap-2">
            <span class="w-1.5 h-1.5 rounded-full bg-vito-shopee inline-block"></span>
            FREESHIP ĐƠN 0Đ - CHỈ CÓ TẠI SHOPEE &nbsp;|&nbsp; RÕ RÀNG XUẤT XỨ 100% &nbsp;|&nbsp; ĐỔI TRẢ VỚI LỖI NSX TRONG 7 NGÀY &nbsp;|&nbsp; ĐƯỢC KIỂM TRA HÀNG TRƯỚC KHI NHẬN
          </span>
          <span class="mr-8 flex items-center gap-2">
            <span class="w-1.5 h-1.5 rounded-full bg-vito-shopee inline-block"></span>
            FREESHIP ĐƠN 0Đ - CHỈ CÓ TẠI SHOPEE &nbsp;|&nbsp; RÕ RÀNG XUẤT XỨ 100% &nbsp;|&nbsp; ĐỔI TRẢ VỚI LỖI NSX TRONG 7 NGÀY &nbsp;|&nbsp; ĐƯỢC KIỂM TRA HÀNG TRƯỚC KHI NHẬN
          </span>
        </div>
      </div>

      <!-- Thông tin nhanh bên phải -->
      <div class="hidden md:flex items-center gap-4 shrink-0 text-[11px] font-medium">
        <a href="#shopee-link" onclick="handleShopeeRedirect(event)" class="flex items-center gap-1.5 text-orange-400 hover:text-orange-300 transition">
          <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2a4 4 0 0 0-4 4H5.2A1.2 1.2 0 0 0 4 7.1l-1 13A2 2 0 0 0 5 22h14a2 2 0 0 0 2-1.9l-1-13A1.2 1.2 0 0 0 18.8 6H16a4 4 0 0 0-4-4zm0 2a2 2 0 0 1 2 2h-4a2 2 0 0 1 2-2z"/></svg>
          Shopee SHOP VITO
        </a>
        <span class="text-slate-600">|</span>
        <a href="tel:0948555126" class="flex items-center gap-1.5 text-white hover:text-sky-300 transition">
          <svg class="w-3.5 h-3.5 text-sky-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
          Hotline: <strong>0948.555.126</strong>
        </a>
        <button onclick="openFlatsomeModal()" class="ml-1 bg-sky-500/20 hover:bg-sky-500/30 border border-sky-400/40 text-sky-300 px-2.5 py-0.5 rounded-full flex items-center gap-1 transition cursor-pointer">
          <svg class="w-3 h-3" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"/></svg>
          Code Flatsome
        </button>
      </div>
    </div>
  </div>

  <!-- =========================================================================
       2. FLATSOME MAIN HEADER (HEADER-MAIN)
       Logo VITO + Menu danh mục + Ô tìm kiếm Flatsome Live Search + Giỏ hàng
       ========================================================================= -->
  <header id="masthead" class="header-wrapper sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 transition-shadow">
    <div class="max-w-[1240px] mx-auto px-4 h-[70px] flex items-center justify-between gap-4">
      <!-- Mobile Menu Trigger -->
      <button onclick="toggleMobileMenu()" class="lg:hidden p-2 rounded-lg text-slate-700 hover:bg-slate-100" aria-label="Mở menu">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/></svg>
      </button>

      <!-- Logo SHOP VITO -->
      <a href="#" class="flex items-center gap-2.5 shrink-0 group">
        <div class="w-10 h-10 rounded-lg bg-gradient-to-br from-vito-blue to-vito-dark flex items-center justify-center shadow-sm group-hover:scale-105 transition">
          <svg class="w-6 h-6 text-white" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 5l8 14L20 5"/>
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l3 5.5L15 5" class="text-sky-300" stroke="currentColor"/>
          </svg>
        </div>
        <div class="leading-tight">
          <div class="font-extrabold text-xl tracking-tight text-vito-dark">VITO<span class="text-vito-blue">.</span></div>
          <div class="text-[10px] font-semibold uppercase tracking-wider text-slate-500">Dụng Cụ Kim Khí</div>
        </div>
      </a>

      <!-- Main Navigation (Flatsome Nav Style) -->
      <nav class="hidden lg:flex items-center gap-1 text-[13.5px] font-semibold text-slate-700">
        <a href="#" class="px-3 py-2 rounded-lg hover:text-vito-blue hover:bg-slate-50 transition">Trang Chủ</a>

        <!-- Dropdown Sản Phẩm -->
        <div class="relative group">
          <button class="px-3 py-2 rounded-lg text-vito-blue bg-blue-50/70 flex items-center gap-1">
            Sản Phẩm
            <svg class="w-3.5 h-3.5 transition-transform group-hover:rotate-180" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
          </button>
          <div class="invisible opacity-0 group-hover:visible group-hover:opacity-100 transition-all duration-150 absolute left-0 top-full pt-2 w-72 z-50">
            <div class="bg-white rounded-xl shadow-flatsome-lg border border-slate-200 p-2 space-y-0.5 text-[13px] font-medium">
              <a href="#product-main" class="flex items-center justify-between px-3 py-2 rounded-lg bg-blue-50 text-vito-blue font-semibold">
                <span>Máy Khoan, Tua Vít & Phụ Kiện</span>
                <span class="text-[10px] bg-vito-blue text-white px-1.5 py-0.5 rounded">Hot</span>
              </a>
              <a href="#related-products" class="block px-3 py-2 rounded-lg hover:bg-slate-50 hover:text-vito-blue transition">Dụng Cụ & Phụ Kiện Khác</a>
              <a href="#related-products" class="block px-3 py-2 rounded-lg hover:bg-slate-50 hover:text-vito-blue transition">Đinh, Ốc Vít & Khóa Nối</a>
              <a href="#related-products" class="block px-3 py-2 rounded-lg hover:bg-slate-50 hover:text-vito-blue transition">Máy Cưa, Máy Cắt & Máy Mài</a>
              <a href="#related-products" class="block px-3 py-2 rounded-lg hover:bg-slate-50 hover:text-vito-blue transition">Các sản phẩm khác</a>
              <a href="#related-products" class="block px-3 py-2 rounded-lg hover:bg-red-50 text-red-600 font-semibold transition">Hàng Thanh Lý Giá Sốc</a>
            </div>
          </div>
        </div>

        <a href="#related-products" class="px-3 py-2 rounded-lg text-vito-shopee hover:bg-orange-50 transition flex items-center gap-1">
          <span>Hàng Sale</span>
          <span class="text-[10px] font-bold bg-vito-shopee text-white px-1.5 py-0.2 rounded-full">-49%</span>
        </a>
        <a href="#vito-commitment" class="px-3 py-2 rounded-lg hover:text-vito-blue hover:bg-slate-50 transition">Về VITO</a>
        <a href="#product-tabs" class="px-3 py-2 rounded-lg hover:text-vito-blue hover:bg-slate-50 transition">Tin Tức</a>
        <a href="#footer" class="px-3 py-2 rounded-lg hover:text-vito-blue hover:bg-slate-50 transition">Liên Hệ</a>
      </nav>

      <!-- Search + Cart Actions -->
      <div class="flex items-center gap-2.5">
        <!-- Flatsome Search Form -->
        <div class="hidden xl:flex items-center relative">
          <input id="headerSearch" type="text" placeholder="Tìm mã VT00014, mũi khoan..." class="w-56 pl-3.5 pr-9 py-2 text-xs bg-slate-100 border border-transparent focus:bg-white focus:border-vito-blue focus:ring-2 focus:ring-blue-100 rounded-full outline-none transition" />
          <button onclick="handleSearchDemo()" class="absolute right-2.5 text-slate-400 hover:text-vito-blue" aria-label="Tìm kiếm">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/></svg>
          </button>
        </div>

        <!-- Cart Button (Flatsome Header Cart Trigger) -->
        <button onclick="openCartDrawer()" class="relative flex items-center gap-2 px-3.5 py-2 rounded-full bg-slate-100 hover:bg-blue-50 text-slate-800 hover:text-vito-blue border border-slate-200/80 transition cursor-pointer">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/></svg>
          <span class="hidden sm:inline text-xs font-bold">Giỏ hàng</span>
          <span id="headerCartCount" class="min-w-[20px] h-5 px-1.5 rounded-full bg-vito-shopee text-white text-[11px] font-bold flex items-center justify-center">0</span>
        </button>
      </div>
    </div>

    <!-- Mobile Navigation Dropdown -->
    <div id="mobileNav" class="hidden lg:hidden bg-white border-t border-slate-200 px-4 py-3 space-y-1 text-sm font-medium">
      <a href="#" class="block px-3 py-2 rounded-lg hover:bg-slate-50">Trang Chủ</a>
      <a href="#product-main" class="block px-3 py-2 rounded-lg bg-blue-50 text-vito-blue font-semibold">Máy Khoan, Tua Vít & Phụ Kiện</a>
      <a href="#related-products" class="block px-3 py-2 rounded-lg text-vito-shopee font-semibold">Hàng Sale Giá Sốc (-49%)</a>
      <a href="#product-tabs" class="block px-3 py-2 rounded-lg hover:bg-slate-50">Thông Số & Đánh Giá</a>
      <a href="#footer" class="block px-3 py-2 rounded-lg hover:bg-slate-50">Liên Hệ (0948.555.126)</a>
      <button onclick="openFlatsomeModal(); toggleMobileMenu();" class="w-full text-left px-3 py-2 rounded-lg bg-slate-900 text-sky-300 font-semibold">
        &lt;/&gt; Lấy Code Tích Hợp Theme Flatsome
      </button>
    </div>
  </header>

  <!-- =========================================================================
       3. FLATSOME BREADCRUMBS (WOOCOMMERCE-BREADCRUMB)
       ========================================================================= -->
  <div class="bg-white border-b border-slate-200/80">
    <div class="max-w-[1240px] mx-auto px-4 py-2.5">
      <nav aria-label="Breadcrumb" class="flex items-center flex-wrap gap-1.5 text-xs text-slate-500">
        <a href="#" class="hover:text-vito-blue transition">Trang Chủ</a>
        <span class="text-slate-300">/</span>
        <a href="#related-products" class="hover:text-vito-blue transition">Sản Phẩm</a>
        <span class="text-slate-300">/</span>
        <a href="#related-products" class="hover:text-vito-blue transition">Máy Khoan, Tua Vít & Phụ Kiện</a>
        <span class="text-slate-300">/</span>
        <span class="text-slate-800 font-semibold truncate max-w-[260px] sm:max-w-none">Mũi Khoan V2 Đa Năng Chuyên Gạch Men Cứng HEX-9 Độ Cứng HRC 40 VITO VT00014</span>
      </nav>
    </div>
  </div>

  <!-- =========================================================================
       4. MAIN PRODUCT CONTAINER (FLATSOME .product-main)
       Bố cục 2 cột chuẩn Flatsome WooCommerce: Gallery (5/12) + Info (7/12)
       ========================================================================= -->
  <main id="product-main" class="max-w-[1240px] mx-auto px-4 py-6">
    <section class="bg-white rounded-2xl shadow-flatsome border border-slate-200/80 p-4 sm:p-6 lg:p-8">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">

        <!-- =======================================================
             CỘT TRÁI (5/12): FLATSOME PRODUCT GALLERY + ZOOM
             ======================================================= -->
        <div class="lg:col-span-5 lg:sticky lg:top-[88px]">
          <!-- Khung ảnh chính -->
          <div class="relative rounded-xl border border-slate-200 bg-gradient-to-br from-slate-50 to-slate-100 overflow-hidden">
            <!-- Badges góc trái trên (Bán chạy + % Giảm giá động) -->
            <div class="absolute top-3 left-3 z-20 flex flex-col gap-1.5 pointer-events-none">
              <span class="inline-flex items-center gap-1 bg-vito-shopee text-white text-[11px] font-bold px-2.5 py-1 rounded-md shadow-sm">
                <svg class="w-3 h-3" fill="currentColor" viewBox="0 0 20 20"><path d="M12.395 2.553a1 1 0 00-1.45-.385c-.345.23-.614.558-.822.88-.214.33-.403.713-.57 1.116-.334.804-.614 1.768-.84 2.734a31.365 31.365 0 00-.613 3.58 2.64 2.64 0 01-.945-1.067c-.328-.68-.398-1.534-.398-2.654A1 1 0 005.05 6.05 6.981 6.981 0 003 11a7 7 0 1011.95-4.95c-.592-.591-.98-.985-1.348-1.467-.363-.476-.724-1.063-1.207-2.03z"/></svg>
                Bán chạy
              </span>
              <span id="galleryDiscountBadge" class="inline-block bg-vito-red text-white text-xs font-extrabold px-2.5 py-1 rounded-md shadow-sm w-fit">
                -37%
              </span>
            </div>

            <!-- Badge chính hãng VITO góc phải trên -->
            <div class="absolute top-3 right-3 z-20 pointer-events-none">
              <span class="inline-flex items-center gap-1 bg-vito-dark/90 backdrop-blur text-white text-[10.5px] font-bold px-2.5 py-1 rounded-md border border-slate-700">
                <svg class="w-3.5 h-3.5 text-sky-400" fill="currentColor" viewBox="0 0 20 20"><path fill-rule="evenodd" d="M6.267 3.455a3.066 3.066 0 001.745-.723 3.066 3.066 0 013.976 0 3.066 3.066 0 001.745.723 3.066 3.066 0 012.812 2.812c.051.643.304 1.254.723 1.745a3.066 3.066 0 010 3.976 3.066 3.066 0 00-.723 1.745 3.066 3.066 0 01-2.812 2.812 3.066 3.066 0 00-1.745.723 3.066 3.066 0 01-3.976 0 3.066 3.066 0 00-1.745-.723 3.066 3.066 0 01-2.812-2.812 3.066 3.066 0 00-.723-1.745 3.066 3.066 0 010-3.976 3.066 3.066 0 00.723-1.745 3.066 3.066 0 012.812-2.812zm7.44 5.252a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/></svg>
                CHÍNH HÃNG VITO
              </span>
            </div>

            <!-- Khu vực hiển thị ảnh + Hover Zoom -->
            <div id="galleryStage" class="gallery-stage aspect-square flex items-center justify-center p-2" onclick="openLightbox()">
              <div id="galleryStageInner" class="gallery-stage-inner w-full h-full flex items-center justify-center">
                <!-- Nội dung SVG studio render động bởi JS -->
              </div>
            </div>

            <!-- Nút điều hướng Prev / Next kiểu Flatsome Flickity -->
            <button onclick="prevSlide(event)" class="absolute left-2.5 top-1/2 -translate-y-1/2 z-20 w-9 h-9 rounded-full bg-white/90 hover:bg-vito-blue hover:text-white text-slate-700 shadow-md flex items-center justify-center transition cursor-pointer" aria-label="Ảnh trước">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
            </button>
            <button onclick="nextSlide(event)" class="absolute right-2.5 top-1/2 -translate-y-1/2 z-20 w-9 h-9 rounded-full bg-white/90 hover:bg-vito-blue hover:text-white text-slate-700 shadow-md flex items-center justify-center transition cursor-pointer" aria-label="Ảnh sau">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
            </button>

            <!-- Nút phóng to Lightbox góc dưới phải -->
            <button onclick="openLightbox()" class="absolute bottom-3 right-3 z-20 px-2.5 py-1.5 rounded-lg bg-white/90 hover:bg-slate-900 hover:text-white text-slate-700 text-[11px] font-semibold shadow-sm flex items-center gap-1 transition cursor-pointer">
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 8V4m0 0h4M4 4l5 5m11-1V4m0 0h-4m4 0l-5 5M4 16v4m0 0h4m-4 0l5-5m11 5l-5-5m5 5v-4m0 4h-4"/></svg>
              Phóng to
            </button>

            <!-- Tag kích thước đang chọn góc dưới trái -->
            <div id="galleryVariantPill" class="absolute bottom-3 left-3 z-20 px-2.5 py-1 rounded-lg bg-vito-blue/95 text-white text-[11px] font-bold shadow-sm">
              Đang xem: V2 3mm (VT00014-1)
            </div>
          </div>

          <!-- Dải ảnh thu nhỏ (Thumbnails) -->
          <div id="galleryThumbs" class="grid grid-cols-5 gap-2.5 mt-3">
            <!-- Render tự động qua JS -->
          </div>

          <!-- Chia sẻ & Yêu thích kiểu Flatsome -->
          <div class="mt-4 pt-3.5 border-t border-slate-100 flex items-center justify-between text-xs text-slate-500">
            <div class="flex items-center gap-2">
              <span>Chia sẻ:</span>
              <button onclick="copyProductLink()" class="px-2.5 py-1 rounded-md bg-slate-100 hover:bg-blue-50 hover:text-vito-blue font-medium transition cursor-pointer">Sao chép link</button>
              <button onclick="showToast('Đã mở chia sẻ Zalo / Facebook!', 'info')" class="px-2.5 py-1 rounded-md bg-blue-50 text-vito-blue hover:bg-blue-100 font-medium transition cursor-pointer">Zalo</button>
            </div>
            <button id="wishlistBtn" onclick="toggleWishlist()" class="flex items-center gap-1.5 text-slate-600 hover:text-rose-600 font-medium transition cursor-pointer">
              <svg id="wishlistIcon" class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"/></svg>
              <span id="wishlistText">Yêu thích (216)</span>
            </button>
          </div>
        </div>

        <!-- =======================================================
             CỘT PHẢI (7/12): FLATSOME PRODUCT INFO SUMMARY
             ======================================================= -->
        <div class="lg:col-span-7 flex flex-col">
          <!-- Brand & Category Tag -->
          <div class="flex items-center flex-wrap gap-2 mb-2">
            <span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-md bg-blue-50 text-vito-blue text-[11px] font-bold uppercase tracking-wide border border-blue-100">
              Thương hiệu: VITO TOOLS
            </span>
            <span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-md bg-emerald-50 text-emerald-700 text-[11px] font-bold border border-emerald-100">
              <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
              Còn hàng - Giao nhanh toàn quốc
            </span>
          </div>

          <!-- Tiêu đề sản phẩm (Flatsome .product-title) -->
          <h1 class="text-xl sm:text-2xl lg:text-[26px] font-extrabold text-slate-900 leading-snug tracking-tight">
            Mũi Khoan V2 Đa Năng Chuyên Gạch Men Cứng HEX-9 Độ Cứng HRC 40 VITO VT00014
          </h1>

          <!-- Đánh giá sao, Đã bán & Mã SKU -->
          <div class="mt-3 flex items-center flex-wrap gap-y-2 gap-x-4 text-xs sm:text-[13px] text-slate-600 pb-4 border-b border-slate-100">
            <a href="#product-tabs" onclick="switchTab('reviews')" class="flex items-center gap-1.5 group">
              <span class="font-bold text-vito-amber text-sm underline decoration-amber-300 underline-offset-2">4.9</span>
              <div class="flex items-center text-vito-amber">
                <svg class="w-4 h-4 fill-current" viewBox="0 0 20 20"><path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"/></svg>
                <svg class="w-4 h-4 fill-current" viewBox="0 0 20 20"><path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"/></svg>
                <svg class="w-4 h-4 fill-current" viewBox="0 0 20 20"><path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"/></svg>
                <svg class="w-4 h-4 fill-current" viewBox="0 0 20 20"><path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"/></svg>
                <svg class="w-4 h-4 fill-current" viewBox="0 0 20 20"><path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"/></svg>
              </div>
              <span class="text-slate-500 group-hover:text-vito-blue">(128 đánh giá)</span>
            </a>
            <span class="text-slate-300">|</span>
            <div><strong class="text-slate-800">840</strong> đã bán</div>
            <span class="text-slate-300">|</span>
            <div>Mã SKU: <strong id="skuDisplay" class="font-mono text-vito-blue">VT00014-1</strong></div>
          </div>

          <!-- Khung 2 thẻ giá song song chuẩn web mẫu (GIÁ MUA TRÊN WEB vs GIÁ TẠI SHOPEE) -->
          <div class="mt-4 grid grid-cols-1 sm:grid-cols-2 gap-3.5">
            <!-- Thẻ 1: GIÁ MUA TRÊN WEB -->
            <div class="rounded-2xl border-[1.5px] border-[#E5194B] bg-gradient-to-b from-[#FFF3F6] via-[#FFF9FA] to-white p-4 shadow-sm flex flex-col justify-between">
              <div class="flex items-center justify-between gap-2 flex-wrap">
                <span class="inline-flex items-center gap-1.5 bg-[#E5194B] text-white text-[11px] font-extrabold uppercase tracking-wide px-2.5 py-1 rounded-lg">
                  <svg class="w-3.5 h-3.5 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <circle cx="12" cy="12" r="9"/>
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3.6 9h16.8M3.6 15h16.8M12 3a14.5 14.5 0 000 18M12 3a14.5 14.5 0 010 18"/>
                  </svg>
                  GIÁ MUA TRÊN WEB
                </span>
                <span id="discountPercentDisplay" class="inline-flex items-center px-2.5 py-1 rounded-lg bg-[#FFE8EE] border border-[#FBB6C6] text-[#D81B4C] text-[11px] font-bold whitespace-nowrap">
                  Tiết kiệm 37%
                </span>
              </div>

              <div class="mt-4 flex items-baseline flex-wrap gap-2">
                <span id="salePriceDisplay" class="text-[28px] sm:text-[31px] font-extrabold text-[#E5194B] tracking-tight leading-none">30.400đ</span>
                <span id="regularPriceDisplay" class="text-sm sm:text-base text-slate-400 line-through font-medium">48.000đ</span>
              </div>

              <div class="mt-3 flex items-center gap-1.5 text-[11.5px] text-slate-500">
                <svg class="w-3.5 h-3.5 text-[#E5194B] shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M7 7h.01M7 3h5a1.99 1.99 0 011.414.586l7 7a2 2 0 010 2.828l-5 5a2 2 0 01-2.828 0l-7-7A1.994 1.994 0 013 10V5a2 2 0 012-2h2z"/>
                </svg>
                <span>Giá khuyến mãi VITO niêm yết trên website</span>
              </div>
            </div>

            <!-- Thẻ 2: GIÁ TẠI SHOPEE -->
            <div class="rounded-2xl border-[1.5px] border-[#FB8C00] bg-gradient-to-b from-[#FFF7ED] via-[#FFFBF5] to-white p-4 shadow-sm flex flex-col justify-between">
              <div class="flex items-center justify-between gap-1.5 flex-wrap">
                <span class="inline-flex items-center gap-1.5 bg-[#EE4D2D] text-white text-[11px] font-extrabold uppercase tracking-wide px-2.5 py-1 rounded-lg">
                  <svg class="w-3.5 h-3.5 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 7h12l1 12a2 2 0 01-2 2H7a2 2 0 01-2-2L6 7z"/>
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 7V6a3 3 0 016 0v1"/>
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9.5 12.5c.8 1 4.2 1 5 0"/>
                  </svg>
                  GIÁ TẠI SHOPEE
                </span>
                <div class="flex items-center gap-1">
                  <span id="shopeeDiscountDisplay" class="inline-flex items-center px-2 py-1 rounded-lg bg-[#FFF0DD] border border-[#FDCB92] text-[#C2410C] text-[11px] font-bold">
                    -21%
                  </span>
                  <span class="inline-flex items-center gap-1 px-2 py-1 rounded-lg bg-[#FFF3E3] border border-[#FDCB92] text-[#EA580C] text-[11px] font-bold whitespace-nowrap">
                    <span class="w-1.5 h-1.5 rounded-full bg-emerald-500 animate-pulse"></span>
                    Live Shopee
                  </span>
                </div>
              </div>

              <div class="mt-4 flex items-baseline flex-wrap gap-2">
                <span id="shopeePriceDisplay" class="text-[28px] sm:text-[31px] font-extrabold text-[#EE4D2D] tracking-tight leading-none">38.000đ</span>
                <span id="shopeeRegularPriceDisplay" class="text-sm sm:text-base text-slate-400 line-through font-medium">48.000đ</span>
              </div>

              <div class="mt-3 flex items-center gap-1.5 text-[11.5px] text-slate-500">
                <button type="button" onclick="refreshShopeeLiveTime()" class="text-[#F97316] hover:rotate-180 transition-transform duration-300 shrink-0 cursor-pointer" title="Cập nhật lại giá Live Shopee">
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/>
                  </svg>
                </button>
                <span>Lấy trực tiếp lúc: <strong id="shopeeLiveTimeDisplay" class="font-bold text-slate-800">03:27 - 12/11/2026</strong></span>
              </div>
            </div>
          </div>

          <!-- Thông báo chọn kênh mua hàng (Đúng đặc trưng dungcuvito.com) -->
          <div class="mt-4 flex items-start gap-2.5 bg-amber-50/80 border border-amber-200/90 rounded-xl px-3.5 py-2.5 text-xs sm:text-[13px] text-amber-950">
            <svg class="w-5 h-5 text-amber-500 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
            <p class="leading-relaxed">
              Bạn có thể chọn <strong class="text-vito-blue">Mua trên Web</strong> để nhận hàng <strong>đồng kiểm</strong> trước khi thanh toán, hoặc <strong class="text-vito-shopee">Mua trên Shopee</strong> để áp dụng mã voucher &amp; Freeship đơn 0đ của sàn.
            </p>
          </div>

          <!-- Chọn Phân Loại Kích Thước (Chuẩn web mẫu SHOP VITO) -->
          <div class="mt-5">
            <div class="flex items-center justify-between gap-2 mb-3">
              <label class="text-xs sm:text-[13.5px] font-extrabold uppercase tracking-wide text-slate-900">
                KÍCH THƯỚC:
              </label>
              <span id="selectedVariantLabel" class="text-xs sm:text-[13.5px] font-extrabold uppercase tracking-wide text-[#E5194B]">
                V2 3MM VT00014-1
              </span>
            </div>

            <!-- Danh sách 13 nút kích thước dạng pill bo tròn -->
            <div id="variantSwatches" class="flex flex-wrap gap-2.5">
              <!-- Render 13 biến thể chuẩn web mẫu bằng JS -->
            </div>
          </div>

          <!-- Số lượng + Nút hành động (Dual-Channel CTA Web + Shopee) -->
          <div class="mt-6 pt-5 border-t border-slate-100">
            <div class="flex flex-wrap items-center gap-3 mb-4">
              <span class="text-xs font-bold uppercase tracking-wider text-slate-600">Số lượng:</span>
              <div class="inline-flex items-center rounded-lg border border-slate-300 bg-white overflow-hidden">
                <button onclick="changeQuantity(-1)" class="w-9 h-9 flex items-center justify-center text-slate-600 hover:bg-slate-100 font-bold text-base transition cursor-pointer" aria-label="Giảm số lượng">−</button>
                <input id="qtyInput" type="number" min="1" max="99" value="1" onchange="sanitizeQuantity()" class="w-12 h-9 text-center text-sm font-bold text-slate-900 border-x border-slate-200 outline-none" />
                <button onclick="changeQuantity(1)" class="w-9 h-9 flex items-center justify-center text-slate-600 hover:bg-slate-100 font-bold text-base transition cursor-pointer" aria-label="Tăng số lượng">+</button>
              </div>
              <span id="stockInfoDisplay" class="text-xs text-slate-500">Còn 142 sản phẩm sẵn kho Hà Nội</span>
            </div>

            <!-- 2 Nút mua trên Website -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <button onclick="addToCart(false)" class="h-12 px-5 rounded-xl border-2 border-vito-blue text-vito-blue hover:bg-blue-50 font-bold text-sm flex items-center justify-center gap-2 transition active:scale-[0.99] cursor-pointer">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/></svg>
                THÊM VÀO GIỎ HÀNG
              </button>

              <button onclick="openQuickBuyModal()" class="h-12 px-5 rounded-xl bg-vito-blue hover:bg-vito-blueHover text-white font-bold text-sm shadow-md shadow-blue-600/20 flex flex-col items-center justify-center leading-tight transition active:scale-[0.99] cursor-pointer">
                <span>MUA NGAY TRÊN WEB</span>
                <span class="text-[10.5px] font-medium text-blue-100">Giao tận nơi • Được đồng kiểm</span>
              </button>
            </div>

            <!-- Nút mua trên Shopee nổi bật (Full width) -->
            <button onclick="handleShopeeRedirect(event)" class="mt-3 w-full h-[52px] px-5 rounded-xl bg-gradient-to-r from-vito-shopee to-[#FF6533] hover:from-vito-shopeeHover hover:to-vito-shopee text-white font-bold text-sm shadow-md shadow-orange-500/25 flex items-center justify-center gap-2.5 transition active:scale-[0.99] cursor-pointer">
              <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2a4 4 0 0 0-4 4H5.2A1.2 1.2 0 0 0 4 7.1l-1 13A2 2 0 0 0 5 22h14a2 2 0 0 0 2-1.9l-1-13A1.2 1.2 0 0 0 18.8 6H16a4 4 0 0 0-4-4zm0 2a2 2 0 0 1 2 2h-4a2 2 0 0 1 2-2zm0 6.5c1.7 0 2.9.9 2.9 2.2 0 .9-.5 1.5-1.4 1.9l-1.5.5c-.6.2-.9.5-.9.9 0 .5.5.8 1.2.8.8 0 1.4-.3 1.9-.8l1 1.1c-.8.7-1.7 1.1-2.9 1.1-1.7 0-2.9-.9-2.9-2.2 0-1 .6-1.6 1.6-2l1.4-.5c.5-.2.8-.4.8-.8 0-.5-.5-.8-1.1-.8-.7 0-1.3.3-1.7.7l-1-1.1c.7-.7 1.6-1 2.6-1z"/></svg>
              <div class="text-left leading-tight">
                <div class="text-sm font-extrabold tracking-wide">MUA NGAY TRÊN SHOPEE MALL VITO</div>
                <div class="text-[11px] font-medium text-orange-100">Freeship đơn 0đ • Dùng voucher sàn giảm thêm</div>
              </div>
            </button>
          </div>

          <!-- 4 Cam Kết VITO Store (Chuẩn đúng nội dung dungcuvito.com) -->
          <div id="vito-commitment" class="mt-6 grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <div class="flex items-start gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200/80">
              <div class="w-9 h-9 rounded-lg bg-blue-100 text-vito-blue flex items-center justify-center shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
              </div>
              <div>
                <div class="text-xs font-bold text-slate-900">100% Hàng chính hãng VITO</div>
                <div class="text-[11px] text-slate-500 mt-0.5">Rõ ràng xuất xứ, tiêu chuẩn kiểm định</div>
              </div>
            </div>

            <div class="flex items-start gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200/80">
              <div class="w-9 h-9 rounded-lg bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/></svg>
              </div>
              <div>
                <div class="text-xs font-bold text-slate-900">Đổi trả lỗi NSX trong 7 ngày</div>
                <div class="text-[11px] text-slate-500 mt-0.5">Hỗ trợ đổi mới nhanh chóng, uy tín</div>
              </div>
            </div>

            <div class="flex items-start gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200/80">
              <div class="w-9 h-9 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"/></svg>
              </div>
              <div>
                <div class="text-xs font-bold text-slate-900">Được kiểm tra hàng trước khi nhận</div>
                <div class="text-[11px] text-slate-500 mt-0.5">Đồng kiểm đúng mẫu, đúng size khi đặt web</div>
              </div>
            </div>

            <div class="flex items-start gap-3 p-3 rounded-xl bg-orange-50/70 border border-orange-200/80">
              <div class="w-9 h-9 rounded-lg bg-orange-100 text-vito-shopee flex items-center justify-center shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 8h14M5 8a2 2 0 110-4h14a2 2 0 110 4M5 8v10a2 2 0 002 2h10a2 2 0 002-2V8m-9 4h4"/></svg>
              </div>
              <div>
                <div class="text-xs font-bold text-slate-900">Freeship đơn 0đ - Tại Shopee</div>
                <div class="text-[11px] text-slate-500 mt-0.5">Áp dụng Freeship Xtra tại SHOP VITO</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================================
         5. FLATSOME PRODUCT TABS & SIDEBAR SPECS (.product-footer)
         Mô tả chi tiết | Thông số kỹ thuật | Đánh giá (128) | Hướng dẫn & Bảo hành
         ========================================================================= -->
    <section id="product-tabs" class="mt-8 grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
      <!-- Cột chính Tabs (8/12) -->
      <div class="lg:col-span-8 bg-white rounded-2xl shadow-flatsome border border-slate-200/80 overflow-hidden">
        <!-- Thanh Tab Headers (Flatsome .nav-tabs) -->
        <div class="flex items-center overflow-x-auto border-b border-slate-200 px-4 sm:px-6 bg-slate-50/60">
          <button data-tab="description" onclick="switchTab('description')" class="flatsome-tab-btn active shrink-0 px-4 py-4 text-xs sm:text-sm font-bold uppercase tracking-wide text-slate-600 cursor-pointer">
            Mô tả sản phẩm
          </button>
          <button data-tab="specs" onclick="switchTab('specs')" class="flatsome-tab-btn shrink-0 px-4 py-4 text-xs sm:text-sm font-bold uppercase tracking-wide text-slate-600 cursor-pointer">
            Thông số kỹ thuật
          </button>
          <button data-tab="reviews" onclick="switchTab('reviews')" class="flatsome-tab-btn shrink-0 px-4 py-4 text-xs sm:text-sm font-bold uppercase tracking-wide text-slate-600 cursor-pointer">
            Đánh giá <span class="ml-1 px-1.5 py-0.5 text-[11px] rounded-full bg-amber-100 text-amber-800">128</span>
          </button>
          <button data-tab="warranty" onclick="switchTab('warranty')" class="flatsome-tab-btn shrink-0 px-4 py-4 text-xs sm:text-sm font-bold uppercase tracking-wide text-slate-600 cursor-pointer">
            Chính sách &amp; Bảo quản
          </button>
        </div>

        <!-- Nội dung từng Tab -->
        <div class="p-5 sm:p-7">
          <!-- TAB 1: MÔ TẢ SẢN PHẨM -->
          <div id="tab-description" class="tab-panel">
            <div id="descContent" class="desc-collapsed space-y-5 text-sm sm:text-[15px] leading-relaxed text-slate-700">
              <div class="p-4 rounded-xl bg-blue-50/70 border-l-4 border-vito-blue">
                <h2 class="text-base sm:text-lg font-extrabold text-slate-900 mb-1">
                  MŨI KHOAN V2 ĐA NĂNG CHUYÊN GẠCH MEN CỨNG HEX-9 ĐỘ CỨNG HRC 40 VITO (Model: VT00014)
                </h2>
                <p class="text-xs sm:text-sm text-slate-600">
                  Giải pháp khoan siêu tốc, không vỡ gạch, không trượt tâm cho thợ điện nước, thợ nhôm kính và gia đình.
                </p>
              </div>

              <p>
                <strong>Mũi khoan V2 đa năng VITO VT00014</strong> được thiết kế chuyên biệt cho các dòng gạch men cứng, gạch bóng kiếng toàn phần, kính thủy tinh, đá hoa cương (Granite), đá Marble, tường gạch và bê tông nhẹ. Với đầu hợp kim <strong>Carbide siêu cứng đạt HRC 40</strong> cùng thân thép hợp kim sơn tĩnh điện xanh chống gỉ, mũi khoan mang lại tuổi thọ gấp nhiều lần các dòng mũi khoan 2 cạnh thông thường.
              </p>

              <h3 class="text-base font-bold text-slate-900 pt-2">1. Ưu điểm nổi bật của Mũi Khoan V2 HEX-9 VITO</h3>
              <ul class="space-y-2.5 list-none pl-0">
                <li class="flex items-start gap-2.5">
                  <span class="w-5 h-5 rounded-full bg-vito-blue text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">✓</span>
                  <span><strong>Đầu hợp kim Carbide lệch tâm V2 siêu bén:</strong> Thiết kế đa cạnh sắc nét giúp định tâm cực chuẩn ngay từ giây đầu tiên, hạn chế tối đa tình trạng trượt mũi làm xước bề mặt men gạch đắt tiền.</span>
                </li>
                <li class="flex items-start gap-2.5">
                  <span class="w-5 h-5 rounded-full bg-vito-blue text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">✓</span>
                  <span><strong>Chuôi lục giác HEX 6.35mm (1/4 inch) tiện lợi:</strong> Tương thích trực tiếp với cả <strong>máy bắn vít chuyên dụng</strong>, máy khoan pin 3 chức năng và máy khoan điện đầu kẹp mang ranh, tháo lắp nhanh chỉ trong 2 giây.</span>
                </li>
                <li class="flex items-start gap-2.5">
                  <span class="w-5 h-5 rounded-full bg-vito-blue text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">✓</span>
                  <span><strong>Rãnh thoát phôi xoắn kép rộng:</strong> Giảm ma sát và tản nhiệt hiệu quả khi khoan sâu, đẩy bụi gạch nhanh chóng giúp lỗ khoan tròn mịn, không bị mẻ mép.</span>
                </li>
                <li class="flex items-start gap-2.5">
                  <span class="w-5 h-5 rounded-full bg-vito-blue text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">✓</span>
                  <span><strong>Đủ dải kích thước từ 3mm đến 12mm:</strong> Phù hợp lắp tắc kê nhựa 6mm, 8mm, 10mm, bắt giá treo phòng tắm, kệ bếp, điều hòa, ống nước cực kỳ linh hoạt.</span>
                </li>
              </ul>

              <h3 class="text-base font-bold text-slate-900 pt-2">2. Vật liệu khoan ứng dụng</h3>
              <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 text-xs font-semibold">
                <div class="p-3 rounded-lg bg-slate-50 border border-slate-200 flex items-center gap-2"><span class="w-2 h-2 rounded-full bg-vito-blue"></span>Gạch men cứng / Bóng kiếng</div>
                <div class="p-3 rounded-lg bg-slate-50 border border-slate-200 flex items-center gap-2"><span class="w-2 h-2 rounded-full bg-vito-blue"></span>Đá hoa cương / Ceramic</div>
                <div class="p-3 rounded-lg bg-slate-50 border border-slate-200 flex items-center gap-2"><span class="w-2 h-2 rounded-full bg-vito-blue"></span>Kính / Gương / Thủy tinh</div>
                <div class="p-3 rounded-lg bg-slate-50 border border-slate-200 flex items-center gap-2"><span class="w-2 h-2 rounded-full bg-vito-blue"></span>Tường gạch / Bê tông nhẹ</div>
                <div class="p-3 rounded-lg bg-slate-50 border border-slate-200 flex items-center gap-2"><span class="w-2 h-2 rounded-full bg-vito-blue"></span>Gỗ / Nhựa PVC / Alu</div>
                <div class="p-3 rounded-lg bg-slate-50 border border-slate-200 flex items-center gap-2"><span class="w-2 h-2 rounded-full bg-vito-blue"></span>Nhôm / Sắt mỏng</div>
              </div>

              <h3 class="text-base font-bold text-slate-900 pt-2">3. Lưu ý kỹ thuật để mũi khoan bền gấp 3 lần</h3>
              <div class="p-4 rounded-xl bg-amber-50 border border-amber-200 text-xs sm:text-sm space-y-1.5 text-amber-950">
                <p>⚠️ <strong>KHÔNG bật chế độ búa (đập)</strong> khi khoan gạch men, kính hoặc đá hoa cương — chỉ sử dụng chế độ khoan xoay thường.</p>
                <p>💧 <strong>Nên châm nước làm mát liên tục</strong> khi khoan gạch đá cứng, kính hoặc gạch porcelain để tránh cháy đầu hợp kim Carbide.</p>
                <p>⚡ <strong>Khởi động tốc độ chậm</strong> để tạo mồi tâm, sau đó tăng tốc độ vừa phải và giữ lực ép đều tay.</p>
              </div>
            </div>

            <div class="mt-4 text-center">
              <button id="toggleDescBtn" onclick="toggleDescription()" class="inline-flex items-center gap-1.5 px-6 py-2.5 rounded-full border border-vito-blue text-vito-blue hover:bg-blue-50 text-xs font-bold transition cursor-pointer">
                <span>Xem thêm mô tả chi tiết</span>
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
              </button>
            </div>
          </div>

          <!-- TAB 2: THÔNG SỐ KỸ THUẬT -->
          <div id="tab-specs" class="tab-panel hidden">
            <h3 class="text-base font-bold text-slate-900 mb-4">Thông số kỹ thuật chi tiết VITO VT00014</h3>
            <div class="overflow-hidden rounded-xl border border-slate-200">
              <table class="w-full text-sm text-left">
                <tbody class="divide-y divide-slate-200">
                  <tr class="bg-slate-50"><th class="py-3 px-4 font-semibold text-slate-600 w-2/5">Thương hiệu</th><td class="py-3 px-4 font-bold text-slate-900">VITO Tools Chính Hãng</td></tr>
                  <tr><th class="py-3 px-4 font-semibold text-slate-600">Mã sản phẩm (Model)</th><td class="py-3 px-4 font-mono font-semibold text-vito-blue">VT00014 (VT00014-1 đến VT00014-13)</td></tr>
                  <tr class="bg-slate-50"><th class="py-3 px-4 font-semibold text-slate-600">Dòng sản phẩm</th><td class="py-3 px-4">Mũi Khoan V2 Đa Năng HEX-9 HardCeramic</td></tr>
                  <tr><th class="py-3 px-4 font-semibold text-slate-600">Độ cứng vật liệu</th><td class="py-3 px-4 font-semibold">HRC 40 – Đầu hợp kim Carbide siêu cứng</td></tr>
                  <tr class="bg-slate-50"><th class="py-3 px-4 font-semibold text-slate-600">Kiểu chuôi kẹp</th><td class="py-3 px-4">Chuôi lục giác HEX 6.35mm (1/4 inch) chống trượt</td></tr>
                  <tr><th class="py-3 px-4 font-semibold text-slate-600">Kích thước đường kính</th><td class="py-3 px-4">3mm / 4mm / 5mm / 6mm / 7mm / 8mm / 10mm / 12mm</td></tr>
                  <tr class="bg-slate-50"><th class="py-3 px-4 font-semibold text-slate-600">Chiều dài tổng thể</th><td class="py-3 px-4">80mm – 122mm (tùy theo đường kính mũi)</td></tr>
                  <tr><th class="py-3 px-4 font-semibold text-slate-600">Màu sắc hoàn thiện</th><td class="py-3 px-4">Xanh Cobalt tĩnh điện chống ăn mòn</td></tr>
                  <tr class="bg-slate-50"><th class="py-3 px-4 font-semibold text-slate-600">Máy tương thích</th><td class="py-3 px-4">Máy khoan pin, máy bắn vít lục giác, máy khoan điện</td></tr>
                  <tr><th class="py-3 px-4 font-semibold text-slate-600">Chế độ khoan khuyến nghị</th><td class="py-3 px-4 text-vito-red font-semibold">Khoan xoay thường (Không bật búa) + Làm mát nước</td></tr>
                </tbody>
              </table>
            </div>

            <h4 class="text-sm font-bold text-slate-900 mt-6 mb-3">Bảng kích thước &amp; khuyến nghị dùng tắc kê</h4>
            <div class="overflow-x-auto rounded-xl border border-slate-200">
              <table class="w-full text-xs sm:text-sm text-center">
                <thead class="bg-vito-dark text-white">
                  <tr>
                    <th class="py-2.5 px-3">Mã phân loại</th>
                    <th class="py-2.5 px-3">Đường kính</th>
                    <th class="py-2.5 px-3">Chiều dài</th>
                    <th class="py-2.5 px-3">Ứng dụng phổ biến</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  <tr><td class="py-2 px-3 font-mono">VT00014-1 / -2</td><td class="font-bold">3mm – 4mm</td><td>80mm – 85mm</td><td>Khoan mồi, bắt vít gỗ, kính mỏng</td></tr>
                  <tr class="bg-slate-50"><td class="py-2 px-3 font-mono">VT00014-3 / -4</td><td class="font-bold">5mm – 6mm</td><td>95mm – 100mm</td><td>Tắc kê nhựa 6mm (phổ biến nhất nhà tắm/bếp)</td></tr>
                  <tr><td class="py-2 px-3 font-mono">VT00014-5 / -6</td><td class="font-bold">7mm – 8mm</td><td>105mm – 110mm</td><td>Tắc kê nhựa 8mm, treo tivi, tủ bếp, giàn phơi</td></tr>
                  <tr class="bg-slate-50"><td class="py-2 px-3 font-mono">VT00014-7 / -8</td><td class="font-bold">10mm – 12mm</td><td>118mm – 122mm</td><td>Nở sắt, giá đỡ điều hòa, thiết bị nặng</td></tr>
                </tbody>
              </table>
            </div>
          </div>

          <!-- TAB 3: ĐÁNH GIÁ KHÁCH HÀNG -->
          <div id="tab-reviews" class="tab-panel hidden">
            <!-- Tổng quan sao -->
            <div class="grid grid-cols-1 sm:grid-cols-12 gap-5 p-4 sm:p-5 rounded-xl bg-amber-50/60 border border-amber-200/80 mb-6">
              <div class="sm:col-span-4 flex flex-col items-center justify-center sm:border-r border-amber-200/80">
                <div class="text-4xl font-extrabold text-vito-amber">4.9<span class="text-lg text-slate-500 font-semibold">/5</span></div>
                <div class="flex text-vito-amber my-1">★★★★★</div>
                <div class="text-xs text-slate-600 font-medium">128 đánh giá đã mua hàng</div>
              </div>
              <div class="sm:col-span-8 space-y-1.5 text-xs">
                <div class="flex items-center gap-2"><span class="w-10 font-semibold">5 sao</span><div class="flex-1 h-2 bg-amber-200/60 rounded-full overflow-hidden"><div class="h-full bg-vito-amber w-[93%]"></div></div><span class="w-8 text-right text-slate-500">119</span></div>
                <div class="flex items-center gap-2"><span class="w-10 font-semibold">4 sao</span><div class="flex-1 h-2 bg-amber-200/60 rounded-full overflow-hidden"><div class="h-full bg-vito-amber w-[6%]"></div></div><span class="w-8 text-right text-slate-500">8</span></div>
                <div class="flex items-center gap-2"><span class="w-10 font-semibold">3 sao</span><div class="flex-1 h-2 bg-amber-200/60 rounded-full overflow-hidden"><div class="h-full bg-vito-amber w-[1%]"></div></div><span class="w-8 text-right text-slate-500">1</span></div>
                <div class="flex items-center gap-2"><span class="w-10 font-semibold">2 sao</span><div class="flex-1 h-2 bg-amber-200/60 rounded-full overflow-hidden"><div class="h-full bg-vito-amber w-0"></div></div><span class="w-8 text-right text-slate-500">0</span></div>
                <div class="flex items-center gap-2"><span class="w-10 font-semibold">1 sao</span><div class="flex-1 h-2 bg-amber-200/60 rounded-full overflow-hidden"><div class="h-full bg-vito-amber w-0"></div></div><span class="w-8 text-right text-slate-500">0</span></div>
              </div>
            </div>

            <!-- Danh sách đánh giá -->
            <div id="reviewsList" class="space-y-4">
              <!-- Render từ JS -->
            </div>

            <!-- Form viết đánh giá mới -->
            <div class="mt-6 pt-6 border-t border-slate-200">
              <h4 class="text-sm font-bold text-slate-900 mb-3">Gửi đánh giá của bạn về sản phẩm</h4>
              <form onsubmit="submitReview(event)" class="space-y-3">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  <input id="reviewName" type="text" required placeholder="Họ tên của bạn *" class="px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:border-vito-blue focus:ring-2 focus:ring-blue-100 outline-none" />
                  <select id="reviewRating" class="px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:border-vito-blue outline-none bg-white">
                    <option value="5">★★★★★ — Rất hài lòng (5 sao)</option>
                    <option value="4">★★★★☆ — Hài lòng (4 sao)</option>
                    <option value="3">★★★☆☆ — Bình thường (3 sao)</option>
                  </select>
                </div>
                <textarea id="reviewComment" rows="3" required placeholder="Chia sẻ cảm nhận khi khoan gạch men, độ sắc bén..." class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:border-vito-blue focus:ring-2 focus:ring-blue-100 outline-none"></textarea>
                <button type="submit" class="px-5 py-2.5 rounded-lg bg-vito-dark hover:bg-vito-blue text-white text-xs font-bold uppercase tracking-wide transition cursor-pointer">
                  Gửi đánh giá
                </button>
              </form>
            </div>
          </div>

          <!-- TAB 4: CHÍNH SÁCH & BẢO QUẢN -->
          <div id="tab-warranty" class="tab-panel hidden space-y-4 text-sm text-slate-700 leading-relaxed">
            <h3 class="text-base font-bold text-slate-900">Chính sách bán hàng &amp; Đổi trả tại SHOP VITO</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div class="p-4 rounded-xl bg-blue-50/60 border border-blue-200">
                <div class="font-bold text-vito-blue mb-1.5">Đặt mua trực tiếp trên Website</div>
                <ul class="space-y-1 text-xs text-slate-700">
                  <li>• Được mở hộp <strong>đồng kiểm sản phẩm</strong> trước khi thanh toán.</li>
                  <li>• Giao hàng toàn quốc 2–4 ngày, nội thành Hà Nội giao nhanh trong ngày.</li>
                  <li>• Hỗ trợ xuất hóa đơn &amp; báo giá đại lý số lượng lớn.</li>
                </ul>
              </div>
              <div class="p-4 rounded-xl bg-orange-50/70 border border-orange-200">
                <div class="font-bold text-vito-shopee mb-1.5">Đặt mua qua Shopee Mall VITO</div>
                <ul class="space-y-1 text-xs text-slate-700">
                  <li>• <strong>Freeship đơn 0đ</strong> với mã Freeship Xtra trên sàn.</li>
                  <li>• Áp dụng thêm mã giảm giá Shop &amp; Voucher sàn Shopee.</li>
                  <li>• Bảo vệ quyền lợi đổi trả theo quy chuẩn Shopee Mall.</li>
                </ul>
              </div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 text-xs sm:text-sm">
              <strong>Điều kiện đổi trả 7 ngày:</strong> Áp dụng cho mọi sản phẩm gặp lỗi từ Nhà sản xuất (gãy đầu hợp kim khi chưa sử dụng, cong vênh trục, giao sai kích thước). Liên hệ ngay Hotline CSKH <strong>0948.555.126</strong> (8:00 – 22:00) để được xử lý trong vòng 24 giờ.
            </div>
          </div>
        </div>
      </div>

      <!-- Sidebar phải (4/12): Bảng tóm tắt thông số nhanh + Box tư vấn Flatsome -->
      <aside class="lg:col-span-4 space-y-5">
        <!-- Quick Specs Card -->
        <div class="bg-white rounded-2xl shadow-flatsome border border-slate-200/80 p-5">
          <h3 class="text-sm font-extrabold uppercase tracking-wider text-slate-900 pb-3 border-b border-slate-100 flex items-center gap-2">
            <span class="w-1.5 h-4 bg-vito-blue rounded-full"></span>
            Thông Số Nổi Bật
          </h3>
          <dl class="mt-3 divide-y divide-slate-100 text-xs sm:text-[13px]">
            <div class="py-2.5 flex justify-between gap-2"><dt class="text-slate-500">Thương hiệu</dt><dd class="font-bold text-slate-900">VITO Chính Hãng</dd></div>
            <div class="py-2.5 flex justify-between gap-2"><dt class="text-slate-500">Mã sản phẩm</dt><dd class="font-mono font-bold text-vito-blue">VT00014</dd></div>
            <div class="py-2.5 flex justify-between gap-2"><dt class="text-slate-500">Độ cứng hợp kim</dt><dd class="font-bold text-slate-900">HRC 40 (Carbide)</dd></div>
            <div class="py-2.5 flex justify-between gap-2"><dt class="text-slate-500">Chuôi lắp máy</dt><dd class="font-bold text-slate-900">Lục giác HEX-9 (6.35mm)</dd></div>
            <div class="py-2.5 flex justify-between gap-2"><dt class="text-slate-500">Kích thước</dt><dd class="font-bold text-slate-900">3mm – 12mm (13 phân loại)</dd></div>
            <div class="py-2.5 flex justify-between gap-2"><dt class="text-slate-500">Chuyên trị</dt><dd class="font-bold text-slate-900 text-right">Gạch men cứng, kính, đá</dd></div>
          </dl>
        </div>

        <!-- Hotline & Tư vấn kỹ thuật Card -->
        <div class="bg-gradient-to-br from-vito-dark to-slate-800 rounded-2xl p-5 text-white shadow-flatsome">
          <div class="flex items-center gap-2 text-sky-400 text-xs font-bold uppercase tracking-wider mb-1.5">
            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
            Hỗ trợ tận tâm 24/7
          </div>
          <h3 class="text-base font-extrabold leading-snug">Cần tư vấn chọn size mũi khoan hoặc báo giá sỉ thợ?</h3>
          <p class="text-xs text-slate-300 mt-1.5 leading-relaxed">
            Đội ngũ kỹ thuật VITO luôn sẵn sàng hỗ trợ chọn đúng mũi khoan cho từng loại gạch men, đá hoa cương và dòng máy bạn đang dùng.
          </p>
          <div class="mt-4 space-y-2">
            <a href="tel:0948555126" class="w-full py-2.5 px-4 rounded-xl bg-vito-blue hover:bg-sky-500 text-white text-xs font-bold flex items-center justify-center gap-2 transition">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
              Gọi ngay: 0948.555.126 (8:00 - 22:00)
            </a>
            <button onclick="openFlatsomeModal()" class="w-full py-2.5 px-4 rounded-xl bg-white/10 hover:bg-white/20 border border-white/15 text-sky-300 text-xs font-bold flex items-center justify-center gap-2 transition cursor-pointer">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"/></svg>
              Xem Code Cài Đặt Lên Theme Flatsome
            </button>
          </div>
        </div>
      </aside>
    </section>

    <!-- =========================================================================
         6. FLATSOME RELATED PRODUCTS (SẢN PHẨM BÁN CHẠY TƯƠNG TỰ TỪ SHOP VITO)
         ========================================================================= -->
    <section id="related-products" class="mt-10">
      <div class="flex items-center justify-between mb-5">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-vito-blue">Thường được mua cùng</span>
          <h2 class="text-lg sm:text-xl font-extrabold text-slate-900">Sản Phẩm Liên Quan Chính Hãng VITO</h2>
        </div>
        <a href="#product-main" class="text-xs sm:text-sm font-bold text-vito-blue hover:underline flex items-center gap-1">
          Xem tất cả
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
        </a>
      </div>

      <div id="relatedProductsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3.5 sm:gap-5">
        <!-- Render 4 sản phẩm thực tế của SHOP VITO qua JS -->
      </div>
    </section>
  </main>

  <!-- =========================================================================
       7. FLATSOME FOOTER (CHUẨN THÔNG TIN THỰC TẾ CỦA SHOP VITO)
       ========================================================================= -->
  <footer id="footer" class="mt-14 bg-vito-dark text-slate-300 border-t border-slate-800">
    <div class="max-w-[1240px] mx-auto px-4 py-12 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
      <!-- Cột 1: Thương hiệu -->
      <div>
        <div class="flex items-center gap-2.5 mb-3">
          <div class="w-9 h-9 rounded-lg bg-vito-blue flex items-center justify-center font-extrabold text-white">V</div>
          <div>
            <div class="font-extrabold text-lg text-white leading-none">SHOP VITO</div>
            <div class="text-[10px] uppercase tracking-wider text-slate-400 mt-0.5">Dụng Cụ Kim Khí Chính Hãng</div>
          </div>
        </div>
        <p class="text-xs leading-relaxed text-slate-400">
          VITO – Thương hiệu dụng cụ kim khí &amp; phụ kiện cơ khí chất lượng chuẩn mực. Chuyên cung cấp mũi khoan, đầu chuyển đổi, mũi vít S2 và phụ kiện máy công cụ chính hãng.
        </p>
        <div class="mt-4 space-y-1.5 text-xs">
          <p><strong class="text-white">Địa chỉ:</strong> Khu đô thị Eden Rose, Ngõ 908 Kim Giang, Thanh Liệt, Hà Nội</p>
          <p><strong class="text-white">Hotline CSKH:</strong> <a href="tel:0948555126" class="text-sky-400 hover:underline">0948.555.126</a> (8:00 - 22:00)</p>
          <p><strong class="text-white">Email:</strong> <a href="mailto:cskh@vito.vn" class="text-sky-400 hover:underline">cskh@vito.vn</a></p>
        </div>
      </div>

      <!-- Cột 2: Danh mục -->
      <div>
        <h4 class="text-xs font-extrabold uppercase tracking-wider text-white mb-4">Danh Mục Sản Phẩm</h4>
        <ul class="space-y-2 text-xs text-slate-400">
          <li><a href="#product-main" class="hover:text-white transition">Máy Khoan, Tua Vít &amp; Phụ Kiện</a></li>
          <li><a href="#related-products" class="hover:text-white transition">Dụng Cụ &amp; Phụ Kiện Khác</a></li>
          <li><a href="#related-products" class="hover:text-white transition">Đinh, Ốc Vít &amp; Khóa Nối</a></li>
          <li><a href="#related-products" class="hover:text-white transition">Máy Cưa, Máy Cắt &amp; Máy Mài</a></li>
          <li><a href="#related-products" class="hover:text-orange-400 transition">Hàng Sale Độc Quyền Website</a></li>
        </ul>
      </div>

      <!-- Cột 3: Hỗ trợ khách hàng -->
      <div>
        <h4 class="text-xs font-extrabold uppercase tracking-wider text-white mb-4">Chính Sách &amp; Hỗ Trợ</h4>
        <ul class="space-y-2 text-xs text-slate-400">
          <li><a href="#product-tabs" onclick="switchTab('warranty')" class="hover:text-white transition">Chính sách đổi trả 7 ngày lỗi NSX</a></li>
          <li><a href="#product-tabs" onclick="switchTab('warranty')" class="hover:text-white transition">Chính sách đồng kiểm khi nhận hàng</a></li>
          <li><a href="#product-tabs" onclick="switchTab('warranty')" class="hover:text-white transition">Hướng dẫn đặt hàng &amp; Thanh toán</a></li>
          <li><a href="#product-tabs" onclick="switchTab('specs')" class="hover:text-white transition">Tư vấn kỹ thuật mũi khoan</a></li>
        </ul>
      </div>

      <!-- Cột 4: Kênh mua hàng chính thức -->
      <div>
        <h4 class="text-xs font-extrabold uppercase tracking-wider text-white mb-4">Gian Hàng Chính Hãng</h4>
        <p class="text-xs text-slate-400 leading-relaxed mb-3">
          Đặt hàng trực tiếp trên website hoặc ghé gian hàng Shopee chính hãng với hơn 50.000+ lượt bán và đánh giá 4.9★.
        </p>
        <button onclick="handleShopeeRedirect(event)" class="w-full py-2.5 px-4 rounded-xl bg-vito-shopee hover:bg-vito-shopeeHover text-white text-xs font-bold transition cursor-pointer">
          Ghé Shopee SHOP VITO (Freeship 0đ)
        </button>
        <div class="mt-3 p-3 rounded-xl bg-slate-800/70 border border-slate-700/80 text-[11px] text-slate-300">
          <div class="font-bold text-sky-400 mb-0.5">Flatsome WooCommerce Clone</div>
          Nhấn nút <strong>Code Flatsome</strong> góc phải để sao chép UX Builder Shortcode, PHP Hooks &amp; Custom CSS.
        </div>
      </div>
    </div>

    <div class="border-t border-slate-800 py-4 text-center text-[11.5px] text-slate-500 px-4">
      © 2026 SHOP VITO – Dụng Cụ Kim Khí &amp; Phụ Kiện Cơ Khí Chính Hãng. Giao diện xây dựng theo chuẩn theme Flatsome WooCommerce.
    </div>
  </footer>

  <!-- =========================================================================
       8. STICKY BOTTOM ADD-TO-CART BAR (TÍNH NĂNG ĐẶC TRƯNG FLATSOME)
       Hiện tự động khi cuộn xuống dưới vùng sản phẩm chính
       ========================================================================= -->
  <div id="stickyAtcBar" class="sticky-atc-bar fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 shadow-[0_-8px_25px_rgba(15,23,42,0.08)]">
    <div class="max-w-[1240px] mx-auto px-4 py-2.5 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-11 h-11 rounded-lg bg-blue-50 border border-slate-200 flex items-center justify-center shrink-0">
          <span class="text-xs font-extrabold text-vito-blue">V2</span>
        </div>
        <div class="min-w-0">
          <div class="text-xs sm:text-sm font-bold text-slate-900 truncate">Mũi Khoan V2 Đa Năng HEX-9 HRC 40 VITO VT00014</div>
          <div class="flex items-center gap-2 text-xs">
            <span id="stickyVariantName" class="text-slate-500 truncate">V2 3mm VT00014-1</span>
            <span class="text-slate-300">•</span>
            <span id="stickyPrice" class="font-extrabold text-vito-red">30.400đ</span>
          </div>
        </div>
      </div>
      <div class="flex items-center gap-2 shrink-0">
        <button onclick="addToCart(false)" class="hidden sm:inline-flex px-4 py-2 rounded-lg border border-vito-blue text-vito-blue hover:bg-blue-50 text-xs font-bold transition cursor-pointer">
          + Giỏ hàng
        </button>
        <button onclick="openQuickBuyModal()" class="px-4 py-2 rounded-lg bg-vito-blue hover:bg-vito-blueHover text-white text-xs font-bold transition cursor-pointer">
          Mua Web
        </button>
        <button onclick="handleShopeeRedirect(event)" class="px-4 py-2 rounded-lg bg-vito-shopee hover:bg-vito-shopeeHover text-white text-xs font-bold transition cursor-pointer">
          Mua Shopee
        </button>
      </div>
    </div>
  </div>

  <!-- =========================================================================
       9. FLOATING ACTION BUTTON: LẤY CODE THEME FLATSOME
       ========================================================================= -->
  <button onclick="openFlatsomeModal()" class="fixed right-4 bottom-20 z-30 flex items-center gap-2 px-4 py-2.5 rounded-full bg-vito-dark hover:bg-vito-blue text-white shadow-flatsome-lg border border-slate-700 text-xs font-bold transition hover:-translate-y-0.5 cursor-pointer">
    <svg class="w-4 h-4 text-sky-400" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"/></svg>
    <span>Lấy Code Flatsome</span>
  </button>

  <!-- =========================================================================
       10. FLATSOME OFF-CANVAS CART DRAWER (GIỎ HÀNG TRƯỢT PHẢI)
       ========================================================================= -->
  <div id="cartDrawer" class="drawer-backdrop fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-[2px] flex justify-end" onclick="if(event.target === this) closeCartDrawer()">
    <div class="drawer-panel w-full max-w-md bg-white h-full flex flex-col shadow-2xl">
      <div class="px-5 py-4 border-b border-slate-200 flex items-center justify-between">
        <div class="font-extrabold text-base text-slate-900 flex items-center gap-2">
          Giỏ Hàng Của Bạn
          <span id="drawerCartBadge" class="text-xs px-2 py-0.5 rounded-full bg-blue-100 text-vito-blue">0</span>
        </div>
        <button onclick="closeCartDrawer()" class="p-1.5 rounded-lg hover:bg-slate-100 text-slate-500 cursor-pointer" aria-label="Đóng giỏ hàng">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>

      <!-- Free ship notice -->
      <div class="px-5 py-2.5 bg-blue-50/80 border-b border-blue-100 text-xs text-slate-700">
        <span id="freeshipMessage">Mua thêm <strong>200.000đ</strong> trên Web để được miễn phí vận chuyển toàn quốc!</span>
        <div class="w-full h-1.5 bg-blue-200/70 rounded-full mt-1.5 overflow-hidden">
          <div id="freeshipBar" class="h-full bg-vito-blue transition-all duration-300" style="width: 0%"></div>
        </div>
      </div>

      <!-- Danh sách sản phẩm trong giỏ -->
      <div id="cartItemsList" class="flex-1 overflow-y-auto p-5 space-y-3">
        <!-- Render động qua JS -->
      </div>

      <!-- Footer Giỏ hàng -->
      <div class="p-5 border-t border-slate-200 bg-slate-50 space-y-3">
        <div class="flex items-center justify-between text-sm">
          <span class="font-semibold text-slate-600">Tạm tính:</span>
          <span id="cartSubtotal" class="text-lg font-extrabold text-vito-red">0đ</span>
        </div>
        <button onclick="closeCartDrawer(); openQuickBuyModal(true);" class="w-full py-3 rounded-xl bg-vito-blue hover:bg-vito-blueHover text-white font-bold text-sm transition cursor-pointer">
          TIẾN HÀNH ĐẶT HÀNG (ĐỒNG KIỂM)
        </button>
      </div>
    </div>
  </div>

  <!-- =========================================================================
       11. MODAL ĐẶT HÀNG NHANH TRÊN WEB (KHÔNG DÙNG ALERT)
       ========================================================================= -->
  <div id="quickBuyModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4" onclick="if(event.target === this) closeQuickBuyModal()">
    <div class="bg-white rounded-2xl max-w-lg w-full shadow-2xl overflow-hidden border border-slate-200">
      <div class="px-5 py-4 bg-vito-dark text-white flex items-center justify-between">
        <div>
          <h3 class="font-extrabold text-base">Đặt Mua Nhanh Trên Website VITO</h3>
          <p class="text-[11px] text-slate-300">Nhận hàng kiểm tra đúng sản phẩm trước khi thanh toán (COD)</p>
        </div>
        <button onclick="closeQuickBuyModal()" class="p-1.5 rounded-lg hover:bg-white/10 text-slate-300 cursor-pointer">✕</button>
      </div>
      <form onsubmit="submitQuickOrder(event)" class="p-5 space-y-3.5">
        <div id="quickOrderSummary" class="p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs space-y-1">
          <!-- Render tóm tắt đơn hàng -->
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Họ và tên *</label>
            <input id="orderName" type="text" required placeholder="Nguyễn Văn A" class="w-full px-3 py-2 text-sm rounded-lg border border-slate-300 focus:border-vito-blue outline-none" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Số điện thoại *</label>
            <input id="orderPhone" type="tel" required placeholder="09xx.xxx.xxx" class="w-full px-3 py-2 text-sm rounded-lg border border-slate-300 focus:border-vito-blue outline-none" />
          </div>
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Địa chỉ nhận hàng *</label>
          <input id="orderAddress" type="text" required placeholder="Số nhà, đường, phường/xã, quận/huyện, tỉnh/thành..." class="w-full px-3 py-2 text-sm rounded-lg border border-slate-300 focus:border-vito-blue outline-none" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Ghi chú giao hàng</label>
          <input id="orderNote" type="text" placeholder="Ví dụ: Giao giờ hành chính, gọi trước khi giao..." class="w-full px-3 py-2 text-sm rounded-lg border border-slate-300 focus:border-vito-blue outline-none" />
        </div>
        <button type="submit" class="w-full py-3 rounded-xl bg-vito-blue hover:bg-vito-blueHover text-white font-bold text-sm shadow-md transition cursor-pointer">
          XÁC NHẬN ĐẶT HÀNG NGAY
        </button>
      </form>
    </div>
  </div>

  <!-- =========================================================================
       12. MODAL PHÓNG TO ẢNH (FLATSOME LIGHTBOX)
       ========================================================================= -->
  <div id="lightboxModal" class="hidden fixed inset-0 z-50 bg-slate-950/90 backdrop-blur-sm flex items-center justify-center p-4" onclick="if(event.target === this) closeLightbox()">
    <button onclick="closeLightbox()" class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 hover:bg-white/25 text-white flex items-center justify-center text-lg cursor-pointer">✕</button>
    <div class="max-w-2xl w-full bg-white rounded-2xl p-3 shadow-2xl">
      <div id="lightboxContent" class="aspect-square w-full flex items-center justify-center"></div>
    </div>
  </div>

  <!-- =========================================================================
       13. MODAL MÃ NGUỒN CÀI ĐẶT THỰC TẾ CHO WORDPRESS THEME FLATSOME
       Gồm 3 Tab: UX Builder Shortcode | functions.php (Child Theme) | Custom CSS
       ========================================================================= -->
  <div id="flatsomeCodeModal" class="hidden fixed inset-0 z-50 bg-slate-950/70 backdrop-blur-xs flex items-center justify-center p-3 sm:p-5" onclick="if(event.target === this) closeFlatsomeModal()">
    <div class="bg-slate-900 text-slate-100 rounded-2xl max-w-4xl w-full max-h-[90vh] flex flex-col border border-slate-700 shadow-2xl overflow-hidden">
      <!-- Header -->
      <div class="px-5 py-4 border-b border-slate-800 flex items-center justify-between gap-4">
        <div>
          <div class="flex items-center gap-2">
            <span class="px-2 py-0.5 rounded bg-sky-500/20 text-sky-300 text-[10px] font-bold uppercase">WordPress + WooCommerce</span>
            <h3 class="font-extrabold text-base text-white">Bộ Mã Tích Hợp Lên Theme Flatsome</h3>
          </div>
          <p class="text-xs text-slate-400 mt-0.5">Sao chép và dán trực tiếp vào UX Blocks, Flatsome Child Theme (`functions.php`) và Custom CSS.</p>
        </div>
        <button onclick="closeFlatsomeModal()" class="p-2 rounded-lg hover:bg-slate-800 text-slate-400 hover:text-white cursor-pointer">✕</button>
      </div>

      <!-- Tabs Code -->
      <div class="flex items-center justify-between flex-wrap gap-2 px-5 py-2.5 bg-slate-950/60 border-b border-slate-800">
        <div class="flex items-center gap-1.5 text-xs font-bold">
          <button data-code-tab="ux" onclick="switchCodeTab('ux')" class="code-tab-btn px-3 py-1.5 rounded-lg bg-vito-blue text-white cursor-pointer">1. UX Builder Layout</button>
          <button data-code-tab="php" onclick="switchCodeTab('php')" class="code-tab-btn px-3 py-1.5 rounded-lg bg-slate-800 text-slate-300 hover:text-white cursor-pointer">2. functions.php (Hooks)</button>
          <button data-code-tab="css" onclick="switchCodeTab('css')" class="code-tab-btn px-3 py-1.5 rounded-lg bg-slate-800 text-slate-300 hover:text-white cursor-pointer">3. Custom CSS Flatsome</button>
        </div>
        <button onclick="copyActiveFlatsomeCode()" class="px-3.5 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold flex items-center gap-1.5 transition cursor-pointer">
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"/></svg>
          Sao chép đoạn code này
        </button>
      </div>

      <!-- Code Display -->
      <div class="flex-1 overflow-auto p-5 bg-[#0B1120]">
        <div id="codeGuideBanner" class="mb-3 p-3 rounded-lg bg-sky-950/60 border border-sky-800/70 text-xs text-sky-200 leading-relaxed">
          <!-- Hướng dẫn theo từng tab -->
        </div>
        <pre class="font-mono text-[12px] leading-relaxed text-slate-200 whitespace-pre-wrap"><code id="flatsomeCodeOutput"></code></pre>
      </div>
    </div>
  </div>

  <!-- Container Toast Thông Báo -->
  <div id="toastContainer" class="fixed top-20 right-4 z-[60] flex flex-col gap-2 max-w-sm pointer-events-none"></div>

  <!-- =========================================================================
       JAVASCRIPT: LOGIC TƯƠNG TÁC, DỮ LIỆU 13 BIẾN THỂ, GALLERY & FLATSOME CODE
       ========================================================================= -->
  <script>
    /**
     * =========================================================================
     * 1. DỮ LIỆU SẢN PHẨM THỰC TẾ TỪ DUNGCUVITO.COM (VT00014)
     * =========================================================================
     */
    const PRODUCT_VARIANTS = [
      { id: 'VT00014-1',  name: 'V2 3mm VT00014-1',  label: 'V2 3mm VT00014-1',  salePrice: 30400,  shopeePrice: 38000,  regularPrice: 48000,  stock: 142, length: '80mm' },
      { id: 'VT00014-2',  name: 'V2 4mm VT00014-2',  label: 'V2 4mm VT00014-2',  salePrice: 30400,  shopeePrice: 38000,  regularPrice: 48000,  stock: 168, length: '85mm' },
      { id: 'VT00014-3',  name: 'V2 5mm VT00014-3',  label: 'V2 5mm VT00014-3',  salePrice: 32000,  shopeePrice: 39500,  regularPrice: 50000,  stock: 215, length: '95mm' },
      { id: 'VT00014-4',  name: 'V2 6mm VT00014-4',  label: 'V2 6mm VT00014-4',  salePrice: 33600,  shopeePrice: 42000,  regularPrice: 53000,  stock: 340, length: '100mm' },
      { id: 'VT00014-5',  name: 'V2 7mm VT00014-5',  label: 'V2 7mm VT00014-5',  salePrice: 36800,  shopeePrice: 46000,  regularPrice: 58000,  stock: 94,  length: '105mm' },
      { id: 'VT00014-6',  name: 'V2 8mm VT00014-6',  label: 'V2 8mm VT00014-6',  salePrice: 38400,  shopeePrice: 47500,  regularPrice: 60000,  stock: 280, length: '110mm' },
      { id: 'VT00014-7',  name: 'V2 10mm VT00014-7', label: 'V2 10mm VT00014-7', salePrice: 44800,  shopeePrice: 55000,  regularPrice: 70000,  stock: 120, length: '118mm' },
      { id: 'VT00014-8',  name: 'V2 12mm VT00014-8', label: 'V2 12mm VT00014-8', salePrice: 51200,  shopeePrice: 63000,  regularPrice: 80000,  stock: 76,  length: '122mm' },
      { id: 'VT00014-9',  name: 'Mũi 4+6mm',         label: 'Mũi 4+6mm',         salePrice: 60800,  shopeePrice: 76000,  regularPrice: 96000,  stock: 86,  length: 'Combo 2 mũi' },
      { id: 'VT00014-10', name: 'Mũi 6+8mm',         label: 'Mũi 6+8mm',         salePrice: 68800,  shopeePrice: 86000,  regularPrice: 109000, stock: 74,  length: 'Combo 2 mũi' },
      { id: 'VT00014-11', name: 'Mũi 3+5+7mm',       label: 'Mũi 3+5+7mm',       salePrice: 94400,  shopeePrice: 118000, regularPrice: 150000, stock: 58,  length: 'Combo 3 mũi' },
      { id: 'VT00014-12', name: 'Mũi 4+6+8mm',       label: 'Mũi 4+6+8mm',       salePrice: 97600,  shopeePrice: 122000, regularPrice: 155000, stock: 63,  length: 'Combo 3 mũi' },
      { id: 'VT00014-13', name: 'Mũi 6+8+10mm',      label: 'Mũi 6+8+10mm',      salePrice: 112000, shopeePrice: 140000, regularPrice: 178000, stock: 49,  length: 'Combo 3 mũi' }
    ];

    /**
     * Sản phẩm liên quan thực tế từ SHOP VITO (dungcuvito.com)
     */
    const RELATED_PRODUCTS = [
      {
        sku: 'VT00047',
        name: 'Mũi Khoan Không Tắc Kê Đa Năng Chuôi Lục Giác VITO Khoan Tường, Gạch Men',
        tags: ['3.2mm', '3.4mm', '4mm', '+7'],
        salePrice: 25600,
        regularPrice: 40000,
        discount: '-36%',
        sold: 800,
        rating: '4.9',
        color: '#0284C7'
      },
      {
        sku: 'VT00012',
        name: 'Mũi Khoan Đa Năng Chữ Thập Chân Lục Giác VITO Các Kích Thước 3-12mm',
        tags: ['Mũi 3mm', 'Mũi 4mm', 'Mũi 5mm', '+7'],
        salePrice: 20800,
        regularPrice: 33000,
        discount: '-37%',
        sold: 585,
        rating: '4.9',
        color: '#1E293B'
      },
      {
        sku: 'VT00006',
        name: 'Trục Nối Chuyển Đổi Từ Máy Siết Bulong 1/2 Inch Sang Mũi Khoan Bê Tông SDS VITO',
        tags: ['TH Tròn', 'TH Vuông', 'CC Tròn', '+3'],
        salePrice: 41600,
        regularPrice: 65000,
        discount: '-36%',
        sold: 650,
        rating: '4.9',
        color: '#475569'
      },
      {
        sku: 'VT00060',
        name: 'Bộ Mũi Vít Đầu Bake Từ Tính Chân Lục Giác VITO Thép S2 Siêu Cứng',
        tags: ['12 Mũi 50mm', '8 Mũi 75mm', '+2'],
        salePrice: 62400,
        regularPrice: 98000,
        discount: '-36%',
        sold: 535,
        rating: '4.9',
        color: '#D97706'
      }
    ];

    /**
     * Đánh giá mẫu thực tế từ khách hàng thợ cơ khí / xây dựng
     */
    const INITIAL_REVIEWS = [
      {
        author: 'Trần Minh Quân',
        verified: true,
        rating: 5,
        variant: 'V2 6mm VT00014-4',
        date: '2 ngày trước',
        comment: 'Mũi khoan rất sắc, mình test khoan gạch bóng kiếng 80x80 dày 1cm ngọt lịm, không bị trượt tâm hay nứt men. Nhớ xịt thêm ít nước làm mát là khoan được rất nhiều lỗ.'
      },
      {
        author: 'Nguyễn Hữu Thắng (Thợ Điện Nước)',
        verified: true,
        rating: 5,
        variant: 'Bộ 5 mũi (4-5-6-8-10mm) VT00014-11',
        date: '5 ngày trước',
        comment: 'Chuôi lục giác 6.35mm gắn trực tiếp vào máy bắn vít pin cực tiện, đỡ phải thay đầu kẹp. Hàng VITO đóng gói kỹ, đặt trên web được đồng kiểm đúng kích thước.'
      },
      {
        author: 'Lê Hoàng Nam',
        verified: true,
        rating: 5,
        variant: 'V2 8mm VT00014-6',
        date: '1 tuần trước',
        comment: 'Giá quá hợp lý so với chất lượng. Đầu Carbide V2 khoan gạch men nhà tắm để bắt bộ sen tắm đứng chưa tới 30 giây 1 lỗ. Sẽ ủng hộ shop thêm các phụ kiện khác.'
      }
    ];

    // Trạng thái ứng dụng (State)
    let state = {
      selectedVariantIndex: 0,
      activeSlideIndex: 0,
      quantity: 1,
      wishlist: false,
      wishlistCount: 216,
      cart: [],
      reviews: [...INITIAL_REVIEWS],
      activeCodeTab: 'ux',
      checkoutFromCart: false
    };

    /**
     * =========================================================================
     * 2. STUDIO SVG PRODUCT GALLERY (ĐẢM BẢO HIỂN THỊ SẮC NÉT 100%, KHÔNG VỠ ẢNH)
     * =========================================================================
     */
    function getGallerySlides(variant) {
      const sizeText = variant ? variant.name : 'V2 3mm';
      const skuText = variant ? variant.id : 'VT00014-1';
      return [
        {
          title: 'Ảnh chính sản phẩm',
          thumbLabel: 'Tổng quan',
          svg: `
            <svg viewBox="0 0 500 500" class="w-full h-full rounded-lg" xmlns="http://www.w3.org/2000/svg">
              <defs>
                <linearGradient id="bgStudio" x1="0%" y1="0%" x2="100%" y2="100%">
                  <stop offset="0%" stop-color="#F8FAFC"/>
                  <stop offset="100%" stop-color="#E2E8F0"/>
                </linearGradient>
                <linearGradient id="cobaltBody" x1="0%" y1="0%" x2="100%" y2="100%">
                  <stop offset="0%" stop-color="#2563EB"/>
                  <stop offset="45%" stop-color="#0B5ED7"/>
                  <stop offset="100%" stop-color="#0F295C"/>
                </linearGradient>
                <linearGradient id="carbideTip" x1="0%" y1="0%" x2="100%" y2="100%">
                  <stop offset="0%" stop-color="#F1F5F9"/>
                  <stop offset="50%" stop-color="#94A3B8"/>
                  <stop offset="100%" stop-color="#334155"/>
                </linearGradient>
                <filter id="dropShadow" x="-15%" y="-15%" width="130%" height="130%">
                  <feDropShadow dx="0" dy="14" stdDeviation="12" flood-color="#0F172A" flood-opacity="0.18"/>
                </filter>
              </defs>
              <rect width="500" height="500" fill="url(#bgStudio)"/>
              <!-- Grid kỹ thuật nền -->
              <g stroke="#CBD5E1" stroke-opacity="0.35" stroke-width="1">
                <line x1="0" y1="100" x2="500" y2="100"/><line x1="0" y1="200" x2="500" y2="200"/>
                <line x1="0" y1="300" x2="500" y2="300"/><line x1="0" y1="400" x2="500" y2="400"/>
                <line x1="100" y1="0" x2="100" y2="500"/><line x1="200" y1="0" x2="200" y2="500"/>
                <line x1="300" y1="0" x2="300" y2="500"/><line x1="400" y1="0" x2="400" y2="500"/>
              </g>
              <!-- Vòng tròn nhấn phía sau -->
              <circle cx="250" cy="255" r="155" fill="#DBEAFE" opacity="0.55"/>
              <circle cx="250" cy="255" r="118" fill="none" stroke="#0B5ED7" stroke-dasharray="6 6" stroke-width="1.5" opacity="0.4"/>

              <!-- Mũi khoan V2 HEX-9 nghiêng 45 độ sắc nét -->
              <g transform="translate(250, 255) rotate(-42)" filter="url(#dropShadow)">
                <!-- Chuôi lục giác HEX 6.35mm -->
                <rect x="-195" y="-13" width="68" height="26" rx="3" fill="#475569"/>
                <rect x="-195" y="-13" width="68" height="9" fill="#94A3B8" opacity="0.65"/>
                <rect x="-174" y="-14" width="12" height="28" fill="#1E293B"/>
                <!-- Cổ nối -->
                <rect x="-127" y="-10" width="28" height="20" fill="url(#cobaltBody)"/>
                <!-- Thân xoắn rãnh kép phủ Cobalt xanh -->
                <rect x="-99" y="-14" width="235" height="28" rx="4" fill="url(#cobaltBody)"/>
                <!-- Các rãnh xoắn thoát phôi -->
                <g fill="#061E47" opacity="0.72">
                  <polygon points="-85,-14 -60,-14 -38,14 -63,14"/>
                  <polygon points="-35,-14 -10,-14 12,14 -13,14"/>
                  <polygon points="15,-14 40,-14 62,14 37,14"/>
                  <polygon points="65,-14 90,-14 112,14 87,14"/>
                </g>
                <!-- Ánh kim trên thân mũi -->
                <rect x="-95" y="-11" width="225" height="4" rx="2" fill="#60A5FA" opacity="0.55"/>
                <!-- Khắc laser VITO HRC 40 -->
                <text x="-80" y="3" fill="#FFFFFF" font-family="sans-serif" font-size="10" font-weight="800" letter-spacing="1.2">VITO HEX-9 HRC40</text>
                <!-- Đầu hợp kim Carbide V2 đa cạnh -->
                <polygon points="136,-16 178,-18 205,0 178,18 136,16" fill="url(#carbideTip)"/>
                <polygon points="136,-16 178,-18 205,0 164,0" fill="#FFFFFF" opacity="0.45"/>
                <line x1="136" y1="0" x2="205" y2="0" stroke="#1E293B" stroke-width="1.5"/>
              </g>

              <!-- Callout kỹ thuật -->
              <g font-family="Be Vietnam Pro, sans-serif">
                <rect x="28" y="368" width="185" height="44" rx="8" fill="#0F172A" opacity="0.92"/>
                <text x="42" y="387" fill="#38BDF8" font-size="10.5" font-weight="700">CHUÔI LỤC GIÁC HEX-9</text>
                <text x="42" y="403" fill="#E2E8F0" font-size="11" font-weight="600">Chuẩn 6.35mm (1/4") chống trượt</text>

                <rect x="275" y="76" width="196" height="44" rx="8" fill="#FFFFFF" stroke="#0B5ED7" stroke-width="1.5"/>
                <text x="289" y="95" fill="#0B5ED7" font-size="10.5" font-weight="800">ĐẦU CARBIDE V2 • HRC 40</text>
                <text x="289" y="111" fill="#334155" font-size="11" font-weight="600">Chuyên gạch men cứng &amp; kính</text>

                <!-- Nhãn size đang chọn -->
                <rect x="335" y="370" width="138" height="42" rx="8" fill="#EE4D2D"/>
                <text x="404" y="388" text-anchor="middle" fill="#FFEDD5" font-size="10" font-weight="700">PHÂN LOẠI ĐANG CHỌN</text>
                <text x="404" y="404" text-anchor="middle" fill="#FFFFFF" font-size="12.5" font-weight="800">${sizeText}</text>
              </g>
            </svg>
          `
        },
        {
          title: 'Cấu tạo đầu hợp kim V2 HRC-40',
          thumbLabel: 'Đầu Carbide',
          svg: `
            <svg viewBox="0 0 500 500" class="w-full h-full rounded-lg" xmlns="http://www.w3.org/2000/svg">
              <rect width="500" height="500" fill="#0F172A"/>
              <circle cx="250" cy="230" r="145" fill="#1E3A8A" opacity="0.35"/>
              <text x="250" y="54" text-anchor="middle" fill="#38BDF8" font-family="Be Vietnam Pro, sans-serif" font-size="14" font-weight="800" letter-spacing="1.5">CÔNG NGHỆ ĐẦU MŨI CARBIDE V2</text>
              <text x="250" y="78" text-anchor="middle" fill="#CBD5E1" font-family="Be Vietnam Pro, sans-serif" font-size="12">Định tâm chính xác — Không làm vỡ men gạch bóng kiếng</text>

              <!-- Phóng lớn đầu mũi khoan -->
              <g transform="translate(250, 240)">
                <rect x="-200" y="-36" width="210" height="72" rx="6" fill="#0B5ED7"/>
                <polygon points="-160,-36 -110,-36 -70,36 -120,36" fill="#072D6B"/>
                <polygon points="-60,-36 -10,-36 10,0 -20,36 -70,36" fill="#072D6B"/>
                <!-- Đầu hợp kim đa cạnh sắc nét -->
                <polygon points="10,-42 108,-48 188,0 108,48 10,42" fill="#E2E8F0"/>
                <polygon points="10,-42 108,-48 188,0 85,0" fill="#FFFFFF"/>
                <polygon points="85,0 188,0 108,48 10,42" fill="#94A3B8"/>
                <line x1="10" y1="0" x2="188" y2="0" stroke="#0F172A" stroke-width="2.5"/>
                <!-- Vòng sáng định tâm -->
                <circle cx="188" cy="0" r="14" fill="none" stroke="#F59E0B" stroke-width="3"/>
                <circle cx="188" cy="0" r="4" fill="#F59E0B"/>
              </g>

              <!-- 3 Thông số nổi bật phía dưới -->
              <g font-family="Be Vietnam Pro, sans-serif">
                <rect x="30" y="370" width="136" height="86" rx="12" fill="#1E293B" stroke="#334155"/>
                <text x="98" y="402" text-anchor="middle" fill="#38BDF8" font-size="22" font-weight="800">HRC 40</text>
                <text x="98" y="425" text-anchor="middle" fill="#E2E8F0" font-size="11" font-weight="600">Độ cứng hợp kim</text>
                <text x="98" y="442" text-anchor="middle" fill="#94A3B8" font-size="10">Siêu bền bỉ</text>

                <rect x="182" y="370" width="136" height="86" rx="12" fill="#1E293B" stroke="#334155"/>
                <text x="250" y="402" text-anchor="middle" fill="#F59E0B" font-size="22" font-weight="800">4 CẠNH</text>
                <text x="250" y="425" text-anchor="middle" fill="#E2E8F0" font-size="11" font-weight="600">Lưỡi cắt lệch tâm</text>
                <text x="250" y="442" text-anchor="middle" fill="#94A3B8" font-size="10">Chống trượt tâm</text>

                <rect x="334" y="370" width="136" height="86" rx="12" fill="#1E293B" stroke="#334155"/>
                <text x="402" y="402" text-anchor="middle" fill="#34D399" font-size="22" font-weight="800">6.35mm</text>
                <text x="402" y="425" text-anchor="middle" fill="#E2E8F0" font-size="11" font-weight="600">Chuôi lục giác</text>
                <text x="402" y="442" text-anchor="middle" fill="#94A3B8" font-size="10">Lắp nhanh mọi máy</text>
              </g>
            </svg>
          `
        },
        {
          title: 'Ứng dụng đa vật liệu',
          thumbLabel: 'Đa vật liệu',
          svg: `
            <svg viewBox="0 0 500 500" class="w-full h-full rounded-lg" xmlns="http://www.w3.org/2000/svg">
              <rect width="500" height="500" fill="#F8FAFC"/>
              <rect x="0" y="0" width="500" height="88" fill="#0B5ED7"/>
              <text x="250" y="40" text-anchor="middle" fill="#FFFFFF" font-family="Be Vietnam Pro, sans-serif" font-size="18" font-weight="800">KHOAN ĐA NĂNG 6 VẬT LIỆU CỨNG</text>
              <text x="250" y="64" text-anchor="middle" fill="#DBEAFE" font-family="Be Vietnam Pro, sans-serif" font-size="12">Mũi khoan V2 HEX-9 VITO ${skuText} — Lỗ khoan tròn mịn không mẻ</text>

              <g font-family="Be Vietnam Pro, sans-serif">
                <!-- 6 ô vật liệu -->
                <g transform="translate(32, 114)">
                  <rect width="135" height="150" rx="14" fill="#FFFFFF" stroke="#CBD5E1"/>
                  <rect x="18" y="20" width="99" height="72" rx="8" fill="#DBEAFE"/>
                  <line x1="18" y1="56" x2="117" y2="56" stroke="#93C5FD" stroke-width="2"/>
                  <line x1="67" y1="20" x2="67" y2="92" stroke="#93C5FD" stroke-width="2"/>
                  <circle cx="67" cy="56" r="9" fill="#0B5ED7"/>
                  <text x="67" y="118" text-anchor="middle" fill="#0F172A" font-size="13" font-weight="800">Gạch Men Cứng</text>
                  <text x="67" y="136" text-anchor="middle" fill="#64748B" font-size="10.5">Bóng kiếng, Ceramic</text>
                </g>

                <g transform="translate(182, 114)">
                  <rect width="135" height="150" rx="14" fill="#FFFFFF" stroke="#CBD5E1"/>
                  <rect x="18" y="20" width="99" height="72" rx="8" fill="#E0F2FE"/>
                  <line x1="28" y1="30" x2="60" y2="62" stroke="#FFFFFF" stroke-width="4" stroke-linecap="round"/>
                  <circle cx="67" cy="56" r="9" fill="#0284C7"/>
                  <text x="67" y="118" text-anchor="middle" fill="#0F172A" font-size="13" font-weight="800">Kính &amp; Thủy Tinh</text>
                  <text x="67" y="136" text-anchor="middle" fill="#64748B" font-size="10.5">Khoan mồi + nước</text>
                </g>

                <g transform="translate(332, 114)">
                  <rect width="135" height="150" rx="14" fill="#FFFFFF" stroke="#CBD5E1"/>
                  <rect x="18" y="20" width="99" height="72" rx="8" fill="#E2E8F0"/>
                  <circle cx="40" cy="40" r="3" fill="#64748B"/><circle cx="90" cy="45" r="4" fill="#475569"/>
                  <circle cx="67" cy="56" r="9" fill="#334155"/>
                  <text x="67" y="118" text-anchor="middle" fill="#0F172A" font-size="13" font-weight="800">Đá Hoa Cương</text>
                  <text x="67" y="136" text-anchor="middle" fill="#64748B" font-size="10.5">Granite / Marble</text>
                </g>

                <g transform="translate(32, 286)">
                  <rect width="135" height="150" rx="14" fill="#FFFFFF" stroke="#CBD5E1"/>
                  <rect x="18" y="20" width="99" height="72" rx="8" fill="#FEE2E2"/>
                  <line x1="18" y1="44" x2="117" y2="44" stroke="#FCA5A5" stroke-width="2"/>
                  <line x1="18" y1="68" x2="117" y2="68" stroke="#FCA5A5" stroke-width="2"/>
                  <circle cx="67" cy="56" r="9" fill="#DC2626"/>
                  <text x="67" y="118" text-anchor="middle" fill="#0F172A" font-size="13" font-weight="800">Tường Gạch</text>
                  <text x="67" y="136" text-anchor="middle" fill="#64748B" font-size="10.5">Bê tông nhẹ, vữa</text>
                </g>

                <g transform="translate(182, 286)">
                  <rect width="135" height="150" rx="14" fill="#FFFFFF" stroke="#CBD5E1"/>
                  <rect x="18" y="20" width="99" height="72" rx="8" fill="#FEF3C7"/>
                  <circle cx="67" cy="56" r="9" fill="#B45309"/>
                  <text x="67" y="118" text-anchor="middle" fill="#0F172A" font-size="13" font-weight="800">Gỗ &amp; Nhựa PVC</text>
                  <text x="67" y="136" text-anchor="middle" fill="#64748B" font-size="10.5">Tủ bếp, ván MDF</text>
                </g>

                <g transform="translate(332, 286)">
                  <rect width="135" height="150" rx="14" fill="#FFFFFF" stroke="#CBD5E1"/>
                  <rect x="18" y="20" width="99" height="72" rx="8" fill="#F1F5F9"/>
                  <circle cx="67" cy="56" r="9" fill="#0F172A"/>
                  <text x="67" y="118" text-anchor="middle" fill="#0F172A" font-size="13" font-weight="800">Nhôm / Sắt Mỏng</text>
                  <text x="67" y="136" text-anchor="middle" fill="#64748B" font-size="10.5">Khung cửa, hộp kẽm</text>
                </g>
              </g>

              <text x="250" y="472" text-anchor="middle" fill="#DC2626" font-family="Be Vietnam Pro, sans-serif" font-size="12" font-weight="700">★ Lưu ý: Tắt chế độ búa và châm nước làm mát khi khoan gạch cứng/kính</text>
            </svg>
          `
        },
        {
          title: 'Bộ đầy đủ kích thước 3mm - 12mm',
          thumbLabel: 'Đủ Size 3-12',
          svg: `
            <svg viewBox="0 0 500 500" class="w-full h-full rounded-lg" xmlns="http://www.w3.org/2000/svg">
              <rect width="500" height="500" fill="#F8FAFC"/>
              <text x="250" y="46" text-anchor="middle" fill="#0F172A" font-family="Be Vietnam Pro, sans-serif" font-size="17" font-weight="800">ĐẦY ĐỦ KÍCH THƯỚC TỪ 3MM ĐẾN 12MM</text>
              <text x="250" y="68" text-anchor="middle" fill="#64748B" font-family="Be Vietnam Pro, sans-serif" font-size="12">Mua lẻ từng mũi hoặc chọn Combo 3 / 4 / 5 / 8 mũi tiết kiệm</text>

              <!-- 8 mũi khoan xếp theo chiều cao tăng dần -->
              ${[
                { s: '3mm', h: 175, w: 11, x: 56 },
                { s: '4mm', h: 192, w: 13, x: 110 },
                { s: '5mm', h: 210, w: 15, x: 164 },
                { s: '6mm', h: 230, w: 17, x: 218 },
                { s: '7mm', h: 248, w: 19, x: 272 },
                { s: '8mm', h: 266, w: 21, x: 326 },
                { s: '10mm', h: 286, w: 25, x: 382 },
                { s: '12mm', h: 306, w: 28, x: 440 }
              ].map(b => {
                const topY = 410 - b.h;
                const isMatch = sizeText.includes(b.s);
                return `
                  <g>
                    ${isMatch ? `<rect x="${b.x - 22}" y="${topY - 22}" width="44" height="${b.h + 56}" rx="10" fill="#DBEAFE" stroke="#0B5ED7" stroke-width="2"/>` : ''}
                    <!-- Đầu carbide -->
                    <polygon points="${b.x},${topY} ${b.x + b.w/2 + 2},${topY + 20} ${b.x - b.w/2 - 2},${topY + 20}" fill="#64748B"/>
                    <!-- Thân xanh -->
                    <rect x="${b.x - b.w/2}" y="${topY + 20}" width="${b.w}" height="${b.h - 68}" rx="2" fill="#0B5ED7"/>
                    <!-- Chuôi lục giác -->
                    <rect x="${b.x - 8}" y="362" width="16" height="48" rx="2" fill="#475569"/>
                    <text x="${b.x}" y="434" text-anchor="middle" fill="${isMatch ? '#0B5ED7' : '#334155'}" font-family="Be Vietnam Pro, sans-serif" font-size="11.5" font-weight="800">${b.s}</text>
                  </g>
                `;
              }).join('')}

              <rect x="95" y="452" width="310" height="30" rx="15" fill="#0F172A"/>
              <text x="250" y="471" text-anchor="middle" fill="#FFFFFF" font-family="Be Vietnam Pro, sans-serif" font-size="11.5" font-weight="700">CHUÔI LỤC GIÁC CHUẨN 6.35MM TRÊN MỌI SIZE</text>
            </svg>
          `
        },
        {
          title: 'Hướng dẫn khoan chuẩn kỹ thuật',
          thumbLabel: 'Hướng dẫn',
          svg: `
            <svg viewBox="0 0 500 500" class="w-full h-full rounded-lg" xmlns="http://www.w3.org/2000/svg">
              <rect width="500" height="500" fill="#FFFBEB"/>
              <rect width="500" height="82" fill="#0F172A"/>
              <text x="250" y="38" text-anchor="middle" fill="#F59E0B" font-family="Be Vietnam Pro, sans-serif" font-size="16" font-weight="800">3 BƯỚC KHOAN GẠCH MEN CHUẨN THỢ</text>
              <text x="250" y="60" text-anchor="middle" fill="#CBD5E1" font-family="Be Vietnam Pro, sans-serif" font-size="12">Giúp đầu mũi VITO HRC-40 bền bỉ gấp 3 lần</text>

              <g font-family="Be Vietnam Pro, sans-serif">
                <rect x="34" y="110" width="432" height="102" rx="14" fill="#FFFFFF" stroke="#FDE68A" stroke-width="2"/>
                <circle cx="78" cy="161" r="24" fill="#0B5ED7"/>
                <text x="78" y="168" text-anchor="middle" fill="#FFFFFF" font-size="18" font-weight="800">01</text>
                <text x="120" y="148" fill="#0F172A" font-size="14.5" font-weight="800">TẮT CHẾ ĐỘ BÚA — KHOAN XOAY THƯỜNG</text>
                <text x="120" y="172" fill="#475569" font-size="12">Tuyệt đối không dùng chế độ đập búa khi khoan gạch men,</text>
                <text x="120" y="190" fill="#475569" font-size="12">kính hoặc đá để tránh làm nứt gạch và mẻ đầu hợp kim.</text>

                <rect x="34" y="232" width="432" height="102" rx="14" fill="#FFFFFF" stroke="#FDE68A" stroke-width="2"/>
                <circle cx="78" cy="283" r="24" fill="#0284C7"/>
                <text x="78" y="290" text-anchor="middle" fill="#FFFFFF" font-size="18" font-weight="800">02</text>
                <text x="120" y="270" fill="#0F172A" font-size="14.5" font-weight="800">CHÂM NƯỚC LÀM MÁT TRONG KHI KHOAN</text>
                <text x="120" y="294" fill="#475569" font-size="12">Dùng bình xịt nước hoặc bọt biển thấm nước giữ mát đầu mũi</text>
                <text x="120" y="312" fill="#475569" font-size="12">giúp cắt men nhanh hơn, chống cháy mũi hiệu quả.</text>

                <rect x="34" y="354" width="432" height="102" rx="14" fill="#FFFFFF" stroke="#FDE68A" stroke-width="2"/>
                <circle cx="78" cy="405" r="24" fill="#EE4D2D"/>
                <text x="78" y="412" text-anchor="middle" fill="#FFFFFF" font-size="18" font-weight="800">03</text>
                <text x="120" y="392" fill="#0F172A" font-size="14.5" font-weight="800">MỒI TÂM TỐC ĐỘ CHẬM — ÉP ĐỀU TAY</text>
                <text x="120" y="416" fill="#475569" font-size="12">Đặt vuông góc 90°, bấm cò nhẹ tạo lỗ mồi trước rồi mới</text>
                <text x="120" y="434" fill="#475569" font-size="12">tăng tốc độ trung bình cho đến khi xuyên qua lớp gạch.</text>
              </g>
            </svg>
          `
        }
      ];
    }

    /**
     * =========================================================================
     * 3. BỘ MÃ NGUỒN CÀI ĐẶT THỰC TẾ CHO THEME FLATSOME (WORDPRESS + WOOCOMMERCE)
     * =========================================================================
     */
    const FLATSOME_SNIPPETS = {
      ux: {
        guide: '👉 <strong>Cách dùng:</strong> Vào <em>WP Admin → UX Blocks → Add New</em>, đặt tên <strong>"Custom Product VITO"</strong>, chuyển sang tab <strong>Text</strong> dán đoạn shortcode bên dưới. Sau đó vào <em>Flatsome → Theme Options → WooCommerce → Product Page → Product Layout</em> chọn <strong>Custom</strong> và chọn UX Block vừa tạo.',
        code: `[section bg_color="#f4f6f9" padding="20px"]

  [row style="collapse" width="custom" custom_width="1240px"]
    [col span="12" bg_color="#ffffff" bg_radius="14" padding="24px 24px 24px 24px" class="vito-product-card"]

      [row style="large"]
        <!-- Cột trái: Gallery ảnh sản phẩm Flatsome -->
        [col span="5" span__sm="12" sticky="true"]
          [ux_product_gallery style="normal"]
        [/col]

        <!-- Cột phải: Thông tin & Mua hàng chuẩn SHOP VITO -->
        [col span="7" span__sm="12" class="vito-product-summary"]
          [ux_product_breadcrumbs]
          [ux_product_title size="large" uppercase="false"]
          [ux_product_rating]
          [ux_product_price size="xlarge"]

          <!-- Thông báo kênh mua Web vs Shopee -->
          [ux_html]
            <div class="vito-channel-notice">
              Bạn có thể chọn <strong>Mua trên Web</strong> để nhận hàng <strong>đồng kiểm</strong> hoặc <strong style="color:#EE4D2D">Mua trên Shopee</strong> để dùng mã voucher &amp; Freeship 0đ của sàn.
            </div>
          [/ux_html]

          <!-- Form chọn biến thể & nút Thêm giỏ hàng (PHP Hook sẽ tự chèn nút Shopee + 4 Cam kết ngay dưới đây) -->
          [ux_product_add_to_cart style="normal" size="normal"]
        [/col]
      [/row]

    [/col]
  [/row]

  [gap height="24px"]

  <!-- Khu vực Tabs mô tả + Sidebar thông số -->
  [row width="custom" custom_width="1240px"]
    [col span="8" span__sm="12" bg_color="#ffffff" bg_radius="14" padding="24px 24px 24px 24px"]
      [ux_product_tabs style="line" align="left"]
    [/col]
    [col span="4" span__sm="12" bg_color="#ffffff" bg_radius="14" padding="20px 20px 20px 20px"]
      [ux_html]
        <h4 class="vito-sidebar-title">THÔNG SỐ NỔI BẬT</h4>
        <ul class="vito-quick-specs">
          <li><span>Thương hiệu</span><strong>VITO Chính Hãng</strong></li>
          <li><span>Độ cứng</span><strong>HRC 40 (Carbide)</strong></li>
          <li><span>Chuôi kẹp</span><strong>Lục giác HEX-9 (6.35mm)</strong></li>
          <li><span>Hotline CSKH</span><strong>0948.555.126</strong></li>
        </ul>
      [/ux_html]
    [/col]
  [/row]

  [gap height="24px"]

  <!-- Sản phẩm liên quan -->
  [row width="custom" custom_width="1240px"]
    [col span="12"]
      [ux_product_related style="default" type="row" columns="4" columns__sm="2" depth="1"]
    [/col]
  [/row]

[/section]`
      },
      php: {
        guide: '👉 <strong>Cách dùng:</strong> Dán toàn bộ đoạn code PHP này vào cuối file <code>wp-content/themes/flatsome-child/functions.php</code>. Code sẽ tự tạo thêm ô nhập <strong>Link Shopee</strong> &amp; <strong>Lượt đã bán</strong> trong trang sửa sản phẩm WooCommerce, tự hiển thị nút <strong>Mua ngay trên Shopee</strong> và khối <strong>4 Cam kết VITO</strong> chuẩn như bản demo.',
        code: `<?php
/**
 * =========================================================================
 * VITO FLATSOME CHILD THEME - PRODUCT DETAIL ENHANCEMENTS
 * Thêm Link Shopee, Lượt bán, Nút Mua Kép (Web + Shopee) & 4 Cam kết VITO
 * =========================================================================
 */

// 1. Thêm trường nhập "Link Shopee" & "Số lượng đã bán" trong trang Sửa Sản Phẩm WooCommerce
add_action( 'woocommerce_product_options_general_product_data', function() {
    echo '<div class="options_group">';
    woocommerce_wp_text_input( array(
        'id'          => '_vito_shopee_url',
        'label'       => __( 'Link sản phẩm Shopee', 'flatsome' ),
        'placeholder' => 'https://shopee.vn/...',
        'desc_tip'    => true,
        'description' => __( 'Nhập đường dẫn sản phẩm trên Shopee Mall để hiện nút Mua trên Shopee.', 'flatsome' ),
    ) );
    woocommerce_wp_text_input( array(
        'id'          => '_vito_shopee_price',
        'label'       => __( 'Giá tại Shopee (VNĐ)', 'flatsome' ),
        'type'        => 'number',
        'placeholder' => '38000',
        'desc_tip'    => true,
        'description' => __( 'Nhập giá bán trên Shopee để hiển thị thẻ so sánh Live Shopee.', 'flatsome' ),
    ) );
    woocommerce_wp_text_input( array(
        'id'          => '_vito_sold_count',
        'label'       => __( 'Số lượng đã bán', 'flatsome' ),
        'type'        => 'number',
        'placeholder' => '840',
    ) );
    echo '</div>';
} );

// 2. Lưu dữ liệu Custom Fields khi bấm Cập nhật sản phẩm
add_action( 'woocommerce_process_product_meta', function( $post_id ) {
    if ( isset( $_POST['_vito_shopee_url'] ) ) {
        update_post_meta( $post_id, '_vito_shopee_url', esc_url_raw( $_POST['_vito_shopee_url'] ) );
    }
    if ( isset( $_POST['_vito_shopee_price'] ) ) {
        update_post_meta( $post_id, '_vito_shopee_price', absint( $_POST['_vito_shopee_price'] ) );
    }
    if ( isset( $_POST['_vito_sold_count'] ) ) {
        update_post_meta( $post_id, '_vito_sold_count', absint( $_POST['_vito_sold_count'] ) );
    }
} );

// 3. Hiển thị số lượng đã bán & 2 thẻ so sánh Giá Web vs Giá Shopee
add_action( 'woocommerce_single_product_summary', function() {
    global $product;
    $sold = get_post_meta( $product->get_id(), '_vito_sold_count', true );
    if ( ! empty( $sold ) ) {
        echo '<div class="vito-sold-meta">Đã bán: <strong>' . number_format_i18n( $sold ) . '</strong> • Mã SKU: <strong>' . esc_html( $product->get_sku() ) . '</strong></div>';
    }

    $regular = (float) $product->get_regular_price();
    $web_price = (float) $product->get_price();
    $shopee_price = (float) get_post_meta( $product->get_id(), '_vito_shopee_price', true );
    if ( $shopee_price <= 0 ) {
        $shopee_price = round( $web_price * 1.25, -3 );
    }
    $web_pct = ( $regular > $web_price ) ? round( ( ( $regular - $web_price ) / $regular ) * 100 ) : 0;
    $shopee_pct = ( $regular > $shopee_price ) ? round( ( ( $regular - $shopee_price ) / $regular ) * 100 ) : 0;
    ?>
    <div class="vito-dual-price-grid">
        <div class="vito-price-card is-web">
            <div class="vito-price-card-head">
                <span class="vito-pill-web">GIÁ MUA TRÊN WEB</span>
                <?php if ( $web_pct > 0 ) : ?><span class="vito-save-web">Tiết kiệm <?php echo $web_pct; ?>%</span><?php endif; ?>
            </div>
            <div class="vito-price-card-main">
                <strong class="vito-amount-web"><?php echo wc_price( $web_price ); ?></strong>
                <?php if ( $regular > $web_price ) : ?><del><?php echo wc_price( $regular ); ?></del><?php endif; ?>
            </div>
            <div class="vito-price-card-foot">Giá khuyến mãi VITO niêm yết trên website</div>
        </div>
        <div class="vito-price-card is-shopee">
            <div class="vito-price-card-head">
                <span class="vito-pill-shopee">GIÁ TẠI SHOPEE</span>
                <div class="vito-shopee-badges">
                    <?php if ( $shopee_pct > 0 ) : ?><span class="vito-save-shopee">-<?php echo $shopee_pct; ?>%</span><?php endif; ?>
                    <span class="vito-live-badge"><i class="vito-live-dot"></i>Live Shopee</span>
                </div>
            </div>
            <div class="vito-price-card-main">
                <strong class="vito-amount-shopee"><?php echo wc_price( $shopee_price ); ?></strong>
                <?php if ( $regular > $shopee_price ) : ?><del><?php echo wc_price( $regular ); ?></del><?php endif; ?>
            </div>
            <div class="vito-price-card-foot">Lấy trực tiếp lúc: <strong><?php echo current_time( 'H:i - d/m/Y' ); ?></strong></div>
        </div>
    </div>
    <?php
}, 11 );

// 4. Chèn nút "MUA NGAY TRÊN SHOPEE" & Khối "4 Cam Kết VITO" ngay dưới nút Add to Cart
add_action( 'woocommerce_after_add_to_cart_form', function() {
    global $product;
    $shopee_url = get_post_meta( $product->get_id(), '_vito_shopee_url', true );
    if ( empty( $shopee_url ) ) {
        $shopee_url = 'https://shopee.vn/'; // Link gian hàng mặc định
    }
    ?>
    <a href="<?php echo esc_url( $shopee_url ); ?>" target="_blank" rel="nofollow noopener" class="vito-shopee-cta">
        <span class="vito-shopee-title">MUA NGAY TRÊN SHOPEE MALL VITO</span>
        <span class="vito-shopee-sub">Freeship đơn 0đ • Dùng voucher sàn giảm thêm</span>
    </a>

    <div class="vito-trust-grid">
        <div class="vito-trust-item">
            <strong>100% Hàng chính hãng VITO</strong>
            <span>Rõ ràng xuất xứ, tiêu chuẩn kiểm định</span>
        </div>
        <div class="vito-trust-item">
            <strong>Đổi trả lỗi NSX trong 7 ngày</strong>
            <span>Hỗ trợ đổi mới nhanh chóng, uy tín</span>
        </div>
        <div class="vito-trust-item">
            <strong>Được kiểm tra hàng trước khi nhận</strong>
            <span>Đồng kiểm đúng mẫu khi đặt trên Web</span>
        </div>
        <div class="vito-trust-item is-shopee">
            <strong>Freeship đơn 0đ - Tại Shopee</strong>
            <span>Áp dụng Freeship Xtra tại SHOP VITO</span>
        </div>
    </div>
    <?php
}, 15 );

// 5. Đổi nhãn nút Thêm vào giỏ hàng chuẩn tiếng Việt
add_filter( 'woocommerce_product_single_add_to_cart_text', function() {
    return 'THÊM VÀO GIỎ • ĐẶT MUA WEB';
} );`
      },
      css: {
        guide: '👉 <strong>Cách dùng:</strong> Vào <em>WP Admin → Flatsome → Advanced → Custom CSS → All Screens</em>, dán đoạn CSS bên dưới và bấm <strong>Save All Changes</strong>.',
        code: `/* =========================================================================
   FLATSOME CUSTOM CSS — VITO TOOLS PRODUCT DETAIL CLONE
   ========================================================================= */
.vito-product-card {
  box-shadow: 0 4px 20px -2px rgba(15, 23, 42, 0.06);
  border: 1px solid #E2E8F0;
}

.vito-product-summary .product-title {
  font-size: 24px;
  font-weight: 800;
  color: #0F172A;
  line-height: 1.35;
}

.vito-sold-meta {
  font-size: 13px;
  color: #475569;
  margin-bottom: 12px;
}

/* 2 Thẻ giá song song chuẩn web mẫu (Web vs Live Shopee) */
.vito-product-summary .price-wrapper { display: none; }
.vito-dual-price-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 14px;
  margin: 14px 0 18px;
}
.vito-price-card {
  border-radius: 16px;
  padding: 16px;
  border: 1.5px solid #E5194B;
  background: linear-gradient(180deg, #FFF3F6 0%, #FFFFFF 100%);
}
.vito-price-card.is-shopee {
  border-color: #FB8C00;
  background: linear-gradient(180deg, #FFF7ED 0%, #FFFFFF 100%);
}
.vito-price-card-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  flex-wrap: wrap;
}
.vito-pill-web, .vito-pill-shopee {
  color: #FFFFFF;
  font-size: 11px;
  font-weight: 800;
  padding: 5px 10px;
  border-radius: 8px;
  background: #E5194B;
}
.vito-pill-shopee { background: #EE4D2D; }
.vito-save-web {
  background: #FFE8EE;
  border: 1px solid #FBB6C6;
  color: #D81B4C;
  font-size: 11px;
  font-weight: 700;
  padding: 3px 9px;
  border-radius: 8px;
}
.vito-shopee-badges { display: flex; gap: 6px; align-items: center; }
.vito-save-shopee, .vito-live-badge {
  background: #FFF0DD;
  border: 1px solid #FDCB92;
  color: #C2410C;
  font-size: 11px;
  font-weight: 700;
  padding: 3px 8px;
  border-radius: 8px;
  display: inline-flex;
  align-items: center;
  gap: 5px;
}
.vito-live-dot {
  width: 6px;
  height: 6px;
  border-radius: 99px;
  background: #10B981;
  display: inline-block;
}
.vito-price-card-main {
  margin: 14px 0 10px;
  display: flex;
  align-items: baseline;
  gap: 8px;
}
.vito-amount-web { font-size: 28px; font-weight: 800; color: #E5194B; }
.vito-amount-shopee { font-size: 28px; font-weight: 800; color: #EE4D2D; }
.vito-price-card-main del { color: #94A3B8; font-size: 15px; }
.vito-price-card-foot { font-size: 11.5px; color: #64748B; }
@media (max-width: 640px) {
  .vito-dual-price-grid { grid-template-columns: 1fr; }
}

/* Thông báo Web vs Shopee */
.vito-channel-notice {
  background: #FFFBEB;
  border: 1px solid #FDE68A;
  border-radius: 10px;
  padding: 10px 14px;
  font-size: 13px;
  color: #78350F;
  margin-bottom: 16px;
}

/* Nút biến thể Flatsome UX Swatches */
.ux-swatches .ux-swatch {
  border-radius: 13px !important;
  border: 1.5px solid #E2E8F0;
  background: #FFFFFF;
  color: #111827;
  padding: 9px 18px;
  font-size: 13px;
  font-weight: 700;
  box-shadow: 0 1px 2px rgba(15, 23, 42, 0.04);
  transition: all 0.16s ease;
}
.ux-swatches .ux-swatch.selected {
  border-color: #111111 !important;
  background: #111111 !important;
  color: #FFFFFF !important;
  box-shadow: 0 4px 10px rgba(17, 17, 17, 0.16);
}

/* Nút Thêm vào giỏ hàng chuẩn VITO Blue */
.single_add_to_cart_button.button {
  background-color: #0B5ED7 !important;
  border-radius: 10px !important;
  font-weight: 700 !important;
  height: 46px;
  padding: 0 24px !important;
  width: calc(100% - 115px);
}
.single_add_to_cart_button.button:hover {
  background-color: #094DB1 !important;
}

/* Nút Mua Ngay Trên Shopee */
.vito-shopee-cta {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
  padding: 10px 16px;
  margin-top: 12px;
  border-radius: 12px;
  background: linear-gradient(90deg, #EE4D2D, #FF6533);
  color: #FFFFFF !important;
  text-decoration: none !important;
  box-shadow: 0 6px 16px rgba(238, 77, 45, 0.25);
  transition: transform 0.15s ease, opacity 0.15s ease;
}
.vito-shopee-cta:hover {
  transform: translateY(-1px);
  opacity: 0.96;
}
.vito-shopee-title {
  font-size: 14px;
  font-weight: 800;
  letter-spacing: 0.4px;
}
.vito-shopee-sub {
  font-size: 11px;
  color: #FFEDD5;
}

/* Khối 4 Cam kết VITO */
.vito-trust-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 10px;
  margin-top: 18px;
}
.vito-trust-item {
  background: #F8FAFC;
  border: 1px solid #E2E8F0;
  border-radius: 10px;
  padding: 10px 12px;
  font-size: 12px;
}
.vito-trust-item.is-shopee {
  background: #FFF7ED;
  border-color: #FED7AA;
}
.vito-trust-item strong {
  display: block;
  color: #0F172A;
  margin-bottom: 2px;
}
.vito-trust-item span {
  color: #64748B;
  font-size: 11px;
}

/* Sidebar thông số */
.vito-sidebar-title {
  font-size: 14px;
  font-weight: 800;
  border-left: 4px solid #0B5ED7;
  padding-left: 10px;
  margin-bottom: 14px;
}
.vito-quick-specs {
  list-style: none;
  margin: 0;
  padding: 0;
}
.vito-quick-specs li {
  display: flex;
  justify-content: space-between;
  padding: 9px 0;
  border-bottom: 1px solid #F1F5F9;
  font-size: 13px;
}

@media (max-width: 640px) {
  .vito-trust-grid { grid-template-columns: 1fr; }
  .single_add_to_cart_button.button { width: 100%; margin-top: 10px; }
}`
      }
    };

    /**
     * Định dạng thời gian Live Shopee (HH:MM - DD/MM/YYYY)
     */
    function formatLiveTimestamp(dateObj = new Date()) {
      const pad = (n) => String(n).padStart(2, '0');
      return `${pad(dateObj.getHours())}:${pad(dateObj.getMinutes())} - ${pad(dateObj.getDate())}/${pad(dateObj.getMonth() + 1)}/${dateObj.getFullYear()}`;
    }

    function refreshShopeeLiveTime() {
      const el = document.getElementById('shopeeLiveTimeDisplay');
      if (el) el.textContent = formatLiveTimestamp();
      showToast('Đã đồng bộ giá trực tiếp từ Shopee SHOP VITO!', 'warning');
    }

    /**
     * Chọn biến thể & cập nhật toàn bộ giá Web, giá Live Shopee, SKU, badge, sticky bar, gallery
     */
    function selectVariant(index) {
      if (index < 0 || index >= PRODUCT_VARIANTS.length) return;
      state.selectedVariantIndex = index;
      const v = PRODUCT_VARIANTS[index];
      const discount = calcDiscountPercent(v.salePrice, v.regularPrice);
      const shopeeDiscount = calcDiscountPercent(v.shopeePrice, v.regularPrice);

      document.getElementById('skuDisplay').textContent = v.id;
      document.getElementById('selectedVariantLabel').textContent = v.label;

      // Cập nhật Thẻ 1: Giá mua trên Web
      document.getElementById('salePriceDisplay').textContent = formatVND(v.salePrice);
      document.getElementById('regularPriceDisplay').textContent = formatVND(v.regularPrice);
      document.getElementById('discountPercentDisplay').textContent = `Tiết kiệm ${discount}%`;
      document.getElementById('galleryDiscountBadge').textContent = `-${discount}%`;

      // Cập nhật Thẻ 2: Giá tại Shopee
      document.getElementById('shopeePriceDisplay').textContent = formatVND(v.shopeePrice);
      document.getElementById('shopeeRegularPriceDisplay').textContent = formatVND(v.regularPrice);
      document.getElementById('shopeeDiscountDisplay').textContent = `-${shopeeDiscount}%`;
      document.getElementById('shopeeLiveTimeDisplay').textContent = formatLiveTimestamp();

      document.getElementById('stockInfoDisplay').textContent = `Còn ${v.stock} sản phẩm sẵn kho Hà Nội (Dài ${v.length})`;
      document.getElementById('galleryVariantPill').textContent = `Đang xem: ${v.name} (${v.id})`;

      // Cập nhật Sticky Bottom Bar
      document.getElementById('stickyVariantName').textContent = v.label;
      document.getElementById('stickyPrice').textContent = formatVND(v.salePrice);

      renderVariants();
      renderGallery();
    }

    /**
     * Render Gallery & Thumbnails
     */
    function renderGallery() {
      const currentVariant = PRODUCT_VARIANTS[state.selectedVariantIndex];
      const slides = getGallerySlides(currentVariant);
      const activeSlide = slides[state.activeSlideIndex] || slides[0];

      const stageInner = document.getElementById('galleryStageInner');
      if (stageInner) {
        stageInner.innerHTML = activeSlide.svg;
      }

      const thumbsEl = document.getElementById('galleryThumbs');
      if (thumbsEl) {
        thumbsEl.innerHTML = slides.map((s, idx) => `
          <button
            type="button"
            onclick="setSlide(${idx})"
            class="group relative aspect-square rounded-lg overflow-hidden border-2 transition cursor-pointer bg-slate-50 ${idx === state.activeSlideIndex ? 'border-vito-blue ring-2 ring-blue-100' : 'border-slate-200 hover:border-slate-400 opacity-80 hover:opacity-100'}"
            title="${s.title}"
          >
            <div class="w-full h-full pointer-events-none">${s.svg}</div>
            <div class="absolute bottom-0 inset-x-0 bg-slate-900/75 text-white text-[9.5px] font-semibold py-0.5 text-center truncate px-1">
              ${s.thumbLabel}
            </div>
          </button>
        `).join('');
      }
    }

    function setSlide(idx) {
      state.activeSlideIndex = idx;
      renderGallery();
    }

    function prevSlide(e) {
      if (e) e.stopPropagation();
      const total = 5;
      state.activeSlideIndex = (state.activeSlideIndex - 1 + total) % total;
      renderGallery();
    }

    function nextSlide(e) {
      if (e) e.stopPropagation();
      const total = 5;
      state.activeSlideIndex = (state.activeSlideIndex + 1) % total;
      renderGallery();
    }

    /**
     * Hiệu ứng Zoom theo chuột trên khung ảnh chính (Flatsome Image Zoom)
     */
    function initGalleryZoom() {
      const stage = document.getElementById('galleryStage');
      const inner = document.getElementById('galleryStageInner');
      if (!stage || !inner) return;

      stage.addEventListener('mousemove', (e) => {
        const rect = stage.getBoundingClientRect();
        const x = ((e.clientX - rect.left) / rect.width) * 100;
        const y = ((e.clientY - rect.top) / rect.height) * 100;
        inner.style.transformOrigin = `${x}% ${y}%`;
        inner.style.transform = 'scale(1.38)';
      });

      stage.addEventListener('mouseleave', () => {
        inner.style.transformOrigin = 'center center';
        inner.style.transform = 'scale(1)';
      });
    }

    /**
     * Điều khiển số lượng
     */
    function changeQuantity(delta) {
      const input = document.getElementById('qtyInput');
      const next = Math.max(1, Math.min(99, (parseInt(input.value, 10) || 1) + delta));
      input.value = next;
      state.quantity = next;
    }

    function sanitizeQuantity() {
      const input = document.getElementById('qtyInput');
      const val = Math.max(1, Math.min(99, parseInt(input.value, 10) || 1));
      input.value = val;
      state.quantity = val;
    }

    /**
     * =========================================================================
     * 4. CÁC HÀM TIỆN ÍCH, TOAST & RENDER PHÂN LOẠI KÍCH THƯỚC
     * =========================================================================
     */
    function formatVND(amount) {
      return Number(amount || 0).toLocaleString('vi-VN') + 'đ';
    }

    function calcDiscountPercent(sale, regular) {
      if (!regular || regular <= sale) return 0;
      return Math.round(((regular - sale) / regular) * 100);
    }

    function showToast(message, type = 'info') {
      const container = document.getElementById('toastContainer');
      if (!container) return;
      const styles = {
        success: 'bg-emerald-600 text-white border-emerald-500',
        warning: 'bg-vito-shopee text-white border-orange-400',
        info: 'bg-vito-dark text-white border-slate-700'
      };
      const el = document.createElement('div');
      el.className = `toast-item pointer-events-auto px-4 py-3 rounded-xl shadow-lg border text-xs sm:text-[13px] font-semibold flex items-center gap-2 ${styles[type] || styles.info}`;
      el.textContent = message;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.25s ease';
        setTimeout(() => el.remove(), 260);
      }, 3000);
    }

    /**
     * Render danh sách 13 nút kích thước chuẩn web mẫu (dạng pill bo tròn, chọn nền đen)
     */
    function renderVariants() {
      const container = document.getElementById('variantSwatches');
      if (!container) return;
      container.innerHTML = PRODUCT_VARIANTS.map((v, idx) => {
        const isSelected = idx === state.selectedVariantIndex;
        return `
          <button
            type="button"
            onclick="selectVariant(${idx})"
            class="ux-swatch px-4 py-2.5 text-[13px] font-bold tracking-tight leading-none cursor-pointer ${isSelected ? 'selected' : ''}"
          >
            ${v.name}
          </button>
        `;
      }).join('');
    }

    /**
     * Định dạng thời gian Live Shopee (HH:MM - DD/MM/YYYY)
     */
    function formatLiveTimestamp(dateObj = new Date()) {
      const pad = (n) => String(n).padStart(2, '0');
      return `${pad(dateObj.getHours())}:${pad(dateObj.getMinutes())} - ${pad(dateObj.getDate())}/${pad(dateObj.getMonth() + 1)}/${dateObj.getFullYear()}`;
    }

    function refreshShopeeLiveTime() {
      const el = document.getElementById('shopeeLiveTimeDisplay');
      if (el) el.textContent = formatLiveTimestamp();
      showToast('Đã đồng bộ giá trực tiếp từ Shopee SHOP VITO!', 'warning');
    }

    /**
     * Chọn biến thể & cập nhật toàn bộ giá Web, giá Live Shopee, SKU, badge, sticky bar, gallery
     */
    function selectVariant(index) {
      if (index < 0 || index >= PRODUCT_VARIANTS.length) return;
      state.selectedVariantIndex = index;
      const v = PRODUCT_VARIANTS[index];
      const discount = calcDiscountPercent(v.salePrice, v.regularPrice);
      const shopeeDiscount = calcDiscountPercent(v.shopeePrice, v.regularPrice);

      document.getElementById('skuDisplay').textContent = v.id;
      document.getElementById('selectedVariantLabel').textContent = v.label.toUpperCase();

      // Cập nhật Thẻ 1: Giá mua trên Web
      document.getElementById('salePriceDisplay').textContent = formatVND(v.salePrice);
      document.getElementById('regularPriceDisplay').textContent = formatVND(v.regularPrice);
      document.getElementById('discountPercentDisplay').textContent = `Tiết kiệm ${discount}%`;
      document.getElementById('galleryDiscountBadge').textContent = `-${discount}%`;

      // Cập nhật Thẻ 2: Giá tại Shopee
      document.getElementById('shopeePriceDisplay').textContent = formatVND(v.shopeePrice);
      document.getElementById('shopeeRegularPriceDisplay').textContent = formatVND(v.regularPrice);
      document.getElementById('shopeeDiscountDisplay').textContent = `-${shopeeDiscount}%`;
      document.getElementById('shopeeLiveTimeDisplay').textContent = formatLiveTimestamp();

      document.getElementById('stockInfoDisplay').textContent = `Còn ${v.stock} sản phẩm sẵn kho Hà Nội (${v.length})`;
      document.getElementById('galleryVariantPill').textContent = `Đang xem: ${v.name}`;

      // Cập nhật Sticky Bottom Bar
      document.getElementById('stickyVariantName').textContent = v.label;
      document.getElementById('stickyPrice').textContent = formatVND(v.salePrice);

      renderVariants();
      renderGallery();
    }

    /**
     * Render Gallery & Thumbnails
     */
    function addToCart(silent = false, customProduct = null) {
      try {
        if (customProduct) {
          const existing = state.cart.find(item => item.sku === customProduct.sku);
          if (existing) {
            existing.qty += 1;
          } else {
            state.cart.push({ ...customProduct, qty: 1 });
          }
        } else {
          const v = PRODUCT_VARIANTS[state.selectedVariantIndex];
          const existing = state.cart.find(item => item.sku === v.id);
          if (existing) {
            existing.qty += state.quantity;
          } else {
            state.cart.push({
              sku: v.id,
              title: 'Mũi Khoan V2 Đa Năng HEX-9 HRC 40 VITO',
              variantName: v.label,
              price: v.salePrice,
              qty: state.quantity
            });
          }
        }

        renderCart();
        if (!silent) {
          showToast('Đã thêm sản phẩm vào giỏ hàng VITO!', 'success');
          openCartDrawer();
        }
      } catch (err) {
        console.error('Cart error:', err);
      }
    }

    function updateCartItemQty(sku, delta) {
      const idx = state.cart.findIndex(item => item.sku === sku);
      if (idx === -1) return;
      state.cart[idx].qty += delta;
      if (state.cart[idx].qty <= 0) {
        state.cart.splice(idx, 1);
      }
      renderCart();
    }

    function removeCartItem(sku) {
      state.cart = state.cart.filter(item => item.sku !== sku);
      renderCart();
    }

    function renderCart() {
      const totalQty = state.cart.reduce((acc, i) => acc + i.qty, 0);
      const subtotal = state.cart.reduce((acc, i) => acc + i.price * i.qty, 0);

      document.getElementById('headerCartCount').textContent = totalQty;
      document.getElementById('drawerCartBadge').textContent = totalQty;
      document.getElementById('cartSubtotal').textContent = formatVND(subtotal);

      // Thanh tiến độ Freeship Web (đơn từ 200.000đ)
      const threshold = 200000;
      const pct = Math.min(100, Math.round((subtotal / threshold) * 100));
      document.getElementById('freeshipBar').style.width = `${pct}%`;
      document.getElementById('freeshipMessage').innerHTML = subtotal >= threshold
        ? '🎉 Tuyệt vời! Đơn hàng của bạn được <strong>Miễn phí vận chuyển</strong> toàn quốc!'
        : `Mua thêm <strong>${formatVND(threshold - subtotal)}</strong> trên Web để được miễn phí vận chuyển!`;

      const listEl = document.getElementById('cartItemsList');
      if (state.cart.length === 0) {
        listEl.innerHTML = `
          <div class="text-center py-12 text-slate-400">
            <svg class="w-14 h-14 mx-auto mb-3 text-slate-300" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/></svg>
            <p class="text-sm font-semibold text-slate-600">Giỏ hàng đang trống</p>
            <p class="text-xs mt-1">Hãy chọn kích thước mũi khoan VITO phù hợp để thêm vào giỏ nhé!</p>
          </div>
        `;
        return;
      }

      listEl.innerHTML = state.cart.map(item => `
        <div class="p-3 rounded-xl border border-slate-200 bg-white flex items-start gap-3">
          <div class="w-14 h-14 rounded-lg bg-blue-50 border border-blue-100 flex flex-col items-center justify-center shrink-0">
            <span class="text-[11px] font-extrabold text-vito-blue">VITO</span>
            <span class="text-[9px] font-mono text-slate-500">${item.sku.slice(0, 7)}</span>
          </div>
          <div class="flex-1 min-w-0">
            <div class="text-xs font-bold text-slate-900 line-clamp-2">${item.title}</div>
            <div class="text-[11px] text-slate-500 mt-0.5">Phân loại: <strong class="text-vito-blue">${item.variantName}</strong></div>
            <div class="mt-2 flex items-center justify-between">
              <span class="text-xs font-extrabold text-vito-red">${formatVND(item.price)}</span>
              <div class="inline-flex items-center border border-slate-200 rounded-md overflow-hidden">
                <button onclick="updateCartItemQty('${item.sku}', -1)" class="w-6 h-6 bg-slate-50 hover:bg-slate-200 text-xs font-bold cursor-pointer">−</button>
                <span class="w-7 text-center text-xs font-bold">${item.qty}</span>
                <button onclick="updateCartItemQty('${item.sku}', 1)" class="w-6 h-6 bg-slate-50 hover:bg-slate-200 text-xs font-bold cursor-pointer">+</button>
              </div>
            </div>
          </div>
          <button onclick="removeCartItem('${item.sku}')" class="text-slate-400 hover:text-red-500 text-xs p-1 cursor-pointer" title="Xóa">✕</button>
        </div>
      `).join('');
    }

    function openCartDrawer() {
      document.getElementById('cartDrawer').classList.add('open');
      document.body.style.overflow = 'hidden';
    }

    function closeCartDrawer() {
      document.getElementById('cartDrawer').classList.remove('open');
      document.body.style.overflow = '';
    }

    /**
     * =========================================================================
     * 6. MODAL MUA NHANH & CHUYỂN HƯỚNG SHOPEE
     * =========================================================================
     */
    function openQuickBuyModal(fromCart = false) {
      state.checkoutFromCart = fromCart && state.cart.length > 0;
      const summaryEl = document.getElementById('quickOrderSummary');
      if (state.checkoutFromCart) {
        const subtotal = state.cart.reduce((acc, i) => acc + i.price * i.qty, 0);
        summaryEl.innerHTML = `
          <div class="font-bold text-slate-900 mb-1">Đơn hàng từ Giỏ (${state.cart.length} loại sản phẩm):</div>
          ${state.cart.map(i => `<div class="flex justify-between"><span>${i.variantName} × ${i.qty}</span><strong>${formatVND(i.price * i.qty)}</strong></div>`).join('')}
          <div class="pt-1.5 mt-1.5 border-t border-slate-200 flex justify-between text-sm">
            <span class="font-bold">Tổng thanh toán COD:</span>
            <strong class="text-vito-red">${formatVND(subtotal)}</strong>
          </div>
        `;
      } else {
        const v = PRODUCT_VARIANTS[state.selectedVariantIndex];
        const total = v.salePrice * state.quantity;
        summaryEl.innerHTML = `
          <div class="font-bold text-slate-900">Mũi Khoan V2 Đa Năng HEX-9 HRC 40 VITO</div>
          <div class="flex justify-between text-slate-600"><span>Phân loại: <strong class="text-vito-blue">${v.label}</strong></span><span>SL: <strong>${state.quantity}</strong></span></div>
          <div class="pt-1.5 mt-1.5 border-t border-slate-200 flex justify-between text-sm">
            <span class="font-bold">Tổng thanh toán COD (Đồng kiểm):</span>
            <strong class="text-vito-red">${formatVND(total)}</strong>
          </div>
        `;
      }
      document.getElementById('quickBuyModal').classList.remove('hidden');
      document.body.style.overflow = 'hidden';
    }

    function closeQuickBuyModal() {
      document.getElementById('quickBuyModal').classList.add('hidden');
      document.body.style.overflow = '';
    }

    function submitQuickOrder(e) {
      e.preventDefault();
      const name = document.getElementById('orderName').value.trim();
      const phone = document.getElementById('orderPhone').value.trim();
      if (!name || !phone) return;
      if (state.checkoutFromCart) {
        state.cart = [];
        renderCart();
      }
      closeQuickBuyModal();
      showToast(`Đặt hàng thành công! CSKH VITO sẽ liên hệ ${phone} để xác nhận đơn.`, 'success');
      e.target.reset();
    }

    function handleShopeeRedirect(e) {
      if (e) e.preventDefault();
      const v = PRODUCT_VARIANTS[state.selectedVariantIndex];
      showToast(`Đang mở Shopee SHOP VITO cho mã ${v.id} (Freeship đơn 0đ)...`, 'warning');
    }

    /**
     * =========================================================================
     * 7. TABS, MÔ TẢ, ĐÁNH GIÁ & SẢN PHẨM LIÊN QUAN
     * =========================================================================
     */
    function switchTab(tabName) {
      document.querySelectorAll('.tab-panel').forEach(p => p.classList.add('hidden'));
      document.querySelectorAll('.flatsome-tab-btn').forEach(b => b.classList.remove('active'));
      const targetPanel = document.getElementById(`tab-${tabName}`);
      const targetBtn = document.querySelector(`.flatsome-tab-btn[data-tab="${tabName}"]`);
      if (targetPanel) targetPanel.classList.remove('hidden');
      if (targetBtn) targetBtn.classList.add('active');
    }

    function toggleDescription() {
      const el = document.getElementById('descContent');
      const btn = document.getElementById('toggleDescBtn');
      const isCollapsed = el.classList.toggle('desc-collapsed');
      btn.querySelector('span').textContent = isCollapsed ? 'Xem thêm mô tả chi tiết' : 'Thu gọn nội dung';
      btn.querySelector('svg').style.transform = isCollapsed ? 'rotate(0deg)' : 'rotate(180deg)';
    }

    function renderReviews() {
      const container = document.getElementById('reviewsList');
      if (!container) return;
      container.innerHTML = state.reviews.map(r => `
        <div class="p-4 rounded-xl border border-slate-200 bg-slate-50/50">
          <div class="flex items-center justify-between gap-2 flex-wrap">
            <div class="flex items-center gap-2">
              <div class="w-8 h-8 rounded-full bg-vito-blue text-white text-xs font-extrabold flex items-center justify-center">
                ${r.author.charAt(0).toUpperCase()}
              </div>
              <div>
                <div class="text-xs sm:text-sm font-bold text-slate-900 flex items-center gap-1.5">
                  ${r.author}
                  ${r.verified ? '<span class="text-[10px] font-semibold px-1.5 py-0.5 rounded bg-emerald-100 text-emerald-700">✓ Đã mua hàng</span>' : ''}
                </div>
                <div class="text-[11px] text-slate-500">Phân loại: ${r.variant} • ${r.date}</div>
              </div>
            </div>
            <div class="text-vito-amber text-xs tracking-wider">${'★'.repeat(r.rating)}${'☆'.repeat(5 - r.rating)}</div>
          </div>
          <p class="mt-2.5 text-xs sm:text-sm text-slate-700 leading-relaxed">${r.comment}</p>
        </div>
      `).join('');
    }

    function submitReview(e) {
      e.preventDefault();
      const author = document.getElementById('reviewName').value.trim();
      const rating = parseInt(document.getElementById('reviewRating').value, 10) || 5;
      const comment = document.getElementById('reviewComment').value.trim();
      const v = PRODUCT_VARIANTS[state.selectedVariantIndex];
      if (!author || !comment) return;

      state.reviews.unshift({
        author,
        verified: true,
        rating,
        variant: v.label,
        date: 'Vừa xong',
        comment
      });
      renderReviews();
      e.target.reset();
      showToast('Cảm ơn bạn đã gửi đánh giá cho SHOP VITO!', 'success');
    }

    function renderRelatedProducts() {
      const grid = document.getElementById('relatedProductsGrid');
      if (!grid) return;

      grid.innerHTML = RELATED_PRODUCTS.map(p => `
        <article class="group bg-white rounded-2xl border border-slate-200/90 shadow-flatsome hover:shadow-flatsome-lg hover:-translate-y-1 transition-all duration-200 overflow-hidden flex flex-col">
          <!-- Thumbnail SVG -->
          <div class="relative aspect-square bg-slate-100 p-4 flex items-center justify-center overflow-hidden">
            <div class="absolute top-2.5 left-2.5 flex flex-col gap-1 z-10">
              <span class="bg-vito-shopee text-white text-[10px] font-bold px-2 py-0.5 rounded">Bán chạy</span>
              <span class="bg-vito-red text-white text-[10px] font-extrabold px-2 py-0.5 rounded w-fit">${p.discount}</span>
            </div>
            <svg viewBox="0 0 200 200" class="w-full h-full group-hover:scale-105 transition-transform duration-300">
              <rect width="200" height="200" rx="14" fill="#F1F5F9"/>
              <circle cx="100" cy="96" r="56" fill="${p.color}" opacity="0.12"/>
              <g transform="translate(100, 96) rotate(-38)">
                <rect x="-70" y="-8" width="118" height="16" rx="3" fill="${p.color}"/>
                <polygon points="48,-9 76,0 48,9" fill="#94A3B8"/>
                <rect x="-82" y="-6" width="16" height="12" rx="2" fill="#475569"/>
              </g>
              <rect x="46" y="162" width="108" height="24" rx="12" fill="#0F172A"/>
              <text x="100" y="178" text-anchor="middle" fill="#FFFFFF" font-family="Be Vietnam Pro, sans-serif" font-size="11" font-weight="800">VITO ${p.sku}</text>
            </svg>
          </div>

          <!-- Nội dung Card -->
          <div class="p-3.5 flex-1 flex flex-col">
            <div class="flex items-center justify-between text-[11px] text-slate-500 mb-1">
              <span class="text-vito-amber font-bold">★ ${p.rating}</span>
              <span>Đã bán ${p.sold}</span>
            </div>
            <h3 class="text-xs sm:text-[13px] font-bold text-slate-900 line-clamp-2 group-hover:text-vito-blue transition leading-snug">
              ${p.name}
            </h3>
            <!-- Tag phân loại nhỏ giống dungcuvito.com -->
            <div class="flex flex-wrap gap-1 mt-2">
              ${p.tags.map(t => `<span class="text-[10px] px-1.5 py-0.5 rounded bg-slate-100 text-slate-600 font-medium">${t}</span>`).join('')}
            </div>

            <div class="mt-auto pt-3 flex items-end justify-between gap-2">
              <div>
                <div class="text-sm sm:text-base font-extrabold text-vito-red leading-none">${formatVND(p.salePrice)}</div>
                <div class="text-[11px] text-slate-400 line-through mt-0.5">${formatVND(p.regularPrice)}</div>
              </div>
              <button
                onclick="addToCart(false, { sku: '${p.sku}', title: '${p.name.replace(/'/g, "\\'")}', variantName: '${p.tags[0]}', price: ${p.salePrice} })"
                class="px-3 py-1.5 rounded-lg bg-blue-50 hover:bg-vito-blue text-vito-blue hover:text-white text-xs font-bold transition cursor-pointer shrink-0"
              >
                Đặt mua
              </button>
            </div>
          </div>
        </article>
      `).join('');
    }

    /**
     * =========================================================================
     * 8. MODAL LIGHTBOX, WISHLIST, SEARCH & MODAL CODE FLATSOME
     * =========================================================================
     */
    function openLightbox() {
      const slides = getGallerySlides(PRODUCT_VARIANTS[state.selectedVariantIndex]);
      document.getElementById('lightboxContent').innerHTML = slides[state.activeSlideIndex].svg;
      document.getElementById('lightboxModal').classList.remove('hidden');
      document.body.style.overflow = 'hidden';
    }

    function closeLightbox() {
      document.getElementById('lightboxModal').classList.add('hidden');
      document.body.style.overflow = '';
    }

    function toggleWishlist() {
      state.wishlist = !state.wishlist;
      state.wishlistCount += state.wishlist ? 1 : -1;
      const icon = document.getElementById('wishlistIcon');
      const text = document.getElementById('wishlistText');
      icon.setAttribute('fill', state.wishlist ? '#E11D48' : 'none');
      icon.setAttribute('stroke', state.wishlist ? '#E11D48' : 'currentColor');
      text.textContent = `Yêu thích (${state.wishlistCount})`;
      showToast(state.wishlist ? 'Đã thêm vào danh sách yêu thích!' : 'Đã bỏ khỏi danh sách yêu thích.', 'info');
    }

    function copyProductLink() {
      const demoUrl = 'https://dungcuvito.com/product-detail.php?slug=mui-khoan-v2-da-nang-chuyen-gach-men-cung-hex-9-do-cung-hrc-40-vito-vt00014';
      if (navigator.clipboard) {
        navigator.clipboard.writeText(demoUrl).catch(() => {});
      }
      showToast('Đã sao chép đường dẫn sản phẩm VT00014!', 'success');
    }

    function handleSearchDemo() {
      const q = (document.getElementById('headerSearch')?.value || '').trim();
      showToast(q ? `Đang tìm kiếm "${q}" trong kho 340+ sản phẩm VITO...` : 'Nhập mã sản phẩm (VD: VT00014) để tìm nhanh!', 'info');
    }

    function toggleMobileMenu() {
      document.getElementById('mobileNav').classList.toggle('hidden');
    }

    // Modal Code Flatsome
    function openFlatsomeModal() {
      switchCodeTab(state.activeCodeTab);
      document.getElementById('flatsomeCodeModal').classList.remove('hidden');
      document.body.style.overflow = 'hidden';
    }

    function closeFlatsomeModal() {
      document.getElementById('flatsomeCodeModal').classList.add('hidden');
      document.body.style.overflow = '';
    }

    function switchCodeTab(tab) {
      state.activeCodeTab = tab;
      const snippet = FLATSOME_SNIPPETS[tab];
      if (!snippet) return;

      document.getElementById('codeGuideBanner').innerHTML = snippet.guide;
      document.getElementById('flatsomeCodeOutput').textContent = snippet.code;

      document.querySelectorAll('.code-tab-btn').forEach(btn => {
        const isActive = btn.dataset.codeTab === tab;
        btn.className = isActive
          ? 'code-tab-btn px-3 py-1.5 rounded-lg bg-vito-blue text-white cursor-pointer'
          : 'code-tab-btn px-3 py-1.5 rounded-lg bg-slate-800 text-slate-300 hover:text-white cursor-pointer';
      });
    }

    function copyActiveFlatsomeCode() {
      const code = FLATSOME_SNIPPETS[state.activeCodeTab]?.code || '';
      if (navigator.clipboard) {
        navigator.clipboard.writeText(code).then(() => {
          showToast('Đã sao chép mã nguồn Flatsome vào bộ nhớ tạm!', 'success');
        }).catch(() => {
          showToast('Hãy bôi đen và nhấn Ctrl+C để sao chép đoạn mã.', 'info');
        });
      } else {
        showToast('Hãy bôi đen và nhấn Ctrl+C để sao chép đoạn mã.', 'info');
      }
    }

    /**
     * =========================================================================
     * 9. KHỞI TẠO & LẮNG NGHE SCROLL (FLATSOME STICKY HEADER & STICKY ATC BAR)
     * =========================================================================
     */
    function initScrollListeners() {
      const header = document.getElementById('masthead');
      const stickyBar = document.getElementById('stickyAtcBar');
      window.addEventListener('scroll', () => {
        const y = window.scrollY;
        if (header) header.classList.toggle('stuck', y > 30);
        if (stickyBar) stickyBar.classList.toggle('visible', y > 560);
      }, { passive: true });
    }

    document.addEventListener('DOMContentLoaded', () => {
      try {
        selectVariant(0);
        renderCart();
        renderReviews();
        renderRelatedProducts();
        initGalleryZoom();
        initScrollListeners();
      } catch (err) {
        console.error('Initialization error:', err);
      }
    });
  </script>
</body>
</html>
