---
marp: true
theme: default
paginate: true
style: |
  section {
    font-family: 'Helvetica Neue', 'Hiragino Sans', 'Noto Sans JP', sans-serif;
  }
  @keyframes zoom-to-brisbane {
    0% { transform: scale(1); transform-origin: 95% 95%; }
    100% { transform: scale(7.5); transform-origin: 100% 98%; }
  }
  .zoom-brisbane {
    max-height: 384px;
    animation: zoom-to-brisbane 3s ease-in-out forwards;
  }
  @keyframes accordion-open {
    0% { max-height: 0; opacity: 0; }
    100% { max-height: 400px; opacity: 1; }
  }
  @keyframes fade-out {
    0% { opacity: 1; max-height: 60px; }
    100% { opacity: 0; max-height: 0; padding: 0; margin: 0; overflow: hidden; }
  }
  .accordion-content {
    animation: accordion-open 0.8s ease-out forwards;
    overflow: hidden;
  }
  .fade-out {
    animation: fade-out 0.6s ease-out forwards;
  }
  @keyframes carousel-1 {
    0% { opacity: 0; transform: translateX(-30px); }
    5% { opacity: 1; transform: translateX(0); }
    45% { opacity: 1; transform: translateX(0); }
    50% { opacity: 0; transform: translateX(30px); }
    100% { opacity: 0; transform: translateX(30px); }
  }
  @keyframes carousel-2 {
    0% { opacity: 0; transform: translateX(-30px); }
    50% { opacity: 0; transform: translateX(-30px); }
    55% { opacity: 1; transform: translateX(0); }
    95% { opacity: 1; transform: translateX(0); }
    100% { opacity: 0; transform: translateX(30px); }
  }
  .img-carousel {
    position: relative;
  }
  .img-carousel img {
    position: absolute;
    top: 0;
    left: 0;
  }
  .img-carousel img:nth-child(1) {
    animation: carousel-1 15s ease-in-out infinite;
  }
  .img-carousel img:nth-child(2) {
    animation: carousel-2 15s ease-in-out infinite;
  }
---

<script src="../theme/js/tailwindcss.js"></script>
<script src="../theme/js/tailwind.config.js"></script>

<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _backgroundColor: transparent -->

<div class="absolute inset-0 bg-gradient-to-r from-emerald-600 to-emerald-300"></div>

<div class="relative z-10 text-white h-full flex flex-col justify-center">
  <p class="text-em-3xl font-semibold">オーストラリア大学院で何が学べるのか</p>
  <p class="text-em-xl mt-4 opacity-90">将来の皆さん、皆さんのご子息の参考に</p>
  <p class="text-em-base mt-4 opacity-70">2026/03/12</p>
  <p class="absolute bottom-4 right-4 text-em-lg font-semibold">石原 大河</p>
</div>

---

<!-- _paginate: false -->

<div class="-mt-8">
<div class="text-em-2xl font-bold text-emerald-700">目次</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">1. どこ？</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">2. 学校の紹介</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">3. カレンダー</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">4. 各学期の授業内容</div>
</div>

---

<div class="text-em-2xl font-bold text-emerald-700">どこ？</div>

<div class="grid grid-cols-2 gap-8 mt-6 items-center">
  <div class="text-em-base space-y-3">
    <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">オーストラリア東海岸、クイーンズランド州の州都</div>
    <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">ブリスベン（Brisbane） — 人口約260万人</div>
    <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">年間を通じて温暖な気候</div>
  </div>
  <div class="flex flex-col items-center justify-center">
    <img src="images/queensland_map.svg.png" class="rounded-xl shadow-lg max-h-96" />
    <div class="text-gray-400 text-xs mt-1">Map: Wikimedia Commons, CC BY-SA 3.0</div>
  </div>
</div>

---

<div class="text-em-2xl font-bold text-emerald-700">ブリスベンはここ</div>

<div class="grid grid-cols-2 gap-8 mt-6 items-center">
  <div class="text-em-base space-y-3">
    <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">オーストラリア東海岸、クイーンズランド州の州都</div>
    <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">ブリスベン（Brisbane） — 人口約260万人</div>
    <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">年間を通じて温暖な気候</div>
  </div>
  <div class="flex flex-col items-center justify-center">
    <div class="rounded-xl shadow-lg overflow-hidden" style="max-height: 384px;">
      <img src="images/queensland_map.svg.png" class="zoom-brisbane" />
    </div>
    <div class="text-gray-400 text-xs mt-1">Map: Wikimedia Commons, CC BY-SA 3.0</div>
  </div>
</div>

---

<div class="text-em-2xl font-bold text-emerald-700">学校の紹介 — QUT</div>

<div class="grid grid-cols-2 gap-8 mt-6 items-center">
  <div class="text-em-base space-y-3">
    <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">Queensland University of Technology</div>
    <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">Gardens Point キャンパス（市内中心部）</div>
    <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">「The University for The Real World」がモットー</div>
  </div>
  <div class="flex flex-col items-center justify-center">
    <video src="movie/qut_campus.mp4" autoplay loop muted playsinline style="border-radius: 12px; max-height: 350px;"></video>
  </div>
</div>

---

<div class="text-em-2xl font-bold text-emerald-700">カレンダー</div>

<div class="flex justify-center mt-4">
  <img src="images/academic-calendar.png" class="rounded-xl shadow-lg" style="max-height: 500px;" />
</div>

---

<!-- セクション: 1年目 1学期前半 -->
<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _backgroundColor: transparent -->

<div class="absolute inset-0 bg-gradient-to-r from-emerald-600 to-emerald-300"></div>

<div class="relative z-10 text-white h-full flex flex-col justify-center">
  <p class="text-em-base font-bold tracking-widest opacity-70">SEMESTER 1 — FIRST HALF</p>
  <p class="text-em-3xl font-semibold mt-4">1年目 1学期前半</p>
  <p class="text-em-base mt-4 opacity-80">2023年 Week A</p>
</div>

---

<!-- 一覧: 1年目 1学期前半 -->

<div class="text-em-2xl font-bold text-emerald-700">1年目 1学期前半</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN551 Computer Systems Fundamentals</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN552 Systems Analysis and Design</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN554 Databases</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN555 Introduction to Programming</div>
</div>

---

<!-- 展開: IFN551 -->

<div class="text-em-2xl font-bold text-emerald-700 fade-out">1年目 1学期前半</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-emerald-200 to-emerald-50 rounded-lg p-4 font-semibold border-l-4 border-emerald-500">IFN551 Computer Systems Fundamentals</div>
  <div class="accordion-content bg-white rounded-lg p-5 text-em-base border-l-4 border-emerald-300 ml-4">
    <div class="grid grid-cols-2 gap-4 items-start">
      <div>
        <p class="font-bold text-emerald-700 mb-2">内容</p>
        <p>コンピュータの基礎。2進数・8進数・10進数・16進数の変換計算や、LMC（Little Man Computer）を使ってコンピュータの動作原理を理解する。</p>
        <p class="font-bold text-emerald-700 mt-3 mb-2">印象</p>
        <p>日本の算数の強さを感じた</p>
      </div>
      <div>
        <p class="font-bold text-emerald-700 mb-2">課題</p>
        <img src="images/551_assignment.png" class="rounded-lg shadow" style="max-height: 350px;" />
      </div>
    </div>
  </div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN552 Systems Analysis and Design</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN554 Databases</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN555 Introduction to Programming</div>
</div>

---

<!-- 展開: IFN554 -->

<div class="text-em-2xl font-bold text-emerald-700 fade-out">1年目 1学期前半</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN551 Computer Systems Fundamentals</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN552 Systems Analysis and Design</div>
  <div class="bg-gradient-to-t from-emerald-200 to-emerald-50 rounded-lg p-4 font-semibold border-l-4 border-emerald-500">IFN554 Databases</div>
  <div class="accordion-content bg-white rounded-lg p-5 text-em-base border-l-4 border-emerald-300 ml-4">
    <div class="grid grid-cols-2 gap-4 items-start">
      <div>
        <p class="font-bold text-emerald-700 mb-2">内容</p>
        <p>ORMを学んでマッピングし、実際にSQLを叩いてデータベースを操作する授業。</p>
        <p class="font-bold text-emerald-700 mt-3 mb-2">印象</p>
        <p>2人1組のインド人パートナーが意味不明すぎて、課題を一人で提出した</p>
      </div>
      <div>
        <p class="font-bold text-emerald-700 mb-2">課題</p>
        <img src="images/554_orm_diagram.png" class="rounded-lg shadow" style="max-height: 350px;" />
      </div>
    </div>
  </div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN555 Introduction to Programming</div>
</div>

---

<!-- セクション: 1年目 1学期後半 -->
<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _backgroundColor: transparent -->

<div class="absolute inset-0 bg-gradient-to-r from-emerald-600 to-emerald-300"></div>

<div class="relative z-10 text-white h-full flex flex-col justify-center">
  <p class="text-em-base font-bold tracking-widest opacity-70">SEMESTER 1 — SECOND HALF</p>
  <p class="text-em-3xl font-semibold mt-4">1年目 1学期後半</p>
  <p class="text-em-base mt-4 opacity-80">2023年 Week B</p>
</div>

---

<!-- 一覧: 1年目 1学期後半 -->

<div class="text-em-2xl font-bold text-emerald-700">1年目 1学期後半</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN553 Introduction to Security and Networking</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN556 Object Oriented Programming</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN557 Rapid Web Development</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN558 Management Information Systems</div>
</div>

---

<!-- 展開: IFN557 -->

<div class="text-em-2xl font-bold text-emerald-700 fade-out">1年目 1学期後半</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN553 Introduction to Security and Networking</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN556 Object Oriented Programming</div>
  <div class="bg-gradient-to-t from-emerald-200 to-emerald-50 rounded-lg p-4 font-semibold border-l-4 border-emerald-500">IFN557 Rapid Web Development</div>
  <div class="accordion-content bg-white rounded-lg p-5 text-em-base border-l-4 border-emerald-300 ml-4">
    <div class="grid grid-cols-2 gap-4 items-start">
      <div>
        <p class="font-bold text-emerald-700 mb-2">内容</p>
        <p>PythonのFlaskを使って仮想のECサイトを構築。学部生が1学期かけてやる内容を5週間で課題サイト2つ提出。</p>
        <p class="font-bold text-emerald-700 mt-3 mb-2">印象</p>
        <p>エラーでスタックするたびに図書館でクラスメイトと団結して乗り越えた</p>
      </div>
      <div>
        <p class="font-bold text-emerald-700 mb-2">課題</p>
        <video src="movie/557_compressed.mp4" autoplay loop muted playsinline class="rounded-lg shadow" style="max-height: 350px;"></video>
      </div>
    </div>
  </div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN558 Management Information Systems</div>
</div>

---

<!-- 展開: IFN558 -->

<div class="text-em-2xl font-bold text-emerald-700 fade-out">1年目 1学期後半</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN553 Introduction to Security and Networking</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN556 Object Oriented Programming</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN557 Rapid Web Development</div>
  <div class="bg-gradient-to-t from-emerald-200 to-emerald-50 rounded-lg p-4 font-semibold border-l-4 border-emerald-500">IFN558 Management Information Systems</div>
  <div class="accordion-content bg-white rounded-lg p-5 text-em-base border-l-4 border-emerald-300 ml-4">
    <div class="grid grid-cols-2 gap-4 items-start">
      <div>
        <p class="font-bold text-emerald-700 mb-2">内容</p>
        <p>データから因果関係や相関関係を見つけ、クライアントに説明する練習をする授業。</p>
        <p class="font-bold text-emerald-700 mt-3 mb-2">印象</p>
        <p>Bizreachに入社してから使っていたツールの発音が「タブロー」だと知った</p>
      </div>
      <div>
        <p class="font-bold text-emerald-700 mb-2">課題</p>
        <img src="images/558_assignment.png" class="rounded-lg shadow" style="max-height: 350px;" />
      </div>
    </div>
  </div>
</div>

---

<!-- セクション: 1年目 2学期 -->
<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _backgroundColor: transparent -->

<div class="absolute inset-0 bg-gradient-to-r from-emerald-600 to-emerald-300"></div>

<div class="relative z-10 text-white h-full flex flex-col justify-center">
  <p class="text-em-base font-bold tracking-widest opacity-70">SEMESTER 2</p>
  <p class="text-em-3xl font-semibold mt-4">1年目 2学期</p>
  <p class="text-em-base mt-4 opacity-80">2023年</p>
</div>

---

<!-- 一覧: 1年目 2学期 -->

<div class="text-em-2xl font-bold text-emerald-700">1年目 2学期</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN563 Object Oriented Design</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN507 Network Systems</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN509 Data Exploration and Mining</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN657 Principles of Software Security</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN564 Data Structures and Algorithms</div>
</div>

---

<!-- 展開: IFN563 -->

<div class="text-em-2xl font-bold text-emerald-700 fade-out">1年目 2学期</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-emerald-200 to-emerald-50 rounded-lg p-4 font-semibold border-l-4 border-emerald-500">IFN563 Object Oriented Design</div>
  <div class="accordion-content bg-white rounded-lg p-5 text-em-base border-l-4 border-emerald-300 ml-4">
    <div class="grid grid-cols-2 gap-4 items-start">
      <div>
        <p class="font-bold text-emerald-700 mb-2">内容</p>
        <p>オブジェクト指向での開発を学ぶ。3人組でターミナル上で動くゲームを制作。</p>
        <p class="font-bold text-emerald-700 mt-3 mb-2">印象</p>
        <p>ダイアグラムで議論しながら自由に協働できた</p>
      </div>
      <div>
        <p class="font-bold text-emerald-700 mb-2">課題</p>
        <video src="movie/563_compressed.mp4" autoplay loop muted playsinline class="rounded-lg shadow" style="max-height: 350px;"></video>
      </div>
    </div>
  </div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN507 Network Systems</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN509 Data Exploration and Mining</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN657 Principles of Software Security</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN564 Data Structures and Algorithms</div>
</div>

---

<!-- セクション: 2年目 1学期 -->
<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _backgroundColor: transparent -->

<div class="absolute inset-0 bg-gradient-to-r from-emerald-600 to-emerald-300"></div>

<div class="relative z-10 text-white h-full flex flex-col justify-center">
  <p class="text-em-base font-bold tracking-widest opacity-70">SEMESTER 1</p>
  <p class="text-em-3xl font-semibold mt-4">2年目 1学期</p>
  <p class="text-em-base mt-4 opacity-80">2024年</p>
</div>

---

<!-- 一覧: 2年目 1学期 -->

<div class="text-em-2xl font-bold text-emerald-700">2年目 1学期</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN664 Advanced Algorithms and Computational Complexity</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN666 Web and Mobile Application Development</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN711 IT Industry Project</div>
</div>

---

<!-- 展開: IFN711 -->

<div class="text-em-2xl font-bold text-emerald-700 fade-out">2年目 1学期</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN664 Advanced Algorithms and Computational Complexity</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN666 Web and Mobile Application Development</div>
  <div class="bg-gradient-to-t from-emerald-200 to-emerald-50 rounded-lg p-4 font-semibold border-l-4 border-emerald-500">IFN711 IT Industry Project</div>
  <div class="accordion-content bg-white rounded-lg p-5 text-em-base border-l-4 border-emerald-300 ml-4">
    <div class="grid grid-cols-2 gap-4 items-start">
      <div>
        <p class="font-bold text-emerald-700 mb-2">内容</p>
        <p>ウォーターフォールやアジャイルを学び、5人1組で実企業の案件に取り組む。</p>
        <p class="font-bold text-emerald-700 mt-3 mb-2">印象</p>
        <p>意味がわからないままスクラムに突入しカオスに。納期前に休日ハッカソンで無理やり形にした</p>
      </div>
      <div>
        <p class="font-bold text-emerald-700 mb-2">課題</p>
        <div class="img-carousel" style="height: 350px;">
          <img src="images/711_1.png" class="rounded-lg shadow" style="max-height: 350px;" />
          <img src="images/711_2.png" class="rounded-lg shadow" style="max-height: 350px;" />
        </div>
      </div>
    </div>
  </div>
</div>

---

<!-- セクション: 2年目 2学期 -->
<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _backgroundColor: transparent -->

<div class="absolute inset-0 bg-gradient-to-r from-emerald-600 to-emerald-300"></div>

<div class="relative z-10 text-white h-full flex flex-col justify-center">
  <p class="text-em-base font-bold tracking-widest opacity-70">SEMESTER 2</p>
  <p class="text-em-3xl font-semibold mt-4">2年目 2学期</p>
  <p class="text-em-base mt-4 opacity-80">2024年</p>
</div>

---

<!-- 一覧: 2年目 2学期 -->

<div class="text-em-2xl font-bold text-emerald-700">2年目 2学期</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">CAB432 Cloud Computing</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN680 AI and Machine Learning</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">IFN712 Research in IT Practice</div>
</div>

---

<!-- 展開: IFN680 -->

<div class="text-em-2xl font-bold text-emerald-700 fade-out">2年目 2学期</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">CAB432 Cloud Computing</div>
  <div class="bg-gradient-to-t from-emerald-200 to-emerald-50 rounded-lg p-4 font-semibold border-l-4 border-emerald-500">IFN680 AI and Machine Learning</div>
  <div class="accordion-content bg-white rounded-lg p-5 text-em-base border-l-4 border-emerald-300 ml-4">
    <div class="grid grid-cols-2 gap-4 items-start">
      <div>
        <p class="font-bold text-emerald-700 mb-2">内容</p>
        <p>探索アルゴリズム、画像認識モデル、倉庫番ゲームを解くエージェント制作など。</p>
        <p class="font-bold text-emerald-700 mt-3 mb-2">印象</p>
        <p>地道にチューニングする作業の連続で、華やかなAIのイメージとは全然違った</p>
      </div>
      <div>
        <p class="font-bold text-emerald-700 mb-2">課題</p>
        <img src="images/680_assignment.png" class="rounded-lg shadow" style="max-height: 350px;" />
      </div>
    </div>
  </div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN712 Research in IT Practice</div>
</div>

---

<!-- 展開: IFN712 -->

<div class="text-em-2xl font-bold text-emerald-700 fade-out">2年目 2学期</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">CAB432 Cloud Computing</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">IFN680 AI and Machine Learning</div>
  <div class="bg-gradient-to-t from-emerald-200 to-emerald-50 rounded-lg p-4 font-semibold border-l-4 border-emerald-500">IFN712 Research in IT Practice</div>
  <div class="accordion-content bg-white rounded-lg p-5 text-em-base border-l-4 border-emerald-300 ml-4">
    <div>
      <p class="font-bold text-emerald-700 mb-2">内容</p>
      <p>アサインされた研究テーマでプレゼンを繰り返し、最終的にプチ論文を書く授業。</p>
      <p class="font-bold text-emerald-700 mt-3 mb-2">研究テーマ</p>
      <p class="italic">"Improving LEO Orbit Prediction Accuracy Using Machine Learning Approaches with Enhanced Data"</p>
      <p class="font-bold text-emerald-700 mt-3 mb-2">印象</p>
      <p>意味がわからないまま論文を書いて奇跡的に単位が出た。当時のClaudeには感謝してもしきれない。あまり思い出したくない授業。</p>
    </div>
  </div>
</div>

---

<!-- クロージング -->
<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _backgroundColor: transparent -->

<div class="absolute inset-0 bg-gradient-to-r from-emerald-600 to-emerald-300"></div>

<div class="relative z-10 text-white h-full flex flex-col justify-center">
  <p class="text-em-2xl font-semibold">振り返ってみて、</p>
</div>

---

<div class="text-em-2xl font-bold text-emerald-700">大学院で得たもの</div>

<div class="mt-6 space-y-4">
  <div class="bg-gray-50 rounded-lg p-5 border-l-4 border-emerald-700 flex items-start gap-4">
    <div class="text-em-xl font-bold text-emerald-700">01</div>
    <div class="text-em-base"><strong>助けを求め合う文化</strong> — 誰もが惜しげもなく助けを求め、求められる環境だった。タスクがきつい時こそ気軽にオープンに声を上げる心持ちを学んだ。</div>
  </div>
  <div class="bg-gray-50 rounded-lg p-5 border-l-4 border-emerald-500 flex items-start gap-4">
    <div class="text-em-xl font-bold text-emerald-500">02</div>
    <div class="text-em-base"><strong>解のない問いへの愚直さ</strong> — 正解がない課題に対して、とにかく手を動かして前に進む。その泥臭いプロセスこそが力になると実感した。</div>
  </div>
</div>

---

<!-- エンドスライド -->
<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _backgroundColor: transparent -->

<div class="absolute inset-0 bg-gradient-to-r from-emerald-600 to-emerald-300"></div>

<div class="relative z-10 text-center text-white">
  <p class="text-em-3xl font-bold">Thank You</p>
  <p class="text-em-lg mt-6 opacity-80">ご質問はお気軽にどうぞ</p>
</div>
