---
marp: true
theme: default
paginate: true
style: |
  section {
    font-family: 'Helvetica Neue', 'Hiragino Sans', 'Noto Sans JP', sans-serif;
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
---
<script src="theme/js/tailwindcss.js"></script>
<script src="theme/js/tailwind.config.js"></script>

<!-- _class: lead -->
<!-- _paginate: false -->

# レイアウトパターン集

スライド作成で使い回せる型のカタログ

---

<!-- パターン1: 表紙（タイトルスライド） -->
<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _backgroundColor: transparent -->

<div class="absolute inset-0 bg-gradient-to-r from-emerald-600 to-emerald-300"></div>

<div class="relative z-10 text-white h-full flex flex-col justify-center">
  <p class="text-em-3xl font-semibold">プレゼンタイトル</p>
  <p class="text-em-xl mt-4 opacity-90">サブタイトルをここに書く</p>
  <p class="text-em-base mt-4 opacity-70">日付</p>
  <p class="absolute bottom-4 right-4 text-em-lg font-semibold">発表者名</p>
</div>

---

<!-- パターン2: セクション区切り -->
<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _backgroundColor: transparent -->

<div class="absolute inset-0 bg-gradient-to-r from-emerald-600 to-emerald-300"></div>

<div class="relative z-10 text-white h-full flex flex-col justify-center">
  <p class="text-em-base font-bold tracking-widest opacity-70">SECTION 01</p>
  <p class="text-em-3xl font-semibold mt-4">セクションタイトル</p>
  <p class="text-em-base mt-4 opacity-80">セクションの簡単な説明文</p>
</div>

---

<!-- パターン3: シンプルリスト -->

<div class="-mt-8">
<div class="text-em-2xl font-bold text-emerald-700">シンプルリスト</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">ポイント1: 概要をここに書く</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">ポイント2: 概要をここに書く</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">ポイント3: 概要をここに書く</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4">ポイント4: 概要をここに書く</div>
</div>
</div>

---

<!-- パターン4: 2カラム比較 -->

<div class="text-em-2xl font-bold text-emerald-700">2カラム比較</div>

<div class="grid grid-cols-2 gap-6 mt-6 text-em-base">
  <div class="bg-gray-50 rounded-xl shadow-lg p-6 border-l-4 border-gray-400">
    <h3 class="text-em-xl font-bold mb-3 text-emerald-700">Before</h3>
    <ul class="space-y-2">
      <li>項目A</li>
      <li>項目B</li>
      <li>項目C</li>
    </ul>
  </div>
  <div class="bg-gray-50 rounded-xl shadow-lg p-6 border-l-4 border-emerald-500">
    <h3 class="text-em-xl font-bold mb-3 text-emerald-400">After</h3>
    <ul class="space-y-2">
      <li>項目A（改善後）</li>
      <li>項目B（改善後）</li>
      <li>項目C（改善後）</li>
    </ul>
  </div>
</div>

---

<!-- パターン5: 3カラム統計 -->

<div class="text-em-2xl font-bold text-emerald-700">数字で見る結果</div>

<div class="grid grid-cols-3 gap-4 mt-8 text-center">
  <div class="bg-gray-50 rounded-xl p-6 shadow">
    <div class="text-em-3xl font-bold text-emerald-700">85%</div>
    <div class="text-gray-500 text-em-base mt-2">満足度</div>
  </div>
  <div class="bg-gray-50 rounded-xl p-6 shadow">
    <div class="text-em-3xl font-bold text-emerald-500">120名</div>
    <div class="text-gray-500 text-em-base mt-2">参加者数</div>
  </div>
  <div class="bg-gray-50 rounded-xl p-6 shadow">
    <div class="text-em-3xl font-bold text-emerald-700">3ヶ月</div>
    <div class="text-gray-500 text-em-base mt-2">期間</div>
  </div>
</div>

---

<!-- パターン6: テキスト + 画像（右配置） -->

<div class="text-em-2xl font-bold text-emerald-700">テキスト + 画像</div>

<div class="grid grid-cols-2 gap-8 mt-6 items-center">
  <div class="text-em-base space-y-3">
    <p>左側にテキストの説明を書く。</p>
    <p>画像と合わせて内容を伝えたいときに使う。</p>
    <div class="bg-gray-50 rounded-lg p-4">ポイント1</div>
    <div class="bg-gray-50 rounded-lg p-4">ポイント2</div>
  </div>
  <div class="bg-gray-200 rounded-xl h-64 flex items-center justify-center text-gray-400">
    画像エリア
  </div>
</div>

---

<!-- パターン7: 引用・メッセージ -->

<div class="flex items-center justify-center h-full">
  <div class="text-center max-w-2xl">
    <div class="text-em-2xl font-bold text-emerald-700 leading-relaxed">
      "ここに印象的な一言や<br>引用を入れる"
    </div>
    <div class="text-gray-500 text-em-base mt-6">— 出典・著者名</div>
  </div>
</div>

---

<!-- パターン8: タイムライン -->

<div class="text-em-2xl font-bold text-emerald-700">タイムライン</div>

<div class="grid grid-cols-4 gap-4 mt-8 text-center text-em-base">
  <div>
    <div class="bg-emerald-700 text-white rounded-full w-12 h-12 flex items-center justify-center mx-auto font-bold">1</div>
    <div class="font-bold mt-3">ステップ1</div>
    <div class="text-gray-500 mt-1">説明文</div>
  </div>
  <div>
    <div class="bg-emerald-700 text-white rounded-full w-12 h-12 flex items-center justify-center mx-auto font-bold">2</div>
    <div class="font-bold mt-3">ステップ2</div>
    <div class="text-gray-500 mt-1">説明文</div>
  </div>
  <div>
    <div class="bg-emerald-500 text-white rounded-full w-12 h-12 flex items-center justify-center mx-auto font-bold">3</div>
    <div class="font-bold mt-3">ステップ3</div>
    <div class="text-gray-500 mt-1">説明文</div>
  </div>
  <div>
    <div class="bg-emerald-500 text-white rounded-full w-12 h-12 flex items-center justify-center mx-auto font-bold">4</div>
    <div class="font-bold mt-3">ステップ4</div>
    <div class="text-gray-500 mt-1">説明文</div>
  </div>
</div>

---

<!-- パターン9: まとめ・要点 -->

<div class="text-em-2xl font-bold text-emerald-700">まとめ</div>

<div class="mt-6 space-y-4">
  <div class="bg-gray-50 rounded-lg p-5 border-l-4 border-emerald-700 flex items-start gap-4">
    <div class="text-em-xl font-bold text-emerald-700">01</div>
    <div class="text-em-base"><strong>要点タイトル</strong> — 説明文をここに書く</div>
  </div>
  <div class="bg-gray-50 rounded-lg p-5 border-l-4 border-emerald-700 flex items-start gap-4">
    <div class="text-em-xl font-bold text-emerald-700">02</div>
    <div class="text-em-base"><strong>要点タイトル</strong> — 説明文をここに書く</div>
  </div>
  <div class="bg-gray-50 rounded-lg p-5 border-l-4 border-emerald-500 flex items-start gap-4">
    <div class="text-em-xl font-bold text-emerald-500">03</div>
    <div class="text-em-base"><strong>要点タイトル</strong> — 説明文をここに書く</div>
  </div>
</div>

---

<!-- パターン11: アコーディオン（一覧） -->

<div class="text-em-2xl font-bold text-emerald-700">アコーディオンリスト</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">項目A: タイトル</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">項目B: タイトル</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">項目C: タイトル</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold">項目D: タイトル</div>
</div>

---

<!-- パターン11a: アコーディオン（A展開） -->

<div class="text-em-2xl font-bold text-emerald-700 fade-out">アコーディオンリスト</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-emerald-200 to-emerald-50 rounded-lg p-4 font-semibold border-l-4 border-emerald-500">項目A: タイトル</div>
  <div class="accordion-content bg-white rounded-lg p-5 text-em-base border-l-4 border-emerald-300 ml-4">
    <p>ここに詳細内容を書く。</p>
    <ul class="mt-2 space-y-1">
      <li>ポイント1</li>
      <li>ポイント2</li>
      <li>ポイント3</li>
    </ul>
  </div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">項目B: タイトル</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">項目C: タイトル</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">項目D: タイトル</div>
</div>

---

<!-- パターン11b: アコーディオン（B展開） -->

<div class="text-em-2xl font-bold text-emerald-700 fade-out">アコーディオンリスト</div>

<div class="mt-6 space-y-3 text-em-lg">
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">項目A: タイトル</div>
  <div class="bg-gradient-to-t from-emerald-200 to-emerald-50 rounded-lg p-4 font-semibold border-l-4 border-emerald-500">項目B: タイトル</div>
  <div class="accordion-content bg-white rounded-lg p-5 text-em-base border-l-4 border-emerald-300 ml-4">
    <p>ここに詳細内容を書く。</p>
    <ul class="mt-2 space-y-1">
      <li>ポイント1</li>
      <li>ポイント2</li>
      <li>ポイント3</li>
    </ul>
  </div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">項目C: タイトル</div>
  <div class="bg-gradient-to-t from-gray-200 to-gray-50 rounded-lg p-4 font-semibold fade-out">項目D: タイトル</div>
</div>

---

<!-- パターン12: エンドスライド -->
<!-- _class: lead -->
<!-- _paginate: false -->

<div class="text-center">
  <div class="text-em-3xl font-bold text-emerald-700 mb-6">Thank You</div>
  <div class="text-gray-500 text-em-lg">ご質問はお気軽にどうぞ</div>
</div>
