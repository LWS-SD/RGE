<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GitHub 图片查看器 · Screenshot_2026_1223_115958.jpg</title>
<style>
  :root {
    --bg: #0d1117;
    --panel: #161b22;
    --border: #30363d;
    --text: #e6edf3;
    --muted: #8b949e;
    --accent: #2f81f7;
    --accent-hover: #1f6feb;
    --ok: #3fb950;
    --err: #f85149;
  }
  * { box-sizing: border-box; }
  html, body { height: 100%; }
  body {
    margin: 0;
    height: 100vh;
    display: flex;
    flex-direction: column;
    overflow: hidden;
    background: var(--bg);
    color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans SC",
      "PingFang SC", "Microsoft YaHei", Helvetica, Arial, sans-serif;
    -webkit-font-smoothing: antialiased;
  }

  /* ---------- 顶部配置栏 ---------- */
  header {
    flex: 0 0 auto;
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
    padding: 10px 14px;
    background: var(--panel);
    border-bottom: 1px solid var(--border);
  }
  header .title {
    font-size: 13px;
    font-weight: 600;
    white-space: nowrap;
    margin-right: 4px;
  }
  .field {
    display: flex;
    align-items: center;
    gap: 6px;
    padding: 4px 9px;
    background: #0d1117;
    border: 1px solid var(--border);
    border-radius: 6px;
    transition: border-color .15s;
  }
  .field:focus-within { border-color: var(--accent); }
  .field span {
    font-size: 12px;
    color: var(--muted);
    white-space: nowrap;
  }
  .field input {
    width: 110px;
    border: none;
    outline: none;
    background: transparent;
    color: var(--text);
    font-size: 13px;
    font-family: inherit;
  }
  .field input.wide { width: 240px; }

  button {
    font-family: inherit;
    font-size: 13px;
    color: var(--text);
    background: #21262d;
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 6px 12px;
    cursor: pointer;
    transition: background .15s, border-color .15s;
    white-space: nowrap;
  }
  button:hover { background: #30363d; }
  button:active { transform: translateY(1px); }
  button.primary {
    background: var(--accent);
    border-color: var(--accent);
    color: #fff;
    font-weight: 500;
  }
  button.primary:hover { background: var(--accent-hover); }
  button.ghost { background: transparent; }
  button.ghost:hover { background: #21262d; }

  /* ---------- 工具条 ---------- */
  .toolbar {
    flex: 0 0 auto;
    display: flex;
    align-items: center;
    gap: 6px;
    padding: 8px 14px;
    background: #0f141b;
    border-bottom: 1px solid var(--border);
    flex-wrap: wrap;
  }
  .toolbar .zoom-label {
    min-width: 52px;
    text-align: center;
    font-size: 13px;
    color: var(--muted);
    font-variant-numeric: tabular-nums;
  }
  .toolbar .divider {
    width: 1px;
    height: 20px;
    background: var(--border);
    margin: 0 4px;
  }
  .status {
    margin-left: auto;
    font-size: 12px;
    color: var(--muted);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    max-width: 58vw;
  }
  .status.ok { color: var(--ok); }
  .status.error { color: var(--err); }

  /* ---------- 画布 ---------- */
  #viewport {
    flex: 1 1 auto;
    overflow: auto;
    position: relative;
    background:
      repeating-conic-gradient(#161b22 0% 25%, #0d1117 0% 50%) 50% / 24px 24px;
  }
  #stage {
    width: max-content;
    margin: 0 auto;
    padding: 16px;
  }
  #image {
    display: none;
    max-width: none;
    height: auto;
    border-radius: 4px;
    box-shadow: 0 10px 40px rgba(0, 0, 0, .6);
    background: #fff;
    user-select: none;
    -webkit-user-drag: none;
  }

  /* ---------- 空状态 ---------- */
  #empty {
    position: absolute;
    inset: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 10px;
    padding: 24px;
    text-align: center;
    color: var(--muted);
    font-size: 14px;
    pointer-events: none;
  }
  #empty .big { font-size: 40px; }
  #empty code {
    background: #161b22;
    border: 1px solid var(--border);
    border-radius: 4px;
    padding: 2px 6px;
    color: var(--text);
    font-size: 12px;
  }
  #empty.hidden { display: none; }

  @media (max-width: 720px) {
    .field input { width: 86px; }
    .field input.wide { width: 150px; }
    .status { display: none; }
  }
</style>
</head>
<body>

<header>
  <div class="title">🖼️ GitHub 图片查看器</div>

  <div class="field">
    <span>用户</span>
    <input id="owner" placeholder="username" spellcheck="false">
  </div>
  <div class="field">
    <span>仓库</span>
    <input id="repo" placeholder="repository" spellcheck="false">
  </div>
  <div class="field">
    <span>分支</span>
    <input id="branch" placeholder="main" spellcheck="false">
  </div>
  <div class="field">
    <span>路径</span>
    <input id="path" class="wide" placeholder="images/xxx.jpg" spellcheck="false">
  </div>

  <button id="loadBtn" class="primary">加载图片</button>
</header>

<div class="toolbar">
  <button id="zoomOut" title="缩小（-）">−</button>
  <span class="zoom-label" id="zoomLabel">—</span>
  <button id="zoomIn" title="放大（+）">+</button>
  <button id="fitBtn" title="适应窗口（0）">适应窗口</button>
  <button id="actualBtn" title="原始尺寸（1）">1:1</button>
  <div class="divider"></div>
  <button id="downloadBtn" class="ghost">下载</button>
  <button id="openBtn" class="ghost">在 GitHub 打开</button>
  <span class="status" id="status">等待加载…</span>
</div>

<main id="viewport">
  <div id="stage">
    <img id="image" alt="Screenshot_2026_1223_115958.jpg" draggable="false">
  </div>
  <div id="empty">
    <div class="big">🖼️</div>
    <div>请在顶部填写仓库信息后点击「加载图片」</div>
    <div>或者直接修改文件底部的 <code>CONFIG</code> 常量</div>
  </div>
</main>

<script>
/* =====================================================================
 *  配置区：把下面 4 项改成你自己的仓库信息，保存后双击打开本文件即可
 * ===================================================================== */
const CONFIG = {
  owner:  'your-github-username',            // GitHub 用户名 / 组织名
  repo:   'your-repo-name',                  // 仓库名
  branch: 'main',                            // 分支名：main / master ...
  path:   'Screenshot_2026_1223_115958.jpg'  // 图片在仓库中的路径
};
/* ===================================================================== */

const $ = id => document.getElementById(id);

const ownerInput  = $('owner');
const repoInput   = $('repo');
const branchInput = $('branch');
const pathInput   = $('path');
const image       = $('image');
const stage       = $('stage');
const viewport    = $('viewport');
const emptyBox    = $('empty');
const statusEl    = $('status');
const zoomLabel   = $('zoomLabel');

let zoom = 1;             // 当前缩放比例
let natW = 0, natH = 0;   // 图片原始宽高
let urls = [];            // 候选下载地址
let urlIndex = 0;         // 当前尝试的下标
let currentUrl = '';      // 成功加载的地址

const clamp = (v, a, b) => Math.min(Math.max(v, a), b);

function setStatus(text, type = '') {
  statusEl.textContent = text;
  statusEl.className = 'status' + (type ? ' ' + type : '');
}

/* ---------- 生成候选 URL（raw → jsDelivr → github raw 跳转） ---------- */
function buildUrls() {
  const owner  = ownerInput.value.trim();
  const repo   = repoInput.value.trim();
  const branch = branchInput.value.trim() || 'main';
  const path   = pathInput.value.trim().replace(/^\/+/, '');

  if (!owner || !repo || !path) return [];

  return [...new Set([
    `https://raw.githubusercontent.com/${owner}/${repo}/${branch}/${path}`,
    `https://cdn.jsdelivr.net/gh/${owner}/${repo}@${branch}/${path}`,
    `https://github.com/${owner}/${repo}/raw/${branch}/${path}`
  ])];
}

/* ---------- 加载图片 ---------- */
function loadImage() {
  urls = buildUrls();
  urlIndex = 0;
  currentUrl = '';

  if (urls.length === 0) {
    setStatus('请填写 用户 / 仓库 / 路径', 'error');
    showEmpty();
    return;
  }

  setStatus('加载中…');
  image.style.display = 'none';
  image.removeAttribute('src');
  tryNextUrl();
}

function tryNextUrl() {
  if (urlIndex >= urls.length) {
    setStatus('加载失败：请检查仓库名、分支或文件路径', 'error');
    showEmpty();
    return;
  }

  const url = urls[urlIndex++];

  image.onload = () => {
    currentUrl = url;
    natW = image.naturalWidth;
    natH = image.naturalHeight;
    image.style.display = 'block';
    emptyBox.classList.add('hidden');
    setStatus(`✓ 已加载  ${natW}×${natH}  ·  来源 ${new URL(url).hostname}`, 'ok');
    fitToWindow();
  };
  image.onerror = () => tryNextUrl();
  image.src = url;
}

function showEmpty() {
  image.style.display = 'none';
  emptyBox.classList.remove('hidden');
  zoomLabel.textContent = '—';
}

/* ---------- 缩放 ---------- */
function applyZoom() {
  if (!natW) return;
  image.style.width  = (natW * zoom) + 'px';
  image.style.height = 'auto';
  zoomLabel.textContent = Math.round(zoom * 100) + '%';
  updatePadding();
}

/* 让图片在视口内垂直居中；超出时保留最小边距以便滚动 */
function updatePadding() {
  const vh = viewport.clientHeight;
  const h  = image.offsetHeight || 0;
  const pad = Math.max(16, (vh - h) / 2);
  stage.style.paddingTop    = pad + 'px';
  stage.style.paddingBottom = pad + 'px';
}

function fitToWindow() {
  if (!natW) return;
  const vw = viewport.clientWidth  - 48;
  const vh = viewport.clientHeight - 48;
  zoom = clamp(Math.min(vw / natW, vh / natH), 0.02, 1); // 小图不放大
  applyZoom();
}

function actualSize() {
  if (!natW) return;
  zoom = 1;
  applyZoom();
}

/* 以光标位置为中心缩放 */
function zoomBy(factor, clientX, clientY) {
  if (!natW) return;

  const newZoom = clamp(zoom * factor, 0.02, 20);
  if (Math.abs(newZoom - zoom) < 1e-6) return;

  const rect = viewport.getBoundingClientRect();
  const px = (clientX ?? rect.left + rect.width  / 2) - rect.left;
  const py = (clientY ?? rect.top  + rect.height / 2) - rect.top;

  const sx = viewport.scrollLeft + px;
  const sy = viewport.scrollTop  + py;
  const ratio = newZoom / zoom;

  zoom = newZoom;
  applyZoom();

  viewport.scrollLeft = sx * ratio - px;
  viewport.scrollTop  = sy * ratio - py;
}

/* ---------- 事件绑定 ---------- */
$('loadBtn').addEventListener('click', loadImage);

[ownerInput, repoInput, branchInput, pathInput].forEach(el => {
  el.addEventListener('keydown', e => {
    if (e.key === 'Enter') loadImage();
  });
});

$('zoomIn').addEventListener('click', () => zoomBy(1.25));
$('zoomOut').addEventListener('click', () => zoomBy(0.8));
$('fitBtn').addEventListener('click', fitToWindow);
$('actualBtn').addEventListener('click', actualSize);

/* Ctrl / ⌘ + 滚轮缩放 */
viewport.addEventListener('wheel', e => {
  if (e.ctrlKey || e.metaKey) {
    e.preventDefault();
    zoomBy(e.deltaY < 0 ? 1.12 : 1 / 1.12, e.clientX, e.clientY);
  }
}, { passive: false });

/* 双击在「适应窗口」与「100%」之间切换 */
image.addEventListener('dblclick', () => {
  if (zoom < 0.999) actualSize();
  else fitToWindow();
});

/* 键盘快捷键 */
window.addEventListener('keydown', e => {
  if (e.target.tagName === 'INPUT') return;
  if (e.key === '+' || e.key === '=') { e.preventDefault(); zoomBy(1.25); }
  if (e.key === '-' || e.key === '_') { e.preventDefault(); zoomBy(0.8); }
  if (e.key === '0') { e.preventDefault(); fitToWindow(); }
  if (e.key === '1') { e.preventDefault(); actualSize(); }
});

window.addEventListener('resize', () => {
  if (natW) updatePadding();
});

/* 下载 */
$('downloadBtn').addEventListener('click', () => {
  if (!currentUrl) return;
  const a = document.createElement('a');
  a.href = currentUrl;
  a.download = (pathInput.value.split('/').pop() || 'image.jpg');
  a.target = '_blank';
  a.rel = 'noopener';
  document.body.appendChild(a);
  a.click();
  a.remove();
});

/* 在 GitHub 网页中打开 */
$('openBtn').addEventListener('click', () => {
  const owner  = ownerInput.value.trim();
  const repo   = repoInput.value.trim();
  const branch = branchInput.value.trim() || 'main';
  const path   = pathInput.value.trim().replace(/^\/+/, '');
  if (!owner || !repo) return;
  window.open(
    `https://github.com/${owner}/${repo}/blob/${branch}/${path}`,
    '_blank', 'noopener'
  );
});

/* ---------- 初始化 ---------- */
(function init() {
  ownerInput.value  = CONFIG.owner;
  repoInput.value   = CONFIG.repo;
  branchInput.value = CONFIG.branch;
  pathInput.value   = CONFIG.path;

  const placeholder =
    CONFIG.owner.startsWith('your-') || CONFIG.repo.startsWith('your-');

  if (placeholder) {
    setStatus('请先修改 CONFIG，或在顶部填写仓库信息', 'error');
    showEmpty();
  } else {
    loadImage();
  }
})();
</script>
</body>
</html>
