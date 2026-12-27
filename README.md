<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH TM & DV QUẢNG CÁO KHÁNH NGUYÊN | Thi Công Bảng Hiệu Đà Nẵng</title>
    <meta name="description" content="CÔNG TY TNHH THƯƠNG MẠI VÀ DỊCH VỤ QUẢNG CÁO KHÁNH NGUYÊN - Chuyên thiết kế, thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn, LED ma trận, mặt dựng Alu tại Đà Nẵng. Hotline: 0969.894.498">

    <!-- Meta Open Graph & Thumbnail khi chia sẻ link trang web (sử dụng Logo công ty) -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://quangcaokhanhnguyen.com/">
    <meta property="og:site_name" content="Quảng Cáo Khánh Nguyên">
    <meta property="og:title" content="CÔNG TY TNHH TM & DV QUẢNG CÁO KHÁNH NGUYÊN - quangcaokhanhnguyen.com">
    <meta property="og:description" content="Thiết kế & thi công bảng hiệu quảng cáo, chữ nổi Mica - Inox, hộp đèn, đèn LED, mặt dựng Alu chuyên nghiệp tại Đường ĐT609, thôn Vĩnh Phước, Xã Hà Nha, TP Đà Nẵng. SĐT: 0969.894.498">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1Yn7rQaGHYjdCjQQGDauYAAF_E0PmiCnW=w1200">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Quảng Cáo Khánh Nguyên - Thi Công Bảng Hiệu Quảng Cáo Đà Nẵng">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1Yn7rQaGHYjdCjQQGDauYAAF_E0PmiCnW=w1200">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1Yn7rQaGHYjdCjQQGDauYAAF_E0PmiCnW=w256">

    <!-- Font Inter hỗ trợ tiếng Việt sắc nét -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình màu sắc đồng bộ theo tông màu thương hiệu & Flatsome -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#0B3C6F',     /* Xanh dương đậm nhận diện thương hiệu */
                            dark: '#07284B',        /* Xanh đậm footer / hover */
                            accent: '#D9232E',      /* Đỏ nổi bật cho giá khuyến mãi & nút chính */
                            accentDark: '#B71C25',
                            gold: '#E5A910',        /* Vàng điểm nhấn */
                            light: '#F5F7FA',       /* Nền xám nhạt chuẩn Flatsome */
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Biến CSS để dễ dàng đổi màu đồng bộ khi dựng lại trên Flatsome */
        :root {
            --brand-primary: #0B3C6F;
            --brand-accent: #D9232E;
            --brand-gold: #E5A910;
            --text-main: #222222;
            --text-muted: #666666;
        }

        /* Chống tràn viền tuyệt đối và không lệch sang phải trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            margin: 0;
            padding: 0;
            font-family: 'Inter', sans-serif;
            color: var(--text-main);
            background-color: #FFFFFF;
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
        }

        /* Khung chứa chuẩn: Chiều ngang trên máy tính bằng 98% màn hình */
        .kn-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }

        @media (min-width: 1024px) {
            .kn-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Tiêu đề Section chuẩn Flatsome UX Builder (Đường kẻ 2 bên) */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 14px;
            margin-bottom: 20px;
        }
        .flatsome-section-title b {
            display: block;
            flex: 1;
            height: 2px;
            background-color: #E2E8F0;
        }
        .flatsome-section-title span {
            font-size: 16px;
            font-weight: 700;
            text-transform: uppercase;
            color: var(--brand-primary);
            letter-spacing: 0.03em;
            text-align: center;
            padding: 4px 12px;
            border: 2px solid var(--brand-primary);
            border-radius: 6px;
            background: #FFFFFF;
        }
        @media (min-width: 768px) {
            .flatsome-section-title span {
                font-size: 18px;
                padding: 5px 18px;
            }
        }

        /* Tỷ lệ khung Banner: Điện thoại 300x250 px, Máy tính 1920x1000 px */
        .banner-stage {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            overflow: hidden;
            background-color: #07284B;
        }

        @media (min-width: 768px) {
            .banner-stage {
                aspect-ratio: 1920 / 1000;
            }
        }

        .banner-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        .banner-slide {
            min-width: 100%;
            width: 100%;
            height: 100%;
            position: relative;
            flex-shrink: 0;
            overflow: hidden;
        }

        /* Menu dropdown mượt mà trên máy tính */
        .nav-item-has-dropdown {
            position: relative;
        }
        .nav-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }
        .nav-item-has-dropdown:hover > .nav-dropdown,
        .nav-item-has-dropdown:focus-within > .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Thẻ sản phẩm chuẩn Flatsome */
        .flatsome-product-card {
            background: #FFFFFF;
            border: 1px solid #EAECEF;
            border-radius: 8px;
            overflow: hidden;
            transition: box-shadow 0.25s ease, transform 0.25s ease;
            display: flex;
            flex-direction: column;
            height: 100%;
        }
        .flatsome-product-card:hover {
            box-shadow: 0 8px 24px rgba(11, 60, 111, 0.10);
            transform: translateY(-2px);
        }

        /* Ảnh sản phẩm tỉ lệ vuông 1:1 gọn đẹp chuẩn Flatsome */
        .product-thumb-wrap {
            position: relative;
            width: 100%;
            aspect-ratio: 1 / 1;
            overflow: hidden;
            background-color: #F3F5F8;
        }
        .product-thumb-wrap img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.4s ease;
        }
        .flatsome-product-card:hover .product-thumb-wrap img {
            transform: scale(1.05);
        }

        /* Huy hiệu % giảm giá chuẩn Flatsome ở góc trái bên trên */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            background-color: var(--brand-accent);
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(217, 35, 46, 0.35);
            line-height: 1;
        }
        @media (min-width: 768px) {
            .flatsome-sale-badge {
                top: 10px;
                left: 10px;
                width: 42px;
                height: 42px;
                font-size: 12px;
            }
        }

        /* Hiệu ứng rung nhẹ cho cụm nút liên hệ nổi */
        @keyframes pulseRing {
            0% { transform: scale(1); opacity: 0.7; }
            100% { transform: scale(1.45); opacity: 0; }
        }
        .contact-pulse::before {
            content: '';
            position: absolute;
            inset: 0;
            border-radius: 9999px;
            background: inherit;
            z-index: -1;
            animation: pulseRing 1.9s infinite;
        }

        /* Ẩn thanh cuộn phụ nhưng vẫn cho cuộn mượt nếu cần */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-white text-gray-800 antialiased">

    <!-- ==================== HEADER CHUẨN FLATSOME (2 HÀNG: TRÊN LOGO + TÌM KIẾM + GIỎ HÀNG; DƯỚI DANH MỤC) ==================== -->
    <header id="site-header" class="sticky top-0 z-40 bg-white shadow-sm border-b border-gray-200 w-full">

        <!-- HÀNG TRÊN: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (Không có nút gọi ngay tránh tràn viền) -->
        <div class="kn-container py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 sm:gap-4">

                <!-- Nút Menu Mobile (chỉ hiện trên màn hình nhỏ) -->
                <button id="mobile-menu-btn" type="button" aria-label="Mở danh mục"
                    class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-gray-200 text-brand-primary hover:bg-gray-100 shrink-0">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                </button>

                <!-- Logo Công Ty (chỉnh gọn nhỏ lại) -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group" title="Quảng Cáo Khánh Nguyên">
                    <img src="https://lh3.googleusercontent.com/d/1Yn7rQaGHYjdCjQQGDauYAAF_E0PmiCnW=w400"
                         alt="Logo Quảng Cáo Khánh Nguyên"
                         data-drive-id="1Yn7rQaGHYjdCjQQGDauYAAF_E0PmiCnW"
                         onerror="handleImgError(this, '1Yn7rQaGHYjdCjQQGDauYAAF_E0PmiCnW', 'KHANH NGUYEN')"
                         class="h-9 sm:h-11 md:h-12 w-auto max-w-[130px] sm:max-w-[165px] object-contain rounded">
                    <div class="hidden xl:flex flex-col leading-tight">
                        <span class="text-[13px] font-extrabold text-brand-primary tracking-tight">QUẢNG CÁO KHÁNH NGUYÊN</span>
                        <span class="text-[10.5px] font-medium text-gray-500">quangcaokhanhnguyen.com</span>
                    </div>
                </a>

                <!-- Ô Tìm Kiếm Sản Phẩm (Flatsome Search Bar) -->
                <form id="header-search-form" class="flex-1 max-w-xl mx-1 sm:mx-3" onsubmit="handleSearchSubmit(event)">
                    <div class="relative flex items-center w-full">
                        <input id="header-search-input" type="text"
                               placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn..."
                               class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition">
                        <button type="submit" aria-label="Tìm kiếm"
                                class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 flex items-center justify-center rounded-full bg-brand-primary text-white hover:bg-brand-dark transition">
                            <svg class="w-3.5 h-3.5 sm:w-4 sm:h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M10.5 18a7.5 7.5 0 100-15 7.5 7.5 0 000 15z"/>
                            </svg>
                        </button>
                    </div>
                </form>

                <!-- Nút Giỏ Hàng / Dự Toán Báo Giá -->
                <button id="cart-open-btn" type="button" onclick="toggleCartDrawer(true)"
                        class="relative flex items-center gap-1.5 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-full border border-brand-primary/20 bg-brand-light hover:bg-brand-primary hover:text-white text-brand-primary transition shrink-0">
                    <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
                    </svg>
                    <span class="hidden sm:inline text-xs font-semibold whitespace-nowrap">Giỏ hàng</span>
                    <span id="cart-count-badge"
                          class="inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 text-[10px] font-bold bg-brand-accent text-white rounded-full">0</span>
                </button>
            </div>
        </div>

        <!-- HÀNG DƯỚI: Thanh Danh Mục Chính (Máy tính viết liền 1 hàng gọn đẹp, không xuống dòng tên danh mục) -->
        <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-primary text-white border-t border-white/10">
            <div class="kn-container">
                <ul class="flex items-center justify-center flex-wrap gap-x-1 xl:gap-x-3 py-0.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide">
                    <li>
                        <a href="#trang-chu" class="block px-2.5 xl:px-3.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">
                            TRANG CHỦ
                        </a>
                    </li>
                    <li>
                        <a href="#gioi-thieu" class="block px-2.5 xl:px-3.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">
                            GIỚI THIỆU
                        </a>
                    </li>

                    <!-- Dropdown Dịch vụ / Loại bảng hiệu -->
                    <li class="nav-item-has-dropdown">
                        <a href="#dich-vu" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">
                            <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </a>
                        <!-- Mega Menu gọn gàng cho 5 nhóm dịch vụ -->
                        <div class="nav-dropdown absolute left-1/2 -translate-x-1/2 top-full pt-1 w-[820px] xl:w-[940px] max-w-[94vw] z-50">
                            <div class="bg-white text-gray-800 rounded-lg shadow-xl border border-gray-200 p-4 grid grid-cols-3 gap-4 normal-case font-normal">
                                <div>
                                    <a href="#nhom-chu-noi" class="block text-xs font-bold uppercase text-brand-primary border-b border-gray-100 pb-1.5 mb-2 hover:text-brand-accent">Bảng hiệu chữ nổi</a>
                                    <ul class="space-y-1.5 text-[12.5px] text-gray-600">
                                        <li><a href="#nhom-chu-noi" class="hover:text-brand-accent block">Chữ nổi Mica (có đèn / không đèn)</a></li>
                                        <li><a href="#nhom-chu-noi" class="hover:text-brand-accent block">Chữ nổi Inox (vàng gương, trắng xước, đồng...)</a></li>
                                        <li><a href="#nhom-chu-noi" class="hover:text-brand-accent block">Chữ nổi Tôn sơn tĩnh điện</a></li>
                                        <li><a href="#nhom-chu-noi" class="hover:text-brand-accent block">Chữ nổi Alu</a></li>
                                    </ul>
                                    <a href="#nhom-hop-den" class="block text-xs font-bold uppercase text-brand-primary border-b border-gray-100 pb-1.5 mt-4 mb-2 hover:text-brand-accent">Bảng hiệu hộp đèn</a>
                                    <ul class="space-y-1.5 text-[12.5px] text-gray-600">
                                        <li><a href="#nhom-hop-den" class="hover:text-brand-accent block">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                                        <li><a href="#nhom-hop-den" class="hover:text-brand-accent block">Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                                        <li><a href="#nhom-hop-den" class="hover:text-brand-accent block">Hộp đèn siêu mỏng (tranh điện)</a></li>
                                        <li><a href="#nhom-hop-den" class="hover:text-brand-accent block">Hộp đèn LED vẫy</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#nhom-led" class="block text-xs font-bold uppercase text-brand-primary border-b border-gray-100 pb-1.5 mb-2 hover:text-brand-accent">Bảng hiệu đèn LED &amp; Điện tử</a>
                                    <ul class="space-y-1.5 text-[12.5px] text-gray-600">
                                        <li><a href="#nhom-led" class="hover:text-brand-accent block">Bảng hiệu LED ma trận (chạy chữ)</a></li>
                                        <li><a href="#nhom-led" class="hover:text-brand-accent block">Đèn LED Neon Sign (uốn chữ nghệ thuật)</a></li>
                                        <li><a href="#nhom-led" class="hover:text-brand-accent block">Màn hình LED quảng cáo</a></li>
                                    </ul>
                                    <a href="#nhom-mat-dung" class="block text-xs font-bold uppercase text-brand-primary border-b border-gray-100 pb-1.5 mt-4 mb-2 hover:text-brand-accent">Mặt dựng &amp; Trang trí nội ngoại thất</a>
                                    <ul class="space-y-1.5 text-[12.5px] text-gray-600">
                                        <li><a href="#nhom-mat-dung" class="hover:text-brand-accent block">Ốp mặt dựng Alu (Aluminium)</a></li>
                                        <li><a href="#nhom-mat-dung" class="hover:text-brand-accent block">Vách ngăn CNC / Cắt khắc Laser</a></li>
                                        <li><a href="#nhom-mat-dung" class="hover:text-brand-accent block">Tranh dán tường, decal kính văn phòng</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#nhom-nganh-nghe" class="block text-xs font-bold uppercase text-brand-primary border-b border-gray-100 pb-1.5 mb-2 hover:text-brand-accent">Dịch vụ theo ngành nghề</a>
                                    <ul class="space-y-1.5 text-[12.5px] text-gray-600">
                                        <li><a href="#nhom-nganh-nghe" class="hover:text-brand-accent block">Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                                        <li><a href="#nhom-nganh-nghe" class="hover:text-brand-accent block">Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                                        <li><a href="#nhom-nganh-nghe" class="hover:text-brand-accent block">Bảng hiệu Shop thời trang / Showroom</a></li>
                                        <li><a href="#nhom-nganh-nghe" class="hover:text-brand-accent block">Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </li>

                    <!-- Dropdown Dự án đã làm -->
                    <li class="nav-item-has-dropdown">
                        <a href="#du-an" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">
                            <span>DỰ ÁN ĐÃ LÀM</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full pt-1 w-64 z-50">
                            <ul class="bg-white text-gray-800 rounded-lg shadow-xl border border-gray-200 py-2 text-[12.5px] normal-case font-medium">
                                <li><a href="#du-an" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Bảng hiệu mặt tiền / Mặt dựng Alu</a></li>
                                <li><a href="#du-an" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Hộp đèn / LED vẫy</a></li>
                                <li><a href="#du-an" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Backdrop lễ tân / Văn phòng</a></li>
                                <li><a href="#du-an" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Chữ nổi nghệ thuật / Neon Sign</a></li>
                            </ul>
                        </div>
                    </li>

                    <li>
                        <a href="#bang-gia" class="block px-2.5 xl:px-3.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">
                            BẢNG GIÁ
                        </a>
                    </li>
                    <li>
                        <a href="#tin-tuc" class="block px-2.5 xl:px-3.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">
                            TIN TỨC
                        </a>
                    </li>
                    <li>
                        <a href="#lien-he" class="block px-2.5 xl:px-3.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">
                            LIÊN HỆ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh Danh Mục Nhanh cho Điện Thoại (gọn gàng, chạm mượt, không tràn viền trang) -->
        <div class="lg:hidden bg-brand-primary text-white border-t border-white/10">
            <div class="flex items-center gap-1 overflow-x-auto no-scrollbar px-2 py-1.5 text-[11px] font-semibold uppercase">
                <a href="#trang-chu" class="px-2.5 py-1 rounded whitespace-nowrap hover:bg-white/15">Trang chủ</a>
                <a href="#gioi-thieu" class="px-2.5 py-1 rounded whitespace-nowrap hover:bg-white/15">Giới thiệu</a>
                <a href="#dich-vu" class="px-2.5 py-1 rounded whitespace-nowrap hover:bg-white/15">Dịch vụ / Bảng hiệu</a>
                <a href="#du-an" class="px-2.5 py-1 rounded whitespace-nowrap hover:bg-white/15">Dự án đã làm</a>
                <a href="#bang-gia" class="px-2.5 py-1 rounded whitespace-nowrap hover:bg-white/15">Bảng giá</a>
                <a href="#tin-tuc" class="px-2.5 py-1 rounded whitespace-nowrap hover:bg-white/15">Tin tức</a>
                <a href="#lien-he" class="px-2.5 py-1 rounded whitespace-nowrap hover:bg-white/15">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== DRAWER MENU TRÊN ĐIỆN THOẠI ==================== -->
    <div id="mobile-drawer-overlay" onclick="toggleMobileMenu(false)"
         class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity"></div>
    <aside id="mobile-drawer"
           class="fixed top-0 left-0 h-full w-[290px] max-w-[85vw] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
            <span class="text-xs font-bold uppercase tracking-wide">Danh mục trang web</span>
            <button type="button" onclick="toggleMobileMenu(false)" aria-label="Đóng menu"
                    class="w-8 h-8 flex items-center justify-center rounded-full hover:bg-white/15">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto divide-y divide-gray-100 text-sm">
            <a href="#trang-chu" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">TRANG CHỦ</a>
            <a href="#gioi-thieu" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">GIỚI THIỆU</a>

            <!-- Accordion Dịch vụ -->
            <div>
                <button type="button" onclick="toggleAccordion('acc-dich-vu')"
                        class="w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light text-left">
                    <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                    <svg class="w-4 h-4 text-gray-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                    </svg>
                </button>
                <div id="acc-dich-vu" class="hidden bg-gray-50 px-4 py-2 space-y-2 text-xs text-gray-700">
                    <a href="#nhom-chu-noi" onclick="toggleMobileMenu(false)" class="block py-1 font-semibold text-brand-primary">• Bảng hiệu chữ nổi</a>
                    <a href="#nhom-hop-den" onclick="toggleMobileMenu(false)" class="block py-1 font-semibold text-brand-primary">• Bảng hiệu hộp đèn</a>
                    <a href="#nhom-led" onclick="toggleMobileMenu(false)" class="block py-1 font-semibold text-brand-primary">• Bảng hiệu đèn LED &amp; Điện tử</a>
                    <a href="#nhom-mat-dung" onclick="toggleMobileMenu(false)" class="block py-1 font-semibold text-brand-primary">• Mặt dựng &amp; Trang trí nội ngoại thất</a>
                    <a href="#nhom-nganh-nghe" onclick="toggleMobileMenu(false)" class="block py-1 font-semibold text-brand-primary">• Dịch vụ theo ngành nghề</a>
                </div>
            </div>

            <!-- Accordion Dự án -->
            <div>
                <button type="button" onclick="toggleAccordion('acc-du-an')"
                        class="w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light text-left">
                    <span>DỰ ÁN ĐÃ LÀM</span>
                    <svg class="w-4 h-4 text-gray-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                    </svg>
                </button>
                <div id="acc-du-an" class="hidden bg-gray-50 px-4 py-2 space-y-2 text-xs text-gray-700">
                    <a href="#du-an" onclick="toggleMobileMenu(false)" class="block py-1">• Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                    <a href="#du-an" onclick="toggleMobileMenu(false)" class="block py-1">• Hộp đèn / LED vẫy</a>
                    <a href="#du-an" onclick="toggleMobileMenu(false)" class="block py-1">• Backdrop lễ tân / Văn phòng</a>
                    <a href="#du-an" onclick="toggleMobileMenu(false)" class="block py-1">• Chữ nổi nghệ thuật / Neon Sign</a>
                </div>
            </div>

            <a href="#bang-gia" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">BẢNG GIÁ</a>
            <a href="#tin-tuc" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">TIN TỨC</a>
            <a href="#lien-he" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">LIÊN HỆ</a>
        </div>
        <div class="p-4 bg-brand-light border-t border-gray-200 text-xs text-gray-600 space-y-1">
            <p class="font-bold text-brand-primary">QUẢNG CÁO KHÁNH NGUYÊN</p>
            <p>Hotline: <a href="tel:0969894498" class="font-semibold text-brand-accent">0969.894.498</a></p>
            <p>Đường ĐT609, thôn Vĩnh Phước, Xã Hà Nha, TP Đà Nẵng</p>
        </div>
    </aside>

    <!-- ==================== MAIN CONTENT ==================== -->
    <main id="trang-chu" class="w-full">

        <!-- ==================== 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY) ==================== -->
        <!-- Kích thước tỷ lệ chuẩn: Máy tính 1920x1000 px | Điện thoại 300x250 px, chữ nổi bật và cách xa viền -->
        <section class="w-full bg-gray-100">
            <div class="kn-container py-2 md:py-3">
                <div class="banner-stage rounded-xl shadow-md" id="hero-banner-slider"
                     onmouseenter="pauseBannerAuto()" onmouseleave="startBannerAuto()">
                    <div class="banner-track" id="banner-track">

                        <!-- BANNER 1 -->
                        <div class="banner-slide">
                            <!-- Ảnh nền thực tế mờ nhẹ nằm trọn trong khung banner -->
                            <img src="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut=w1600"
                                 alt="Thi công bảng hiệu chữ nổi Quảng Cáo Khánh Nguyên"
                                 onerror="handleImgError(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'QUANG CAO KHANH NGUYEN')"
                                 class="absolute inset-0 w-full h-full object-cover object-center">
                            <!-- Lớp phủ gradient đảm bảo chữ luôn nổi bật trên mọi màn hình -->
                            <div class="absolute inset-0 bg-gradient-to-r from-[#061D38]/92 via-[#0B3C6F]/82 to-[#07284B]/65"></div>

                            <!-- Vùng nội dung an toàn cách xa 4 viền banner (đảm bảo không bao giờ mất chữ trên mobile & desktop) -->
                            <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 sm:py-10 md:px-20 md:py-14 lg:px-28 lg:py-16">
                                <div class="w-full grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-10">
                                    <!-- Khối chữ nổi bật -->
                                    <div class="md:col-span-7 text-white space-y-2 sm:space-y-3 md:space-y-5">
                                        <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold drop-shadow">
                                            CÔNG TY TNHH TM &amp; DV QUẢNG CÁO KHÁNH NGUYÊN
                                        </p>
                                        <h1 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight drop-shadow-md">
                                            THIẾT KẾ &amp; THI CÔNG BẢNG HIỆU QUẢNG CÁO CHUYÊN NGHIỆP
                                        </h1>
                                        <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-blue-100 leading-snug max-w-2xl">
                                            Chữ nổi Mica – Inox 304, Mặt dựng Alu, Hộp đèn LED hiện đại. Khảo sát tận nơi tại Đà Nẵng, thi công sắc nét, bảo hành dài lâu.
                                        </p>
                                        <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                            <a href="#bao-gia-form"
                                               class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white font-bold text-[11px] sm:text-xs md:text-sm shadow-lg transition">
                                                Nhận Báo Giá Ngay
                                            </a>
                                            <a href="#dich-vu"
                                               class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/50 text-white font-semibold text-[11px] sm:text-xs md:text-sm transition">
                                                Xem Các Mẫu Bảng Hiệu
                                            </a>
                                        </div>
                                    </div>
                                    <!-- Khung hình minh họa nằm trọn trong banner trên máy tính -->
                                    <div class="hidden md:flex md:col-span-5 justify-end">
                                        <div class="w-full max-w-[440px] aspect-[4/3] rounded-xl overflow-hidden border-4 border-white/25 shadow-2xl bg-brand-dark">
                                            <img src="https://lh3.googleusercontent.com/d/1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy=w1000"
                                                 alt="Chữ nổi inox vàng đồng 304"
                                                 onerror="handleImgError(this, '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy', 'CHU NOI INOX 304')"
                                                 class="w-full h-full object-cover">
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- BANNER 2 -->
                        <div class="banner-slide">
                            <img src="https://lh3.googleusercontent.com/d/1USMMiH87hI6eHzomjhOg3mscwjYdpV3t=w1600"
                                 alt="Thi công đèn LED và hộp đèn Quảng Cáo Khánh Nguyên"
                                 onerror="handleImgError(this, '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t', 'DEN LED & HOP DEN')"
                                 class="absolute inset-0 w-full h-full object-cover object-center">
                            <div class="absolute inset-0 bg-gradient-to-r from-[#1A0D12]/90 via-[#7F141B]/80 to-[#0B3C6F]/75"></div>

                            <!-- Vùng nội dung an toàn cách xa 4 viền banner -->
                            <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 sm:py-10 md:px-20 md:py-14 lg:px-28 lg:py-16">
                                <div class="w-full grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-10">
                                    <div class="md:col-span-7 text-white space-y-2 sm:space-y-3 md:space-y-5">
                                        <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold drop-shadow">
                                            GIẢI PHÁP QUẢNG CÁO NỔI BẬT NGÀY &amp; ĐÊM
                                        </p>
                                        <h2 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight drop-shadow-md">
                                            HỘP ĐÈN HÚT NỔI – ĐÈN LED MA TRẬN – NEON SIGN NGHỆ THUẬT
                                        </h2>
                                        <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-gray-100 leading-snug max-w-2xl">
                                            Đồng hành cùng Spa, Quán Cafe, Showroom, Văn phòng, Nhà xưởng nâng tầm nhận diện. Trực tiếp sản xuất tại xưởng, tối ưu chi phí.
                                        </p>
                                        <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                            <a href="#du-an"
                                               class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-gold hover:bg-yellow-500 text-brand-dark font-bold text-[11px] sm:text-xs md:text-sm shadow-lg transition">
                                                Xem Dự Án Đã Làm
                                            </a>
                                            <a href="#bang-gia"
                                               class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/50 text-white font-semibold text-[11px] sm:text-xs md:text-sm transition">
                                                Xem Bảng Giá
                                            </a>
                                        </div>
                                    </div>
                                    <div class="hidden md:flex md:col-span-5 justify-end">
                                        <div class="w-full max-w-[440px] aspect-[4/3] rounded-xl overflow-hidden border-4 border-white/25 shadow-2xl bg-brand-dark">
                                            <img src="https://lh3.googleusercontent.com/d/1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z=w1000"
                                                 alt="Thi công đèn Neon Sign LED"
                                                 onerror="handleImgError(this, '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z', 'NEON SIGN LED')"
                                                 class="w-full h-full object-cover">
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>

                    <!-- Nút điều hướng Trái / Phải đặt sát mép gọn gàng -->
                    <button type="button" onclick="prevBanner()" aria-label="Banner trước"
                            class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                        <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/>
                        </svg>
                    </button>
                    <button type="button" onclick="nextBanner()" aria-label="Banner sau"
                            class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                        <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
                        </svg>
                    </button>

                    <!-- Chấm chỉ báo vị trí slide -->
                    <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                        <button type="button" onclick="goToBanner(0)" id="dot-0" aria-label="Banner 1"
                                class="w-6 h-2 rounded-full bg-brand-gold transition-all"></button>
                        <button type="button" onclick="goToBanner(1)" id="dot-1" aria-label="Banner 2"
                                class="w-2.5 h-2 rounded-full bg-white/60 transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== THANH DANH MỤC NHỎ GỌN Ở TRANG CHỦ ==================== -->
        <section class="w-full bg-white border-b border-gray-100 py-3">
            <div class="kn-container">
                <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2">
                    <button type="button" onclick="filterCategory('all')" data-cat-btn="all"
                            class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-brand-primary text-white border border-brand-primary transition">
                        Tất cả dịch vụ
                    </button>
                    <button type="button" onclick="filterCategory('chu-noi')" data-cat-btn="chu-noi"
                            class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-gray-50 text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition">
                        Bảng hiệu chữ nổi
                    </button>
                    <button type="button" onclick="filterCategory('hop-den')" data-cat-btn="hop-den"
                            class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-gray-50 text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition">
                        Bảng hiệu hộp đèn
                    </button>
                    <button type="button" onclick="filterCategory('led-dien-tu')" data-cat-btn="led-dien-tu"
                            class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-gray-50 text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition">
                        Đèn LED &amp; Điện tử
                    </button>
                    <button type="button" onclick="filterCategory('mat-dung')" data-cat-btn="mat-dung"
                            class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-gray-50 text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition">
                        Mặt dựng &amp; Nội ngoại thất
                    </button>
                    <button type="button" onclick="filterCategory('nganh-nghe')" data-cat-btn="nganh-nghe"
                            class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-gray-50 text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition">
                        Dịch vụ theo ngành nghề
                    </button>
                </div>
            </div>
        </section>

        <!-- ==================== THÔNG BÁO KẾT QUẢ TÌM KIẾM (ẩn khi không tìm kiếm) ==================== -->
        <div id="search-status-bar" class="hidden bg-blue-50 border-b border-blue-100 py-2.5">
            <div class="kn-container flex items-center justify-between gap-2 text-xs sm:text-sm">
                <span id="search-status-text" class="text-brand-primary font-medium"></span>
                <button type="button" onclick="clearSearch()" class="text-brand-accent font-semibold hover:underline whitespace-nowrap">
                    Xóa tìm kiếm
                </button>
            </div>
        </div>

        <!-- ==================== DANH MỤC SẢN PHẨM & DỊCH VỤ (CHUẨN FLATSOME: 2 CỘT MOBILE / 4 CỘT DESKTOP) ==================== -->
        <section id="dich-vu" class="w-full py-7 md:py-10 bg-white">
            <div class="kn-container space-y-9 md:space-y-12" id="product-sections-container">
                <!-- Các nhóm sản phẩm sẽ được render tự động bằng JavaScript từ dữ liệu chính xác -->
            </div>
        </section>

        <!-- ==================== GIỚI THIỆU CÔNG TY ==================== -->
        <section id="gioi-thieu" class="w-full py-8 md:py-12 bg-brand-light border-y border-gray-200">
            <div class="kn-container">
                <div class="flatsome-section-title">
                    <b></b>
                    <span>GIỚI THIỆU CÔNG TY</span>
                    <b></b>
                </div>

                <div class="bg-white rounded-xl border border-gray-200 p-4 sm:p-6 md:p-8 grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-5">
                        <div class="aspect-[4/3] w-full rounded-lg overflow-hidden border border-gray-200 bg-gray-100">
                            <img src="https://lh3.googleusercontent.com/d/1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN=w1000"
                                 alt="Thi công bảng hiệu Quảng Cáo Khánh Nguyên"
                                 onerror="handleImgError(this, '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN', 'QUANG CAO KHANH NGUYEN')"
                                 class="w-full h-full object-cover">
                        </div>
                    </div>
                    <div class="lg:col-span-7 space-y-3.5 text-sm sm:text-[15px] text-gray-700 leading-relaxed">
                        <h2 class="text-lg sm:text-xl md:text-2xl font-extrabold text-brand-primary">
                            CÔNG TY TNHH THƯƠNG MẠI VÀ DỊCH VỤ QUẢNG CÁO KHÁNH NGUYÊN
                        </h2>
                        <p>
                            Với đội ngũ kỹ thuật viên lành nghề cùng hệ thống máy gia công CNC, cắt Laser, uốn chữ tự động hiện đại,
                            <strong>Quảng Cáo Khánh Nguyên</strong> chuyên tư vấn thiết kế, sản xuất và thi công trọn gói các hạng mục bảng hiệu quảng cáo,
                            mặt dựng Alu, chữ nổi Mica – Inox, hộp đèn, đèn LED điện tử và trang trí nội ngoại thất tại Đà Nẵng cùng các khu vực lân cận.
                        </p>
                        <p>
                            Chúng tôi luôn đặt sự chỉn chu trong từng đường nét gia công, sử dụng vật tư đúng chuẩn độ dày – nguồn gốc rõ ràng,
                            đảm bảo tiến độ nhanh chóng và chế độ bảo hành minh bạch cho mọi công trình từ cửa hàng nhỏ đến chuỗi showroom, nhà xưởng.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
                            <div class="p-3 rounded-lg bg-brand-light border border-gray-200 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-brand-primary">100%</div>
                                <div class="text-[11px] sm:text-xs text-gray-600 mt-0.5">Gia công tại xưởng</div>
                            </div>
                            <div class="p-3 rounded-lg bg-brand-light border border-gray-200 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-brand-accent">Miễn phí</div>
                                <div class="text-[11px] sm:text-xs text-gray-600 mt-0.5">Khảo sát &amp; tư vấn</div>
                            </div>
                            <div class="p-3 rounded-lg bg-brand-light border border-gray-200 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-brand-primary">12–24 Tháng</div>
                                <div class="text-[11px] sm:text-xs text-gray-600 mt-0.5">Bảo hành công trình</div>
                            </div>
                            <div class="p-3 rounded-lg bg-brand-light border border-gray-200 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-brand-accent">Đúng hẹn</div>
                                <div class="text-[11px] sm:text-xs text-gray-600 mt-0.5">Thi công nhanh gọn</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== DỰ ÁN ĐÃ LÀM (4 DỰ ÁN THỰC TẾ) ==================== -->
        <section id="du-an" class="w-full py-8 md:py-12 bg-white">
            <div class="kn-container">
                <div class="flatsome-section-title">
                    <b></b>
                    <span>DỰ ÁN ĐÃ LÀM</span>
                    <b></b>
                </div>

                <!-- 2 cột trên điện thoại, 4 cột trên máy tính -->
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4" id="projects-grid">
                    <!-- Render qua JS -->
                </div>
            </div>
        </section>

        <!-- ==================== BẢNG GIÁ THAM KHẢO ==================== -->
        <section id="bang-gia" class="w-full py-8 md:py-12 bg-brand-light border-y border-gray-200">
            <div class="kn-container">
                <div class="flatsome-section-title">
                    <b></b>
                    <span>BẢNG GIÁ THI CÔNG THAM KHẢO</span>
                    <b></b>
                </div>

                <div class="bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse text-xs sm:text-sm">
                            <thead>
                                <tr class="bg-brand-primary text-white">
                                    <th class="py-3 px-3 sm:px-4 font-semibold">Hạng mục thi công</th>
                                    <th class="py-3 px-3 sm:px-4 font-semibold">Quy cách vật tư tiêu chuẩn</th>
                                    <th class="py-3 px-3 sm:px-4 font-semibold whitespace-nowrap">Đơn vị</th>
                                    <th class="py-3 px-3 sm:px-4 font-semibold whitespace-nowrap text-right">Đơn giá tham khảo</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-gray-100">
                                <tr class="hover:bg-blue-50/40">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-gray-800">Ốp mặt dựng Alu (Aluminium)</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">Tấm Alu Triều Chen / Alcorest 3mm, khung sắt mạ kẽm 25x25</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">m²</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent text-right whitespace-nowrap">580.000₫ – 850.000₫</td>
                                </tr>
                                <tr class="hover:bg-blue-50/40">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-gray-800">Chữ nổi Mica (có đèn LED)</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">Mica Đài Loan FS 3mm uốn nổi, LED Hàn Quốc siêu sáng</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">m²</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent text-right whitespace-nowrap">1.150.000₫ – 1.850.000₫</td>
                                </tr>
                                <tr class="hover:bg-blue-50/40">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-gray-800">Chữ nổi Inox 304 vàng gương / trắng xước</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">Inox 304 chống rỉ, hàn laser sắc nét, tùy chọn hắt chân LED</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">m²</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent text-right whitespace-nowrap">2.800.000₫ – 4.200.000₫</td>
                                </tr>
                                <tr class="hover:bg-blue-50/40">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-gray-800">Hộp đèn bạt Hiflex / Bạt 3M</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">Khung sắt hộp, viền V nhôm, đèn LED tuýp / module bền bỉ</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">m²</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent text-right whitespace-nowrap">520.000₫ – 1.450.000₫</td>
                                </tr>
                                <tr class="hover:bg-blue-50/40">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-gray-800">Hộp đèn Mica hút nổi (40x60cm / Tròn 60cm)</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">Mica Đài Loan hút nổi 2 mặt, khung nhôm định hình, nguồn đũa</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">Bộ</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent text-right whitespace-nowrap">950.000₫ – 1.450.000₫</td>
                                </tr>
                                <tr class="hover:bg-blue-50/40">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-gray-800">Biển LED ma trận / Đèn Neon Sign LED</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">Module P10 Full Color ngoài trời / LED Neon Silicon 12V</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">m² / mét</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent text-right whitespace-nowrap">Liên hệ báo giá</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                    <div class="px-4 py-3 bg-gray-50 border-t border-gray-200 flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs text-gray-600">
                        <span>* Giá thực tế phụ thuộc vào kích thước, vị trí lắp đặt và số lượng. Liên hệ để nhận khảo sát &amp; dự toán chính xác.</span>
                        <a href="#bao-gia-form" class="inline-flex items-center justify-center px-4 py-2 rounded-lg bg-brand-primary text-white font-semibold hover:bg-brand-dark transition whitespace-nowrap">
                            Nhận báo giá chi tiết
                        </a>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ ==================== -->
        <section id="tin-tuc" class="w-full py-8 md:py-12 bg-white">
            <div class="kn-container">
                <div class="flatsome-section-title">
                    <b></b>
                    <span>TIN TỨC &amp; KINH NGHIỆM LÀM BẢNG HIỆU</span>
                    <b></b>
                </div>

                <!-- 2 cột điện thoại, 4 cột máy tính chuẩn Flatsome Blog Posts -->
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4" id="articles-grid">
                    <!-- Render qua JS -->
                </div>
            </div>
        </section>

        <!-- ==================== FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ ==================== -->
        <section id="bao-gia-form" class="w-full py-8 md:py-12 bg-brand-light border-t border-gray-200">
            <div class="kn-container">
                <div class="flatsome-section-title">
                    <b></b>
                    <span>GỬI YÊU CẦU TƯ VẤN &amp; BÁO GIÁ NHANH</span>
                    <b></b>
                </div>

                <div class="bg-white rounded-xl border border-gray-200 shadow-sm p-4 sm:p-6 md:p-8 grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-start">
                    <!-- Thông tin hỗ trợ bên trái -->
                    <div class="lg:col-span-5 space-y-4">
                        <h3 class="text-base sm:text-lg font-bold text-brand-primary">
                            Nhận bản vẽ phác thảo &amp; báo giá trong 15 phút
                        </h3>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
                            Quý khách chỉ cần để lại thông tin loại bảng hiệu, kích thước dự kiến hoặc hình ảnh mặt bằng. Đội ngũ kỹ thuật <strong>Quảng Cáo Khánh Nguyên</strong> sẽ liên hệ tư vấn vật liệu phù hợp ngân sách nhất.
                        </p>
                        <div class="space-y-2.5 text-xs sm:text-sm text-gray-700 pt-1">
                            <div class="flex items-start gap-2.5">
                                <span class="w-7 h-7 rounded-full bg-brand-light text-brand-primary flex items-center justify-center shrink-0 mt-0.5">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
                                </span>
                                <div>
                                    <div class="text-[11px] text-gray-500">Hotline / Zalo tư vấn trực tiếp</div>
                                    <a href="tel:0969894498" class="font-bold text-brand-accent text-base">0969.894.498</a>
                                </div>
                            </div>
                            <div class="flex items-start gap-2.5">
                                <span class="w-7 h-7 rounded-full bg-brand-light text-brand-primary flex items-center justify-center shrink-0 mt-0.5">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                                </span>
                                <div>
                                    <div class="text-[11px] text-gray-500">Địa chỉ xưởng &amp; văn phòng</div>
                                    <div class="font-medium text-gray-800">Đường ĐT609, thôn Vĩnh Phước, Xã Hà Nha, TP Đà Nẵng</div>
                                </div>
                            </div>
                            <div class="flex items-start gap-2.5">
                                <span class="w-7 h-7 rounded-full bg-brand-light text-brand-primary flex items-center justify-center shrink-0 mt-0.5">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9"/></svg>
                                </span>
                                <div>
                                    <div class="text-[11px] text-gray-500">Website chính thức</div>
                                    <div class="font-medium text-brand-primary">quangcaokhanhnguyen.com</div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Form điền yêu cầu -->
                    <form id="quote-form" onsubmit="handleQuoteSubmit(event)" class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                        <div>
                            <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                            <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn"
                                   class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                        </div>
                        <div>
                            <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                            <input id="q-phone" type="tel" required placeholder="Ví dụ: 0969.894.498"
                                   class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                        </div>
                        <div>
                            <label for="q-service" class="block text-xs font-semibold text-gray-700 mb-1">Loại bảng hiệu quan tâm</label>
                            <select id="q-service"
                                    class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                <option value="Bảng hiệu chữ nổi (Mica / Inox / Tôn / Alu)">Bảng hiệu chữ nổi (Mica / Inox / Tôn / Alu)</option>
                                <option value="Bảng hiệu hộp đèn (Hiflex / Mica hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)</option>
                                <option value="Bảng hiệu đèn LED & Điện tử (Ma trận / Neon Sign / Màn hình LED)">Bảng hiệu đèn LED &amp; Điện tử (Ma trận / Neon / Màn hình LED)</option>
                                <option value="Mặt dựng Alu & Trang trí nội ngoại thất (CNC / Tranh 3D)">Mặt dựng Alu &amp; Trang trí nội ngoại thất (CNC / Tranh 3D)</option>
                                <option value="Bảng hiệu theo ngành nghề (Spa / Cafe / Shop / Công ty)">Bảng hiệu theo ngành nghề (Spa / Cafe / Shop / Công ty)</option>
                            </select>
                        </div>
                        <div>
                            <label for="q-size" class="block text-xs font-semibold text-gray-700 mb-1">Kích thước dự kiến (nếu có)</label>
                            <input id="q-size" type="text" placeholder="Ví dụ: Ngang 4m x Cao 1.2m"
                                   class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                        </div>
                        <div class="sm:col-span-2">
                            <label for="q-note" class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu chi tiết</label>
                            <textarea id="q-note" rows="3" placeholder="Mô tả địa chỉ lắp đặt, yêu cầu ánh sáng, màu sắc hoặc thời gian cần hoàn thiện..."
                                      class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                        </div>
                        <div class="sm:col-span-2 flex flex-col sm:flex-row sm:items-center justify-between gap-3 pt-1">
                            <button type="submit"
                                    class="w-full sm:w-auto px-7 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white font-bold text-sm shadow transition">
                                Gửi Yêu Cầu Báo Giá
                            </button>
                            <span id="quote-form-feedback" class="text-xs font-medium text-green-700 hidden"></span>
                        </div>
                    </form>
                </div>
            </div>
        </section>

        <!-- ==================== BẢN ĐỒ GOOGLE MAP & FANPAGE NGAY NGOÀI TRANG CHỦ ==================== -->
        <section id="lien-he" class="w-full py-8 md:py-12 bg-white border-t border-gray-200">
            <div class="kn-container">
                <div class="flatsome-section-title">
                    <b></b>
                    <span>BẢN ĐỒ CHỈ ĐƯỜNG &amp; FANPAGE CHÍNH THỨC</span>
                    <b></b>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">

                    <!-- Cột trái: Google Maps nhúng trực tiếp ra ngoài trang chủ -->
                    <div class="lg:col-span-7 bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden flex flex-col">
                        <div class="px-4 py-3 bg-brand-light border-b border-gray-200 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <svg class="w-4 h-4 text-brand-accent shrink-0" fill="currentColor" viewBox="0 0 24 24">
                                    <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5A2.5 2.5 0 1112 6.5a2.5 2.5 0 010 5z"/>
                                </svg>
                                <span class="text-xs sm:text-sm font-bold text-brand-primary">Bản đồ Google Maps – Quảng Cáo Khánh Nguyên</span>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=%C4%90%C6%B0%E1%BB%9Dng+%C4%90T609%2C+th%C3%B4n+V%C4%A9nh+Ph%C6%B0%E1%BB%9Bc%2C+X%C3%A3+H%C3%A0+Nha%2C+TP+%C4%90%C3%A0+N%E1%BA%B5ng"
                               target="_blank" rel="noopener noreferrer"
                               class="text-[11px] sm:text-xs font-semibold text-brand-accent hover:underline whitespace-nowrap">
                                Mở bản đồ lớn →
                            </a>
                        </div>
                        <div class="w-full flex-1 min-h-[280px] sm:min-h-[340px] bg-gray-100">
                            <iframe
                                title="Bản đồ Đường ĐT609, thôn Vĩnh Phước, Xã Hà Nha, TP Đà Nẵng"
                                src="https://maps.google.com/maps?q=%C4%90%C6%B0%E1%BB%9Dng%20%C4%90T609,%20th%C3%B4n%20V%C4%A9nh%20Ph%C6%B0%E1%BB%9Bc,%20X%C3%A3%20H%C3%A0%20Nha,%20TP%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=14&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full min-h-[280px] sm:min-h-[340px] border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                                allowfullscreen>
                            </iframe>
                        </div>
                        <div class="px-4 py-2.5 bg-gray-50 border-t border-gray-200 text-xs text-gray-600">
                            <strong>Địa chỉ:</strong> Đường ĐT609, thôn Vĩnh Phước, Xã Hà Nha, TP Đà Nẵng
                        </div>
                    </div>

                    <!-- Cột phải: Khung Fanpage Facebook ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden flex flex-col">
                        <div class="px-4 py-3 bg-[#1877F2] text-white flex items-center justify-between">
                            <div class="flex items-center gap-2">
                                <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
                                    <path d="M22.675 0h-21.35C.597 0 0 .597 0 1.326v21.348C0 23.403.597 24 1.326 24h11.495v-9.294H9.691v-3.622h3.13V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116C23.403 24 24 23.403 24 22.674V1.326C24 .597 23.403 0 22.675 0z"/>
                                </svg>
                                <span class="text-xs sm:text-sm font-bold">Fanpage Facebook Chính Thức</span>
                            </div>
                            <span class="text-[11px] bg-white/20 px-2 py-0.5 rounded">Trực tuyến</span>
                        </div>

                        <!-- Ảnh bìa Fanpage + Avatar Logo -->
                        <div class="relative h-36 sm:h-40 bg-brand-dark overflow-hidden">
                            <img src="https://lh3.googleusercontent.com/d/1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc=w900"
                                 alt="Ảnh bìa Fanpage Quảng Cáo Khánh Nguyên"
                                 onerror="handleImgError(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'FANPAGE KHANH NGUYEN')"
                                 class="w-full h-full object-cover opacity-80">
                            <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
                            <div class="absolute bottom-3 left-3 right-3 flex items-end gap-3">
                                <div class="w-14 h-14 rounded-lg bg-white p-1 shadow border border-gray-200 shrink-0 flex items-center justify-center">
                                    <img src="https://lh3.googleusercontent.com/d/1Yn7rQaGHYjdCjQQGDauYAAF_E0PmiCnW=w256"
                                         alt="Avatar Fanpage Quảng Cáo Khánh Nguyên"
                                         onerror="handleImgError(this, '1Yn7rQaGHYjdCjQQGDauYAAF_E0PmiCnW', 'KN')"
                                         class="w-full h-full object-contain">
                                </div>
                                <div class="text-white min-w-0">
                                    <div class="text-sm sm:text-base font-bold leading-tight truncate">Quảng Cáo Khánh Nguyên</div>
                                    <div class="text-[11px] text-gray-200">Thi công bảng hiệu quảng cáo Đà Nẵng</div>
                                </div>
                            </div>
                        </div>

                        <!-- Nội dung cập nhật mới trên Fanpage -->
                        <div class="p-4 flex-1 flex flex-col justify-between gap-4">
                            <div class="space-y-3">
                                <div class="flex items-center gap-2">
                                    <a href="https://www.facebook.com/search/top?q=Qu%E1%BA%A3ng%20C%C3%A1o%20Kh%C3%A1nh%20Nguy%C3%AAn%20%C4%90%C3%A0%20N%E1%BA%B5ng"
                                       target="_blank" rel="noopener noreferrer"
                                       class="flex-1 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold text-center transition">
                                        Theo dõi Fanpage
                                    </a>
                                    <a href="https://zalo.me/0969894498"
                                       target="_blank" rel="noopener noreferrer"
                                       class="flex-1 py-2 px-3 rounded-lg bg-gray-100 hover:bg-gray-200 text-gray-800 text-xs font-bold text-center transition">
                                        Nhắn tin tư vấn
                                    </a>
                                </div>

                                <div class="p-3 rounded-lg bg-brand-light border border-gray-200 text-xs text-gray-700 space-y-1.5">
                                    <div class="font-semibold text-brand-primary">Cập nhật công trình thi công mỗi ngày</div>
                                    <p class="leading-relaxed">
                                        Theo dõi Fanpage để xem hình ảnh bàn giao thực tế các công trình chữ nổi Mica, Inox 304, hộp đèn hút nổi, bảng hiệu Spa, Cafe, Showroom tại Đà Nẵng.
                                    </p>
                                    <div class="grid grid-cols-3 gap-1.5 pt-1">
                                        <img src="https://lh3.googleusercontent.com/d/1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6=w300" alt="Công trình 1"
                                             onerror="handleImgError(this, '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6', 'DU AN 1')"
                                             class="w-full aspect-square object-cover rounded">
                                        <img src="https://lh3.googleusercontent.com/d/1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb=w300" alt="Công trình 2"
                                             onerror="handleImgError(this, '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb', 'DU AN 2')"
                                             class="w-full aspect-square object-cover rounded">
                                        <img src="https://lh3.googleusercontent.com/d/1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e=w300" alt="Công trình 3"
                                             onerror="handleImgError(this, '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e', 'DU AN 3')"
                                             class="w-full aspect-square object-cover rounded">
                                    </div>
                                </div>
                            </div>

                            <div class="text-[11px] text-gray-500 border-t border-gray-100 pt-2.5 flex items-center justify-between">
                                <span>Hotline: <strong class="text-gray-800">0969.894.498</strong></span>
                                <span>quangcaokhanhnguyen.com</span>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="w-full bg-brand-dark text-gray-200 pt-10 pb-20 lg:pb-8">
        <div class="kn-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-white/10">

                <!-- Cột 1: Thông tin công ty -->
                <div class="space-y-3">
                    <div class="inline-block bg-white rounded-lg px-2.5 py-1.5">
                        <img src="https://lh3.googleusercontent.com/d/1Yn7rQaGHYjdCjQQGDauYAAF_E0PmiCnW=w320"
                             alt="Logo Quảng Cáo Khánh Nguyên"
                             onerror="handleImgError(this, '1Yn7rQaGHYjdCjQQGDauYAAF_E0PmiCnW', 'KHANH NGUYEN')"
                             class="h-10 w-auto object-contain">
                    </div>
                    <h4 class="text-sm font-bold text-white uppercase leading-snug">
                        CÔNG TY TNHH THƯƠNG MẠI VÀ DỊCH VỤ QUẢNG CÁO KHÁNH NGUYÊN
                    </h4>
                    <ul class="space-y-1.5 text-xs text-gray-300 leading-relaxed">
                        <li><strong>MST:</strong> 4001323096</li>
                        <li><strong>Địa chỉ:</strong> Đường ĐT609, thôn Vĩnh Phước, Xã Hà Nha, TP Đà Nẵng</li>
                        <li><strong>Hotline / Zalo:</strong> <a href="tel:0969894498" class="text-brand-gold font-bold">0969.894.498</a></li>
                        <li><strong>Website:</strong> quangcaokhanhnguyen.com</li>
                    </ul>
                </div>

                <!-- Cột 2: Dịch vụ chính -->
                <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-white border-b border-brand-gold/50 pb-2 mb-3">
                        DỊCH VỤ / LOẠI BẢNG HIỆU
                    </h4>
                    <ul class="space-y-2 text-xs text-gray-300">
                        <li><a href="#nhom-chu-noi" class="hover:text-brand-gold transition">Bảng hiệu chữ nổi (Mica, Inox, Tôn, Alu)</a></li>
                        <li><a href="#nhom-hop-den" class="hover:text-brand-gold transition">Bảng hiệu hộp đèn (Hiflex, Hút nổi, Siêu mỏng)</a></li>
                        <li><a href="#nhom-led" class="hover:text-brand-gold transition">Bảng hiệu đèn LED &amp; Điện tử</a></li>
                        <li><a href="#nhom-mat-dung" class="hover:text-brand-gold transition">Mặt dựng Alu &amp; Trang trí nội ngoại thất</a></li>
                        <li><a href="#nhom-nganh-nghe" class="hover:text-brand-gold transition">Dịch vụ theo ngành nghề</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Liên kết nhanh -->
                <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-white border-b border-brand-gold/50 pb-2 mb-3">
                        LIÊN KẾT NHANH
                    </h4>
                    <ul class="space-y-2 text-xs text-gray-300">
                        <li><a href="#trang-chu" class="hover:text-brand-gold transition">Trang chủ</a></li>
                        <li><a href="#gioi-thieu" class="hover:text-brand-gold transition">Giới thiệu công ty</a></li>
                        <li><a href="#du-an" class="hover:text-brand-gold transition">Dự án đã làm</a></li>
                        <li><a href="#bang-gia" class="hover:text-brand-gold transition">Bảng giá thi công</a></li>
                        <li><a href="#tin-tuc" class="hover:text-brand-gold transition">Tin tức &amp; Bài viết</a></li>
                        <li><a href="#bao-gia-form" class="hover:text-brand-gold transition">Yêu cầu báo giá</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Giờ làm việc -->
                <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-white border-b border-brand-gold/50 pb-2 mb-3">
                        THỜI GIAN LÀM VIỆC
                    </h4>
                    <div class="text-xs text-gray-300 space-y-2 leading-relaxed">
                        <p>Thứ 2 – Thứ 7: <strong>07:30 – 18:00</strong></p>
                        <p>Chủ nhật &amp; Ngoài giờ: Hỗ trợ tư vấn và khảo sát theo lịch hẹn qua Hotline/Zalo.</p>
                        <div class="pt-2">
                            <a href="tel:0969894498"
                               class="inline-flex items-center gap-2 px-4 py-2 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white font-bold text-xs transition">
                                <span>Gọi tư vấn: 0969.894.498</span>
                            </a>
                        </div>
                    </div>
                </div>
            </div>

            <div class="pt-5 text-center text-xs text-gray-400">
                © 2026 CÔNG TY TNHH THƯƠNG MẠI VÀ DỊCH VỤ QUẢNG CÁO KHÁNH NGUYÊN (quangcaokhanhnguyen.com). Tất cả các quyền được bảo lưu.
            </div>
        </div>
    </footer>

    <!-- ==================== CỤM NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH MÁY TÍNH & ĐIỆN THOẠI) ==================== -->
    <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">

        <!-- Nút Zalo -->
        <a href="https://zalo.me/0969894498" target="_blank" rel="noopener noreferrer" title="Chat Zalo Quảng Cáo Khánh Nguyên"
           class="group relative flex items-center gap-2 bg-[#0068FF] hover:bg-[#0054D1] text-white rounded-full shadow-lg px-3 py-2.5 sm:px-4 sm:py-2.5 transition">
            <span class="w-5 h-5 flex items-center justify-center font-extrabold text-[11px] bg-white text-[#0068FF] rounded-full leading-none">Z</span>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/search/top?q=Qu%E1%BA%A3ng%20C%C3%A1o%20Kh%C3%A1nh%20Nguy%C3%AAn%20%C4%90%C3%A0%20N%E1%BA%B5ng"
           target="_blank" rel="noopener noreferrer" title="Fanpage Facebook Quảng Cáo Khánh Nguyên"
           class="group relative flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white rounded-full shadow-lg px-3 py-2.5 sm:px-4 sm:py-2.5 transition">
            <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24">
                <path d="M22.675 0h-21.35C.597 0 0 .597 0 1.326v21.348C0 23.403.597 24 1.326 24h11.495v-9.294H9.691v-3.622h3.13V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116C23.403 24 24 23.403 24 22.674V1.326C24 .597 23.403 0 22.675 0z"/>
            </svg>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
        </a>

        <!-- Nút Hotline nổi bật có vòng lan tỏa -->
        <a href="tel:0969894498" title="Gọi Hotline 0969.894.498"
           class="contact-pulse relative flex items-center gap-2 bg-brand-accent hover:bg-brand-accentDark text-white rounded-full shadow-xl px-3.5 py-2.5 sm:px-4 sm:py-2.5 transition">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
            </svg>
            <span class="text-xs font-extrabold whitespace-nowrap">0969.894.498</span>
        </a>
    </div>

    <!-- ==================== DRAWER GIỎ HÀNG / DANH SÁCH DỰ TOÁN ==================== -->
    <div id="cart-overlay" onclick="toggleCartDrawer(false)" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cart-drawer"
           class="fixed top-0 right-0 h-full w-[340px] max-w-[92vw] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="px-4 py-3.5 bg-brand-primary text-white flex items-center justify-between">
            <span class="text-sm font-bold uppercase">Giỏ hàng / Dự toán</span>
            <button type="button" onclick="toggleCartDrawer(false)" aria-label="Đóng giỏ hàng"
                    class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>
        <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3">
            <!-- Sản phẩm trong giỏ render qua JS -->
        </div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-gray-700">Tạm tính:</span>
                <span id="cart-total-price" class="font-extrabold text-brand-accent text-base">0₫</span>
            </div>
            <button type="button" onclick="proceedCartToQuote()"
                    class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white font-bold text-sm transition">
                Gửi Yêu Cầu Báo Giá Giỏ Hàng
            </button>
        </div>
    </aside>

    <!-- ==================== MODAL XEM NHANH SẢN PHẨM / BÀI VIẾT (CHUẨN FLATSOME QUICK VIEW) ==================== -->
    <div id="quickview-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-5 bg-black/60" onclick="closeQuickView(event)">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative" onclick="event.stopPropagation()">
            <button type="button" onclick="closeQuickView()" aria-label="Đóng"
                    class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
            <div id="quickview-body" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
    <div id="toast-box"
         class="fixed top-20 left-1/2 -translate-x-1/2 z-50 hidden bg-brand-primary text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-full shadow-lg">
    </div>

    <!-- ==================== JAVASCRIPT XỬ LÝ DỮ LIỆU, BANNER, TÌM KIẾM & GIỎ HÀNG ==================== -->
    <script>
        /**
         * Hàm tạo URL ảnh từ Google Drive ID (ưu tiên CDN lh3 nhanh và ổn định)
         */
        function getDriveImgUrl(id, size = 800) {
            return `https://lh3.googleusercontent.com/d/${id}=w${size}`;
        }

        /**
         * Cơ chế dự phòng nếu Google Drive ảnh chính gặp lỗi tải
         * Bước 1: Thử endpoint thumbnail của Google Drive
         * Bước 2: Nếu vẫn lỗi, hiển thị ảnh placeholder đẹp không bị vỡ khung
         */
        function handleImgError(imgEl, driveId, label) {
            if (!imgEl.dataset.fallbackStep) {
                imgEl.dataset.fallbackStep = '1';
                imgEl.src = `https://drive.google.com/thumbnail?id=${driveId}&sz=w900`;
            } else if (imgEl.dataset.fallbackStep === '1') {
                imgEl.dataset.fallbackStep = '2';
                const safeText = encodeURIComponent(label || 'Quang Cao Khanh Nguyen');
                imgEl.src = `https://placehold.co/600x600/0B3C6F/FFFFFF?text=${safeText}`;
            }
        }

        /**
         * Định dạng tiền tệ Việt Nam chuẩn Flatsome
         */
        function formatVND(amount) {
            return amount.toLocaleString('vi-VN') + '₫';
        }

        /**
         * DỮ LIỆU 5 NHÓM DỊCH VỤ & 18 SẢN PHẨM ĐÚNG THEO YÊU CẦU
         */
        const SERVICE_GROUPS = [
            {
                id: 'chu-noi',
                anchor: 'nhom-chu-noi',
                title: 'Bảng hiệu chữ nổi',
                products: [
                    {
                        id: 'cn-1',
                        subCategory: 'Chữ nổi Mica (có đèn / không đèn)',
                        name: 'Chữ nổi mica vàng, viền inox vàng gương',
                        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                        originalPrice: 1850000,
                        salePrice: 1550000,
                        discount: 16,
                        unit: '/m²',
                        desc: 'Mặt chữ Mica Đài Loan màu vàng xuyên sáng tốt, kết hợp viền hông Inox 304 vàng gương sang trọng, có thể gắn đèn LED Hàn Quốc sáng nổi bật ban đêm.'
                    },
                    {
                        id: 'cn-2',
                        subCategory: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                        name: 'Chữ nổi inox vàng đồng 304',
                        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                        originalPrice: 3400000,
                        salePrice: 2890000,
                        discount: 15,
                        unit: '/m²',
                        desc: 'Gia công từ tấm Inox 304 cao cấp chống oxy hóa, uốn chân nổi sắc nét bằng máy laser fiber, mang lại vẻ đẳng cấp và bền bỉ ngoài trời.'
                    },
                    {
                        id: 'cn-3',
                        subCategory: 'Chữ nổi Tôn sơn tĩnh điện',
                        name: 'Chữ Tôn Sơn Tĩnh Điện',
                        driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                        originalPrice: 2100000,
                        salePrice: 1790000,
                        discount: 15,
                        unit: '/m²',
                        desc: 'Chữ nổi Tôn dày sơn tĩnh điện chống rỉ, chịu gió bão cực tốt, chuyên dùng cho bảng hiệu kích thước lớn trên nóc tòa nhà, nhà xưởng, công ty.'
                    },
                    {
                        id: 'cn-4',
                        subCategory: 'Chữ nổi Alu',
                        name: 'Chữ nổi Alu',
                        driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                        originalPrice: 1450000,
                        salePrice: 1250000,
                        discount: 14,
                        unit: '/m²',
                        desc: 'Chữ nổi cắt CNC từ tấm Aluminium trọng lượng nhẹ, đa dạng màu sắc (vàng gương, trắng, đỏ, xanh), chi phí tiết kiệm và độ bền cao.'
                    }
                ]
            },
            {
                id: 'hop-den',
                anchor: 'nhom-hop-den',
                title: 'Bảng hiệu hộp đèn',
                products: [
                    {
                        id: 'hd-1',
                        subCategory: 'Hộp đèn bạt Hiflex / bạt 3M',
                        name: 'Hộp đèn in bạt Hiflex',
                        driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                        originalPrice: 680000,
                        salePrice: 550000,
                        discount: 19,
                        unit: '/m²',
                        desc: 'Hộp đèn khung sắt mạ kẽm chắc chắn, viền nhôm định hình, in UV hoặc bạt Hiflex xuyên sáng sắc nét, lắp bóng LED tiết kiệm điện.'
                    },
                    {
                        id: 'hd-2',
                        subCategory: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                        name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                        originalPrice: 1250000,
                        salePrice: 990000,
                        discount: 21,
                        unit: '/bộ',
                        desc: 'Hộp đèn hút nổi 2 mặt kích thước 40cmx60cm, mặt Mica Đài Loan hút nổi đều đẹp, khung nhôm sơn tĩnh điện kèm chân bắt tường hoàn chỉnh.'
                    },
                    {
                        id: 'hd-3',
                        subCategory: 'Hộp đèn siêu mỏng (tranh điện)',
                        name: 'Hộp đèn siêu mỏng',
                        driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                        originalPrice: 1650000,
                        salePrice: 1390000,
                        discount: 16,
                        unit: '/bộ',
                        desc: 'Thiết kế mỏng nhẹ tinh tế, sử dụng tấm dẫn sáng và đèn LED thanh siêu sáng, dễ dàng thay thế hình ảnh menu, poster tại Spa, quán trà sữa, showroom.'
                    },
                    {
                        id: 'hd-4',
                        subCategory: 'Hộp đèn LED vẫy',
                        name: 'Hộp Đèn LED Vẫy',
                        driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                        originalPrice: 2200000,
                        salePrice: 1850000,
                        discount: 16,
                        unit: '/bộ',
                        desc: 'Biển LED vẫy 2 mặt chạy hiệu ứng nhấp nháy thu hút người đi đường từ xa, sử dụng bóng LED ruồi siêu sáng chống nước tiêu chuẩn ngoài trời.'
                    }
                ]
            },
            {
                id: 'led-dien-tu',
                anchor: 'nhom-led',
                title: 'Bảng hiệu đèn LED & Điện tử',
                products: [
                    {
                        id: 'led-1',
                        subCategory: 'Bảng hiệu LED ma trận (chạy chữ)',
                        name: 'Biển LED ma trận',
                        driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                        originalPrice: 6800000,
                        salePrice: 5900000,
                        discount: 13,
                        unit: '/m²',
                        desc: 'Biển LED ma trận chạy chữ 1 màu, 3 màu hoặc Full Color, dễ dàng đổi nội dung khuyến mãi trực tiếp qua điện thoại Wifi.'
                    },
                    {
                        id: 'led-2',
                        subCategory: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                        name: 'Thi công đèn Neon Sign LED',
                        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                        originalPrice: 1450000,
                        salePrice: 1190000,
                        discount: 18,
                        unit: '/bộ',
                        desc: 'Uốn chữ và logo nghệ thuật bằng dây LED Neon Silicon dẻo 12V an toàn, không sinh nhiệt, tạo điểm nhấn check-in cực ấn tượng cho quán Cafe, Shop, Studio.'
                    },
                    {
                        id: 'led-3',
                        subCategory: 'Màn hình LED quảng cáo',
                        name: 'Màn hình LED quảng cáo',
                        driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                        originalPrice: 14500000,
                        salePrice: 12900000,
                        discount: 11,
                        unit: '/m²',
                        desc: 'Cung cấp và lắp đặt màn hình LED trong nhà và ngoài trời độ phân giải cao (P2, P3, P4, P5), trình chiếu video sắc nét, độ sáng mạnh.'
                    }
                ]
            },
            {
                id: 'mat-dung',
                anchor: 'nhom-mat-dung',
                title: 'Mặt dựng & Trang trí nội ngoại thất',
                products: [
                    {
                        id: 'md-1',
                        subCategory: 'Ốp mặt dựng Alu (Aluminium)',
                        name: 'Thi công tấm Alu',
                        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                        originalPrice: 780000,
                        salePrice: 650000,
                        discount: 17,
                        unit: '/m²',
                        desc: 'Thi công ốp mặt dựng tấm hợp kim nhôm Alu chuyên nghiệp cho mặt tiền cửa hàng, tòa nhà, showroom; phay gấp mép sắc sảo, chống thấm tốt.'
                    },
                    {
                        id: 'md-2',
                        subCategory: 'Vách ngăn CNC / Cắt khắc Laser',
                        name: 'Vách ngăn CNC',
                        driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                        originalPrice: 1350000,
                        salePrice: 1120000,
                        discount: 17,
                        unit: '/m²',
                        desc: 'Cắt khắc hoa văn CNC chuẩn xác trên gỗ MDF, nhựa PVC Foam, Mica, Alu làm vách ngăn phòng khách, văn phòng, spa, quán ăn.'
                    },
                    {
                        id: 'md-3',
                        subCategory: 'Tranh dán tường, decal kính văn phòng',
                        name: 'Tranh Dán Tường 3D',
                        driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                        originalPrice: 360000,
                        salePrice: 290000,
                        discount: 19,
                        unit: '/m²',
                        desc: 'In UV tranh dán tường 3D vải lụa cao cấp và dán decal mờ, decal cắt logo trang trí vách kính văn phòng, showroom bền màu lâu dài.'
                    }
                ]
            },
            {
                id: 'nganh-nghe',
                anchor: 'nhom-nganh-nghe',
                title: 'Dịch vụ theo ngành nghề',
                products: [
                    {
                        id: 'nn-1',
                        subCategory: 'Bảng hiệu Spa / Thẩm mỹ viện',
                        name: 'Bảng Quảng Cáo Spa',
                        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                        originalPrice: 12500000,
                        salePrice: 10500000,
                        discount: 16,
                        unit: '/trọn gói',
                        desc: 'Thiết kế bảng hiệu Spa – Thẩm mỹ viện sang trọng với nền Alu hoặc lam sóng kết hợp chữ nổi Inox vàng gương hắt sáng tinh tế.'
                    },
                    {
                        id: 'nn-2',
                        subCategory: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                        name: 'Bảng hiệu Quán Cafe',
                        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                        originalPrice: 9500000,
                        salePrice: 7900000,
                        discount: 17,
                        unit: '/trọn gói',
                        desc: 'Thi công trọn gói bảng hiệu mặt tiền, hộp đèn tròn hút nổi và menu đèn LED cho quán Cafe, Trà sữa, Nhà hàng phong cách hiện đại.'
                    },
                    {
                        id: 'nn-3',
                        subCategory: 'Bảng hiệu Shop thời trang / Showroom',
                        name: 'Bảng hiệu Shop thời trang',
                        driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                        originalPrice: 11000000,
                        salePrice: 9200000,
                        discount: 16,
                        unit: '/trọn gói',
                        desc: 'Mẫu bảng hiệu Shop thời trang – Showroom ấn tượng, đồng bộ nhận diện thương hiệu giúp mặt tiền cửa hàng nổi bật cả ngày lẫn đêm.'
                    },
                    {
                        id: 'nn-4',
                        subCategory: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                        name: 'Bảng hiệu Công ty',
                        driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                        originalPrice: 450000,
                        salePrice: 350000,
                        discount: 22,
                        unit: '/bảng',
                        desc: 'Thi công bảng tên công ty Inox ăn mòn, Mica in UV, bảng phòng ban và bảng hiệu mặt tiền nhà xưởng chuyên nghiệp đúng quy chuẩn.'
                    }
                ]
            }
        ];

        /**
         * DỮ LIỆU 4 DỰ ÁN ĐÃ LÀM ĐÚNG THEO YÊU CẦU
         */
        const PROJECTS_DATA = [
            {
                category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                desc: 'Thi công trọn gói mặt dựng Alu mặt tiền kết hợp chữ nổi đèn LED sáng nổi bật cho Quán sữa chua cô Tây.'
            },
            {
                category: 'Hộp đèn / LED vẫy',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                desc: 'Lắp đặt hệ thống hộp đèn quảng cáo và bảng hiệu nhận diện thương hiệu chuẩn sắc nét cho văn phòng bảo hiểm nhân thọ Hàn Quốc.'
            },
            {
                category: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                desc: 'Thiết kế và hoàn thiện vách backdrop quầy lễ tân kết hợp logo chữ nổi sang trọng, tạo ấn tượng chuyên nghiệp với đối tác.'
            },
            {
                category: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                desc: 'Gia công và lắp đặt bộ chữ nổi nghệ thuật uốn đèn tinh xảo, tối ưu ánh sáng và thẩm mỹ cho không gian kinh doanh.'
            }
        ];

        /**
         * DỮ LIỆU DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ
         */
        const ARTICLES_DATA = [
            {
                id: 'art-1',
                date: '20/12/2026',
                category: 'Tư vấn vật liệu',
                title: 'So sánh chữ nổi Mica và chữ nổi Inox 304: Nên chọn loại nào?',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                excerpt: 'Phân tích ưu nhược điểm, độ bền ngoài trời và chi phí giữa chữ nổi Mica đèn LED và Inox 304 để bạn chọn đúng mẫu bảng hiệu.',
                content: 'Chữ nổi Mica có ưu điểm đa dạng màu sắc, xuyên sáng mạnh, giá thành hợp lý nên rất phù hợp cho shop, quán ăn, cafe. Trong khi đó chữ nổi Inox 304 vàng gương hoặc trắng xước mang lại độ sang trọng vượt trội, không rỉ sét và thường được các Spa, showroom, công ty lựa chọn. Bạn cũng có thể kết hợp mặt Mica với viền Inox vàng gương để tối ưu cả hai yếu tố.'
            },
            {
                id: 'art-2',
                date: '15/12/2026',
                category: 'Kinh nghiệm thi công',
                title: '5 tiêu chí giúp bảng hiệu mặt dựng Alu bền đẹp trên 10 năm',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                excerpt: 'Chọn đúng độ dày tấm nhôm Alu ngoài trời, hệ khung sắt mạ kẽm và kỹ thuật đi keo silicon chống thấm là chìa khóa cho công trình bền lâu.',
                content: 'Khi thi công mặt dựng Alu ngoài trời tại khu vực miền Trung – Đà Nẵng có nắng gió khắc nghiệt, cần sử dụng tấm Alu độ dày nhôm từ 0.18mm – 0.21mm trở lên, hàn khung sắt mạ kẽm chống rỉ chắc chắn và xử lý ron silicon kín nước kỹ lưỡng để bảng hiệu luôn phẳng đẹp qua nhiều mùa mưa bão.'
            },
            {
                id: 'art-3',
                date: '10/12/2026',
                category: 'Xu hướng quảng cáo',
                title: 'Xu hướng hộp đèn Mica hút nổi & đèn Neon Sign cho quán Cafe, Spa',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                excerpt: 'Hộp đèn hút nổi 2 mặt và đèn Neon Sign uốn chữ nghệ thuật đang giúp hàng loạt cửa hàng thu hút khách ghé thăm vào buổi tối.',
                content: 'Nhờ kích thước gọn đẹp như 40x60cm hoặc tròn 60cm, hộp đèn Mica hút nổi lắp vuông góc mặt tiền giúp khách hàng dễ dàng nhìn thấy thương hiệu từ cả hai chiều đường. Kết hợp thêm một bộ đèn Neon Sign LED trang trí bên trong không gian sẽ tạo góc check-in nổi bật giúp lan tỏa thương hiệu tự nhiên.'
            },
            {
                id: 'art-4',
                date: '05/12/2026',
                category: 'Hướng dẫn bảo quản',
                title: 'Cách sử dụng và bảo dưỡng biển LED ma trận an toàn, tiết kiệm điện',
                driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                excerpt: 'Mẹo cài đặt độ sáng phù hợp theo khung giờ ngày/đêm và kiểm tra nguồn điện định kỳ giúp tăng tuổi thọ bóng LED lên gấp đôi.',
                content: 'Để biển LED ma trận và màn hình LED quảng cáo hoạt động ổn định, nên cài đặt chế độ hẹn giờ tự động bật/tắt, giảm độ sáng khoảng 70–80% vào ban đêm để vừa dễ đọc vừa giảm nhiệt lượng. Định kỳ 6 tháng nên kiểm tra vệ sinh bề mặt và các đầu nối nguồn để đảm bảo an toàn điện.'
            }
        ];

        // Trạng thái bộ lọc, tìm kiếm và giỏ hàng
        let activeCategory = 'all';
        let currentSearchKeyword = '';
        let cartItems = [];

        /**
         * Render toàn bộ các nhóm sản phẩm theo chuẩn Flatsome
         */
        function renderProductSections() {
            const container = document.getElementById('product-sections-container');
            container.innerHTML = '';

            let totalVisibleProducts = 0;

            SERVICE_GROUPS.forEach(group => {
                // Lọc theo danh mục nếu người dùng chọn tab
                if (activeCategory !== 'all' && activeCategory !== group.id) return;

                // Lọc theo từ khóa tìm kiếm nếu có
                const filteredProducts = group.products.filter(p => {
                    if (!currentSearchKeyword) return true;
                    const q = currentSearchKeyword.toLowerCase();
                    return p.name.toLowerCase().includes(q) ||
                           p.subCategory.toLowerCase().includes(q) ||
                           group.title.toLowerCase().includes(q);
                });

                if (filteredProducts.length === 0) return;
                totalVisibleProducts += filteredProducts.length;

                const sectionEl = document.createElement('div');
                sectionEl.id = group.anchor;
                sectionEl.className = 'scroll-mt-28';

                const cardsHTML = filteredProducts.map(product => `
                    <article class="flatsome-product-card">
                        <!-- Khung ảnh 1:1 + Huy hiệu % giảm giá ở góc trái bên trên -->
                        <div class="product-thumb-wrap cursor-pointer" onclick="openProductQuickView('${product.id}')">
                            <span class="flatsome-sale-badge">-${product.discount}%</span>
                            <img src="${getDriveImgUrl(product.driveId, 700)}"
                                 alt="${product.name}"
                                 loading="lazy"
                                 onerror="handleImgError(this, '${product.driveId}', '${product.name}')">
                        </div>

                        <!-- Phần thông tin sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền, không cắt chữ -->
                        <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-2">
                            <div>
                                <div class="text-[10px] sm:text-[11px] uppercase tracking-wide text-gray-400 leading-tight mb-1 break-words">
                                    ${product.subCategory}
                                </div>
                                <h3 onclick="openProductQuickView('${product.id}')"
                                    class="text-[12.5px] sm:text-[13.5px] font-medium text-gray-800 hover:text-brand-primary cursor-pointer leading-snug break-words">
                                    ${product.name}
                                </h3>
                            </div>

                            <div class="space-y-2 pt-1 border-t border-gray-100">
                                <!-- Giá gốc gạch ngang & Giá giảm nổi bật chuẩn Flatsome -->
                                <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                    <span class="text-[11px] sm:text-[12px] text-gray-400 line-through">
                                        ${formatVND(product.originalPrice)}
                                    </span>
                                    <span class="text-[13px] sm:text-[14px] font-bold text-brand-accent">
                                        ${formatVND(product.salePrice)}<span class="text-[10.5px] font-normal text-gray-500">${product.unit}</span>
                                    </span>
                                </div>

                                <!-- Nút thêm giỏ hàng gọn gàng -->
                                <button type="button" onclick="addToCart('${product.id}')"
                                        class="w-full py-1.5 px-2 rounded-md border border-brand-primary text-brand-primary hover:bg-brand-primary hover:text-white text-[11px] sm:text-xs font-semibold transition">
                                    Thêm vào giỏ
                                </button>
                            </div>
                        </div>
                    </article>
                `).join('');

                sectionEl.innerHTML = `
                    <div class="flatsome-section-title">
                        <b></b>
                        <span>${group.title}</span>
                        <b></b>
                    </div>
                    <!-- Luôn 2 cột trên điện thoại, 3 cột tablet, 4 cột máy tính -->
                    <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
                        ${cardsHTML}
                    </div>
                `;

                container.appendChild(sectionEl);
            });

            // Nếu tìm kiếm không có kết quả
            if (totalVisibleProducts === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 bg-brand-light rounded-xl border border-gray-200 px-4">
                        <p class="text-sm sm:text-base font-semibold text-gray-700">
                            Không tìm thấy sản phẩm nào phù hợp với từ khóa "${currentSearchKeyword}".
                        </p>
                        <button type="button" onclick="clearSearch()"
                                class="mt-3 px-5 py-2 rounded-lg bg-brand-primary text-white text-xs sm:text-sm font-semibold hover:bg-brand-dark transition">
                            Xem tất cả sản phẩm
                        </button>
                    </div>
                `;
            }
        }

        /**
         * Render 4 Dự án đã làm
         */
        function renderProjects() {
            const grid = document.getElementById('projects-grid');
            grid.innerHTML = PROJECTS_DATA.map((proj, idx) => `
                <article onclick="openProjectQuickView(${idx})"
                         class="flatsome-product-card cursor-pointer group">
                    <div class="relative w-full aspect-[4/3] overflow-hidden bg-gray-100">
                        <img src="${getDriveImgUrl(proj.driveId, 700)}"
                             alt="${proj.name}"
                             loading="lazy"
                             onerror="handleImgError(this, '${proj.driveId}', '${proj.name}')"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
                    </div>
                    <div class="p-2.5 sm:p-3.5 space-y-1">
                        <div class="text-[10px] sm:text-[11px] uppercase tracking-wide text-brand-primary font-semibold leading-tight break-words">
                            ${proj.category}
                        </div>
                        <h3 class="text-[12.5px] sm:text-[14px] font-bold text-gray-800 group-hover:text-brand-accent leading-snug break-words">
                            ${proj.name}
                        </h3>
                    </div>
                </article>
            `).join('');
        }

        /**
         * Render Danh mục bài viết trang chủ
         */
        function renderArticles() {
            const grid = document.getElementById('articles-grid');
            grid.innerHTML = ARTICLES_DATA.map(art => `
                <article onclick="openArticleQuickView('${art.id}')"
                         class="flatsome-product-card cursor-pointer group">
                    <div class="relative w-full aspect-[16/10] overflow-hidden bg-gray-100">
                        <img src="${getDriveImgUrl(art.driveId, 600)}"
                             alt="${art.title}"
                             loading="lazy"
                             onerror="handleImgError(this, '${art.driveId}', '${art.category}')"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
                    </div>
                    <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-2">
                        <div class="space-y-1">
                            <div class="text-[10px] sm:text-[11px] text-gray-400">
                                ${art.date} • <span class="text-brand-primary font-medium">${art.category}</span>
                            </div>
                            <h3 class="text-[12.5px] sm:text-[13.5px] font-bold text-gray-800 group-hover:text-brand-primary leading-snug break-words">
                                ${art.title}
                            </h3>
                            <p class="text-[11px] sm:text-xs text-gray-600 leading-relaxed hidden sm:block">
                                ${art.excerpt}
                            </p>
                        </div>
                        <span class="text-[11px] sm:text-xs font-semibold text-brand-accent">Đọc tiếp →</span>
                    </div>
                </article>
            `).join('');
        }

        /**
         * Lọc sản phẩm theo thanh danh mục nhỏ gọn trang chủ
         */
        function filterCategory(catId) {
            activeCategory = catId;
            document.querySelectorAll('.cat-pill').forEach(btn => {
                const isSelected = btn.dataset.catBtn === catId;
                if (isSelected) {
                    btn.className = 'cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-brand-primary text-white border border-brand-primary transition';
                } else {
                    btn.className = 'cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-gray-50 text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition';
                }
            });
            renderProductSections();
        }

        /**
         * Xử lý tìm kiếm từ thanh tìm kiếm trên Header
         */
        function handleSearchSubmit(e) {
            e.preventDefault();
            const input = document.getElementById('header-search-input');
            currentSearchKeyword = input.value.trim();
            const statusBar = document.getElementById('search-status-bar');
            const statusText = document.getElementById('search-status-text');

            if (currentSearchKeyword) {
                activeCategory = 'all';
                filterCategory('all');
                statusText.textContent = `Đang hiển thị kết quả tìm kiếm cho: "${currentSearchKeyword}"`;
                statusBar.classList.remove('hidden');
                document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth' });
            } else {
                statusBar.classList.add('hidden');
                renderProductSections();
            }
        }

        function clearSearch() {
            currentSearchKeyword = '';
            document.getElementById('header-search-input').value = '';
            document.getElementById('search-status-bar').classList.add('hidden');
            renderProductSections();
        }

        /**
         * Tìm sản phẩm theo ID
         */
        function findProductById(productId) {
            for (const group of SERVICE_GROUPS) {
                const found = group.products.find(p => p.id === productId);
                if (found) return { ...found, groupTitle: group.title };
            }
            return null;
        }

        /**
         * Mở Modal xem nhanh sản phẩm
         */
        function openProductQuickView(productId) {
            const p = findProductById(productId);
            if (!p) return;
            const body = document.getElementById('quickview-body');
            body.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-gray-200 aspect-square bg-gray-100">
                        <span class="flatsome-sale-badge">-${p.discount}%</span>
                        <img src="${getDriveImgUrl(p.driveId, 900)}" alt="${p.name}"
                             onerror="handleImgError(this, '${p.driveId}', '${p.name}')"
                             class="w-full h-full object-cover">
                    </div>
                    <div class="space-y-3">
                        <div class="text-[11px] uppercase font-semibold text-brand-primary">${p.groupTitle} • ${p.subCategory}</div>
                        <h3 class="text-lg font-bold text-gray-900 leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2.5">
                            <span class="text-sm text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                            <span class="text-xl font-extrabold text-brand-accent">${formatVND(p.salePrice)} <span class="text-xs font-normal text-gray-500">${p.unit}</span></span>
                        </div>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${p.desc}</p>
                        <div class="pt-2 flex flex-col gap-2">
                            <button type="button" onclick="addToCart('${p.id}'); closeQuickView();"
                                    class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-sm transition">
                                Thêm vào giỏ hàng
                            </button>
                            <a href="tel:0969894498"
                               class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white font-bold text-sm text-center transition">
                                Gọi tư vấn nhanh: 0969.894.498
                            </a>
                        </div>
                    </div>
                </div>
            `;
            showQuickView();
        }

        /**
         * Mở Modal xem chi tiết dự án
         */
        function openProjectQuickView(index) {
            const proj = PROJECTS_DATA[index];
            if (!proj) return;
            const body = document.getElementById('quickview-body');
            body.innerHTML = `
                <div class="space-y-4">
                    <div class="rounded-lg overflow-hidden border border-gray-200 aspect-[16/10] bg-gray-100">
                        <img src="${getDriveImgUrl(proj.driveId, 1000)}" alt="${proj.name}"
                             onerror="handleImgError(this, '${proj.driveId}', '${proj.name}')"
                             class="w-full h-full object-cover">
                    </div>
                    <div class="space-y-1.5">
                        <div class="text-xs uppercase font-bold text-brand-primary">${proj.category}</div>
                        <h3 class="text-lg sm:text-xl font-extrabold text-gray-900">${proj.name}</h3>
                        <p class="text-sm text-gray-600 leading-relaxed">${proj.desc}</p>
                    </div>
                    <div class="pt-1 flex flex-wrap gap-2">
                        <button type="button" onclick="closeQuickView(); scrollToQuoteWithText('Tôi muốn làm mẫu tương tự dự án: ${proj.name}');"
                                class="px-5 py-2.5 rounded-lg bg-brand-accent text-white text-xs sm:text-sm font-bold hover:bg-brand-accentDark transition">
                            Yêu cầu báo giá mẫu tương tự
                        </button>
                    </div>
                </div>
            `;
            showQuickView();
        }

        /**
         * Mở Modal đọc bài viết tin tức
         */
        function openArticleQuickView(artId) {
            const art = ARTICLES_DATA.find(a => a.id === artId);
            if (!art) return;
            const body = document.getElementById('quickview-body');
            body.innerHTML = `
                <div class="space-y-4">
                    <div class="text-xs text-gray-500">${art.date} • <span class="text-brand-primary font-semibold">${art.category}</span></div>
                    <h3 class="text-lg sm:text-xl font-extrabold text-brand-primary leading-snug">${art.title}</h3>
                    <div class="rounded-lg overflow-hidden aspect-[16/9] bg-gray-100">
                        <img src="${getDriveImgUrl(art.driveId, 900)}" alt="${art.title}"
                             onerror="handleImgError(this, '${art.driveId}', '${art.category}')"
                             class="w-full h-full object-cover">
                    </div>
                    <p class="text-sm text-gray-700 leading-relaxed">${art.content}</p>
                    <div class="p-3.5 rounded-lg bg-brand-light border border-gray-200 text-xs text-gray-700">
                        Cần tư vấn thiết kế &amp; thi công trực tiếp tại Đà Nẵng? Gọi ngay <a href="tel:0969894498" class="font-bold text-brand-accent">0969.894.498</a> để Quảng Cáo Khánh Nguyên hỗ trợ miễn phí.
                    </div>
                </div>
            `;
            showQuickView();
        }

        function showQuickView() {
            const modal = document.getElementById('quickview-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeQuickView() {
            const modal = document.getElementById('quickview-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /**
         * Quản lý giỏ hàng
         */
        function addToCart(productId) {
            const p = findProductById(productId);
            if (!p) return;
            const existing = cartItems.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cartItems.push({ ...p, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${p.name}" vào giỏ hàng`);
        }

        function changeCartQty(productId, delta) {
            const idx = cartItems.findIndex(item => item.id === productId);
            if (idx === -1) return;
            cartItems[idx].qty += delta;
            if (cartItems[idx].qty <= 0) {
                cartItems.splice(idx, 1);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cart-count-badge');
            const container = document.getElementById('cart-items-container');
            const totalEl = document.getElementById('cart-total-price');

            const totalCount = cartItems.reduce((sum, i) => sum + i.qty, 0);
            const totalPrice = cartItems.reduce((sum, i) => sum + i.salePrice * i.qty, 0);

            badge.textContent = totalCount;
            totalEl.textContent = formatVND(totalPrice);

            if (cartItems.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-12 text-gray-400 text-xs sm:text-sm space-y-2">
                        <p>Chưa có sản phẩm nào trong giỏ hàng.</p>
                        <p>Hãy chọn mẫu bảng hiệu bạn quan tâm để ước tính chi phí.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cartItems.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-gray-200 bg-white">
                    <img src="${getDriveImgUrl(item.driveId, 200)}" alt="${item.name}"
                         onerror="handleImgError(this, '${item.driveId}', 'SP')"
                         class="w-16 h-16 rounded object-cover shrink-0 border border-gray-100">
                    <div class="flex-1 min-w-0 space-y-1">
                        <div class="text-xs font-semibold text-gray-800 leading-snug break-words">${item.name}</div>
                        <div class="text-xs font-bold text-brand-accent">${formatVND(item.salePrice)}</div>
                        <div class="flex items-center gap-2 pt-0.5">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)"
                                    class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">−</button>
                            <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)"
                                    class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function toggleCartDrawer(open) {
            const overlay = document.getElementById('cart-overlay');
            const drawer = document.getElementById('cart-drawer');
            if (open) {
                overlay.classList.remove('hidden');
                drawer.classList.remove('translate-x-full');
            } else {
                overlay.classList.add('hidden');
                drawer.classList.add('translate-x-full');
            }
        }

        function proceedCartToQuote() {
            if (cartItems.length === 0) {
                showToast('Giỏ hàng đang trống. Vui lòng chọn sản phẩm trước.');
                return;
            }
            const summary = cartItems.map(i => `- ${i.name} (SL: ${i.qty})`).join('\n');
            toggleCartDrawer(false);
            scrollToQuoteWithText(`Yêu cầu báo giá các sản phẩm trong giỏ:\n${summary}`);
        }

        function scrollToQuoteWithText(text) {
            const noteEl = document.getElementById('q-note');
            noteEl.value = text;
            document.getElementById('bao-gia-form').scrollIntoView({ behavior: 'smooth' });
            setTimeout(() => document.getElementById('q-name').focus(), 450);
        }

        /**
         * Xử lý gửi Form Yêu cầu & Báo giá
         */
        function handleQuoteSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('q-name').value.trim();
            const phone = document.getElementById('q-phone').value.trim();
            const feedback = document.getElementById('quote-form-feedback');

            if (!name || !phone) {
                showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
                return;
            }

            feedback.textContent = `Cảm ơn ${name}! Quảng Cáo Khánh Nguyên đã tiếp nhận yêu cầu và sẽ gọi lại qua số ${phone} sớm nhất.`;
            feedback.classList.remove('hidden');
            showToast('Đã gửi yêu cầu báo giá thành công!');
            document.getElementById('quote-form').reset();
        }

        /**
         * Điều khiển Menu Mobile & Accordion
         */
        document.getElementById('mobile-menu-btn').addEventListener('click', () => toggleMobileMenu(true));

        function toggleMobileMenu(open) {
            const overlay = document.getElementById('mobile-drawer-overlay');
            const drawer = document.getElementById('mobile-drawer');
            if (open) {
                overlay.classList.remove('hidden');
                drawer.classList.remove('-translate-x-full');
            } else {
                overlay.classList.add('hidden');
                drawer.classList.add('-translate-x-full');
            }
        }

        function toggleAccordion(id) {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden');
        }

        /**
         * Thông báo Toast nhẹ nhàng
         */
        let toastTimer = null;
        function showToast(msg) {
            const box = document.getElementById('toast-box');
            box.textContent = msg;
            box.classList.remove('hidden');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => box.classList.add('hidden'), 2600);
        }

        /**
         * BANNER SLIDER TỰ TRƯỢT 3 GIÂY (Hỗ trợ vuốt chạm trên điện thoại)
         */
        let currentBannerIndex = 0;
        const totalBanners = 2;
        let bannerInterval = null;

        function updateBannerPosition() {
            const track = document.getElementById('banner-track');
            track.style.transform = `translateX(-${currentBannerIndex * 100}%)`;

            for (let i = 0; i < totalBanners; i++) {
                const dot = document.getElementById(`dot-${i}`);
                if (!dot) continue;
                if (i === currentBannerIndex) {
                    dot.className = 'w-6 h-2 rounded-full bg-brand-gold transition-all';
                } else {
                    dot.className = 'w-2.5 h-2 rounded-full bg-white/60 transition-all';
                }
            }
        }

        function nextBanner() {
            currentBannerIndex = (currentBannerIndex + 1) % totalBanners;
            updateBannerPosition();
        }

        function prevBanner() {
            currentBannerIndex = (currentBannerIndex - 1 + totalBanners) % totalBanners;
            updateBannerPosition();
        }

        function goToBanner(idx) {
            currentBannerIndex = idx;
            updateBannerPosition();
            restartBannerAuto();
        }

        function startBannerAuto() {
            clearInterval(bannerInterval);
            bannerInterval = setInterval(nextBanner, 3000); // Tự trượt đúng 3 giây
        }

        function pauseBannerAuto() {
            clearInterval(bannerInterval);
        }

        function restartBannerAuto() {
            pauseBannerAuto();
            startBannerAuto();
        }

        // Hỗ trợ vuốt ngang trên điện thoại cho Banner
        (function initBannerSwipe() {
            const slider = document.getElementById('hero-banner-slider');
            let startX = 0;
            slider.addEventListener('touchstart', (e) => {
                startX = e.touches[0].clientX;
                pauseBannerAuto();
            }, { passive: true });
            slider.addEventListener('touchend', (e) => {
                const endX = e.changedTouches[0].clientX;
                const diff = startX - endX;
                if (Math.abs(diff) > 40) {
                    if (diff > 0) nextBanner();
                    else prevBanner();
                }
                startBannerAuto();
            }, { passive: true });
        })();

        /**
         * Khởi tạo giao diện khi tải xong trang
         */
        window.addEventListener('DOMContentLoaded', () => {
            renderProductSections();
            renderProjects();
            renderArticles();
            updateCartUI();
            startBannerAuto();
        });
    </script>
</body>
</html>
