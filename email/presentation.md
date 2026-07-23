---
marp: true
theme: default
paginate: true
style: |
  section {
    font-family: 'Helvetica Neue', 'Hiragino Sans', 'Noto Sans JP', sans-serif;
  }
---
<script src="../theme/js/tailwindcss.js"></script>
<script src="../theme/js/tailwind.config.js"></script>

<!-- 1. 表紙 -->
<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _backgroundColor: transparent -->

<div class="absolute inset-0 bg-gradient-to-r from-emerald-600 to-emerald-300"></div>

<div class="relative z-10 text-white h-full flex flex-col justify-center">
  <p class="text-em-3xl font-semibold">なぜメールはなりすませるのか</p>
  <p class="text-em-xl mt-4 opacity-90">SPF / DKIM / DMARC 入門</p>
  <p class="text-em-base mt-4 opacity-70">2026-07-23</p>
  <p class="absolute bottom-4 right-4 text-em-lg font-semibold">taiga.ishihara</p>
</div>

---

<!-- 2. フック — 用語の壁 -->

<div class="text-em-2xl font-bold text-emerald-700">きっかけ</div>

<div class="text-gray-600 text-em-base mt-2">Zendesk の送信ドメイン設定を触っていた</div>

<div class="mt-6 flex flex-wrap gap-2 justify-center max-w-3xl mx-auto">
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">SPF</span>
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">DKIM</span>
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">DMARC</span>
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">MX record</span>
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">TXT record</span>
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">CNAME</span>
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">Envelope From</span>
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">Return-Path</span>
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">MTA</span>
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">SMTP AUTH</span>
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">a=rsa-sha256</span>
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">s=selector1</span>
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">d=example.com</span>
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">p=reject</span>
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">rua=</span>
  <span class="bg-gray-100 text-gray-700 rounded-full px-3 py-1 text-em-sm">alignment</span>
</div>

<div class="mt-8 bg-emerald-50 rounded-lg p-5 border-l-4 border-emerald-500 text-em-lg">
  <p>ドキュメント通りに追加した。動いた。</p>
  <p class="mt-2 font-semibold text-emerald-700">…でも、これが何を守っているのか、全然わからなかった。</p>
</div>

---

<!-- 3. メール配送の流れ -->

<div class="text-em-2xl font-bold text-emerald-700">そもそもメールはどう届く？</div>

<div class="mt-8 grid grid-cols-9 gap-2 items-center text-em-sm text-center">
  <div class="col-span-2 bg-gray-50 rounded-lg p-3 shadow">
    <div class="text-em-lg">📧</div>
    <div class="font-semibold mt-1">送信者</div>
    <div class="text-gray-500 text-xs mt-1">Gmail など</div>
  </div>
  <div class="col-span-1 text-emerald-500 font-bold">→</div>
  <div class="col-span-3 bg-emerald-50 rounded-lg p-3 shadow border-2 border-emerald-300">
    <div class="text-em-lg">🖥️ → 🖥️</div>
    <div class="font-semibold mt-1">送信サーバー → 受信サーバー</div>
    <div class="text-gray-500 text-xs mt-1">SMTP で配送</div>
  </div>
  <div class="col-span-1 text-emerald-500 font-bold">→</div>
  <div class="col-span-2 bg-gray-50 rounded-lg p-3 shadow">
    <div class="text-em-lg">📬</div>
    <div class="font-semibold mt-1">受信者</div>
    <div class="text-gray-500 text-xs mt-1">Outlook など</div>
  </div>
</div>

<div class="mt-6 bg-emerald-50 rounded-lg p-5 border-l-4 border-emerald-500 text-em-base">
  <div class="font-semibold text-emerald-700 mb-2">🔍 「宛先の受信サーバー」はどう見つける？</div>
  <div>送信サーバーが <strong>DNS</strong> に問い合わせる：</div>
  <div class="mt-2 bg-gray-900 text-emerald-300 rounded p-2 font-mono text-em-sm">
    Q: example.com のメール受信サーバーは？<br>
    A: mail.example.com （← <strong>MX レコード</strong>で公開）
  </div>
</div>

<div class="mt-4 text-em-sm text-gray-500 text-center">
  ここで <strong>DNS</strong> が絡む。SPF / DKIM / DMARC も全部 DNS を使う
</div>

---

<!-- 4. 脱線① SMTPってなんだ？ -->

<div class="text-em-2xl font-bold text-emerald-700">…あれ、そもそも SMTP って？</div>

<div class="mt-4 grid grid-cols-5 gap-4">
  <div class="col-span-2 space-y-2">
    <div class="bg-gray-50 rounded-lg p-3">
      <div class="font-semibold text-emerald-700 text-em-base">Simple Mail Transfer Protocol</div>
      <div class="text-em-sm mt-1 text-gray-600">サーバー間でメールを運ぶ<br>テキストベースのプロトコル</div>
    </div>
    <div class="bg-gray-50 rounded-lg p-3 text-em-sm">
      <div class="font-semibold text-emerald-700 text-em-base">ポート</div>
      <div class="mt-1 text-gray-600 leading-snug">
        <strong>25</strong> サーバー間<br>
        <strong>587</strong> 認証あり送信<br>
        <strong>465</strong> TLS 版
      </div>
    </div>
    <div class="bg-red-50 rounded-lg p-3 border-l-4 border-red-400 text-em-sm leading-snug">
      仕様は驚くほど単純。<br>
      <strong>そして誰も認証していない</strong>
    </div>
  </div>

  <div class="col-span-3">
    <div class="bg-gray-900 text-emerald-300 rounded-lg p-3 font-mono leading-snug" style="font-size: 0.75em;">
<span class="text-gray-500">&gt; MAIL FROM:&lt;alice@example.com&gt;</span> <span class="text-yellow-300">← Envelope From</span><br>
<span class="text-gray-500">&gt; RCPT TO:&lt;bob@example.org&gt;</span><br>
<span class="text-gray-500">&gt; DATA</span><br>
<span class="text-gray-500">&gt; From: alice@example.com</span> <span class="text-yellow-300">← Header From</span><br>
<span class="text-gray-500">&gt; Subject: Hi</span><br>
<span class="text-gray-500">&gt;</span><br>
<span class="text-gray-500">&gt; Hello Bob</span><br>
<span class="text-gray-500">&gt; .</span><br>
&lt; 250 Accepted
    </div>
    <div class="mt-2 text-em-sm text-gray-600 leading-snug">
      ↑ どっちの From も、送信側が勝手に書いてるだけ
    </div>
  </div>
</div>

---

<!-- 5. 脱線② SES/Zendeskはどう違う？ -->

<div class="text-em-2xl font-bold text-emerald-700">じゃあ SES や Zendesk は？</div>

<div class="mt-3 bg-gray-50 rounded-lg p-3 text-em-sm">
  <span class="font-semibold text-emerald-700">MTA</span>（Mail Transfer Agent）= メールを配送するサーバーソフトウェア（Postfix, Sendmail など）。
  <strong>SES / Zendesk / SendGrid はどれも「MTA をホストして貸してくれるサービス」</strong>
</div>

<div class="mt-4 grid grid-cols-4 gap-3 text-center text-em-sm">
  <div class="bg-gray-50 rounded-xl p-4 border-2 border-gray-300">
    <div class="text-em-2xl">🏗️</div>
    <div class="font-bold mt-2">自前 MTA</div>
    <div class="text-gray-500 mt-1">Postfix / Sendmail<br>自社のサーバー</div>
  </div>
  <div class="bg-emerald-50 rounded-xl p-4 border-2 border-emerald-300">
    <div class="text-em-2xl">☁️</div>
    <div class="font-bold mt-2">AWS SES</div>
    <div class="text-gray-500 mt-1">AWS 管理のIP</div>
  </div>
  <div class="bg-emerald-50 rounded-xl p-4 border-2 border-emerald-300">
    <div class="text-em-2xl">🎧</div>
    <div class="font-bold mt-2">Zendesk</div>
    <div class="text-gray-500 mt-1">Zendesk 管理のIP</div>
  </div>
  <div class="bg-emerald-50 rounded-xl p-4 border-2 border-emerald-300">
    <div class="text-em-2xl">📮</div>
    <div class="font-bold mt-2">SendGrid<br>Mailgun</div>
    <div class="text-gray-500 mt-1">各社管理のIP</div>
  </div>
</div>

<div class="mt-4 bg-emerald-50 rounded-lg p-4 border-l-4 border-emerald-500 text-em-base text-center">
  <strong>共通点:</strong>「他人の MTA」を借りて「自分のドメイン名」で送る
</div>

---

<!-- 6. なぜ他人MTAだと信頼問題？ -->

<div class="flex justify-between items-center">
  <div class="text-em-2xl font-bold text-emerald-700">…でも、それって危なくない？</div>
  <div class="bg-emerald-100 text-emerald-800 rounded-full px-3 py-1 text-em-sm font-semibold">
    🔍 判定者: 受信MTA
  </div>
</div>

<div class="text-em-sm text-gray-600 mt-1">受信MTA（Gmail / M365 など）から見た、2つのケース：</div>

<div class="mt-4 grid grid-cols-2 gap-4">
  <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-emerald-500">
    <div class="font-bold text-emerald-700 mb-2">✅ 正当な委託</div>
    <div class="text-em-sm space-y-1 text-gray-700">
      <div>差出人: <code>support@yourco.com</code></div>
      <div>送信IP: Zendesk のIP</div>
      <div class="mt-2 text-emerald-700 text-em-sm">yourco.com が Zendesk に頼んで送信</div>
    </div>
  </div>
  <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-red-400">
    <div class="font-bold text-red-600 mb-2">❌ 悪意のなりすまし</div>
    <div class="text-em-sm space-y-1 text-gray-700">
      <div>差出人: <code>support@yourco.com</code></div>
      <div>送信IP: 攻撃者のサーバー</div>
      <div class="mt-2 text-red-600 text-em-sm">誰かが yourco.com のふりして送信</div>
    </div>
  </div>
</div>

<div class="mt-4 bg-red-50 rounded-lg p-3 border-l-4 border-red-400 text-em-base text-center">
  受信側から見ると <strong>見分けがつかない</strong>（どちらも yourco.com じゃないIPから yourco.com として来る）
</div>

<div class="mt-3 bg-emerald-50 rounded-lg p-3 border-l-4 border-emerald-500 text-em-base">
  <strong>解決策:</strong> yourco.com 側が「私はこの MTA を認めている」と <strong>公に宣言</strong>する
  <div class="text-em-sm mt-1 text-gray-600">→ その宣言の仕組みが <strong>SPF / DKIM</strong></div>
</div>

---

<!-- 7. 2つの From を分けて考える -->

<div class="text-em-2xl font-bold text-emerald-700">2つの「From」を分けて考える</div>

<div class="text-em-sm text-gray-600 mt-1">SMTP には実は2種類の「差出人」がある — この区別が認証の話の土台</div>

<div class="mt-5 grid grid-cols-2 gap-5 text-em-base">
  <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-emerald-500 shadow">
    <div class="font-bold text-emerald-700 text-em-lg">Envelope From</div>
    <div class="text-em-sm text-gray-600">= 配送用の差出人（封筒の宛名）</div>
    <div class="mt-2 bg-gray-900 text-emerald-300 rounded p-2 font-mono text-em-sm">
      MAIL FROM:&lt;alice@example.com&gt;
    </div>
    <ul class="mt-2 text-em-sm space-y-1 list-disc list-inside">
      <li>SMTP コマンドで指定</li>
      <li>配送・返送処理に使う</li>
      <li>受信者には普通<strong>見えない</strong></li>
    </ul>
  </div>
  <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-emerald-500 shadow">
    <div class="font-bold text-emerald-700 text-em-lg">Header From</div>
    <div class="text-em-sm text-gray-600">= 見た目の差出人（受信者が見るもの）</div>
    <div class="mt-2 bg-gray-900 text-emerald-300 rounded p-2 font-mono text-em-sm">
      From: alice@example.com
    </div>
    <ul class="mt-2 text-em-sm space-y-1 list-disc list-inside">
      <li>メールヘッダに書く</li>
      <li>Gmail / Outlook で表示される</li>
      <li>ユーザーが<strong>実際に見る</strong>のはこっち</li>
    </ul>
  </div>
</div>

<div class="mt-4 bg-emerald-50 rounded-lg p-3 border-l-4 border-emerald-500 text-em-base">
  <strong>この2つは別々に自由に書ける</strong> → だから <strong>「どっちを守るか」で技術が分かれる</strong>
</div>

---

<!-- 5. セクション区切り — 認証の三兄弟 -->
<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _backgroundColor: transparent -->

<div class="absolute inset-0 bg-gradient-to-r from-emerald-600 to-emerald-300"></div>

<div class="relative z-10 text-white h-full flex flex-col justify-center">
  <p class="text-em-3xl font-semibold">認証の三兄弟</p>
  <p class="text-em-base mt-4 opacity-80">SPF / DKIM / DMARC が守るもの</p>
</div>

---

<!-- 9. SPF -->

<div class="flex justify-between items-center">
  <div class="text-em-2xl font-bold text-emerald-700">SPF — 経路の正当性</div>
  <div class="bg-emerald-100 text-emerald-800 rounded-full px-3 py-1 text-em-sm font-semibold">🔍 検証者: 受信MTA</div>
</div>

<div class="text-em-sm text-gray-600 mt-1">「このIPから送っていい」を DNS で公開 → 受信側が接続元 IP と照合</div>

<div class="mt-3 bg-gray-900 text-emerald-300 rounded-lg p-2 font-mono text-em-sm">
  example.com. IN TXT "v=spf1 include:mail.zendesk.com ~all"
</div>

<div class="mt-3 grid grid-cols-2 gap-4 text-em-sm">
  <div>
    <div class="font-semibold text-emerald-700 mb-2">検証の流れ</div>
    <div class="bg-gray-50 rounded-lg p-3 space-y-1.5 leading-snug">
      <div class="flex items-start gap-2">
        <div class="bg-emerald-500 text-white rounded-full w-5 h-5 flex items-center justify-center font-bold text-xs shrink-0">1</div>
        <div>送信 MTA が接続 → 送信元 IP 判明</div>
      </div>
      <div class="flex items-start gap-2">
        <div class="bg-emerald-500 text-white rounded-full w-5 h-5 flex items-center justify-center font-bold text-xs shrink-0">2</div>
        <div><code>MAIL FROM</code> の Envelope From を取得</div>
      </div>
      <div class="flex items-start gap-2">
        <div class="bg-emerald-500 text-white rounded-full w-5 h-5 flex items-center justify-center font-bold text-xs shrink-0">3</div>
        <div>そのドメインの SPF を DNS で引く</div>
      </div>
      <div class="flex items-start gap-2">
        <div class="bg-emerald-500 text-white rounded-full w-5 h-5 flex items-center justify-center font-bold text-xs shrink-0">4</div>
        <div>送信元 IP が含まれるか照合</div>
      </div>
    </div>
  </div>

  <div>
    <div class="font-semibold text-emerald-700 mb-2">記号の意味</div>
    <div class="bg-gray-50 rounded-lg p-3 space-y-1.5 leading-snug">
      <div><code>v=spf1</code> — バージョン</div>
      <div><code>include:</code> — 他ドメインの SPF を取り込む（例: Zendesk）</div>
      <div><code>~all</code> — <strong>softfail</strong>（該当外は「怪しい」扱い、届く）</div>
      <div><code>-all</code> — <strong>hardfail</strong>（該当外は拒否）</div>
    </div>
  </div>
</div>

<div class="mt-3 bg-emerald-50 rounded-lg p-2 border-l-4 border-emerald-500 text-em-sm">
  運用初期は <code>~all</code> で監視、慣れたら <code>-all</code> に締めるのが定石
</div>

---

<!-- 9b. SPFの考えどころ -->

<div class="flex justify-between items-center">
  <div class="text-em-2xl font-bold text-emerald-700">SPF の考えどころ</div>
  <div class="bg-emerald-100 text-emerald-800 rounded-full px-3 py-1 text-em-sm font-semibold">🔍 検証者: 受信MTA</div>
</div>

<div class="mt-5 grid grid-cols-2 gap-5">
  <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-emerald-500">
    <div class="font-bold text-emerald-700 mb-2">なぜ Envelope From を検証？</div>
    <div class="text-em-sm space-y-2 text-gray-700">
      <p>Header From はメール本文中の <strong>ただの文字列</strong>。SMTP 接続段階では読まれない</p>
      <p>Envelope From は <code>MAIL FROM</code> コマンドで <strong>明示的にやり取り</strong>される</p>
      <p class="text-emerald-700 font-semibold">→ 接続時点で判るドメインを素直に検証</p>
    </div>
  </div>
  <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-red-400">
    <div class="font-bold text-red-600 mb-2">SPF の限界</div>
    <div class="text-em-sm space-y-2 text-gray-700">
      <p><strong>① 見た目の From は守れない</strong>（検証してるのは Envelope From だけ）</p>
      <p><strong>② 転送で壊れる</strong> — Alice → ML → Bob の場合、Bob から見た送信元 IP は ML のもの。Alice の SPF に ML は無い → fail</p>
    </div>
  </div>
</div>

<div class="mt-4 bg-emerald-50 rounded-lg p-4 border-l-4 border-emerald-500 text-em-base">
  <strong>結論:</strong> SPF は「経路の一部」しか守れない → だから <strong>DKIM と DMARC</strong> で補う
</div>

---

<!-- 10. DKIM とは -->

<div class="flex justify-between items-center">
  <div class="text-em-2xl font-bold text-emerald-700">DKIM — 中身の完全性</div>
  <div class="bg-emerald-100 text-emerald-800 rounded-full px-3 py-1 text-em-sm font-semibold">🔍 検証者: 受信MTA</div>
</div>

<div class="text-em-sm text-gray-600 mt-1">送信サーバーがメールに<strong>電子署名</strong>を付ける → 受信側が検証する</div>

<div class="mt-4 grid grid-cols-2 gap-4">
  <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-emerald-500">
    <div class="font-bold text-emerald-700 mb-2">DKIM が守るもの</div>
    <ul class="text-em-sm space-y-1.5 list-disc list-inside text-gray-700">
      <li><strong>改ざん検知</strong> — メール本文/ヘッダが途中で書き換えられていないか</li>
      <li><strong>署名ドメインの正当性</strong> — このメールは <code>d=</code> の持ち主が本当に署名したか</li>
    </ul>
  </div>
  <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-emerald-500">
    <div class="font-bold text-emerald-700 mb-2">SPF との違い</div>
    <div class="text-em-sm space-y-1.5 text-gray-700">
      <div>SPF: <strong>経路</strong>（送信元 IP）を検証</div>
      <div>DKIM: <strong>中身</strong>と<strong>署名ドメイン</strong>を検証</div>
      <div class="mt-2 text-emerald-700">→ 転送に強い（本文が壊れなければ署名は生きる）</div>
    </div>
  </div>
</div>

<div class="mt-3 bg-gray-900 text-emerald-300 rounded-lg p-2 font-mono text-em-sm">
  DKIM-Signature: v=1; a=rsa-sha256; d=example.com; s=zendesk1; bh=...; b=...
</div>

---

<!-- 10b. 公開鍵暗号のミニ解説 -->

<div class="text-em-2xl font-bold text-emerald-700">…そもそも「電子署名」って？</div>

<div class="text-em-sm text-gray-600 mt-1">公開鍵暗号を使うと、ドメインの持ち主だけが作れる「印」を付けられる</div>

<div class="mt-4 grid grid-cols-2 gap-4">
  <div class="bg-gray-50 rounded-xl p-4">
    <div class="font-bold text-emerald-700 mb-2">アナロジー: 実印と印鑑証明</div>
    <div class="text-em-sm space-y-2 text-gray-700">
      <p><strong>秘密鍵</strong> = 実印（自分だけが持っている）</p>
      <p><strong>公開鍵</strong> = 印鑑証明（役所に登録、誰でも見られる）</p>
      <p>実印で押した印を、印鑑証明と照合 → <strong>本人が押した</strong>と確認できる</p>
    </div>
  </div>
  <div class="bg-gray-50 rounded-xl p-4">
    <div class="font-bold text-emerald-700 mb-2">DKIM に当てはめると</div>
    <div class="text-em-sm space-y-2 text-gray-700">
      <p><strong>秘密鍵</strong> = 送信サーバー（Zendesk）だけが持つ</p>
      <p><strong>公開鍵</strong> = DNS に公開（誰でも取得可能）</p>
      <p>秘密鍵で作った署名は、公開鍵でしか検証できない → 偽造不可能</p>
    </div>
  </div>
</div>

<div class="mt-3 bg-emerald-50 rounded-lg p-3 border-l-4 border-emerald-500 text-em-sm">
  <strong>署名の中身:</strong> メール本文とヘッダの「ハッシュ（要約値）」を秘密鍵で暗号化したもの。
  1文字でも改ざんされるとハッシュが変わり、検証が失敗する
</div>

---

<!-- 10c. DKIM 検証フロー -->

<div class="flex justify-between items-center">
  <div class="text-em-2xl font-bold text-emerald-700">DKIM 検証の流れ</div>
  <div class="bg-emerald-100 text-emerald-800 rounded-full px-3 py-1 text-em-sm font-semibold">🔍 検証者: 受信MTA</div>
</div>

<div class="mt-4 grid grid-cols-2 gap-4">
  <div>
    <div class="font-semibold text-emerald-700 mb-2 text-em-sm">送信側（Zendesk）</div>
    <div class="bg-gray-50 rounded-lg p-3 space-y-1.5 text-em-sm leading-snug">
      <div class="flex items-start gap-2">
        <div class="bg-emerald-500 text-white rounded-full w-5 h-5 flex items-center justify-center font-bold text-xs shrink-0">1</div>
        <div>メール本文と主要ヘッダの<strong>ハッシュ</strong>を作る</div>
      </div>
      <div class="flex items-start gap-2">
        <div class="bg-emerald-500 text-white rounded-full w-5 h-5 flex items-center justify-center font-bold text-xs shrink-0">2</div>
        <div>ハッシュを<strong>秘密鍵で暗号化</strong> → 電子署名の出来上がり</div>
      </div>
      <div class="flex items-start gap-2">
        <div class="bg-emerald-500 text-white rounded-full w-5 h-5 flex items-center justify-center font-bold text-xs shrink-0">3</div>
        <div><code>DKIM-Signature</code> ヘッダとして添付して送信</div>
      </div>
    </div>
  </div>
  <div>
    <div class="font-semibold text-emerald-700 mb-2 text-em-sm">受信側（Gmail など）</div>
    <div class="bg-gray-50 rounded-lg p-3 space-y-1.5 text-em-sm leading-snug">
      <div class="flex items-start gap-2">
        <div class="bg-emerald-500 text-white rounded-full w-5 h-5 flex items-center justify-center font-bold text-xs shrink-0">1</div>
        <div><code>DKIM-Signature</code> の <code>d=</code> と <code>s=</code> を読む</div>
      </div>
      <div class="flex items-start gap-2">
        <div class="bg-emerald-500 text-white rounded-full w-5 h-5 flex items-center justify-center font-bold text-xs shrink-0">2</div>
        <div><code>s._domainkey.d</code> の DNS TXT を引いて<strong>公開鍵</strong>を取得</div>
      </div>
      <div class="flex items-start gap-2">
        <div class="bg-emerald-500 text-white rounded-full w-5 h-5 flex items-center justify-center font-bold text-xs shrink-0">3</div>
        <div>公開鍵で署名を復号 → ハッシュを取り出す</div>
      </div>
      <div class="flex items-start gap-2">
        <div class="bg-emerald-500 text-white rounded-full w-5 h-5 flex items-center justify-center font-bold text-xs shrink-0">4</div>
        <div>メール本文/ヘッダのハッシュと<strong>照合</strong></div>
      </div>
    </div>
  </div>
</div>

<div class="mt-3 bg-emerald-50 rounded-lg p-3 border-l-4 border-emerald-500 text-em-sm">
  ハッシュが一致 → <strong>「d= ドメインが確かに署名した」＋「改ざんされていない」</strong> が同時に証明される
</div>

---

<!-- 10d. パラメータと CNAME -->

<div class="text-em-2xl font-bold text-emerald-700">レコードの中身 & Zendesk の CNAME 3本</div>

<div class="mt-3 bg-gray-900 text-emerald-300 rounded-lg p-2 font-mono text-em-sm">
  DKIM-Signature: v=1; a=rsa-sha256; d=example.com; s=zendesk1; h=From:To:Subject; bh=...; b=...
</div>

<div class="mt-3 grid grid-cols-2 gap-4 text-em-sm">
  <div>
    <div class="font-semibold text-emerald-700 mb-2">主要パラメータ</div>
    <div class="bg-gray-50 rounded-lg p-3 space-y-1 leading-snug">
      <div><code>v=</code> — バージョン</div>
      <div><code>a=</code> — 署名アルゴリズム（RSA + SHA256）</div>
      <div><code>d=</code> — 署名ドメイン（検証対象）</div>
      <div><code>s=</code> — <strong>セレクタ</strong>（同ドメイン内で複数鍵を使い分ける識別子）</div>
      <div><code>h=</code> — 署名対象のヘッダ一覧</div>
      <div><code>bh=</code> — 本文のハッシュ</div>
      <div><code>b=</code> — 署名本体</div>
    </div>
  </div>
  <div>
    <div class="font-semibold text-emerald-700 mb-2">Zendesk の CNAME（現行は 2本）</div>
    <div class="bg-gray-50 rounded-lg p-3 leading-snug">
      <div class="font-mono text-xs text-gray-700 space-y-1">
        <div>zendesk1._domainkey<br>→ zendesk1._domainkey.zendesk.com</div>
        <div>zendesk2._domainkey<br>→ zendesk2._domainkey.zendesk.com</div>
      </div>
      <div class="mt-2 text-gray-700">
        <strong>複数本ある理由:</strong> 鍵の<strong>ローテーション</strong>（1つずつ差し替え可）+ 運用の柔軟性
      </div>
      <div class="mt-2 text-emerald-700">
        受信MTA は <code>s=zendesk1</code> を見て、対応する CNAME 経由で Zendesk の公開鍵を引く
      </div>
    </div>
  </div>
</div>

---

<!-- 10e. DKIM の考えどころ -->

<div class="text-em-2xl font-bold text-emerald-700">DKIM の考えどころ</div>

<div class="mt-4 grid grid-cols-2 gap-4">
  <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-red-400">
    <div class="font-bold text-red-600 mb-2">Header From を直接守らない</div>
    <div class="text-em-sm space-y-2 text-gray-700">
      <p>DKIM が保証するのは <code>d=</code> の署名ドメイン</p>
      <p><code>d=amazonses.com</code> で署名しつつ<br><code>From: alice@example.com</code> で送っても DKIM は通る</p>
      <p class="text-red-600 font-semibold">→ なりすまし対策としては不十分</p>
    </div>
  </div>
  <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-red-400">
    <div class="font-bold text-red-600 mb-2">リプレイ攻撃</div>
    <div class="text-em-sm space-y-2 text-gray-700">
      <p>一度署名されたメールはそのまま何度でも再送できる（署名は変わらない）</p>
      <p>攻撃者が正規メールをキャプチャして大量再送 → ドメインの評判低下</p>
    </div>
  </div>
</div>

<div class="mt-3 bg-emerald-50 rounded-lg p-3 border-l-4 border-emerald-500 text-em-base">
  <strong>結論:</strong> DKIM は「本物性の証明」は強いが、<strong>Header From との一致</strong>は担保しない → そこを補うのが <strong>DMARC</strong>
</div>

---

<!-- 11. DMARC とは -->

<div class="flex justify-between items-center">
  <div class="text-em-2xl font-bold text-emerald-700">DMARC — ポリシーで束ねる</div>
  <div class="bg-emerald-100 text-emerald-800 rounded-full px-3 py-1 text-em-sm font-semibold">🔍 検証者: 受信MTA</div>
</div>

<div class="text-em-sm text-gray-600 mt-1">SPF/DKIM の穴を「見た目の From との一致」で塞ぎ、失敗時の扱いを送信側が指定できる</div>

<div class="mt-4 grid grid-cols-2 gap-4">
  <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-emerald-500">
    <div class="font-bold text-emerald-700 mb-2">DMARC の 2 つの役目</div>
    <ul class="text-em-sm space-y-1.5 list-disc list-inside text-gray-700">
      <li><strong>alignment 検証</strong> — SPF/DKIM で認証されたドメインと Header From のドメインが一致するか</li>
      <li><strong>ポリシー適用</strong> — 失敗時の扱いを送信側が宣言</li>
    </ul>
  </div>
  <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-red-400">
    <div class="font-bold text-red-600 mb-2">なぜ必要？（SPF/DKIM の穴）</div>
    <div class="text-em-sm space-y-1 text-gray-700">
      <p>SPF が見るのは <strong>Envelope From</strong></p>
      <p>DKIM が見るのは <strong><code>d=</code> ドメイン</strong></p>
      <p>どちらも <strong>Header From とは別</strong> → 見た目の From を偽られても検知不能</p>
    </div>
  </div>
</div>

<div class="mt-3 bg-gray-900 text-emerald-300 rounded-lg p-2 font-mono text-em-sm">
  _dmarc.example.com. IN TXT "v=DMARC1; p=none; rua=mailto:reports@example.com"
</div>

---

<!-- 11b. Alignment -->

<div class="text-em-2xl font-bold text-emerald-700">Alignment — 「一致」って何を見てる？</div>

<div class="text-em-sm text-gray-600 mt-1">SPF/DKIM が認証したドメインと、Header From のドメインが揃っているかチェック</div>

<div class="mt-3 bg-gray-50 rounded-lg p-3 text-em-sm font-mono leading-snug">
  Header From: alice@<strong class="text-emerald-700">example.com</strong><br>
  SPF: Envelope From = <strong class="text-emerald-700">example.com</strong> → ✓<br>
  DKIM: d=<strong class="text-emerald-700">example.com</strong> → ✓
</div>

<div class="mt-3 grid grid-cols-2 gap-4 text-em-sm">
  <div class="bg-gray-50 rounded-xl p-3 border-l-4 border-emerald-500">
    <div class="font-bold text-emerald-700 mb-1">Relaxed（緩・デフォルト / <code>adkim=r</code>, <code>aspf=r</code>）</div>
    <div class="text-gray-700 leading-snug">
      組織ドメインが同じなら OK<br>
      <span class="font-mono">mail.example.com と example.com → ✓</span>
    </div>
  </div>
  <div class="bg-gray-50 rounded-xl p-3 border-l-4 border-emerald-500">
    <div class="font-bold text-emerald-700 mb-1">Strict（厳・<code>adkim=s</code>, <code>aspf=s</code>）</div>
    <div class="text-gray-700 leading-snug">
      完全一致が必要<br>
      <span class="font-mono">mail.example.com と example.com → ✗</span>
    </div>
  </div>
</div>

---

<!-- 11c. ポリシーと段階運用 -->

<div class="text-em-2xl font-bold text-emerald-700">ポリシー — 失敗時にどう扱う？</div>

<div class="text-em-sm text-gray-600 mt-1">送信側が「認証失敗メールをどう扱ってほしいか」を宣言</div>

<div class="mt-4 grid grid-cols-3 gap-3 text-center">
  <div class="bg-emerald-50 rounded-xl p-3 border-2 border-emerald-300">
    <div class="text-em-lg font-bold text-emerald-700">p=none</div>
    <div class="text-em-sm mt-1 text-gray-700">通す（監視のみ）</div>
  </div>
  <div class="bg-emerald-100 rounded-xl p-3 border-2 border-emerald-400">
    <div class="text-em-lg font-bold text-emerald-700">p=quarantine</div>
    <div class="text-em-sm mt-1 text-gray-700">迷惑メールフォルダ</div>
  </div>
  <div class="bg-emerald-200 rounded-xl p-3 border-2 border-emerald-500">
    <div class="text-em-lg font-bold text-emerald-700">p=reject</div>
    <div class="text-em-sm mt-1 text-gray-700">受信拒否</div>
  </div>
</div>

<div class="mt-4 bg-gray-50 rounded-lg p-3">
  <div class="font-semibold text-emerald-700 mb-2 text-em-sm">段階的な運用（<code>pct=</code>で適用率を段階的に上げる）</div>
  <div class="text-em-sm text-gray-700 space-y-1 leading-snug">
    <p>① <code>p=none</code> で開始 → レポートで正当な送信元を洗い出し</p>
    <p>② <code>p=quarantine</code> + <code>pct=10</code> で 10% だけ隔離 → 徐々に 100% へ</p>
    <p>③ <code>p=reject</code> で完全遮断</p>
  </div>
</div>

---

<!-- 11d. レポート & 全パラメータ -->

<div class="text-em-2xl font-bold text-emerald-700">レポート機能 & 全パラメータ</div>

<div class="mt-3 bg-gray-900 text-emerald-300 rounded-lg p-2 font-mono text-em-sm">
  v=DMARC1; p=quarantine; sp=reject; adkim=r; aspf=r; pct=10; rua=mailto:agg@example.com; ruf=mailto:fail@example.com
</div>

<div class="mt-3 grid grid-cols-2 gap-4 text-em-sm">
  <div>
    <div class="font-semibold text-emerald-700 mb-2">パラメータ一覧</div>
    <div class="bg-gray-50 rounded-lg p-3 space-y-1 leading-snug">
      <div><code>v=</code> — バージョン (DMARC1)</div>
      <div><code>p=</code> — 主ドメインのポリシー</div>
      <div><code>sp=</code> — サブドメインのポリシー</div>
      <div><code>adkim=</code> — DKIM の alignment (r/s)</div>
      <div><code>aspf=</code> — SPF の alignment (r/s)</div>
      <div><code>pct=</code> — 適用率 (0-100)</div>
      <div><code>rua=</code> — <strong>集計レポート</strong>の宛先</div>
      <div><code>ruf=</code> — <strong>失敗詳細レポート</strong>の宛先</div>
    </div>
  </div>
  <div>
    <div class="font-semibold text-emerald-700 mb-2">rua / ruf の何が嬉しい？</div>
    <div class="bg-gray-50 rounded-lg p-3 text-gray-700 leading-snug space-y-2">
      <p><strong>rua（集計）:</strong> 日次でXMLレポートが届く。認証成功/失敗の統計、送信元IP、なりすまし試行が見える</p>
      <p><strong>ruf（失敗詳細）:</strong> 失敗メールの詳細。プライバシー懸念で送らない受信MTAも多い</p>
      <p class="text-emerald-700"><strong>典型運用:</strong> <code>p=none</code> + <code>rua=</code> で数週間監視 → 送信元把握 → ポリシー締める</p>
    </div>
  </div>
</div>

---

<!-- 20. Zendesk 実体験 -->

<div class="text-em-2xl font-bold text-emerald-700">Zendesk 設定でやったこと</div>

<div class="text-em-sm text-gray-600 mt-1"><code>es.bizreach.jp</code> を Zendesk 送信用に構成した記録</div>

<div class="mt-2 grid grid-cols-2 gap-3">
  <div class="bg-gray-50 rounded-xl p-3 border-l-4 border-emerald-500">
    <div class="font-bold text-emerald-700 mb-1">追加した DNS レコード</div>
    <div class="text-em-sm space-y-1.5 leading-snug">
      <div>
        <div class="text-emerald-700 font-semibold">SPF (TXT)</div>
        <div class="font-mono text-xs">v=spf1 include:mail.zendesk.com <strong>-all</strong></div>
        <div class="text-gray-500 text-xs">Zendesk 推奨に従い <code>-all</code></div>
      </div>
      <div>
        <div class="text-emerald-700 font-semibold">DKIM (CNAME × 2)</div>
        <div class="font-mono text-xs">zendesk1._domainkey / zendesk2._domainkey</div>
      </div>
      <div class="text-gray-500 text-xs">DMARC は未設定（後述）</div>
    </div>
  </div>
  <div class="bg-gray-50 rounded-xl p-3 border-l-4 border-red-400">
    <div class="font-bold text-red-600 mb-1">ハマりポイント</div>
    <div class="text-em-sm space-y-1.5 text-gray-700 leading-snug">
      <div>
        <div class="font-semibold text-red-600">① 受信基盤が先に必要</div>
        <p>Zendesk 側の<strong>転送認証</strong>には<strong>新アドレスのメールボックス</strong>が先に必要だった</p>
      </div>
      <div>
        <div class="font-semibold text-red-600">② 多段転送で SPF 破綻</div>
        <p>AI に組ませた転送が<strong>多段</strong>になり、SPF が壊れて届かず</p>
      </div>
    </div>
  </div>
</div>

<div class="mt-2 bg-emerald-50 rounded-lg p-2 border-l-4 border-emerald-500 text-em-sm">
  <strong>教訓:</strong> SPF/DKIM だけで完結しない。<strong>受信基盤 + 転送経路</strong>を含めた全体像で設計する
</div>

---

<!-- 20b. このスライドを作ってて気づいた -->

<div class="text-em-2xl font-bold text-emerald-700">…このスライドを作ってて気づいた</div>

<div class="mt-3 bg-yellow-50 rounded-lg p-3 border-l-4 border-yellow-400 text-em-lg">
  🤔 <strong>あれ、DMARC 入れなくていいの？</strong>
</div>

<div class="mt-3 grid grid-cols-2 gap-4">
  <div class="bg-gray-50 rounded-xl p-3 border-l-4 border-emerald-500">
    <div class="font-bold text-emerald-700 mb-1">動く理由（今の状態）</div>
    <div class="text-em-sm space-y-1 text-gray-700 leading-snug">
      <p>SPF/DKIM は受信MTA が独立に検証してくれる</p>
      <p>SPF <code>-all</code> なので Zendesk 以外のIPは SPF fail で弾かれる</p>
    </div>
  </div>
  <div class="bg-gray-50 rounded-xl p-3 border-l-4 border-red-400">
    <div class="font-bold text-red-600 mb-1">でも足りない</div>
    <div class="text-em-sm space-y-1 text-gray-700 leading-snug">
      <p>① <strong>alignment 未検証</strong> — Header From の詐称は検知不能</p>
      <p>② <strong>レポートなし</strong> — なりすまし試行や設定漏れが見えない</p>
      <p>③ <strong>Gmail/Yahoo 要件</strong>（2024〜）— 大量送信は実質必須</p>
    </div>
  </div>
</div>

---

<!-- 10. まとめ -->

<div class="text-em-2xl font-bold text-emerald-700">まとめ</div>

<div class="mt-6 space-y-4">
  <div class="bg-gray-50 rounded-lg p-5 border-l-4 border-emerald-700 flex items-start gap-4">
    <div class="text-em-xl font-bold text-emerald-700">01</div>
    <div class="text-em-base"><strong>メールは性善説</strong> — 認証は全部後付け。だから複数の仕組みが積み上がっている</div>
  </div>
  <div class="bg-gray-50 rounded-lg p-5 border-l-4 border-emerald-700 flex items-start gap-4">
    <div class="text-em-xl font-bold text-emerald-700">02</div>
    <div class="text-em-base"><strong>三兄弟の役割分担</strong> — SPF=経路 / DKIM=中身 / DMARC=見た目のFromを守るポリシー</div>
  </div>
  <div class="bg-gray-50 rounded-lg p-5 border-l-4 border-emerald-500 flex items-start gap-4">
    <div class="text-em-xl font-bold text-emerald-500">03</div>
    <div class="text-em-base"><strong>SPF/DKIM だけでは足りない</strong> — DMARC まで揃えて初めて「見た目のなりすまし」が止まる</div>
  </div>
</div>

---

<!-- 11. Thank You -->
<!-- _class: lead -->
<!-- _paginate: false -->

<div class="text-center">
  <div class="text-em-3xl font-bold text-emerald-700 mb-6">Thank You</div>
  <div class="text-gray-500 text-em-lg">質問・ツッコミ歓迎です</div>
</div>
