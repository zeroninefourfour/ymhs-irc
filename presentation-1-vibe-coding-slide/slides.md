---
theme: default
title: 01 CHUNITHM Mate — Vibe Coding 2026
aspectRatio: 16/9
canvasWidth: 980
colorSchema: light
transition: chuni-zoom
mdc: true
layout: chuni-cover
logo: /figma-img/e47f7fee705e.png
credits: 1
sliderPreset: touch
---

<!--
- **動作**：等大家坐好安靜，直接切下一頁。

【保底講法】
好，差不多可以開始了，那我們直接進正題。
-->

---
layout: chuni-modal
title: 02 WELCOME — 軟體準備
brand: CHUNITHM
section: WELCOME
sectionSub: PLS DOWNLOAD THESE
cardTitle: 本次課程會用到以下軟體 (任選一)
variant: magenta
headerSize: sm
width: 550px
height: 364px
bodyPadding: 14px 20px
credits: 1
sliderPreset: touch
---

<div class="ck-stack-center" style="gap:9px;">
  <div class="ck-md is-pink is-underline is-black">免費區</div>
  <img src="/figma-img/6c99eb49a174.png" alt="opencode" style="width:163px; height:29px; object-fit:contain;" />
  <img src="/figma-img/2752a0a5c4b1.png" alt="Google Antigravity" style="width:228px; height:29px; object-fit:contain;" />
  <div class="is-bold is-inter" style="font-size:18.4px; color:#000;">OpenAI Codex (Free)</div>
  <div class="is-bold" style="font-size:18.4px; color:#000;">或是</div>
  <div class="ck-note is-center">
    其他你知道的Agent Coding Harness!<br />
    (aka vibe coding 工具, like claude code)
  </div>
</div>

<!--
- **重點**：報名字、只講上半堂、不用背語法；帶自己筆電的可以先去載，學校電腦不用管。
- **時間**：約 30~40 秒

【保底講法】
哈囉我是 Isaac。今天大概只會講上半堂，後面全部留給你們自己玩。
今天教的是 Vibe Coding，就算你完全沒寫過程式也沒差，不用背語法，只要學會用中文跟 AI 講清楚你要做什麼，還有做壞了怎麼修，今天就能生出一個可以玩的小網頁。
啊如果是用自己筆電的，趁我等一下講前面可以先挑畫面上一個免費工具裝起來，用教室電腦的先不用管。我們先看今天大概會走哪幾步。
-->

---
layout: chuni-tray
title: 03 AGENDA — 議程總覽
brand: CHUNITHM
section: AGENDA
sectionSub: 點擊左側項目或下方〈 左 / 右 〉切換章節簡介
hideDetail: true
categories:
  - INTRO
activeCategory: INTRO
items:
  - label: 什麼是VIBE CODING?
    badge: '01'
    isNew: true
    detailMeta: PART 1 / 4
  - label: 工具使用&安裝
    badge: '02'
    detailMeta: PART 2 / 4
  - label: 核心用法
    badge: '03'
    detailMeta: PART 3 / 4
  - label: 實作
    badge: '04'
    detailMeta: PART 4 / 4
---

<!--
- **重點**：四步快速掃過，不要停太久。
- **時間**：約 15 秒

【保底講法】
今天大概就這四步：先講什麼是 Vibe Coding、再來開工具設定、接著教怎麼問跟怎麼修 bug，最後就是你們自己玩。東西不多，直接看第一個。
-->

---
layout: chuni-modal
title: 04 CHAPTER 1 — 什麼是 VIBE CODING?
brand: CHAPTER 1
section: 什麼是 VIBE CODING?
sectionSub: tf is vibe coding
variant: none
width: 627px
height: 374px
bodyPadding: 0px
---

<div class="ck-split-grid">
  <div class="ck-split-col">
    <div class="chuni-modal-header variant-magenta is-lg is-mono">
      <span>手刻寫法</span>
    </div>
    <div class="ck-split-body" style="justify-content:flex-start; gap:10px; padding:14px 16px 8px;">
      <ul class="ck-list ck-body">
        <li>匠人精神，手刻代碼</li>
        <li>體驗除錯的樂趣</li>
        <li>可能會很有成就感</li>
      </ul>
      <img src="/figma-img/8f487c4c8406.png" alt="手刻寫法迷因" style="width:155px; height:179px; object-fit:contain;" />
    </div>
  </div>
  <div class="ck-split-col">
    <div class="chuni-modal-header variant-gold is-lg">
      <span>Vibe Coding</span>
    </div>
    <div class="ck-split-body" style="justify-content:flex-start; gap:10px; padding:14px 16px 8px;">
      <ul class="ck-list ck-body">
        <li>用文字生成程式</li>
        <li>你是甲方（提需求）</li>
      </ul>
      <img src="/figma-img/0576412dfa5e.png" alt="Vibe Coding 迷因" style="width:226px; height:143px; object-fit:contain;" />
    </div>
  </div>
</div>

<!--
- **重點**：手刻 vs 當甲方提需求（帶到左右迷因圖）。
- **時間**：約 35 秒

【保底講法】
以前寫程式要像左邊這樣一行一行手刻，自己找哪裡少打分號、自己除錯，雖然很有成就感啦，但剛開始門檻真的偏高。Vibe Coding 就是反過來，你當甲方提需求，用中文講你要什麼，讓 AI 幫你生出來。聽起來超爽對吧？但在開寫之前，先講一個很現實的坑。
-->

---
layout: chuni-modal
title: 05 CHAPTER 1.5 — 準備開始？(EGO TRAP)
brand: CHAPTER 1.5
section: 準備開始？
sectionSub: VIBE CODING EGO TRAP
variant: none
width: 627px
height: 374px
bodyPadding: 0px
---

<div class="ck-ego-wrap">
  <div class="ck-ego-top">
    <div class="ck-md is-black">
      開始前，你必須要知道<br />
      VIBE CODING 使人自大，<span class="is-mono is-bold">使人愚昧</span>
    </div>
  </div>
  <div class="ck-split-grid">
    <div class="ck-split-col">
      <div class="chuni-modal-header variant-magenta is-lg is-mono">
        <span>自大症狀</span>
      </div>
      <div class="ck-split-body is-start" style="padding:14px 18px;">
        <ul class="ck-list ck-body" style="display:flex; flex-direction:column; gap:12px;">
          <li>生出畫面，我是大神</li>
          <li>以為自己會寫程式了</li>
          <li>覺得以後根本不用學基礎</li>
        </ul>
      </div>
    </div>
    <div class="ck-split-col">
      <div class="chuni-modal-header variant-gold is-lg">
        <span>認清現實</span>
      </div>
      <div class="ck-split-body is-start" style="padding:14px 18px;">
        <ul class="ck-list ck-body" style="display:flex; flex-direction:column; gap:12px;">
          <li>強的是模型，不是你</li>
          <li>你不理解，不是你的實力</li>
          <li>翻車那天你救不回來</li>
        </ul>
      </div>
    </div>
  </div>
  <div class="ck-ego-bottom">
    <div class="ck-22">「你用的是AI，不是突然變成大神。」</div>
  </div>
</div>

<!--
- **重點**：強的是模型不是你，翻車看不懂會救不回來。
- **時間**：約 40 秒

【保底講法】
AI 現在真的很強，打兩句話就生出一個會動的網頁，超容易讓人覺得「哇靠我變大神了，以後根本不用學寫程式」。

但其實，強的是背後那個模型，不是你突然會寫程式。哪天東西做壞了你又完全看不懂，真的會救不回來。所以心態放平就好——你只是在用 AI，不是突然變大神。好，打完預防針，來看今天用什麼工具。
-->

---
layout: chuni-modal
title: 06 CHAPTER 2 — 設定軟體 (任選一)
brand: CHAPTER 2
section: 設定軟體 (任選一)
sectionSub: i can vibe coding now??!?
variant: none
width: 660px
height: 374px
bodyPadding: 0px
---

<table class="ck-compare-table">
  <thead>
    <tr>
      <th>主力</th>
      <th>備用</th>
      <th>備用 2</th>
    </tr>
  </thead>
  <tbody>
    <tr class="is-icons">
      <td>
        <img src="/figma-img/3ac409a615a3.png" alt="Antigravity" style="width:74px; height:74px;" />
      </td>
      <td>
        <img src="/figma-img/6c99eb49a174.png" alt="opencode" style="width:156px; height:28px;" />
      </td>
      <td>
        <img src="/figma-img/4f08074aa25c.png" alt="Codex" style="width:70px; height:70px;" />
      </td>
    </tr>
    <tr class="is-name">
      <td>Antigravity</td>
      <td>Opencode</td>
      <td>Codex/ChatGPT Desktop</td>
    </tr>
    <tr class="is-status">
      <td>穩定</td>
      <td>免費模型，<br />偶爾會限速</td>
      <td>免費，穩定</td>
    </tr>
    <tr class="is-login">
      <td>
        <div>使用Google登入</div>
        <div class="is-red">學校電腦上有的</div>
      </td>
      <td>
        <div>Google為主，<br />其他也可以</div>
      </td>
      <td>
        <div>使用Google登入</div>
        <div class="is-red">學校電腦上有的</div>
      </td>
    </tr>
  </tbody>
</table>

<!--
- **重點**：推 Antigravity（學校已有）；限速或想換口味再用 Opencode / Codex。
- **時間**：約 35 秒

【保底講法】
今天三個任選一個就好。最推薦先用左邊的 Antigravity，比較穩、用 Google 登就行，而且教室電腦已經裝好了。想換別套或是被限速的話，中間有 Opencode，最右邊 Codex 學校電腦也都有。用自己筆電還沒裝的看下一頁，用學校電腦的直接開就好。
-->

---
layout: chuni-modal
title: 07 CHAPTER 2 — 安裝
brand: CHAPTER 2
section: 安裝
sectionSub: osu!how?
variant: none
width: 937px
height: 374px
bodyPadding: 20px 18px 12px
---

<div class="ck-install-grid" style="align-items:start;">
  <div class="ck-col-card" style="justify-content:flex-start; height:100%; padding-top:34px;">
    <img src="/figma-img/6c99eb49a174.png" alt="opencode" style="width:172px; height:31px; object-fit:contain; margin-bottom:28px;" />
    <div class="ck-shot-wrap" style="width:224px; height:210px;">
      <img src="/figma-img/crop_1_268.png" alt="opencode download" style="width:100%; height:100%; object-fit:contain;" />
      <span class="ck-redact-black" style="left:85.88%; top:89.08%; width:9.57%; height:3.16%;"></span>
    </div>
  </div>
  <div class="ck-col-card" style="justify-content:flex-start; height:100%;">
    <div class="is-bold is-red" style="font-size:18.4px; line-height:1.2; margin-bottom:8px;">(學校電腦上已有）</div>
    <img src="/figma-img/3ac409a615a3.png" alt="Antigravity" style="width:76px; height:76px; object-fit:contain; margin-bottom:2px;" />
    <img src="/figma-img/61f3b02172a6.png" alt="Antigravity download" style="width:323px; height:196px; object-fit:contain;" />
  </div>
  <div class="ck-col-card" style="justify-content:flex-start; height:100%;">
    <div class="is-bold is-red" style="font-size:18.4px; line-height:1.2; margin-bottom:8px;">(學校電腦上已有）</div>
    <img src="/figma-img/4f08074aa25c.png" alt="Codex" style="width:76px; height:76px; object-fit:contain; margin-bottom:10px;" />
    <div class="ck-shot-wrap" style="width:305px; height:150px;">
      <img src="/figma-img/86f65443b572.png" alt="Codex download" style="width:100%; height:100%; object-fit:contain;" />
      <span class="ck-win-badge" style="left:44.56%; top:67.58%; width:8.38%; height:4.44%;">Windows</span>
    </div>
  </div>
</div>

<!--
- **重點**：筆電照點下載；教室電腦直接從桌面開 Antigravity 或 Codex（除非要用 Opencode 才要載）。
- **時間**：約 25 秒

【保底講法】
自己帶筆電、或是想玩 Opencode 的，就照畫面上那個按鈕點下去載。用學校電腦的不用下載，除非你硬要用 Opencode，不然直接去桌面把 Antigravity 或 Codex 打開就好。打開之後我們先過登入這關。
-->

---
layout: chuni-modal
title: 08 CHAPTER 2 — 登入
brand: CHAPTER 2
section: 登入
sectionSub: osu!how?
variant: none
width: 612px
height: 374px
---

<div class="ck-stack-center" style="gap:14px;">
  <div class="ck-xl is-inter">你一定知道怎麼登入的對吧？</div>
  <div class="ck-lg">(卡住舉手，我們會來救你）</div>
</div>

<!--
- **動作**：【停下來等＋巡場】確認大家有登進去，卡住舉手。
- **時間**：約 60~90 秒（看現場狀況）

【保底講法】
現在先試著登入帳號，應該都知道怎麼按吧？卡住或是收不到驗證碼什麼的直接舉手，我們過去看。
（等大家差不多都進主畫面）好，都登進去了吼？有用 Opencode 的瞄一下下一頁選模型，用其他兩套的直接略過沒關係。
-->

---
layout: chuni-modal
title: 09 CHAPTER 2 — 選擇模型 (for opencode)
brand: CHAPTER 2
section: 選擇模型 (for opencode)
sectionSub: osu!how?
variant: none
width: 612px
height: 374px
---

<div class="ck-stack-center" style="gap:12px;">
  <div class="ck-md is-center">
    如果你用的是OpenCode的話<br />
    建議使用以下模型
  </div>
  <ol class="ck-olist ck-md" style="margin:2px 0 4px;">
    <li>DeepSeek V4.1 Flash (Free)</li>
    <li>Hy4 Flash (Free)</li>
  </ol>
  <img src="/figma-img/9cfad44b4f23.png" alt="OpenCode Big Pickle Free" style="width:362px; height:115px; object-fit:contain;" />
</div>

<!--
- **重點**：只給 Opencode 用戶看，挑 Free 模型（DeepSeek V4.1 Flash / Hy4 Flash / Big Pickle Free）。
- **時間**：約 20 秒

【保底講法】
這頁給用 Opencode 的看，其他套直接用預設就行。點選單挑上面寫 Free 的模型，像 DeepSeek V4.1 Flash、Hy4 Flash，或是下面截圖那個 Big Pickle Free 都可以。選完之後不管用哪套，下一步都要跟著做。
-->

---
layout: chuni-modal
title: 10 CHAPTER 2 — 如何使用
brand: CHAPTER 2
section: 如何使用
sectionSub: osu!how?
variant: none
width: 612px
height: 374px
---

<div class="ck-stack-center" style="gap:14px;">
  <div style="display:flex; align-items:center; justify-content:center; gap:20px; width:100%;">
    <div style="text-align:left;">
      <div class="ck-md">打開你的工具</div>
      <ol class="ck-olist ck-md" style="margin-top:4px;">
        <li>創立一個Project</li>
        <li>選擇/創立資料夾</li>
      </ol>
    </div>
    <img src="/figma-img/36e4ba855b39.png" alt="New Project" style="width:211px; height:130px; object-fit:contain;" />
  </div>
  <div class="ck-shot-wrap" style="width:382px; height:100px;">
    <img src="/figma-img/edb6e0d1da6f.png" alt="Open Folder" style="width:100%; height:100%; object-fit:contain;" />
    <span class="ck-redact-gray" style="left:21.79%; top:39.74%; width:33.56%; height:13.85%;"></span>
  </div>
</div>

<!--
- **動作**：【停下來等】建一個「全新空資料夾」再 Open Folder / New Project，別選整個桌面。
- **時間**：約 60 秒

【保底講法】
打開工具之後，先建一個新的空資料夾，點 New Project 或 Open Folder 選進去。記得開全新的空資料夾給今天用，千萬不要直接選整個桌面，不然等一下檔案會全部混在一起。不會開的舉手。
（等大家選好）都好了嗎？下一步我們先測一下 AI 有沒有活著。
-->

---
layout: chuni-modal
title: 11 CHAPTER 2 — 測試
brand: CHAPTER 2
section: 測試
sectionSub: osu!how?
variant: none
width: 612px
height: 374px
---

<div class="ck-stack-center" style="gap:16px;">
  <div class="ck-lg">
    輸入 hi 來測試是否有效<br />
    (要發送)
  </div>
  <img src="/figma-img/a1d80aeba6c4.png" alt="輸入 hi 測試" style="width:510px; height:107px; object-fit:contain;" />
</div>

<!--
- **動作**：【停下來確認】打 `hi` 並發送，有回就通，卡住舉手。
- **時間**：約 45 秒

【保底講法】
在對話框打個 `hi` 然後按發送——對，要記得按發送。只要它有回你字就代表通了，沒反應或跳錯誤一樣舉手。
（確認都通）好，都沒問題的話，我們進今天最重要的部分：到底要怎麼跟 AI 講話。
-->

---
layout: chuni-modal
title: 12 CHAPTER 3 — 不好的提示詞
brand: CHAPTER 3
section: 核心用法
sectionSub: my n word how to use this???
variant: none
width: 612px
height: 374px
---

<div class="ck-stack-center" style="gap:9px;">
  <div class="ck-lg">不好的提示詞</div>
  <div class="ck-lg">“幫我做個網站”</div>
  <div class="ck-lg" style="max-width:552px;">
    “做一個像麥塊的 3D 遊戲，要有背包、多人連線、抽卡系統跟排行榜”
  </div>
  <div class="ck-lg">“修這個”</div>
  <div class="ck-lg">(沒給錯誤)</div>
</div>

<template #modal-overlay>
  <img src="/figma-img/d9775cc099fa.png" alt="bad" class="ck-sticker" style="width:172px; height:172px; right:6px; bottom:2px;" />
</template>

<!--
- **重點**：三個地雷：太模糊 / 一次太貪心 / 不貼錯只喊「修這個」。
- **時間**：約 35 秒

【保底講法】
這三種問法超常見，也是最容易翻車的。只打「幫我做個網站」太模糊，AI 根本不知道你要幹嘛；一次塞麥塊 3D 遊戲加多人連線、抽卡跟排行榜又太貪心，生出來十之八九直接爆掉；最後那句不給錯誤只丟「修這個」，它根本不知道壞在哪。那比較穩的寫法長怎樣？看下一頁。
-->

---
layout: chuni-modal
title: 13 CHAPTER 3 — 好的提示詞範例
brand: CHAPTER 3
section: 核心用法
sectionSub: my n word how to use this???
variant: none
width: 612px
height: 374px
---

<div class="ck-stack-center" style="justify-content:flex-start; padding-top:14px; gap:10px;">
  <div class="ck-lg">好的提示詞</div>
  <img src="/figma-img/4ccf9dea135f.png" alt="Good prompt example" style="width:555px; height:207px; object-fit:contain;" />
</div>

<template #modal-overlay>
  <img src="/figma-img/f544d7d3cbed.png" alt="awesome" class="ck-sticker" style="width:167px; height:167px; right:16px; bottom:4px;" />
</template>

<!--
- **重點**：不用念完，看個感覺就好——像點餐單、全白話也能跑。
- **時間**：約 20 秒

【保底講法】
這頁字很多不用全念完，看個感覺就好。重點是它就像點餐單一樣把需求列清楚，而且裡面全部都是白話文，沒什麼艱深術語，一樣跑得動。看起來好像要打很多字，其實下一頁直接拆成三個東西，超好記。
-->

---
layout: chuni-modal
title: 14 CHAPTER 3 — 好的提示詞需要包含什麼？
brand: CHAPTER 3
section: 核心用法
sectionSub: my n word how to use this???
variant: none
width: 737px
height: 376px
bodyPadding: 14px 26px
---

<div style="display:flex; flex-direction:column; gap:10px; text-align:left;">
  <div class="ck-lg is-center">好的提示詞需要包含什麼？</div>
  <div>
    <div class="ck-body">長怎樣（主題＋風格）</div>
    <ul class="ck-list ck-body is-medium">
      <li>講清楚要做什麼、視覺走什麼風，別讓 AI 自由發揮</li>
      <li>例：高松燈模擬器 2026，清爽可愛風</li>
    </ul>
  </div>
  <div>
    <div class="ck-body">怎麼動（互動規則）</div>
    <ul class="ck-list ck-body is-medium">
      <li>把 if / else 換成中文講死，按什麼、發生什麼事</li>
      <li>例：點擊發聲（可連點重疊）、圖片彈跳、加連點計數器</li>
    </ul>
  </div>
  <div>
    <div class="ck-body">怎麼交（格式限制）</div>
    <ul class="ck-list ck-body is-medium">
      <li>鎖死單一檔案跟素材檔名，防止它生出你開不起來的東西</li>
      <li>例：單一 index.html，用 tomori.png 跟 voice.mp3</li>
    </ul>
  </div>
</div>

<template #modal-overlay>
  <img src="/figma-img/2fcd88ba1c96.png" alt="sticker" class="ck-sticker" style="width:121px; height:118px; right:28px; top:54px;" />
</template>

<!--
- **重點**：長怎樣 / 怎麼動 / 怎麼交（鎖死單一 `index.html` ＋ 素材檔名）。
- **時間**：約 50 秒

【保底講法】
寫提示詞顧好這三件事就夠了：第一「長怎樣」，講清楚主題跟風格，別讓 AI 自由發揮；第二「怎麼動」，把按哪裡會發生什麼事用中文講死；第三「怎麼交」，叫它全部寫成單一一個 `index.html`，有圖片音效就把檔名像 `tomori.png`、`voice.mp3` 寫進去。簡單講就是後面這幾個雷霆大字——
-->

---
layout: chuni-modal
title: 15 CHAPTER 3 — 記住：AI不能通靈
brand: CHAPTER 3
section: 核心用法
sectionSub: my n word how to use this???
variant: none
width: 737px
height: 376px
---

<div class="ck-stack-center" style="gap:8px;">
  <div class="ck-xl">記住</div>
  <div class="ck-hero">AI不能通靈</div>
</div>

<!--
- **動作**：停兩秒給大家看大字。

【保底講法】
（停兩秒）就這句：AI 不能通靈。你腦袋裡想的但沒打出來的東西，它真的只能用猜的。
-->

---
layout: chuni-modal
title: 16 CHAPTER 3.5 — 除錯 (遇到問題時怎麼辦)
brand: CHAPTER 3.5
section: 除錯
sectionSub: no bug haha
variant: none
width: 737px
height: 376px
---

<div class="ck-stack-center" style="justify-content:flex-start; padding-top:10px; gap:8px;">
  <div class="ck-lg">
    遇到問題時，我們該怎麼辦呢？<br />
    (網頁)
  </div>
  <img src="/figma-img/diagram_1_409.png" alt="Debug flow diagram" style="width:236px; height:236px; object-fit:contain;" />
</div>

<!--
- **過場**：進除錯，壞掉先別刪掉重來。

【保底講法】
但就算講很清楚，做出來的網頁還是有可能壞掉或按了沒反應。壞掉先別急著整組刪掉重做，瀏覽器其實早就記好哪裡壞了，下一頁看怎麼打開。
-->

---
layout: chuni-modal
title: 17 CHAPTER 3.5 — F12 Console / 主控台
brand: CHAPTER 3.5
section: 除錯
sectionSub: no bug haha
variant: none
width: 737px
height: 376px
---

<div class="ck-stack-center" style="gap:6px;">
  <div class="ck-lg">在瀏覽器內，按下鍵盤上的</div>
  <div class="ck-xl">F12</div>
  <div class="ck-lg" style="margin-bottom:8px;">選擇 <span class="is-fira">Console/主控台</span></div>
  <img src="/figma-img/5aab066f4f27.png" alt="DevTools Console tab" style="width:621px; height:114px; object-fit:contain;" />
</div>

<!--
- **動作**：按 `F12`（或右鍵檢查）➔ 點 `Console`。讓大家隨便開網頁按按看。
- **時間**：約 30 秒

【保底講法】
網頁出錯的時候，直接在畫面按 `F12`——按不出來就對網頁按右鍵選「檢查」，然後點上面這排的 `Console`（主控台）。你們現在也可以隨便開個分頁按按看，找不到舉手。點開看到一堆紅字先別嚇到，正常網站本來就會噴一堆有的沒的，不用管它，看下一頁怎麼抓我們自己的錯。
-->

---
layout: chuni-modal
title: 18 CHAPTER 3.5 — 複製錯給 AI
brand: CHAPTER 3.5
section: 除錯
sectionSub: no bug haha
variant: none
width: 737px
height: 376px
bodyPadding: 26px 20px
---

<div class="ck-stack-center">
  <div class="ck-shot-wrap" style="width:687px; height:311px;">
    <img src="/figma-img/6932246e1487.png" alt="DevTools error" style="width:100%; height:100%; object-fit:fill;" />
    <span class="ck-redact-gray" style="left:73.33%; top:37.70%; width:6.69%; height:3.28%;"></span>
    <div class="ck-s18-darkbox" style="left:54.01%; top:20.49%; width:45.99%; height:20.49%;"></div>
    <div class="ck-s18-label" style="left:56.02%; top:16.07%; width:41.23%; height:36.23%; display:flex; align-items:center;">
      <div>怎麼辦？<br />複製錯給AI</div>
    </div>
  </div>
</div>

<!--
- **重點**：英文不用自己看懂，框起來複製就好。
- **時間**：約 15 秒

【保底講法】
看到紅字那一長串英文不用自己看懂，滑鼠框起來複製就對了。複製完幹嘛？超簡單，看下一頁。
-->

---
layout: chuni-modal
title: 19 CHAPTER 3.5 — 複製錯誤訊息給AI
brand: CHAPTER 3.5
section: 除錯
sectionSub: no bug haha
variant: none
width: 737px
height: 376px
---

<div class="ck-stack-center" style="gap:18px;">
  <div class="ck-lg is-black">複製錯誤訊息給AI, and thats all!</div>
  <img src="/figma-img/6eb6710b2f23.png" alt="Paste error to AI" style="width:471px; height:166px; object-fit:contain;" />
</div>

<!--
- **重點**：直接貼給 AI 就結束，接著帶出「沒紅字怎麼辦」。
- **時間**：約 20 秒

【保底講法】
整段貼回去給 AI，補一句你原本想幹嘛、請它修，這樣就結束了，比自己猜半天快十倍。啊有紅字很好解決，那如果按了半天沒反應、打開 Console 卻乾乾淨淨什麼都沒有呢？
-->

---
layout: chuni-modal
title: 20 CHAPTER 3.5 — Console很乾淨怎麼辦？
brand: CHAPTER 3.5
section: 除錯
sectionSub: no bug haha
variant: none
width: 737px
height: 376px
---

<div class="ck-stack-center" style="gap:16px;">
  <div class="ck-lg">有錯誤，但是Console很乾淨怎麼辦？</div>
  <img src="/figma-img/d9b9bf86d51a.png" alt="Clean console" style="width:590px; height:119px; object-fit:contain;" />
  <div class="ck-lg">描述該有的，但是實際上沒有的</div>
</div>

<!--
- **重點**：沒噴紅字就講清楚「原本該怎樣，結果怎樣」（或直接截圖）。
- **轉場**：剛才講的都是網頁，如果不是網頁呢？
- **時間**：約 35 秒

【保底講法】
有時候程式沒噴紅字，但做出來就是怪怪的、按了沒反應。這時候別只丟一句「沒用」，照上面這句：把「該有但實際上沒有的」講出來，像是「我預期點高松燈要有反應，結果沒用，也沒有錯誤日誌」，或是直接截圖丟給它。好，剛剛講的都是跑在瀏覽器裡的網頁，那如果以後你們做的東西不是網頁呢？
-->

---
layout: chuni-modal
title: 21 CHAPTER 3.5 — 不是每個程式都跑在瀏覽器裡
brand: CHAPTER 3.5
section: 除錯
sectionSub: no bug haha
cardTitle: 不是每個程式都跑在瀏覽器裡
variant: magenta
headerSize: md
width: 737px
height: 376px
bodyPadding: 0px
---

<div class="ck-split-grid" style="padding:18px 24px 16px; gap:24px;">
  <div class="ck-split-col" style="align-items:center; justify-content:center; gap:16px;">
    <div class="ck-lg is-black is-center">錯誤在F12內</div>
    <img src="/figma-img/crop_1_484.png" alt="F12 Console error" style="width:318px; height:78px; object-fit:contain;" />
  </div>
  <div class="ck-split-col" style="align-items:center; gap:12px;">
    <div class="ck-lg is-black is-center">錯誤在CMD內</div>
    <img src="/figma-img/crop_46_629.png" alt="CMD / Agent output" style="width:318px; height:163px; object-fit:contain;" />
    <div class="ck-body is-center">(示意圖)</div>
  </div>
</div>

<!--
- **重點**：網頁看左邊 F12，本機腳本看右邊 CMD 黑窗（跟 AI 自己的回覆）。
- **轉場**：帶出社長案例。
- **時間**：約 30 秒

【保底講法】
以後如果做的是電腦直接跑的程式或 Python 腳本，錯就不會在左邊的 `F12` 裡，而是會出現在右邊那種黑黑的 `CMD` 視窗，或者是 AI 回覆你的字裡早就提醒過了。講到黑窗跟不看字，剛好有一個社長的真實案例，他有同意讓我放上來笑一下，看一次你們就會懂。
-->

---
layout: chuni-modal
title: 22 CHAPTER 3.5 — 真實翻車案例
brand: CHAPTER 3.5
section: 除錯
sectionSub: '67676767'
variant: none
width: 737px
height: 376px
bodyPadding: 14px 20px
---

<div class="ck-stack-center" style="gap:8px;">
  <div class="ck-lg">
    <span class="is-pink">真實翻車案例</span><br />
    <span class="is-mono">黑窗跳出來，然後呢？</span>
  </div>
  <div class="ck-flow-row" style="gap:8px; margin:4px 0 6px;">
    <div class="ck-flow-step" style="white-space:nowrap;">
      AI 沒看到 API 文件<br />
      先用假模組寫完
    </div>
    <svg class="ck-flow-arrow" style="width:26px; height:26px;" viewBox="0 0 36 20" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round">
      <path d="M2 10H32M24 3l8 7-8 7"></path>
    </svg>
    <div class="ck-flow-step is-mono" style="white-space:nowrap;">
      放進去跑<br />
      跳出空白CMD(黑窗)關不掉
    </div>
    <svg class="ck-flow-arrow" style="width:26px; height:26px;" viewBox="0 0 36 20" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round">
      <path d="M2 10H32M24 3l8 7-8 7"></path>
    </svg>
    <div class="ck-flow-step" style="white-space:nowrap;">
      他回 AI<br />
      「CMD(黑窗) <br />
      不能消除」
    </div>
  </div>
  <div>
    <div class="ck-md is-mono">沒講裡面是空的、沒講何時卡住，AI 只能現場通靈</div>
    <div class="is-pink is-bold" style="font-size:42.9px; line-height:1.18;">「裡面是空的，你也要跟 AI 講」</div>
  </div>
  <div class="ck-md">而且 AI 早提醒過沒讀到 API 文件，沒人看</div>
</div>

<!--
- **重點**：照三個箭頭講故事 ➔ 沒講是空的＋沒看 AI 前面講沒讀到文件。
- **時間**：約 50 秒

【保底講法】
這主角就是我們社長，放心他有同意讓我放。照上面走一遍：一開始 AI 根本沒讀到 API 文件，所以先用假模組寫完；結果放進去跑，跳出一個全空的黑窗關不掉；他就回去只打了這幾個字：「CMD 不能消除」。
問題來了——他沒講裡面是空的、也沒講什麼時候卡住，AI 只好在現場硬猜，而且前面 AI 早就講過沒讀到文件，結果根本沒人看。所以真的，裡面是空的你也要跟 AI 講啊！
-->

---
layout: chuni-modal
title: 23 CHAPTER 3.5 — 除錯兩大原則
brand: CHAPTER 3.5
section: 除錯
sectionSub: '67676767'
variant: none
width: 737px
height: 376px
---

<div class="ck-stack-center" style="gap:12px;">
  <div class="ck-lg is-pink">不管有沒有錯，都要給 AI 資訊</div>
  <div class="ck-xl" style="line-height:1.18;">
    1.看 AI 說什麼<br />
    2.有字就貼<br />
    3.沒字就描述
  </div>
  <div class="ck-lg is-pink">只說「修一下」＝ 叫 AI 通靈</div>
</div>

<!--
- **重點**：整個除錯總結三條：看 AI 的字 / 有字就貼 / 沒字就描述。
- **轉場**：講解結束，換大家動手，最後一件重要提醒。
- **時間**：約 30 秒

【保底講法】
所以整個除錯記畫面上這三條就好：第一，先看 AI 回你什麼字，別只顧著複製程式碼；第二，有錯誤訊息就直接整段貼給它；第三，沒字或空白也要把現象講清楚。只回一句「修一下」，就是在逼 AI 通靈。
好，講解都結束了，接下來換你們自己玩，開工前只有最後一件超重要的事——
-->

---
layout: chuni-modal
title: 24 CHAPTER 4 — ATTENTION (使用HTML檔案)
brand: CHAPTER 4
section: 換你來做吧
sectionSub: your turn
cardTitle: ATTENTION
variant: magenta
headerSize: sm
width: 550px
height: 364px
---

<div class="ck-stack-center" style="gap:14px;">
  <div class="ck-md is-black">
    全程叫 AI 使用 HTML 檔案<br />
    避免錯誤安裝問題
  </div>
  <img src="/figma-img/a827055f1859.png" alt="Cirno" style="width:143px; height:143px; object-fit:contain;" />
</div>

<!--
- **重點**：全程叫 AI 寫單一 HTML 檔，避免裝環境踩雷。（有範例檔的話這邊講去哪載）
- **時間**：約 20 秒

【保底講法】
等一下不管你要做什麼，全程叫 AI 寫在單一一個 HTML 檔案裡面就好。這樣點兩下瀏覽器就能開，不會遇到像剛剛那種裝套件裝到炸掉的問題。[待補：有範例素材的話這邊講載點]
不知道要做什麼也沒差，後面四頁幫你們分好難度了，直接挑。
-->

---
layout: chuni-tray
title: 25 選擇目標 — 01 從範例去改外觀
brand: CHUNITHM
section: 選擇目標
sectionSub: 點擊左側項目或下方〈 左 / 右 〉切換章節簡介
syncSlideNav: true
initialIdx: 0
categories:
  - INTRO
activeCategory: INTRO
contentHeader: 我可以做什麼？
contentHeaderVariant: gold
contentLead: 參考下方的範例吧!
contentPoints:
  - 換圖片或換聲音
  - 改標題、背景色、主題色
  - 把計數器文字改成自己的梗
  - 例如：「把背景改成粉紅漸層，標題改成『○○模擬器』」
items:
  - label: 從範例去改外觀
    badge: '01'
    isNew: true
    detailMeta: PART 1 / 4
  - label: 從範例去加功能
    badge: '02'
    detailMeta: PART 2 / 4
  - label: 從範例去組合多個功能
    badge: '03'
    detailMeta: PART 3 / 4
  - label: 自由發揮
    badge: '04'
    detailMeta: PART 4 / 4
---

<!--
- **過場（快切）**：01 改外觀。

【保底講法】
沒想法的可以先從這格開始：拿範例換圖片、換聲音，改個背景色跟自己的梗字，先玩出感覺。
-->

---
layout: chuni-tray
title: 26 選擇目標 — 02 從範例去加功能
brand: CHUNITHM
section: 選擇目標
sectionSub: 點擊左側項目或下方〈 左 / 右 〉切換章節簡介
syncSlideNav: true
initialIdx: 1
categories:
  - INTRO
activeCategory: INTRO
contentHeader: 我可以做什麼？
contentHeaderVariant: gold
contentLead: 參考下方的範例吧!
contentPoints:
  - 連點到 50 下，圖片換成另一張，並顯示「FULL COMBO」
  - 加一個重置按鈕
  - 10 秒挑戰：按開始倒數，結束顯示總點擊數
  - 範例：「連點超過 50 下時，圖片換成 tomori2.png 並跳出 FULL COMBO 字樣」
items:
  - label: 從範例去改外觀
    badge: '01'
    isNew: true
    detailMeta: PART 1 / 4
  - label: 從範例去加功能
    badge: '02'
    detailMeta: PART 2 / 4
  - label: 從範例去組合多個功能
    badge: '03'
    detailMeta: PART 3 / 4
  - label: 自由發揮
    badge: '04'
    detailMeta: PART 4 / 4
---

<!--
- **過場（快切）**：02 加功能。

【保底講法】
外觀改順了想加玩法，可以試試點到 50 下換圖跳 FULL COMBO、加個重置按鈕，或做 10 秒點擊挑戰。
-->

---
layout: chuni-tray
title: 27 選擇目標 — 03 從範例去組合多個功能
brand: CHUNITHM
section: 選擇目標
sectionSub: 點擊左側項目或下方〈 左 / 右 〉切換章節簡介
syncSlideNav: true
initialIdx: 2
categories:
  - INTRO
activeCategory: INTRO
contentHeader: 我可以做什麼？
contentHeaderVariant: gold
contentLead: 參考下方的範例吧!
contentPoints:
  - 10 秒挑戰加上難度選擇（時間或目標分數不同）
  - 隨機掉落的目標，點到加分、點到炸彈扣分
  - 完全自己想一個小遊戲，例如打地鼠、反應速度測試
items:
  - label: 從範例去改外觀
    badge: '01'
    isNew: true
    detailMeta: PART 1 / 4
  - label: 從範例去加功能
    badge: '02'
    detailMeta: PART 2 / 4
  - label: 從範例去組合多個功能
    badge: '03'
    detailMeta: PART 3 / 4
  - label: 自由發揮
    badge: '04'
    detailMeta: PART 4 / 4
---

<!--
- **過場（快切）**：03 組合功能／自己做小遊戲。

【保底講法】
前面做太快的，可以開始疊多個規則，像加難度選擇、隨機掉落加扣分，或自己想個打地鼠、反應測試之類的小遊戲。
-->

---
layout: chuni-tray
title: 28 選擇目標 — 04 自由發揮
brand: CHUNITHM
section: 選擇目標
sectionSub: 點擊左側項目或下方〈 左 / 右 〉切換章節簡介
syncSlideNav: true
initialIdx: 3
categories:
  - INTRO
activeCategory: INTRO
contentHeader: 我可以做什麼？
contentHeaderVariant: gold
contentCenterQuote: Do anything you want!
items:
  - label: 從範例去改外觀
    badge: '01'
    isNew: true
    detailMeta: PART 1 / 4
  - label: 從範例去加功能
    badge: '02'
    detailMeta: PART 2 / 4
  - label: 從範例去組合多個功能
    badge: '03'
    detailMeta: PART 3 / 4
  - label: 自由發揮
    badge: '04'
    detailMeta: PART 4 / 4
---

<!--
- **重點**：收尾開工＋提醒找人求救＋講結束時間。
- **時間**：約 20 秒

【保底講法】
想完全自由發揮做別的東西也隨便你。總之就記住：全程叫 AI 寫單一 HTML 檔，壞掉就看 AI 的字、按 `F12` 複製紅字，或直接講哪裡怪。真的搞不定就舉手，我跟 [待補：幹部] 都會在下面走。
我們先做到 [待補：幾點幾分]，[待補：要不要留幾分鐘看成品]。
-->

---
layout: chuni-modal
title: 29 CHAPTER 4 — FAQ
brand: CHAPTER 4
section: FAQ
sectionSub: your turn
variant: none
width: 737px
height: 376px
---

<div class="ck-stack-center" style="gap:10px;">
  <div class="ck-xl is-pink">FAQ Time</div>
  <div class="ck-lg">你可以問問題</div>
</div>

<!--
- **動作**：停個幾秒看有沒有人舉手，沒有就直接宣布開做、走下台。

【保底講法】
好，到這邊對剛剛講的、或是等一下要做什麼，有沒有任何問題？有的話現在直接問，沒問題我們就開工！
-->
