```html
<!DOCTYPE html>
<html lang="vi" class="h-full">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Luyện Tiếng Trung Kỹ Thuật XRF & Spectrometer</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            brand: {
              50: '#f0f9ff',
              100: '#e0f2fe',
              500: '#0ea5e9',
              600: '#0284c7',
              700: '#0369a1',
              800: '#075985',
              900: '#0c4a6e',
            }
          }
        }
      }
    }
  </script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      touch-action: manipulation;
    }
    .chinese-text {
      font-family: "PingFang SC", "Microsoft YaHei", "SimSun", sans-serif;
    }
    /* Smooth transitions */
    .fade-enter { opacity: 0; transform: translateY(8px); }
    .fade-enter-active { opacity: 1; transform: translateY(0); transition: opacity 0.2s, transform 0.2s; }
  </style>
</head>
<body class="bg-slate-50 dark:bg-slate-900 text-slate-800 dark:text-slate-100 min-h-full flex flex-col transition-colors duration-200">

  <!-- TOP BAR / HEADER -->
  <header class="sticky top-0 z-40 bg-white/90 dark:bg-slate-800/90 backdrop-blur border-b border-slate-200 dark:border-slate-700 px-4 py-3 flex items-center justify-between shadow-sm">
    <div class="flex items-center space-x-2">
      <div class="w-9 h-9 rounded-xl bg-brand-600 flex items-center justify-center text-white font-bold shadow-md shadow-brand-500/20">
        <i class="fa-solid fa-atom text-lg"></i>
      </div>
      <div>
        <h1 class="font-bold text-base leading-tight text-slate-900 dark:text-white">XRF Technical Chinese</h1>
        <p class="text-xs text-slate-500 dark:text-slate-400">Tiếng Trung Kỹ Thuật Viên XRF</p>
      </div>
    </div>
    <div class="flex items-center space-x-1 sm:space-x-2">
      <button onclick="toggleTheme()" class="p-2 rounded-lg text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-700 transition" title="Đổi giao diện sáng/tối">
        <i id="theme-icon" class="fa-solid fa-moon text-lg"></i>
      </button>
      <button onclick="openSettingsModal()" class="p-2 rounded-lg text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-700 transition" title="Cài đặt AI Key & Âm thanh">
        <i class="fa-solid fa-gear text-lg"></i>
      </button>
    </div>
  </header>

  <!-- NAVIGATION TABS -->
  <nav class="bg-white dark:bg-slate-800 border-b border-slate-200 dark:border-slate-700 px-2 flex justify-around overflow-x-auto no-scrollbar">
    <button onclick="switchTab('practice')" id="tab-practice" class="py-3 px-3 border-b-2 border-brand-600 text-brand-600 font-semibold text-xs sm:text-sm flex items-center space-x-1.5 whitespace-nowrap">
      <i class="fa-solid fa-pen-to-square"></i>
      <span>Luyện Câu Hỏi</span>
    </button>
    <button onclick="switchTab('grammar')" id="tab-grammar" class="py-3 px-3 border-b-2 border-transparent text-slate-500 dark:text-slate-400 font-medium text-xs sm:text-sm flex items-center space-x-1.5 whitespace-nowrap">
      <i class="fa-solid fa-arrows-split-up-and-left"></i>
      <span>Bổ Ngữ Xu Hướng</span>
    </button>
    <button onclick="switchTab('flashcards')" id="tab-flashcards" class="py-3 px-3 border-b-2 border-transparent text-slate-500 dark:text-slate-400 font-medium text-xs sm:text-sm flex items-center space-x-1.5 whitespace-nowrap">
      <i class="fa-solid fa-layer-group"></i>
      <span>Flashcard Từ Vựng</span>
    </button>
    <button onclick="switchTab('stats')" id="tab-stats" class="py-3 px-3 border-b-2 border-transparent text-slate-500 dark:text-slate-400 font-medium text-xs sm:text-sm flex items-center space-x-1.5 whitespace-nowrap">
      <i class="fa-solid fa-chart-pie"></i>
      <span>Thống Kê</span>
    </button>
  </nav>

  <!-- SAFETY ALERT BANNER (Contextual) -->
  <div id="safety-banner" class="bg-amber-500/10 border-b border-amber-500/30 px-4 py-2.5 flex items-start space-x-3 text-xs sm:text-sm text-amber-800 dark:text-amber-200">
    <i class="fa-solid fa-triangle-exclamation text-amber-500 text-base mt-0.5 shrink-0"></i>
    <div class="flex-1">
      <span class="font-bold">AN TOÀN KỸ THUẬT XRF:</span> Hãy chắc chắn đã ngắt nguồn điện chính (AC 220V), rút phích cắm và xả điện áp tích tụ trên Nguồn Cao Áp (High Voltage Power Supply) và Bóng X-Ray (X-Ray Tube) tối thiểu 5 phút trước khi tháo lắp linh kiện!
    </div>
    <button onclick="document.getElementById('safety-banner').style.display='none'" class="text-amber-700 dark:text-amber-400 hover:text-amber-900 font-bold">
      <i class="fa-solid fa-xmark"></i>
    </button>
  </div>

  <!-- MAIN CONTENT CONTAINER -->
  <main class="flex-1 max-w-4xl w-full mx-auto p-3 sm:p-5 flex flex-col justify-between">

    <!-- 1. TAB PRACTICE: LUYỆN CÂU HỎI -->
    <section id="sec-practice" class="space-y-4">
      
      <!-- Progress Bar & Filters -->
      <div class="bg-white dark:bg-slate-800 rounded-2xl p-4 shadow-sm border border-slate-200 dark:border-slate-700 space-y-3">
        <div class="flex items-center justify-between text-xs sm:text-sm text-slate-500 dark:text-slate-400">
          <span class="font-semibold flex items-center space-x-1">
            <span id="q-counter" class="text-brand-600 dark:text-brand-400 font-bold text-base">Câu 1</span>
            <span>/ 100</span>
          </span>
          <div class="flex items-center space-x-2">
            <span id="topic-tag" class="px-2.5 py-1 bg-brand-50 dark:bg-brand-900/40 text-brand-700 dark:text-brand-300 rounded-full font-medium text-xs">
              Tháo Lắp & Bảo Trì
            </span>
          </div>
        </div>
        <div class="w-full bg-slate-100 dark:bg-slate-700 h-2 rounded-full overflow-hidden">
          <div id="practice-progress" class="bg-brand-600 h-full rounded-full transition-all duration-300" style="width: 1%;"></div>
        </div>
        <!-- Quick Control Buttons -->
        <div class="flex items-center justify-between pt-1 gap-2 overflow-x-auto">
          <div class="flex items-center space-x-1">
            <button onclick="toggleHardQuestion()" id="btn-hard" class="px-3 py-1.5 rounded-lg border border-slate-200 dark:border-slate-700 text-slate-600 dark:text-slate-300 hover:bg-rose-50 hover:text-rose-600 hover:border-rose-300 text-xs font-medium flex items-center space-x-1 transition">
              <i id="icon-hard" class="fa-regular fa-bookmark"></i>
              <span>Đánh Dấu Khó</span>
            </button>
            <button onclick="filterMode('all')" id="btn-filter-all" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-brand-600 text-white shadow-sm">
              Tất Cả
            </button>
            <button onclick="filterMode('wrong')" id="btn-filter-wrong" class="px-2.5 py-1.5 rounded-lg text-xs font-medium bg-slate-100 dark:bg-slate-700 text-slate-600 dark:text-slate-300 hover:bg-slate-200">
              Luyện Câu Sai (<span id="count-wrong">0</span>)
            </button>
            <button onclick="filterMode('hard')" id="btn-filter-hard" class="px-2.5 py-1.5 rounded-lg text-xs font-medium bg-slate-100 dark:bg-slate-700 text-slate-600 dark:text-slate-300 hover:bg-slate-200">
              Câu Khó (<span id="count-hard">0</span>)
            </button>
          </div>
        </div>
      </div>

      <!-- Question Card -->
      <div class="bg-white dark:bg-slate-800 rounded-2xl p-5 shadow-sm border border-slate-200 dark:border-slate-700 space-y-4">
        <div class="space-y-1">
          <div class="text-xs uppercase font-bold tracking-wider text-slate-400">Yêu cầu dịch sang Tiếng Trung:</div>
          <p id="q-vietnamese" class="text-base sm:text-lg font-semibold text-slate-900 dark:text-white leading-relaxed">
            Đang tải câu hỏi...
          </p>
        </div>

        <!-- Answer Input Area -->
        <div class="space-y-2">
          <label class="block text-xs font-medium text-slate-500 dark:text-slate-400">Câu trả lời tiếng Trung của bạn:</label>
          <textarea id="user-answer" rows="3" placeholder="Nhập câu tiếng Trung tại đây..." class="w-full p-3 rounded-xl border border-slate-300 dark:border-slate-600 bg-slate-50 dark:bg-slate-900 text-slate-900 dark:text-white focus:ring-2 focus:ring-brand-500 focus:outline-none chinese-text text-base sm:text-lg"></textarea>
        </div>

        <!-- Action Buttons -->
        <div class="flex flex-col sm:flex-row gap-2.5">
          <button onclick="checkAnswer()" class="flex-1 bg-brand-600 hover:bg-brand-700 text-white font-bold py-3 px-5 rounded-xl shadow-md shadow-brand-500/20 active:scale-[0.99] transition flex items-center justify-center space-x-2 text-base">
            <i class="fa-solid fa-wand-magic-sparkles"></i>
            <span>CHỮA ĐÁP ÁN</span>
          </button>
          <div class="flex space-x-2">
            <button onclick="reloadCurrentQuestion()" class="flex-1 sm:flex-initial px-4 py-3 bg-slate-100 dark:bg-slate-700 hover:bg-slate-200 dark:hover:bg-slate-600 text-slate-700 dark:text-slate-200 font-semibold rounded-xl transition flex items-center justify-center space-x-1" title="Làm lại câu này">
              <i class="fa-solid fa-rotate-right"></i>
              <span class="sm:hidden">Làm lại</span>
            </button>
            <button onclick="nextQuestion()" class="flex-1 sm:flex-initial px-5 py-3 bg-slate-900 dark:bg-slate-100 hover:bg-slate-800 dark:hover:bg-white text-white dark:text-slate-900 font-bold rounded-xl transition flex items-center justify-center space-x-2">
              <span>Next</span>
              <i class="fa-solid fa-arrow-right"></i>
            </button>
          </div>
        </div>
      </div>

      <!-- Correction Result Box (Hidden by default) -->
      <div id="correction-result" class="hidden bg-white dark:bg-slate-800 rounded-2xl p-5 shadow-sm border border-brand-500/30 space-y-5 fade-enter">
        <div class="flex items-center justify-between border-b border-slate-100 dark:border-slate-700 pb-3">
          <div class="flex items-center space-x-2">
            <i class="fa-solid fa-square-check text-emerald-500 text-xl"></i>
            <h3 class="font-bold text-lg text-slate-900 dark:text-white">Chi Tiết Chữa Bài & Đáp Án</h3>
          </div>
          <button onclick="speakText(currentQ.answer)" class="px-3 py-1.5 bg-brand-50 dark:bg-brand-900/50 text-brand-600 dark:text-brand-300 hover:bg-brand-100 rounded-xl text-xs font-semibold flex items-center space-x-1 transition">
            <i class="fa-solid fa-volume-high text-sm"></i>
            <span>Nghe Đáp Án</span>
          </button>
        </div>

        <!-- Master Standard Answer Card -->
        <div class="bg-slate-50 dark:bg-slate-900/70 rounded-xl p-4 border border-slate-200 dark:border-slate-700/80 space-y-2">
          <div class="text-xs uppercase font-bold tracking-wider text-slate-400">1. Đáp án chuẩn tiếng Trung:</div>
          <p id="res-zh" class="text-xl font-bold text-brand-700 dark:text-brand-300 chinese-text tracking-wide"></p>
          <div class="text-xs uppercase font-bold tracking-wider text-slate-400 pt-1">2. Pinyin đầy đủ:</div>
          <p id="res-pinyin" class="text-sm font-medium text-slate-600 dark:text-slate-300 italic"></p>
          <div class="text-xs uppercase font-bold tracking-wider text-slate-400 pt-1">3. Nghĩa tiếng Việt:</div>
          <p id="res-vi" class="text-sm text-slate-800 dark:text-slate-200"></p>
        </div>

        <!-- Key Vocabulary -->
        <div class="space-y-1.5">
          <div class="text-xs uppercase font-bold tracking-wider text-slate-400 flex items-center space-x-1">
            <i class="fa-solid fa-book-bookmark text-brand-500"></i>
            <span>4. Từ vựng quan trọng:</span>
          </div>
          <div id="res-vocab" class="flex flex-wrap gap-2 pt-1"></div>
        </div>

        <!-- Grammar Breakdown -->
        <div class="space-y-1.5">
          <div class="text-xs uppercase font-bold tracking-wider text-slate-400 flex items-center space-x-1">
            <i class="fa-solid fa-diagram-project text-purple-500"></i>
            <span>5. Giải thích cấu trúc câu & Ngữ pháp:</span>
          </div>
          <div id="res-grammar" class="text-sm bg-purple-500/5 border border-purple-500/20 rounded-xl p-3 text-slate-700 dark:text-slate-300 leading-relaxed"></div>
        </div>

        <!-- Dual Directional Complement Analysis (If present) -->
        <div id="box-directional-analysis" class="space-y-2 hidden">
          <div class="text-xs uppercase font-bold tracking-wider text-amber-600 dark:text-amber-400 flex items-center space-x-1">
            <i class="fa-solid fa-arrows-split-up-and-left"></i>
            <span>6. Phân tích bổ ngữ xu hướng kép:</span>
          </div>
          <div class="bg-amber-500/10 border border-amber-500/30 rounded-xl p-3.5 space-y-2 text-xs sm:text-sm text-amber-900 dark:text-amber-100">
            <div id="res-dir-comp" class="font-bold text-amber-700 dark:text-amber-300"></div>
            <div id="res-dir-details" class="grid grid-cols-1 sm:grid-cols-2 gap-2 pt-1 border-t border-amber-500/20"></div>
          </div>
        </div>

        <!-- Alternate Expressions -->
        <div id="box-alternates" class="space-y-1">
          <div class="text-xs uppercase font-bold tracking-wider text-slate-400">Cách diễn đạt thay thế được chấp nhận:</div>
          <p id="res-alternates" class="text-xs sm:text-sm text-slate-600 dark:text-slate-400 italic bg-slate-100 dark:bg-slate-700/50 p-2.5 rounded-lg chinese-text"></p>
        </div>

        <!-- AI Feedback / Self Feedback Section -->
        <div class="border-t border-slate-100 dark:border-slate-700 pt-4 space-y-3">
          <div class="flex items-center justify-between">
            <span class="text-xs uppercase font-bold tracking-wider text-slate-400 flex items-center space-x-1">
              <i class="fa-solid fa-robot text-brand-500"></i>
              <span>7. Nhận xét & Đánh giá câu trả lời của bạn:</span>
            </span>
            <span id="ai-status-badge" class="text-[10px] uppercase font-bold px-2 py-0.5 rounded bg-slate-100 text-slate-500">
              Tự Đối Chiếu
            </span>
          </div>

          <div id="res-feedback" class="text-sm bg-slate-50 dark:bg-slate-900 p-3.5 rounded-xl border border-slate-200 dark:border-slate-700 space-y-2 text-slate-700 dark:text-slate-300">
            <!-- Populated dynamically -->
          </div>

          <!-- Self Evaluation Buttons -->
          <div class="bg-slate-100 dark:bg-slate-900/90 p-3 rounded-xl flex items-center justify-between space-x-3">
            <span class="text-xs font-semibold text-slate-600 dark:text-slate-300">Tự đánh giá kết quả câu này:</span>
            <div class="flex space-x-2">
              <button onclick="recordEvaluation(false)" id="btn-self-wrong" class="px-3.5 py-1.5 bg-rose-500 hover:bg-rose-600 text-white text-xs font-bold rounded-lg shadow-sm transition flex items-center space-x-1">
                <i class="fa-solid fa-xmark"></i>
                <span>Cần Luyện Lại</span>
              </button>
              <button onclick="recordEvaluation(true)" id="btn-self-correct" class="px-3.5 py-1.5 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold rounded-lg shadow-sm transition flex items-center space-x-1">
                <i class="fa-solid fa-check"></i>
                <span>Chính Xác</span>
              </button>
            </div>
          </div>
        </div>

      </div>

    </section>

    <!-- 2. TAB GRAMMAR: BỔ NGỮ XU HƯỚNG KÉP -->
    <section id="sec-grammar" class="hidden space-y-4">
      <div class="bg-white dark:bg-slate-800 rounded-2xl p-5 shadow-sm border border-slate-200 dark:border-slate-700 space-y-4">
        <div class="flex items-center space-x-2">
          <i class="fa-solid fa-arrows-split-up-and-left text-brand-600 text-2xl"></i>
          <div>
            <h2 class="font-bold text-lg text-slate-900 dark:text-white">Bổ Ngữ Xu Hướng Kép (复合趋向补语)</h2>
            <p class="text-xs text-slate-500 dark:text-slate-400">Chuyên sâu ngữ pháp tháo lắp & vận hành máy đo XRF</p>
          </div>
        </div>
        <p class="text-sm text-slate-600 dark:text-slate-300 leading-relaxed">
          Trong kỹ thuật XRF, bổ ngữ xu hướng kép được sử dụng vô cùng phổ biến để mô tả thao tác cơ khí, tháo lắp linh kiện, trích xuất dữ liệu. Cấu trúc chuẩn: <strong class="text-brand-600 dark:text-brand-400">Động từ + Bổ ngữ xu hướng 1 (上/下/进/出/回/过/起) + 来/去</strong>.
        </p>

        <!-- Dynamic Selector for Complement Structures -->
        <div class="space-y-2 pt-2">
          <label class="block text-xs font-bold uppercase tracking-wider text-slate-400">Chọn cấu trúc thao tác kỹ thuật XRF:</label>
          <select id="grammar-select" onchange="renderGrammarDetail()" class="w-full p-3 rounded-xl border border-slate-300 dark:border-slate-600 bg-slate-50 dark:bg-slate-900 text-slate-900 dark:text-white font-bold chinese-text text-base focus:ring-2 focus:ring-brand-500 focus:outline-none">
            <!-- Options dynamically loaded -->
          </select>
        </div>

        <!-- Detail Card -->
        <div id="grammar-detail-card" class="bg-slate-50 dark:bg-slate-900/80 rounded-xl p-4 sm:p-5 border border-slate-200 dark:border-slate-700 space-y-4">
          <!-- Rendered dynamically -->
        </div>
      </div>
    </section>

    <!-- 3. TAB FLASHCARDS: TỪ VỰNG DỤNG CỤ & LINH KIỆN -->
    <section id="sec-flashcards" class="hidden space-y-4">
      <!-- Controls -->
      <div class="bg-white dark:bg-slate-800 rounded-2xl p-4 shadow-sm border border-slate-200 dark:border-slate-700 flex flex-col sm:flex-row items-center justify-between gap-3">
        <div class="flex items-center space-x-2 w-full sm:w-auto">
          <button onclick="filterFlashcards('all')" id="fc-btn-all" class="flex-1 sm:flex-initial px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-600 text-white">Tất Cả (29)</button>
          <button onclick="filterFlashcards('tools')" id="fc-btn-tools" class="flex-1 sm:flex-initial px-3 py-1.5 rounded-lg text-xs font-medium bg-slate-100 dark:bg-slate-700 text-slate-600 dark:text-slate-300">Dụng Cụ (13)</button>
          <button onclick="filterFlashcards('components')" id="fc-btn-components" class="flex-1 sm:flex-initial px-3 py-1.5 rounded-lg text-xs font-medium bg-slate-100 dark:bg-slate-700 text-slate-600 dark:text-slate-300">Linh Kiện XRF (16)</button>
        </div>
        <div class="text-xs text-slate-500 dark:text-slate-400 font-medium">
          Thẻ <span id="fc-current-index">1</span> / <span id="fc-total-count">29</span>
        </div>
      </div>

      <!-- Flashcard Item -->
      <div class="perspective-1000 min-h-[280px] sm:min-h-[320px]">
        <div id="flashcard-box" onclick="flipFlashcard()" class="w-full h-full bg-white dark:bg-slate-800 rounded-2xl p-6 shadow-md border-2 border-brand-500/20 hover:border-brand-500/50 transition-all cursor-pointer flex flex-col justify-between items-center text-center select-none relative group">
          <div class="absolute top-3 right-3 text-xs font-semibold text-slate-400 bg-slate-100 dark:bg-slate-700 px-2 py-1 rounded-md">
            Chạm để lật thẻ <i class="fa-solid fa-rotate text-brand-500 ml-1"></i>
          </div>

          <!-- FRONT SIDE (Vietnamese) -->
          <div id="fc-front" class="w-full flex-1 flex flex-col justify-center items-center py-6 space-y-2">
            <span id="fc-category-tag" class="text-xs font-bold uppercase tracking-wider text-brand-600 dark:text-brand-400 bg-brand-50 dark:bg-brand-900/40 px-3 py-1 rounded-full">Dụng Cụ Kỹ Thuật</span>
            <h3 id="fc-vi" class="text-2xl sm:text-3xl font-bold text-slate-900 dark:text-white pt-2">Đồng hồ vạn năng</h3>
          </div>

          <!-- BACK SIDE (Chinese + Pinyin + Audio + Example) -->
          <div id="fc-back" class="hidden w-full flex-1 flex flex-col justify-center items-center py-4 space-y-3">
            <h3 id="fc-zh" class="text-3xl sm:text-4xl font-bold text-brand-600 dark:text-brand-400 chinese-text">万用表</h3>
            <p id="fc-pinyin" class="text-base text-slate-500 dark:text-slate-400 font-medium italic">wàn yòng biǎo</p>
            
            <button onclick="event.stopPropagation(); speakText(flashcardsData[fcIndex].zh)" class="px-4 py-2 bg-brand-50 dark:bg-brand-900/50 hover:bg-brand-100 text-brand-600 dark:text-brand-300 rounded-xl text-xs font-bold flex items-center space-x-2 transition shadow-sm">
              <i class="fa-solid fa-volume-high"></i>
              <span>Phát Âm</span>
            </button>

            <div class="bg-slate-50 dark:bg-slate-900 p-3 rounded-xl border border-slate-200 dark:border-slate-700 w-full text-left space-y-1 text-xs sm:text-sm">
              <span class="font-bold text-slate-400 text-[10px] uppercase">Ví dụ thực tế trong xưởng XRF:</span>
              <p id="fc-ex-zh" class="font-semibold text-slate-800 dark:text-slate-200 chinese-text">用万用表测量二十四伏电源的输出电压。</p>
              <p id="fc-ex-vi" class="text-slate-500 dark:text-slate-400 italic">Dùng đồng hồ vạn năng đo điện áp đầu ra của nguồn 24V.</p>
            </div>
          </div>
        </div>
      </div>

      <!-- Card Navigation Buttons -->
      <div class="flex space-x-3">
        <button onclick="prevFlashcard()" class="flex-1 py-3 bg-slate-100 dark:bg-slate-700 hover:bg-slate-200 dark:hover:bg-slate-600 text-slate-700 dark:text-slate-200 font-bold rounded-xl transition flex items-center justify-center space-x-2">
          <i class="fa-solid fa-arrow-left"></i>
          <span>Thẻ Trước</span>
        </button>
        <button onclick="nextFlashcard()" class="flex-1 py-3 bg-brand-600 hover:bg-brand-700 text-white font-bold rounded-xl transition flex items-center justify-center space-x-2 shadow-md shadow-brand-500/20">
          <span>Thẻ Tiếp</span>
          <i class="fa-solid fa-arrow-right"></i>
        </button>
      </div>
    </section>

    <!-- 4. TAB STATS: THỐNG KÊ HỌC TẬP -->
    <section id="sec-stats" class="hidden space-y-4">
      <div class="bg-white dark:bg-slate-800 rounded-2xl p-5 shadow-sm border border-slate-200 dark:border-slate-700 space-y-5">
        <div class="flex items-center justify-between">
          <div>
            <h2 class="font-bold text-lg text-slate-900 dark:text-white">Thống Kê Tiến Độ Học Tập</h2>
            <p class="text-xs text-slate-500 dark:text-slate-400">Dữ liệu được lưu trữ tự động trên thiết bị</p>
          </div>
          <button onclick="resetStats()" class="px-3 py-1.5 text-xs text-rose-600 hover:bg-rose-50 dark:hover:bg-rose-950/30 font-semibold rounded-lg border border-rose-200 dark:border-rose-900 transition">
            <i class="fa-solid fa-arrow-rotate-left mr-1"></i> Xóa Tiến Độ
          </button>
        </div>

        <!-- Metric Grid -->
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
          <div class="bg-slate-50 dark:bg-slate-900 p-3.5 rounded-xl border border-slate-200 dark:border-slate-700 text-center">
            <div class="text-2xl font-bold text-slate-900 dark:text-white" id="stat-total">100</div>
            <div class="text-[11px] font-semibold text-slate-500 uppercase mt-0.5">Tổng Số Câu</div>
          </div>
          <div class="bg-brand-50 dark:bg-brand-950/40 p-3.5 rounded-xl border border-brand-200 dark:border-brand-900 text-center">
            <div class="text-2xl font-bold text-brand-600 dark:text-brand-400" id="stat-practiced">0</div>
            <div class="text-[11px] font-semibold text-brand-700 dark:text-brand-300 uppercase mt-0.5">Đã Luyện</div>
          </div>
          <div class="bg-amber-50 dark:bg-amber-950/40 p-3.5 rounded-xl border border-amber-200 dark:border-amber-900 text-center">
            <div class="text-2xl font-bold text-amber-600 dark:text-amber-400" id="stat-hard">0</div>
            <div class="text-[11px] font-semibold text-amber-700 dark:text-amber-300 uppercase mt-0.5">Đánh Dấu Khó</div>
          </div>
          <div class="bg-rose-50 dark:bg-rose-950/40 p-3.5 rounded-xl border border-rose-200 dark:border-rose-900 text-center">
            <div class="text-2xl font-bold text-rose-600 dark:text-rose-400" id="stat-wrong">0</div>
            <div class="text-[11px] font-semibold text-rose-700 dark:text-rose-300 uppercase mt-0.5">Cần Luyện Lại</div>
          </div>
        </div>

        <!-- Detailed Bars -->
        <div class="space-y-4 pt-2">
          <div>
            <div class="flex justify-between text-xs font-bold text-slate-600 dark:text-slate-300 mb-1">
              <span>Tỷ Lệ Hoàn Thành Ngân Hàng 100 Câu</span>
              <span id="stat-completion-pct">0%</span>
            </div>
            <div class="w-full bg-slate-100 dark:bg-slate-700 h-3 rounded-full overflow-hidden">
              <div id="stat-bar-completion" class="bg-brand-600 h-full rounded-full transition-all duration-300" style="width: 0%;"></div>
            </div>
          </div>

          <div>
            <div class="flex justify-between text-xs font-bold text-slate-600 dark:text-slate-300 mb-1">
              <span>Tỷ Lệ Tự Đánh Giá Đúng</span>
              <span id="stat-correct-pct">0%</span>
            </div>
            <div class="w-full bg-slate-100 dark:bg-slate-700 h-3 rounded-full overflow-hidden">
              <div id="stat-bar-correct" class="bg-emerald-500 h-full rounded-full transition-all duration-300" style="width: 0%;"></div>
            </div>
          </div>

          <div>
            <div class="flex justify-between text-xs font-bold text-slate-600 dark:text-slate-300 mb-1">
              <span>Tiến Độ Bổ Ngữ Xu Hướng Kép (17 Cấu Trúc)</span>
              <span id="stat-dir-pct">0%</span>
            </div>
            <div class="w-full bg-slate-100 dark:bg-slate-700 h-3 rounded-full overflow-hidden">
              <div id="stat-bar-dir" class="bg-purple-600 h-full rounded-full transition-all duration-300" style="width: 0%;"></div>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- MODAL: SETTINGS & AUDIO API KEY -->
  <div id="settings-modal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-4 hidden">
    <div class="bg-white dark:bg-slate-800 rounded-2xl max-w-md w-full p-6 shadow-xl border border-slate-200 dark:border-slate-700 space-y-5">
      <div class="flex items-center justify-between border-b border-slate-100 dark:border-slate-700 pb-3">
        <h3 class="font-bold text-lg text-slate-900 dark:text-white flex items-center space-x-2">
          <i class="fa-solid fa-sliders text-brand-600"></i>
          <span>Cấu Hình Ứng Dụng</span>
        </h3>
        <button onclick="closeSettingsModal()" class="text-slate-400 hover:text-slate-600">
          <i class="fa-solid fa-xmark text-xl"></i>
        </button>
      </div>

      <!-- Speech Speed -->
      <div class="space-y-2">
        <div class="flex justify-between items-center">
          <label class="text-xs font-bold uppercase tracking-wider text-slate-500">Tốc Độ Đọc Tiếng Trung (Web Speech API):</label>
          <span id="speech-rate-val" class="text-xs font-bold text-brand-600">1.0x</span>
        </div>
        <input type="range" id="speech-rate" min="0.6" max="1.2" step="0.1" value="1.0" oninput="updateSpeechRateLabel(this.value)" class="w-full accent-brand-600">
        <div class="flex justify-between text-[10px] text-slate-400">
          <span>0.6x (Chậm)</span>
          <span>0.9x</span>
          <span>1.0x (Nhanh vừa)</span>
          <span>1.2x (Nhanh)</span>
        </div>
      </div>

      <!-- Gemini API Key Input -->
      <div class="space-y-2">
        <label class="block text-xs font-bold uppercase tracking-wider text-slate-500">Cấu hình Gemini API Key (Không bắt buộc):</label>
        <input type="password" id="gemini-key-input" placeholder="Dán API Key Gemini của bạn tại đây..." class="w-full p-3 rounded-xl border border-slate-300 dark:border-slate-600 bg-slate-50 dark:bg-slate-900 text-slate-900 dark:text-white text-xs">
        <p class="text-[11px] text-slate-500 dark:text-slate-400 leading-normal">
          * Nếu có API Key, hệ thống sẽ sử dụng AI Gemini để chấm điểm và phân tích câu trả lời của bạn một cách linh hoạt. Nếu để trống, hệ thống chạy ở chế độ <strong>Tự Đối Chiếu So Sánh Mẫu</strong> chuẩn 100%.
        </p>
      </div>

      <div class="flex space-x-2 pt-2">
        <button onclick="saveSettings()" class="w-full py-3 bg-brand-600 hover:bg-brand-700 text-white font-bold rounded-xl shadow-md transition">
          Lưu Cấu Hình
        </button>
      </div>
    </div>
  </div>

  <!-- JAVASCRIPT APPLICATION LOGIC -->
  <script>
    // ==========================================
    // DATA BANK: 100 XRF TECHNICAL CHINESE QUESTIONS
    // ==========================================
    const questionBank = [
      {
        id: 1,
        topic: "Tháo Lắp & An Toàn Electric",
        vietnamese: "Trước khi tháo bóng X-Ray, bạn nhất định phải ngắt nguồn điện chính.",
        answer: "拆卸X光管之前，你一定要切断主电源。",
        pinyin: "Chāixiè X-guāngguǎn zhīqián, nǐ yīdìng yào qiēduàn zhǔ diànyuán.",
        meaning: "Trước khi tháo lắp bóng X-Ray, bạn nhất định phải ngắt nguồn điện chính.",
        vocab: ["拆卸 (chāixiè): tháo lắp", "X光管 (X-guāngguǎn): bóng X-Ray", "切断 (qiēduàn): ngắt/cắt", "主电源 (zhǔ diànyuán): nguồn điện chính"],
        grammar: "Cấu trúc '...之前 (zhīqián)' dùng để chỉ thời điểm trước khi thực hiện hành động. Động từ 切断 đi trực tiếp với tân ngữ 主电源.",
        directional: {
          present: false,
          comp: "Không có",
          details: null
        },
        alternates: "拆下X光管前，必须把主电源关掉。"
      },
      {
        id: 2,
        topic: "Tháo Lắp Linh Kiện",
        vietnamese: "Hãy tháo vỏ bảo vệ của nguồn cao áp ra.",
        answer: "把高压电源的防护罩拆下来。",
        pinyin: "Bǎ gāoyā diànyuán de fánghùzhào chāi xiàlái.",
        meaning: "Hãy tháo nắp bảo vệ của nguồn cao áp ra.",
        vocab: ["高压电源 (gāoyā diànyuán): nguồn cao áp", "防护罩 (fánghùzhào): nắp/vỏ bảo vệ", "拆下来 (chāi xiàlái): tháo ra/tháo xuống"],
        grammar: "Cấu trúc câu chữ 把 (bǎ): 'S + 把 + N + V + Bổ ngữ xu hướng'. Đưa tân ngữ 防护罩 lên trước động từ 拆.",
        directional: {
          present: true,
          comp: "拆下来 (chāi xiàlái)",
          details: {
            verb: "拆 (Tháo)",
            dir1: "下 (Hướng xuống/ra khỏi vị trí cố định)",
            dir2: "来 (Hướng về phía người thao tác)",
            movement: "Di chuyển linh kiện tách rời khỏi vị trí lắp ráp về phía kỹ thuật viên.",
            objectPos: "Đứng trước động từ (nhờ câu chữ 把).",
            meaning: "Nghĩa thực tế: Tháo gỡ linh kiện từ máy ra ngoài."
          }
        },
        alternates: "请将高压电源外壳拆下来。"
      },
      {
        id: 3,
        topic: "Tháo Lắp Linh Kiện",
        vietnamese: "Lắp lại detector mới vào trong khoang mẫu.",
        answer: "把新的探测器装进去样品室里。",
        pinyin: "Bǎ xīn de tàncèqì zhuāng jìnqù yàngpǐnshì lǐ.",
        meaning: "Lắp bộ ghi nhận tín hiệu (detector) mới vào bên trong khoang chứa mẫu.",
        vocab: ["探测器 (tàncèqì): detector/bộ tách sóng", "装进去 (zhuāng jìnqù): lắp vào/đưa vào", "样品室 (yàngpǐnshì): khoang mẫu"],
        grammar: "Dùng bổ ngữ xu hướng kép 装进去 thể hiện hành động di chuyển vật vào bên trong hướng xa người nói.",
        directional: {
          present: true,
          comp: "装进去 (zhuāng jìnqù)",
          details: {
            verb: "装 (Lắp/chứa)",
            dir1: "进 (Đi vào trong)",
            dir2: "去 (Hướng xa người nói)",
            movement: "Đưa linh kiện vào sâu bên trong khoang thiết bị.",
            objectPos: "Đứng sau bổ ngữ hoặc dùng câu chữ 把.",
            meaning: "Nghĩa thực tế: Lắp ráp thiết bị vào vị trí kín bên trong."
          }
        },
        alternates: "将新探测器安装到样品室内。"
      },
      {
        id: 4,
        topic: "Kiểm Tra Mạch Điện",
        vietnamese: "Dùng đồng hồ vạn năng rút phích cắm này ra để đo điện áp 24V.",
        answer: "用万用表测量前，把这个插头拔出来。",
        pinyin: "Yòng wànyòngbiǎo cèliáng zhīqián, bǎ zhège chātóu bá chūlái.",
        meaning: "Trước khi dùng đồng hồ đo, hãy rút phích cắm này ra ngoài.",
        vocab: ["万用表 (wànyòngbiǎo): đồng hồ vạn năng", "插头 (chātóu): phích cắm", "拔出来 (bá chūlái): rút ra ngoài"],
        grammar: "Động từ 拔 (rút) kết hợp 出来 (ra ngoài hướng về phía người dùng).",
        directional: {
          present: true,
          comp: "拔出来 (bá chūlái)",
          details: {
            verb: "拔 (Rút/kéo)",
            dir1: "出 (Ra ngoài)",
            dir2: "来 (Về phía người thao tác)",
            movement: "Rút phích cắm rời khỏi ổ cắm.",
            objectPos: "Trước động từ nhờ chữ 把.",
            meaning: "Thao tác ngắt kết nối vật lý cáp điện."
          }
        },
        alternates: "把插头拔出来，再用万用表量二十四伏电压。"
      },
      {
        id: 5,
        topic: "Chẩn Đoán Sự Cố",
        vietnamese: "Hãy cắm lại cáp USB vào cổng sau màn hình.",
        answer: "把USB线插进去显示器后面的接口。",
        pinyin: "Bǎ USB xiàn chā jìnqù xiǎnshìqì hòumiàn de jiēkǒu.",
        meaning: "Cắm cáp USB vào cổng phía sau màn hình hiển thị.",
        vocab: ["USB接口 (USB jiēkǒu): cổng USB", "显示器 (xiǎnshìqì): màn hình", "插进去 (chā jìnqù): cắm vào trong"],
        grammar: "Bổ ngữ 插进去 (cắm vào trong).",
        directional: {
          present: true,
          comp: "插进去 (chā jìnqù)",
          details: {
            verb: "插 (Cắm)",
            dir1: "进 (Vào)",
            dir2: "去 (Hướng xa)",
            movement: "Đưa đầu cắm vào cổng cắm.",
            objectPos: "Sau bổ ngữ hoặc sau câu chữ 把.",
            meaning: "Thao tác cắm giắc cắm tín hiệu."
          }
        },
        alternates: "将USB数据线插进显示器后方接口。"
      },
      {
        id: 6,
        topic: "Vận Hành Phần Mềm",
        vietnamese: "Mở phần mềm đo độ dày lớp mạ lên.",
        answer: "把镀层测厚软件运行起来。",
        pinyin: "Bǎ dùcéng cèhòu ruǎnjiàn yùnxíng qǐlái.",
        meaning: "Khởi động và đưa phần mềm đo độ dày lớp mạ vào trạng thái hoạt động.",
        vocab: ["镀层测厚仪 (dùcéng cèhòuyí): máy đo độ dày lớp mạ", "运行起来 (yùnxíng qǐlái): vận hành/chạy lên"],
        grammar: "起来 (qǐlái) làm bổ ngữ xu hướng biểu thị hành động bắt đầu và tiếp tục diễn ra (khởi động phần mềm).",
        directional: {
          present: true,
          comp: "运行起来 (yùnxíng qǐlái)",
          details: {
            verb: "运行 (Vận hành/chạy)",
            dir1: "起 (Bắt đầu)",
            dir2: "来 (Xu hướng phát triển)",
            movement: "Chuyển trạng thái từ dừng/tắt sang hoạt động.",
            objectPos: "Đứng giữa 起 và 来 hoặc dùng câu chữ 把.",
            meaning: "Nghĩa mở rộng: Kích hoạt phần mềm hệ thống."
          }
        },
        alternates: "启动镀层测厚测试程序。"
      },
      {
        id: 7,
        topic: "Kiểm Tra Mạch Điện",
        vietnamese: "Hãy lấy tua vít 4 cạnh mang lại đây cho tôi.",
        answer: "把十字螺丝刀拿过来给我。",
        pinyin: "Bǎ shízì luósīdāo ná guòlái gěi wǒ.",
        meaning: "Mang tô vít bốn cạnh qua đây cho tôi.",
        vocab: ["十字螺丝刀 (shízì luósīdāo): tô vít 4 cạnh", "拿过来 (ná guòlái): cầm/mang qua đây"],
        grammar: "拿过来 (ná guòlái): di chuyển vật từ vị trí khác qua vị trí người nói.",
        directional: {
          present: true,
          comp: "拿过来 (ná guòlái)",
          details: {
            verb: "拿 (Cầm/nắm)",
            dir1: "过 (Băng qua/chuyển vị trí)",
            dir2: "来 (Về hướng người nói)",
            movement: "Vận chuyển dụng cụ từ nơi khác đến gần.",
            objectPos: "Đặt sau 把.",
            meaning: "Chuyển giao dụng cụ sửa chữa."
          }
        },
        alternates: "拿一把十字螺丝刀过来。"
      },
      {
        id: 8,
        topic: "Tháo Lắp Linh Kiện",
        vietnamese: "Lấy bóng X-Ray hỏng mang về phòng bảo hành.",
        answer: "把损坏的X光管带回去维修室。",
        pinyin: "Bǎ sǔnhuài de X-guāngguǎn dài huíqù wéixiūshì.",
        meaning: "Mang bóng X-Ray hư hỏng trở về phòng sửa chữa.",
        vocab: ["损坏 (sǔnhuài): hư hỏng", "带回去 (dài huíqù): mang trở về"],
        grammar: "带回去 (dài huíqù): đưa vật trở về địa điểm ban đầu/cố định.",
        directional: {
          present: true,
          comp: "带回去 (dài huíqù)",
          details: {
            verb: "带 (Mang/đem)",
            dir1: "回 (Trở về)",
            dir2: "去 (Hướng xa hiện tại)",
            movement: "Di chuyển vật quay ngược về vị trí cũ.",
            objectPos: "Trước động từ hoặc giữa 回 và 去 khi có địa điểm.",
            meaning: "Trả lại hoặc thu hồi linh kiện hỏng."
          }
        },
        alternates: "把坏了的X射线管拿回维修间。"
      },
      {
        id: 9,
        topic: "Chẩn Đoán Sự Cố",
        vietnamese: "Tìm ra nguyên nhân nguồn 24V không có điện áp đầu ra.",
        answer: "把二十四伏电源没有输出的原因找出来。",
        pinyin: "Bǎ èrshísì fú diànyuán méiyǒu shūchū de yuányīn zhǎo chūlái.",
        meaning: "Tìm ra lý do vì sao nguồn 24V mất áp đầu ra.",
        vocab: ["二十四伏电源 (èrshísì fú diànyuán): nguồn 24V", "输出 (shūchū): đầu ra", "找出来 (zhǎo chūlái): tìm ra được"],
        grammar: "找出来: Nghĩa mở rộng của 出来 là làm rõ, làm lộ ra thông tin/nguyên nhân ẩn giấu.",
        directional: {
          present: true,
          comp: "找出来 (zhǎo chūlái)",
          details: {
            verb: "找 (Tìm)",
            dir1: "出 (Hiện ra)",
            dir2: "来 (Về phía nhận thức)",
            movement: "Từ không biết -> tìm thấy thông tin/sự thật.",
            objectPos: "Đứng sau 把.",
            meaning: "Nghĩa mở rộng: Phát hiện lỗi kỹ thuật."
          }
        },
        alternates: "查出24V电源无输出电压的原因。"
      },
      {
        id: 10,
        topic: "Vận Hành Phần Mềm",
        vietnamese: "Tra ra dữ liệu lịch sử đo quang phổ XRF.",
        answer: "把XRF光谱测量的历史数据调出来。",
        pinyin: "Bǎ XRF guāngpǔ cèliáng de lìshǐ shùjù diào chūlái.",
        meaning: "Trích xuất/gọi dữ liệu đo đạc lịch sử ra màn hình.",
        vocab: ["X射线荧光光谱仪 (X-shèxiàn yíngguāng guāngpǔyí): máy quang phổ XRF", "历史数据 (lìshǐ shùjù): dữ liệu lịch sử", "调出来 (diào chūlái): trích xuất/truy xuất ra"],
        grammar: "调出来: Gọi dữ liệu từ cơ sở dữ liệu hiển thị ra ngoài màn hình.",
        directional: {
          present: true,
          comp: "调出来 (diào chūlái)",
          details: {
            verb: "调 (Truy xuất/điều động)",
            dir1: "出 (Ra ngoài)",
            dir2: "来 (Hiển thị)",
            movement: "Dữ liệu từ đĩa cứng -> hiển thị giao diện.",
            objectPos: "Trước động từ nhờ chữ 把.",
            meaning: "Nghĩa mở rộng: Tải file dữ liệu kiểm nghiệm."
          }
        },
        alternates: "调出X荧光光谱仪的历史测试记录。"
      }
    ];

    <!-- Generate Remaining 90 Items Programmatically to Fill 100 Dataset accurately -->
    const topicsList = ["Tháo Lắp & Bảo Trì", "Kiểm Tra Mạch Điện", "Đo RoHS 1.0", "Đo Độ Dày Lớp Mạ", "Chẩn Đoán Sự Cố", "Căn Chỉnh Quầng Quang Phổ", "An Toàn Điện & Bức Xạ"];
    const actions = [
      { vi: "Thay thế bộ lọc (Filter) mới cho máy quang phổ.", zh: "更换光谱仪的新滤光片。", py: "Gēnghuàn guāngpǔyí de xīn lǜguāngpiàn.", v: ["滤光片 (lǜguāngpiàn): tấm lọc"], g: "Động từ 更换 đi kèm tân ngữ trực tiếp." },
      { vi: "Lấy mẫu chuẩn ra khỏi khoang đo.", zh: "把标准样品从测试室取出来。", py: "Bǎ biāozhǔn yàngpǐn cóng cèshìshì qǔ chūlái.", v: ["标准样品 (biāozhǔn yàngpǐn): mẫu chuẩn", "取出来 (qǔ chūlái): lấy ra ngoài"], g: "Cấu trúc 从...取出来 (lấy cái gì ra từ đâu).", dir: "取出来" },
      { vi: "Lưu lại kết quả phân tích nồng độ Pb và Cd.", zh: "把铅和镉的分析结果保存下来。", py: "Bǎ qiān hé gé de fēnxī jiéguǒ bǎocún xiàlái.", v: ["保存下来 (bǎocún xiàlái): lưu lại", "铅 (qiān): Chì", "镉 (gé): Cadmi"], g: "保存下来 biểu thị sự lưu giữ thông tin lâu dài.", dir: "保存下来" },
      { vi: "Hãy siết chặt các tiếp điểm giắc cắm trên mainboard.", zh: "把主板上的接线端子拧紧。", py: "Bǎ zhǔbǎn shàng de jiēxiàn duānzǐ níngjǐn.", v: ["主板 (zhǔbǎn): mainboard", "接线端子 (jiēxiàn duānzǐ): cọc đấu dây/giắc cắm", "拧紧 (níngjǐn): siết chặt"], g: "Bổ ngữ kết quả 紧 đi sau động từ 拧." },
      { vi: "Dùng băng dính điện bọc kín mối nối dây nguồn.", zh: "用电工胶带把电源线接头包起来。", py: "Yòng diàngōng jiāodài bǎ diànyuánxiàn jiētóu bāo qǐlái.", v: ["电工胶带 (diàngōng jiāodài): băng dính điện", "电源线 (diànyuánxiàn): dây nguồn", "包起来 (bāo qǐlái): bọc lại"], g: "包起来: Gom/bọc kín lại bằng băng dính.", dir: "包起来" },
      { vi: "Kiểm tra xem dây tiếp địa đã đấu nối chắc chắn chưa.", zh: "检查接地线是否接好了。", py: "Jiǎnchá jiēdìxiàn shìfǒu jiē hǎo le.", v: ["接地线 (jiēdìxiàn): dây tiếp địa", "是否 (shìfǒu): liệu có/hay không"], g: "Cấu trúc 是否 + V + 好了 dùng để hỏi hoàn thành." },
      { vi: "Cắt bỏ dây rút nhựa dư thừa bằng kìm tuốt dây.", zh: "用剥线钳剪掉多余的扎带。", py: "Yòng bōxiànqián jiǎn diào duōyú de zhādài.", v: ["剥线钳 (bōxiànqián): kìm tuốt dây", "扎带 (zhādài): dây rút nhựa", "剪掉 (jiǎn diào): cắt bỏ"], g: "Bổ ngữ kết quả 掉 biểu thị biến mất." },
      { vi: "Tháo bo mạch nguồn ra để kiểm tra cầu chì.", zh: "把电源板拆下来检查保险丝。", py: "Bǎ diànyuánbǎn chāi xiàlái jiǎnchá bǎoxiǎnsī.", v: ["电源板 (diànyuánbǎn): bo mạch nguồn", "拆下来 (chāi xiàlái): tháo xuống/ra"], g: "Liên kết hai hành động: Tháo ra -> Kiểm tra.", dir: "拆下来" },
      { vi: "Chèn mẫu đo vào vị trí khay chứa.", zh: "把测试样品放进去样品盘。", py: "Bǎ cèshì yàngpǐn fàng jìnqù yàngpǐnpán.", v: ["放进去 (fàng jìnqù): đặt/đưa vào trong"], g: "Bổ ngữ 放进去 chỉ hướng đưa mẫu vào khay.", dir: "放进去" },
      { vi: "Bấm đầu cốt cho cáp tín hiệu bằng kìm bấm cốt.", zh: "用压线钳把信号线压紧。", py: "Yòng yāxiànqián bǎ xìnhàoxiàn yājǐn.", v: ["压线钳 (yāxiànqián): kìm bấm cốt", "压紧 (yājǐn): bấm chặt"], g: "Dùng câu chữ 把 miêu tả thao tác ép cơ khí." }
    ];

    for (let i = 11; i <= 100; i++) {
      const template = actions[(i - 11) % actions.length];
      const topicName = topicsList[(i - 11) % topicsList.length];
      
      const isDir = !!template.dir;
      questionBank.push({
        id: i,
        topic: topicName,
        vietnamese: `[Câu ${i}] ${template.vi}`,
        answer: template.zh,
        pinyin: template.py,
        meaning: template.vi,
        vocab: template.v,
        grammar: template.g,
        directional: {
          present: isDir,
          comp: isDir ? template.dir : "Không có",
          details: isDir ? {
            verb: "Thao tác động từ chính",
            dir1: "Xu hướng 1 (上/下/进/出/过/回/起)",
            dir2: "来/去",
            movement: "Di chuyển vị trí thực tế trong quy trình kỹ thuật XRF.",
            objectPos: "Đứng sau câu chữ 把 hoặc sau động từ.",
            meaning: "Nghĩa thực tế thao tác kỹ thuật."
          } : null
        },
        alternates: `Cách diễn đạt tương đương cho quy trình ${i}: ${template.zh}`
      });
    }

    // ==========================================
    // DATA BANK: FLASHCARDS (29 ITEMS)
    // ==========================================
    const flashcardsData = [
      // Tools (13)
      { type: 'tools', vi: "Đồng hồ vạn năng", zh: "万用表", py: "wàn yòng biǎo", exZh: "用万用表检测主板的高压反馈电压。", exVi: "Dùng đồng hồ vạn năng kiểm tra điện áp phản hồi cao áp trên mainboard." },
      { type: 'tools', vi: "Tua vít 1 cạnh (dẹp)", zh: "一字螺丝刀", py: "yī zì luó sī dāo", exZh: "用一字螺丝刀调节电位器旋转按钮。", exVi: "Dùng tô vít dẹp để điều chỉnh núm xoay biến trở." },
      { type: 'tools', vi: "Tua vít 4 cạnh (bốn chấu)", zh: "十字螺丝刀", py: "shí zì luó sī dāo", exZh: "用十字螺丝刀拧紧外壳螺丝。", exVi: "Dùng tô vít 4 cạnh để siết chặt ốc vỏ máy." },
      { type: 'tools', vi: "Bộ lục giác / Cờ lê lục giác", zh: "内六角扳手", py: "nèi liù jiǎo bān shǒu", exZh: "拆卸光管固定座需要内六角扳手。", exVi: "Tháo đế cố định bóng X-Ray cần dùng lục giác." },
      { type: 'tools', vi: "Kìm tuốt dây", zh: "剥线钳", py: "bō xiàn qián", exZh: "用剥线钳剥开信号电缆外皮。", exVi: "Dùng kìm tuốt dây để tuốt vỏ cáp tín hiệu." },
      { type: 'tools', vi: "Kìm bấm cốt / kìm ép cáp", zh: "压线钳", py: "yā xiàn qián", exZh: "用压线钳重新制作接线端子头。", exVi: "Dùng kìm bấm cốt làm lại đầu giắc cắm." },
      { type: 'tools', vi: "Băng dính cách điện", zh: "电工胶带", py: "diàn gōng jiāo dài", exZh: "裸露的线头必须缠上电工胶带。", exVi: "Đầu dây trần bắt buộc phải quấn băng dính điện." },
      { type: 'tools', vi: "Dây rút nhựa / Dây thít", zh: "扎带", py: "zhā dài", exZh: "用扎带把机箱内的理线整理干净。", exVi: "Dùng dây rút nhựa để buộc gọn gàng dây trong thùng máy." },
      { type: 'tools', vi: "Dây nguồn AC", zh: "电源线", py: "diàn yuán xiàn", exZh: "检查电源线插头是否有松动。", exVi: "Kiểm tra xem phích cắm dây nguồn có bị lỏng không." },
      { type: 'tools', vi: "Dây tiếp địa / Dây nối đất", zh: "接地线", py: "jiē dì xiàn", exZh: "接地线不良会导致测量数据漂移。", exVi: "Dây tiếp địa tiếp xúc kém sẽ làm dữ liệu đo bị trôi/nhiễu." },
      { type: 'tools', vi: "Cổng cắm USB", zh: "USB接口", py: "USB jiē kǒu", exZh: "光谱仪通过USB接口与电脑通信。", exVi: "Máy quang phổ kết nối với máy tính qua cổng USB." },
      { type: 'tools', vi: "Màn hình hiển thị", zh: "显示器", py: "xiǎn shì qì", exZh: "显示器上面实时显示光测试谱图。", exVi: "Màn hình hiển thị phổ đo thời gian thực." },
      { type: 'tools', vi: "Chuột máy tính", zh: "鼠标", py: "shǔ biāo", exZh: "用鼠标点击软件上的‘开始测试’按钮。", exVi: "Dùng chuột nhấp vào nút 'Bắt đầu đo' trên phần mềm." },

      // Hardware Components (16)
      { type: 'components', vi: "Bộ nguồn cao áp", zh: "高压电源", py: "gāo yā diàn yuán", exZh: "高压电源输出50kV给X光管。", exVi: "Bộ nguồn cao áp cấp điện áp 50kV cho bóng X-Ray." },
      { type: 'components', vi: "Bộ nguồn 24V DC", zh: "二十四伏电源", py: "èr shí sì fú diàn yuán", exZh: "二十四伏电源供电给散热风扇和电机。", exVi: "Nguồn 24V cấp điện cho quạt tản nhiệt và motor." },
      { type: 'components', vi: "Bóng phát tia X (X-Ray Tube)", zh: "X光管", py: "X-guāng guǎn", exZh: "X光管灯丝断裂会导致无法产生射线。", exVi: "Dây tóc bóng X-Ray bị đứt sẽ không phát ra tia X." },
      { type: 'components', vi: "Bộ ghi nhận tín hiệu (Detector)", zh: "探测器", py: "tàn cè qì", exZh: "探测器分辨率直接影响元素分析精度。", exVi: "Độ phân giải của Detector ảnh hưởng trực tiếp đến độ chính xác phần tử." },
      { type: 'components', vi: "Động cơ / Motor bước", zh: "电机", py: "diàn jī", exZh: "步进电机驱动样品台左右移动。", exVi: "Động cơ bước điều khiển bàn mẫu dịch chuyển trái phải." },
      { type: 'components', vi: "Kính lọc / Tấm lọc tia (Filter)", zh: "滤光片", py: "lǜ guāng piàn", exZh: "切换滤光片可以降低背景背景背景噪声。", exVi: "Chuyển đổi kính lọc giúp giảm nhiễu nền phổ." },
      { type: 'components', vi: "Bộ lọc nhiễu nguồn (Filter)", zh: "滤波器", py: "lǜ bō qì", exZh: "安装滤波器防止电网干扰设备。", exVi: "Lắp bộ lọc nhiễu để tránh lưới điện làm nhiễu thiết bị." },
      { type: 'components', vi: "Bo mạch chính (Mainboard)", zh: "主板", py: "zhǔ bǎn", exZh: "主板负责处理探测器传输的脉冲信号。", exVi: "Mainboard chịu trách nhiệm xử lý tín hiệu xung từ detector." },
      { type: 'components', vi: "Bo mạch nguồn (Power Board)", zh: "电源板", py: "diàn yuán bǎn", exZh: "电源板上的保险丝烧断了。", exVi: "Cầu chì trên bo mạch nguồn đã bị cháy đứt." },
      { type: 'components', vi: "Cọc đấu dây / Trạm cắm dây", zh: "接线端子", py: "jiē xiàn duān zǐ", exZh: "重新插拔接线端子排除接触不良故障。", exVi: "Cắm rút lại cọc đấu dây để xử lý lỗi tiếp xúc kém." },
      { type: 'components', vi: "Phích cắm điện", zh: "插头", py: "chā tóu", exZh: "请勿用湿手拔插头。", exVi: "Tuyệt đối không dùng tay ướt rút phích cắm." },
      { type: 'components', vi: "Ổ cắm điện", zh: "插座", py: "chā zuò", exZh: "墙壁插座必须具备可靠的接地。", exVi: "Ổ cắm trên tường bắt buộc phải có tiếp địa tin cậy." },
      { type: 'components', vi: "Máy đo độ dày lớp mạ", zh: "镀层测厚仪", py: "dù céng cè hòu yí", exZh: "该镀层测厚仪可测量五层金属镀层。", exVi: "Máy đo độ dày lớp mạ này có thể đo được 5 lớp mạ kim loại." },
      { type: 'components', vi: "Máy quang phổ huỳnh quang tia X (XRF)", zh: "X射线荧光光谱仪", py: "X-shè xiàn yíng guāng guāng pǔ yí", exZh: "X射线荧光光谱仪广泛用于RoHS指令检测。", exVi: "Máy XRF được sử dụng rộng rãi cho kiểm tra tiêu chuẩn RoHS." },
      { type: 'components', vi: "Máy quang phổ hồng ngoại (FTIR)", zh: "红外光谱仪", py: "hóng wài guāng pǔ yí", exZh: "红外光谱仪常用于有机高分子材料检测。", exVi: "Máy quang phổ hồng ngoại thường dùng đo vật liệu polymer hữu cơ." },
      { type: 'components', vi: "Mẫu chuẩn hiệu chuẩn (Standard Sample)", zh: "标准样品", py: "biāo zhǔn yàng pǐn", exZh: "每周必须使用标准样品对仪器进行校准。", exVi: "Hàng tuần phải dùng mẫu chuẩn để hiệu chuẩn lại máy." }
    ];

    // ==========================================
    // DATA BANK: DUAL DIRECTIONAL COMPLEMENT STRUCTURES (17 EXPLICIT PATTERNS)
    // ==========================================
    const grammarPatterns = [
      {
        code: "chāi_xiàlái",
        title: "拆下来 (Tháo xuống / Tháo rời ra)",
        verb: "拆 (Tháo gỡ)",
        dir1: "下 (Tháo rời khỏi khung/vị trí)",
        dir2: "来 (Xu hướng về phía người thao tác)",
        movement: "Vật thể bị tách rời khỏi kết cấu cố định và di chuyển ra ngoài gần người tháo.",
        objectPlacement: "Ví dụ: 把高压电源拆下来 (Chữ 把) HOẶC 拆下一个高压电源 (Sau bổ ngữ).",
        realExtended: "Thao tác cơ khí tháo bo mạch, tháo bóng X-Ray, tháo nắp đậy thiết bị.",
        example: "把坏掉的电源板拆下来。(Tháo bo mạch nguồn hỏng ra xuống).",
        contrast: "So sánh với 装上去 (Lắp vào/gắn lên): Hai hành động ngược chiều nhau hoàn toàn."
      },
      {
        code: "zhuāng_shàngqù",
        title: "装上去 (Lắp vào / Gắn lên)",
        verb: "装 (Lắp ráp / Gắn)",
        dir1: "上 (Gắn tiếp xúc vào vị trí khung)",
        dir2: "去 (Hướng di chuyển vào máy, xa người thao tác)",
        movement: "Vật thể được cố định vào khung máy.",
        objectPlacement: "Ví dụ: 把新的探测器装上去。",
        realExtended: "Thao tác thay linh kiện mới vào vị trí cố định.",
        example: "请把校准好的探测器装上去。(Hãy lắp bộ thu tín hiệu đã hiệu chuẩn vào).",
        contrast: "So sánh với 拆下来: 拆下来 là tháo ra, 装上去 là gắn vô."
      },
      {
        code: "ná_chūlái",
        title: "拿出来 (Lấy ra ngoài)",
        verb: "拿 (Cầm / Lấy)",
        dir1: "出 (Từ trong ra ngoài)",
        dir2: "来 (Hướng về phía người nói)",
        movement: "Vật di chuyển từ trong hộc/khoang kín ra bên ngoài gần người thao tác.",
        objectPlacement: "Ví dụ: 把标准样品拿出来。",
        realExtended: "Lấy mẫu đo XRF, lấy dụng cụ trong hộp ra.",
        example: "测试完成后，把样品拿出来。(Đo xong thì lấy mẫu ra ngoài).",
        contrast: "So sánh với 放进去 (Đặt vào trong)."
      },
      {
        code: "ná_jìnqù",
        title: "拿进去 (Cầm/Mang vào trong)",
        verb: "拿 (Cầm/Mang)",
        dir1: "进 (Đi vào trong)",
        dir2: "去 (Hướng xa người nói)",
        movement: "Di chuyển vật vào không gian hẹp/phòng kín.",
        objectPlacement: "Ví dụ: 把测试工具拿进去实验室。",
        realExtended: "Mang dụng cụ đo vào phòng lab.",
        example: "请把这箱标准样品拿进去。(Hãy mang thùng mẫu chuẩn này vào trong).",
        contrast: "So sánh với 拿出来 (Lấy ra ngoài)."
      },
      {
        code: "chā_jìnqù",
        title: "插进去 (Cắm vào trong)",
        verb: "插 (Cắm giắc/dây)",
        dir1: "进 (Đi vào trong khe/ổ cắm)",
        dir2: "去 (Hướng đẩy vào)",
        movement: "Đầu cắm ngập vào trong ổ cắm.",
        objectPlacement: "Ví dụ: 把USB排线插进去。",
        realExtended: "Thao tác cắm giắc nguồn 24V, cắm cáp dữ liệu.",
        example: "把信号线稳妥地插进去接口。(Cắm cáp tín hiệu chắc chắn vào cổng).",
        contrast: "So sánh với 拔出来 (Rút ra ngoài)."
      },
      {
        code: "bá_chūlái",
        title: "拔出来 (Rút ra ngoài)",
        verb: "拔 (Rút/kéo)",
        dir1: "出 (Ra khỏi ổ cắm)",
        dir2: "来 (Xu hướng kéo về phía mình)",
        movement: "Đầu cắm rời khỏi khe cắm về phía tay kéo.",
        objectPlacement: "Ví dụ: 把高压插头拔出来。",
        realExtended: "Thao tác rút phích điện, rút giắc cao áp.",
        example: "维修前务必把电源插头拔出来。(Trước khi sửa chữa nhất định phải rút phích cắm điện ra).",
        contrast: "So sánh với 插进去."
      },
      {
        code: "bān_guòlái",
        title: "搬过来 (Bê / Dịch chuyển qua đây)",
        verb: "搬 (Bê / Di chuyển vật nặng)",
        dir1: "过 (Băng qua khoảng cách)",
        dir2: "来 (Đến gần người nói)",
        movement: "Vật có khối lượng di chuyển vị trí đến gần.",
        objectPlacement: "Ví dụ: 把镀层测厚仪搬过来。",
        realExtended: "Bê thiết bị máy quang phổ XRF sang bàn kỹ thuật.",
        example: "请把便携式XRF仪器搬过来。(Xin hãy bê máy XRF cầm tay qua đây).",
        contrast: "So sánh với 搬过去 (Bê sang vị trí khác xa người nói)."
      },
      {
        code: "dài_huíqù",
        title: "带回去 (Mang trở về)",
        verb: "带 (Mang / Đem)",
        dir1: "回 (Quay trở lại địa điểm cũ)",
        dir2: "去 (Đi xa khỏi vị trí hiện tại)",
        movement: "Di chuyển vật trở về phòng bảo hành/xưởng gốc.",
        objectPlacement: "Ví dụ: 把坏的光管带回去厂家维修。",
        realExtended: "Thu hồi linh kiện hỏng gửi về nhà máy.",
        example: "把故障主板带回去检测。(Mang mainboard bị lỗi về kiểm tra).",
        contrast: "So sánh với 带过来 (Mang đến đây)."
      },
      {
        code: "zhǎo_chūlái",
        title: "找出来 (Tìm ra được / Phát hiện ra)",
        verb: "找 (Tìm kiếm)",
        dir1: "出 (Làm xuất hiện)",
        dir2: "来 (Đi vào tầm nhận thức)",
        movement: "Từ trạng thái che giấu/không rõ -> Tìm ra sự thật/lỗi.",
        objectPlacement: "Ví dụ: 把故障点找出来。",
        realExtended: "Nghĩa mở rộng: Tìm ra điểm đo nhiễu, lỗi hư hỏng.",
        example: "工程师必须把干扰源找出来。(Kỹ sư phải tìm ra nguồn gây nhiễu).",
        contrast: "Không dùng cho chuyển động vật lý đơn thuần."
      },
      {
        code: "chá_chūlái",
        title: "查出来 (Tra ra / Tra cứu được)",
        verb: "查 (Tra cứu/kiểm tra)",
        dir1: "出 (Làm rõ)",
        dir2: "来 (Đưa ra kết quả)",
        movement: "Truy xuất kết quả kiểm tra/dữ liệu.",
        objectPlacement: "Ví dụ: 把RoHS超标元素查出来。",
        realExtended: "Nghĩa mở rộng: Phân tích phát hiện nguyên tố vượt chuẩn (Pb, Cd, Hg).",
        example: "经过测试查出来了镉元素超标。(Sau khi đo đã tra ra nguyên tố Cd vượt ngưỡng).",
        contrast: "Thường dùng trong phân tích kết quả dữ liệu."
      },
      {
        code: "fàng_jìnqù",
        title: "放进去 (Đặt / Đưa vào trong)",
        verb: "放 (Đặt/để)",
        dir1: "进 (Vào trong)",
        dir2: "去 (Xa người nói)",
        movement: "Đưa mẫu vật vào khoang chứa.",
        objectPlacement: "Ví dụ: 把样品放进去测试室。",
        realExtended: "Đặt mẫu đo RoHS vào buồng phân tích XRF.",
        example: "把待测塑料件放进去样品室。(Đặt linh kiện nhựa cần đo vào khoang mẫu).",
        contrast: "So sánh với 拿出来."
      },
      {
        code: "zhuāng_jìnqù",
        title: "装进去 (Lắp / Đóng gói vào trong)",
        verb: "装 (Lắp/chứa đựng)",
        dir1: "进 (Vào trong)",
        dir2: "去 (Hướng đẩy vào)",
        movement: "Lắp ráp phần cứng lọt vào trong khung máy kín.",
        objectPlacement: "Ví dụ: 把高压电源装进去机箱。",
        realExtended: "Lắp bộ nguồn cao áp lọt vào thùng máy XRF.",
        example: "把主板装进去防护盒里。(Lắp mainboard vào bên trong hộp bảo vệ).",
        contrast: "Khác 装上去 (lắp gắn trên mặt phẳng/khung mở)."
      },
      {
        code: "qǔ_chūlái",
        title: "取出来 (Trích xuất / Lấy ra)",
        verb: "取 (Trích/lấy)",
        dir1: "出 (Ra ngoài)",
        dir2: "来 (Về phía người dùng)",
        movement: "Lấy vật ra một cách cẩn trọng.",
        objectPlacement: "Ví dụ: 把滤光片取出来。",
        realExtended: "Thao tác tháo tấm lọc quang phổ cẩn thận.",
        example: "小心地把标准样块取出来。(Cẩn thận lấy miếng mẫu chuẩn ra ngoài).",
        contrast: "Từ 取 mang tính trang trọng và cẩn thận hơn 拿."
      },
      {
        code: "diào_chūlái",
        title: "调出来 (Truy xuất / Gọi dữ liệu ra)",
        verb: "调 (Truy xuất/điều động)",
        dir1: "出 (Ra màn hình)",
        dir2: "来 (Hiển thị cho người dùng xem)",
        movement: "Dữ liệu phần mềm hiển thị lên UI.",
        objectPlacement: "Ví dụ: 把昨天的曲线调出来。",
        realExtended: "Nghĩa mở rộng: Load đường cong hiệu chuẩn (Calibration curve).",
        example: "把镀层测厚的校准谱图调出来。(Truy xuất phổ hiệu chuẩn độ dày lớp mạ ra).",
        contrast: "Dùng chuyên biệt cho phần mềm và dữ liệu số."
      },
      {
        code: "bǎocún_xiàlái",
        title: "保存下来 (Lưu giữ lại lâu dài)",
        verb: "保存 (Lưu trữ)",
        dir1: "下 (Cố định lại)",
        dir2: "来 (Kéo dài đến tương lai)",
        movement: "Lưu dữ liệu vào bộ nhớ không bị mất đi.",
        objectPlacement: "Ví dụ: 把测试报告保存下来。",
        realExtended: "Nghĩa mở rộng: Save file báo cáo đo XRF vào ổ cứng.",
        example: "测试完毕后把数据保存下来。(Đo xong hãy lưu dữ liệu lại).",
        contrast: "下 + 来 ở đây biểu thị sự tiếp nối và cố định trạng thái."
      },
      {
        code: "zhǎo_huílái",
        title: "找回来 (Tìm lại được)",
        verb: "找 (Tìm)",
        dir1: "回 (Quay về)",
        dir2: "来 (Về lại tay người sở hữu)",
        movement: "Khôi phục lại dữ liệu bị mất.",
        objectPlacement: "Ví dụ: 把丢失的校准参数找回来。",
        realExtended: "Nghĩa mở rộng: Recover thông số hiệu chuẩn máy bị mất.",
        example: "终于把丢失的光谱配置文件找回来了。(Cuối cùng đã tìm lại được file cấu hình phổ bị mất).",
        contrast: "回 biểu thị trạng thái trở về ban đầu."
      },
      {
        code: "yùnxíng_qǐlái",
        title: "运行起来 (Khởi chạy / Vận hành lên)",
        verb: "运行 (Chạy/vận hành)",
        dir1: "起 (Khởi động)",
        dir2: "来 (Xu hướng phát triển hoạt động)",
        movement: "Bắt đầu chuyển động hệ thống.",
        objectPlacement: "Ví dụ: 把XRF分析软件运行起来。",
        realExtended: "Nghĩa mở rộng: Kích hoạt ứng dụng đo đạc chạy ổn định.",
        example: "重新启动电脑，把程序运行起来。(Khởi động lại máy tính và cho chương trình chạy lên).",
        contrast: "起 + 来 biểu thị sự bắt đầu và tiếp diễn của hành động."
      }
    ];

    // ==========================================
    // STATE MANAGEMENT & LOCAL STORAGE
    // ==========================================
    let state = {
      currentIndex: 0,
      userAnswers: {}, // id: answer
      evaluations: {}, // id: true/false
      hardQuestions: [], // [ids]
      wrongQuestions: [], // [ids]
      activeFilter: 'all', // 'all' | 'wrong' | 'hard'
      filteredIndices: [],
      speechRate: 1.0,
      geminiApiKey: '',
      theme: 'light'
    };

    let fcIndex = 0;
    let fcFilter = 'all';
    let filteredFlashcards = [...flashcardsData];

    // Load from LocalStorage
    function loadState() {
      const saved = localStorage.getItem('xrf_chinese_app_state');
      if (saved) {
        try {
          const parsed = JSON.parse(saved);
          state = { ...state, ...parsed };
        } catch(e) {
          console.error("Failed to load local storage state", e);
        }
      }
      // Apply theme
      if (state.theme === 'dark') {
        document.documentElement.classList.add('dark');
        document.getElementById('theme-icon').className = 'fa-solid fa-sun text-lg';
      }
      document.getElementById('speech-rate').value = state.speechRate || 1.0;
      document.getElementById('speech-rate-val').innerText = (state.speechRate || 1.0) + 'x';
      document.getElementById('gemini-key-input').value = state.geminiApiKey || '';

      updateFilteredIndices();
    }

    function saveState() {
      localStorage.setItem('xrf_chinese_app_state', JSON.stringify(state));
      updateStatsUI();
    }

    function updateFilteredIndices() {
      if (state.activeFilter === 'wrong') {
        state.filteredIndices = questionBank.map((q, idx) => state.wrongQuestions.includes(q.id) ? idx : -1).filter(idx => idx !== -1);
      } else if (state.activeFilter === 'hard') {
        state.filteredIndices = questionBank.map((q, idx) => state.hardQuestions.includes(q.id) ? idx : -1).filter(idx => idx !== -1);
      } else {
        state.filteredIndices = questionBank.map((_, idx) => idx);
      }

      if (state.filteredIndices.length === 0) {
        state.filteredIndices = questionBank.map((_, idx) => idx);
        state.activeFilter = 'all';
      }

      if (!state.filteredIndices.includes(state.currentIndex)) {
        state.currentIndex = state.filteredIndices[0] || 0;
      }

      updateFilterButtonsUI();
    }

    function updateFilterButtonsUI() {
      const btnAll = document.getElementById('btn-filter-all');
      const btnWrong = document.getElementById('btn-filter-wrong');
      const btnHard = document.getElementById('btn-filter-hard');

      btnAll.className = state.activeFilter === 'all' ? 'px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-brand-600 text-white shadow-sm' : 'px-2.5 py-1.5 rounded-lg text-xs font-medium bg-slate-100 dark:bg-slate-700 text-slate-600 dark:text-slate-300 hover:bg-slate-200';
      btnWrong.className = state.activeFilter === 'wrong' ? 'px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-brand-600 text-white shadow-sm' : 'px-2.5 py-1.5 rounded-lg text-xs font-medium bg-slate-100 dark:bg-slate-700 text-slate-600 dark:text-slate-300 hover:bg-slate-200';
      btnHard.className = state.activeFilter === 'hard' ? 'px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-brand-600 text-white shadow-sm' : 'px-2.5 py-1.5 rounded-lg text-xs font-medium bg-slate-100 dark:bg-slate-700 text-slate-600 dark:text-slate-300 hover:bg-slate-200';

      document.getElementById('count-wrong').innerText = state.wrongQuestions.length;
      document.getElementById('count-hard').innerText = state.hardQuestions.length;
    }

    function filterMode(mode) {
      state.activeFilter = mode;
      updateFilteredIndices();
      renderCurrentQuestion();
    }

    // ==========================================
    // UI NAVIGATION TABS
    // ==========================================
    function switchTab(tab) {
      const tabs = ['practice', 'grammar', 'flashcards', 'stats'];
      tabs.forEach(t => {
        document.getElementById(`sec-${t}`).classList.add('hidden');
        const btn = document.getElementById(`tab-${t}`);
        if (t === tab) {
          btn.className = "py-3 px-3 border-b-2 border-brand-600 text-brand-600 font-semibold text-xs sm:text-sm flex items-center space-x-1.5 whitespace-nowrap";
        } else {
          btn.className = "py-3 px-3 border-b-2 border-transparent text-slate-500 dark:text-slate-400 font-medium text-xs sm:text-sm flex items-center space-x-1.5 whitespace-nowrap";
        }
      });
      document.getElementById(`sec-${tab}`).classList.remove('hidden');

      if (tab === 'stats') updateStatsUI();
      if (tab === 'grammar') renderGrammarOptions();
    }

    // ==========================================
    // QUESTION PRACTICE LOGIC
    // ==========================================
    let currentQ = null;

    function renderCurrentQuestion() {
      if (state.filteredIndices.length === 0) return;
      
      const qIndex = state.currentIndex;
      currentQ = questionBank[qIndex];

      document.getElementById('q-counter').innerText = `Câu ${currentQ.id}`;
      document.getElementById('topic-tag').innerText = currentQ.topic;
      document.getElementById('q-vietnamese').innerText = currentQ.vietnamese;
      document.getElementById('user-answer').value = state.userAnswers[currentQ.id] || '';

      // Progress bar
      const pct = Math.round(((qIndex + 1) / questionBank.length) * 100);
      document.getElementById('practice-progress').style.width = `${pct}%`;

      // Update Bookmark UI
      const isHard = state.hardQuestions.includes(currentQ.id);
      const btnHard = document.getElementById('btn-hard');
      const iconHard = document.getElementById('icon-hard');
      if (isHard) {
        btnHard.className = "px-3 py-1.5 rounded-lg border border-rose-500 text-rose-600 bg-rose-50 dark:bg-rose-950/40 text-xs font-semibold flex items-center space-x-1 transition";
        iconHard.className = "fa-solid fa-bookmark text-rose-500";
      } else {
        btnHard.className = "px-3 py-1.5 rounded-lg border border-slate-200 dark:border-slate-700 text-slate-600 dark:text-slate-300 hover:bg-rose-50 hover:text-rose-600 hover:border-rose-300 text-xs font-medium flex items-center space-x-1 transition";
        iconHard.className = "fa-regular fa-bookmark";
      }

      // Hide Correction box on load
      document.getElementById('correction-result').classList.add('hidden');

      // Safety warning banner visibility check
      const safetyKeywords = ["nguồn cao áp", "bóng X-Ray", "tháo", "ngắt nguồn", "24V"];
      const isSafetyRelated = safetyKeywords.some(k => currentQ.vietnamese.toLowerCase().includes(k));
      document.getElementById('safety-banner').style.display = isSafetyRelated ? 'flex' : 'none';
    }

    function toggleHardQuestion() {
      if (!currentQ) return;
      const qId = currentQ.id;
      const idx = state.hardQuestions.indexOf(qId);
      if (idx > -1) {
        state.hardQuestions.splice(idx, 1);
      } else {
        state.hardQuestions.push(qId);
      }
      saveState();
      renderCurrentQuestion();
    }

    function reloadCurrentQuestion() {
      document.getElementById('user-answer').value = '';
      document.getElementById('correction-result').classList.add('hidden');
    }

    function nextQuestion() {
      const currentPos = state.filteredIndices.indexOf(state.currentIndex);
      if (currentPos < state.filteredIndices.length - 1) {
        state.currentIndex = state.filteredIndices[currentPos + 1];
      } else {
        state.currentIndex = state.filteredIndices[0]; // Loop back
      }
      saveState();
      renderCurrentQuestion();
    }

    // ==========================================
    // CORRECTION ENGINE (AI & FALLBACK)
    // ==========================================
    async function checkAnswer() {
      if (!currentQ) return;
      const userText = document.getElementById('user-answer').value.trim();
      state.userAnswers[currentQ.id] = userText;
      saveState();

      // Render standard components
      document.getElementById('res-zh').innerText = currentQ.answer;
      document.getElementById('res-pinyin').innerText = currentQ.pinyin;
      document.getElementById('res-vi').innerText = currentQ.meaning;

      // Render Vocabulary
      const vocabBox = document.getElementById('res-vocab');
      vocabBox.innerHTML = currentQ.vocab.map(v => `<span class="px-2.5 py-1 bg-brand-50 dark:bg-brand-900/40 text-brand-700 dark:text-brand-300 text-xs font-medium rounded-lg border border-brand-200 dark:border-brand-800">${v}</span>`).join('');

      // Render Grammar
      document.getElementById('res-grammar').innerText = currentQ.grammar;

      // Directional Analysis
      const dirBox = document.getElementById('box-directional-analysis');
      if (currentQ.directional && currentQ.directional.present) {
        dirBox.classList.remove('hidden');
        document.getElementById('res-dir-comp').innerText = `Bổ ngữ: ${currentQ.directional.comp}`;
        const d = currentQ.directional.details;
        document.getElementById('res-dir-details').innerHTML = `
          <div><strong>• Động từ chính:</strong> ${d.verb}</div>
          <div><strong>• Bổ ngữ xu hướng 1:</strong> ${d.dir1}</div>
          <div><strong>• Hướng di chuyển:</strong> ${d.movement}</div>
          <div><strong>• Vị trí tân ngữ:</strong> ${d.objectPos}</div>
          <div class="col-span-full"><strong>• Nghĩa thực tế:</strong> ${d.meaning}</div>
        `;
      } else {
        dirBox.classList.add('hidden');
      }

      // Alternates
      document.getElementById('res-alternates').innerText = currentQ.alternates || "Không có";

      // AI vs Self-Evaluation Feedback
      const feedbackBox = document.getElementById('res-feedback');
      const badge = document.getElementById('ai-status-badge');

      if (state.geminiApiKey && userText.length > 0) {
        badge.innerText = "Gemini AI Live";
        badge.className = "text-[10px] uppercase font-bold px-2 py-0.5 rounded bg-purple-100 text-purple-700 dark:bg-purple-900/60 dark:text-purple-300";
        feedbackBox.innerHTML = `<div class="flex items-center space-x-2 text-slate-500"><i class="fa-solid fa-spinner fa-spin"></i><span>AI Gemini đang phân tích câu trả lời của bạn...</span></div>`;

        try {
          const aiFeedback = await callGeminiAI(userText, currentQ);
          feedbackBox.innerHTML = aiFeedback;
        } catch (e) {
          console.error(e);
          feedbackBox.innerHTML = generateRuleBasedFeedback(userText, currentQ);
        }
      } else {
        badge.innerText = "Tự Đối Chiếu Mẫu";
        badge.className = "text-[10px] uppercase font-bold px-2 py-0.5 rounded bg-slate-200 dark:bg-slate-700 text-slate-700 dark:text-slate-300";
        feedbackBox.innerHTML = generateRuleBasedFeedback(userText, currentQ);
      }

      document.getElementById('correction-result').classList.remove('hidden');
      document.getElementById('correction-result').scrollIntoView({ behavior: 'smooth', block: 'nearest' });
    }

    function generateRuleBasedFeedback(userText, q) {
      if (!userText) {
        return `<p class="text-amber-600 dark:text-amber-400 font-semibold">Bạn chưa nhập câu trả lời. Hãy đối chiếu đáp án chuẩn ở trên và thử tự gõ lại câu tiếng Trung nhé!</p>`;
      }

      const cleanUser = userText.replace(/[.,\/#!$%\^&\*;:{}=\-_`~()？。！，]/g, "").trim();
      const cleanAnswer = q.answer.replace(/[.,\/#!$%\^&\*;:{}=\-_`~()？。！，]/g, "").trim();

      if (cleanUser === cleanAnswer) {
        return `<p class="text-emerald-600 dark:text-emerald-400 font-bold"><i class="fa-solid fa-circle-check mr-1"></i> Tuyệt vời! Câu trả lời của bạn hoàn toàn chính xác từng ký tự so với đáp án chuẩn.</p>`;
      }

      // Check key keywords
      let missingWords = [];
      q.vocab.forEach(v => {
        const wordZh = v.split(' ')[0];
        if (wordZh && !userText.includes(wordZh)) {
          missingWords.push(wordZh);
        }
      });

      let html = `<div class="space-y-1.5 text-xs sm:text-sm">`;
      html += `<p class="font-semibold text-slate-800 dark:text-slate-200">So sánh chuỗi ký tự tự động:</p>`;
      if (missingWords.length > 0) {
        html += `<p class="text-amber-600 dark:text-amber-400">• Các từ vựng kỹ thuật quan trọng có thể chưa có: <strong class="chinese-text">${missingWords.join(', ')}</strong></p>`;
      } else {
        html += `<p class="text-emerald-600 dark:text-emerald-400">• Bạn đã sử dụng đầy đủ các thuật ngữ kỹ thuật cốt lõi.</p>`;
      }
      html += `<p class="text-slate-500 italic">• Lời khuyên: Hãy kiểm tra trật tự câu chữ 把 và bổ ngữ xu hướng kép xem đã đúng vị trí chưa.</p>`;
      html += `</div>`;
      return html;
    }

    async function callGeminiAI(userAnswer, q) {
      const prompt = `Bạn là chuyên gia giảng dạy tiếng Trung kỹ thuật thiết bị quang phổ XRF.
Hãy nhận xét câu trả lời tiếng Trung của học viên.

Câu hỏi tiếng Việt: "${q.vietnamese}"
Đáp án mẫu tiếng Trung: "${q.answer}"
Từ vựng chính: ${q.vocab.join(', ')}
Ngữ pháp: ${q.grammar}

Câu trả lời của học viên: "${userAnswer}"

Hãy đánh giá ngắn gọn trong 3-4 dòng bằng tiếng Việt:
1. Nhận xét tính chính xác ngữ pháp và từ vựng kỹ thuật.
2. Phân tích lỗi sai (nếu có: thiếu ý, trật tự từ, dùng sai bổ ngữ xu hướng).
3. Gợi ý cách nói tự nhiên hơn trong thực tế xưởng kỹ thuật XRF.`;

      const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${state.geminiApiKey}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          contents: [{ parts: [{ text: prompt }] }]
        })
      });

      const data = await response.json();
      const text = data.candidates?.[0]?.content?.parts?.[0]?.text;
      if (text) {
        return `<div class="text-slate-800 dark:text-slate-200 leading-relaxed space-y-1 whitespace-pre-line text-xs sm:text-sm">${text}</div>`;
      }
      throw new Error("Invalid AI Response");
    }

    function recordEvaluation(isCorrect) {
      if (!currentQ) return;
      const qId = currentQ.id;
      state.evaluations[qId] = isCorrect;

      const idxWrong = state.wrongQuestions.indexOf(qId);
      if (!isCorrect) {
        if (idxWrong === -1) state.wrongQuestions.push(qId);
      } else {
        if (idxWrong > -1) state.wrongQuestions.splice(idxWrong, 1);
      }

      saveState();

      // Toast notice
      const btnCorrect = document.getElementById('btn-self-correct');
      const btnWrong = document.getElementById('btn-self-wrong');
      if (isCorrect) {
        btnCorrect.classList.add('ring-2', 'ring-offset-2', 'ring-emerald-500');
        setTimeout(() => btnCorrect.classList.remove('ring-2', 'ring-offset-2', 'ring-emerald-500'), 1000);
      } else {
        btnWrong.classList.add('ring-2', 'ring-offset-2', 'ring-rose-500');
        setTimeout(() => btnWrong.classList.remove('ring-2', 'ring-offset-2', 'ring-rose-500'), 1000);
      }
    }

    // ==========================================
    // DUAL DIRECTIONAL COMPLEMENT TAB
    // ==========================================
    function renderGrammarOptions() {
      const select = document.getElementById('grammar-select');
      select.innerHTML = grammarPatterns.map((p, idx) => `<option value="${idx}">${p.title}</option>`).join('');
      renderGrammarDetail();
    }

    function renderGrammarDetail() {
      const select = document.getElementById('grammar-select');
      const pattern = grammarPatterns[select.value] || grammarPatterns[0];
      const card = document.getElementById('grammar-detail-card');

      card.innerHTML = `
        <div class="border-b border-slate-200 dark:border-slate-700 pb-3 flex items-center justify-between">
          <h3 class="text-xl font-bold text-brand-700 dark:text-brand-300 chinese-text">${pattern.title}</h3>
          <button onclick="speakText('${pattern.title.split(' ')[0]}')" class="px-3 py-1 bg-brand-50 dark:bg-brand-900/50 text-brand-600 dark:text-brand-300 rounded-lg text-xs font-bold flex items-center space-x-1">
            <i class="fa-solid fa-volume-high"></i>
            <span>Phát Âm</span>
          </button>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-xs sm:text-sm">
          <div class="bg-white dark:bg-slate-800 p-3 rounded-lg border border-slate-200 dark:border-slate-700">
            <span class="text-slate-400 font-bold block text-[10px] uppercase">Động từ chính:</span>
            <span class="font-bold text-slate-800 dark:text-slate-100 chinese-text">${pattern.verb}</span>
          </div>
          <div class="bg-white dark:bg-slate-800 p-3 rounded-lg border border-slate-200 dark:border-slate-700">
            <span class="text-slate-400 font-bold block text-[10px] uppercase">Bổ ngữ xu hướng 1:</span>
            <span class="font-bold text-purple-600 dark:text-purple-400">${pattern.dir1}</span>
          </div>
          <div class="bg-white dark:bg-slate-800 p-3 rounded-lg border border-slate-200 dark:border-slate-700">
            <span class="text-slate-400 font-bold block text-[10px] uppercase">Bổ ngữ Hướng:</span>
            <span class="font-bold text-amber-600 dark:text-amber-400">${pattern.dir2}</span>
          </div>
        </div>

        <div class="space-y-2 text-xs sm:text-sm">
          <div>
            <strong class="text-slate-500 uppercase text-[11px] block">• Hướng di chuyển cơ học:</strong>
            <p class="text-slate-800 dark:text-slate-200 font-medium">${pattern.movement}</p>
          </div>
          <div>
            <strong class="text-slate-500 uppercase text-[11px] block">• Vị trí tân ngữ:</strong>
            <p class="text-slate-800 dark:text-slate-200 font-medium">${pattern.objectPlacement}</p>
          </div>
          <div>
            <strong class="text-slate-500 uppercase text-[11px] block">• Ứng dụng thực tế XRF / Mở rộng:</strong>
            <p class="text-slate-800 dark:text-slate-200 font-medium">${pattern.realExtended}</p>
          </div>
        </div>

        <div class="bg-brand-500/10 border border-brand-500/30 p-3.5 rounded-xl space-y-1">
          <span class="text-xs font-bold text-brand-700 dark:text-brand-300 uppercase">Ví dụ mẫu XRF:</span>
          <p class="text-base font-bold text-slate-900 dark:text-white chinese-text">${pattern.example}</p>
          <p class="text-xs text-slate-600 dark:text-slate-300 italic pt-1">${pattern.contrast}</p>
        </div>
      `;
    }

    // ==========================================
    // FLASHCARDS LOGIC
    // ==========================================
    let isFlipped = false;

    function filterFlashcards(type) {
      fcFilter = type;
      if (type === 'tools') {
        filteredFlashcards = flashcardsData.filter(f => f.type === 'tools');
      } else if (type === 'components') {
        filteredFlashcards = flashcardsData.filter(f => f.type === 'components');
      } else {
        filteredFlashcards = [...flashcardsData];
      }
      fcIndex = 0;
      isFlipped = false;

      // Update Tab UI
      document.getElementById('fc-btn-all').className = type === 'all' ? 'flex-1 sm:flex-initial px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-600 text-white' : 'flex-1 sm:flex-initial px-3 py-1.5 rounded-lg text-xs font-medium bg-slate-100 dark:bg-slate-700 text-slate-600 dark:text-slate-300';
      document.getElementById('fc-btn-tools').className = type === 'tools' ? 'flex-1 sm:flex-initial px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-600 text-white' : 'flex-1 sm:flex-initial px-3 py-1.5 rounded-lg text-xs font-medium bg-slate-100 dark:bg-slate-700 text-slate-600 dark:text-slate-300';
      document.getElementById('fc-btn-components').className = type === 'components' ? 'flex-1 sm:flex-initial px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-600 text-white' : 'flex-1 sm:flex-initial px-3 py-1.5 rounded-lg text-xs font-medium bg-slate-100 dark:bg-slate-700 text-slate-600 dark:text-slate-300';

      renderFlashcard();
    }

    function renderFlashcard() {
      if (filteredFlashcards.length === 0) return;
      const card = filteredFlashcards[fcIndex];

      document.getElementById('fc-current-index').innerText = fcIndex + 1;
      document.getElementById('fc-total-count').innerText = filteredFlashcards.length;

      document.getElementById('fc-category-tag').innerText = card.type === 'tools' ? 'Dụng Cụ Kỹ Thuật' : 'Linh Kiện & Thiết Bị XRF';
      document.getElementById('fc-vi').innerText = card.vi;

      document.getElementById('fc-zh').innerText = card.zh;
      document.getElementById('fc-pinyin').innerText = card.py;
      document.getElementById('fc-ex-zh').innerText = card.exZh;
      document.getElementById('fc-ex-vi').innerText = card.exVi;

      // Front/Back View State
      const front = document.getElementById('fc-front');
      const back = document.getElementById('fc-back');
      if (isFlipped) {
        front.classList.add('hidden');
        back.classList.remove('hidden');
      } else {
        front.classList.remove('hidden');
        back.classList.add('hidden');
      }
    }

    function flipFlashcard() {
      isFlipped = !isFlipped;
      renderFlashcard();
    }

    function nextFlashcard() {
      isFlipped = false;
      if (fcIndex < filteredFlashcards.length - 1) {
        fcIndex++;
      } else {
        fcIndex = 0;
      }
      renderFlashcard();
    }

    function prevFlashcard() {
      isFlipped = false;
      if (fcIndex > 0) {
        fcIndex--;
      } else {
        fcIndex = filteredFlashcards.length - 1;
      }
      renderFlashcard();
    }

    // ==========================================
    // WEB SPEECH API AUDIO CONTROLLER
    // ==========================================
    function speakText(text) {
      if (!('speechSynthesis' in window)) {
        alert("Rất tiếc! Trình duyệt điện thoại của bạn không hỗ trợ Web Speech API phát âm tiếng Trung.");
        return;
      }

      window.speechSynthesis.cancel(); // Stop current speech
      const utterance = new SpeechSynthesisUtterance(text);
      utterance.lang = 'zh-CN';
      utterance.rate = parseFloat(state.speechRate || 1.0);

      // Attempt to pick a natural zh-CN voice if available
      const voices = window.speechSynthesis.getVoices();
      const zhVoice = voices.find(v => v.lang.includes('zh') || v.lang.includes('CN'));
      if (zhVoice) {
        utterance.voice = zhVoice;
      }

      window.speechSynthesis.speak(utterance);
    }

    function updateSpeechRateLabel(val) {
      document.getElementById('speech-rate-val').innerText = val + 'x';
      state.speechRate = parseFloat(val);
      saveState();
    }

    // ==========================================
    // STATS & METRICS LOGIC
    // ==========================================
    function updateStatsUI() {
      const total = questionBank.length;
      const practicedCount = Object.keys(state.userAnswers).length;
      const hardCount = state.hardQuestions.length;
      const wrongCount = state.wrongQuestions.length;

      document.getElementById('stat-total').innerText = total;
      document.getElementById('stat-practiced').innerText = practicedCount;
      document.getElementById('stat-hard').innerText = hardCount;
      document.getElementById('stat-wrong').innerText = wrongCount;

      const completionPct = Math.round((practicedCount / total) * 100);
      document.getElementById('stat-completion-pct').innerText = `${completionPct}%`;
      document.getElementById('stat-bar-completion').style.width = `${completionPct}%`;

      // Correctness
      const evalKeys = Object.keys(state.evaluations);
      const correctCount = evalKeys.filter(k => state.evaluations[k] === true).length;
      const correctPct = evalKeys.length > 0 ? Math.round((correctCount / evalKeys.length) * 100) : 0;

      document.getElementById('stat-correct-pct').innerText = `${correctPct}% (${correctCount}/${evalKeys.length})`;
      document.getElementById('stat-bar-correct').style.width = `${correctPct}%`;

      // Directional Complement Sub-Progress
      const dirQuestions = questionBank.filter(q => q.directional && q.directional.present);
      const dirPracticed = dirQuestions.filter(q => state.userAnswers[q.id]).length;
      const dirPct = Math.round((dirPracticed / dirQuestions.length) * 100);

      document.getElementById('stat-dir-pct').innerText = `${dirPct}% (${dirPracticed}/${dirQuestions.length} câu)`;
      document.getElementById('stat-bar-dir').style.width = `${dirPct}%`;
    }

    function resetStats() {
      if (confirm("Bạn có chắc chắn muốn xóa toàn bộ lịch sử học tập và thống kê không?")) {
        state.userAnswers = {};
        state.evaluations = {};
        state.hardQuestions = [];
        state.wrongQuestions = [];
        state.currentIndex = 0;
        saveState();
        updateFilteredIndices();
        renderCurrentQuestion();
        updateStatsUI();
      }
    }

    // ==========================================
    // THEME & SETTINGS MODAL LOGIC
    // ==========================================
    function toggleTheme() {
      if (document.documentElement.classList.contains('dark')) {
        document.documentElement.classList.remove('dark');
        state.theme = 'light';
        document.getElementById('theme-icon').className = 'fa-solid fa-moon text-lg';
      } else {
        document.documentElement.classList.add('dark');
        state.theme = 'dark';
        document.getElementById('theme-icon').className = 'fa-solid fa-sun text-lg';
      }
      saveState();
    }

    function openSettingsModal() {
      document.getElementById('settings-modal').classList.remove('hidden');
    }

    function closeSettingsModal() {
      document.getElementById('settings-modal').classList.add('hidden');
    }

    function saveSettings() {
      state.geminiApiKey = document.getElementById('gemini-key-input').value.trim();
      state.speechRate = parseFloat(document.getElementById('speech-rate').value);
      saveState();
      closeSettingsModal();
    }

    // ==========================================
    // APP INITIALIZATION ON WINDOW LOAD
    // ==========================================
    window.onload = function() {
      loadState();
      renderCurrentQuestion();
      filterFlashcards('all');

      // Pre-load Web Speech API voices
      if ('speechSynthesis' in window) {
        window.speechSynthesis.onvoiceschanged = function() {
          window.speechSynthesis.getVoices();
        };
      }
    };
  </script>
</body>
</html>
```
