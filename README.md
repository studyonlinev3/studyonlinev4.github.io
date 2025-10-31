<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>學測練習複習站 — 多科</title>

  <!-- Tailwind CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- MathJax (for 數學/理化公式顯示) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.9/MathJax.js?config=TeX-MML-AM_CHTML"></script>

  <style>
    .card-hover { transition: transform .18s, box-shadow .18s; }
    .card-hover:hover { transform: translateY(-6px); box-shadow: 0 12px 30px rgba(0,0,0,0.08); }
    .star { cursor: pointer; transition: transform .12s; }
    .star:hover { transform: scale(1.12); }
    /* modal */
    .modal-backdrop { background-color: rgba(0,0,0,0.6); }
  </style>
</head>
<body class="bg-gray-50 text-gray-900 min-h-screen">

  <!-- NAV / HEADER -->
  <nav class="bg-white shadow-sm">
    <div class="max-w-6xl mx-auto px-4 sm:px-6">
      <div class="flex justify-between items-center h-16">
        <div class="flex items-center gap-3">
          <svg class="w-8 h-8 text-indigo-600" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M12 2L20 6v6c0 6-8 10-8 10S4 14 4 12V6l8-4z" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
          <div>
            <div class="font-bold text-lg">學測練習複習站</div>
            <div class="text-xs text-gray-500">多科練習 · 收藏 · 假登入（local）</div>
          </div>
        </div>

        <div class="flex items-center gap-3">
          <div id="userSection" class="flex items-center gap-3">
            <!-- login placeholder -->
            <button id="openLoginBtn" class="px-3 py-1.5 bg-indigo-600 text-white rounded-md text-sm shadow-sm">登入 / 註冊</button>
          </div>
          <button id="goFavorites" class="px-3 py-1.5 bg-yellow-400 text-black rounded-md text-sm hidden">我的收藏</button>
        </div>
      </div>
    </div>
  </nav>

  <!-- MAIN -->
  <main class="max-w-6xl mx-auto p-6">
    <!-- Controls -->
    <section class="mb-6 grid gap-4 md:grid-cols-3">
      <div class="md:col-span-2 flex gap-3 items-center">
        <input id="searchInput" type="text" placeholder="搜尋題目、公式或關鍵字..." class="flex-1 px-4 py-2 rounded-md border border-gray-200 focus:outline-none" />
        <select id="subjectFilter" class="px-3 py-2 rounded-md border border-gray-200">
          <option value="all">所有科目</option>
        </select>
        <button id="showAllBtn" class="px-3 py-2 rounded-md border border-gray-200">全部卡片</button>
        <button id="showMineBtn" class="px-3 py-2 rounded-md border border-gray-200">我的收藏</button>
      </div>
      <div class="flex justify-end items-center gap-3">
        <button id="shuffleBtn" class="px-3 py-2 rounded-md bg-indigo-50 text-indigo-700 border border-indigo-100">隨機一題</button>
        <button id="newCardBtn" class="px-3 py-2 rounded-md bg-green-50 text-green-700 border border-green-100">新增範例題</button>
      </div>
    </section>

    <!-- Subject pills -->
    <section class="mb-6">
      <div id="subjectPills" class="flex flex-wrap gap-2"></div>
    </section>

    <!-- Grid -->
    <section>
      <div id="cardsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>
      <div id="noResults" class="hidden text-center py-12 text-gray-500">找不到相關題目。換個關鍵字或科目試試。</div>
    </section>
  </main>

  <!-- Footer -->
  <footer class="text-center py-6 text-sm text-gray-500">
    這是靜態示範頁，登入與收藏儲存在你的瀏覽器（localStorage）。 — 製作者：烤雞（示範）
  </footer>

  <!-- LOGIN MODAL -->
  <div id="loginModal" class="fixed inset-0 hidden items-center justify-center z-50">
    <div class="modal-backdrop absolute inset-0"></div>
    <div class="relative bg-white rounded-lg shadow-lg w-full max-w-md p-6 z-10">
      <h3 class="text-lg font-bold mb-3">登入 / 註冊（假登入）</h3>
      <p class="text-sm text-gray-500 mb-4">輸入暱稱即可模擬登入，系統會以該名稱儲存你的收藏。</p>
      <input id="loginName" class="w-full px-4 py-2 border rounded-md mb-3" placeholder="輸入你的暱稱（例如：小明）" />
      <div class="flex justify-end gap-2">
        <button id="cancelLogin" class="px-3 py-2 rounded-md border">取消</button>
        <button id="doLogin" class="px-3 py-2 rounded-md bg-indigo-600 text-white">登入</button>
      </div>
    </div>
  </div>

  <!-- CARD DETAIL MODAL -->
  <div id="detailModal" class="fixed inset-0 hidden items-center justify-center z-50">
    <div class="modal-backdrop absolute inset-0"></div>
    <div class="relative bg-white rounded-lg shadow-lg w-full max-w-3xl p-6 z-10 max-h-[90vh] overflow-y-auto">
      <div class="flex justify-between items-start gap-4 mb-4">
        <div>
          <h3 id="detailTitle" class="text-xl font-bold"></h3>
          <div id="detailMeta" class="text-sm text-gray-500"></div>
        </div>
        <div class="flex gap-2">
          <button id="detailClose" class="px-3 py-1 rounded-md border">關閉</button>
        </div>
      </div>
      <div id="detailContent" class="prose max-w-none"></div>
    </div>
  </div>

<script>
/* ===========================
   資料：示範題庫（可擴充）
   每一張 card 有：
   id, subject, title, tags[], type ("formula"|"q"), contentHtml (可含LaTeX)
   =========================== */
const SAMPLE_CARDS = [
  // 國文（練習範例）
  { id:'c_ch_1', subject:'國文', title:'古文解釋：〈出師表〉節錄', tags:['古文','理解'], type:'q',
    contentHtml: `<p>請閱讀以下節錄，簡述諸葛亮「出師表」中表達的情感與治理理念要點。</p>
    <p class="mt-3 text-gray-600"><em>（示範題目 — 答案範例可放在詳細頁）</em></p>` },

  // 英文
  { id:'eng_1', subject:'英文', title:'閱讀測驗（簡短）', tags:['閱讀','文法'], type:'q',
    contentHtml: `<p>Read the passage and answer: What is the author's main idea?</p>
    <p class="mt-3 text-gray-600"><em>（短文）</em></p>` },

  // 數學（公式示範）
  { id:'math_quad', subject:'數學', title:'一元二次方程（求根公式）', tags:['代數','公式'], type:'formula',
    contentHtml: `公式：\\( x=\\dfrac{-b\\pm\\sqrt{b^2-4ac}}{2a} \\)
    <p class="mt-2">範例：解 \\(x^2-5x+6=0\\)，所以 \\(x=2,3\\)</p>` },

  // 物理
  { id:'phy_kin', subject:'物理', title:'等加速直線運動位移公式', tags:['力學','公式'], type:'formula',
    contentHtml: `位移：\\( s = v_0 t + \\dfrac{1}{2} a t^2 \\)<p class="mt-2">（適用於常加速度）</p>` },

  // 化學
  { id:'chem_1', subject:'化學', title:'原子結構基本概念', tags:['原子','電子排布'], type:'q',
    contentHtml:`<p>描述質子、中子、電子在原子中的位置與基本電性。</p>` },

  // 生物
  { id:'bio_1', subject:'生物', title:'光合作用簡述', tags:['生理','光合作用'], type:'q',
    contentHtml:`<p>光合作用概念：光能 → 化學能。請寫出反應式。</p><p class="mt-2">反應：\\(6CO_2 + 6H_2O \\rightarrow C_6H_{12}O_6 + 6O_2\\)</p>` },

  // 地科
  { id:'geo_1', subject:'地科', title:'板塊構造與地震', tags:['地球','構造'], type:'q',
    contentHtml:`<p>列出三種板塊邊界類型並說明對應地震或火山活動。</p>` },

  // 社會
  { id:'soc_1', subject:'社會', title:'現代化的指標', tags:['社會','時事'], type:'q',
    contentHtml:`<p>說明經濟、教育與醫療三項現代化指標如何互相影響。</p>` }
];

/* ---------- app state ---------- */
const SUBJECTS = ['國文','英文','數學','化學','生物','物理','地科','社會'];
let cards = [...SAMPLE_CARDS]; // 可動態新增
let currentUser = null;
let favorites = {}; // 以 username 為 key 存 favorites（陣列 of id）

/* ---------- DOM references ---------- */
const subjectFilter = document.getElementById('subjectFilter');
const subjectPills = document.getElementById('subjectPills');
const cardsGrid = document.getElementById('cardsGrid');
const searchInput = document.getElementById('searchInput');
const loginModal = document.getElementById('loginModal');
const openLoginBtn = document.getElementById('openLoginBtn');
const doLogin = document.getElementById('doLogin');
const cancelLogin = document.getElementById('cancelLogin');
const loginName = document.getElementById('loginName');
const userSection = document.getElementById('userSection');
const goFavorites = document.getElementById('goFavorites');
const showAllBtn = document.getElementById('showAllBtn');
const showMineBtn = document.getElementById('showMineBtn');
const shuffleBtn = document.getElementById('shuffleBtn');
const newCardBtn = document.getElementById('newCardBtn');
const noResults = document.getElementById('noResults');

const detailModal = document.getElementById('detailModal');
const detailTitle = document.getElementById('detailTitle');
const detailMeta = document.getElementById('detailMeta');
const detailContent = document.getElementById('detailContent');
const detailClose = document.getElementById('detailClose');

/* ---------- helpers: localStorage keys ---------- */
function keyUser() { return 'mf_currentUser'; }
function keyFavsFor(user) { return `mf_favs_${user}`; }

/* ---------- init ---------- */
function init() {
  // build subject select + pills
  SUBJECTS.forEach(s => {
    const opt = document.createElement('option');
    opt.value = s;
    opt.textContent = s;
    subjectFilter.appendChild(opt);

    const pill = document.createElement('button');
    pill.className = 'px-3 py-1 rounded-full border border-gray-200 text-sm bg-white';
    pill.textContent = s;
    pill.addEventListener('click', () => {
      subjectFilter.value = s;
      renderCards();
    });
    subjectPills.appendChild(pill);
  });

  // restore user if logged
  const savedUser = localStorage.getItem(keyUser());
  if (savedUser) {
    loginAs(savedUser);
  } else {
    showLoginButton();
  }

  // events
  openLoginBtn.addEventListener('click', () => {
    showLoginModal();
  });
  cancelLogin.addEventListener('click', hideLoginModal);
  doLogin.addEventListener('click', () => {
    const name = loginName.value.trim();
    if (!name) return alert('請輸入暱稱！');
    loginAs(name);
    hideLoginModal();
    loginName.value = '';
  });

  searchInput.addEventListener('input', () => renderCards());
  subjectFilter.addEventListener('change', () => renderCards());
  showAllBtn.addEventListener('click', () => {
    subjectFilter.value = 'all';
    renderCards();
  });
  showMineBtn.addEventListener('click', () => {
    subjectFilter.value = 'all';
    renderFavoritesView();
  });
  goFavorites.addEventListener('click', () => {
    renderFavoritesView();
  });
  shuffleBtn.addEventListener('click', () => {
    if (cards.length === 0) return;
    const r = Math.floor(Math.random()*cards.length);
    openDetail(cards[r].id);
  });
  newCardBtn.addEventListener('click', () => {
    addExampleCard();
  });

  // detail modal close
  detailClose.addEventListener('click', () => detailModal.classList.add('hidden'));

  // initial render
  renderCards();
}
init();

/* ---------- login / logout ---------- */
function showLoginModal() {
  loginModal.classList.remove('hidden');
  loginModal.classList.add('flex');
}
function hideLoginModal() {
  loginModal.classList.remove('flex');
  loginModal.classList.add('hidden');
}
function loginAs(name) {
  currentUser = name;
  localStorage.setItem(keyUser(), name);
  // load favorites
  const favJson = localStorage.getItem(keyFavsFor(name));
  favorites[name] = favJson ? JSON.parse(favJson) : [];
  // update UI
  renderUserUI();
  renderCards();
}
function logout() {
  if (!currentUser) return;
  currentUser = null;
  localStorage.removeItem(keyUser());
  renderUserUI();
  renderCards();
}
function renderUserUI() {
  // clear userSection
  userSection.innerHTML = '';
  if (!currentUser) {
    showLoginButton();
    goFavorites.classList.add('hidden');
    return;
  }
  // show username + logout
  const nameTag = document.createElement('div');
  nameTag.className = 'text-sm';
  nameTag.innerHTML = `<div class="font-medium">${escapeHtml(currentUser)}</div><div class="text-xs text-gray-500">已登入</div>`;

  const btnGroup = document.createElement('div');
  btnGroup.className = 'flex items-center gap-2';
  const logoutBtn = document.createElement('button');
  logoutBtn.className = 'px-3 py-1 rounded-md border text-sm';
  logoutBtn.textContent = '登出';
  logoutBtn.addEventListener('click', () => {
    if (confirm('確定要登出嗎？')) logout();
  });

  const favBtn = document.createElement('button');
  favBtn.className = 'px-3 py-1 rounded-md bg-yellow-400 text-black text-sm';
  favBtn.textContent = '我的收藏';
  favBtn.addEventListener('click', renderFavoritesView);

  btnGroup.appendChild(favBtn);
  btnGroup.appendChild(logoutBtn);

  userSection.appendChild(nameTag);
  userSection.appendChild(btnGroup);

  goFavorites.classList.remove('hidden');
}
function showLoginButton() {
  userSection.innerHTML = '';
  const btn = document.createElement('button');
  btn.id = 'openLoginBtn2';
  btn.className = 'px-3 py-1.5 bg-indigo-600 text-white rounded-md text-sm shadow-sm';
  btn.textContent = '登入 / 註冊';
  btn.addEventListener('click', showLoginModal);
  userSection.appendChild(btn);
}

/* ---------- render cards ---------- */
function renderCards(listOverride) {
  const q = searchInput.value.trim().toLowerCase();
  const subj = subjectFilter.value;
  const list = listOverride || cards;

  cardsGrid.innerHTML = '';

  const filtered = list.filter(c => {
    if (subj !== 'all' && subj !== c.subject) return false;
    if (!q) return true;
    // search in title, subject, tags, content
    const hay = (c.title + ' ' + c.subject + ' ' + (c.tags||[]).join(' ') + ' ' + stripHtml(c.contentHtml)).toLowerCase();
    return hay.indexOf(q) !== -1;
  });

  if (filtered.length === 0) {
    noResults.classList.remove('hidden');
  } else {
    noResults.classList.add('hidden');
  }

  filtered.forEach(card => {
    const el = buildCardElement(card);
    cardsGrid.appendChild(el);
  });

  // trigger MathJax typeset for new content
  if (window.MathJax && window.MathJax.Hub) {
    setTimeout(()=>{ MathJax.Hub.Queue(["Typeset", MathJax.Hub]); }, 80);
  }
}

/* ---------- build card dom ---------- */
function buildCardElement(card) {
  const wrapper = document.createElement('div');
  wrapper.className = 'bg-white p-4 rounded-lg border card-hover relative';

  // star
  const star = document.createElement('div');
  star.className = 'absolute top-3 right-3 star text-2xl';
  star.innerHTML = isFavorited(card.id) ? '★' : '☆';
  if (isFavorited(card.id)) star.classList.add('text-yellow-400');
  star.addEventListener('click', (e) => {
    e.stopPropagation();
    toggleFavorite(card.id);
    star.innerHTML = isFavorited(card.id) ? '★' : '☆';
    star.classList.toggle('text-yellow-400', isFavorited(card.id));
  });

  wrapper.appendChild(star);

  const h = document.createElement('h4');
  h.className = 'font-semibold mb-2';
  h.textContent = `${card.title}`;
  wrapper.appendChild(h);

  const meta = document.createElement('div');
  meta.className = 'text-xs text-gray-500 mb-2';
  meta.textContent = `${card.subject} · ${card.tags ? card.tags.join('、') : ''}`;
  wrapper.appendChild(meta);

  const body = document.createElement('div');
  body.className = 'text-sm text-gray-700 mb-3';
  body.innerHTML = (card.contentHtml.length>150 ? card.contentHtml.slice(0,150)+'...' : card.contentHtml);
  wrapper.appendChild(body);

  const footer = document.createElement('div');
  footer.className = 'flex gap-2 justify-end';
  const more = document.createElement('button');
  more.className = 'px-2 py-1 border rounded text-sm';
  more.textContent = '查看詳解';
  more.addEventListener('click', () => openDetail(card.id));
  footer.appendChild(more);
  wrapper.appendChild(footer);

  wrapper.addEventListener('click', () => openDetail(card.id));
  return wrapper;
}

/* ---------- detail modal ---------- */
function openDetail(id) {
  const card = cards.find(c => c.id === id);
  if (!card) return;
  detailTitle.textContent = card.title;
  detailMeta.innerHTML = `<span class="px-2 py-1 text-xs rounded bg-indigo-50 text-indigo-700">${card.subject}</span> <span class="text-xs text-gray-500 ml-2">${(card.tags||[]).join('、')}</span>`;
  detailContent.innerHTML = card.contentHtml + (card.type === 'q' ? `<hr class="my-4"><div class="text-sm text-gray-600"><strong>提示：</strong>在這裡可以列出解題步驟或參考答案。</div>` : '');
  detailModal.classList.remove('hidden');
  detailModal.classList.add('flex');
  setTimeout(()=>{ if (window.MathJax && window.MathJax.Hub) MathJax.Hub.Queue(["Typeset", MathJax.Hub]); }, 40);
}

/* ---------- favorites ---------- */
function isFavorited(id) {
  if (!currentUser) return false;
  const arr = favorites[currentUser] || [];
  return arr.indexOf(id) !== -1;
}
function toggleFavorite(id) {
  if (!currentUser) {
    if (confirm('你尚未登入，要現在登入嗎？')) showLoginModal();
    return;
  }
  const arr = favorites[currentUser] || [];
  const idx = arr.indexOf(id);
  if (idx === -1) {
    arr.push(id);
  } else {
    arr.splice(idx,1);
  }
  favorites[currentUser] = arr;
  localStorage.setItem(keyFavsFor(currentUser), JSON.stringify(arr));
}
function renderFavoritesView() {
  if (!currentUser) {
    if (confirm('你尚未登入，要現在登入嗎？')) showLoginModal();
    return;
  }
  const favIds = favorites[currentUser] || [];
  const favCards = favIds.map(id => cards.find(c => c.id === id)).filter(Boolean);
  renderCards(favCards);
}

/* ---------- util ---------- */
function stripHtml(html) {
  return html.replace(/<[^>]*>/g,' ');
}
function escapeHtml(s) {
  return (s||'').replace(/[&<>"']/g, m => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]));
}

/* ---------- add example card (demo) ---------- */
function addExampleCard() {
  const nid = 'demo_' + Math.random().toString(36).slice(2,9);
  const newCard = {
    id: nid,
    subject: '數學',
    title: '範例題：函數與極值（新增示範）',
    tags: ['函數','極值'],
    type: 'q',
    contentHtml: `<p>已知函數 \\(f(x)=x^3-3x+1\\)，求其極值與性質。</p>
    <p class="mt-2 text-gray-600">（示範題）</p>`
  };
  cards.unshift(newCard);
  renderCards();
}

/* ---------- small helper: preload MathJax typeset after page load ---------- */
window.addEventListener('load', () => {
  setTimeout(()=>{ if (window.MathJax && window.MathJax.Hub) MathJax.Hub.Queue(["Typeset", MathJax.Hub]); }, 200);
});

/* ========== extra: allow importing/exporting dataset (developer helper) ========== */
/* 你可以打開 console 並呼叫 exportData() / importData(json) 來匯出或匯入題庫 */
function exportData() {
  return JSON.stringify(cards, null, 2);
}
function importData(jsonStr) {
  try {
    const arr = JSON.parse(jsonStr);
    if (!Array.isArray(arr)) throw new Error('not array');
    cards = arr;
    renderCards();
    return true;
  } catch (e) {
    console.error(e);
    return false;
  }
}

/* ============================
   最後：註冊全域方便測試
   ============================ */
window._mf = {
  cards,
  loginAs,
  logout,
  exportData,
  importData,
  currentUser: () => currentUser,
  favorites
};
</script>
</body>
</html>
