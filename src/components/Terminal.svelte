<script>
  // ── 1. 状态：所有"会变的东西"都在这 ─────────────────────────
  let lines = $state([
    {
      id: 1,
      text: '<span class="term-prompt">$</span> <span class="term-cmd">npx oo-fish</span>',
    },
    { id: 2, text: "潜入中…" },
    { id: 3, text: "[ok] 12px 网格 · [ok] 3 篇新博文" },
    { id: 4, text: "输入 help 查看可用命令", cls: "term-hint" },
  ]);
  let value = $state("");
  let history = $state([]);
  let hIndex = $state(0);
  let copied = $state(false);
  let seq = $state(4);
  let logEl = $state(null);
  let inputEl = $state(null);

  const reduced =
    typeof window !== "undefined" &&
    window.matchMedia("(prefers-reduced-motion: reduce)").matches;

  // ── 2. 工具：转义 + 追加一行 ───────────────────────────────
  function esc(s) {
    return String(s).replace(
      /[&<>"']/g,
      (c) =>
        ({
          "&": "&amp;",
          "<": "&lt;",
          ">": "&gt;",
          '"': "&quot;",
          "'": "&#39;",
        })[c],
    );
  }
  function push(text, cls = "") {
    seq += 1;
    lines.push({ id: seq, text, cls });
  }

  // ── 4. 命令表：纯数据 + 纯函数 ─────────────────────────────
  const PAGES = {
    index: "/",
    home: "/",
    posts: "/posts/",
  };

  const COMMANDS = {
    help: () => {
      push("可用命令：");
      push("  help          查看命令");
      push("  ls            列出页面");
      push("  open <page>   打开页面：index / archive / post");
      push("  posts         最近的博文");
      push("  whoami        你是谁");
      push("  fish          喂鱼");
      push("  clear         清屏");
    },
    ls: () => push("index.html  archive.html  post.html"),
    posts: () => {
      push("2026.11.08  我把博客搬进了海底");
      push("2026.11.02  像素字体排版手记");
      push("2026.10.26  一周三更是怎么做到的");
    },
    whoami: () => push("一位在海底散步的访客 · 建站第 7 年"),
    fish: () => {
      const stage = document.querySelector("[data-follow]")?.closest(".stage");
      if (!stage) {
        push("这片演示海里没有鱼——去 index.html 喂。");
        return;
      }
      push("鱼冒了个泡。");
      stage.dispatchEvent(new MouseEvent("click", { bubbles: true }));
    },
    clear: () => {
      lines = [];
    },
    "npx oo-fish": () => push("你已经在 oo.fish 里了。"),
  };

  function openPage(name) {
    const target = PAGES[name];
    if (!target) {
      push(
        `没有这个页面：${esc(name || "(空)")} · 试试 index / archive / post`,
        "term-err",
      );
      return;
    }
    push(`正在上浮到 ${esc(target)}…`);
    setTimeout(() => (window.location.href = target), 420);
  }

  // ── 5. 执行：解析 → 回显 → 分发 ────────────────────────────
  function exec(raw) {
    const cmd = raw.trim();
    push(`<span class="term-prompt">$</span> ${esc(cmd)}`);
    if (!cmd) return;
    history.push(cmd);
    hIndex = history.length;

    const [name, arg] = cmd.split(/\s+/);
    if (name.toLowerCase() === "open") {
      openPage((arg || "").toLowerCase());
      return;
    }
    const fn = COMMANDS[cmd.toLowerCase()] || COMMANDS[name.toLowerCase()];
    if (fn) fn();
    else push(`命令不存在：${esc(cmd)} · 输入 help`, "term-err");
  }

  // ── 6. 键盘：Enter 执行，↑↓ 翻历史，Esc 清空 ───────────────
  function onKeydown(e) {
    if (e.key === "Enter") {
      const v = value;
      value = "";
      exec(v);
    } else if (e.key === "ArrowUp") {
      if (hIndex > 0) {
        hIndex -= 1;
        value = history[hIndex] ?? "";
      }
      e.preventDefault();
    } else if (e.key === "ArrowDown") {
      if (hIndex < history.length - 1) {
        hIndex += 1;
        value = history[hIndex] ?? "";
      } else {
        hIndex = history.length;
        value = "";
      }
      e.preventDefault();
    } else if (e.key === "Escape") {
      value = "";
    }
  }
</script>

<!-- 命令行 -->
<div
  class="relative flex items-center rounded-md border border-slate-400/60 bg-[#1c222b] px-3 py-2 font-mono text-sm shadow-[0_2px_6px_rgba(0,0,0,0.35)]"
>
  <span class="mr-2 text-[#5fd38d]">$</span>
  <input
        type="text"
        bind:value
        bind:this={inputEl}
        onkeydown={onKeydown}
        autocomplete="off"
        autocapitalize="off"
        spellcheck="false"
        aria-label="输入命令，按回车执行"
    placeholder="输入命令..."
    class="w-full bg-transparent text-slate-100 placeholder-slate-500 outline-none caret-slate-100"
  />
</div>
