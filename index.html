<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>千葉イベントカレンダー</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        /* Tailwind CSS カスタム設定 */
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'custom-orange': '#FF6600',
                    },
                    fontFamily: {
                        'hachi': ['"Hachi Maru Pop"', '"Noto Sans JP"', 'Inter', 'sans-serif'],
                        'body-gothic': ['"Noto Sans JP"', '"Hiragino Kaku Gothic ProN"', '"Yu Gothic"', 'Inter', 'sans-serif'],
                    }
                }
            }
        };
    </script>
    <style>
        /* Google Fonts 読み込み */
        @import url('https://fonts.googleapis.com/css2?family=Hachi+Maru+Pop&display=swap');
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;600;700&display=swap');
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');

        body {
            font-family: 'Hachi Maru Pop', 'Noto Sans JP', 'Inter', sans-serif;
            background-color: #FFFFFF;
            color: #333;
            overflow-wrap: break-word;
            word-break: normal;
        }

        /* 案1：長文・詳細・日時・住所・説明文は読みやすいゴシック体にする */
        .font-readable {
            font-family: 'Noto Sans JP', 'Hiragino Kaku Gothic ProN', 'Yu Gothic', 'Inter', sans-serif;
        }

        /* 横スクロールチップバー用（スクロールバー非表示） */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* 横スクロール右端のフェード演出（続きがあることを直感的に伝える） */
        .scroll-fade-wrapper {
            position: relative;
        }
        .scroll-fade-wrapper::after {
            content: '';
            position: absolute;
            top: 0;
            right: 0;
            width: 28px;
            height: 100%;
            background: linear-gradient(to right, rgba(255, 255, 255, 0), rgba(255, 255, 255, 0.96));
            pointer-events: none;
        }

        /* カレンダーの基本スタイル */
        .calendar-month {
            margin-bottom: 1rem;
            border: 1px solid #e2e8f0;
            border-radius: 0.75rem;
            overflow-x: auto;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.08), 0 2px 4px -1px rgba(0, 0, 0, 0.04);
            background-color: #fff;
        }
        .calendar-weekdays {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            text-align: center;
            font-weight: 600;
            color: #4a5568;
            border-bottom: 1px solid #edf2f7;
            padding: 0.5rem 0;
            background-color: #f7fafc;
        }
        .calendar-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            border-top: 1px solid #edf2f7;
        }
        .calendar-day {
            min-height: 100px;
            border: 1px solid #edf2f7;
            padding: 0.5rem;
            position: relative;
            display: flex;
            flex-direction: column;
            align-items: flex-start;
            overflow: hidden;
        }

        @media (max-width: 640px) {
            .calendar-day {
                min-height: 72px;
                padding: 0.25rem;
            }
            .day-number {
                font-size: 0.85rem;
            }
        }

        @media (max-width: 480px) {
            .calendar-day {
                min-height: 56px;
                padding: 0.15rem;
            }
            .day-number {
                font-size: 0.75rem;
            }
            .calendar-day .event-item {
                font-size: 0.65rem;
                padding: 0.1rem 0.25rem;
            }
        }

        /* カレンダー内のイベントアイテム */
        .calendar-day .event-item {
            background-color: #FFFDD0;
            border: 1px solid transparent;
            border-radius: 9999px;
            padding: 0.25rem 0.65rem;
            margin-bottom: 0.2rem;
            text-align: left;
            display: inline-block;
            max-width: 100%;
            color: #2d3748;
            word-wrap: break-word;
            line-height: 1.25;
            font-size: 0.8rem;
            cursor: pointer;
            transition: filter 0.2s ease, transform 0.15s ease;
        }
        .calendar-day .event-item:hover {
            filter: brightness(0.93);
        }
        .calendar-day .event-item.is-ended {
            background-color: #e5e7eb !important;
            border-color: #d1d5db !important;
            color: #6b7280 !important;
        }
        .calendar-day .event-item.is-ended:hover {
            background-color: #d1d5db !important;
            color: #374151 !important;
        }
        .calendar-day .event-item:hover {
            background-color: #fbbf24;
            color: #7c2d12;
        }
        .calendar-day .event-item.is-ended {
            background-color: #e5e7eb;
            color: #6b7280;
        }
        .calendar-day .event-item.is-ended:hover {
            background-color: #d1d5db;
            color: #374151;
        }

        /* 終了済みイベント全体のグレースケール処理 */
        .event-ended-grayscale {
            filter: grayscale(100%);
        }

        /* リスト・検索カード共通ホバー演出 */
        .event-card-interactive {
            transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
        }
        .event-card-interactive:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 18px -4px rgba(255, 102, 0, 0.14);
            border-color: #FF6600;
        }

        /* ポップアップ（モーダル）のスタイル */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.7);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.25s ease, visibility 0.25s ease;
        }
        .modal-overlay.show {
            opacity: 1;
            visibility: visible;
        }
        .modal-content {
            background-color: white;
            padding: 1.5rem;
            border-radius: 1.25rem;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.25);
            width: 95%;
            max-width: 460px;
            max-height: 90vh;
            overflow-y: auto;
            position: relative;
            transform: translateY(16px);
            transition: transform 0.25s ease;
        }
        .modal-overlay.show .modal-content {
            transform: translateY(0);
        }
        .modal-close-button {
            position: absolute;
            top: 0.75rem;
            right: 0.75rem;
            width: 2rem;
            height: 2rem;
            border-radius: 9999px;
            background-color: #fff7ed;
            border: 1px solid #fed7aa;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.35rem;
            line-height: 1;
            cursor: pointer;
            color: #FF6600;
            transition: background-color 0.2s ease, color 0.2s ease;
            z-index: 10;
        }
        .modal-close-button:hover {
            background-color: #FF6600;
            color: #ffffff;
        }

        @media (max-width: 640px) {
            .modal-content {
                padding: 1rem;
                width: 96%;
            }
        }

        /* ページネーションのドットスタイル */
        .pagination-dot {
            width: 11px;
            height: 11px;
            background-color: #d1d5db;
            border-radius: 50%;
            cursor: pointer;
            transition: background-color 0.2s ease, transform 0.2s ease;
        }
        .pagination-dot:hover {
            transform: scale(1.2);
        }
        .pagination-dot.active {
            background-color: #FF6600;
            transform: scale(1.25);
        }

        /* ナビゲーションのアクティブスタイル */
        .nav-active-green {
            color: #16a34a;
            background-color: #f0fdf4;
            border-radius: 9999px;
            padding: 0.5rem 0.75rem;
        }
    </style>
</head>
<body class="antialiased">


    <!-- メインコンテンツラッパー（案4：スマホ時の外側余白をスリム化して文字横幅を確保） -->
    <div class="min-h-screen flex flex-col items-center px-2 py-4 sm:p-6 lg:p-8">
        <!-- タイトルセクション -->
        <section class="w-full max-w-6xl text-center mb-4 sm:mb-7">
            <h2 class="text-xl sm:text-4xl font-extrabold text-custom-orange mb-1.5 sm:mb-4 tracking-tight">Chiba Event Calendar</h2>
            <div class="w-full flex justify-center items-center my-1.5 sm:my-4">
                <hr class="border-t-2 sm:border-t-4 border-green-500 w-1/6 rounded-full mx-2.5 opacity-75">
                <p class="text-base sm:text-2xl font-bold text-custom-orange whitespace-nowrap">千葉のイベント情報カレンダー</p>
                <hr class="border-t-2 sm:border-t-4 border-green-500 w-1/6 rounded-full mx-2.5 opacity-75">
            </div>
            <!-- データソース通知バッジ -->
            <div id="dataSourceNotice" class="hidden inline-flex items-center gap-1.5 bg-amber-100 text-amber-800 text-[11px] font-semibold font-readable px-2.5 py-0.5 rounded-full border border-amber-300 mt-1">
                <span>テストデータ表示中（10件）</span>
            </div>
        </section>

        <!-- メイン機能コンテナ（案4：スマホ内余白をスリム化） -->
        <section id="mainContentSection" class="w-full max-w-6xl p-2 sm:p-7 mb-10 bg-custom-orange bg-opacity-10 rounded-2xl border border-custom-orange border-opacity-40 space-y-2.5 sm:space-y-4">

            <!-- ========================================== -->
            <!-- 1. 上部：検索＆絞り込みフィルター -->
            <!-- ========================================== -->
            <div class="bg-white rounded-2xl p-2.5 sm:p-5 border border-orange-200 shadow-sm space-y-3">
                <!-- フリーワード検索バー（リアルタイム検索・クリアボタン付き） -->
                <div class="relative">
                    <div class="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-3 text-gray-400">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 103.5 10.5a7.5 7.5 0 0013.15 6.15z"></path>
                        </svg>
                    </div>
                    <input
                        type="text"
                        id="searchInput"
                        placeholder="イベント名・会場・キーワードで検索..."
                        aria-label="キーワード検索"
                        class="w-full pl-9 pr-9 py-2 text-xs sm:text-sm font-readable bg-orange-50/40 border border-orange-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-custom-orange focus:border-custom-orange transition"
                    >
                    <button
                        type="button"
                        id="clearInputBtn"
                        aria-label="検索文字をクリア"
                        class="hidden absolute inset-y-0 right-0 flex items-center pr-3 text-gray-400 hover:text-gray-600"
                    >
                        <span class="text-base font-bold leading-none">&times;</span>
                    </button>
                </div>

                <!-- クイック日程バー（今日・今週末・来週末ワンタップ絞り込み） -->
                <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-0.5">
                    <span class="text-[11px] font-bold text-gray-500 shrink-0">日程：</span>
                    <button
                        id="todayChip"
                        type="button"
                        data-date-filter="today"
                        aria-pressed="false"
                        class="quick-date-chip px-3 py-1 rounded-full text-xs sm:text-sm font-bold whitespace-nowrap transition duration-150 shrink-0 border border-orange-300 bg-orange-50 text-custom-orange hover:bg-orange-100 cursor-pointer select-none flex items-center gap-1"
                    >
                        <span>今日</span>
                        <span id="todayRangeLabel" class="text-[11px] font-normal font-readable opacity-85"></span>
                    </button>
                    <button
                        id="thisWeekendChip"
                        type="button"
                        data-date-filter="thisWeekend"
                        aria-pressed="false"
                        class="quick-date-chip px-3 py-1 rounded-full text-xs sm:text-sm font-bold whitespace-nowrap transition duration-150 shrink-0 border border-orange-300 bg-orange-50 text-custom-orange hover:bg-orange-100 cursor-pointer select-none flex items-center gap-1"
                    >
                        <span>今週末（土日）</span>
                        <span id="thisWeekendRangeLabel" class="text-[11px] font-normal font-readable opacity-85"></span>
                    </button>
                    <button
                        id="nextWeekendChip"
                        type="button"
                        data-date-filter="nextWeekend"
                        aria-pressed="false"
                        class="quick-date-chip px-3 py-1 rounded-full text-xs sm:text-sm font-bold whitespace-nowrap transition duration-150 shrink-0 border border-orange-300 bg-orange-50 text-custom-orange hover:bg-orange-100 cursor-pointer select-none flex items-center gap-1"
                    >
                        <span>来週末（土日）</span>
                        <span id="nextWeekendRangeLabel" class="text-[11px] font-normal font-readable opacity-85"></span>
                    </button>
                </div>

                <!-- エリアチップ（単一選択・横スクロール＋右端フェード） -->
                <div>
                    <div class="flex items-center justify-between mb-1">
                        <span class="text-[11px] font-bold text-gray-500">エリア</span>
                    </div>
                    <div class="scroll-fade-wrapper">
                        <div id="areaChipsContainer" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pr-6 pb-0.5" role="group" aria-label="エリア選択"></div>
                    </div>
                </div>

                <!-- カテゴリチップ（複数選択 OR検索・横スクロール＋右端フェード） -->
                <div>
                    <div class="flex items-center justify-between mb-1">
                        <span class="text-[11px] font-bold text-gray-500">目的・誰と <span class="text-custom-orange font-normal">（複数選択OK）</span></span>
                    </div>
                    <div class="scroll-fade-wrapper">
                        <div id="categoryChipsContainer" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pr-6 pb-0.5" role="group" aria-label="カテゴリ複数選択"></div>
                    </div>
                </div>

                <!-- 詳細フィルター開閉バー ＋ 条件クリア -->
                <div class="pt-2 border-t border-orange-100 flex items-center justify-between gap-2">
                    <button
                        id="toggleDetailFilterBtn"
                        type="button"
                        aria-expanded="false"
                        aria-controls="detailFilterPanel"
                        class="inline-flex items-center gap-1.5 text-xs sm:text-sm font-bold text-gray-700 hover:text-custom-orange py-1 px-1.5 rounded-lg transition"
                    >
                        <span id="detailFilterIcon" class="inline-flex items-center justify-center w-4 h-4 rounded-full bg-custom-orange text-white text-xs font-bold leading-none">+</span>
                        <span>開催月・屋内外でさらに絞り込む</span>
                        <span id="detailActiveCountBadge" class="hidden bg-custom-orange text-white text-[10px] font-bold font-readable px-1.5 py-0.5 rounded-full"></span>
                    </button>
                    <button
                        id="clearSearchButton"
                        type="button"
                        class="text-xs font-bold text-gray-600 bg-gray-100 hover:bg-gray-200 px-2.5 py-1 rounded-lg transition shrink-0"
                    >条件リセット</button>
                </div>

                <!-- アコーディオン詳細パネル（開催月複数チップ ＋ 屋内外チップ） -->
                <div id="detailFilterPanel" class="hidden pt-2.5 border-t border-dashed border-orange-100 space-y-3">
                    <div id="monthChipsRow">
                        <div class="flex items-center justify-between mb-1">
                            <span class="text-[11px] font-bold text-gray-500">開催月 <span class="text-custom-orange font-normal">（複数選択OK）</span></span>
                            <span id="listActiveMonthBadge" class="text-[11px] font-bold text-custom-orange">すべて選択中</span>
                        </div>
                        <div class="scroll-fade-wrapper">
                            <div id="listMonthChipsContainer" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pr-6 pb-0.5" role="group" aria-label="開催月の複数選択"></div>
                        </div>
                    </div>

                    <div>
                        <div class="flex items-center justify-between mb-1">
                            <span class="text-[11px] font-bold text-gray-500">開催場所（屋内・屋外）</span>
                        </div>
                        <div id="locationChipsContainer" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-0.5" role="group" aria-label="開催場所の選択"></div>
                    </div>
                </div>
            </div>

            <!-- ========================================== -->
            <!-- 2. 中段：ステータス＆表示切替コントロールバー -->
            <!-- ========================================== -->
            <div class="bg-white rounded-2xl px-3 py-2.5 sm:px-5 sm:py-3.5 border border-orange-200 shadow-sm flex flex-wrap items-center justify-between gap-2.5">
                <!-- 左側：該当件数 ＋ 終了済みを隠すスイッチ -->
                <div class="flex flex-wrap items-center gap-3 sm:gap-5">
                    <div class="text-sm sm:text-base font-bold text-gray-800">
                        該当：<span id="searchResultCount" class="text-custom-orange text-lg sm:text-xl font-readable">0</span>件
                        <span id="searchModeLabel" class="ml-1 text-xs font-normal text-gray-500"></span>
                    </div>
                    <label for="hidePastEventsToggle" class="inline-flex items-center gap-2 cursor-pointer select-none">
                        <span class="text-xs sm:text-sm font-semibold text-gray-600">終了済みを隠す</span>
                        <span class="relative inline-block w-11 h-6">
                            <input type="checkbox" id="hidePastEventsToggle" class="sr-only peer" checked>
                            <span class="block w-11 h-6 rounded-full bg-gray-300 peer-checked:bg-custom-orange transition duration-200"></span>
                            <span class="absolute left-0.5 top-0.5 w-5 h-5 rounded-full bg-white shadow transition-transform duration-200 peer-checked:translate-x-5"></span>
                        </span>
                    </label>
                </div>

                <!-- 右側：リスト表示 / カレンダー表示 切り替えピルタブ -->
                <div class="inline-flex rounded-full bg-orange-50 p-1 border border-custom-orange shadow-sm ml-auto sm:ml-0" role="group" aria-label="表示形式の切り替え">
                    <button id="listViewBtn" type="button" aria-pressed="true" class="px-3 sm:px-4 py-1.5 text-xs sm:text-sm font-bold rounded-full bg-custom-orange text-white transition duration-200 flex items-center gap-1.5">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                        </svg>
                        <span>リスト表示</span>
                    </button>
                    <button id="calendarViewBtn" type="button" aria-pressed="false" class="px-3 sm:px-4 py-1.5 text-xs sm:text-sm font-bold rounded-full bg-transparent text-custom-orange hover:bg-orange-100 transition duration-200 flex items-center gap-1.5">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
                        </svg>
                        <span>カレンダー表示</span>
                    </button>
                </div>
            </div>

            <!-- ========================================== -->
            <!-- 3. 下段：メイン表示エリア（リスト表示 ／ カレンダー表示） -->
            <!-- ========================================== -->
            <div class="bg-white p-2.5 sm:p-6 rounded-2xl border border-custom-orange border-opacity-40 shadow-sm">
                <!-- カレンダー表示時のみ表示される月移動ナビゲーション -->
                <div id="calendarModeHeader" class="hidden flex flex-col sm:flex-row justify-between items-center gap-2 mb-4 pb-3 border-b border-orange-100">
                    <div class="flex items-center justify-between w-full sm:w-auto gap-2 sm:gap-3">
                        <button id="prevMonth" type="button" class="bg-custom-orange hover:bg-opacity-90 text-white font-bold py-1.5 px-3 sm:px-3.5 rounded-full shadow-sm transition duration-200 text-xs sm:text-sm">
                            &lt; 前の月
                        </button>
                        <div class="flex items-center gap-2">
                            <h4 id="currentMonthYear" class="text-lg sm:text-xl font-bold text-custom-orange"></h4>
                            <button id="resetToCurrentMonthBtn" type="button" class="bg-orange-50 hover:bg-orange-100 text-custom-orange border border-orange-300 font-bold py-1 px-2.5 rounded-full transition duration-200 text-[11px] sm:text-xs">
                                今月
                            </button>
                        </div>
                        <button id="nextMonth" type="button" class="bg-custom-orange hover:bg-opacity-90 text-white font-bold py-1.5 px-3 sm:px-3.5 rounded-full shadow-sm transition duration-200 text-xs sm:text-sm">
                            次の月 &gt;
                        </button>
                    </div>
                    <p id="calendarMonthCountHint" class="text-xs text-gray-500 font-semibold font-readable"></p>
                </div>
                <!-- リスト表示コンテナ（スマホ初期表示・左右スワイプページ切替＆2列グリッドPC対応） -->
                <div id="event-list-wrapper" class="touch-pan-y select-none sm:select-auto">
                    <div id="event-list" class="grid grid-cols-1 md:grid-cols-2 gap-3 transition-opacity duration-150">
                        <p class="text-gray-500 text-center text-base sm:text-lg font-medium py-8 col-span-full">イベントデータを読み込み中...</p>
                    </div>

                    <!-- ページネーションコントロール -->
                    <div id="paginationControls" class="hidden flex-col items-center space-y-2.5 mt-6 pt-4 border-t border-orange-100">
                        <p class="text-[11px] text-gray-400 font-readable sm:hidden">← 左右にスワイプでページ切替 →</p>
                        <div class="flex justify-center items-center space-x-3">
                            <button id="prevPageButton" type="button" class="bg-custom-orange hover:bg-opacity-90 disabled:opacity-40 disabled:pointer-events-none text-white font-bold py-2 px-4 rounded-full shadow-sm transition duration-200 text-xs sm:text-sm" disabled>&lt; 前へ</button>
                            <div id="paginationDots" class="flex flex-wrap justify-center gap-2"></div>
                            <button id="nextPageButton" type="button" class="bg-custom-orange hover:bg-opacity-90 disabled:opacity-40 disabled:pointer-events-none text-white font-bold py-2 px-4 rounded-full shadow-sm transition duration-200 text-xs sm:text-sm" disabled>次へ &gt;</button>
                        </div>
                    </div>
                </div>

                <!-- カレンダー表示コンテナ（PC初期表示） -->
                <div id="event-calendar" class="hidden min-h-80">
                    <p class="text-gray-500 text-center text-xl font-medium py-8">イベントデータを読み込み中...</p>
                </div>
            </div>
        </section>

        <!-- サイト紹介セクション（案2：意味のまとまりごとにinline-blockで自然な改行位置を制御） -->
        <section class="w-full max-w-6xl px-3 py-6 sm:p-8 mb-8">
            <h3 class="text-xl sm:text-3xl font-bold text-custom-orange mb-3 text-center">私たちのサイトについて</h3>
            <p class="text-sm sm:text-lg leading-loose text-custom-orange text-center font-medium font-readable max-w-xl mx-auto">
                <span class="inline-block">ちばイベントカレンダーは、</span><span class="inline-block">千葉の様々なイベント情報が</span><span class="inline-block">すぐに見つかるサイトです。</span><br class="hidden sm:inline">
                <span class="inline-block">ぜひお気に入りのイベントを見つけて、</span><span class="inline-block">お出かけを楽しんでください！</span>
            </p>
        </section>

        <!-- フッターセクション -->
        <footer class="w-full max-w-6xl bg-gray-900 text-white shadow-xl rounded-2xl p-5 text-center mt-4 mb-4">
            <p class="mb-2 text-sm sm:text-base font-readable">&copy; <span id="copyrightYear">2026</span> 千葉イベントカレンダー. All rights reserved.</p>
            <div class="flex justify-center space-x-6 text-xs sm:text-sm font-readable">
                <a href="#" class="text-gray-400 hover:text-white transition duration-300 hover:underline">プライバシーポリシー</a>
                <a href="#" class="text-gray-400 hover:text-white transition duration-300 hover:underline">利用規約</a>
            </div>
        </footer>
    </div>

    <!-- イベント詳細ポップアップ（案1：ゴシック体＋案2：カタマリ改行＋案4：スリム余白） -->
    <div id="eventModal" class="modal-overlay" role="dialog" aria-modal="true" aria-labelledby="modalEventTitle">
        <div class="modal-content text-left">
            <!-- 1. イベントタイトル -->
            <div class="mb-2.5">
                <h3 id="modalEventTitle" class="text-lg sm:text-xl font-extrabold text-custom-orange leading-snug"></h3>
            </div>

            <!-- 2. 左：地域名チップ ｜ 中央：サブタイトル ｜ 右：屋内/屋外チップ -->
            <div id="modalMetaHeaderRow" class="flex items-center justify-between gap-2 mb-3 pb-2.5 border-b border-orange-100">
                <span id="modalEventAreaChip" class="shrink-0 inline-flex items-center px-2.5 py-1 rounded-full text-xs font-bold bg-custom-orange text-white shadow-sm"></span>
                <p id="modalEventSubtitle" class="flex-1 text-center text-xs sm:text-sm font-semibold font-readable text-gray-600 leading-snug line-clamp-2"></p>
                <span id="modalEventLocationChip" class="shrink-0 inline-flex items-center px-2.5 py-1 rounded-full text-xs font-bold bg-orange-50 text-custom-orange border border-orange-300"></span>
            </div>

            <!-- 3. 画像エリア（常時表示・タップで全画面拡大） -->
            <div id="modalImageWrapper" class="mb-3">
                <button id="modalImagePreviewBtn" type="button" class="group relative w-full overflow-hidden rounded-xl border border-orange-200 bg-orange-50/40 block focus:outline-none focus:ring-2 focus:ring-custom-orange" aria-label="画像を全画面で表示">
                    <img id="modalInlineImage" src="" alt="イベントイメージ" class="w-full h-48 sm:h-56 object-cover transition-transform duration-300 group-hover:scale-105">
                    <span class="absolute bottom-2 right-2 bg-black/65 text-white text-[11px] font-bold font-readable px-2.5 py-1 rounded-full flex items-center gap-1 backdrop-blur-xs">
                        <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 8V4m0 0h4M4 4l5 5m11-1V4m0 0h-4m4 0l-5 5M4 16v4m0 0h4m-4 0l5-5m11 5l-5-5m5 5v-4m0 4h-4"></path></svg>
                        タップで拡大
                    </span>
                </button>
            </div>

            <!-- 4. 日時バー（案2：開始日時と終了日時をカタマリごとに改行制御） -->
            <div id="modalDateTimeBox" class="bg-orange-50 border border-orange-200 rounded-xl p-2.5 sm:p-3 mb-2.5">
                <div class="text-[11px] font-bold text-custom-orange mb-0.5">日時</div>
                <p id="modalEventDateTimeRange" class="text-xs sm:text-sm font-bold font-readable text-gray-800 leading-relaxed"></p>
            </div>

            <!-- 5. アクセス（左）＆ 住所・会場（右） ※片方が無い場合はもう片方が全幅に自動拡張 -->
            <div id="modalAccessAddressRow" class="grid grid-cols-1 sm:grid-cols-12 gap-2 mb-2.5">
                <div id="modalAccessBox" class="sm:col-span-5 bg-amber-50/60 border border-orange-200 rounded-xl p-2.5">
                    <div class="text-[11px] font-bold text-custom-orange mb-0.5">アクセス</div>
                    <p id="modalEventAccessInfo" class="text-xs font-readable text-gray-700 leading-relaxed"></p>
                </div>
                <div id="modalVenueAddressBox" class="sm:col-span-7 bg-amber-50/60 border border-orange-200 rounded-xl p-2.5">
                    <div class="text-[11px] font-bold text-custom-orange mb-0.5">会場・住所</div>
                    <p id="modalEventVenue" class="text-xs font-bold font-readable text-gray-800 leading-snug mb-0.5"></p>
                    <p id="modalEventAddress" class="text-xs font-readable text-gray-600 leading-relaxed"></p>
                </div>
            </div>

            <!-- 6. イベント詳細（補足） -->
            <div id="modalSupplementBox" class="bg-white border border-orange-200 rounded-xl p-2.5 sm:p-3 mb-2.5">
                <div class="text-[11px] font-bold text-custom-orange mb-1">イベント詳細（補足）</div>
                <p id="modalEventSupplement" class="text-xs sm:text-sm font-readable text-gray-700 leading-relaxed whitespace-pre-line"></p>
            </div>

            <!-- 7. 予備枠（予備日・おすすめ対象など） -->
            <div id="modalReserveBox" class="bg-orange-50/50 border border-dashed border-orange-300 rounded-xl p-2.5 mb-3.5">
                <div class="text-[11px] font-bold text-custom-orange mb-0.5">予備日・その他</div>
                <p id="modalEventReserveDate" class="text-xs font-readable text-gray-700 leading-relaxed"></p>
                <div id="modalEventRecommendedTags" class="flex flex-wrap gap-1 mt-1.5 font-readable"></div>
            </div>

            <!-- 8. 下部アクションボタン（有効なボタンだけ自動レイアウト・全幅活用） -->
            <div id="modalActionButtonsWrapper" class="space-y-2 pt-1">
                <!-- 上段中央：公式（公式サイト・Instagram共通表記） -->
                <div id="modalOfficialSiteRow" class="flex justify-center">
                    <a id="modalOfficialSiteBtn" href="#" target="_blank" rel="noopener noreferrer" class="w-4/5 sm:w-2/3 py-2.5 px-4 rounded-xl bg-custom-orange hover:bg-opacity-90 active:scale-95 text-white font-bold text-xs sm:text-sm text-center shadow-sm transition flex items-center justify-center gap-1.5">
                        <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"></path></svg>
                        <span>公式</span>
                    </a>
                </div>

                <!-- 下段左右：共有 ＆ Googleマップ（Googleマップが無い場合は共有ボタンが横幅いっぱいに拡張） -->
                <div id="modalBottomActionGrid" class="grid grid-cols-2 gap-2">
                    <button id="modalShareBtn" type="button" class="py-2.5 px-3 rounded-xl bg-amber-50 hover:bg-amber-100 active:scale-95 text-custom-orange border border-orange-300 font-bold text-xs sm:text-sm transition flex items-center justify-center gap-1.5">
                        <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8.684 13.342C8.886 12.938 9 12.482 9 12c0-.482-.114-.938-.316-1.342m0 2.684a3 3 0 110-2.684m0 2.684l6.632 3.316m-6.632-6l6.632-3.316m0 0a3 3 0 105.367-2.684 3 3 0 00-5.367 2.684zm0 9.316a3 3 0 105.368 2.684 3 3 0 00-5.368-2.684z"></path></svg>
                        <span id="modalShareBtnLabel">共有</span>
                    </button>

                    <a id="modalGoogleMapBtn" href="#" target="_blank" rel="noopener noreferrer" class="py-2.5 px-3 rounded-xl bg-white hover:bg-orange-50 active:scale-95 text-gray-800 border border-orange-300 font-bold text-xs sm:text-sm transition flex items-center justify-center gap-1.5">
                        <svg class="w-4 h-4 text-custom-orange shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
                        <span>Googleマップ</span>
                    </a>
                </div>

                <!-- 最下段：閉じるボタン（タイトルに被らずスマホで押しやすい配置） -->
                <div class="pt-1.5">
                    <button id="modalBottomCloseBtn" type="button" class="w-full py-2.5 px-4 rounded-xl bg-gray-100 hover:bg-gray-200 active:scale-95 text-gray-700 font-bold text-xs sm:text-sm transition flex items-center justify-center">
                        閉じる
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- 画像表示ポップアップ -->
    <div id="imageDisplayModal" class="modal-overlay" role="dialog" aria-modal="true" aria-label="イベント画像プレビュー">
        <div class="modal-content !p-0 flex items-center justify-center w-full h-full">
            <button class="modal-close-button" id="closeImageModal" type="button" aria-label="画像を閉じる">&times;</button>
            <img id="modalImageContent" src="" alt="イベント画像" class="w-full h-full object-contain rounded-lg">
        </div>
    </div>

    <script>
        // ==========================================
        // 動作確認用テストデータ（GAS未接続・プレビュー時フォールバック用）
        // ==========================================
        const SAMPLE_TEST_EVENTS = [
            {
                'タイトル': '第12回 千葉みなとクリスマスマーケット',
                'サブタイトル': '海辺のイルミネーションと絶品キッチンカー大集合！',
                '住所': '千葉県千葉市中央区中央港1-20-1',
                '会場アクセス': 'JR京葉線・千葉都市モノレール「千葉みなと駅」徒歩7分',
                '日時': '2026-12-15T10:00:00',
                '終了日時': '2026-12-16T20:00:00',
                '予備日': '雨天決行・荒天中止',
                '補足': '屋外イベント。キッチンカー25台出店、雑貨ワークショップや音楽ライブも同時開催。お子様連れの家族でも一日中楽しめます。',
                'イベントホームページ': 'https://example.com/chibaminato-xmas',
                'おすすめ': 'お子様連れの家族、美味しい食べ物を食べたい',
                '会場': '千葉みなとケーズハーバー周辺広場（屋外）',
                'エリア': '湾岸',
                '画像': 'https://placehold.co/500x720/FF6600/FFFFFF?text=Chiba+Minato%0AXmas+Poster'
            },
            {
                'タイトル': 'かしわクラフト＆フードマルシェ 2026',
                'サブタイトル': '東葛地域のハンドメイド作家と地元グルメが集結',
                '住所': '千葉県柏市若柴175',
                '会場アクセス': 'つくばエクスプレス「柏の葉キャンパス駅」すぐ',
                '日時': '2026-12-19T11:00:00',
                '終了日時': '2026-12-20T17:00:00',
                '予備日': 'なし',
                '補足': '屋内・屋外併用。キャンドル作りや革小物ワークショップなど作る体験が充実。一人で気軽に来れるカフェブースも多数。',
                'イベントホームページ': 'https://example.com/kashiwa-marche',
                'おすすめ': 'ワークショップなど作る体験が出来る、一人で気軽に来れる',
                '会場': '柏の葉キャンパス駅前広場・屋内ホール',
                'エリア': '東葛',
                '画像': 'https://placehold.co/800x500/22C55E/FFFFFF?text=Kashiwa+Craft+Marche'
            },
            {
                'タイトル': 'ふなばしファミリースポーツフェスタ',
                'サブタイトル': 'トップアスリートと一緒に体を動かそう！',
                '住所': '千葉県船橋市習志野台7-5-1',
                '会場アクセス': '東葉高速鉄道「船橋日大前駅」徒歩8分',
                '日時': '2026-12-20T09:30:00',
                '終了日時': '2026-12-20T16:00:00',
                '予備日': 'なし',
                '補足': '屋内アリーナ開催のため雨天安心。有名アスリートによるトークショーや親子参加型の運動アクティビティ体験あり。',
                'イベントホームページ': 'https://example.com/funabashi-sports',
                'おすすめ': '運動を目的をしたアクティビティーを体験出来る、有名人や芸能人に会いたい方',
                '会場': '船橋市総合体育館（船橋アリーナ・屋内）',
                'エリア': '湾岸',
                '画像': 'https://placehold.co/600x600/3B82F6/FFFFFF?text=Funabashi%0ASports+Festa'
            },
            {
                'タイトル': '千葉の歴史・観光オンライン魅力発信セミナー',
                'サブタイトル': '自宅から参加できる千葉の隠れた名所トークイベント',
                '住所': 'オンライン開催（全国どこからでも参加可）',
                '会場アクセス': '申込後にZoom招待URLを送付',
                '日時': '2026-12-24T13:00:00',
                '終了日時': '2026-12-24T14:30:00',
                '予備日': 'なし',
                '補足': 'オンライン開催。カメラオフ・耳だけ参加もOK。一人で気軽に来れる週末の教養講座です。',
                'イベントホームページ': 'https://example.com/chiba-online-seminar',
                'おすすめ': '一人で気軽に来れる',
                '会場': 'オンライン開催（Zoom）',
                'エリア': 'オンライン開催',
                '画像': 'https://placehold.co/500x750/8B5CF6/FFFFFF?text=Chiba+Online%0ASeminar+Flyer'
            },
            {
                'タイトル': '成田山門前 冬の甘味と伝統工芸体験会',
                'サブタイトル': '新年の参拝前に楽しむ和菓子作りと食べ歩き',
                '住所': '千葉県成田市花崎町828-11',
                '会場アクセス': 'JR「成田駅」・京成「京成成田駅」徒歩5分',
                '日時': '2026-12-27T10:30:00',
                '終了日時': '2026-12-27T16:30:00',
                '予備日': 'なし',
                '補足': '屋内会場。老舗和菓子職人による練り切りワークショップと、北総地域の美味しい食べ物を味わえる試食会。',
                'イベントホームページ': 'https://example.com/narita-wagashi',
                'おすすめ': 'ワークショップなど作る体験が出来る、美味しい食べ物を食べたい',
                '会場': 'なごみの米屋 文化ホール（屋内）',
                'エリア': '北総',
                '画像': 'https://placehold.co/800x500/F59E0B/FFFFFF?text=Narita+Wagashi+Experience'
            },
            {
                'タイトル': '九十九里ビーチクリーン＆朝市マルシェ',
                'サブタイトル': '太平洋の朝日を浴びて海辺ウォーク＆新鮮魚介グルメ',
                '住所': '千葉県山武郡九十九里町片貝6928',
                '会場アクセス': 'JR東金線「東金駅」よりバス20分',
                '日時': '2027-01-10T08:30:00',
                '終了日時': '2027-01-10T13:00:00',
                '予備日': '2027-01-17',
                '補足': '屋外開催。浜焼きやイワシ料理などのグルメ屋台と、砂浜ウォーキングアクティビティを開催。',
                'イベントホームページ': 'https://example.com/kujukuri-asaichi',
                'おすすめ': '美味しい食べ物を食べたい、運動を目的をしたアクティビティーを体験出来る',
                '会場': '片貝中央海岸特設会場（屋外）',
                'エリア': '九十九里',
                '画像': 'https://placehold.co/800x500/06B6D4/FFFFFF?text=Kujukuri+Morning+Market'
            },
            {
                'タイトル': '勝浦朝市 新春スペシャル＆ステージライブ',
                'サブタイトル': '400年以上の歴史を持つ朝市で旬の海鮮と芸能人ゲストステージ',
                '住所': '千葉県勝浦市浜勝浦',
                '会場アクセス': 'JR外房線「勝浦駅」徒歩10分',
                '日時': '2027-01-17T08:00:00',
                '終了日時': '2027-01-17T14:00:00',
                '予備日': 'なし',
                '補足': '屋外開催。千葉県出身タレントによるトークライブや地元グルメの振る舞い鍋を実施します。',
                'イベントホームページ': 'https://example.com/katsuura-shinshun',
                'おすすめ': '有名人や芸能人に会いたい方、美味しい食べ物を食べたい',
                '会場': '勝浦朝市通り・特設ステージ（屋外）',
                'エリア': '中房総',
                '画像': 'https://placehold.co/800x500/EC4899/FFFFFF?text=Katsuura+Morning+Market'
            },
            {
                'タイトル': '館山いちご狩り＆フラワーフェスティバル',
                'サブタイトル': '一足早い南房総の春を家族みんなで満喫！',
                '住所': '千葉県館山市大神宮589',
                '会場アクセス': 'JR内房線「館山駅」よりバス25分',
                '日時': '2027-01-24T10:00:00',
                '終了日時': '2027-01-24T15:30:00',
                '予備日': 'なし',
                '補足': '屋内ハウス＆屋外花畑。お子様連れの家族に人気のいちご摘み体験と押し花キーホルダー作り教室。',
                'イベントホームページ': 'https://example.com/tateyama-ichigo',
                'おすすめ': 'お子様連れの家族、ワークショップなど作る体験が出来る',
                '会場': '館山ファミリーパーク周辺（屋内・屋外）',
                'エリア': '南房総',
                '画像': 'https://placehold.co/800x500/EF4444/FFFFFF?text=Tateyama+Strawberry+Festa'
            },
            {
                'タイトル': '幕張メッセ 冬のポップカルチャー＆アイドルフェス',
                'サブタイトル': '話題のアーティスト・芸能人が多数出演する大型屋内フェス',
                '住所': '千葉県千葉市美浜区中瀬2-1',
                '会場アクセス': 'JR京葉線「海浜幕張駅」徒歩5分',
                '日時': '2026-12-29T12:00:00',
                '終了日時': '2026-12-29T20:30:00',
                '予備日': 'なし',
                '補足': '屋内展示ホール開催。サイン会やトークショー、限定フードエリアもあり一人で気軽に来れるイベントです。',
                'イベントホームページ': 'https://example.com/makuhari-popfes',
                'おすすめ': '有名人や芸能人に会いたい方、一人で気軽に来れる',
                '会場': '幕張メッセ 国際展示場（屋内）',
                'エリア': '湾岸',
                '画像': 'https://placehold.co/800x500/6366F1/FFFFFF?text=Makuhari+Pop+Fes'
            },
            {
                'タイトル': '養老渓谷 もみじまつり＆ハイキング',
                'サブタイトル': '色鮮やかな紅葉と地元ジビエ・きのこ汁を楽しむ秋の催し',
                '住所': '千葉県夷隅郡大多喜町葛藤',
                '会場アクセス': '小湊鐵道「養老渓谷駅」徒歩15分',
                '日時': '2026-11-22T09:30:00',
                '終了日時': '2026-11-22T15:30:00',
                '予備日': 'なし',
                '補足': '屋外ハイキングイベント。紅葉ライトアップと地元グルメ屋台を実施しました。',
                'イベントホームページ': 'https://example.com/yorokeikoku-momiji',
                'おすすめ': '運動を目的をしたアクティビティーを体験出来る、美味しい食べ物を食べたい',
                '会場': '養老渓谷公園周辺（屋外）',
                'エリア': '中房総',
                '画像': 'https://placehold.co/800x500/9CA3AF/FFFFFF?text=Yoro+Valley+Autumn+Festa'
            }
        ];

        // ==========================================
        // グローバル状態・定数定義
        // ==========================================
        let allEvents = [];
        let filteredEvents = []; // 現在の検索＆チップフィルターを通過したイベント一覧
        const _initToday = new Date();
        let currentCalendarDate = new Date(_initToday.getFullYear(), _initToday.getMonth(), 1); // アクセス時の現在年月を初期表示
        // スマホ（640px未満）はリスト表示、PC（640px以上）はカレンダー表示をデフォルトに設定
        let currentViewMode = window.innerWidth < 640 ? 'list' : 'calendar';

        // 統合検索フィルター状態
        let currentSearchQuery = '';
        let quickDateFilter = 'none'; // 'none' | 'today' | 'thisWeekend' | 'nextWeekend'
        let selectedArea = 'すべて';
        let selectedCategories = new Set(); // 空の場合は「すべて」扱い（複数選択 OR 検索）
        let selectedMonths = new Set(); // 空の場合は「すべて」扱い（リスト表示時の複数選択 OR 検索：0〜11）
        let selectedLocationType = 'すべて'; // 'すべて' | '屋内' | '屋外'
        let hidePastEvents = true;

        const itemsPerPage = 6;
        let currentPage = 1;

        // クイック日程チップ（今日・今週末・来週末）の日付範囲を取得するヘルパー
        function getQuickDateRange(mode, baseDate) {
            const d = new Date(baseDate.getFullYear(), baseDate.getMonth(), baseDate.getDate());
            if (mode === 'today') {
                const start = new Date(d);
                start.setHours(0, 0, 0, 0);
                const end = new Date(d);
                end.setHours(23, 59, 59, 999);
                return { start, end };
            }

            const day = d.getDay(); // 0:日, 6:土
            const saturday = new Date(d);
            if (day === 0) {
                saturday.setDate(d.getDate() - 1);
            } else {
                saturday.setDate(d.getDate() + (6 - day));
            }
            if (mode === 'nextWeekend') {
                saturday.setDate(saturday.getDate() + 7);
            }
            saturday.setHours(0, 0, 0, 0);

            const sunday = new Date(saturday);
            sunday.setDate(saturday.getDate() + 1);
            sunday.setHours(23, 59, 59, 999);

            return { start: saturday, end: sunday };
        }

        // イベントが指定期間と1日でも重なっているか判定
        function isEventInDateRange(event, rangeStart, rangeEnd) {
            if (!event['日時']) return false;
            const start = new Date(event['日時']);
            if (isNaN(start.getTime())) return false;

            const end = event['終了日時']
                ? new Date(event['終了日時'])
                : new Date(start.getFullYear(), start.getMonth(), start.getDate(), 23, 59, 59);
            const validEnd = isNaN(end.getTime()) ? start : end;

            return start <= rangeEnd && validEnd >= rangeStart;
        }

        // イベントが指定年月（year, month: 0〜11）と1日でも重なっているか判定
        function isEventInMonth(event, year, month) {
            const monthStart = new Date(year, month, 1, 0, 0, 0, 0);
            const monthEnd = new Date(year, month + 1, 0, 23, 59, 59, 999);
            return isEventInDateRange(event, monthStart, monthEnd);
        }

        // イベントが指定月番号（0〜11、年問わず）に1日でも重なっているか判定
        function isEventInAnyMonthNumber(event, monthNum) {
            if (!event['日時']) return false;
            const start = new Date(event['日時']);
            if (isNaN(start.getTime())) return false;
            const end = event['終了日時']
                ? new Date(event['終了日時'])
                : new Date(start.getFullYear(), start.getMonth(), start.getDate(), 23, 59, 59);
            const validEnd = isNaN(end.getTime()) ? start : end;

            for (let y = start.getFullYear(); y <= validEnd.getFullYear(); y++) {
                if (isEventInMonth(event, y, monthNum)) return true;
            }
            return false;
        }

        // エリア定義
        const AREA_OPTIONS = [
            { value: 'すべて', label: 'すべて' },
            { value: '湾岸', label: '湾岸' },
            { value: '東葛', label: '東葛' },
            { value: '北総', label: '北総' },
            { value: '九十九里', label: '九十九里' },
            { value: '中房総', label: '中房総' },
            { value: '南房総', label: '南房総' },
            { value: 'オンライン開催', label: 'オンライン' }
        ];

        // カテゴリ定義（複数重ねがけ OR検索対応）
        const CATEGORY_OPTIONS = [
            {
                id: 'all',
                label: 'すべて',
                sheetNames: [],
                keywords: []
            },
            {
                id: 'family',
                label: '子連れ家族',
                sheetNames: ['お子様連れの家族'],
                keywords: ['家族', '子供', 'こども', '親子', 'キッズ', 'ファミリー']
            },
            {
                id: 'solo',
                label: 'おひとり様',
                sheetNames: ['一人で気軽に来れる'],
                keywords: ['一人', 'ひとり', '気軽', 'ソロ', 'おひとり様']
            },
            {
                id: 'gourmet',
                label: 'グルメ',
                sheetNames: ['美味しい食べ物を食べたい'],
                keywords: ['グルメ', '食', 'フード', '料理', 'レストラン', 'カフェ', '食べ物', '美味しい', 'キッチンカー', 'マルシェ']
            },
            {
                id: 'workshop',
                label: '体験・WS',
                sheetNames: ['ワークショップなど作る体験が出来る'],
                keywords: ['ワークショップ', '体験', '作る', '手作り', '教室', '講座', 'クラフト']
            },
            {
                id: 'sports',
                label: '運動',
                sheetNames: ['運動を目的をしたアクティビティーを体験出来る'],
                keywords: ['運動', 'スポーツ', 'アクティビティ', 'アクティビティー', '体を動かす', 'フィットネス', 'ウォーク', 'ハイキング']
            },
            {
                id: 'celebrity',
                label: '有名人',
                sheetNames: ['有名人や芸能人に会いたい方'],
                keywords: ['有名人', '芸能人', 'アイドル', 'サイン会', '握手会', 'トークショー', 'ファンミーティング', 'タレント', 'アーティスト']
            }
        ];

        // 開催場所定義
        const LOCATION_OPTIONS = [
            { value: 'すべて', label: 'すべて' },
            { value: '屋内', label: '屋内' },
            { value: '屋外', label: '屋外' }
        ];

        // エリアと市町村のマッピング
        const areaCityMap = {
            '東葛': ['白井市', '鎌ケ谷市', '松戸市', '我孫子市', '柏市', '流山市', '野田市'],
            '湾岸': ['千葉市', '習志野市', '船橋市', '市川市', '浦安市'],
            '北総': ['八千代市', '印西市', '佐倉市', '四街道市', '八街市', '酒々井町', '成田市', '栄町', '富里市', '芝山町', '多古町', '神崎町', '香取市', '東庄町'],
            '九十九里': ['銚子市', '旭市', '匝瑳市', '横芝光町', '山武市', '東金市', '九十九里町', '大網白里市', '白子町', '長生村'],
            '中房総': ['市原市', '茂原市', '長柄町', '睦沢町', '一宮町', 'いすみ市', '大多喜町', '御宿町', '勝浦市'],
            '南房総': ['袖ケ浦市', '木更津市', '君津市', '富津市', '鴨川市', '鋸南町', '南房総市', '館山市'],
            'オンライン開催': ['オンライン開催', 'オンライン']
        };

        // ==========================================
        // ユーティリティ関数
        // ==========================================
        function normalizeText(str) {
            if (str === null || str === undefined) return '';
            return String(str).normalize('NFKC').toLowerCase().trim();
        }

        function isSafeHttpUrl(url) {
            if (!url || typeof url !== 'string') return false;
            try {
                const parsed = new URL(url.trim());
                return parsed.protocol === 'http:' || parsed.protocol === 'https:';
            } catch (_) {
                return false;
            }
        }

        function isEventEnded(event, now) {
            const endStr = event['終了日時'];
            const startStr = event['日時'];

            if (endStr) {
                const endDate = new Date(endStr);
                if (!isNaN(endDate.getTime())) {
                    return endDate < now;
                }
            }

            if (startStr) {
                const startDate = new Date(startStr);
                if (!isNaN(startDate.getTime())) {
                    const endOfDay = new Date(
                        startDate.getFullYear(),
                        startDate.getMonth(),
                        startDate.getDate(),
                        23, 59, 59
                    );
                    return endOfDay < now;
                }
            }
            return false;
        }

        function getChipButtonClass(isActive) {
            const base = 'px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-bold whitespace-nowrap transition duration-150 shrink-0 border cursor-pointer select-none';
            if (isActive) {
                return `${base} bg-custom-orange text-white border-custom-orange shadow-sm`;
            }
            return `${base} bg-white text-gray-700 border-orange-200 hover:border-custom-orange hover:text-custom-orange`;
        }

        // 黄金角（137.508度）HSL自動生成による無制限パステルカラー割り当て（同じイベントは常に同じ色）
        function getEventPillColor(event) {
            const key = `${event['タイトル'] || ''}_${event['日時'] || ''}`;
            let hash = 2166136261;
            for (let i = 0; i < key.length; i++) {
                hash ^= key.charCodeAt(i);
                hash = Math.imul(hash, 16777619) >>> 0;
            }
            const hue = Math.round((hash * 137.508) % 360);
            return {
                bg: `hsl(${hue}, 88%, 92%)`,
                border: `hsl(${hue}, 78%, 74%)`,
                text: `hsl(${hue}, 65%, 24%)`
            };
        }

        // ==========================================
        // チップUI描画（エリア・カテゴリ・開催月・屋内外）
        // ==========================================
        function renderAreaChips() {
            const container = document.getElementById('areaChipsContainer');
            if (!container) return;
            container.replaceChildren();

            AREA_OPTIONS.forEach(opt => {
                const isActive = selectedArea === opt.value;
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.textContent = opt.label;
                btn.setAttribute('aria-pressed', String(isActive));
                btn.className = getChipButtonClass(isActive);

                btn.addEventListener('click', () => {
                    selectedArea = opt.value;
                    renderAreaChips();
                    currentPage = 1;
                    applyFiltersAndRender();
                });

                container.appendChild(btn);
            });
        }

        function renderCategoryChips() {
            const container = document.getElementById('categoryChipsContainer');
            if (!container) return;
            container.replaceChildren();

            CATEGORY_OPTIONS.forEach(cat => {
                const isAllChip = cat.id === 'all';
                const isActive = isAllChip ? selectedCategories.size === 0 : selectedCategories.has(cat.id);

                const btn = document.createElement('button');
                btn.type = 'button';
                btn.textContent = cat.label;
                btn.setAttribute('aria-pressed', String(isActive));
                btn.className = getChipButtonClass(isActive);

                btn.addEventListener('click', () => {
                    if (isAllChip) {
                        selectedCategories.clear();
                    } else if (selectedCategories.has(cat.id)) {
                        selectedCategories.delete(cat.id);
                    } else {
                        selectedCategories.add(cat.id);
                    }
                    renderCategoryChips();
                    currentPage = 1;
                    applyFiltersAndRender();
                });

                container.appendChild(btn);
            });
        }

        function updateDetailFilterBadge() {
            const badge = document.getElementById('detailActiveCountBadge');
            if (!badge) return;
            let activeCount = 0;
            if (currentViewMode === 'list' && selectedMonths.size > 0) activeCount += selectedMonths.size;
            if (selectedLocationType !== 'すべて') activeCount += 1;

            if (activeCount > 0) {
                badge.textContent = `${activeCount}件選択中`;
                badge.classList.remove('hidden');
            } else {
                badge.classList.add('hidden');
            }
        }

        function renderLocationChips() {
            const container = document.getElementById('locationChipsContainer');
            if (!container) return;
            container.replaceChildren();

            LOCATION_OPTIONS.forEach(opt => {
                const isActive = selectedLocationType === opt.value;
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.textContent = opt.label;
                btn.setAttribute('aria-pressed', String(isActive));
                btn.className = getChipButtonClass(isActive);

                btn.addEventListener('click', () => {
                    selectedLocationType = opt.value;
                    renderLocationChips();
                    updateDetailFilterBadge();
                    currentPage = 1;
                    applyFiltersAndRender();
                });

                container.appendChild(btn);
            });
        }

        function renderListMonthChips() {
            const container = document.getElementById('listMonthChipsContainer');
            const badge = document.getElementById('listActiveMonthBadge');
            if (!container) return;
            container.replaceChildren();

            if (badge) {
                if (selectedMonths.size === 0) {
                    badge.textContent = 'すべて選択中';
                } else {
                    const sortedLabels = Array.from(selectedMonths)
                        .sort((a, b) => a - b)
                        .map(m => `${m + 1}月`);
                    badge.textContent = `${sortedLabels.join('・')}を選択中`;
                }
            }

            const monthOptions = [
                { value: 'all', label: 'すべて' },
                ...Array.from({ length: 12 }, (_, idx) => ({ value: idx, label: `${idx + 1}月` }))
            ];

            monthOptions.forEach(opt => {
                const isAllChip = opt.value === 'all';
                const isActive = isAllChip ? selectedMonths.size === 0 : selectedMonths.has(opt.value);

                const btn = document.createElement('button');
                btn.type = 'button';
                btn.textContent = opt.label;
                btn.setAttribute('aria-pressed', String(isActive));
                btn.className = getChipButtonClass(isActive);

                btn.addEventListener('click', () => {
                    if (isAllChip) {
                        selectedMonths.clear();
                    } else if (selectedMonths.has(opt.value)) {
                        selectedMonths.delete(opt.value);
                    } else {
                        selectedMonths.add(opt.value);
                        const matchingEvent = allEvents.find(ev => isEventInAnyMonthNumber(ev, opt.value));
                        if (matchingEvent) {
                            const d = new Date(matchingEvent['日時']);
                            currentCalendarDate = new Date(d.getFullYear(), opt.value, 1);
                        } else {
                            currentCalendarDate.setMonth(opt.value);
                        }
                    }

                    renderListMonthChips();
                    updateDetailFilterBadge();
                    currentPage = 1;
                    applyFiltersAndRender();
                });

                container.appendChild(btn);
            });
        }

        // ==========================================
        // 統合フィルタリング＆メイン表示更新（リスト・カレンダー共通）
        // ==========================================
        function applyFiltersAndRender() {
            const now = new Date();
            const activeDateRange = quickDateFilter !== 'none' ? getQuickDateRange(quickDateFilter, now) : null;
            const normalizedQuery = normalizeText(currentSearchQuery);
            const queryTokens = normalizedQuery ? normalizedQuery.split(/\s+/).filter(Boolean) : [];

            const countEl = document.getElementById('searchResultCount');
            const modeLabelEl = document.getElementById('searchModeLabel');

            const hasActiveFilter =
                queryTokens.length > 0 ||
                quickDateFilter !== 'none' ||
                selectedArea !== 'すべて' ||
                selectedCategories.size > 0 ||
                selectedLocationType !== 'すべて' ||
                (currentViewMode === 'list' && selectedMonths.size > 0);

            modeLabelEl.textContent = hasActiveFilter ? '（絞り込み中）' : '（すべて）';

            // 1. 共通フィルター
            const baseFiltered = allEvents.filter(event => {
                if (hidePastEvents && isEventEnded(event, now)) {
                    return false;
                }

                if (activeDateRange && !isEventInDateRange(event, activeDateRange.start, activeDateRange.end)) {
                    return false;
                }

                const title = normalizeText(event['タイトル']);
                const subtitle = normalizeText(event['サブタイトル']);
                const address = normalizeText(event['住所']);
                const venue = normalizeText(event['会場']);
                const supplement = normalizeText(event['補足']);
                const eventArea = normalizeText(event['エリア']);
                const recommended = normalizeText(event['おすすめ']);

                if (queryTokens.length > 0) {
                    const combinedText = `${title} ${subtitle} ${address} ${venue} ${supplement} ${eventArea} ${recommended}`;
                    const matchesAllTokens = queryTokens.every(token => combinedText.includes(token));
                    if (!matchesAllTokens) return false;
                }

                if (selectedArea !== 'すべて') {
                    const normSelectedArea = normalizeText(selectedArea);
                    const cities = (areaCityMap[selectedArea] || []).map(normalizeText);
                    const areaAndAddress = `${eventArea} ${address} ${venue}`;

                    const isAreaMatch =
                        eventArea === normSelectedArea ||
                        areaAndAddress.includes(normSelectedArea) ||
                        cities.some(city => areaAndAddress.includes(city));

                    if (!isAreaMatch) return false;
                }

                if (selectedCategories.size > 0) {
                    const matchesAnyCategory = Array.from(selectedCategories).some(catId => {
                        const catDef = CATEGORY_OPTIONS.find(c => c.id === catId);
                        if (!catDef) return false;

                        const matchesSheetName = catDef.sheetNames.some(sn => recommended.includes(normalizeText(sn)));
                        if (matchesSheetName) return true;

                        const targetFields = `${title} ${subtitle} ${supplement} ${venue} ${recommended}`;
                        return catDef.keywords.some(kw => targetFields.includes(normalizeText(kw)));
                    });

                    if (!matchesAnyCategory) return false;
                }

                if (selectedLocationType !== 'すべて') {
                    const locationTarget = `${venue} ${supplement}`;
                    if (selectedLocationType === '屋内') {
                        const isIndoor = locationTarget.includes('屋内') || locationTarget.includes('室内');
                        if (!isIndoor) return false;
                    } else if (selectedLocationType === '屋外') {
                        const isOutdoor = locationTarget.includes('屋外') || locationTarget.includes('野外');
                        if (!isOutdoor) return false;
                    }
                }

                return true;
            });

            filteredEvents = baseFiltered;

            // 2. 表示モードに応じた描画＆該当件数表示
            if (currentViewMode === 'list') {
                const listTargetEvents = selectedMonths.size === 0
                    ? baseFiltered
                    : baseFiltered.filter(ev =>
                        Array.from(selectedMonths).some(m => isEventInAnyMonthNumber(ev, m))
                    );

                countEl.textContent = String(listTargetEvents.length);
                renderEventList(listTargetEvents, now);
            } else {
                const targetYear = currentCalendarDate.getFullYear();
                const targetMonth = currentCalendarDate.getMonth();
                const monthEvents = baseFiltered.filter(ev => isEventInMonth(ev, targetYear, targetMonth));
                countEl.textContent = String(monthEvents.length);
                renderCalendar(targetYear, targetMonth, baseFiltered);
            }
        }

        // ==========================================
        // リスト表示描画（縦横対応サムネイル＋タイトル1行固定＋常時2行タグ）
        // ==========================================
        function renderEventList(eventsToRender, now) {
            const eventListDiv = document.getElementById('event-list');
            const paginationControls = document.getElementById('paginationControls');
            const paginationDotsContainer = document.getElementById('paginationDots');
            const prevPageButton = document.getElementById('prevPageButton');
            const nextPageButton = document.getElementById('nextPageButton');

            eventListDiv.replaceChildren();
            paginationDotsContainer.replaceChildren();

            if (eventsToRender.length === 0) {
                paginationControls.classList.add('hidden');
                paginationControls.classList.remove('flex');

                const emptyBox = document.createElement('div');
                emptyBox.className = 'col-span-full py-10 px-4 text-center space-y-2';

                const emptyTitle = document.createElement('p');
                emptyTitle.className = 'text-gray-600 text-base sm:text-lg font-bold';
                emptyTitle.textContent = '条件に一致するイベントが見つかりませんでした。';

                const emptyHint = document.createElement('p');
                emptyHint.className = 'text-gray-400 text-xs sm:text-sm font-readable';
                emptyHint.textContent = '別の月やエリアを選ぶか、「条件リセット」をお試しください。';

                emptyBox.appendChild(emptyTitle);
                emptyBox.appendChild(emptyHint);
                eventListDiv.appendChild(emptyBox);
                return;
            }

            const totalPages = Math.ceil(eventsToRender.length / itemsPerPage);
            currentPage = Math.max(1, Math.min(currentPage, totalPages));

            const startIndex = (currentPage - 1) * itemsPerPage;
            const pageEvents = eventsToRender.slice(startIndex, startIndex + itemsPerPage);

            pageEvents.forEach(event => {
                const ended = isEventEnded(event, now);
                const card = document.createElement('article');
                card.className = `event-card-interactive bg-white border ${ended ? 'border-gray-300 event-ended-grayscale opacity-80' : 'border-orange-200'} rounded-2xl p-3.5 sm:p-4 shadow-sm cursor-pointer flex flex-col justify-between gap-2`;
                card.setAttribute('tabindex', '0');
                card.setAttribute('role', 'button');
                card.addEventListener('click', () => showEventDetails(event));
                card.addEventListener('keydown', (e) => {
                    if (e.key === 'Enter' || e.key === ' ') {
                        e.preventDefault();
                        showEventDetails(event);
                    }
                });

                // 1段目：日時バッジ ＋ エリアバッジ ＋ ステータス
                const topRow = document.createElement('div');
                topRow.className = 'flex flex-wrap items-center justify-between gap-2';

                const leftBadges = document.createElement('div');
                leftBadges.className = 'flex flex-wrap items-center gap-1.5';

                const dateBadge = document.createElement('span');
                dateBadge.className = 'inline-block bg-orange-100 text-custom-orange text-xs sm:text-sm font-bold font-readable px-2.5 py-0.5 rounded-lg';
                const parsedDate = event['日時'] ? new Date(event['日時']) : null;
                dateBadge.textContent = parsedDate && !isNaN(parsedDate.getTime())
                    ? parsedDate.toLocaleString('ja-JP', {
                        month: 'numeric',
                        day: 'numeric',
                        weekday: 'short',
                        hour: '2-digit',
                        minute: '2-digit'
                    }) + '〜'
                    : '日時未定';
                leftBadges.appendChild(dateBadge);

                if (event['エリア']) {
                    const areaBadge = document.createElement('span');
                    areaBadge.className = 'inline-block bg-white border border-custom-orange text-custom-orange text-xs font-bold px-2.5 py-0.5 rounded-full';
                    areaBadge.textContent = event['エリア'];
                    leftBadges.appendChild(areaBadge);
                }

                topRow.appendChild(leftBadges);

                if (ended) {
                    const endedBadge = document.createElement('span');
                    endedBadge.className = 'inline-block bg-gray-200 text-gray-700 text-[11px] font-bold font-readable px-2 py-0.5 rounded-full';
                    endedBadge.textContent = '終了';
                    topRow.appendChild(endedBadge);
                }

                // 2段目：タイトル（カード横幅いっぱいで1行固定・改行なし）
                const titleEl = document.createElement('h4');
                titleEl.className = 'text-base sm:text-lg font-extrabold text-gray-900 leading-snug truncate';
                titleEl.textContent = event['タイトル'] || 'タイトルなし';

                // 3段目：左側に会場・補足・常時2行タグ、右側に縦横比対応のサムネイル写真
                const middleRow = document.createElement('div');
                middleRow.className = 'flex items-stretch justify-between gap-3';

                const leftInfoCol = document.createElement('div');
                leftInfoCol.className = 'flex-1 min-w-0 flex flex-col justify-between gap-1.5';

                const textPart = document.createElement('div');
                textPart.className = 'space-y-1';

                if (event['会場']) {
                    const venueEl = document.createElement('p');
                    venueEl.className = 'text-xs sm:text-sm font-semibold font-readable text-gray-600 truncate';
                    venueEl.textContent = `会場：${event['会場']}`;
                    textPart.appendChild(venueEl);
                }

                const summaryText = event['サブタイトル'] || event['補足'] || '';
                if (summaryText) {
                    const descEl = document.createElement('p');
                    descEl.className = 'text-xs sm:text-sm font-readable text-gray-600 line-clamp-2 leading-relaxed';
                    descEl.textContent = summaryText;
                    textPart.appendChild(descEl);
                }

                leftInfoCol.appendChild(textPart);

                // 常時2行分の高さを確保し、最大2つまで1行ずつハッシュタグを表示
                const tagContainer = document.createElement('div');
                tagContainer.className = 'flex flex-col justify-end gap-1 min-h-[2.75rem] pt-1 font-readable';
                const tags = event['おすすめ']
                    ? String(event['おすすめ']).split(/[、,]/).map(t => t.trim()).filter(Boolean).slice(0, 2)
                    : [];
                tags.forEach(tag => {
                    const tagSpan = document.createElement('span');
                    tagSpan.className = 'self-start max-w-full truncate text-[11px] text-gray-500 bg-gray-100 px-2 py-0.5 rounded-md';
                    tagSpan.textContent = `#${tag}`;
                    tagContainer.appendChild(tagSpan);
                });
                leftInfoCol.appendChild(tagContainer);

                middleRow.appendChild(leftInfoCol);

                // 右側サムネイル（縦長・横長・正方形の比率を自動判定し見切れなく表示）
                const thumbUrl = resolveEventImageUrl(event['画像']);
                if (thumbUrl) {
                    const thumbBox = document.createElement('div');
                    thumbBox.className = 'shrink-0 self-center w-[84px] h-[84px] sm:w-[96px] sm:h-[96px] rounded-xl overflow-hidden border border-orange-200 bg-orange-50/40 flex items-center justify-center transition-all duration-150';

                    const thumbImg = document.createElement('img');
                    thumbImg.src = thumbUrl;
                    thumbImg.alt = event['タイトル'] || 'イベントサムネイル';
                    thumbImg.loading = 'lazy';
                    thumbImg.className = 'w-full h-full object-contain';
                    thumbImg.onload = () => {
                        const w = thumbImg.naturalWidth;
                        const h = thumbImg.naturalHeight;
                        if (w && h) {
                            const ratio = w / h;
                            if (ratio < 0.85) {
                                thumbBox.className = 'shrink-0 self-center w-[72px] h-[96px] sm:w-[82px] sm:h-[108px] rounded-xl overflow-hidden border border-orange-200 bg-orange-50/40 flex items-center justify-center transition-all duration-150';
                            } else if (ratio > 1.2) {
                                thumbBox.className = 'shrink-0 self-center w-[104px] h-[74px] sm:w-[118px] sm:h-[82px] rounded-xl overflow-hidden border border-orange-200 bg-orange-50/40 flex items-center justify-center transition-all duration-150';
                            }
                        }
                    };
                    thumbImg.onerror = () => {
                        thumbBox.remove();
                    };

                    thumbBox.appendChild(thumbImg);
                    middleRow.appendChild(thumbBox);
                }

                card.appendChild(topRow);
                card.appendChild(titleEl);
                card.appendChild(middleRow);
                eventListDiv.appendChild(card);
            });

            // ページネーション制御
            if (totalPages > 1) {
                paginationControls.classList.remove('hidden');
                paginationControls.classList.add('flex');

                for (let i = 1; i <= totalPages; i++) {
                    const dot = document.createElement('button');
                    dot.type = 'button';
                    dot.setAttribute('aria-label', `${i}ページ目へ`);
                    dot.className = `pagination-dot ${i === currentPage ? 'active' : ''}`;
                    dot.addEventListener('click', () => {
                        currentPage = i;
                        applyFiltersAndRender();
                    });
                    paginationDotsContainer.appendChild(dot);
                }

                prevPageButton.disabled = currentPage === 1;
                nextPageButton.disabled = currentPage === totalPages;
            } else {
                paginationControls.classList.add('hidden');
                paginationControls.classList.remove('flex');
            }
        }

        // ==========================================
        // カレンダー表示描画（絞り込み済みイベントを月別グリッドに反映）
        // ==========================================
        function renderCalendar(year, month, eventsSource) {
            const eventCalendarDiv = document.getElementById('event-calendar');
            const currentMonthYearHeader = document.getElementById('currentMonthYear');
            const calendarMonthCountHint = document.getElementById('calendarMonthCountHint');

            eventCalendarDiv.replaceChildren();
            currentMonthYearHeader.textContent = new Date(year, month).toLocaleString('ja-JP', {
                year: 'numeric',
                month: 'long'
            });

            const monthContainer = document.createElement('div');
            monthContainer.className = 'calendar-month';

            const weekdaysRow = document.createElement('div');
            weekdaysRow.className = 'calendar-weekdays';
            ['日', '月', '火', '水', '木', '金', '土'].forEach((dayLabel, idx) => {
                const span = document.createElement('span');
                span.textContent = dayLabel;
                if (idx === 0) span.className = 'text-red-500';
                if (idx === 6) span.className = 'text-blue-500';
                weekdaysRow.appendChild(span);
            });

            const grid = document.createElement('div');
            grid.className = 'calendar-grid';

            monthContainer.appendChild(weekdaysRow);
            monthContainer.appendChild(grid);
            eventCalendarDiv.appendChild(monthContainer);

            const firstDayOfMonth = new Date(year, month, 1);
            const lastDayOfMonth = new Date(year, month + 1, 0);
            const numDaysInMonth = lastDayOfMonth.getDate();
            const firstDayOfWeek = firstDayOfMonth.getDay();

            for (let i = 0; i < firstDayOfWeek; i++) {
                const emptyCell = document.createElement('div');
                emptyCell.className = 'calendar-day empty bg-gray-50/50';
                grid.appendChild(emptyCell);
            }

            const now = new Date();
            const isCurrentYearMonth = now.getFullYear() === year && now.getMonth() === month;
            const todayDateNum = now.getDate();
            const monthHitCount = eventsSource.filter(ev => isEventInMonth(ev, year, month)).length;

            for (let day = 1; day <= numDaysInMonth; day++) {
                const isToday = isCurrentYearMonth && day === todayDateNum;
                const dayCell = document.createElement('div');
                dayCell.className = isToday ? 'calendar-day bg-orange-50/40' : 'calendar-day';

                const dayNumDiv = document.createElement('div');
                if (isToday) {
                    dayNumDiv.className = 'day-number inline-flex items-center justify-center w-6 h-6 sm:w-7 sm:h-7 rounded-full bg-custom-orange text-white font-bold font-readable mb-1 shadow-xs';
                } else {
                    dayNumDiv.className = 'day-number font-semibold font-readable text-gray-700 mb-1';
                }
                dayNumDiv.textContent = String(day);
                dayCell.appendChild(dayNumDiv);

                const dayStart = new Date(year, month, day, 0, 0, 0, 0);
                const dayEnd = new Date(year, month, day, 23, 59, 59, 999);
                const dayEvents = eventsSource.filter(event => isEventInDateRange(event, dayStart, dayEnd));

                dayEvents.forEach(event => {
                    const ended = isEventEnded(event, now);
                    const eventItem = document.createElement('button');
                    eventItem.type = 'button';
                    eventItem.className = `event-item font-readable ${ended ? 'is-ended' : ''}`;
                    if (!ended) {
                        const palette = getEventPillColor(event);
                        eventItem.style.backgroundColor = palette.bg;
                        eventItem.style.borderColor = palette.border;
                        eventItem.style.color = palette.text;
                    }
                    eventItem.textContent = event['タイトル'] || 'イベント';
                    eventItem.addEventListener('click', () => showEventDetails(event));
                    dayCell.appendChild(eventItem);
                });

                grid.appendChild(dayCell);
            }

            if (calendarMonthCountHint) {
                calendarMonthCountHint.textContent = monthHitCount > 0
                    ? `この月の該当イベント：${monthHitCount}件`
                    : 'この月の該当イベントはありません';
            }
        }

        // ==========================================
        // 表示モード切替（リスト表示 ⇄ カレンダー表示）
        // ==========================================
        function syncViewSwitcherUI() {
            const listViewBtn = document.getElementById('listViewBtn');
            const calendarViewBtn = document.getElementById('calendarViewBtn');
            const listWrapper = document.getElementById('event-list-wrapper');
            const calendarDiv = document.getElementById('event-calendar');
            const calendarModeHeader = document.getElementById('calendarModeHeader');
            const monthChipsRow = document.getElementById('monthChipsRow');

            const activeClass = 'px-3 sm:px-4 py-1.5 text-xs sm:text-sm font-bold rounded-full bg-custom-orange text-white transition duration-200 flex items-center gap-1.5';
            const inactiveClass = 'px-3 sm:px-4 py-1.5 text-xs sm:text-sm font-bold rounded-full bg-transparent text-custom-orange hover:bg-orange-100 transition duration-200 flex items-center gap-1.5';

            if (currentViewMode === 'list') {
                listViewBtn.className = activeClass;
                listViewBtn.setAttribute('aria-pressed', 'true');
                calendarViewBtn.className = inactiveClass;
                calendarViewBtn.setAttribute('aria-pressed', 'false');

                listWrapper.classList.remove('hidden');
                calendarDiv.classList.add('hidden');
                calendarModeHeader.classList.add('hidden');
                if (monthChipsRow) monthChipsRow.classList.remove('hidden');
            } else {
                calendarViewBtn.className = activeClass;
                calendarViewBtn.setAttribute('aria-pressed', 'true');
                listViewBtn.className = inactiveClass;
                listViewBtn.setAttribute('aria-pressed', 'false');

                listWrapper.classList.add('hidden');
                calendarDiv.classList.remove('hidden');
                calendarModeHeader.classList.remove('hidden');
                if (monthChipsRow) monthChipsRow.classList.add('hidden');
            }
            updateDetailFilterBadge();
        }

        function switchViewMode(mode) {
            if (mode !== 'list' && mode !== 'calendar') return;
            currentViewMode = mode;
            syncViewSwitcherUI();
            applyFiltersAndRender();
        }

        // ==========================================
        // データ取得（GAS API ＋ テストデータ自動フォールバック）
        // ==========================================
        async function fetchEventsFromGoogleSheet() {
            const eventListDiv = document.getElementById('event-list');
            const eventCalendarDiv = document.getElementById('event-calendar');
            const dataSourceNotice = document.getElementById('dataSourceNotice');

            const gasWebAppUrl = 'https://script.google.com/macros/s/AKfycbxHUxFv9sF6QGlbmSDIrMFz8USEiXAu83zBv8DukwAFBFpVerjpXdSXMqAgmyFcnWLQXA/exec';

            const applyLoadedEvents = (events, isFallback) => {
                allEvents = [...events].sort((a, b) => new Date(a['日時']) - new Date(b['日時']));
                if (isFallback && dataSourceNotice) {
                    dataSourceNotice.classList.remove('hidden');
                }
                applyFiltersAndRender();
                openEventFromUrlParam();
            };

            try {
                if (!gasWebAppUrl.startsWith('https://script.google.com/macros/s/') || !gasWebAppUrl.endsWith('/exec')) {
                    throw new Error('GAS URL設定未完了');
                }
                const response = await fetch(gasWebAppUrl);
                if (!response.ok) {
                    throw new Error(`HTTPエラー (${response.status})`);
                }
                const data = await response.json();
                if (!Array.isArray(data) || data.length === 0) {
                    throw new Error('空データ');
                }
                applyLoadedEvents(data, false);
            } catch (_) {
                // プレビュー環境やオフライン時はテストデータを自動適用
                if (Array.isArray(SAMPLE_TEST_EVENTS) && SAMPLE_TEST_EVENTS.length > 0) {
                    applyLoadedEvents(SAMPLE_TEST_EVENTS, true);
                } else {
                    const errorText = 'イベントの読み込み中に問題が発生しました。後でもう一度お試しください。';
                    eventListDiv.textContent = errorText;
                    eventCalendarDiv.textContent = errorText;
                }
            }
        }

        // ==========================================
        // 詳細モーダル＆画像モーダル制御
        // ==========================================
        const eventModal = document.getElementById('eventModal');
        const imageDisplayModal = document.getElementById('imageDisplayModal');
        const closeImageModalButton = document.getElementById('closeImageModal');
        const modalImageContent = document.getElementById('modalImageContent');
        let currentModalEvent = null;

        // Google Drive URLをサムネイルURLへ安全に変換
        function resolveEventImageUrl(rawUrl) {
            if (!rawUrl || rawUrl === 'なし') return '';
            const trimmed = String(rawUrl).trim();
            const match = trimmed.match(/(?:file\/d\/|open\?id=|id=)([a-zA-Z0-9_-]+)/);
            if (match && match[1] && trimmed.includes('drive.google.com')) {
                return `https://drive.google.com/thumbnail?id=${match[1]}&sz=w1000`;
            }
            return isSafeHttpUrl(trimmed) ? trimmed : '';
        }

        // 屋内/屋外ラベルの抽出
        function detectLocationLabel(event) {
            const target = `${event['会場'] || ''} ${event['補足'] || ''}`;
            const hasIndoor = target.includes('屋内') || target.includes('室内');
            const hasOutdoor = target.includes('屋外') || target.includes('野外');
            if (hasIndoor && hasOutdoor) return '屋内・屋外';
            if (hasIndoor) return '屋内';
            if (hasOutdoor) return '屋外';
            return '';
        }

        // 案2：日時フォーマット（開始〜終了をカタマリごとに分けて不自然な位置で切れないよう整形）
        function getModalDateTimeParts(event) {
            const startRaw = event['日時'];
            const endRaw = event['終了日時'];
            if (!startRaw || startRaw === 'なし') return null;

            const startDate = new Date(startRaw);
            if (isNaN(startDate.getTime())) return { startPart: String(startRaw), endPart: '' };

            const startStr = startDate.toLocaleString('ja-JP', {
                year: 'numeric',
                month: 'long',
                day: 'numeric',
                weekday: 'short',
                hour: '2-digit',
                minute: '2-digit'
            });

            if (!endRaw || endRaw === 'なし') return { startPart: startStr, endPart: '' };

            const endDate = new Date(endRaw);
            if (isNaN(endDate.getTime())) return { startPart: startStr, endPart: String(endRaw) };

            const isSameDay =
                startDate.getFullYear() === endDate.getFullYear() &&
                startDate.getMonth() === endDate.getMonth() &&
                startDate.getDate() === endDate.getDate();

            const endStr = isSameDay
                ? endDate.toLocaleTimeString('ja-JP', { hour: '2-digit', minute: '2-digit' })
                : endDate.toLocaleString('ja-JP', {
                    year: 'numeric',
                    month: 'long',
                    day: 'numeric',
                    weekday: 'short',
                    hour: '2-digit',
                    minute: '2-digit'
                });

            return { startPart: startStr, endPart: endStr };
        }

        // 共有用のプレーンテキスト日時文字列
        function formatModalDateTimePlain(event) {
            const parts = getModalDateTimeParts(event);
            if (!parts) return '';
            return parts.endPart ? `${parts.startPart} 〜 ${parts.endPart}` : parts.startPart;
        }

        // 有効な文字列値かチェック（「なし」「未定」等は空扱い）
        function getCleanValue(val) {
            if (val === null || val === undefined) return '';
            const s = String(val).trim();
            if (!s || s === 'なし' || s === '無し' || s === 'null' || s === 'undefined') return '';
            return s;
        }

        // イベント固有の共有用スラッグIDを生成（タイトル＋開始日）
        function buildEventShareId(event) {
            const title = getCleanValue(event['タイトル']) || 'event';
            const rawDate = getCleanValue(event['日時']);
            const datePart = rawDate ? rawDate.slice(0, 10) : '';
            return [title, datePart].filter(Boolean).join('_');
        }

        // 共有用の千葉イベントカレンダー個別URLを生成
        function buildEventShareUrl(event) {
            try {
                const url = new URL(window.location.href);
                url.searchParams.set('event', buildEventShareId(event));
                return url.toString();
            } catch (_) {
                return window.location.href;
            }
        }

        // ブラウザのアドレスバーURLを同期（モーダル開閉時に ?event= を付与・削除）
        function syncBrowserEventUrl(eventOrNull) {
            try {
                if (!window.history || !window.history.replaceState) return;
                const url = new URL(window.location.href);
                if (eventOrNull) {
                    url.searchParams.set('event', buildEventShareId(eventOrNull));
                } else {
                    url.searchParams.delete('event');
                }
                window.history.replaceState(null, '', url.toString());
            } catch (_) {
                // sandbox環境などでhistory操作が制限される場合は無視
            }
        }

        // URLパラメータ（?event=...）が指定されていれば該当イベントの詳細モーダルを自動で開く
        function openEventFromUrlParam() {
            try {
                const params = new URLSearchParams(window.location.search);
                const targetId = params.get('event');
                if (!targetId || allEvents.length === 0) return;

                const matchedEvent = allEvents.find(ev => buildEventShareId(ev) === targetId)
                    || allEvents.find(ev => getCleanValue(ev['タイトル']) === targetId);

                if (matchedEvent) {
                    const startDate = new Date(matchedEvent['日時']);
                    if (!isNaN(startDate.getTime())) {
                        currentCalendarDate = new Date(startDate.getFullYear(), startDate.getMonth(), 1);
                        if (currentViewMode === 'calendar') {
                            applyFiltersAndRender();
                        }
                    }
                    showEventDetails(matchedEvent);
                }
            } catch (_) {
                // URL解析エラー時は通常表示のまま
            }
        }

        // イベント詳細モーダルを表示（空データは非表示にし残りの枠を最大限活用）
        function showEventDetails(event) {
            currentModalEvent = event;
            syncBrowserEventUrl(event);
            const ended = isEventEnded(event, new Date());
            const modalContentBox = eventModal.querySelector('.modal-content');
            if (modalContentBox) {
                modalContentBox.classList.toggle('event-ended-grayscale', ended);
            }

            // 1. タイトル
            const titleEl = document.getElementById('modalEventTitle');
            const cleanTitle = getCleanValue(event['タイトル']) || 'イベント詳細';
            titleEl.textContent = ended ? `【終了】${cleanTitle}` : cleanTitle;

            // 2. メタ行（地域チップ・サブタイトル・屋内外チップ）
            const metaRow = document.getElementById('modalMetaHeaderRow');
            const areaChip = document.getElementById('modalEventAreaChip');
            const subtitleEl = document.getElementById('modalEventSubtitle');
            const locChip = document.getElementById('modalEventLocationChip');

            const areaVal = getCleanValue(event['エリア']);
            const subVal = getCleanValue(event['サブタイトル']);
            const locVal = detectLocationLabel(event);

            if (areaVal) {
                areaChip.textContent = areaVal;
                areaChip.classList.remove('hidden');
            } else {
                areaChip.classList.add('hidden');
            }

            if (subVal) {
                subtitleEl.textContent = subVal;
                subtitleEl.classList.remove('hidden');
            } else {
                subtitleEl.classList.add('hidden');
            }

            if (locVal) {
                locChip.textContent = locVal;
                locChip.classList.remove('hidden');
            } else {
                locChip.classList.add('hidden');
            }

            if (!areaVal && !subVal && !locVal) {
                metaRow.classList.add('hidden');
            } else {
                metaRow.classList.remove('hidden');
            }

            // 3. 画像エリア（未登録・読み込み失敗時は枠ごと非表示）
            const imgWrapper = document.getElementById('modalImageWrapper');
            const inlineImg = document.getElementById('modalInlineImage');
            const imgPreviewBtn = document.getElementById('modalImagePreviewBtn');
            const resolvedImgUrl = resolveEventImageUrl(event['画像']);

            if (resolvedImgUrl) {
                inlineImg.src = resolvedImgUrl;
                inlineImg.onerror = () => {
                    imgWrapper.classList.add('hidden');
                };
                imgWrapper.classList.remove('hidden');
                imgPreviewBtn.onclick = () => showImageModal(resolvedImgUrl);
            } else {
                inlineImg.src = '';
                imgWrapper.classList.add('hidden');
            }

            // 4. 日時バー（案2：開始日時〜 と 終了日時 をそれぞれinline-blockのカタマリに）
            const dateTimeBox = document.getElementById('modalDateTimeBox');
            const dateTimeRangeEl = document.getElementById('modalEventDateTimeRange');
            const dtParts = getModalDateTimeParts(event);
            dateTimeRangeEl.replaceChildren();
            if (dtParts) {
                const startSpan = document.createElement('span');
                startSpan.className = 'inline-block';
                startSpan.textContent = dtParts.endPart ? `${dtParts.startPart} 〜 ` : dtParts.startPart;
                dateTimeRangeEl.appendChild(startSpan);

                if (dtParts.endPart) {
                    const endSpan = document.createElement('span');
                    endSpan.className = 'inline-block';
                    endSpan.textContent = dtParts.endPart;
                    dateTimeRangeEl.appendChild(endSpan);
                }
                dateTimeBox.classList.remove('hidden');
            } else {
                dateTimeBox.classList.add('hidden');
            }

            // 5. アクセス ＆ 会場・住所（片方だけの場合はもう片方を全幅12カラムに拡張）
            const accessAddressRow = document.getElementById('modalAccessAddressRow');
            const accessBox = document.getElementById('modalAccessBox');
            const accessInfoEl = document.getElementById('modalEventAccessInfo');
            const venueAddressBox = document.getElementById('modalVenueAddressBox');
            const venueEl = document.getElementById('modalEventVenue');
            const addressEl = document.getElementById('modalEventAddress');

            const accessVal = getCleanValue(event['会場アクセス']);
            const venueVal = getCleanValue(event['会場']);
            const addressVal = getCleanValue(event['住所']);
            const hasVenueOrAddr = Boolean(venueVal || addressVal);

            if (accessVal) {
                accessInfoEl.textContent = accessVal;
                accessBox.classList.remove('hidden');
                accessBox.className = hasVenueOrAddr
                    ? 'sm:col-span-5 bg-amber-50/60 border border-orange-200 rounded-xl p-2.5'
                    : 'sm:col-span-12 bg-amber-50/60 border border-orange-200 rounded-xl p-2.5';
            } else {
                accessBox.classList.add('hidden');
            }

            if (hasVenueOrAddr) {
                venueEl.textContent = venueVal;
                venueEl.classList.toggle('hidden', !venueVal);
                addressEl.textContent = addressVal;
                addressEl.classList.toggle('hidden', !addressVal);
                venueAddressBox.classList.remove('hidden');
                venueAddressBox.className = accessVal
                    ? 'sm:col-span-7 bg-amber-50/60 border border-orange-200 rounded-xl p-2.5'
                    : 'sm:col-span-12 bg-amber-50/60 border border-orange-200 rounded-xl p-2.5';
            } else {
                venueAddressBox.classList.add('hidden');
            }

            accessAddressRow.classList.toggle('hidden', !accessVal && !hasVenueOrAddr);

            // 6. イベント詳細（補足）
            const supplementBox = document.getElementById('modalSupplementBox');
            const supplementEl = document.getElementById('modalEventSupplement');
            const suppVal = getCleanValue(event['補足']);
            if (suppVal) {
                supplementEl.textContent = suppVal;
                supplementBox.classList.remove('hidden');
            } else {
                supplementBox.classList.add('hidden');
            }

            // 7. 予備枠（予備日・おすすめタグ）
            const reserveBox = document.getElementById('modalReserveBox');
            const reserveEl = document.getElementById('modalEventReserveDate');
            const recTagsContainer = document.getElementById('modalEventRecommendedTags');
            const reserveVal = getCleanValue(event['予備日']);
            const recVal = getCleanValue(event['おすすめ']);

            recTagsContainer.replaceChildren();
            if (recVal) {
                recVal.split(/[、,]/).map(t => t.trim()).filter(Boolean).forEach(tag => {
                    const span = document.createElement('span');
                    span.className = 'inline-block bg-white border border-orange-200 text-custom-orange text-[11px] font-bold px-2 py-0.5 rounded-full';
                    span.textContent = `#${tag}`;
                    recTagsContainer.appendChild(span);
                });
            }

            if (reserveVal) {
                reserveEl.textContent = `予備日：${reserveVal}`;
                reserveEl.classList.remove('hidden');
            } else {
                reserveEl.classList.add('hidden');
            }

            reserveBox.classList.toggle('hidden', !reserveVal && !recVal);

            // 8. 下部アクションボタン（公式サイト・共有・Googleマップ）
            const officialSiteRow = document.getElementById('modalOfficialSiteRow');
            const officialSiteBtn = document.getElementById('modalOfficialSiteBtn');
            const bottomActionGrid = document.getElementById('modalBottomActionGrid');
            const googleMapBtn = document.getElementById('modalGoogleMapBtn');
            const shareBtnLabel = document.getElementById('modalShareBtnLabel');

            shareBtnLabel.textContent = '共有';

            const hpUrl = getCleanValue(event['イベントホームページ']);
            if (isSafeHttpUrl(hpUrl)) {
                officialSiteBtn.href = hpUrl;
                officialSiteRow.classList.remove('hidden');
            } else {
                officialSiteRow.classList.add('hidden');
            }

            const mapQuerySource = addressVal || venueVal;
            const isOnlineOnly = !mapQuerySource || (mapQuerySource.includes('オンライン') && !addressVal);
            if (!isOnlineOnly) {
                googleMapBtn.href = `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(mapQuerySource)}`;
                googleMapBtn.classList.remove('hidden');
                bottomActionGrid.className = 'grid grid-cols-2 gap-2';
            } else {
                googleMapBtn.classList.add('hidden');
                bottomActionGrid.className = 'grid grid-cols-1 gap-2';
            }

            eventModal.classList.add('show');
        }

        // スマホ標準共有シート（Web Share API）またはクリップボードコピー（千葉イベントカレンダーの個別URLを共有）
        async function handleShareCurrentEvent() {
            if (!currentModalEvent) return;
            const shareBtnLabel = document.getElementById('modalShareBtnLabel');
            const title = getCleanValue(currentModalEvent['タイトル']) || '千葉イベント情報';
            const dt = formatModalDateTimePlain(currentModalEvent);
            const venue = getCleanValue(currentModalEvent['会場']);
            const shareUrl = buildEventShareUrl(currentModalEvent);
            const shareText = [
                `【千葉イベントカレンダー】${title}`,
                dt ? `日時: ${dt}` : '',
                venue ? `会場: ${venue}` : ''
            ].filter(Boolean).join('\n');

            if (navigator.share) {
                try {
                    await navigator.share({
                        title: `${title} | 千葉イベントカレンダー`,
                        text: shareText,
                        url: shareUrl
                    });
                    return;
                } catch (err) {
                    if (err && err.name === 'AbortError') return;
                }
            }

            // PCなどWeb Share API非対応環境ではテキスト＋個別URLをコピー
            try {
                const copyPayload = `${shareText}\n${shareUrl}`;
                const tempTextarea = document.createElement('textarea');
                tempTextarea.value = copyPayload;
                tempTextarea.style.position = 'fixed';
                tempTextarea.style.opacity = '0';
                document.body.appendChild(tempTextarea);
                tempTextarea.select();
                document.execCommand('copy');
                document.body.removeChild(tempTextarea);

                if (shareBtnLabel) {
                    shareBtnLabel.textContent = 'URLコピー完了！';
                    setTimeout(() => {
                        shareBtnLabel.textContent = '共有';
                    }, 2000);
                }
            } catch (_) {
                // コピー失敗時は何もしない
            }
        }

        function closeEventDetails() {
            eventModal.classList.remove('show');
            const modalContentBox = eventModal.querySelector('.modal-content');
            if (modalContentBox) {
                modalContentBox.classList.remove('event-ended-grayscale');
            }
            syncBrowserEventUrl(null);
            currentModalEvent = null;
        }

        function showImageModal(imageUrl) {
            modalImageContent.src = imageUrl;
            modalImageContent.onerror = () => {
                modalImageContent.src = 'https://placehold.co/600x400/CCCCCC/666666?text=画像なし';
            };
            imageDisplayModal.classList.add('show');
        }

        function closeImageModal() {
            imageDisplayModal.classList.remove('show');
            modalImageContent.src = '';
            modalImageContent.onerror = null;
        }

        // 現在のページに対応するナビゲーションリンクをハイライト
        function highlightCurrentPageNav() {
            const currentPath = window.location.pathname.split('/').pop();
            const navHome = document.getElementById('navHome');
            const navSubmit = document.getElementById('navSubmit');
            [navHome, navSubmit].forEach(nav => nav && nav.classList.remove('nav-active-green'));
            if (currentPath === 'saikyou.html' || currentPath === '') {
                navHome && navHome.classList.add('nav-active-green');
            } else if (currentPath === 'betupe-zi.html') {
                navSubmit && navSubmit.classList.add('nav-active-green');
            }
        }

        // ==========================================
        // 初期化＆イベントリスナー登録
        // ==========================================
        document.addEventListener('DOMContentLoaded', () => {
            const copyrightYearEl = document.getElementById('copyrightYear');
            if (copyrightYearEl) {
                copyrightYearEl.textContent = String(new Date().getFullYear());
            }

            // クイック日程チップ（今日・今週末・来週末）の日付ラベル初期化
            const initNow = new Date();
            const todayRange = getQuickDateRange('today', initNow);
            const thisWeekendRange = getQuickDateRange('thisWeekend', initNow);
            const nextWeekendRange = getQuickDateRange('nextWeekend', initNow);

            const todayRangeLabel = document.getElementById('todayRangeLabel');
            if (todayRangeLabel) {
                todayRangeLabel.textContent = `(${todayRange.start.getMonth() + 1}/${todayRange.start.getDate()})`;
            }
            const weekendRangeLabel = document.getElementById('thisWeekendRangeLabel');
            if (weekendRangeLabel) {
                const satStr = `${thisWeekendRange.start.getMonth() + 1}/${thisWeekendRange.start.getDate()}`;
                const sunStr = `${thisWeekendRange.end.getMonth() + 1}/${thisWeekendRange.end.getDate()}`;
                weekendRangeLabel.textContent = `(${satStr}・${sunStr})`;
            }
            const nextWeekendRangeLabel = document.getElementById('nextWeekendRangeLabel');
            if (nextWeekendRangeLabel) {
                const satStr = `${nextWeekendRange.start.getMonth() + 1}/${nextWeekendRange.start.getDate()}`;
                const sunStr = `${nextWeekendRange.end.getMonth() + 1}/${nextWeekendRange.end.getDate()}`;
                nextWeekendRangeLabel.textContent = `(${satStr}・${sunStr})`;
            }

            // チップUIの初期描画
            renderAreaChips();
            renderCategoryChips();
            renderListMonthChips();
            renderLocationChips();

            // 画面幅に応じた初期表示モード同期
            syncViewSwitcherUI();

            // 表示切替ボタン（リスト表示 / カレンダー表示）
            const listViewBtn = document.getElementById('listViewBtn');
            const calendarViewBtn = document.getElementById('calendarViewBtn');
            if (listViewBtn) {
                listViewBtn.addEventListener('click', () => switchViewMode('list'));
            }
            if (calendarViewBtn) {
                calendarViewBtn.addEventListener('click', () => switchViewMode('calendar'));
            }

            // キーワード検索入力・クリア制御（リアルタイム検索）
            const searchInput = document.getElementById('searchInput');
            const clearInputBtn = document.getElementById('clearInputBtn');
            let searchDebounceTimer = null;

            const syncInputClearButton = () => {
                if (!searchInput || !clearInputBtn) return;
                if (searchInput.value.trim().length > 0) {
                    clearInputBtn.classList.remove('hidden');
                } else {
                    clearInputBtn.classList.add('hidden');
                }
            };

            if (searchInput) {
                searchInput.addEventListener('input', () => {
                    syncInputClearButton();
                    clearTimeout(searchDebounceTimer);
                    searchDebounceTimer = setTimeout(() => {
                        currentSearchQuery = searchInput.value;
                        currentPage = 1;
                        applyFiltersAndRender();
                    }, 180);
                });

                searchInput.addEventListener('keydown', (e) => {
                    if (e.key === 'Enter') {
                        e.preventDefault();
                        clearTimeout(searchDebounceTimer);
                        currentSearchQuery = searchInput.value;
                        currentPage = 1;
                        applyFiltersAndRender();
                    }
                });
            }

            if (clearInputBtn && searchInput) {
                clearInputBtn.addEventListener('click', () => {
                    searchInput.value = '';
                    currentSearchQuery = '';
                    syncInputClearButton();
                    currentPage = 1;
                    applyFiltersAndRender();
                    searchInput.focus();
                });
            }

            // クイック日程チップ（今日・今週末・来週末）排他切替制御
            const quickDateChips = document.querySelectorAll('.quick-date-chip');
            const syncQuickDateChipsUI = () => {
                const activeCls = 'quick-date-chip px-3 py-1 rounded-full text-xs sm:text-sm font-bold whitespace-nowrap transition duration-150 shrink-0 border border-custom-orange bg-custom-orange text-white shadow-sm cursor-pointer select-none flex items-center gap-1';
                const inactiveCls = 'quick-date-chip px-3 py-1 rounded-full text-xs sm:text-sm font-bold whitespace-nowrap transition duration-150 shrink-0 border border-orange-300 bg-orange-50 text-custom-orange hover:bg-orange-100 cursor-pointer select-none flex items-center gap-1';
                quickDateChips.forEach(chip => {
                    const isSelected = chip.dataset.dateFilter === quickDateFilter;
                    chip.setAttribute('aria-pressed', String(isSelected));
                    chip.className = isSelected ? activeCls : inactiveCls;
                });
            };

            quickDateChips.forEach(chip => {
                chip.addEventListener('click', () => {
                    const targetMode = chip.dataset.dateFilter;
                    quickDateFilter = (quickDateFilter === targetMode) ? 'none' : targetMode;
                    syncQuickDateChipsUI();
                    if (quickDateFilter !== 'none') {
                        const range = getQuickDateRange(quickDateFilter, new Date());
                        currentCalendarDate = new Date(range.start.getFullYear(), range.start.getMonth(), 1);
                    }
                    currentPage = 1;
                    applyFiltersAndRender();
                });
            });

            // 詳細フィルターアコーディオン開閉
            const toggleDetailFilterBtn = document.getElementById('toggleDetailFilterBtn');
            const detailFilterPanel = document.getElementById('detailFilterPanel');
            const detailFilterIcon = document.getElementById('detailFilterIcon');
            if (toggleDetailFilterBtn && detailFilterPanel) {
                toggleDetailFilterBtn.addEventListener('click', () => {
                    const isHidden = detailFilterPanel.classList.contains('hidden');
                    if (isHidden) {
                        detailFilterPanel.classList.remove('hidden');
                        toggleDetailFilterBtn.setAttribute('aria-expanded', 'true');
                        if (detailFilterIcon) detailFilterIcon.textContent = '−';
                    } else {
                        detailFilterPanel.classList.add('hidden');
                        toggleDetailFilterBtn.setAttribute('aria-expanded', 'false');
                        if (detailFilterIcon) detailFilterIcon.textContent = '+';
                    }
                });
            }

            // 条件リセットボタン
            const clearSearchButton = document.getElementById('clearSearchButton');
            if (clearSearchButton) {
                clearSearchButton.addEventListener('click', () => {
                    if (searchInput) searchInput.value = '';
                    currentSearchQuery = '';
                    syncInputClearButton();

                    quickDateFilter = 'none';
                    syncQuickDateChipsUI();

                    selectedArea = 'すべて';
                    selectedCategories.clear();
                    selectedMonths.clear();
                    selectedLocationType = 'すべて';

                    renderAreaChips();
                    renderCategoryChips();
                    renderListMonthChips();
                    renderLocationChips();
                    updateDetailFilterBadge();

                    currentPage = 1;
                    applyFiltersAndRender();
                });
            }

            // 終了済みを隠すスイッチ
            const hidePastEventsToggle = document.getElementById('hidePastEventsToggle');
            if (hidePastEventsToggle) {
                hidePastEventsToggle.addEventListener('change', () => {
                    hidePastEvents = hidePastEventsToggle.checked;
                    currentPage = 1;
                    applyFiltersAndRender();
                });
            }

            // カレンダー月移動＆今月へ戻るボタン
            document.getElementById('prevMonth').addEventListener('click', () => {
                currentCalendarDate.setMonth(currentCalendarDate.getMonth() - 1);
                applyFiltersAndRender();
            });
            document.getElementById('nextMonth').addEventListener('click', () => {
                currentCalendarDate.setMonth(currentCalendarDate.getMonth() + 1);
                applyFiltersAndRender();
            });
            const resetToCurrentMonthBtn = document.getElementById('resetToCurrentMonthBtn');
            if (resetToCurrentMonthBtn) {
                resetToCurrentMonthBtn.addEventListener('click', () => {
                    const now = new Date();
                    currentCalendarDate = new Date(now.getFullYear(), now.getMonth(), 1);
                    applyFiltersAndRender();
                });
            }

            // リストページネーションボタン
            document.getElementById('prevPageButton').addEventListener('click', () => {
                if (currentPage > 1) {
                    currentPage--;
                    applyFiltersAndRender();
                }
            });
            document.getElementById('nextPageButton').addEventListener('click', () => {
                const listTargetEvents = selectedMonths.size === 0
                    ? filteredEvents
                    : filteredEvents.filter(ev =>
                        Array.from(selectedMonths).some(m => isEventInAnyMonthNumber(ev, m))
                    );
                const totalPages = Math.ceil(listTargetEvents.length / itemsPerPage);
                if (currentPage < totalPages) {
                    currentPage++;
                    applyFiltersAndRender();
                }
            });

            // リスト表示の左右スワイプ（タッチジェスチャー）でページ切り替え
            const eventListWrapper = document.getElementById('event-list-wrapper');
            if (eventListWrapper) {
                let touchStartX = 0;
                let touchStartY = 0;

                eventListWrapper.addEventListener('touchstart', (e) => {
                    if (e.touches.length === 1) {
                        touchStartX = e.touches[0].clientX;
                        touchStartY = e.touches[0].clientY;
                    }
                }, { passive: true });

                eventListWrapper.addEventListener('touchend', (e) => {
                    if (e.changedTouches.length !== 1) return;
                    const deltaX = e.changedTouches[0].clientX - touchStartX;
                    const deltaY = e.changedTouches[0].clientY - touchStartY;

                    if (Math.abs(deltaX) > 50 && Math.abs(deltaX) > Math.abs(deltaY) * 1.4) {
                        const listTargetEvents = selectedMonths.size === 0
                            ? filteredEvents
                            : filteredEvents.filter(ev =>
                                Array.from(selectedMonths).some(m => isEventInAnyMonthNumber(ev, m))
                            );
                        const totalPages = Math.ceil(listTargetEvents.length / itemsPerPage);

                        if (deltaX < 0 && currentPage < totalPages) {
                            currentPage++;
                            applyFiltersAndRender();
                        } else if (deltaX > 0 && currentPage > 1) {
                            currentPage--;
                            applyFiltersAndRender();
                        }
                    }
                }, { passive: true });
            }

            // モーダル閉じる操作・共有ボタン
            const modalShareBtn = document.getElementById('modalShareBtn');
            if (modalShareBtn) {
                modalShareBtn.addEventListener('click', handleShareCurrentEvent);
            }
            const modalBottomCloseBtn = document.getElementById('modalBottomCloseBtn');
            if (modalBottomCloseBtn) {
                modalBottomCloseBtn.addEventListener('click', closeEventDetails);
            }
            eventModal.addEventListener('click', (e) => {
                if (e.target === eventModal) closeEventDetails();
            });
            closeImageModalButton.addEventListener('click', closeImageModal);
            imageDisplayModal.addEventListener('click', (e) => {
                if (e.target === imageDisplayModal) closeImageModal();
            });
            document.addEventListener('keydown', (e) => {
                if (e.key === 'Escape') {
                    if (imageDisplayModal.classList.contains('show')) {
                        closeImageModal();
                    } else if (eventModal.classList.contains('show')) {
                        closeEventDetails();
                    }
                }
            });

            // データ読み込み＆ナビゲーション現在地ハイライト
            fetchEventsFromGoogleSheet();
            highlightCurrentPageNav();
        });
    </script>
</body>
</html>
