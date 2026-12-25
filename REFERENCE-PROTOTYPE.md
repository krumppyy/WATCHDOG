# NetFVP Super — reference prototype (specification of behaviour and wording)

The live, clickable build of every controller in this kit (8 tabs: Home, Apps, Isolate, Network, Perms, Stream, Log, Docs).
It is a **specification**: match the states, badges, codes and wording it names — do not copy HTML/JS into the Android app.

---

### `index.html`

```text
<link rel="stylesheet" href="src/app.css">
<div id="proto" aria-label="NetFVP Super reference build"></div>
<script src="src/data.js"></script>
<script src="src/app.js"></script>
```

### `main.pjs`

```text
// NetFVP Super — reference build (v2 UX prototype)
// Everything lives in index.html + src/app.css + src/data.js + src/app.js.
// main.pjs only sets the page title; there is no Perchance list output on this page.

title
  NetFVP Super · reference build (v2 UX prototype)
```

### `src/app.css`

```css
/* NetFVP Super — reference build : styles */
:root {
  --bg: #070b14; --panel: #0b1220; --card: #111a2c; --card2: #16223a; --line: #1f2d45;
  --txt: #e6edf7; --mut: #8ea3c0; --dim: #64748b;
  --acc: #2dd4bf; --acc2: #22d3ee; --ok: #34d399; --bad: #f87171; --warn: #fbbf24; --violet: #a78bfa;
  --mono: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
}
* { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
html, body { margin: 0; padding: 0; background: #05080f; color: var(--txt); font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif; font-size: 15px; }
body { min-height: 100vh; }

#proto { position: relative; display: flex; flex-direction: column; height: 100vh; max-width: 470px; margin: 0 auto; background: var(--panel); overflow: hidden; text-align: left; line-height: 1.3; }
@media (min-width: 820px) {
  body { display: flex; align-items: center; justify-content: center; background: radial-gradient(1100px 600px at 50% 0%, #0d1b33 0%, #05080f 65%); }
  #proto { height: calc(100vh - 36px); border-radius: 28px; box-shadow: 0 0 0 1px #1b2740, 0 40px 90px rgba(0, 0, 0, .65); }
}

/* top bar */
.top { display: flex; align-items: center; justify-content: space-between; gap: 10px; padding: 12px 14px 10px; border-bottom: 1px solid var(--line); background: linear-gradient(180deg, #0d1628, #0b1220); }
.brand { display: flex; align-items: center; gap: 10px; min-width: 0; }
.logo { display: grid; place-items: center; width: 34px; height: 34px; border-radius: 10px; background: linear-gradient(140deg, #0f766e, #164e63); color: #ccfbf1; font-weight: 800; font-size: 13px; letter-spacing: .5px; border: 1px solid #14b8a655; }
.ttl { font-weight: 700; font-size: 15px; line-height: 1.1; }
.sub { font-size: 11px; color: var(--dim); }
.master-pill { display: inline-flex; align-items: center; gap: 6px; padding: 7px 11px; border-radius: 999px; background: #0f1a2e; border: 1px solid var(--line); color: var(--txt); font-size: 12px; cursor: pointer; white-space: nowrap; }
.master-pill b { font-variant-numeric: tabular-nums; }
.master-pill .dot { width: 8px; height: 8px; border-radius: 50%; background: var(--dim); }
.master-pill.on .dot { background: var(--ok); box-shadow: 0 0 8px #34d39999; }
.master-pill.off .dot { background: var(--bad); }
.master-pill.mixed .dot { background: var(--warn); }
.master-pill:active { transform: scale(.97); }

/* main + tabs */
main { flex: 1 1 auto; overflow-y: auto; overflow-x: hidden; padding-bottom: 14px; scrollbar-width: thin; }
.tabs { display: grid; grid-template-columns: repeat(8, 1fr); border-top: 1px solid var(--line); background: #0a101d; }
.tab { background: none; border: 0; color: var(--dim); font-size: 10.5px; padding: 10px 1px 12px; cursor: pointer; border-top: 2px solid transparent; }
.tab.sel { color: var(--acc); border-top-color: var(--acc); background: #0e1a2c; font-weight: 700; }

.pad { padding: 12px 14px 20px; }
h2 { font-size: 17px; margin: 4px 0 8px; }
.row { display: flex; align-items: center; }
.row.between { justify-content: space-between; }
.row.gap { gap: 8px; }
.row.gap2 { gap: 6px; flex-wrap: wrap; }
.grow { flex: 1 1 auto; min-width: 0; }
.tiny { font-size: 11px; color: var(--dim); }
.mono { font-family: var(--mono); }
.kicker { font-size: 10px; letter-spacing: 1.2px; color: var(--acc); font-weight: 700; }
.hint { font-size: 12px; color: var(--mut); background: #0e182b; border: 1px dashed var(--line); border-radius: 10px; padding: 9px 11px; margin: 10px 0; line-height: 1.45; }
.flag { font-family: var(--mono); font-size: 10.5px; color: #7dd3fc; background: #0b2233; border: 1px solid #143a52; border-radius: 5px; padding: 1px 4px; white-space: nowrap; }
.chev { color: var(--dim); font-size: 20px; line-height: 1; padding-left: 4px; }

/* cards */
.card { background: var(--card); border: 1px solid var(--line); border-radius: 14px; padding: 12px 13px; margin: 10px 0; width: 100%; display: block; color: inherit; text-align: left; }
.card.link { cursor: pointer; display: flex; align-items: center; justify-content: space-between; gap: 8px; }
.card.link:active { background: var(--card2); }
.ct { font-weight: 700; font-size: 14.5px; }
.cs { font-size: 12px; color: var(--mut); margin-top: 2px; line-height: 1.35; }
.vpn .big { font-size: 26px; font-weight: 800; color: var(--ok); letter-spacing: .5px; }
.shield { font-size: 34px; color: var(--acc); opacity: .85; }
.meter { height: 5px; border-radius: 4px; background: #0b1526; overflow: hidden; margin: 8px 0 6px; }
.meter i { display: block; height: 100%; background: linear-gradient(90deg, #0d9488, #22d3ee); border-radius: 4px; }

/* stream card */
.streamcard { display: flex; align-items: center; gap: 10px; width: 100%; text-align: left; padding: 13px 12px; margin: 10px 0; border-radius: 14px; border: 1px solid #7c3aed55; background: linear-gradient(135deg, #1a1033, #121a2e 70%); color: var(--txt); cursor: pointer; }
.streamcard.on { border-color: #a78bfa; box-shadow: 0 0 0 1px #a78bfa44, 0 0 26px #7c3aed33; }
.sc-ico { width: 34px; height: 34px; border-radius: 50%; display: grid; place-items: center; background: #7c3aed33; color: #c4b5fd; font-size: 14px; }
.sc-body { flex: 1 1 auto; min-width: 0; }
.sc-t { font-weight: 800; font-size: 13px; letter-spacing: .6px; }
.sc-s { font-size: 11.5px; color: #b9a8e8; margin-top: 2px; }
.sc-for { font-size: 11px; color: var(--mut); text-align: right; max-width: 96px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-variant-numeric: tabular-nums; }
.foot { display: flex; align-items: center; gap: 10px; margin-top: 16px; }

/* buttons */
.btn { border-radius: 10px; border: 1px solid var(--line); background: #13203a; color: var(--txt); padding: 9px 13px; font-size: 13px; font-weight: 600; cursor: pointer; }
.btn.small { padding: 6px 10px; font-size: 12px; }
.btn.primary { background: linear-gradient(180deg, #0f766e, #0e5f5a); border-color: #14b8a6; color: #ecfeff; }
.btn.ghost { background: #0f1a2e; color: var(--mut); }
.btn.danger { background: linear-gradient(180deg, #7f1d1d, #5f1414); border-color: #ef4444; color: #fee2e2; }
.btn.wide { width: 100%; padding: 13px; font-size: 14px; margin-top: 8px; }
.btn:active { transform: scale(.98); }
.dots { background: #0f1a2e; border: 1px solid var(--line); color: var(--mut); border-radius: 8px; width: 34px; height: 34px; font-size: 18px; line-height: 1; cursor: pointer; flex: 0 0 auto; }

/* inputs */
.inp { width: 100%; background: #0d1728; border: 1px solid var(--line); color: var(--txt); border-radius: 10px; padding: 10px 12px; font-size: 14px; margin: 8px 0; outline: none; }
.inp:focus { border-color: var(--acc); box-shadow: 0 0 0 3px #2dd4bf22; }
.inp.mono { font-family: var(--mono); font-size: 13px; }

/* app list */
.list { display: flex; flex-direction: column; gap: 8px; margin-top: 6px; }
.approw { display: flex; align-items: center; gap: 10px; padding: 10px; background: var(--card); border: 1px solid var(--line); border-radius: 13px; cursor: pointer; }
.approw:active { background: var(--card2); }
.appico { width: 40px; height: 40px; border-radius: 11px; display: grid; place-items: center; font-weight: 800; font-size: 13px; border: 1px solid; flex: 0 0 auto; }
.appmid { flex: 1 1 auto; min-width: 0; }
.appname { font-weight: 700; font-size: 14px; display: flex; align-items: center; gap: 5px; flex-wrap: wrap; }
.apppkg { font-size: 11px; color: var(--dim); font-family: var(--mono); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.pills { display: flex; flex-wrap: wrap; gap: 4px; margin-top: 5px; }
.pill { font-size: 10.5px; padding: 2px 6px; border-radius: 6px; border: 1px solid var(--line); }
.pill.on { color: #a7f3d0; background: #064e3b; border-color: #10b98155; }
.pill.off { color: #64748b; background: #0b1322; text-decoration: line-through; }
.badge { font-size: 9.5px; font-weight: 800; letter-spacing: .4px; padding: 1px 5px; border-radius: 5px; border: 1px solid; white-space: nowrap; }
.badge.iso { color: #fcd34d; border-color: #f59e0b66; background: #451a03; }
.badge.stream { color: #ddd6fe; border-color: #8b5cf666; background: #2e1065; }
.badge.pay { color: #a7f3d0; border-color: #10b98166; background: #022c22; }
.badge.sys { color: #cbd5e1; border-color: #475569; background: #1e293b; }
.badge.risk { color: #fecaca; border-color: #ef444466; background: #450a0a; }
.badge.caution { color: #fde68a; border-color: #f59e0b66; background: #422006; }
.badge.new { color: #99f6e4; border-color: #14b8a666; background: #042f2e; }
.badge.state { color: #94a3b8; border-color: #334155; background: #0f172a; }
.badge.live { color: #bbf7d0; border-color: #22c55e66; background: #052e16; }
.badge.st-live { color: #bbf7d0; border-color: #22c55e66; background: #052e16; }
.badge.st-partial { color: #fde68a; border-color: #f59e0b66; background: #422006; }
.badge.st-pref { color: #c7d2fe; border-color: #6366f166; background: #1e1b4b; }
.badge.st-missing { color: #fecaca; border-color: #ef444466; background: #450a0a; }
.badge.st-by-design { color: #94a3b8; border-color: #334155; background: #0f172a; }

/* sheet */
.scrim { position: absolute; inset: 0; background: rgba(3, 7, 16, .68); backdrop-filter: blur(2px); z-index: 20; }
.sheet { position: absolute; left: 0; right: 0; bottom: 0; top: 78px; z-index: 21; background: var(--panel); border-top-left-radius: 22px; border-top-right-radius: 22px; border-top: 1px solid var(--line); overflow-y: auto; padding: 0 14px 14px; box-shadow: 0 -20px 60px rgba(0, 0, 0, .6); }
.qpill.more { border-style: dashed; color: var(--mut); }
*::-webkit-scrollbar { width: 6px; height: 6px; }
*::-webkit-scrollbar-thumb { background: #1f2d45; border-radius: 6px; }
*::-webkit-scrollbar-track { background: transparent; }
* { scrollbar-width: thin; scrollbar-color: #1f2d45 transparent; }
.grab { width: 44px; height: 4px; border-radius: 4px; background: #334155; margin: 8px auto 6px; }
.sheet-head { display: flex; align-items: center; gap: 10px; padding: 4px 0 8px; }
.sheet-sum { background: #0e182b; border: 1px solid var(--line); border-radius: 11px; padding: 8px 10px; }
.chip { display: inline-block; font-size: 11px; padding: 2px 8px; border-radius: 999px; background: #0b2233; color: #7dd3fc; border: 1px solid #143a52; margin-right: 6px; }
.sheet-pad { height: 24px; }
.sec-t { font-weight: 800; font-size: 12px; letter-spacing: .8px; text-transform: uppercase; color: var(--mut); margin: 14px 2px 6px; display: flex; justify-content: space-between; align-items: baseline; gap: 8px; }
.sec-t .tiny { text-transform: none; letter-spacing: 0; font-weight: 400; }
.sec-h { display: flex; justify-content: space-between; align-items: center; padding: 11px 12px; background: var(--card); border: 1px solid var(--line); border-radius: 12px; margin-top: 6px; font-weight: 700; font-size: 13.5px; cursor: pointer; }
.sec-body { border: 1px solid var(--line); border-top: 0; border-radius: 0 0 12px 12px; margin-top: -1px; padding: 2px 10px; background: #0d1728; }
.actrow { display: flex; align-items: center; gap: 10px; padding: 9px 0; border-bottom: 1px solid #17243a; }
.actrow:last-child { border-bottom: 0; }
.actrow.sm { padding: 7px 0; }
.al { font-size: 13.5px; font-weight: 600; }
.ah { font-size: 11.5px; color: var(--mut); line-height: 1.35; margin-top: 1px; }
.qgrid { display: flex; flex-wrap: wrap; gap: 6px; }
.qpill { display: inline-flex; align-items: center; gap: 6px; padding: 7px 10px; border-radius: 999px; font-size: 12px; font-weight: 600; border: 1px solid var(--line); background: #0d1728; color: var(--dim); cursor: pointer; }
.qpill i { width: 7px; height: 7px; border-radius: 50%; background: #334155; }
.qpill.on { color: #ccfbf1; background: #053b36; border-color: #14b8a655; }
.qpill.on i { background: var(--acc); box-shadow: 0 0 6px var(--acc); }
.qpill:active { transform: scale(.97); }

/* switches */
.sw { position: relative; width: 46px; height: 26px; border-radius: 999px; background: #16233a; border: 1px solid var(--line); cursor: pointer; flex: 0 0 auto; transition: background .15s; }
.sw i { position: absolute; top: 2px; left: 2px; width: 20px; height: 20px; border-radius: 50%; background: #64748b; transition: all .15s; }
.sw.on { background: #0e4f4a; border-color: #14b8a6; }
.sw.on i { left: 22px; background: var(--acc); box-shadow: 0 0 8px #2dd4bf88; }
.sw.big { width: 56px; height: 32px; }
.sw.big i { width: 26px; height: 26px; }
.sw.big.on i { left: 26px; }

/* nav list in sheet */
.navlist { border: 1px solid var(--line); border-radius: 12px; overflow: hidden; }
.navrow { display: flex; align-items: center; justify-content: space-between; width: 100%; text-align: left; background: var(--card); color: var(--txt); border: 0; border-bottom: 1px solid #17243a; padding: 11px 12px; cursor: pointer; }
.navrow:last-child { border-bottom: 0; }

/* network */
.card.master { border-color: #14b8a666; }
.netrow { display: flex; align-items: center; gap: 10px; padding: 10px 12px; background: var(--card); border: 1px solid var(--line); border-radius: 12px; margin-bottom: 6px; }
.netbottom { position: sticky; bottom: 0; display: flex; align-items: center; justify-content: space-between; gap: 10px; padding: 10px 12px; margin-top: 12px; background: #0c1628ee; border: 1px solid #14b8a655; border-radius: 14px; backdrop-filter: blur(6px); }
.nb-txt { display: flex; flex-direction: column; gap: 2px; font-size: 12.5px; }
.netrow.prot { border-color: #1e40af55; }
.protword { font-size: 10px; font-weight: 800; letter-spacing: .4px; white-space: nowrap; }
.protword.bad { color: #fca5a5; } .protword.ok { color: #86efac; }
.hint.prot { border-color: #1e40af88; }
.tbl.prot td { white-space: normal; vertical-align: top; }
/* round 7 — a table that is ALWAYS stacked (label + value per row): the app column is narrow on every width */
.tbl.stack, .tbl.stack tbody { display: block; width: 100%; }
.tbl.stack thead { display: none; }
.tbl.stack tr { display: block; padding: 7px 8px; border-bottom: 1px solid #14203a; }
.tbl.stack tr:last-child { border-bottom: 0; }
.tbl.stack td { display: block; border: 0; padding: 1px 0; white-space: normal; word-break: break-word; }
.tbl.stack td::before { content: attr(data-label) " · "; color: var(--dim); font-family: var(--mono); font-size: 9.5px; text-transform: uppercase; letter-spacing: .4px; }
.tbl.stack td i { display: block; font-style: normal; color: var(--dim); font-size: 10px; margin-top: 2px; }
.tbl.stack .chipbtn { padding: 4px 10px; font-size: 11px; }
@media (max-width: 700px) {
  .tbl.prot thead { display: none; }
  .tbl.prot, .tbl.prot tbody { display: block; width: 100%; }
  .tbl.prot tr { display: block; padding: 7px 8px; border-bottom: 1px solid #14203a; }
  .tbl.prot tr:last-child { border-bottom: 0; }
  .tbl.prot td { display: block; border: 0; padding: 1px 0; }
  .tbl.prot td::before { content: attr(data-label) " · "; color: var(--dim); font-family: var(--mono); font-size: 9.5px; text-transform: uppercase; letter-spacing: .4px; }
}

/* isolation */
.stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin: 8px 0; }
.stat { background: var(--card); border: 1px solid var(--line); border-radius: 12px; padding: 9px; text-align: center; }
.stat b { display: block; font-size: 19px; font-variant-numeric: tabular-nums; }
.stat span { font-size: 10.5px; color: var(--dim); }
.fpg { background: #0d1728; border: 1px solid var(--line); border-radius: 11px; padding: 8px 10px; margin: 8px 0; }
.hash { font-family: var(--mono); font-size: 10px; color: #7dd3fc; word-break: break-all; line-height: 1.4; margin-top: 3px; }
.modes { display: flex; flex-direction: column; gap: 6px; }
.mode { text-align: left; background: var(--card); border: 1px solid var(--line); border-radius: 12px; padding: 9px 11px; color: var(--txt); cursor: pointer; }
.mode b { display: block; font-size: 13px; }
.mode span { font-size: 11.5px; color: var(--mut); }
.mode.sel { border-color: var(--acc); background: #0a2a2a; }
.isorow { display: flex; align-items: center; gap: 8px; padding: 9px 0; border-bottom: 1px solid #17243a; }
.pillbtn { font-size: 11px; padding: 6px 9px; border-radius: 999px; border: 1px solid var(--line); background: #0d1728; color: var(--dim); cursor: pointer; white-space: nowrap; }
.pillbtn.on { color: #ccfbf1; background: #053b36; border-color: #14b8a666; }
.warn { background: #2a1e05; border: 1px solid #b4530955; border-radius: 12px; padding: 10px 11px; font-size: 12.5px; color: #fde68a; margin: 10px 0; line-height: 1.45; }
.ok-banner { background: #052e26; border: 1px solid #10b98155; border-radius: 12px; padding: 10px 11px; font-size: 12.5px; color: #a7f3d0; margin: 10px 0; }
.gapline { display: flex; justify-content: space-between; gap: 8px; align-items: center; padding: 7px 0; border-top: 1px solid #3f2d0a; margin-top: 6px; color: #fef3c7; }
.gapline .ah { color: #d6c08a; }

/* permissions */
.chipbtn { font-size: 12px; padding: 6px 10px; border-radius: 999px; border: 1px solid var(--line); background: #0d1728; color: var(--mut); cursor: pointer; }
.chipbtn.sel { color: #ccfbf1; background: #053b36; border-color: #14b8a666; }
.fchips { display: flex; flex-wrap: wrap; gap: 6px; margin: 6px 0; align-items: center; }
.bulk { background: #0d1728; border: 1px solid var(--line); border-radius: 12px; padding: 4px 10px 10px; margin: 10px 0; }
.pcard { background: var(--card); border: 1px solid var(--line); border-radius: 13px; margin-bottom: 8px; overflow: hidden; }
.pcard-head { display: flex; align-items: center; gap: 10px; padding: 10px; cursor: pointer; }
.pnums { display: flex; flex-direction: column; gap: 2px; font-size: 11px; text-align: right; font-variant-numeric: tabular-nums; }
.nbad { color: #fca5a5; } .ngood { color: #86efac; }
.pbody { padding: 2px 10px 10px; background: #0d1728; border-top: 1px solid #17243a; }
.pacts { padding-top: 8px; }

/* stream */
.card.streamon { border-color: #8b5cf6; background: linear-gradient(140deg, #1b1240, #111a2c); }
.bigtime { font-family: var(--mono); font-size: 20px; color: #ddd6fe; font-variant-numeric: tabular-nums; }
.cgrid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; }
.cbox { background: var(--card); border: 1px solid var(--line); border-radius: 11px; padding: 8px 4px; text-align: center; }
.cbox b { display: block; font-size: 17px; font-variant-numeric: tabular-nums; }
.cbox span { font-size: 9.5px; color: var(--dim); line-height: 1.15; display: block; }
.cbox.blk b { color: #fca5a5; } .cbox.alw b { color: #86efac; }
.hostrow { display: flex; align-items: center; gap: 8px; padding: 8px 0; border-bottom: 1px solid #17243a; }
.hbtns { display: flex; gap: 3px; }
.hb { font-size: 10px; padding: 5px 6px; border-radius: 7px; border: 1px solid var(--line); background: #0d1728; color: var(--dim); cursor: pointer; }
.hb.sel { color: #ccfbf1; background: #053b36; border-color: #14b8a666; }
.pickrow { display: flex; align-items: center; gap: 10px; width: 100%; text-align: left; background: var(--card); color: var(--txt); border: 1px solid var(--line); border-radius: 12px; padding: 9px 10px; margin-bottom: 6px; cursor: pointer; }
.pickrow.sel { border-color: var(--acc); background: #0a2a2a; }
.clsout { background: #0d1728; border: 1px solid var(--line); border-radius: 12px; padding: 10px; margin-top: 6px; }
.verdict { margin-top: 6px; font-size: 12px; font-weight: 700; padding: 6px 8px; border-radius: 8px; }
.verdict.ok { color: #a7f3d0; background: #053b36; border: 1px solid #10b98155; }
.verdict.bad { color: #fecaca; background: #3b0a0a; border: 1px solid #ef444455; }
.tick { color: var(--ok); font-weight: 800; } .cross { color: var(--bad); font-weight: 800; }
.presets { margin-top: 2px; }

/* docs */
.tblwrap { overflow-x: auto; border: 1px solid var(--line); border-radius: 12px; background: #0d1728; }
.tbl { width: 100%; border-collapse: collapse; font-size: 11px; }
.tbl th { text-align: left; padding: 7px 8px; color: var(--mut); font-weight: 700; border-bottom: 1px solid var(--line); position: sticky; top: 0; background: #0d1728; }
.tbl td { padding: 5px 8px; border-bottom: 1px solid #14203a; }
.code { font-family: var(--mono); font-size: 11.5px; color: #a5f3fc; background: #0d1728; border: 1px solid var(--line); border-radius: 11px; padding: 10px; white-space: pre-wrap; line-height: 1.55; }

/* toast + dialog */
.toast { position: absolute; left: 12px; right: 12px; bottom: 64px; z-index: 30; display: flex; align-items: center; gap: 10px; background: #0f2233; border: 1px solid #14b8a666; border-radius: 12px; padding: 10px 12px; font-size: 12.5px; box-shadow: 0 12px 30px rgba(0, 0, 0, .55); }
.toast span { flex: 1 1 auto; }
.toast-undo { background: #14b8a6; color: #04211f; border: 0; border-radius: 8px; font-weight: 800; font-size: 11px; padding: 6px 9px; cursor: pointer; }
.toast-x { background: none; border: 0; color: var(--dim); font-size: 18px; cursor: pointer; line-height: 1; }
.dialog { position: absolute; left: 18px; right: 18px; top: 50%; transform: translateY(-50%); z-index: 31; background: #101c30; border: 1px solid var(--line); border-radius: 16px; padding: 16px; box-shadow: 0 30px 70px rgba(0, 0, 0, .7); }
.dialog p { margin: 0 0 14px; font-size: 13.5px; line-height: 1.5; }
.dialog-btns { display: flex; gap: 8px; justify-content: flex-end; }


/* round 5 — NetGuard parity: defaults card, tiles, log, matrix, domain rules */
.badge.def { color: #c7d2fe; border-color: #6366f166; background: #1e1b4b; }
.badge.uid { color: #fbcfe8; border-color: #db277766; background: #500724; }
.card.defaults { border-color: #6366f166; }
.card.defaults .actrow.sm { padding: 7px 0; border-bottom: 1px solid #17243a; }
.card.defaults .actrow.sm:last-of-type { border-bottom: 0; }
.tiles { display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; }
.tile { display: flex; flex-direction: column; align-items: center; gap: 3px; background: var(--card); border: 1px solid var(--line); border-radius: 12px; padding: 9px 4px; color: var(--mut); font-size: 10.5px; cursor: pointer; }
.tile-ico { font-size: 15px; color: var(--dim); }
.tile.on { border-color: #14b8a666; background: #042f2e; color: #99f6e4; }
.tile.on .tile-ico { color: var(--acc); }
.seg { display: flex; gap: 4px; background: #0d1728; border: 1px solid var(--line); border-radius: 11px; padding: 3px; margin: 6px 0 8px; }
.segbtn { flex: 1 1 0; background: none; border: 0; color: var(--mut); font-size: 12.5px; padding: 7px 4px; border-radius: 8px; cursor: pointer; }
.segbtn.sel { background: #053b36; color: #ccfbf1; font-weight: 700; }
.logsw { display: flex; flex-direction: column; }
.logsum { margin: 4px 2px 8px; }
.lrow { display: flex; align-items: center; gap: 9px; width: 100%; text-align: left; background: var(--card); border: 1px solid var(--line); border-radius: 12px; padding: 9px 10px; margin-bottom: 6px; color: var(--txt); cursor: pointer; }
.lrow.static { cursor: default; }
.lrow.blk { border-color: #ef444444; }
.lrow.ok { border-color: #10b98133; }
.lico { flex: 0 0 auto; width: 26px; height: 26px; border-radius: 8px; border: 1px solid; display: flex; align-items: center; justify-content: center; font-size: 10px; font-weight: 800; }
.lmid { flex: 1 1 auto; min-width: 0; display: flex; flex-direction: column; gap: 2px; }
.lmid b { font-size: 12.5px; word-break: break-all; }
.lmid i { font-style: normal; font-size: 10.5px; color: var(--mut); }
.lright { flex: 0 0 auto; display: flex; flex-direction: column; align-items: flex-end; gap: 3px; }
.lright em { font-style: normal; font-size: 10px; color: var(--dim); }
.ta { width: 100%; resize: vertical; min-height: 92px; line-height: 1.45; margin: 4px 0 6px; }
.sheet.small { top: 34%; }
.matrix { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin: 4px 0 8px; }
.mcell { display: flex; flex-direction: column; align-items: flex-start; gap: 2px; background: var(--card); border: 1px solid var(--line); border-radius: 11px; padding: 8px 9px; cursor: pointer; color: var(--txt); text-align: left; }
.mcell b { font-size: 11.5px; font-weight: 700; }
.mcell span { font-size: 11px; font-weight: 800; }
.mcell i { font-style: normal; font-family: var(--mono); font-size: 9px; color: var(--dim); }
.mcell.ok { border-color: #10b98144; } .mcell.ok span { color: #86efac; }
.mcell.bad { border-color: #ef444455; } .mcell.bad span { color: #fca5a5; }
.uidhint { border-color: #db277766; }
.warn-txt { color: #fca5a5; }

/* ---------------- Round 6: VPN switch, anti-kick, anti-push, Stream Hold Mode ---------------- */
.topright { display: flex; align-items: center; gap: 5px; flex-wrap: nowrap; justify-content: flex-end; min-width: 0; }
.top .ttl { white-space: nowrap; }
.top .vpn-pill { padding: 6px 8px; font-size: 10.5px; }
.top .master-pill { padding: 6px 8px; font-size: 11px; gap: 4px; }
.vpn-pill { display: inline-flex; align-items: center; gap: 5px; padding: 7px 9px; border-radius: 999px; border: 1px solid var(--line); background: #0f1a2e; color: var(--txt); font-size: 11px; font-weight: 700; cursor: pointer; white-space: nowrap; }
.vpn-pill .dot { width: 7px; height: 7px; border-radius: 50%; background: var(--dim); }
.vpn-pill.on { border-color: #14b8a666; color: #99f6e4; background: #053b36; }
.vpn-pill.on .dot { background: var(--ok); box-shadow: 0 0 8px #34d39999; }
.vpn-pill.off { border-color: #ef444455; color: #fecaca; background: #450a0a; }
.vpn-pill.off .dot { background: var(--bad); }
.vpn-pill.mid { border-color: #f59e0b55; color: #fde68a; background: #422006; }
.vpn-pill.mid .dot { background: var(--warn); }
.card.vpn.up { border-color: #14b8a655; }
.card.vpn.down { border-color: #ef444466; background: #1a0d10; }
.vpn .big.bad { color: var(--bad); }
.banner { font-size: 11.5px; line-height: 1.4; border-radius: 10px; padding: 8px 10px; margin: 8px 0 0; border: 1px solid; }
.banner.bad { color: #fecaca; background: #450a0a; border-color: #ef444466; }
.banner.info { color: #bae6fd; background: #082f49; border-color: #0ea5e955; }
.vpnbtns { margin-top: 9px; }
.card.ctrl { border-color: var(--line); }
.card.ctrl.ok { border-color: #14b8a655; }
.card.ctrl.warn { border-color: #f59e0b55; }
.card.ctrl.bad { border-color: #ef444466; }
.card.ctrl.held { border-color: #a78bfa; background: linear-gradient(140deg, #1b1240, #111a2c); box-shadow: 0 0 0 1px #a78bfa33; }
.card.ctrl .actrow.sm { padding: 7px 0; border-bottom: 1px solid #17243a; }
.card.ctrl .actrow.sm:last-of-type { border-bottom: 0; }
.gaplist { margin: 6px 0 4px; padding-left: 16px; font-size: 11.5px; color: #fde68a; line-height: 1.45; }
.coverage { display: grid; grid-template-columns: repeat(5, 1fr); gap: 5px; margin: 8px 0 4px; }
.cov { background: #0b1526; border: 1px solid var(--line); border-radius: 10px; padding: 6px 2px; text-align: center; }
.cov b { display: block; font-size: 15px; color: #99f6e4; font-variant-numeric: tabular-nums; }
.cov span { display: block; font-size: 9px; color: var(--dim); line-height: 1.2; }
.sec-t.flush { margin: 8px 0 4px; }
.pinlist { margin: 8px 0 2px; }
.pinrow { display: flex; align-items: center; gap: 8px; padding: 6px 0; border-bottom: 1px solid #17243a; font-size: 11.5px; }
.pinrow:last-child { border-bottom: 0; }
.pinrow .mono { color: #7dd3fc; font-size: 11px; white-space: nowrap; }
.pinrow b { display: block; font-size: 12px; }
.pinrow i { display: block; font-style: normal; color: var(--dim); font-size: 10.5px; }
.antirules { display: block; margin-top: 8px; line-height: 1.5; word-break: break-word; }
.streamcard.hold { border-color: #0ea5e955; background: linear-gradient(135deg, #0b2233, #121a2e 70%); }
.streamcard.hold.on { border-color: #38bdf8; box-shadow: 0 0 0 1px #38bdf866, 0 0 24px #0ea5e933; }
.prof { display: grid; grid-template-columns: repeat(3, 1fr); gap: 5px; margin: 8px 0 2px; }
.profrow { background: #0b1526; border: 1px solid var(--line); border-radius: 10px; padding: 7px 6px; text-align: left; color: var(--mut); cursor: pointer; }
.profrow b { display: block; font-size: 11px; color: var(--txt); }
.profrow span { display: block; font-size: 9.5px; color: var(--dim); line-height: 1.25; margin-top: 1px; }
.profrow.on { border-color: #14b8a666; background: #042f2e; }
.profrow.on b { color: #99f6e4; }
.profrow.on span { color: #5eead4; }
@media (max-width: 380px) { .coverage { grid-template-columns: repeat(3, 1fr); } .prof { grid-template-columns: repeat(2, 1fr); } }
```

### `src/data.js`

```js
/* NetFVP Super — reference build (v2 prototype)
 * data.js : the single source of truth, mirroring the Kotlin kit:
 *   feature/apps/AppActionCatalog.kt, feature/network/NetworkCatalog.kt,
 *   feature/isolation/IsolationWifiPolicy.kt, feature/permissions/PermissionManagerModel.kt,
 *   feature/stream/StreamSafeMode.kt
 */
(function () {
  'use strict';

  // ---------------------------------------------------------------- app actions (60)
  // [id, entityColumn, label, group, polarity, defaultRaw, danger(0/1/2), compact, help]
  const RAW = [
    ['wifi', 'allowWifi', 'Wi-Fi', 'NETWORK', 'A', 1, 0, 1, 'App may use Wi-Fi.'],
    ['sim1', 'allowSim1', 'SIM 1', 'NETWORK', 'A', 1, 0, 1, 'App may use mobile data on SIM 1.'],
    ['sim2', 'allowSim2', 'SIM 2 / eSIM', 'NETWORK', 'A', 1, 0, 1, 'App may use mobile data on SIM 2 or eSIM.'],
    ['gen_2g', 'allow2G', '2G', 'NETWORK', 'A', 0, 0, 0, 'Allow the app on 2G (GPRS/EDGE/CDMA/GSM).'],
    ['gen_3g', 'allow3G', '3G', 'NETWORK', 'A', 1, 0, 0, 'Allow on 3G / HSDPA / HSPA+.'],
    ['gen_4g', 'allow4G', '4G LTE', 'NETWORK', 'A', 1, 0, 0, 'Allow on LTE and LTE-CA (carrier aggregation).'],
    ['gen_5g', 'allow5G', '5G NR', 'NETWORK', 'A', 1, 0, 0, 'Allow on 5G New Radio.'],
    ['roaming', 'allowRoaming', 'Roaming', 'NETWORK', 'A', 0, 0, 0, 'Allow while roaming.'],
    ['other_net', 'allowOtherNetwork', 'Ethernet / other', 'NETWORK', 'A', 1, 0, 0, 'Ethernet, USB-LAN, Bluetooth tethering, satellite, unknown transports.'],
    ['lan', 'allowLanNearby', 'LAN & nearby', 'NETWORK', 'A', 0, 0, 0, 'Private LAN ranges, mDNS, SSDP, cast, device discovery.'],
    ['follow_global', 'followGlobalMode', 'Follow global network mode', 'NETWORK', 'A', 1, 0, 0, 'Global mode (Wi-Fi only / SIM 1 only / ...) also applies to this app.'],
    ['foreground', 'allowForeground', 'Foreground', 'LIFECYCLE', 'A', 1, 0, 1, 'App may connect while it is on screen.'],
    ['background', 'allowBackground', 'Background', 'LIFECYCLE', 'A', 1, 0, 1, 'App may connect while it is not on screen.'],
    ['screen_off', 'allowScreenOff', 'Screen off', 'LIFECYCLE', 'A', 0, 0, 1, 'App may connect while the screen is off.'],
    ['ads_allow', 'allowAdsOverride', 'Allow ads & trackers', 'CONTENT', 'A', 0, 0, 1, 'Per-app override: let ads/trackers through for this app.'],
    ['ads_block', 'blockAdsPerApp', 'Strip ads (engine)', 'CONTENT', 'B', 0, 0, 0, 'Enforce the ad/tracker blocklist for this app.'],
    ['trackers_fg', 'blockForegroundTrackers', 'Foreground trackers', 'CONTENT', 'B', 0, 0, 0, 'Block tracking domains while the app is open.'],
    ['trackers_bg', 'blockBackgroundTrackers', 'Background trackers', 'CONTENT', 'B', 1, 0, 0, 'Block tracking domains while the app is in the background.'],
    ['fingerprint', 'blockTelemetryFingerprinting', 'Telemetry & fingerprinting', 'CONTENT', 'B', 1, 0, 0, 'Block analytics / attribution / fingerprint replay endpoints.'],
    ['auto_update', 'blockAutoUpdateEndpoints', 'App self-updates', 'CONTENT', 'B', 0, 0, 0, 'Block OTA / update endpoints.'],
    ['ip_share', 'blockIpSharing', 'IP-sharing lookups', 'PRIVACY', 'B', 1, 0, 0, 'Block ipify / ipinfo style real-IP lookups.'],
    ['location', 'blockLocationSharing', 'Location lookups', 'PRIVACY', 'B', 1, 0, 0, 'Block geo-IP / IP-location endpoints.'],
    ['log_share', 'blockLogSharing', 'Crash / log sharing', 'PRIVACY', 'B', 1, 0, 0, 'Block crash reporters and log uploaders.'],
    ['no_log', 'noLogPolicy', 'No-log policy', 'PRIVACY', 'B', 1, 0, 0, 'Never persist connection logs for this app.'],
    ['push_fg', 'blockPushForeground', 'Push (foreground)', 'PUSH', 'B', 1, 0, 1, 'Block push signalling while the app is open.'],
    ['push_bg', 'blockPushBackground', 'Push (background)', 'PUSH', 'B', 0, 0, 0, 'Block push signalling in the background.'],
    ['push_inapp', 'blockPushInApp', 'Push (in-app)', 'PUSH', 'B', 1, 0, 0, 'Block in-app push channels.'],
    ['overlay_trig', 'blockOverlayTriggers', 'Overlay triggers', 'PUSH', 'B', 1, 0, 0, 'Block server-driven overlay triggers.'],
    ['blur_overlay', 'blockBlurScreenOverlay', 'Blur / scrim overlays', 'PUSH', 'B', 1, 0, 0, 'Block blur / scrim / curtain overlay signalling.'],
    ['stream_safe', 'isLivestreamSafe', 'Stream-safe app', 'STREAMING', 'A', 0, 0, 1, 'Marks the app stream-safe: background hold + anti-cut heuristics.'],
    ['stream_hold', 'streamHoldEnabled', 'Hold stream', 'STREAMING', 'A', 0, 0, 1, 'Ignore global kills, night guard and lockdown while the stream is alive.'],
    ['stream_media_only', 'streamMediaOnlyMode', 'Media-only mode', 'STREAMING', 'B', 0, 0, 0, 'Allow only media/CDN flows; block the rest of the app traffic.'],
    ['stream_pin', 'streamDisablePinLockTrigger', 'Block PIN / lock triggers', 'STREAMING', 'B', 0, 0, 1, 'Block the endpoints that make the app demand a PIN / re-login mid-stream.'],
    ['stream_cut', 'streamBlockServerCutSignals', 'Block server cut signals', 'STREAMING', 'B', 0, 0, 1, 'Block the stop-watching / verify / kicked control endpoints.'],
    ['stream_overlay', 'streamBlockOverlayEnabled', 'Block in-stream overlays', 'STREAMING', 'B', 0, 0, 1, 'Block the overlay / popup config endpoints used mid-stream.'],
    ['apply_rules', 'applyRules', 'Firewall rules ON', 'ISOLATION', 'A', 0, 0, 1, 'Off = this app bypasses every per-app rule (master switch for the app).'],
    ['ld_bypass', 'bypassLockdown', 'Bypass lockdown', 'ISOLATION', 'A', 0, 0, 1, 'App stays allowed in Lockdown / essential-only mode.'],
    ['ld_fg', 'lockdownAllowForeground', 'Lockdown: foreground', 'ISOLATION', 'A', 0, 0, 0, 'Allowed in lockdown while on screen.'],
    ['ld_bg', 'lockdownAllowBackground', 'Lockdown: background', 'ISOLATION', 'A', 0, 0, 0, 'Allowed in lockdown while in background.'],
    ['ld_essential', 'lockdownEssentialOnly', 'Lockdown: essential-only', 'ISOLATION', 'A', 0, 0, 0, 'Only essential endpoints (auth, push, ...) are allowed in lockdown.'],
    ['app_lock', 'isAppLocked', 'App lock', 'APP', 'A', 0, 0, 1, 'Require NetFVP PIN/biometric before the app opens. Needs the F-02 fix (see docs).'],
    ['payment', 'isPaymentApp', 'Payment app shield', 'APP', 'A', 0, 0, 1, 'Seals the app in background/screen-off and blocks screen capture.'],
    ['gms', 'blockGooglePlayServices', 'Block Google Play Services', 'SYSTEM', 'B', 0, 1, 1, 'Blocks GMS/FCM/Google APIs for this app (may break sign-in, maps, push).'],
    ['other_vpn', 'blockOtherVpnAccess', 'Block other VPNs', 'SYSTEM', 'B', 1, 0, 1, 'Blocks IPsec / WireGuard / OpenVPN ports and other-VPN domains.'],
    ['raw_ip', 'blockDirectRawIp', 'Block direct raw IP', 'SYSTEM', 'B', 1, 0, 1, 'Block flows that go straight to an IP with no DNS name.'],
    ['short_conn', 'blockShortConnections', 'Block short connections', 'SYSTEM', 'B', 1, 0, 1, 'Block very short, beacon-like TCP flows.'],
    ['write_settings', 'blockWriteSettings', 'Block Write-Settings abuse', 'SYSTEM', 'B', 1, 0, 1, 'Block endpoints used for WRITE_SETTINGS / permission escalation.'],
    ['ipc', 'blockOtherAppAccess', 'Block inter-app / IPC', 'SYSTEM', 'B', 1, 0, 1, 'Block IPC / loopback / other-app access endpoints.'],
    ['cleartext', 'blockCleartextHttpPerApp', 'Block cleartext HTTP', 'SYSTEM', 'B', 1, 1, 1, 'Block plain HTTP (port 80).'],
    ['quic', 'blockQuicPerApp', 'Block QUIC (UDP/443)', 'SYSTEM', 'B', 1, 1, 1, 'Block QUIC so TLS SNI inspection works.'],
    ['webrtc', 'blockWebRtcStunTurn', 'Block STUN/TURN', 'SYSTEM', 'B', 1, 0, 1, 'Block WebRTC STUN/TURN leaks.'],
    ['smtp', 'blockSmtpMailRelay', 'Block SMTP relay', 'SYSTEM', 'B', 1, 0, 1, 'Block mail-submission ports.'],
    ['remote_p2p', 'blockRemoteDesktopP2p', 'Block remote desktop / P2P', 'SYSTEM', 'B', 1, 0, 1, 'Block SSH, RDP, VNC, TeamViewer-style flows.'],
    ['cloud_exfil', 'blockCloudStorageExfil', 'Block cloud storage exfil', 'SYSTEM', 'B', 1, 0, 1, 'Block cloud upload / exfil endpoints.'],
    ['in_data', 'blockIncomingData', 'Block incoming data', 'SYSTEM', 'B', 0, 1, 1, 'Drop inbound flows for this app.'],
    ['out_data', 'blockOutgoingData', 'Block outgoing data', 'SYSTEM', 'B', 0, 2, 1, 'Drop outbound flows (app is receive-only).'],
    ['kill_switch', 'perAppKillSwitch', 'Per-app kill switch', 'SYSTEM', 'B', 0, 2, 1, 'If the VPN drops, this app gets no network at all.'],
    ['route_vpn', 'routeThroughVpn', 'Route through upstream proxy', 'SYSTEM', 'A', 0, 0, 1, 'Send this app through the configured SOCKS5 / Tor chain.'],
    ['anti_kick', 'antiKickEnabled', 'Anti-kick watchdog', 'SYSTEM', 'B', 1, 0, 1, 'Reconnect + alert when another VPN/OS tries to revoke the tunnel.'],
    ['anti_block', 'antiBlockEnabled', 'Anti-block heuristics', 'SYSTEM', 'B', 1, 0, 1, 'Keep allow-lists ahead of block-lists so the app is not blackholed.'],
  ];

  const ACTIONS = RAW.map(function (r) {
    return { id: r[0], flag: r[1], label: r[2], group: r[3], pol: r[4], def: !!r[5], danger: r[6], compact: !!r[7], help: r[8] };
  });
  const BY_ID = {};
  ACTIONS.forEach(function (a) { BY_ID[a.id] = a; });

  const GROUPS = [
    ['NETWORK', 'Network access'],
    ['LIFECYCLE', 'Lifecycle'],
    ['CONTENT', 'Ads, trackers & telemetry'],
    ['PRIVACY', 'Privacy & identity'],
    ['PUSH', 'Push, prompts & overlays'],
    ['STREAMING', 'Stream protection'],
    ['ISOLATION', 'Isolation & lockdown'],
    ['SYSTEM', 'Advanced (raw sockets, IPC, ports)'],
    ['APP', 'App-level'],
  ];

  const NAV_ACTIONS = [
    { id: 'nav_permissions', label: 'Permissions & audit' },
    { id: 'nav_connections', label: 'Connections (live flows)' },
    { id: 'nav_isolation_box', label: 'Put in Isolation Box' },
    { id: 'nav_isolation_wifi', label: 'Isolation Box Wi-Fi...' },
    { id: 'nav_stream_mode', label: 'Start Stream Mode for this app' },
    { id: 'nav_rules_sheet', label: 'Open full rules sheet' },
    { id: 'reset_app', label: 'Reset this app to defaults' },
    { id: 'copy_adb', label: 'Copy ADB permission script' },
    { id: 'view_logs', label: 'Blocked flow log' },
  ];

  function defaultValues() {
    const v = {};
    ACTIONS.forEach(function (a) { v[a.flag] = a.def; });
    return v;
  }

  function stateLabel(action, raw) {
    const on = raw;
    if (action.pol === 'A') return on ? 'Allowed' : 'Blocked';
    return on ? 'Blocked' : 'Allowed';
  }

  // ---------------------------------------------------------------- network catalog
  // kind: T transport, G generation, S sim, C condition, M master
  const NET = [
    // id, kind, label, short, desc, globalKey, appFlag, opts
    ['wifi', 'T', 'Wi-Fi', 'Wi-Fi', 'Wi-Fi (all SSIDs). Open/public Wi-Fi has its own switch below.', 'lockWifiGlobal', 'allowWifi', {}],
    ['cellular', 'T', 'Mobile data (all SIMs)', 'Mobile', 'Every SIM and eSIM, all generations.', 'lockAllMobileData', null, {}],
    ['ethernet', 'T', 'Ethernet / USB-C LAN', 'Ethernet', 'Docks, USB-C LAN, TV boxes.', 'lockEthernetGlobal', 'allowOtherNetwork', { isNew: true }],
    ['bluetooth', 'T', 'Bluetooth tethering', 'BT', 'PAN tethering from a phone or laptop.', 'lockBluetoothTetherGlobal', 'allowOtherNetwork', { isNew: true, api: 26 }],
    ['usb', 'T', 'USB tethering', 'USB', 'RNDIS / USB tethering.', 'lockUsbTetherGlobal', 'allowOtherNetwork', { isNew: true }],
    ['satellite', 'T', 'Satellite (NTN)', 'Satellite', 'Satellite messaging / data.', 'lockSatelliteGlobal', 'allowOtherNetwork', { isNew: true, api: 35 }],
    ['aware', 'T', 'Wi-Fi Aware & low-power LAN', 'Aware', 'Wi-Fi Aware, LoWPAN, Thread (IoT / smart-home).', 'lockLowPanThreadGlobal', 'allowLanNearby', { isNew: true, api: 26 }],
    ['other', 'T', 'Other / unknown transport', 'Other', 'Anything the OS reports that is not listed above.', 'lockOtherNetworkGlobal', 'allowOtherNetwork', {}],
    ['gen_2g', 'G', '2G', '2G', 'GPRS / EDGE / CDMA / 1xRTT / GSM / iDEN — the Stingray generation.', 'block2gDowngradeGlobal', 'allow2G', {}],
    ['gen_3g', 'G', '3G', '3G', 'UMTS / HSDPA / HSUPA / HSPA / EVDO / TD-SCDMA.', 'lockGen3gGlobal', 'allow3G', { isNew: true }],
    ['gen_4g', 'G', '4G LTE', '4G', 'LTE and LTE-CA (carrier aggregation, type 19).', 'lockGen4gGlobal', 'allow4G', { isNew: true }],
    ['gen_5g', 'G', '5G NR', '5G', 'New Radio (type 20).', 'lockGen5gGlobal', 'allow5G', { isNew: true }],
    ['gen_unknown', 'G', 'Unknown generation', '?', 'Generation could not be read (no READ_PHONE_STATE, IWLAN, or a new type). Blocked when any generation is restricted.', 'lockGenUnknownGlobal', null, { isNew: true }],
    ['sim1', 'S', 'SIM 1', 'SIM 1', 'Physical SIM in slot 1.', 'lockSim1Global', 'allowSim1', {}],
    ['sim2', 'S', 'SIM 2 / eSIM', 'SIM 2', 'Second slot: physical SIM 2 or the active eSIM profile.', 'lockSim2Global', 'allowSim2', {}],
    ['sim_unknown', 'S', 'Unknown SIM (no phone permission)', 'SIM ?', 'Without READ_PHONE_STATE the SIM is unknown: per-SIM rules are skipped today; after the patch it is blocked while either SIM is locked.', null, null, { state: true }],
    ['roaming', 'C', 'Roaming', 'Roam', 'Data while roaming (NET_CAPABILITY_NOT_ROAMING absent).', 'lockRoamingGlobal', 'allowRoaming', { isNew: true }],
    ['metered', 'C', 'Metered / hotspot data', 'Metered', 'Charged-by-the-byte networks. Collected today but never enforced.', 'blockMeteredGlobal', null, { isNew: true }],
    ['open_wifi', 'C', 'Open / unsecured Wi-Fi', 'Open Wi-Fi', 'No WPA/WPA2/WPA3. Collected today but never enforced per app.', 'blockOpenWifiGlobal', null, { isNew: true }],
    ['captive_portal', 'C', 'Captive portal login allowed', 'Portal', 'Lets the portal sign-in page through while everything else stays sealed.', 'allowCaptivePortalLogin', null, { state: true }],
    ['other_vpn', 'C', 'Block other VPNs / proxies', 'Other VPN', 'IPsec, WireGuard, OpenVPN, Shadowsocks, Tor-style egress.', 'blockOtherVpnsGlobal', 'blockOtherVpnAccess', { invert: true }],

    // ---- kind P: protocols & unsecured ports. prot = true means the switch ON == BLOCKED.
    ['p_http', 'P', 'Block plain HTTP (port 80)', 'HTTP 80', 'Drops unencrypted HTTP so apps fall back to HTTPS. Real pref today: the only protocol switch with a visible screen switch (Simple Rules → "Block Plaintext HTTP (Port 80)").', 'blockPlaintextHttp', 'blockCleartextHttpPerApp', { prot: true, exists: true }],
    ['p_https', 'P', 'HTTPS / TLS (port 443) — allowed', 'HTTPS', 'Not blocked: HTTPS is the encrypted path. Blocking it means cutting the app off the web entirely (use "Block outgoing data"). The tunnel sees the SNI hostname, never the URL path or body.', null, null, { prot: true, state: true }],
    ['p_quic', 'P', 'Block QUIC (UDP 443)', 'QUIC', 'Forces browsers and apps back to TCP TLS 443 so SNI/domain rules can match. Global pref exists but has no toggle on any screen (only Setup Advisor → "Seal Leaks"); the per-app switch is in the app audit tab.', 'blockQuicUdp443', 'blockQuicPerApp', { prot: true, exists: true }],
    ['p_ftp', 'P', 'Block FTP (port 21 + passive data ports)', 'FTP 21', 'FTP is clear-text: username, password, file names and bytes are readable on the wire. Port 21 is NOT in DANGEROUS_PORTS today — nothing in the shipped APK blocks it.', 'blockFtpProtocolGlobal', 'blockFtpPerApp', { prot: true }],
    ['p_tftp', 'P', 'Block TFTP (UDP 69)', 'TFTP', 'Unauthenticated UDP file transfer used by router/IoT firmware and some exfil tools.', 'blockTftpGlobal', null, { prot: true }],
    ['p_telnet', 'P', 'Block Telnet (port 23)', 'Telnet 23', 'Telnet sends passwords in the clear. Covered today only indirectly: dangerous ports (23) and per-app "Block remote desktop / P2P".', 'blockTelnetGlobal', 'blockRemoteDesktopP2p', { prot: true }],
    ['p_mail', 'P', 'Block plain mail (SMTP 25/2525, IMAP 143, POP3 110)', 'Plain mail', 'Unencrypted mail submission and retrieval. Per-app SMTP is covered today (25/465/587/2525); IMAP 143 / POP3 110 are not covered by anything.', 'blockPlainMailGlobal', 'blockSmtpMailRelay', { prot: true }],
    ['p_private', 'P', 'Block lateral-admin ports (SMB 445, RDP 3389, VNC 5900, SSH 22, ADB 5555)', 'SMB/RDP', 'DANGEROUS_PORTS {23,135,445,3389,5900} and REMOTE_P2P_PORTS {22,23,445,3389,5555,5900-5902,6881-6889}. Pref exists but no screen toggle: only the Security warning "Dangerous Port Blocker is OFF → Turn it back ON".', 'blockDangerousPorts', 'blockRemoteDesktopP2p', { prot: true, exists: true }],
    ['p_dns53', 'P', 'Block plain DNS (UDP/TCP 53) & DNS bypass ports', 'DNS 53', 'Stops apps resolving in the clear or on non-standard resolver ports. Pref exists, no screen toggle today.', 'blockDnsBypassPorts', null, { prot: true, exists: true }],
    ['p_doh', 'P', 'Block DoH canary & DoT bypass (port 853)', 'DoT 853', 'Closes the encrypted-DNS side doors so every lookup goes through the NetFVP resolver. Pref exists, no screen toggle today.', 'blockDohCanaryAndResolvers', null, { prot: true, exists: true }],
    ['p_stun', 'P', 'Block STUN/TURN (3478, 3479, 5349, 19302-19309)', 'STUN/TURN', 'Stops WebRTC/STUN real-IP discovery. Per-app switch is in the app sheet; global pref exists without a screen toggle.', 'blockStunWebRtcLeaks', 'blockWebRtcStunTurn', { prot: true, exists: true }],
    ['p_c2', 'P', 'Block C2 / abuse ports', 'C2 ports', 'Cloud-C2 and botnet command ports the engine already knows. Pref exists, no screen toggle today.', 'blockCloudC2Abuse', null, { prot: true, exists: true }],
    ['p_tls_old', 'P', 'Reject old TLS (1.0/1.1) & bad certificates', 'TLS policy', 'Honest limit: a no-root VPN cannot read the TLS version or the certificate without becoming a MITM (which breaks certificate pinning). Warn only; enforce in each app network-security-config or a modern browser.', 'tlsMinVersion', null, { prot: true, state: true }],
  ];

  const NET_CATS = NET.map(function (r) {
    return {
      id: r[0], kind: r[1], label: r[2], short: r[3], desc: r[4], globalKey: r[5], appFlag: r[6],
      isNew: !!(r[7] && r[7].isNew), api: (r[7] && r[7].api) || 0, state: !!(r[7] && r[7].state),
      invert: !!(r[7] && r[7].invert), prot: !!(r[7] && r[7].prot), exists: !!(r[7] && r[7].exists),
    };
  });
  const NET_BY_ID = {};
  NET_CATS.forEach(function (c) { NET_BY_ID[c.id] = c; });
  const NET_GROUPS = [
    { id: 'transports', title: 'Connection types', sub: 'What kind of link the phone is using' },
    { id: 'generations', title: 'Mobile generation', sub: '2G / 3G / 4G / 5G / unknown' },
    { id: 'sims', title: 'SIM slots', sub: 'SIM 1, SIM 2 / eSIM, unknown' },
    { id: 'conditions', title: 'Conditions', sub: 'Roaming, metered, open Wi-Fi, portal, other VPNs' },
    { id: 'protocols', title: 'Protocols & unsecured ports', sub: 'HTTP / HTTPS / QUIC / FTP / Telnet / mail / DNS / STUN — switch ON = blocked' },
  ];
  const KIND_TO_GROUP = { T: 'transports', G: 'generations', S: 'sims', C: 'conditions', P: 'protocols' };
  // categories the master switch drives (excludes state rows, invert rows and protocol/protection rows)
  const NET_SWITCHABLE = NET_CATS.filter(function (c) { return !c.state && !c.invert && !c.prot; });

  function netDefaults() {
    const v = {
      wifi: true, cellular: true, ethernet: true, bluetooth: true, usb: true, satellite: true, aware: true, other: true,
      gen_2g: false, gen_3g: true, gen_4g: true, gen_5g: true, gen_unknown: false, sim1: true, sim2: true,
      roaming: false, metered: true, open_wifi: false,
      // protection rows: true = blocking armed
      p_http: true, p_quic: true, p_ftp: true, p_tftp: true, p_telnet: true, p_mail: true,
      p_private: true, p_dns53: true, p_doh: true, p_stun: true, p_c2: true,
    };
    return v;
  }

  // "Where is protocol / port blocking today?" — the direct answer, one row per protocol family.
  // status: LIVE (screen switch exists) · PARTIAL (only per-app or only via a warning one-tap) · PREF (pref exists, no screen switch) · MISSING (nothing blocks it) · BY DESIGN (encrypted path, not blocked)
  const PROTO_WHERE = [
    ['HTTP (cleartext)', '80', 'blockPlaintextHttp · blockCleartextHttpPerApp', 'Simple Rules → "Block Plaintext HTTP (Port 80)" · app sheet → Advanced → "Block cleartext HTTP"', 'LIVE'],
    ['HTTPS (TLS)', '443', '— (allowed)', 'Nothing to switch: it is the encrypted path. To cut the app off the web use "Block outgoing data".', 'BY DESIGN'],
    ['QUIC', 'UDP 443', 'blockQuicUdp443 · blockQuicPerApp', 'App audit tab → "Block QUIC / UDP 443"; global pref only via Setup Advisor → "Seal Leaks"', 'PARTIAL'],
    ['FTP', '21 (+ passive data)', '— (does not exist)', 'Nothing blocks port 21 in the shipped APK.', 'MISSING'],
    ['TFTP', 'UDP 69', '— (does not exist)', 'Nothing blocks UDP 69.', 'MISSING'],
    ['Telnet', '23', 'blockDangerousPorts · blockRemoteDesktopP2p', 'No screen switch; only Security warning "Dangerous Port Blocker is OFF" one-tap', 'PARTIAL'],
    ['SMB / RDP / VNC / SSH / ADB', '445 · 3389 · 5900 · 22 · 5555', 'blockDangerousPorts · blockRemoteDesktopP2p', 'No screen switch; the same Security warning one-tap. Per-app switch exists in the app audit tab.', 'PARTIAL'],
    ['Mail (plain)', 'SMTP 25/2525 · IMAP 143 · POP3 110', 'blockSmtpMailRelay (per-app, 25/465/587/2525)', 'App audit tab → "Block SMTP relay". IMAP 143 / POP3 110 are blocked by nothing.', 'PARTIAL'],
    ['DNS (plain / bypass)', '53 · 5353', 'blockDnsBypassPorts', 'Pref only — no screen switch (also gated by allowPlaintextDnsFallback + strict zero-log).', 'PREF'],
    ['DoH canary / DoT bypass', '443 · 853', 'blockDohCanaryAndResolvers', 'Pref only — no screen switch.', 'PREF'],
    ['STUN / TURN', '3478 · 3479 · 5349 · 19302-19309', 'blockStunWebRtcLeaks · blockWebRtcStunTurn', 'App audit tab → "Block STUN/TURN" (per-app); global pref has no switch.', 'PARTIAL'],
    ['C2 / abuse ports', 'engine list', 'blockCloudC2Abuse', 'Pref only — no screen switch.', 'PREF'],
    ['Isolation Box whole-app', 'all ports', 'isolationBlockCleartextQuicStun', 'Isolate → "Force Encrypted HTTPS/TLS & DoH" (blocks 80 + 53 + QUIC + STUN for boxed apps)', 'LIVE'],
    ['Old TLS 1.0/1.1 · bad certs', '443', '— (not possible without MITM)', 'Cannot be read by a no-root VPN; enforce in the app\'s network-security-config.', 'BY DESIGN'],
  ];
  function netMasterState(vals) {
    let on = 0;
    NET_SWITCHABLE.forEach(function (c) { if (vals[c.id] !== false) on++; });
    const total = NET_SWITCHABLE.length;
    return {
      on: on, total: total, allOn: on === total, allOff: on === 0, mixed: on > 0 && on < total,
      label: on === total ? 'All networks allowed' : (on === 0 ? 'All networks blocked' : on + ' of ' + total + ' categories allowed'),
    };
  }
  function netToggleMaster(vals) {
    const turnOn = !netMasterState(vals).allOn;
    const out = Object.assign({}, vals);
    NET_SWITCHABLE.forEach(function (c) { out[c.id] = turnOn; });
    return out;
  }
  function netSetMaster(turnOn) {
    const out = {};
    NET_SWITCHABLE.forEach(function (c) { out[c.id] = !!turnOn; });
    return out;
  }

  // ---------------------------------------------------------------- isolation
  const ISO_MODES = [
    { id: 'ALLOWLIST', label: 'Allow-list (default)', desc: 'Wi-Fi in the box only for apps you tick. Deny by default.' },
    { id: 'ALL_BLOCKED', label: 'Seal all Wi-Fi', desc: 'Wi-Fi is sealed for every app in the box (hostile / scanning apps).' },
    { id: 'INHERIT', label: 'Inherit app rule', desc: 'Box does not change Wi-Fi; the app own allowWifi applies (old behaviour).' },
  ];

  // ---------------------------------------------------------------- permissions
  const PERM_DOMAINS = [
    { id: 'CAMERA_MIC', label: 'Camera & Mic' },
    { id: 'LOCATION', label: 'Location' },
    { id: 'SMS_CALL_LOG', label: 'SMS & Call Logs' },
    { id: 'CONTACTS_PHONE', label: 'Contacts & Phone' },
    { id: 'STORAGE_MEDIA', label: 'Files & Media' },
    { id: 'SENSORS_NEARBY', label: 'Nearby & Sensors' },
    { id: 'SPECIAL_ELEVATED', label: 'Special Privileges' },
    { id: 'NETWORK_IDENTITY', label: 'Network & Identity' },
  ];
  const PERM_FILTERS = [
    { id: 'ALL', label: 'All' }, { id: 'CAMERA_MIC', label: 'Cam & Mic' }, { id: 'LOCATION', label: 'Location' },
    { id: 'SMS_CALL_LOG', label: 'SMS & Calls' }, { id: 'CONTACTS_PHONE', label: 'Contacts' }, { id: 'STORAGE_MEDIA', label: 'Files' },
    { id: 'SENSORS_NEARBY', label: 'Nearby' }, { id: 'SPECIAL_ELEVATED', label: 'Special' }, { id: 'NETWORK_IDENTITY', label: 'Network' },
    { id: 'CUT', label: 'Cut off' }, { id: 'DRIFT', label: 'OS drift' },
  ];
  const PERM_PRESETS = [
    { id: 'ALL_SENSITIVE', label: 'All sensitive', seal: false },
    { id: 'TRACKERS_LOC_OVERLAY', label: 'Location + overlay', seal: false },
    { id: 'PUSH_AND_BG', label: 'Push & background', seal: true },
    { id: 'FULL_LOCKDOWN', label: 'Full lockdown', seal: true },
  ];
  const PRESET_DOMAINS = {
    ALL_SENSITIVE: ['CAMERA_MIC', 'LOCATION', 'SMS_CALL_LOG', 'CONTACTS_PHONE', 'STORAGE_MEDIA', 'SENSORS_NEARBY', 'SPECIAL_ELEVATED'],
    TRACKERS_LOC_OVERLAY: ['LOCATION', 'SPECIAL_ELEVATED', 'SENSORS_NEARBY'],
    PUSH_AND_BG: ['SENSORS_NEARBY'],
    FULL_LOCKDOWN: ['CAMERA_MIC', 'LOCATION', 'SMS_CALL_LOG', 'CONTACTS_PHONE', 'STORAGE_MEDIA', 'SENSORS_NEARBY', 'SPECIAL_ELEVATED', 'NETWORK_IDENTITY'],
  };
  const READINESS = [
    { id: 'PHONE_STATE', label: 'Phone state', why: 'Without it the app cannot read the SIM slot or the 2G/3G/4G/5G generation, so per-SIM and per-generation rules are silently skipped.' },
    { id: 'NOTIFICATIONS', label: 'Notifications', why: 'Needed for the persistent VPN notification and for "this app was blocked" alerts.' },
    { id: 'USAGE_ACCESS', label: 'Usage access', why: 'Needed to know which app is in the foreground (background/foreground rules, App Lock).' },
    { id: 'BATTERY_UNRESTRICTED', label: 'Battery unrestricted', why: 'Without it Android may kill the tunnel when the screen is off.' },
  ];

  // ---------------------------------------------------------------- stream mode
  const SIGNALS = [
    { id: 'MEDIA_CDN', label: 'Media CDN', block: false, why: 'Segment, manifest and real-time media hosts.' },
    { id: 'MEDIA_CONTROL', label: 'Media control', block: false, why: 'Room/session join, heartbeat, seek, reconnect.' },
    { id: 'AUTH', label: 'Sign-in', block: false, why: 'Token refresh and account endpoints.' },
    { id: 'DRM_LICENSE', label: 'DRM licence', block: false, why: 'Widevine/PlayReady licence acquisition.' },
    { id: 'SESSION_CUT', label: 'Server cut / kick', block: true, why: 'Endpoints a server uses to stop a viewer: /kick, /terminate, room/close.' },
    { id: 'PIN_CHALLENGE', label: 'PIN / captcha / re-verify', block: true, why: 'Endpoints that make the app demand a PIN, OTP or captcha mid-stream.' },
    { id: 'OVERLAY_CONFIG', label: 'Overlay / popup config', block: true, why: 'Overlay-creative, banner, floating-ad, promo and announcement endpoints.' },
    { id: 'IN_APP_PROMPT', label: 'In-app prompts', block: true, why: 'Firebase In-App Messaging, Braze, CleverTap, MoEngage, Intercom.' },
    { id: 'PUSH_CONTROL', label: 'Push / notification channel', block: true, why: 'FCM/MTalk, vendor push, app-owned push sockets.' },
    { id: 'TELEMETRY', label: 'Telemetry / crash logs', block: true, why: 'Stats, log collectors, APM, crash SDKs.' },
    { id: 'TRACKING', label: 'Ads / attribution', block: true, why: 'Ad networks, attribution and analytics SDKs.' },
    { id: 'INTEGRITY_CHECK', label: 'Integrity / device attest', block: false, why: 'Play Integrity, device-fingerprint checks — blocking may force a re-login.' },
    { id: 'UNKNOWN', label: 'Unclassified', block: false, why: 'Everything else — left alone unless media-only mode is on.' },
  ];
  const SIGNAL_BY_ID = {};
  SIGNALS.forEach(function (s) { SIGNAL_BY_ID[s.id] = s; });

  const STREAM_PRESETS = [
    { id: 'STREAM_SAFE', label: 'STREAM_SAFE', desc: 'No popup / overlay / push / PIN / cut trigger. Media, auth, DRM, control alive.', mediaOnly: false, integrity: false },
    { id: 'STREAM_SAFE_KEEP_INTEGRITY', label: 'KEEP_INTEGRITY', desc: 'Same, but integrity/attestation calls are allowed (paid content).', mediaOnly: false, integrity: false },
    { id: 'STREAM_MEDIA_ONLY', label: 'MEDIA_ONLY', desc: 'Only media + auth + DRM + control survive. Chat / gifts / top-up break.', mediaOnly: true, integrity: false },
  ];

  const STREAM_REQS = [
    { id: 'VPN', title: 'VPN permission', api: 'VpnService.prepare()', why: 'Without the tunnel there is no packet-level blocking at all.', optional: false },
    { id: 'NOTIF', title: 'Notifications', api: 'POST_NOTIFICATIONS', why: 'The ongoing Stream Mode notification is how you end the mode in one tap.', optional: false },
    { id: 'DND', title: 'Do Not Disturb access', api: 'NotificationManager.isNotificationPolicyAccessGranted()', why: 'The only supported way for an app to silence heads-up notifications from other apps (push popups). One-time grant.', optional: true },
    { id: 'OVERLAY', title: 'Hide overlay windows', api: 'Window.setHideOverlayWindows(true) (API 31+)', why: 'Hides other apps overlay windows over NetFVP own windows. Cannot hide overlays over the stream app activity.', optional: true },
    { id: 'BATTERY', title: 'Ignore battery optimisation', api: 'REQUEST_IGNORE_BATTERY_OPTIMISATIONS', why: 'Otherwise Doze can freeze the tunnel while the screen is off and the stream stalls.', optional: false },
    { id: 'PHONE', title: 'Phone state', api: 'READ_PHONE_STATE', why: 'Needed to know the radio generation; without it the no-2G half of Stream Mode is inert.', optional: true },
  ];

  const STREAM_WARNINGS = [
    'A VPN cannot stop a popup or PIN dialog the app renders from data it already has (cached config, local timer). It stops the server calls that trigger them.',
    'Push that arrives through Google Play Services uses one shared connection; blocking it per app is impossible. Stream Mode turns on Do Not Disturb instead.',
    'A server-side ban/cut decided by the streaming backend cannot be blocked — only the client-side stop signal can.',
  ];

  // role-based classifier — port of feature/stream/StreamSafeMode.kt (StreamClassifier)
  const TEL_LABELS = ['statscollector', 'logservice', 'log-api', 'analytics', 'stats', 'report.', 'telemetry', 'beacon', 'metrics', 'weblogger', 'sdklog', 'crashlytics', 'sentry', 'bugsnag'];
  const MEDIA_HOSTS = ['sd-rtn.com', 'rtnsvc.', 'rtesvc.', 'agora.io', 'zegocloud', 'zego.im', 'trtc.', 'googlevideo', 'ytimg', 'ttvnw.net', 'fcdn', 'live-cdn', 'ktcdn', 'bdvcdn', 'akamaized', 'akamaihd', 'cloudfront', 'fastly', 'cdn77', 'bunnycdn', 'kwcdn', 'phncdn'];
  const MEDIA_PATHS = ['.m3u8', '.mpd', '.ts', '.m4s', '.flv', '/hls', '/dash', '/live/'];
  const AUTH_HOSTS = ['accounts.', 'auth.', 'login.', 'oauth', 'passport.', 'identitytoolkit', 'signin.'];
  const AUTH_PATHS = ['/login', '/token', '/oauth', '/refresh', '/signin'];
  const DRM_HOSTS = ['widevine', 'playready', 'fairplay', 'license.'];
  const DRM_PATHS = ['/license', '/drm'];
  const CUT_PATHS = ['/kick', '/cut', '/terminate', '/force-close', '/force_close', '/room/close', '/roomclose', '/session/end', '/ban', '/block-account', '/suspend'];
  const PIN_PATHS = ['/pin', '/pincode', '/passcode', '/verify-otp', '/otp', '/captcha', '/challenge', '/reverify', '/verify'];
  const PIN_HOSTS = ['captcha.', 'challenge.', 'verify.'];
  const PUSH_HOSTS = ['push.', 'mtalk.google', 'fcm.googleapis', 'jpush', 'getui', 'xmpush', 'push.heytap', 'push.vivo', 'onesignal', 'braze', 'pusher', 'ably', 'pushy'];
  const PROMPT_HOSTS = ['inappmessaging', 'in-app', 'braze', 'clevertap', 'moengage', 'intercom', 'appboy', 'iterable', 'airship', 'pendo', 'userpilot', 'walkme'];
  const OVERLAY_HOSTS = ['popup.', 'pop.', 'overlay.', 'banner.', 'float.', 'notice.', 'announce.', 'promo.', 'marquee.'];
  const OVERLAY_PATHS = ['/popup', '/overlay', '/banner', '/float', '/marquee', '/promo', '/announce', '/notice', '/adconfig', '/ads'];
  const INTEGRITY_HOSTS = ['integrity', 'attest', 'safetynet', 'playintegrity', 'devicecheck', 'risk.', 'antifraud'];
  const TEL_HOSTS = TEL_LABELS.concat(['log.', 'log-', 'appsflyer', 'adjust.com', 'amplitude', 'mixpanel', 'datadoghq', 'firebaselogging']);
  const TRACK_HOSTS = ['doubleclick', 'googlesyndication', 'adservice', 'adsystem', 'adnxs', 'taboola', 'outbrain', 'criteo', 'applovin', 'unityads', 'vungle', 'ironsrc', 'chartboost', 'mopub', 'inmobi'];
  const CONTROL_HOSTS = ['rtc.', 'rtm.', 'ws.', 'wss.'];
  const CONTROL_PATHS = ['/heartbeat', '/ping', '/join', '/room/enter', '/room/join', '/sync', '/reconnect'];

  function hasAny(s, arr) { for (let i = 0; i < arr.length; i++) if (s.indexOf(arr[i]) >= 0) return true; return false; }

  function classify(rawInput) {
    let s = (rawInput || '').trim().toLowerCase();
    if (!s) return { host: '', path: '', signal: 'UNKNOWN' };
    let host = s, path = '';
    const slash = s.indexOf('/');
    if (slash >= 0) { host = s.slice(0, slash); path = s.slice(slash); }
    host = host.replace(/^https?:\/\//, '').replace(/:\d+$/, '').replace(/\.$/, '');
    const telLike = hasAny(host, TEL_LABELS);
    let sig = 'UNKNOWN';
    if (!telLike && (hasAny(host, MEDIA_HOSTS) || hasAny(path, MEDIA_PATHS))) sig = 'MEDIA_CDN';
    else if (hasAny(host, AUTH_HOSTS) || hasAny(path, AUTH_PATHS)) sig = 'AUTH';
    else if (hasAny(host, DRM_HOSTS) || hasAny(path, DRM_PATHS)) sig = 'DRM_LICENSE';
    else if (hasAny(host, TEL_HOSTS)) sig = 'TELEMETRY';
    else if (hasAny(host, TRACK_HOSTS)) sig = 'TRACKING';
    else if (hasAny(host, PUSH_HOSTS)) sig = 'PUSH_CONTROL';
    else if (hasAny(host, PROMPT_HOSTS)) sig = 'IN_APP_PROMPT';
    else if (hasAny(host, OVERLAY_HOSTS) || hasAny(path, OVERLAY_PATHS)) sig = 'OVERLAY_CONFIG';
    else if (hasAny(host, PIN_HOSTS) || hasAny(path, PIN_PATHS)) sig = 'PIN_CHALLENGE';
    else if (hasAny(path, CUT_PATHS)) sig = 'SESSION_CUT';
    else if (hasAny(host, INTEGRITY_HOSTS) || path.indexOf('/integrity') >= 0 || path.indexOf('/attest') >= 0) sig = 'INTEGRITY_CHECK';
    else if (hasAny(host, CONTROL_HOSTS) || hasAny(path, CONTROL_PATHS)) sig = 'MEDIA_CONTROL';
    return { host: host, path: path, signal: sig };
  }

  // ---------------------------------------------------------------- round 5: NetGuard parity
  // Mirrors feature/policy/DefaultModePolicy.kt — "Defaults (white/blacklist)".
  const DEFAULTS = {
    blockWifiByDefault: true, blockMobileByDefault: true, blockRoamingByDefault: true,
    applyScreenOnRules: true, allowWifiScreenOn: false, allowMobileScreenOn: false,
    meteredWifiUsesMobileRules: false, homeSsids: [], ignoreNationalRoaming: false, ignoreEuRoaming: false,
  };
  const HOME_SSIDS = ['HomeNet', 'HomeNet-5G'];

  function effectiveNet(ctx, d) {
    if (ctx.kind === 'WIFI') {
      if (ctx.metered && d.meteredWifiUsesMobileRules) return 'MOBILE';
      if (d.homeSsids.length && (!ctx.ssid || d.homeSsids.indexOf(ctx.ssid) < 0)) return 'MOBILE';
      return 'WIFI';
    }
    return ctx.roaming ? 'ROAMING' : 'MOBILE';
  }
  function newAppDefault(d, eff) {
    if (eff === 'WIFI') return !d.blockWifiByDefault;
    if (eff === 'ROAMING') return !d.blockRoamingByDefault;
    return !d.blockMobileByDefault;
  }
  // app = { vals: {...}, custom: bool } -> { allowed, reason }
  function decideNet(d, app, ctx) {
    const eff = effectiveNet(ctx, d);
    const v = app.vals;
    const screenOn = ctx.screen !== 'OFF';
    // A fresh app (no rule yet) is decided by the defaults, never by its untouched columns.
    if (!app.custom) {
      if (screenOn && d.applyScreenOnRules) {
        if (eff === 'WIFI' && d.allowWifiScreenOn) return { allowed: true, reason: 'SCREEN_ON_ALLOW', eff: eff };
        if (eff === 'MOBILE' && d.allowMobileScreenOn) return { allowed: true, reason: 'SCREEN_ON_ALLOW', eff: eff };
      }
      const allowedNew = newAppDefault(d, eff);
      return { allowed: allowedNew, reason: allowedNew ? 'NEW_APP_DEFAULT_ALLOW' : 'NEW_APP_DEFAULT_BLOCK', eff: eff };
    }
    if (v.applyRules === false) return { allowed: true, reason: 'APP_BYPASS', eff: eff };
    // the existing lifecycle column still wins: no background data while the screen is off
    if (ctx.screen === 'OFF' && v.allowScreenOff !== true) return { allowed: false, reason: 'SCREEN_OFF_BLOCKED', eff: eff };
    if (screenOn && d.applyScreenOnRules) {
      if (eff === 'WIFI' && (d.allowWifiScreenOn || v.screenWifi)) return { allowed: true, reason: 'SCREEN_ON_ALLOW', eff: eff };
      if (eff === 'MOBILE' && (d.allowMobileScreenOn || v.screenMobile)) return { allowed: true, reason: 'SCREEN_ON_ALLOW', eff: eff };
    }
    let allowed;
    if (eff === 'WIFI') allowed = !!v.allowWifi;
    else if (eff === 'ROAMING') allowed = !!v.allowRoaming;
    else allowed = !!(v.allowSim1 || v.allowSim2 || v.allowOtherNetwork);
    return { allowed: allowed, reason: allowed ? 'ALLOWED' : eff + '_BLOCKED', eff: eff };
  }
  function netMatrix(d, app) {
    const out = [];
    ['WIFI', 'MOBILE'].forEach(function (kind) {
      ['ON', 'OFF'].forEach(function (screen) {
        const r = decideNet(d, app, { kind: kind, screen: screen });
        out.push({ net: kind, screen: screen, allowed: r.allowed, reason: r.reason });
      });
    });
    return out;
  }
  function defaultBlockedCount(d, apps) {
    return apps.filter(function (a) {
      return !a.custom && (!newAppDefault(d, 'WIFI') || !newAppDefault(d, 'MOBILE'));
    }).length;
  }
  function newAppVerdict(d) {
    const wifi = newAppDefault(d, 'WIFI'), mobile = newAppDefault(d, 'MOBILE');
    if (!wifi && !mobile) return 'BLOCKED on Wi-Fi and mobile';
    if (wifi && mobile) return 'allowed on Wi-Fi and mobile';
    return wifi ? 'allowed on Wi-Fi, BLOCKED on mobile' : 'BLOCKED on Wi-Fi, allowed on mobile';
  }

  // Shared UIDs (android:sharedUserId) — mirrors feature/apps/RelatedUids.kt
  const SHARED_UIDS = {
    'com.google.android.gms': { shared: 'com.google.uid.shared', label: 'Google Play services' },
    'com.google.android.gsf': { shared: 'com.google.uid.shared', label: 'Google Services Framework' },
    'com.vendor.live': { shared: 'com.vendor.shared', label: 'Vendor Live' },
    'com.vendor.live.tv': { shared: 'com.vendor.shared', label: 'Vendor Live TV' },
  };

  // Access log seed — [pkg, ipVersion, protocol, daddr, dport, allowed, count, sent, received, minutesAgo]
  // mirrors feature/log/FlowLogModel.kt (AccessRow)
  const LOG_SEED = [
    ['com.vendor.live', 4, 6, '52.142.18.77', 443, true, 318, 412000, 8940000, 0],
    ['com.vendor.live', 4, 17, '142.250.1.1', 443, false, 42, 0, 0, 1],
    ['com.vendor.live', 4, 6, '34.107.221.82', 443, true, 96, 52000, 1300000, 2],
    ['com.vendor.live', 4, 6, '23.45.12.9', 80, false, 7, 3100, 42000, 3],
    ['com.vendor.live', 4, 17, '118.214.9.33', 19302, false, 19, 0, 0, 4],
    ['com.vendor.live', 4, 6, '142.250.1.99', 443, true, 8, 6200, 41000, 4],
    ['com.whatsapp', 4, 6, '157.240.22.60', 443, true, 540, 210000, 3300000, 5],
    ['com.whatsapp', 4, 6, '31.13.66.55', 5228, true, 88, 12000, 41000, 6],
    ['com.google.android.gms', 4, 6, '142.250.1.2', 5228, true, 1200, 40000, 90000, 7],
    ['com.google.android.gms', 6, 6, '2a00:1450:4001:82a::200e', 443, true, 88, 9000, 220000, 8],
    ['com.instagram.android', 4, 6, '157.240.22.174', 443, true, 210, 90000, 5000000, 9],
    ['com.instagram.android', 4, 6, '52.7.155.169', 80, false, 12, 4000, 18000, 10],
    ['com.bank.app', 4, 6, '104.18.32.47', 443, true, 24, 8000, 64000, 12],
    ['com.example.game', 4, 17, '142.250.1.1', 443, false, 77, 0, 0, 14],
    ['com.oem.bloat', 4, 6, '52.143.99.7', 80, false, 31, 9000, 21000, 16],
  ];
  const IP_NAMES = {
    '52.142.18.77': 'pull-hls.sd-rtn.com', '34.107.221.82': 'api2.vendor.com', '23.45.12.9': 'ads.vendor.com',
    '118.214.9.33': 'stun.l.google.com', '157.240.22.60': 'g.whatsapp.net', '31.13.66.55': 'g.whatsapp.net',
    '142.250.1.2': 'mtalk.google.com', '2a00:1450:4001:82a::200e': 'www.google.com',
    '157.240.22.174': 'instagram.c10r.facebook.com', '52.7.155.169': 'graph.instagram.com',
    '104.18.32.47': 'api.securebank.example', '142.250.1.1': 'rr1.googlevideo.com', '52.143.99.7': 'telemetry.oem.example',
    '142.250.1.99': 'ad.doubleclick.net',
  };
  // DNS log seed — [qname, pkg, count]
  const DNS_SEED = [
    ['mtalk.google.com', 'com.google.android.gms', 1200],
    ['g.whatsapp.net', 'com.whatsapp', 540],
    ['pull-hls.sd-rtn.com', 'com.vendor.live', 412],
    ['api2.vendor.com', 'com.vendor.live', 96],
    ['www.google.com', 'com.google.android.gms', 88],
    ['doubleclick.net', 'com.vendor.live', 42],
    ['telemetry.oem.example', 'com.oem.bloat', 31],
    ['graph.instagram.com', 'com.instagram.android', 12],
    ['ads.vendor.com', 'com.vendor.live', 7],
  ];
  // Domain rules — [host, mode, pkg|null] (mirrors DomainRuleSet.kt)
  const DOMAIN_SEED = [
    ['doubleclick.net', 'BLOCK', null],
    ['*.oem.example', 'BLOCK', null],
    ['ads.vendor.com', 'BLOCK', 'com.vendor.live'],
    ['graph.instagram.com', 'ALLOW', 'com.instagram.android'],
  ];
  const HOSTS_DEMO = '# paste or import a hosts file\n0.0.0.0 ads.example.com\n0.0.0.0 tracker.example.net   metrics.example.net\n0.0.0.0 analytics.sdk.example\n127.0.0.1 localhost\n';
  const TILES = [
    { id: 'main', label: 'Firewall', desc: 'TileService: toggle the VPN' },
    { id: 'lockdown', label: 'Lockdown', desc: 'TileService: lockdown on/off' },
    { id: 'filter', label: 'Filter', desc: 'TileService: log allowed + host rules' },
    { id: 'graph', label: 'Graph', desc: 'TileService: speed notification' },
  ];
  const PORT_NAMES = { 53: 'DNS', 80: 'HTTP', 443: 'HTTPS', 853: 'DoT', 21: 'FTP', 22: 'SSH', 23: 'Telnet', 25: 'SMTP', 110: 'POP3', 143: 'IMAP', 445: 'SMB', 3389: 'RDP', 5900: 'VNC', 5228: 'FCM', 3478: 'STUN', 19302: 'STUN' };

  // ---------------------------------------------------------------- round 6: VPN switch, anti-kick, anti-push, live hold
  // Mirrors feature/guard/AntiPushPolicy.kt (RuleEvaluator.java:27-28, 795, 818).
  const ANTI_PUSH = {
    ports: [1883, 8883, 5228, 5229, 5230],
    fcm: ['mtalk.google.com', 'mtalk4.google.com', 'mtalk-staging.google.com', 'fcm.googleapis.com', 'fcm-xmpp.googleapis.com', 'firebaseinstallations.googleapis.com', 'android.clients.google.com'],
    vendor: ['push.bigo.tv', 'push.papaya.live', 'push.mangolive.tv', 'push.happs.tv', 'push.tango.me', 'push.poppo.live', 'push.nimo.tv', 'push.liveme.com', 'push.jpush.cn', 'jpush.io', 'push.getui.com', 'push-api.cloud.huawei.com', 'api.xmpush.xiaomi.com', 'push.heytapmobi.com', 'push.vivo.com.cn', 'api.onesignal.com', 'onesignal.com', 'sdk.pushy.me', 'ws.batch.com', 'sockjs.pusher.com', 'realtime.ably.io', 'ps.pndsn.com'],
    prompt: ['inappmessaging', 'in-app', 'braze', 'clevertap', 'moengage', 'intercom', 'appboy', 'iterable', 'airship', 'pendo', 'userpilot', 'walkme', 'leanplum'],
    overlay: ['popup.', 'pop.', 'overlay.', 'banner.', 'float.', 'notice.', 'announce.', 'promo.', 'marquee.'],
    core: ['com.google.android.gms', 'com.google.android.gsf'],
    limit: 'FCM arrives through Google Play services\' single shared UID, so it cannot be blocked per app. The master switch drops FCM/MTalk + vendor push hosts and the push ports by address; for heads-up popups the only supported tool is Do Not Disturb (Stream Mode turns it on).',
  };
  function pushKind(host, port) {
    const h = String(host || '').trim().toLowerCase().replace(/\.$/, '');
    const p = parseInt(port, 10) || 0;
    function any(list) { for (let i = 0; i < list.length; i++) if (h === list[i] || h.endsWith('.' + list[i]) || h.indexOf(list[i]) >= 0) return true; return false; }
    if (!h) return ANTI_PUSH.ports.indexOf(p) >= 0 ? 'MQTT_PORT' : 'NONE';
    if (any(ANTI_PUSH.fcm)) return 'FCM_MTALK';
    if (any(ANTI_PUSH.vendor) || h.indexOf('push.') === 0 || h.indexOf('.push.') >= 0 || h.indexOf('xmpush') >= 0) return 'VENDOR_PUSH';
    if (any(ANTI_PUSH.prompt)) return 'IN_APP_PROMPT';
    for (let i = 0; i < ANTI_PUSH.overlay.length; i++) if (h.indexOf(ANTI_PUSH.overlay[i]) === 0) return 'OVERLAY_SIGNAL';
    if (ANTI_PUSH.ports.indexOf(p) >= 0) return 'MQTT_PORT';
    if (h.indexOf('push') >= 0 || h.indexOf('notify') >= 0) return 'GENERIC_PUSH_SDK';
    return 'NONE';
  }
  // cfg = { global, mqtt, overlay, exempt: [pkg] } -> { blocked, kind, code, reason }
  function pushEvaluate(cfg, q) {
    if (!cfg || !cfg.global) return { blocked: false, kind: 'NONE', code: 'PUSH_OFF', reason: 'Anti-push is off' };
    const kind = pushKind(q.host, q.port);
    if (kind === 'NONE') return { blocked: false, kind: kind, code: 'NOT_PUSH', reason: 'Not push traffic' };
    if (ANTI_PUSH.core.indexOf(q.pkg) >= 0) return { blocked: false, kind: kind, code: 'PUSH_EXEMPT', reason: 'Play services / GSF is exempt — FCM shares its UID with Play and sign-in' };
    if ((cfg.exempt || []).indexOf(q.pkg) >= 0) return { blocked: false, kind: kind, code: 'PUSH_EXEMPT', reason: 'App is on the push allow-list' };
    if (kind === 'FCM_MTALK') return cfg.mqtt ? { blocked: true, kind: kind, code: 'PUSH_FCM', reason: 'FCM / MTalk push blocked' } : { blocked: false, kind: kind, code: 'PUSH_ALLOW', reason: 'FCM port open (MQTT port switch is off)' };
    if (kind === 'VENDOR_PUSH') return { blocked: true, kind: kind, code: 'PUSH_VENDOR', reason: 'Vendor push SDK blocked' };
    if (kind === 'IN_APP_PROMPT') return { blocked: true, kind: kind, code: 'PUSH_PROMPT', reason: 'In-app prompt / messaging SDK blocked' };
    if (kind === 'GENERIC_PUSH_SDK') return { blocked: true, kind: kind, code: 'PUSH_SDK', reason: 'Push host blocked' };
    if (kind === 'OVERLAY_SIGNAL') return cfg.overlay ? { blocked: true, kind: kind, code: 'PUSH_OVERLAY', reason: 'Overlay / popup trigger host blocked' } : { blocked: false, kind: kind, code: 'PUSH_ALLOW', reason: 'Overlay signalling switch is off' };
    if (kind === 'MQTT_PORT') return cfg.mqtt ? { blocked: true, kind: kind, code: 'PUSH_PORT', reason: 'Push port ' + q.port + ' blocked' } : { blocked: false, kind: kind, code: 'PUSH_ALLOW', reason: 'MQTT / FCM port switch is off' };
    return { blocked: false, kind: kind, code: 'NOT_PUSH', reason: 'Not push traffic' };
  }
  function pushCoverage(cfg) {
    const on = cfg && cfg.global;
    return { fcm: on ? ANTI_PUSH.fcm.length : 0, vendor: on ? ANTI_PUSH.vendor.length : 0, prompt: on ? ANTI_PUSH.prompt.length : 0,
      overlay: on && cfg.overlay ? ANTI_PUSH.overlay.length : 0, ports: on && cfg.mqtt ? ANTI_PUSH.ports.length : 0 };
  }

  // Anti-kick (mirrors feature/guard/AntiKickPolicy.kt)
  const ANTI_KICK = { backoff: [0, 2, 5, 15, 60], maxAttempts: 5, stableAfterMs: 60000 };
  const VPN_STATES = {
    ON: { label: 'ON', sub: 'Tunnel up — rules, log and anti-push are active', warn: null, up: true },
    OFF: { label: 'OFF', sub: 'Every app can reach the internet — nothing is filtered', warn: 'PROTECTION OFF — the tunnel is down and every app can reach the internet', up: false },
    STARTING: { label: 'STARTING', sub: 'Waiting for Android\'s VPN consent / building the tunnel', warn: null, up: false },
    RECONNECTING: { label: 'RECONNECTING', sub: 'Anti-kick is rebuilding the tunnel', warn: null, up: false },
    REVOKED: { label: 'REVOKED', sub: 'Another app or the system took the VPN slot', warn: 'VPN slot taken — traffic is unfiltered until the tunnel is back', up: false },
    KILLED: { label: 'KILLED', sub: 'The OS killed the process — the tunnel is gone until something restarts it', warn: 'BATTERY KILL — the firewall is down while the shield still reads ON', up: false },
    LOCKED: { label: 'LOCKED', sub: 'Android\'s kernel lockdown is holding all traffic offline', warn: 'VPN revoked — kernel lockdown is blocking all traffic (no leak)', up: false },
  };

  // Live Hold + anti-end (mirrors feature/stream/LiveHoldPolicy.kt)
  // The room is captured from the endpoints the app is ALREADY talking to (allowed flows only).
  const LIVE_ROOM = {
    pkg: 'com.vendor.live', roomId: 'room-88', title: 'Vendor Live · room-88',
    endpoints: [
      { ip: '52.142.18.77', host: 'pull-hls.sd-rtn.com', port: 443, role: 'MEDIA_CDN', primary: true },
      { ip: '34.107.221.82', host: 'api2.vendor.com', port: 443, role: 'MEDIA_CONTROL' },
    ],
    endHost: 'api2.vendor.com', endPath: '/live/end', endIp: '34.107.221.82',
  };
  const LIVE_HOLD_END = {
    paths: ['/live/end', '/live/stop', '/stream/end', '/stream/stop', '/room/close', '/roomclose', '/session/end', '/onliveend', '/live-end', '/finish', '/terminate', '/kick'],
    hosts: ['end.', 'finish.', 'close.'],
    wsCodes: [1000, 1001, 4000, 4001],
    note: 'End-of-stream signals are plain HTTP/WS control calls. The hold drops them so the app never learns the live ended. Anything the app already knows (a local timer, cached config, an in-band TLS frame) cannot be stopped — and if the server stops sending media there is no new video to show; the player can only freeze the last frame.',
  };
  // host/path -> { kind, end: bool, label }
  function holdClassify(host, path) {
    const h = String(host || '').toLowerCase();
    const p = String(path || '').toLowerCase().split('?')[0];
    for (let i = 0; i < LIVE_HOLD_END.paths.length; i++) {
      if (p === LIVE_HOLD_END.paths[i] || p.indexOf(LIVE_HOLD_END.paths[i] + '/') === 0 || p.endsWith(LIVE_HOLD_END.paths[i])) {
        const k = (p.indexOf('close') >= 0) ? 'ROOM_CLOSE' : (p.indexOf('kick') >= 0 ? 'KICK' : 'LIVE_END');
        return { kind: k, end: true, label: 'End-of-stream signal (' + (k === 'ROOM_CLOSE' ? 'room close' : (k === 'KICK' ? 'kick' : 'live end')) + ')' };
      }
    }
    for (let j = 0; j < LIVE_HOLD_END.hosts.length; j++) if (h.indexOf(LIVE_HOLD_END.hosts[j]) === 0) return { kind: 'LIVE_END', end: true, label: 'End-of-stream host' };
    return { kind: 'PASS', end: false, label: 'Not an end signal' };
  }

  // Everything Stream Hold Mode freezes ON while it is active (the "bundled" protection profile).
  const FB_TRACKERS = ['connect.facebook.net', 'graph.facebook.com', 'an.facebook.com', 'pixel.facebook.com', 'tr.facebook.com', 'www.facebook.com/tr', 'app-measurement.com', 'static.ads-twitter.com'];
  const BG_TRACKERS = ['firebaselogging.googleapis.com', 'crashlytics.com', 'appsflyer.com', 'adjust.com', 'amplitude.com', 'mixpanel.com', 'api.segment.io', 'branch.io', 'kochava.com', 'clevertap-prod.com', 'events.appsflyer.com'];
  const UNSECURED_PORTS = { 21: 'FTP', 23: 'Telnet', 25: 'SMTP', 110: 'POP3', 143: 'IMAP', 135: 'RPC', 139: 'NetBIOS', 445: 'SMB', 1433: 'MSSQL', 1521: 'Oracle', 3306: 'MySQL', 3389: 'RDP', 5432: 'Postgres', 5900: 'VNC', 6379: 'Redis', 11211: 'Memcached', 27017: 'MongoDB' };
  // Ad block + advertising ID (round 6.5) — "ad id is not allowed in Stream Hold VPN"
  const AD_BLOCKLIST = ['doubleclick.net', 'googlesyndication.com', 'googleadservices.com', 'adservice.google.com', 'adsystem.com', 'adnxs.com', 'taboola.com', 'outbrain.com', 'criteo.com', 'applovin.com', 'unityads.unity3d.com', 'vungle.com', 'ironsrc.com', 'chartboost.com', 'inmobi.com', 'adcolony.com', 'mopub.com', 'ads.vendor.com', 'ad.vendor.com'];
  const AD_ID_HOSTS = ['adid.googleapis.com', 'adservices.googleapis.com', 'app-measurement.com', 'measurement.adid', 'admob.googleapis.com', 'adsdk.', 'ad-id.', 'aaid.', 'oaid.', 'advertising-id.', 'msasdk.', 'gdtad.'];
  const AD_NOTE = 'An advertising ID (GAID / AAID / OAID) lives on the device and is read locally — a VPN cannot erase it. What Stream Hold VPN does: (1) drops every ad-ID sync / measurement / ad-service host so the ID cannot be sent or refreshed, (2) turns the ad-block engine on for the held app so ad frames are never fetched, (3) tells you to use Settings > Privacy > Ads > Delete advertising ID for the local copy — the only supported way to remove it.';
  const HOLD_PROFILE = [
    // ---- group 'frozen': the watch-time protection profile (round 6)
    { id: 'paranoid', label: 'Paranoid Zero-Trust', sub: 'zero-trust default block · FG+BG trackers · 60 PPS DDoS · full PCAP', code: 'HOLD_PARANOID_ZERO_TRUST', count: ['ZERO_TRUST_DEFAULT_BLOCK', 'FG_BG_TRACKERS', 'DDOS_60PPS', 'FULL_PCAP'] },
    { id: 'overlay', label: 'Anti-overlay', sub: 'overlay config + floating / banner hosts', code: 'HOLD_OVERLAY_BLOCKED', count: ['popup.bigo.tv', 'overlay.vendor.com', 'banner.vendor.com', 'float.vendor.com'] },
    { id: 'popup', label: 'Anti-popup', sub: 'popup + adconfig endpoints + prompt SDKs', code: 'HOLD_POPUP_BLOCKED', count: ['api2.vendor.com/v2/overlay/popup', 'promo.vendor.com', 'inappmessaging.googleapis.com', 'api.clevertap.com', 'api.moengage.com'] },
    { id: 'push', label: 'Anti-push messaging', sub: 'FCM / MTalk + vendor push hosts + push ports', code: 'HOLD_PUSH_BLOCKED', count: null },
    { id: 'notif', label: 'Anti-notification', sub: 'heads-up + promo notifications muted (DND + listener)', code: 'HOLD_NOTIF_BLOCKED', count: ['live_alert', 'promo_push', 're_engage', 'winback'] },
    { id: 'bgTrackers', label: 'BG trackers', sub: 'background telemetry + attribution hosts', code: 'HOLD_BG_TRACKER_BLOCKED', count: BG_TRACKERS.slice(0, 5) },
    { id: 'fb', label: 'FB / Meta trackers', sub: 'facebook / instagram graph + pixel hosts', code: 'HOLD_FB_TRACKER_BLOCKED', count: FB_TRACKERS.slice(0, 5) },
    { id: 'portscan', label: 'Unsecured port scan', sub: 'inbound probes + legacy ports (Telnet, SMB, RDP…)', code: 'HOLD_PORT_BLOCKED', count: null },
    // ---- group 'hold': what it takes to KEEP the stream alive (round 6.4)
    { id: 'keepalive', group: 'hold', label: 'Hold keepalive', sub: 'cancel every timer · allow auth/DRM/heartbeat · wake lock', code: 'HOLD_KEEPALIVE', count: ['auto-off timer','night schedule','lockdown switch','auth refresh','DRM licence','heartbeat'] },
    { id: 'dnsfreeze', group: 'hold', label: 'DNS freeze', sub: 'pin the room\'s answers — no re-resolve, no NXDOMAIN mid-stream', code: 'HOLD_DNS_FROZEN', count: ['pull-hls.sd-rtn.com','api2.vendor.com','rtm'] },
    { id: 'handover', group: 'hold', label: 'Handover-safe tunnel', sub: 'rebind on Wi-Fi↔mobile without reconfiguring the tunnel', code: 'HOLD_HANDOVER', count: ['rebind fd','no reconfigure','beats screen-off'] },
    { id: 'priority', group: 'hold', label: 'Stream priority', sub: 'other apps\' bulk traffic is cut while the room is held', code: 'HOLD_PRIORITY', count: ['other apps','bulk downloads','background sync'] },
    { id: 'noUpdate', group: 'hold', label: 'Block forced update', sub: 'app self-update + Play update check + "update now" prompts', code: 'HOLD_UPDATE_BLOCKED', count: ['ota','play update','update prompt'] },
    // ---- group 'block': ad blocking + advertising ID (round 6.5) — neither is allowed in this mode
    { id: 'adblock', group: 'block', label: 'Ad block engine', sub: 'ad networks, ad frames, video-ad CDNs — nothing to render mid-stream', code: 'HOLD_AD_BLOCKED', count: AD_BLOCKLIST.slice(0, 6) },
    { id: 'adId', group: 'block', label: 'Block advertising ID', sub: 'GAID/AAID/OAID sync + measurement + AdServices hosts dropped', code: 'HOLD_AD_ID_BLOCKED', count: AD_ID_HOSTS.slice(0, 6) },
    // ---- group 'zero': zero IP trace · zero log · no fingerprint / no tracing (round 6.4)
    { id: 'zeroLog', group: 'zero', label: 'Zero log', sub: 'RAM ring only, nothing on disk, cleared on release, PCAP forced off', code: 'HOLD_ZERO_LOG', count: ['no disk','no PCAP','ring in RAM','clear on release'] },
    { id: 'noMeta', group: 'zero', label: 'No room name anywhere', sub: 'notification + recents show "Stream Hold active", never the room or the app', code: 'HOLD_NO_META', count: ['notification','recents','tile subtitle'] },
    { id: 'tls13', group: 'zero', label: 'TLS 1.3 floor', sub: 'drop TLS < 1.3, cleartext HTTP and any downgrade for the held app', code: 'HOLD_TLS13', count: ['TLS 1.0/1.1','HTTP 80','downgrade'] },
    { id: 'dohOnly', group: 'zero', label: 'Encrypted DNS only', sub: 'plaintext 53 dropped; DoH/DoT to the pinned resolver only', code: 'HOLD_DOH_ONLY', count: ['plain 53','DoT 853 other','DoH other'] },
    { id: 'noStun', group: 'zero', label: 'No IP leak (STUN/TURN/echo)', sub: 'STUN + IP-echo + whoami hosts dropped — nothing can learn your address', code: 'HOLD_NO_STUN', count: ['3478','19302','ipify','ipinfo','ip-api','ifconfig.me','icanhazip','checkip'] },
    { id: 'noIcmp', group: 'zero', label: 'No tracing (ICMP / TTL probe)', sub: 'ICMP + traceroute + TTL probing dropped, so no hop list of your path exists', code: 'HOLD_NO_ICMP', count: ['icmp 1','traceroute','ttl probe'] },
    { id: 'noLeak', group: 'zero', label: 'No side leaks', sub: 'no IPv6, no mDNS/SSDP/NetBIOS, no UPnP, no WPAD, no proxy ports', code: 'HOLD_NO_LEAK', count: ['ipv6','mdns 5353','ssdp 1900','netbios 137/139','wpad 80','proxy 1080/3128'] },
    { id: 'ttlNorm', group: 'zero', label: 'No fingerprint', sub: 'TTL fixed to 64, IPv4 options dropped, tracker/fingerprint hosts cut', code: 'HOLD_TTL_NORM', count: ['TTL=64','no IPv4 options','no TCP TS','fp hosts'] },
    // ---- group 'fp': ANTI-FOOTPRINT suite (round 7) — what the server can see, per tier (A local · B proxy · C impossible rootless)
    { id: 'dns0x20', group: 'fp', label: 'DNS 0x20 + query ID', sub: 'tier A · mixed-case QNAME, CSPRNG qid, reply match check', code: 'FP_DNS_0X20', count: ['qid CSPRNG','0x20 qname','reply match check'] },
    { id: 'ednsPad', group: 'fp', label: 'EDNS0 padding, no ECS', sub: 'tier A · pad to 468 B (RFC 8467), strip client subnet, no cookie echo', code: 'FP_EDNS_PAD', count: ['468 B pad','no client subnet','no COOKIE echo'] },
    { id: 'uniformAnswer', group: 'fp', label: 'Uniform answers', sub: 'tier A · same reply for every blocked name and every port — no RST, no ICMP unreachable', code: 'FP_UNIFORM', count: ['0.0.0.0 + :: + SOA','silent drop','TTL 64 · DF · no TS'] },
    { id: 'uaCanon', group: 'fp', label: 'HTTP header canonicalisation', sub: 'tier B · proxy · canonical UA, fixed language, generic client hints, stable order', code: 'FP_UA_CANON', count: ['one UA','fixed language','generic sec-ch-ua'] },
    { id: 'ja3Norm', group: 'fp', label: 'TLS ClientHello normalisation (JA3/JA4)', sub: 'tier B · proxy · rotated cipher + extension order, ALPN, GREASE (breaks pinning)', code: 'FP_JA3_NORM', count: ['rotating JA3','fixed ALPN set','GREASE on'] },
    { id: 'proxyEgress', group: 'fp', label: 'Egress pinning', sub: 'tier B · proxy · one exit IP and one stack for the whole hold', code: 'FP_PROXY_EGRESS', count: ['one exit IP','proxy stack','chain only'] },
    // ---- group 'perf': STREAM RESILIENCE (round 7) — what else keeps a long hold alive and cheap
    { id: 'fastPath', group: 'perf', label: 'Fast path for pinned media', sub: 'no per-packet rule evaluation once a flow is the held CDN', code: 'HOLD_FAST_PATH', count: ['no inspect','no alloc','no GC pause'] },
    { id: 'tcpTune', group: 'perf', label: 'Socket tuning', sub: 'TCP_NODELAY · SO_KEEPALIVE · USER_TIMEOUT 30 s · 512 kB buffers', code: 'HOLD_TCP_TUNE', count: ['TCP_NODELAY','SO_KEEPALIVE','USER_TIMEOUT','512 kB bufs'] },
    { id: 'wifiLowLatency', group: 'perf', label: 'Wi-Fi low latency', sub: 'WIFI_MODE_FULL_LOW_LATENCY lock — no power-save bursting (costs battery)', code: 'HOLD_WIFI_LOW_LATENCY', count: ['WIFI_MODE_FULL_LOW_LATENCY','no PS burst','battery cost'] },
    { id: 'quicMedia', group: 'perf', label: 'QUIC media on pinned edge', sub: 'keep UDP 443 to the pinned CDN so it does not fall back mid-stream', code: 'HOLD_QUIC_MEDIA', count: ['udp 443','pinned edge only'] },
    { id: 'noPortalProbe', group: 'perf', label: 'No captive-portal probes', sub: 'drop connectivitycheck / generate_204 so no sign-in dialog covers the video', code: 'HOLD_PORTAL_PROBE', count: ['connectivitycheck.gstatic.com','clients3.google.com','captive.apple.com'] },
    { id: 'tls13Peek', group: 'perf', label: 'TLS 1.3 floor by ClientHello peek', sub: 'read supported_versions without a proxy — drop < 1.3, allow unparsable', code: 'HOLD_TLS13_FLOOR', count: ['supported_versions','no proxy','no decrypt'] },
    { id: 'trimRing', group: 'perf', label: 'Trim the ring on memory pressure', sub: 'onTrimMemory → ring down to 64 kB instead of being killed', code: 'HOLD_TRIM_RING', count: ['64 kB target','onTrimMemory'] },
    { id: 'watchdogDefer', group: 'perf', label: 'Watchdog defers during hold', sub: 'no 15-minute restart while a room is held (a restart drops the stream)', code: 'HOLD_WATCHDOG_DEFER', count: ['15 min job','re-arm on release'] },
  ];
  function holdProfileCount(id, cfg) {
    if (!cfg || !cfg[id]) return 0;
    if (id === 'push') { const c = pushCoverage({ global: true, mqtt: true, overlay: false }); return c.fcm + c.vendor + c.ports; }
    if (id === 'portscan') return Object.keys(UNSECURED_PORTS).length;
    const item = HOLD_PROFILE.filter(function (x) { return x.id === id; })[0];
    return item && item.count ? item.count.length : 0;
  }

  // Attack sinkhole (mirrors feature/guard/AttackSinkholePolicy.kt) — suspended in Stream Hold Mode.
  // TacticalProfile.PARANOID_ZERO_TRUST ("Paranoid Zero-Trust" — FirewallModels.kt / TacticalProfile.java:10)
  // combined with Stream Hold Mode: the hold runs ON TOP of this profile, it does not replace it.
  const PARANOID = {
    id: 'PARANOID_ZERO_TRUST', title: 'Paranoid Zero-Trust',
    sub: 'Zero-Trust default block, FG+BG trackers, strict 60 PPS DDoS, Full PCAP',
    ddosPps: 60, mechanisms: [
      ['ZERO_TRUST_DEFAULT_BLOCK', 'Zero-Trust default block', 'Only the pinned room, the held app and the essential allow-list survive'],
      ['FG_BG_TRACKERS', 'FG + BG trackers', 'Foreground and background tracker hosts blocked for every app'],
      ['DDOS_60PPS', 'Strict 60 PPS DDoS', 'Detection threshold at 60 pps — logged only, the sinkhole cut is suppressed while holding'],
      ['FULL_PCAP', 'Full PCAP', 'Records addresses + ports on this device only — the honest cost of the profile'],
    ],
  };
  // Zero-trace doctrine (shown in the UI, never hidden)
  const ZERO_TRACE_NOTE = 'Stream Hold VPN is a local VpnService: the tunnel terminates on this device, there is no remote VPN server and therefore no server-side log of you. The most secure transport available here is enforced instead of a tunnel protocol: TLS 1.3 floor, DoH/DoT to a pinned resolver, no plaintext, no IPv6, no ICMP, no STUN or IP-echo, no proxy chaining, no PCAP and no flow log on disk while the hold runs.';
  // Zero-trace helper lists (round 6.4)
  const IP_ECHO_HOSTS = ['ipify.org', 'ipinfo.io', 'ip-api.com', 'ifconfig.me', 'icanhazip.com', 'checkip.amazonaws.com', 'whatismyip', 'myip.com', 'ipwho.is', 'api.myip.com', 'ip.seeip.org', 'ident.me'];
  const STUN_PORTS = [3478, 19302, 5349];
  const DNS_PLAIN_PORT = 53, DOT_PORT = 853;
  const FINGERPRINT_HOSTS = ['fingerprintjs', 'clientjs', 'deviceatlas', 'maxmind', 'ipqualityscore', 'threatmetrix', 'perimeterx', 'datadome', 'sift.com', 'seon.io'];
  const ATTACK = {
    scanPortThreshold: 8, floodPps: 60, blockMinutes: 15, rampMinutes: 60, maxEntries: 64,
    sample: { ip: '203.0.113.66', host: 'scan.botnet.example', ports: [23, 445, 3389, 5900] },
    kinds: [
      ['PORT_SCAN', 'Port scan', 'A remote host probes many closed ports on the phone.'],
      ['SYN_FLOOD', 'SYN flood', 'A burst of half-open connections to a listening socket.'],
      ['DNS_ABUSE', 'DNS abuse', 'An app or host hammering the resolver (tunnel, amplification).'],
      ['LOCAL_HAMMER', 'On-device hammer', 'An installed app opens a connection storm — cut by UID.'],
    ],
    limits: 'A phone cannot take an attacker off the internet. The sinkhole answers the attacker with nothing: inbound packets from the source are dropped, its name is answered with 0.0.0.0 locally (DNS sinkhole) so no app on the phone re-contacts it, and the source is cut for 15 minutes, doubling up to an hour on repeat. Upstream blocking needs your router or ISP.',
  };

  // ================================================================== ROUND 7
  // ANTI-FOOTPRINT (mirrors feature/stream/AntiFingerprint.kt) — tier A = enforced locally, tier B = needs the
  // TLS/HTTP proxy (breaks certificate pinning), tier C = the kernel's own stack, cannot be fixed rootless.
  const FOOTPRINT = {
    controls: [
      { id: 'dns0x20', tier: 'A', label: 'DNS 0x20 + query-ID entropy', code: 'FP_DNS_0X20' },
      { id: 'ednsPad', tier: 'A', label: 'EDNS0 padding, no ECS', code: 'FP_EDNS_PAD' },
      { id: 'uniformAnswer', tier: 'A', label: 'Uniform answers', code: 'FP_UNIFORM' },
      { id: 'uaCanon', tier: 'B', label: 'HTTP header canonicalisation', code: 'FP_UA_CANON' },
      { id: 'ja3Norm', tier: 'B', label: 'TLS ClientHello normalisation (JA3/JA4)', code: 'FP_JA3_NORM' },
      { id: 'proxyEgress', tier: 'B', label: 'Egress pinning', code: 'FP_PROXY_EGRESS' },
    ],
    rows: [
      { surface: 'TCP/IP stack (outbound SYN)', raw: 'TTL 53 · win 64240 · MSS 1460 · TS + SACK + WS · DF · sequential IP ID', held: 'one persona from the egress proxy: TTL 64 · win 65535 · MSS 1460 · no TS · no WS', item: 'proxyEgress', tier: 'B', rawBadge: 'EXPOSED', heldBadge: 'PINNED TO EGRESS' },
      { surface: 'Synthesised replies (DNS · sinkhole · drop)', raw: 'TTL 64 vs upstream TTL · NXDOMAIN for blocked names · 0.0.0.0 only for sinkholed names', held: 'always TTL 64 · DF · no IP options · no TCP TS · 0.0.0.0 A + :: AAAA + SOA TTL 60 for every blocked name', item: 'uniformAnswer', tier: 'A', rawBadge: 'REVEALS THE FILTER', heldBadge: 'UNIFORM' },
      { surface: 'Port / probe behaviour', raw: 'closed = RST · filtered = silent → a scan maps the filter', held: 'every unsolicited probe dropped identically · no RST · no ICMP unreachable · no port state', item: 'uniformAnswer', tier: 'A', rawBadge: 'PORT STATES LEAK', heldBadge: 'UNIFORM DROP' },
      { surface: 'DNS query shape', raw: 'qid sequential · QNAME case as typed · EDNS0 1232 B unpadded · ECS sent', held: 'qid SecureRandom · 0x20 mixed-case QNAME · reply must match case or it is dropped', item: 'dns0x20', tier: 'A', rawBadge: 'PREDICTABLE', heldBadge: 'RANDOMISED' },
      { surface: 'DNS record shape', raw: 'unpadded OPT RR · ECS option · resolver cookie echoed · cache hits 60 s', held: 'EDNS0 padded to 468 B · ECS stripped · no cookie echo · TTL clamped for the held app', item: 'ednsPad', tier: 'A', rawBadge: 'LEAKS SUBNET', heldBadge: 'PADDED · NO ECS' },
      { surface: 'TLS ClientHello (JA3 / JA4)', raw: '771,4865-4866-4867-49195-49199-49196-49200-52393-52392-49171-49172-156-157-47-53,0-23-65281-10-11-35-16-5-13-18-51-45-43-27-17513,29-23-24,0 · ALPN h2,http/1.1', held: 'per-connection rotated cipher list, extension order, ALPN and GREASE — TLS proxy tier (breaks certificate pinning)', item: 'ja3Norm', tier: 'B', rawBadge: 'STABLE DEVICE ID', heldBadge: 'ROTATED' },
      { surface: 'HTTP headers / client hints', raw: 'UA … Pixel 9 / Android 16 · Accept-Language en-US,en · sec-ch-ua brand list · header order', held: 'canonical UA · fixed Accept-Language · generic sec-ch-ua · stable header order (HTTP proxy tier)', item: 'uaCanon', tier: 'B', rawBadge: 'IDENTIFIES THE DEVICE', heldBadge: 'CANONICAL' },
      { surface: 'Egress identity', raw: 'carrier IP for every app + the phone\'s own stack', held: 'proxy exit IP for the held app · the rest of the phone never shares it', item: 'proxyEgress', tier: 'B', rawBadge: 'ISP / CARRIER IP', heldBadge: 'PROXY IP' },
      { surface: 'Kernel stack outside the tun', raw: 'device TTL / window / MSS for OS services, other apps and anything that bypasses the tunnel', held: 'cannot be rewritten rootless — only a real upstream VPN or the Tier-B proxy hides it', item: null, tier: 'C', rawBadge: 'ALWAYS VISIBLE', heldBadge: 'CANNOT FIX' },
    ],
    tierNote: 'Tier A (local) is enforced by the tun right now. Tier B needs the proxy chain: the proxy terminates TLS, so certificate pinning breaks — off by default and never for banking or DRM apps. Tier C cannot be fixed rootless: the kernel builds the SYN for every protected socket, so the phone\'s stack is still the phone\'s stack unless the traffic leaves through a real upstream VPN or the proxy.',
    limits: 'A VPN cannot delete the device\'s hardware identity (build fingerprint, sensor calibration, screen size, GPU model, fonts, audio latency) and cannot stop an app from reading it locally. What the hold removes is the network half of the fingerprint: block-answer shape, DNS query shape, resolver identity, IPv6, ICMP, STUN, plaintext DNS — and, with the proxy tier on, the TLS/HTTP/egress half for the held app only. Tier B is a proxy: it is visible to its exit and it can break pinning, so it is a per-app choice, not a default.',
    doctrine: 'Every layer the server can see is either normalised (Tier A), moved to one persona (Tier B) or listed as unfixable (Tier C). Nothing is claimed to be hidden that is not.',
  };
  function fpId(list) {
    let h = 2166136261 >>> 0;
    for (const s of list) {
      for (let i = 0; i < s.length; i++) { h ^= s.charCodeAt(i) & 255; h = (h * 16777619) >>> 0; }
    }
    return ('0000000' + h.toString(16)).slice(-8);
  }
  // SSD / flash write prevention (mirrors feature/stream/WriteGuardPolicy.kt)
  const WRITE_GUARD = {
    controls: [
      ['noDb', 'No database writes', 'no INSERT into connection_logs / threat_events; log DB runs journal_mode = MEMORY, synchronous = OFF, wal_autocheckpoint = 0'],
      ['noDnsPersist', 'No DNS cache on disk', 'resolver cache and hosts file are not rewritten — answers stay in RAM'],
      ['noPcap', 'PCAP writer closed', 'Paranoid Zero-Trust asks for Full PCAP — this overrides it OFF for the hold'],
      ['ringOnly', 'RAM ring only', 'flows go to an in-RAM ring (≤ 500 rows / 1 MB), oldest dropped, never flushed'],
      ['noPrefs', 'Deferred prefs commit', 'one SharedPreferences commit at release instead of one per switch'],
      ['noJobs', 'Jobs cancelled', 'AV scan, threat-feed sync and cleaner auto-scan cancelled + rescheduled on release'],
      ['noWidget', 'Widget refresh paused', 'the cleaner widget rebuilds every 30 min — paused while holding'],
      ['noExport', 'Export disabled', 'Export logs / PCAP / backup disabled while holding'],
    ],
    pragmas: ['PRAGMA journal_mode = MEMORY', 'PRAGMA synchronous = OFF', 'PRAGMA temp_store = MEMORY', 'PRAGMA cache_size = -2000', 'PRAGMA wal_autocheckpoint = 0', 'PRAGMA mmap_size = 0'],
    sources: [
      { id: 'CONNECTION_LOG', label: 'Connection log', what: 'one row per flow (ConnectionLogDao insert)', control: 'noDb', action: 'RAM_RING', ops: 40, bytes: 96000 },
      { id: 'SQLITE_WAL', label: 'Room WAL + autocheckpoint', what: 'WAL frames written by SQLite itself', control: 'noDb', action: 'SKIP', ops: 12, bytes: 30000 },
      { id: 'THREAT_EVENT', label: 'Threat events', what: 'threat_events row per detection', control: 'noDb', action: 'SKIP', ops: 6, bytes: 12000 },
      { id: 'DNS_CACHE', label: 'DNS cache + hosts', what: 'resolver cache persisted, hosts file rewritten', control: 'noDnsPersist', action: 'SKIP', ops: 20, bytes: 8000 },
      { id: 'PCAP', label: 'PCAP writer', what: 'full PCAP file (Paranoid Zero-Trust turns it on)', control: 'noPcap', action: 'SKIP', ops: 30, bytes: 240000 },
      { id: 'PREF_COMMIT', label: 'SharedPreferences', what: 'one commit per switch you flip', control: 'noPrefs', action: 'DEFER', ops: 4, bytes: 8000 },
      { id: 'AV_SCAN', label: 'AV scan job', what: 'MalwareAntivirusEngine scan (SQLite writes per package)', control: 'noJobs', action: 'SKIP', ops: 1, bytes: 40000 },
      { id: 'THREAT_FEED', label: 'Threat feed sync', what: 'CloudThreatUpdater cache file', control: 'noJobs', action: 'SKIP', ops: 1, bytes: 20000 },
      { id: 'CLEANER_SCAN', label: 'Cleaner auto-scan', what: 'CleanerAutoScanJobService cache sweep', control: 'noJobs', action: 'SKIP', ops: 1, bytes: 60000 },
      { id: 'WIDGET_REFRESH', label: 'Widget refresh', what: 'cleaner widget rebuild (30 min period)', control: 'noWidget', action: 'SKIP', ops: 2, bytes: 4000 },
      { id: 'BACKUP_EXPORT', label: 'Export / backup', what: 'logs.json, pcap export, backup.json temp file', control: 'noExport', action: 'SKIP', ops: 1, bytes: 120000 },
    ],
    ringKb: 1024, ringRows: 500, rowBytes: 160,
    limits: 'Android, the launcher, media codecs and every other app keep writing to the same flash: this removes the writes the firewall itself makes while holding a room. Zero log stops NEW writes — it is not a shredder; rows already on disk stay until you delete them (one explicit action at release). One SharedPreferences commit is written when the hold stops. Numbers are estimates of this app\'s own paths — measure /proc/self/io write_bytes before and after a hold to verify on your device.',
  };
  function writePlan(guard, holdActive, minutes) {
    const m = Math.max(1, minutes || 1);
    const out = { minutes: m, decisions: [], skippedOps: 0, bytes: 0, ram: 0, written: 0 };
    WRITE_GUARD.sources.forEach(function (s) {
      const ops = s.ops * m, bytes = s.bytes * m;
      let action = 'WRITE', code = 'HOLD_OFF', reason = 'Hold not active — normal writes';
      if (holdActive) {
        if (!guard.on || !guard[s.control]) { code = 'GUARD_OFF'; reason = guard.on ? 'Switch ' + s.control + ' is off' : 'Master switch is off'; }
        else if (s.id === 'CONNECTION_LOG' && !guard.ringOnly) { action = 'SKIP'; code = 'HOLD_WRITE_SKIPPED'; reason = 'Dropped for the hold window'; }
        else {
          action = s.action;
          code = action === 'DEFER' ? 'HOLD_WRITE_DEFERRED' : 'HOLD_WRITE_SKIPPED';
          reason = action === 'DEFER' ? 'Deferred to one commit at release' : (action === 'RAM_RING' ? 'Kept in the RAM ring (≤ 500 rows / 1024 kB), never flushed' : 'Dropped for the hold window');
        }
      }
      if (action === 'WRITE') out.written += bytes;
      else if (action === 'RAM_RING') { out.skippedOps += ops; out.ram += Math.min(ops * WRITE_GUARD.rowBytes, WRITE_GUARD.ringKb * 1024); }
      else { out.skippedOps += ops; out.bytes += bytes; }
      out.decisions.push({ id: s.id, label: s.label, what: s.what, control: s.control, action: action, code: code, ops: ops, bytes: bytes, reason: reason });
    });
    const total = out.bytes + out.written;
    out.percent = total > 0 ? Math.floor(out.bytes * 100 / total) : 0;
    return out;
  }
  // Release hardening audit (round 7 hand-down note) — X-ids from 11-HANDDOWN-AUDIT.md
  const HARDENING = [
    { id: 'X-01', sev: 'P0', key: 'debug', title: 'android:debuggable="true" in the shipped manifest', evidence: 'AndroidManifest.xml <application android:debuggable="true">', fix: 'isDebuggable = false for release + CI grep on the merged manifest' },
    { id: 'X-02', sev: 'P0', key: 'tooling', title: 'Debug tooling activities exported: PreviewActivity, ComponentActivity', evidence: 'androidx.compose.ui.tooling.PreviewActivity + androidx.activity.ComponentActivity exported=true, no permission', fix: 'debugImplementation for ui-tooling + tools:node="remove" on both' },
    { id: 'X-03', sev: 'P0', key: 'widget', title: 'Exported cleaner widget accepts custom actions from any app', evidence: 'NetFvpCleanerWidgetProvider exported + ACTION_ONE_CLICK_CLEAN / ACTION_REFRESH_WIDGET in the filter, no sender check in onReceive', fix: 'keep only APPWIDGET_UPDATE in the filter, explicit PendingIntent, signature permission, 1/2 s rate limit' },
    { id: 'X-04', sev: 'P0', key: 'directBoot', title: 'directBootAware receiver reads CE-storage prefs on LOCKED_BOOT_COMPLETED', evidence: 'BootCompletedReceiver → preferencesRepository.getSnapshot(); NetFvpVpnService + FirewallWatchdogJobService also directBootAware', fix: 'drop directBootAware + LOCKED_BOOT_COMPLETED, or read only device-protected storage prefs' },
    { id: 'X-06', sev: 'P0', key: 'vault', title: 'Vault master key silently falls back to a hard-coded software key', evidence: 'VaultCrypto.getOrCreateMasterKey catch → SHA-256("NetFvpSuper:net_fvp_super_vault_master_v1:" + seed); setRandomizedEncryptionRequired(false)', fix: 'random data key wrapped by Keystore, randomized encryption required, fail closed' },
    { id: 'X-05', sev: 'P1', key: 'applock', title: 'App-lock overlay started from the background with no overlay / full-screen-intent right', evidence: 'AppLockGuardMonitor.onForegroundPackageObserved → startActivity(AppLockOverlayActivity); no SYSTEM_ALERT_WINDOW, no USE_FULL_SCREEN_INTENT', fix: 'silent high-priority notification + setFullScreenIntent, or request the overlay permission; fail closed' },
    { id: 'X-07', sev: 'P1', key: 'backupV4', title: 'Backup v3 round-trips 63/137 prefs and 21/59 policy flags; import never checks format', evidence: 'exportBackupJson omits blockPushGlobal, livestreamAntiCutEnabled, preventAutoDisconnect, autoReconnectOnRevoke, appLockEngineEnabled, paymentShield*, zeroLog, proxy credentials …; importBackupJson has no format check', fix: 'backup v4 full snapshot + format check + v3 migration that keeps this device\'s values' },
    { id: 'X-08', sev: 'P1', key: 'lockout', title: 'App-lock brute force: in-memory counter, fixed 30 s lockout that resets, wall-clock unlock windows', evidence: 'AppLockGuardMonitor: AtomicInteger + lockoutUntilMs = currentTimeMillis + 30000, counter reset when it fires', fix: 'persisted AttemptState, 30 s → 2 m → 10 m → 60 m at 5/8/11/14, elapsedRealtime, clock-tamper check, PIN gate' },
    { id: 'X-09', sev: 'P1', key: 'feed', title: 'Threat feeds: followRedirects(true), no signature, no delta cap', evidence: 'CloudThreatUpdater.getHttpClient() + MALWARE_BAZAAR_SHA256_URL / HaGeZi domain feeds', fix: 'pinned host set through redirects, hash check where known, reject a feed that changes > 40 % in one sync, keep last good file' },
    { id: 'X-10', sev: 'P1', key: 'footprint', title: 'Anti-fingerprint was one line (ttlNorm) — no DNS / TLS / HTTP / answer-shape tier', evidence: 'StreamHoldHarden.ttlNorm only; zeroLog banner claimed "no fingerprint"', fix: 'AntiFingerprint.kt: 6 controls in 3 tiers + probe (round 7)' },
    { id: 'X-11', sev: 'P1', key: 'write', title: 'Nothing stops flash writes during a hold (log rows, WAL, PCAP, prefs, jobs, widget, exports)', evidence: 'ConnectionLogDao inserts, Room WAL, PCAP writer, job services, widget updatePeriodMillis=1800000, export temp files', fix: 'WriteGuardPolicy.kt: 8 switches, 11 sources, log-DB pragmas, plan + simulator (round 7)' },
    { id: 'X-17', sev: 'P2', key: 'underlying', title: 'VpnService.Builder never calls setUnderlyingNetworks / setBlocking', evidence: 'NetFvpVpnService builder: setMetered() only', fix: 'setUnderlyingNetworks(null) for handover-safe operation' },
    { id: 'X-16', sev: 'P2', key: 'export', title: 'exportLogsJson writes domain + reverse host in plaintext under zero-log policy', evidence: 'FirewallRepository_exportLogsJson_2.java fields domain, reverseResolvedHost', fix: 'redact host columns when noLogGlobalPolicy / zero-log is on + explicit checkbox' },
    { id: 'X-18', sev: 'P2', key: 'pbkdf2', title: 'DualKeySettingsCrypto: PBKDF2-SHA256 120 000 iterations, 6-char minimum keys', evidence: 'DualKeySettingsCrypto.PBKDF2_ITERATIONS = 120000, MIN_KEY_LENGTH = 6', fix: '300 000+ iterations, min 8 chars, warn when both keys are one passphrase' },
    { id: 'X-14', sev: 'P2', key: 'perms', title: 'Over-broad permissions: QUERY_ALL_PACKAGES, READ_PHONE_STATE, PACKAGE_USAGE_STATS', evidence: 'AndroidManifest.xml <uses-permission>', fix: 'keep only what a visible feature needs, per-permission rationale, degrade without crashing' },
    { id: 'X-15', sev: 'P2', key: 'i18n', title: 'All UI strings are hardcoded English (strings.xml holds only app_name + channels)', evidence: 'ui/screens/** — no stringResource', fix: 'i18n pass, verify RTL mirroring (supportsRtl is already on)' },
  ];
  function backupMeter(v4) {
    if (v4) return { prefs: '133/137', lost: 0, critical: 0, policy: '59/59', flagsLost: 0, format: true, note: '4 vault secrets (PIN/pattern salt + hash) are never exported by design' };
    return { prefs: '63/137', lost: 74, critical: 22, policy: '21/59', flagsLost: 38, format: false, note: '74 prefs and 38 policy flags per app are dropped by backup v3' };
  }

  // Round 8 — anti battery kill. Findings AB-01…AB-10 in 12-ANTI-BATTERY-KILL.md.
  // Mirrors feature/guard/AntiBatteryKillPolicy.kt (targets, readiness, recovery plan, intents, OEM hints).
  const ANTI_BATTERY = {
    controls: [
      ['fgs', 'Foreground-service restart guard', 'START_STICKY + onTaskRemoved resurrection + catch ForegroundServiceStartNotAllowedException'],
      ['watchdog', 'Fix the watchdog gate', 'restart whenever prefs.isFirewallEnabled — not only when autoStartOnBoot is set (AB-02)'],
      ['exitInfo', 'Death-cause detection', 'getHistoricalProcessExitReasons + a heartbeat file → "killed by the OS at 03:41"'],
      ['standbyAware', 'Doze / standby awareness', 'isDeviceIdleMode, isPowerSaveMode, standby bucket → warn before the kill, not after'],
      ['holdLatch', 'Hold latch', 'persist Stream Hold (room, pins, holdActiveAt) so a kill resumes the hold instead of ending it silently'],
      ['modeGuard', 'Mode guard', 're-assert lockdown / isolation session / stream mode when the process comes back'],
      ['bootRestart', 'Boot + package-replaced restart', 'BOOT_COMPLETED restarts firewall, isolation box and the last armed mode — regardless of autoStartOnBoot'],
      ['oem', 'OEM battery-kill guide', 'MIUI/HyperOS, One UI, ColorOS, OxygenOS, EMUI, OriginOS: autostart + no-restriction steps'],
      ['alert', 'Kill alert', 'notification + log line with the kill cause and how long the tunnel was down'],
    ],
    sims: [
      ['process', 'Process kill', 'battery optimizer / LMK kills the process'],
      ['hibernate', 'OEM hibernate', 'vendor "deep sleep" freezes, then kills; jobs deferred until unlock'],
      ['doze', 'Doze', 'idle maintenance window defers jobs and inexact alarms'],
      ['bucket', 'RESTRICTED bucket', 'App standby bucket = RESTRICTED (Android 13+)'],
      ['saver', 'Battery saver', 'power-save mode: FGS kept, jobs and network restricted'],
      ['forcestop', 'Force-stop', 'user or OEM "force stop" — nothing may restart us'],
    ],
    buckets: [
      ['ACTIVE', 'full network, jobs run, no standby restriction'],
      ['WORKING_SET', 'jobs may be deferred after a few hours idle'],
      ['FREQUENT', 'jobs deferred up to hours; network restricted when idle'],
      ['RARE', 'jobs and alarms only in the maintenance window'],
      ['RESTRICTED', 'Android 13+: jobs never while idle, network blocked while idle, FGS start refused'],
    ],
    oem: [
      ['MIUI / HyperOS', 'com.miui.powerkeeper', 'Battery → No restrictions · Autostart ON · lock the app in recents'],
      ['One UI (Samsung)', 'com.samsung.android.lool', 'Battery → Background usage limits → Never sleeping apps'],
      ['ColorOS / OxygenOS / Realme', 'com.coloros.oppoguardelf', 'Battery → More settings → Optimise battery use → Don\'t optimise'],
      ['EMUI / HarmonyOS (Huawei)', 'com.huawei.systemmanager', 'App launch → Manage automatically OFF · Power-intensive prompt → allow'],
      ['OriginOS / Funtouch (Vivo)', 'com.iqoo.powersaving', 'Battery → Background power consumption → allow high background usage'],
      ['Stock Android (AOSP / Pixel)', '—', 'Settings → Apps → Net FVP Super → App battery usage → Unrestricted'],
    ],
    intents: [
      'android.settings.IGNORE_BATTERY_OPTIMIZATION_SETTINGS — the list, no permission needed (works on every device)',
      'android.settings.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS + package: — one tap, needs REQUEST_IGNORE_BATTERY_OPTIMIZATIONS in the manifest',
      'android.settings.APPLICATION_DETAILS_SETTINGS + package: — fallback, what AppPermissionsEngine:890 can open today',
    ],
    assets: [
      ['app', 'App process', 'the NetFVP process, its log, its counters'],
      ['stream', 'Stream Mode', 'the per-app stream profile and DND/overlay shields'],
      ['hold', 'Stream Hold VPN', 'the held room, pinned endpoints, hold timer'],
      ['lockdown', 'Lockdown', 'block-all kill switch'],
      ['isolation', 'Isolation Box', 'isolated apps + the airgap session'],
      ['vpn', 'VPN tunnel', 'the VpnService slot / TUN interface'],
      ['fw', 'Firewall pref', 'prefs.isFirewallEnabled + rules — half-up is worse than off'],
    ],
    limits: [
      'Force-stop (user, or an OEM "deep sleep") clears every job and alarm and blocks restarts until the app is opened again — no rootless app survives it.',
      'A process kill never runs onDestroy / onTaskRemoved, so the in-process self-resurrection (:402, :540) cannot fire.',
      'Doze defers JobScheduler jobs and inexact alarms to the next maintenance window — the "15-minute watchdog" can be hours late with the screen off.',
      'Android 12+ refuses startForegroundService from the background unless an exemption applies; the exception is swallowed by the Result catch at FirewallRuntimeHub:257.',
      'REQUEST_IGNORE_BATTERY_OPTIMIZATIONS invites a Play policy review; the settings-list intent needs no permission and no manifest entry.',
      'Android re-binds a VpnService by itself only when the user turned on "Always-on VPN"; with "Block connections without VPN" there is no leak window.',
    ],
    doctrine: 'The OS decides when a process dies. What a rootless app can do: (1) earn the exemptions that make a kill unlikely, (2) be restarted by something the OS honours after the kill (always-on VPN, a persisted job, a boot broadcast), and (3) make the consequences explicit — hold resumed or released on purpose, firewall pref confirmed ON, mode re-asserted, user told what happened and why.',
    findings: [
      { id: 'AB-01', sev: 'P0', title: '"Fix Battery" and the exemption request do nothing', evidence: 'SetupAuditEngine:258 emits SetupFixAction.OPEN_BATTERY_OPTIMIZATION; FirewallViewModel.applySetupFlawFix maps 24 actions (:6638-6732) with no branch for it → default (:7034) only refreshes; no REQUEST_IGNORE_BATTERY_OPTIMIZATIONS in the manifest and no ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS in 290 sources', fix: 'open ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS (no permission), optional one-tap request + manifest permission, handle the enum in applySetupFlawFix' },
      { id: 'AB-02', sev: 'P0', title: 'The watchdog never restarts the tunnel for a normal install', evidence: 'FirewallWatchdogJobService:63 shouldRun = !prefs.isFirewallEnabled() || prefs.getAutoStartOnBoot(); :68 hasVpnConsent = false when prepare()==null; FirewallRuntimeHub.startVpnService:243 returns when prepare()!=null', fix: 'shouldRun = prefs.isFirewallEnabled && !isVpnRunning; one consent gate (prepare()==null → start)' },
      { id: 'AB-03', sev: 'P1', title: 'Every recovery path is an in-process callback that a kill never runs', evidence: 'onTaskRemoved:402, onRevoke:449, onDestroy:535, slot-lost callback:564, SCREEN_ON/USER_PRESENT:583 — all inside the process that dies', fix: 'persisted restart job + always-on guidance + heartbeat written by the service' },
      { id: 'AB-04', sev: 'P1', title: 'The app cannot tell that (or why) it was killed', evidence: 'no ApplicationExitInfo / getHistoricalProcessExitReasons anywhere; AntiKillRuntimeState has 6 fields (alwaysOn, kernelLockdown, watchdogRecoveries, lastRevokeAlertMs, lastReconnectAttemptMs, vpnSlotHealthy) and no kill cause, boot count or uptime', fix: 'read exit reasons on start (API 30+), keep lastKillCause + lastUptimeMs, show "Android killed the firewall at HH:MM"' },
      { id: 'AB-05', sev: 'P1', title: 'No Doze / battery-saver / standby-bucket awareness', evidence: 'PowerManager only at FirewallViewModel:2088 (isIgnoringBatteryOptimizations) and NetworkAndAppMonitor (screen); no isDeviceIdleMode, isPowerSaveMode, UsageStatsManager bucket, ACTION_DEVICE_IDLE_MODE_CHANGED', fix: 'read them, put them in the readiness surface, ask for the exemption before the kill' },
      { id: 'AB-06', sev: 'P2', title: 'The restart is best-effort and its failure is swallowed', evidence: 'setPeriodic(900000).setPersisted(true) + setMinimumLatency(300).setOverrideDeadline(1500); alarm setAndAllowWhileIdle(ELAPSED_REALTIME_WAKEUP, +500) is inexact; background startForegroundService on Android 12+ can throw ForegroundServiceStartNotAllowedException, caught by Result at FirewallRuntimeHub:257-260', fix: 'catch + re-schedule with backoff, escalate to an exact alarm the user can see, surface "last restart failed" in the anti-kick state' },
      { id: 'AB-07', sev: 'P1', title: 'Boot / package-replaced restart is gated on autoStartOnBoot and never re-arms the Isolation Box', evidence: 'BootCompletedReceiver:120 if (prefs.getAutoStartOnBoot() && VpnService.prepare()==null) { … schedulePeriodicWatchdog() }; no IsolationBoxService / isolation_session_active reference in the receiver', fix: 'restart firewall + IsolationBoxService + the last armed mode from persisted state, regardless of autoStartOnBoot' },
      { id: 'AB-08', sev: 'P1', title: 'Stream Hold has no persisted session — a kill ends it silently', evidence: 'no room / pinned-endpoint / holdActiveAt key in PreferencesRepository; hold state lives in the service (RuleEvaluator:339 reads only the columns + prefs.getStreamHoldPreserveMediaOnKillSwitch)', fix: 'HoldLatch store (room, pins, state, at) + resume-or-release decision on the next start, never a silent end' },
      { id: 'AB-09', sev: 'P2', title: 'OEM battery killers are known to the app but never named to the user', evidence: 'MalwareAntivirusEngine:12 KNOWN_OEM_SYSTEM_KILLERS = 13 vendor processes (com.miui.powerkeeper, com.samsung.android.lool, com.coloros.oppoguardelf, com.huawei.systemmanager, com.iqoo.powersaving …) used only to label detected VPN apps; no Build.MANUFACTURER use', fix: 'per-vendor guide: autostart ON, battery "No restrictions", never-sleeping list, lock in recents' },
      { id: 'AB-10', sev: 'OK', title: 'What already helps and must not be lost', evidence: 'stopWithTask=false on both FGS; android.net.VpnService.SUPPORTS_ALWAYS_ON=true; specialUse subtype property; onStartCommand returns 1 (START_STICKY); isAlwaysOn()/isLockdownEnabled() read at :643; "system battery cleaner" wording in onRevoke; MY_PACKAGE_REPLACED in the boot filter; battery_restricted flaw is CRITICAL / ANTI_KILL', fix: 'keep — and wire the pieces to each other (AB-01…AB-09)' },
    ],
  };

  // Round 8b — auto-seal sinkhole + total 24x7 scanner. Findings SK-01…SK-08 in 12-ANTI-BATTERY-KILL.md.
  // Mirrors feature/guard/SinkholeAutoSeal.kt (sources, classifier, seal verdicts, mode coverage).
  const SINKHOLE = {
    intervalMs: 4000,
    discoverEvery: 3,
    cats: [
      ['TRACKERS', 'Tracker / analytics'],
      ['ADS', 'Ad network'],
      ['PUSH', 'Push / control plane'],
      ['LOG', 'Log-sharing / crash reporter'],
      ['C2', 'Malware C2 / exfil'],
      ['CONTROL', 'Overlay / remote control'],
    ],
    sources: [
      ['discovery', 'Background Discovery queue', 'DiscoveredTrackerEntity rows not yet in DnsBlocklistEntity (setup flaw unsealed_sinkhole_items)'],
      ['dnslog', 'DNS query log', 'qnames seen in the DNS log, normalised + classified'],
      ['flows', 'Flow log hosts', 'destination names observed in the access log'],
      ['stream', 'Stream signal table', 'TELEMETRY / OVERLAY / PUSH hosts from the stream classifier'],
      ['cuts', 'Active cuts', 'attack sinkhole entries — hostname answered 0.0.0.0'],
      ['rules', 'Domain rule set', 'already sealed (BLOCK) or explicitly allowed (ALLOW)'],
    ],
    pending: [
      { host: 'rtb.adsrv.example', cat: 'ADS', src: 'discovery' },
      { host: 'evt.push-metrics.example', cat: 'PUSH', src: 'discovery' },
      { host: 'crash.logsink.example', cat: 'LOG', src: 'discovery' },
      { host: 'cdn.adnet-24.example', cat: 'ADS', src: 'discovery' },
      { host: 'panel.remote-ctl.example', cat: 'CONTROL', src: 'discovery' },
    ],
    pool: [
      ['trk.measure-7.example', 'TRACKERS'], ['ads.bidstream.example', 'ADS'], ['push.onesig-relay.example', 'PUSH'],
      ['logs.sentry-mirror.example', 'LOG'], ['c2.dropzone-9.example', 'C2'], ['ovl.popup-host.example', 'CONTROL'],
      ['stat.collector-42.example', 'TRACKERS'], ['ads.promo-net.example', 'ADS'], ['push.mipush-relay.example', 'PUSH'],
      ['logs.bugsnag-mirror.example', 'LOG'], ['c2.beacon-11.example', 'C2'], ['ovl.float-ad.example', 'CONTROL'],
    ],
    allowHosts: ['dns.mullvad.net', 'dns.quad9.net', 'connectivitycheck.gstatic.com', 'captive.vendor.example'],
    modeRows: [
      ['NORMAL', 'Normal / no mode'], ['STREAM_MODE', 'Stream Mode'], ['STREAM_HOLD', 'Stream Hold VPN'],
      ['LOCKDOWN', 'Lockdown'], ['ISOLATION_BOX', 'Isolation Box'],
    ],
    limits: [
      'Sealing writes one DNS BLOCK rule per host — it stops an app resolving a name; it cannot stop a direct IP connection (that is what the cut is for).',
      'Only classified candidates are sealed (Discovery rows, or a host that matches a known tracker / ad / push / log / C2 indicator). Generic hosts seen in the DNS log are found but left alone.',
      'A pinned Stream Hold room host is never sealed, and a cut is skipped when the attacker host is one of those endpoints.',
      'While a hold runs, seals stay in RAM only (zero-log + write guard) and are persisted when the hold stops.',
      'The sweep runs inside the VpnService loop — the process that is already alive 24×7. It stops when the VPN is off or the process is killed; the anti battery kill restart order brings it back.',
      'A scan of every source is O(hosts) in memory per sweep: batched to one Room transaction per sweep, never per packet.',
    ],
    doctrine: 'A sinkhole is only as good as its list. The app already finds candidates in the background (Discovery, the DNS log, the flow log, the stream classifier) and already has a one-tap Seal All — but nothing seals them by itself and the sinkhole_auto_seal pref is never read. The total scanner closes that gap: it sweeps every source continuously, classifies what it finds, seals every candidate in every mode, and never touches the pinned room.',
    findings: [
      { id: 'SK-01', sev: 'P0', title: 'sinkhole_auto_seal exists as a pref and nothing reads it', evidence: 'PreferencesRepository:167 SINKHOLE_AUTO_SEAL = booleanKey("sinkhole_auto_seal"), getter :688; FirewallPreferences.sinkholeAutoSealEnabled (:130, :470, :1806); round-trips through backup (:9534, :9965) — no UI toggle and no engine/UI reader anywhere in 290 sources', fix: 'wire it: one toggle that arms the auto-seal sweep, default ON, read by the sealer (SinkholeAutoSeal.shouldSeal)' },
      { id: 'SK-02', sev: 'P1', title: 'Sealing is manual only: discovery keeps finding hosts, nothing seals them', evidence: 'FirewallRepository.sealAllPendingSinkholes (:5945) is called only from FirewallViewModel.sealAllPendingSinkholes (:7750) ← SetupFixAction.SEAL_ALL_SINKHOLES (case 19, :6983) and the "Seal All (N)" button in TrafficMonitorScreenKt:5045; SetupAuditEngine:291 flags unsealed_sinkhole_items', fix: 'seal on discovery + on a timer, keep the one-tap as fallback' },
      { id: 'SK-03', sev: 'P1', title: 'No shared classifier / host key between the four sources', evidence: 'Discovery rows (DiscoveredTrackerEntity), DNS log qnames, flow dnames and DnsBlocklistEntity("host","TRACKERS",…) each keep their own string; host cleaning exists only inside the seal lambda (FirewallRepository$sealAllPendingSinkholes$2) and the category is a raw String on the row (NetFvpDatabase:133)', fix: 'one normalise(host) + typed SinkholeCat enum + indicator classifier used by scan AND seal' },
      { id: 'SK-04', sev: 'P1', title: 'No mode coverage — the seal path knows nothing about Stream Hold / Lockdown / Isolation', evidence: 'no reference to streamHold / lockdown / isolation in sealAllPendingSinkholes or the Discovery writer; the prototype suspended the attack sinkhole in hold (round 6)', fix: 'seal in every mode; never seal a pinned room host; skip a cut aimed at a pinned endpoint' },
      { id: 'SK-05', sev: 'P1', title: 'Nothing scans on a timer — the sinkhole is a snapshot, not a loop', evidence: 'AvCloudUpdateJobService:273 setPeriodic(86400000) · CleanerAutoScanJobService:265 setPeriodic(86400000) + setRequiresBatteryNotLow(true) · FirewallWatchdogJobService:156 setPeriodic(900000) — no job or coroutine sweeps sinkhole candidates while the VPN runs', fix: 'sweep inside the VpnService loop (30–60 s), resume it from the anti-battery-kill restore order, let the 15-min job cover Doze' },
      { id: 'SK-06', sev: 'P2', title: 'Sealing is a Room write and must respect the hold write guard', evidence: 'sealAllPendingSinkholes writes DnsBlocklistEntity rows; round 7 WriteGuardPolicy forbids DB writes during a hold (zero-log ring only)', fix: 'collect candidates in RAM during a hold, one transaction per sweep otherwise, persist the hold-time seals on release' },
      { id: 'SK-07', sev: 'P2', title: 'Category is a free-form String, so a typo is silent', evidence: 'DnsBlocklistEntity(host, "TRACKERS", false, false, false, 28, null) in NetFvpDatabase:133', fix: 'enum SinkholeCat (TRACKERS, ADS, PUSH, LOG, C2, CONTROL) + a test that every hint maps to a cat' },
      { id: 'SK-08', sev: 'OK', title: 'What already exists and is reused', evidence: 'sealAllPendingSinkholes() returns a count; SetupAuditEngine:291 flags unsealed_sinkhole_items WARNING with a working fix; TrafficMonitorScreen "Seal All (N)" (:5045); DnsBlocklistEntity has a category column; Discovery runs in the background', fix: 'keep the one-tap, put the loop behind it' },
    ],
  };

  // Round 8c — attack prevention: DDoS, mining, phishing/fake page ("paging"), load, virus, malware.
  // Findings TH-01…TH-07 in 13-SINKHOLE-THREAT-PREVENTION.md. Mirrors feature/guard/ThreatPreventionPolicy.kt.
  const MINING_PORTS = [3333, 14444, 45700, 9999, 14433, 3357, 4028, 20580, 20581];
  const MINING_HOSTS = ['pool.minexmr.com', 'xmrpool.eu', 'supportxmr.com', 'mine.c3pool.com', 'stratum.braiins.com', 'eth.pool.minergate.com', 'minexmr.com', 'monero.hashvault.pro', 'nanopool.org', '2miners.com'];
  const C2_PORTS = [4444, 1337, 31337, 6667, 6660, 6661, 6662, 6663, 6664, 6665, 6666, 6668, 6669, 9001, 9050, 1080, 8333];
  const THREAT_BRANDS = ['facebook', 'instagram', 'whatsapp', 'paypal', 'gmail', 'google', 'apple', 'amazon', 'netflix', 'binance', 'paytm', 'phonepe', 'sbi', 'hdfc', 'icici', 'telegram', 'tiktok', 'steam', 'microsoft', 'outlook'];
  const THREATS = [
    { id: 'DDOS', name: 'DDoS / flood', sub: 'SYN, UDP, ICMP and DNS query floods',
      evidence: 'prefs.ddosProtectionEnabled + ddosPpsThreshold exist (FirewallPreferences:665/670, backup :9823) but are read only by SecurityImpactGuard:119 (score) and SetupAuditEngine:296 (flaw) — no reader in RuleEvaluator or the packet loop',
      ports: [], hosts: [], sim: 'SYN flood · 1 400 pps from 203.0.113.66',
      mech: ['per-source pps > threshold → every packet dropped (token bucket, 1 s window)', 'source cut for 15 min, doubling to 60 on repeat, /24 null-routed', 'half-open SYN cap per source (no SYN cookies on a tun device)', 'DNS query flood → one in-flight query per UID, rest dropped'],
      limit: 'A phone cannot absorb a real volumetric flood — the carrier link saturates before the tun sees it. This stops a flood aimed at the device or a hotspot from one or a few sources.' },
    { id: 'MINING', name: 'Mining / cryptojacking', sub: 'stratum pools, miner SDKs, CPU theft',
      evidence: 'BlocklistCategory.CRYPTO_MINERS("Crypto-Miners") + RuleEvaluator:581 category.equals("CRYPTO_MINERS") ? prefs.getCategoryCryptoEnabled() — the category exists, the ports do not',
      ports: MINING_PORTS, hosts: MINING_HOSTS, sim: 'stratum+tcp to pool.minexmr.com:3333',
      mech: ['stratum ports 3333/14444/45700/9999/14433/3357/4028 blocked in both directions', 'pool hosts sinkholed → 0.0.0.0 (CRYPTO_MINERS)', 'app that opens a mining port is flagged: CPU, heat, battery drain', 'no pool ever receives a share'],
      limit: 'A miner that speaks plain HTTPS to a pool on 443 looks like any other flow; the host list is what catches that, and a private pool is not on any list.' },
    { id: 'PHISH', name: 'Phishing / fake page', sub: 'homograph, punycode, lookalike login & in-app WebView pages',
      evidence: 'prefs.blockHomographPhishingDns + RuleEvaluator:22 PHISHING_BRAND_KEYWORDS — read only by MalwareAntivirusEngine:2144 and SecurityImpactGuard:95 (score)',
      ports: [], hosts: [], sim: 'open faceb00k-verify.example/login',
      mech: ['lookalike / punycode (xn--) host of a known brand → 0.0.0.0 before the page is fetched', 'typo-squat score on the registrable domain (edit distance + brand token)', 'javascript: / file:// / intent: schemes blocked in the hardened WebView', 'certificate mismatch and plaintext login form → banner'],
      limit: 'A VPN sees the name, not the page. A real page on a real domain with a valid certificate cannot be judged from DNS — the block list and the homograph score are the whole defence.' },
    { id: 'LOAD', name: 'Load attack', sub: 'connection & resource exhaustion: slowloris, half-open, DNS flood',
      evidence: 'no pref for this; the caps it needs live in the round-7 write guard (ring, trimRing) and NetworkAndAppMonitor (connection accounting)',
      ports: [], hosts: [], sim: '420 half-open connections from one UID',
      mech: ['connection table capped per UID (96); oldest idle connection evicted', 'half-open (SYN seen, no ACK) capped at 64 per UID', 'one DNS query in flight per UID, 250 ms pacing', 'log ring trimmed to 64 kB on memory pressure (round 7 trimRing)'],
      limit: 'An app that keeps its sockets and stays inside the caps will still use the phone; the cap only stops it from taking the whole tunnel.' },
    { id: 'VIRUS', name: 'Virus / trojan drop', sub: 'APK, .exe, .scr, .apk-in-zip from a non-store host',
      evidence: 'MalwareAntivirusEngine + CloudThreatUpdater (round 7 X-09: unsigned feeds, followRedirects(true)) + the install receiver (PackageInstallReceiver)',
      ports: [], hosts: [], sim: 'GET http://free-cleaner.apk.evil.example/app.apk',
      mech: ['executable extensions over HTTP/HTTPS from a non-store host → blocked before the first byte', 'host must be in the malware feed or fail the installer-trust list (DeviceSecurityAuditor.TRUSTED_INSTALLERS)', 'known hash → verdict shown (Trojan.Dropper.Gen)', 'install from an unknown installer → quarantine flag on the new UID'],
      limit: 'Rootless, the app cannot scan the inside of another app; it can stop the download and flag the installer. A trojan that arrives through the Play Store or sideloaded before install is out of reach.' },
    { id: 'MALWARE', name: 'Malware C2 / botnet', sub: 'beacon, DNS tunnel, DGA and fast-flux callbacks',
      evidence: 'prefs.blockCloudC2Abuse read only by MalwareAntivirusEngine:2145 (brief) + SecurityImpactGuard; RuleEvaluator has the block-cloud-C2 gate but no UI writes it',
      ports: C2_PORTS, hosts: ['c2.dropzone-9.example', 'beacon-11.example', 'panel.remote-ctl.example'], sim: 'beacon to c2.dropzone-9.example:4444 every 30 s',
      mech: ['C2 host sinkholed (0.0.0.0) and its source cut for 15 min', 'C2 ports 4444/1337/31337/6660-6669/9001/9050/1080 blocked', 'DGA score: ≥ 6 NXDOMAIN answers in 60 s from one UID → UID flagged', 'DNS tunnel heuristic: > 40 subdomains / TXT in 60 s → dropped'],
      limit: 'A bot that beacons over ordinary HTTPS to a domain nobody has listed yet is indistinguishable from a normal connection. The sinkhole is only as good as its feed.' },
  ];

  window.NETFVP_DATA = {
    ACTIONS: ACTIONS, BY_ID: BY_ID, GROUPS: GROUPS, NAV_ACTIONS: NAV_ACTIONS,
    defaultValues: defaultValues, stateLabel: stateLabel,
    NET_CATS: NET_CATS, NET_BY_ID: NET_BY_ID, NET_GROUPS: NET_GROUPS, KIND_TO_GROUP: KIND_TO_GROUP,
    NET_SWITCHABLE: NET_SWITCHABLE, netDefaults: netDefaults, netMasterState: netMasterState,
    netToggleMaster: netToggleMaster, netSetMaster: netSetMaster,
    ISO_MODES: ISO_MODES, PERM_DOMAINS: PERM_DOMAINS, PERM_FILTERS: PERM_FILTERS, PERM_PRESETS: PERM_PRESETS,
    PRESET_DOMAINS: PRESET_DOMAINS, READINESS: READINESS,
    SIGNALS: SIGNALS, SIGNAL_BY_ID: SIGNAL_BY_ID, STREAM_PRESETS: STREAM_PRESETS, STREAM_REQS: STREAM_REQS,
    STREAM_WARNINGS: STREAM_WARNINGS, classify: classify, PROTO_WHERE: PROTO_WHERE,
    DEFAULTS: DEFAULTS, HOME_SSIDS: HOME_SSIDS, effectiveNet: effectiveNet, newAppDefault: newAppDefault,
    decideNet: decideNet, netMatrix: netMatrix, defaultBlockedCount: defaultBlockedCount, newAppVerdict: newAppVerdict,
    SHARED_UIDS: SHARED_UIDS, LOG_SEED: LOG_SEED, IP_NAMES: IP_NAMES, DNS_SEED: DNS_SEED,
    DOMAIN_SEED: DOMAIN_SEED, HOSTS_DEMO: HOSTS_DEMO, TILES: TILES, PORT_NAMES: PORT_NAMES,
    ANTI_PUSH: ANTI_PUSH, pushKind: pushKind, pushEvaluate: pushEvaluate, pushCoverage: pushCoverage,
    ANTI_KICK: ANTI_KICK, VPN_STATES: VPN_STATES, LIVE_ROOM: LIVE_ROOM, LIVE_HOLD_END: LIVE_HOLD_END, holdClassify: holdClassify,
    FB_TRACKERS: FB_TRACKERS, BG_TRACKERS: BG_TRACKERS, UNSECURED_PORTS: UNSECURED_PORTS, HOLD_PROFILE: HOLD_PROFILE, holdProfileCount: holdProfileCount,
    ATTACK: ATTACK, PARANOID: PARANOID, IP_ECHO_HOSTS: IP_ECHO_HOSTS, STUN_PORTS: STUN_PORTS, DNS_PLAIN_PORT: DNS_PLAIN_PORT, DOT_PORT: DOT_PORT, FINGERPRINT_HOSTS: FINGERPRINT_HOSTS, ZERO_TRACE_NOTE: ZERO_TRACE_NOTE, AD_BLOCKLIST: AD_BLOCKLIST, AD_ID_HOSTS: AD_ID_HOSTS, AD_NOTE: AD_NOTE,
    FOOTPRINT: FOOTPRINT, fpId: fpId, WRITE_GUARD: WRITE_GUARD, writePlan: writePlan, HARDENING: HARDENING, backupMeter: backupMeter,
    ANTI_BATTERY: ANTI_BATTERY,
    SINKHOLE: SINKHOLE,
    THREATS: THREATS, MINING_PORTS: MINING_PORTS, MINING_HOSTS: MINING_HOSTS, C2_PORTS: C2_PORTS, THREAT_BRANDS: THREAT_BRANDS,
  };
})();
```

### `src/app.js`

```js
/* NetFVP Super — reference build (v2 prototype) : app.js
 * Vanilla JS, no dependencies. State + render + actions.
 * Mirrors the Kotlin kit: AppOverflow, NetworkCatalog, IsolationWifiPolicy, PermissionManager, StreamSafeMode.
 */
(function () {
  'use strict';
  const D = window.NETFVP_DATA;
  const $proto = document.getElementById('proto');

  // ------------------------------------------------------------------ helpers
  function esc(s) {
    return String(s).replace(/[&<>"]/g, function (c) { return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c]; });
  }
  function hash(s) { let h = 0; for (let i = 0; i < s.length; i++) { h = ((h << 5) - h + s.charCodeAt(i)) | 0; } return Math.abs(h); }
  function uid() { return Math.random().toString(36).slice(2, 9); }
  function now() { return Date.now(); }
  function fmtTime(ms) {
    const s = Math.max(0, Math.floor(ms / 1000));
    const m = Math.floor(s / 60), sec = s % 60;
    return (m < 10 ? '0' : '') + m + ':' + (sec < 10 ? '0' : '') + sec;
  }
  function shortHash(s) {
    const h = hash(s).toString(16).padStart(8, '0');
    return (h + hash(s + 'x').toString(16).padStart(8, '0') + hash('y' + s).toString(16).padStart(8, '0') + 'sha256-ref').slice(0, 64);
  }

  // ------------------------------------------------------------------ permission spec
  const PERM_SPEC = {
    CAMERA_MIC: [['android.permission.CAMERA', 'Camera'], ['android.permission.RECORD_AUDIO', 'Microphone']],
    LOCATION: [['android.permission.ACCESS_FINE_LOCATION', 'Fine location'], ['android.permission.ACCESS_BACKGROUND_LOCATION', 'Background location']],
    SMS_CALL_LOG: [['android.permission.READ_SMS', 'Read SMS'], ['android.permission.READ_CALL_LOG', 'Read call log']],
    CONTACTS_PHONE: [['android.permission.READ_CONTACTS', 'Read contacts'], ['android.permission.READ_PHONE_STATE', 'Phone state']],
    STORAGE_MEDIA: [['android.permission.READ_MEDIA_IMAGES', 'Photos & videos'], ['android.permission.MANAGE_EXTERNAL_STORAGE', 'All files']],
    SENSORS_NEARBY: [['android.permission.BLUETOOTH_SCAN', 'Nearby devices'], ['android.permission.BODY_SENSORS', 'Body sensors']],
    SPECIAL_ELEVATED: [['android.permission.SYSTEM_ALERT_WINDOW', 'Display over other apps'], ['android.permission.BIND_ACCESSIBILITY_SERVICE', 'Accessibility service']],
    NETWORK_IDENTITY: [['android.permission.READ_PHONE_STATE', 'Phone state'], ['android.permission.GET_ACCOUNTS', 'Accounts on device']],
  };

  // ------------------------------------------------------------------ seed apps
  const APP_SEED = [
    { pkg: 'com.vendor.live', name: 'Vendor Live', color: '#f472b6', glyph: 'VL', iso: true, domains: ['CAMERA_MIC', 'LOCATION', 'STORAGE_MEDIA', 'SPECIAL_ELEVATED', 'NETWORK_IDENTITY'], over: { applyRules: true, allowBackground: false, allowScreenOff: false, blockAdsPerApp: true }, blocked24h: 148 },
    { pkg: 'com.whatsapp', name: 'WhatsApp', color: '#22c55e', glyph: 'WA', domains: ['CONTACTS_PHONE', 'CAMERA_MIC', 'LOCATION', 'STORAGE_MEDIA', 'SMS_CALL_LOG'], over: { applyRules: true, allowScreenOff: true }, blocked24h: 12 },
    { pkg: 'com.instagram.android', name: 'Instagram', color: '#e1306c', glyph: 'IG', domains: ['CAMERA_MIC', 'LOCATION', 'STORAGE_MEDIA', 'SENSORS_NEARBY', 'SPECIAL_ELEVATED', 'NETWORK_IDENTITY'], over: {}, blocked24h: 311 },
    { pkg: 'com.android.chrome', name: 'Chrome', color: '#3b82f6', glyph: 'CH', sys: true, domains: ['LOCATION', 'STORAGE_MEDIA', 'CAMERA_MIC', 'SENSORS_NEARBY'], over: {}, blocked24h: 6 },
    { pkg: 'com.bank.app', name: 'SecureBank', color: '#0ea5e9', glyph: 'SB', domains: ['SMS_CALL_LOG', 'CONTACTS_PHONE', 'CAMERA_MIC', 'NETWORK_IDENTITY'], over: { isPaymentApp: true }, blocked24h: 0 },
    { pkg: 'com.spotify.music', name: 'Spotify', color: '#1db954', glyph: 'SP', domains: ['STORAGE_MEDIA', 'LOCATION', 'SENSORS_NEARBY'], over: {}, blocked24h: 44 },
    { pkg: 'org.telegram.messenger', name: 'Telegram', color: '#38bdf8', glyph: 'TG', domains: ['CONTACTS_PHONE', 'CAMERA_MIC', 'STORAGE_MEDIA', 'SENSORS_NEARBY'], over: {}, blocked24h: 3 },
    { pkg: 'com.google.android.gms', name: 'Google Play services', color: '#a78bfa', glyph: 'GP', sys: true, core: true, domains: ['LOCATION', 'CONTACTS_PHONE', 'NETWORK_IDENTITY', 'SENSORS_NEARBY'], over: {}, blocked24h: 0 },
    { pkg: 'com.oem.bloat', name: 'OEM Bloat', color: '#94a3b8', glyph: 'OB', sys: true, domains: ['LOCATION', 'SMS_CALL_LOG', 'SPECIAL_ELEVATED', 'STORAGE_MEDIA'], over: {}, blocked24h: 97 },
    { pkg: 'com.example.game', name: 'Tap Heroes', color: '#f59e0b', glyph: 'TH', domains: ['STORAGE_MEDIA', 'CONTACTS_PHONE', 'SENSORS_NEARBY', 'SPECIAL_ELEVATED'], over: {}, blocked24h: 205 },
    { pkg: 'com.tool.sideload', name: 'Sideload Tool', color: '#ef4444', glyph: 'ST', sideload: true, iso: true, domains: ['SPECIAL_ELEVATED', 'STORAGE_MEDIA', 'CAMERA_MIC', 'LOCATION'], over: {}, blocked24h: 22 },
    { pkg: 'com.delivery.app', name: 'QuickBite', color: '#fb7185', glyph: 'QB', domains: ['LOCATION', 'STORAGE_MEDIA', 'CAMERA_MIC', 'NETWORK_IDENTITY'], over: {}, blocked24h: 58 },
    // Round 5 — the shared-UID pair for Vendor Live (android:sharedUserId="com.vendor.shared")
    { pkg: 'com.vendor.live.tv', name: 'Vendor Live TV', color: '#c084fc', glyph: 'VT', domains: ['STORAGE_MEDIA', 'SENSORS_NEARBY', 'NETWORK_IDENTITY'], over: {}, blocked24h: 9, sharedUid: 'com.vendor.shared' },
  ];

  // Round 5 — extra seed apps (shared-UID partner of GMS) appended once, then de-duplicated by pkg
  const APP_SEED_EXTRA = [
    { pkg: 'com.google.android.gsf', name: 'Google Services Framework', color: '#818cf8', glyph: 'GF', sys: true, core: true, domains: ['NETWORK_IDENTITY'], over: {}, blocked24h: 0, sharedUid: 'com.google.uid.shared' },
  ];
  function allSeeds() {
    const seen = {};
    return APP_SEED.filter(function (a) { if (seen[a.pkg]) return false; seen[a.pkg] = true; return true; }).concat(APP_SEED_EXTRA);
  }
  function sharedUidOf(pkg) { return (D.SHARED_UIDS[pkg] && D.SHARED_UIDS[pkg].shared) || null; }
  function seedApp(a) {
    const vals = D.defaultValues();
    Object.keys(a.over || {}).forEach(function (k) { vals[k] = a.over[k]; });
    return {
      pkg: a.pkg, name: a.name, color: a.color, glyph: a.glyph, sys: !!a.sys, core: !!a.core, sideload: !!a.sideload,
      iso: !!a.iso, vals: vals, entries: buildEntries(a.domains), blocked24h: a.blocked24h || 0,
      custom: Object.keys(a.over || {}).length > 0, sharedUid: sharedUidOf(a.pkg),
    };
  }

  function buildEntries(domains) {
    const out = [];
    domains.forEach(function (d) {
      (PERM_SPEC[d] || []).forEach(function (p) {
        const h = hash('perm:' + p[0]);
        const granted = (h % 4) !== 0;
        const allowed = (h % 5) !== 0;
        out.push({ p: p[0], label: p[1], domain: d, granted: granted, allowed: allowed, drift: granted && !allowed && (h % 2 === 0) });
      });
    });
    return out;
  }

  const LIVE_PROFILE_DEFAULT = {
    paranoid: true, overlay: true, popup: true, push: true, notif: true, bgTrackers: true, fb: true, portscan: true,
    // keep the stream alive
    keepalive: true, dnsfreeze: true, handover: true, priority: true, noUpdate: true,
    // ad block + advertising ID — not allowed in this mode
    adblock: true, adId: true,
    // zero IP trace · zero log · no fingerprinting · no tracing
    zeroLog: true, noMeta: true, tls13: true, dohOnly: true, noStun: true, noIcmp: true, noLeak: true, ttlNorm: true,
    // round 7 — anti-footprint: tier A (local) on, tier B (proxy) OFF because it breaks certificate pinning
    dns0x20: true, ednsPad: true, uniformAnswer: true, uaCanon: false, ja3Norm: false, proxyEgress: false,
    // round 7 — stream resilience
    fastPath: true, tcpTune: true, wifiLowLatency: true, quicMedia: true, noPortalProbe: true, tls13Peek: true, trimRing: true, watchdogDefer: true,
  };
  const WRITE_GUARD_DEFAULT = { on: true, noDb: true, noDnsPersist: true, noPcap: true, ringOnly: true, noPrefs: true, noJobs: true, noWidget: true, noExport: true };
  const HARD_DEFAULT = { debug: false, tooling: false, widget: false, directBoot: false, vault: false, applock: false, backupV4: false, lockout: false, feed: false, footprint: true, write: true, underlying: false, export: false, pbkdf2: false, perms: false, i18n: false };
  // Round 8 — anti battery kill (see 12-ANTI-BATTERY-KILL.md / feature/guard/AntiBatteryKillPolicy.kt)
  const BATT_DEFAULT = { on: true, fgs: true, watchdog: true, exitInfo: true, standbyAware: true, holdLatch: true, modeGuard: true, bootRestart: true, oem: false, alert: true, bucket: 'ACTIVE', doze: false, saver: false };
  const FILES_NEVER_EXPORTED = ['pinSalt', 'pinHash', 'vaultPatternSalt', 'vaultPatternHash'];
  function freshState() {
    const apps = allSeeds().map(seedApp);
    return {
      view: 'home', sheet: null, apps: apps,
      net: D.netDefaults(),
      defaults: Object.assign({}, D.DEFAULTS),
      tiles: { main: true, lockdown: false, filter: false, graph: false },
      // Round 6 — VPN switch, anti-kick, anti-push, live hold
      vpn: { on: true, state: 'ON', antiKick: true, reconnect: true, alert: true, blockOtherVpn: true, warnAlwaysOn: true, warnBattery: true, attempts: 0, revokedAt: 0, rearmAt: 0, lastReason: null, alwaysOn: false, batteryOk: true, competingVpn: false },
      push: { global: true, mqtt: true, overlay: true, exempt: [] },
      attack: { on: true, autoSeal: true, scan24x7: true, sinkholed: [], scans: 0, suppressed: 0,
        pending: D.SINKHOLE.pending.map(function (p) { return { host: p.host, cat: p.cat, src: p.src }; }),
        sealed: [], sealedTotal: 0, sweeps: 0, lastSweepAt: 0, sealByMode: {}, lastScan: null, discCursor: 0 },
      live: { on: true, mode: false, antiEnd: true, pinIp: true, freeze: true, room: null, state: 'IDLE', startedAt: 0, endedAt: 0, blockedEnds: 0, endHost: '', endPath: '',
        profile: Object.assign({}, LIVE_PROFILE_DEFAULT),
        writeGuard: Object.assign({}, WRITE_GUARD_DEFAULT),
        writes: { minutes: 0, skipped: 0, bytes: 0, ram: 0, written: 0, last: null } },
      hard: Object.assign({}, HARD_DEFAULT),
      fp: { ran: false },
      batt: Object.assign({}, BATT_DEFAULT, { kills: [], last: null }),
      threat: { ddos: true, mining: true, phish: true, load: true, virus: true, malware: true, counts: {}, last: null, events: 0 },
      logsheet: null,
      log: makeLog(),
      iso: { mode: 'ALLOWLIST', session: true, wifiAllowed: { 'com.vendor.live': true }, airgap: false, bgLan: true, stripAds: true, cleartext: true, ipLoc: true, proxy: false, wipe: true, leaks: 27 },
      perms: { tab: 'INSTALLED', filter: 'ALL', query: '', expanded: {}, preset: 'TRACKERS_LOC_OVERLAY', scope: 'ALL_NON_CORE', sort: 'risk', gaps: { PHONE_STATE: false, NOTIFICATIONS: true, USAGE_ACCESS: true, BATTERY_UNRESTRICTED: true } },
      stream: { active: false, pkg: null, startedAt: 0, autoExitMin: 0, preset: 'STREAM_SAFE', counters: {}, hosts: [], test: 'api2.vendor.com/v2/overlay/popup', reqs: { VPN: true, NOTIF: true, DND: false, OVERLAY: false, BATTERY: true, PHONE: false } },
      searchApp: '', focus: null, toast: null, dialog: null, undo: null,
    };
  }

  // Round 5 — access/DNS log + domain rules (mirrors feature/log/FlowLogModel.kt, feature/domain/DomainRuleSet.kt)
  function makeLog() {
    const t0 = Date.now();
    return {
      tab: 'ACCESS', decision: 'ALL', app: null, query: '', filtering: false, showNames: false, notify: false,
      rows: D.LOG_SEED.map(function (r) {
        return { pkg: r[0], ipv: r[1], proto: r[2], daddr: r[3], dport: r[4], allowed: r[5], count: r[6], sent: r[7], received: r[8], at: t0 - r[9] * 60000, dname: D.IP_NAMES[r[3]] || null };
      }),
      dns: D.DNS_SEED.map(function (r) { return { qname: r[0], pkg: r[1], count: r[2] }; }),
      domains: D.DOMAIN_SEED.map(function (r) { return { host: r[0], mode: r[1], pkg: r[2] || null }; }),
      hostsText: '',
    };
  }

  // Old saved states may predate new seed apps / new flags: reconcile instead of discarding.
  function mergeApps(saved) {
    const byPkg = {};
    (saved || []).forEach(function (a) { if (a && a.pkg) byPkg[a.pkg] = a; });
    return allSeeds().map(function (seed) {
      const fresh = seedApp(seed);
      const old = byPkg[seed.pkg];
      if (!old) return fresh;
      old.vals = Object.assign(D.defaultValues(), old.vals || {});
      old.entries = old.entries || fresh.entries;
      if (old.custom === undefined) {
        const defs = D.defaultValues();
        old.custom = Object.keys(old.vals).some(function (k) { return defs[k] !== undefined && old.vals[k] !== defs[k]; });
      }
      old.custom = !!old.custom;
      old.sharedUid = fresh.sharedUid;
      if (old.color === undefined) old.color = fresh.color;
      if (old.glyph === undefined) old.glyph = fresh.glyph;
      return old;
    });
  }

  let S = freshState();
  S.stream.counters = zeroCounters();
  S.stream.hosts = seedHosts();

  function zeroCounters() { const c = {}; D.SIGNALS.forEach(function (s) { c[s.id] = 0; }); return c; }
  function seedHosts() {
    return [
      { host: 'pull-hls.sd-rtn.com', path: '/live/room-88.m3u8', signal: 'MEDIA_CDN', verdict: 'allow', n: 412 },
      { host: 'rtm.somevendor.com', path: '/heartbeat', signal: 'MEDIA_CONTROL', verdict: 'allow', n: 38 },
      { host: 'api2.vendor.com', path: '/v2/overlay/popup', signal: 'OVERLAY_CONFIG', verdict: 'block', n: 12 },
      { host: 'api2.vendor.com', path: '/user/verify-otp', signal: 'PIN_CHALLENGE', verdict: 'block', n: 3 },
      { host: 'popup.bigo.tv', path: '/', signal: 'OVERLAY_CONFIG', verdict: 'block', n: 5 },
      { host: 'rtm.statscollector.sd-rtn.com', path: '/', signal: 'TELEMETRY', verdict: 'block', n: 41 },
      { host: 'fcm.googleapis.com', path: '/', signal: 'PUSH_CONTROL', verdict: 'block', n: 7 },
      { host: 'new-cdn-edge.vendor.com', path: '/edge/9', signal: 'UNKNOWN', verdict: 'allow', n: 9 },
    ];
  }
  S.stream.hosts.forEach(function (h) { S.stream.counters[h.signal] = (S.stream.counters[h.signal] || 0) + h.n; });

  // persistence
  const LSKEY = 'netfvp-ref-v2';
  function save() {
    try {
      const zero = zeroLogHeld();
      const copy = JSON.parse(JSON.stringify({
        view: S.view, apps: S.apps, net: S.net, iso: S.iso, perms: S.perms, stream: S.stream, searchApp: S.searchApp,
        defaults: S.defaults, tiles: S.tiles, domains: zero ? [] : S.log.domains,
        vpn: S.vpn, push: S.push, live: S.live, attack: S.attack,
        hard: S.hard, fp: S.fp,
        batt: S.batt,
        threat: S.threat,
        zeroLog: zero,
        logFlags: zero ? undefined : { decision: S.log.decision, app: S.log.app, filtering: S.log.filtering, showNames: S.log.showNames, notify: S.log.notify },
      }));
      localStorage.setItem(LSKEY, JSON.stringify(copy));
    } catch (e) { /* sandbox */ }
  }
  function load() {
    try {
      const raw = localStorage.getItem(LSKEY);
      if (!raw) return;
      const o = JSON.parse(raw);
      if (!o || !o.apps || !o.apps.length) return;
      S.apps = mergeApps(o.apps); S.net = Object.assign({}, D.netDefaults(), o.net || {}); S.iso = o.iso || S.iso; S.perms = o.perms || S.perms; S.stream = o.stream || S.stream; S.searchApp = o.searchApp || '';
      S.defaults = Object.assign({}, D.DEFAULTS, o.defaults || {});
      S.tiles = Object.assign({}, S.tiles, o.tiles || {});
      S.vpn = Object.assign({}, S.vpn, o.vpn || {});
      S.push = Object.assign({}, S.push, o.push || {});
      S.attack = Object.assign({}, S.attack, o.attack || {});
      S.attack.pending = S.attack.pending || []; S.attack.sealed = S.attack.sealed || []; S.attack.sealByMode = S.attack.sealByMode || {};
      S.attack.sinkholed = S.attack.sinkholed || []; S.attack.sweeps = S.attack.sweeps || 0; S.attack.sealedTotal = S.attack.sealedTotal || 0;
      if (S.attack.autoSeal === undefined) S.attack.autoSeal = true;
      if (S.attack.scan24x7 === undefined) S.attack.scan24x7 = true;
      S.attack.discCursor = S.attack.discCursor || 0;
      S.live = Object.assign({}, S.live, o.live || {});
      S.live.profile = Object.assign({}, LIVE_PROFILE_DEFAULT, S.live.profile || {});
      S.live.writeGuard = Object.assign({}, WRITE_GUARD_DEFAULT, S.live.writeGuard || {});
      S.live.writes = Object.assign({ minutes: 0, skipped: 0, bytes: 0, ram: 0, written: 0, last: null }, S.live.writes || {});
      S.hard = Object.assign({}, HARD_DEFAULT, o.hard || {});
      S.fp = Object.assign({ ran: false }, o.fp || {});
      S.batt = Object.assign({}, BATT_DEFAULT, o.batt || {});
      S.batt.kills = S.batt.kills || []; S.batt.doze = !!S.batt.doze; S.batt.saver = !!S.batt.saver;
      S.threat = Object.assign({ ddos: true, mining: true, phish: true, load: true, virus: true, malware: true, counts: {}, last: null, events: 0 }, o.threat || {});
      S.threat.counts = S.threat.counts || {};
      if (S.vpn.rearmAt) S.vpn.rearmAt = 0; // never resume a stale reconnect timer from an old session
      if (o.domains && o.domains.length) S.log.domains = o.domains;
      if (o.logFlags) S.log = Object.assign(S.log, o.logFlags);
      S.stream.counters = S.stream.counters || zeroCounters();
    } catch (e) { /* ignore */ }
  }
  load();

  // ------------------------------------------------------------------ derived
  function appByPkg(pkg) { return S.apps.filter(function (a) { return a.pkg === pkg; })[0] || null; }
  function protectionsOn(app) { let n = 0; D.ACTIONS.forEach(function (a) { if (app.vals[a.flag]) n++; }); return n; }
  function plainSummary(app) {
    const nets = [];
    if (app.vals.allowWifi) nets.push('Wi-Fi');
    if (app.vals.allowSim1) nets.push('SIM 1');
    if (app.vals.allowSim2) nets.push('SIM 2/eSIM');
    if (app.vals.allowOtherNetwork) nets.push('Ethernet/other');
    const st = [];
    st.push(app.vals.allowForeground ? 'open' : 'blocked in foreground');
    st.push(app.vals.allowBackground ? 'background ok' : 'background sealed');
    if (!app.vals.applyRules) st.push('rules OFF (bypass)');
    return (nets.length ? nets.join(', ') : 'no network') + ' · ' + st.join(' · ');
  }
  function isoWifiAllowed(pkg) { return S.iso.mode === 'ALLOWLIST' && !!S.iso.wifiAllowed[pkg]; }
  function isoFingerprint() {
    const allowed = Object.keys(S.iso.wifiAllowed).filter(function (k) { return S.iso.wifiAllowed[k]; }).sort().join(',');
    return shortHash(['v2', 'iso', S.iso.mode, allowed, S.iso.airgap, S.iso.bgLan, S.iso.stripAds, S.iso.cleartext, S.iso.ipLoc, S.iso.proxy, S.iso.wipe].join('|'));
  }
  function permCounts(app) {
    let cut = 0, drift = 0, granted = 0;
    app.entries.forEach(function (e) { if (e.granted) granted++; if (e.granted && !e.allowed) cut++; if (e.drift && !e.allowed) drift++; });
    return { cut: cut, drift: drift, granted: granted };
  }
  function streamProfile() {
    const p = D.STREAM_PRESETS.filter(function (x) { return x.id === S.stream.preset; })[0] || D.STREAM_PRESETS[0];
    return p;
  }
  function streamAllows(signal) {
    const p = streamProfile();
    const blockedDefault = D.SIGNAL_BY_ID[signal] ? D.SIGNAL_BY_ID[signal].block : false;
    if (signal === 'MEDIA_CDN' || signal === 'MEDIA_CONTROL' || signal === 'AUTH' || signal === 'DRM_LICENSE') return true;
    if (signal === 'INTEGRITY_CHECK') return true;
    if (signal === 'UNKNOWN') return !p.mediaOnly;
    if (signal === 'PUSH_CONTROL') return false;
    return !blockedDefault;
  }

  // ------------------------------------------------------------------ round 5: defaults, UID groups, domain rules
  function appPolicy(a) { return { vals: a.vals, custom: !!a.custom }; }
  function netDecide(a, kind, screen) { return D.decideNet(S.defaults, appPolicy(a), { kind: kind, screen: screen || 'ON' }); }
  function relatedApps(a) {
    if (!a.sharedUid) return [a];
    const rel = S.apps.filter(function (x) { return x.sharedUid === a.sharedUid; });
    return rel.length > 1 ? rel : [a];
  }
  function isShared(a) { return relatedApps(a).length > 1; }
  function conflictFlag(a) {
    const rel = relatedApps(a);
    if (rel.length < 2) return false;
    return D.ACTIONS.some(function (act) {
      const v = !!rel[0].vals[act.flag];
      return rel.some(function (t) { return !!t.vals[act.flag] !== v; });
    });
  }

  function hostNorm(h) {
    let s = String(h || '').trim().toLowerCase();
    s = s.replace(/^https?:\/\//, '');
    const cut = s.search(/[\/?#]/);
    if (cut >= 0) s = s.slice(0, cut);
    if (s.indexOf('*.') === 0) s = s.slice(2);
    const c = s.indexOf(':');
    if (c >= 0) s = s.slice(0, c);
    while (s.charAt(s.length - 1) === '.') s = s.slice(0, -1);
    return s;
  }
  function hostMatches(pattern, host) {
    const p = String(pattern).trim().toLowerCase(), h = hostNorm(host);
    if (!p || !h) return false;
    if (p.indexOf('*.') === 0) { const suffix = p.slice(1); return h.length > suffix.length && h.slice(-suffix.length) === suffix; }
    return h === p || (h.length > p.length && h.slice(-(p.length + 1)) === '.' + p);
  }
  function hostSpec(d) { const b = d.host.replace(/^\*\./, ''); return (b.split('.').length - 1) * 100 + b.length; }
  // mirrors DomainRuleSet.evaluate(): app allow > app block > global allow > global block, most specific wins
  function domainRuleFor(host, pkg) {
    const m = S.log.domains.filter(function (d) { return hostMatches(d.host, host) && (!d.pkg || d.pkg === pkg); });
    if (!m.length) return { allowed: true, rule: null, reason: 'NO_MATCH' };
    const scoped = m.filter(function (d) { return d.pkg && d.pkg === pkg; });
    function pick(list, mode) { let best = null; list.forEach(function (d) { if (d.mode === mode && (!best || hostSpec(d) > hostSpec(best))) best = d; }); return best; }
    const seq = [[scoped, 'ALLOW', 'APP_ALLOW'], [scoped, 'BLOCK', 'APP_BLOCK'], [m, 'ALLOW', 'GLOBAL_ALLOW'], [m, 'BLOCK', 'GLOBAL_BLOCK']];
    for (let i = 0; i < seq.length; i++) {
      const p = pick(seq[i][0], seq[i][1]);
      if (p) return { allowed: seq[i][1] === 'ALLOW', rule: p, reason: seq[i][2] };
    }
    return { allowed: true, rule: null, reason: 'NO_MATCH' };
  }
  function domainBlocked(host, pkg) { return !domainRuleFor(host, pkg).allowed; }
  function parseHosts(text) {
    const out = [];
    String(text || '').split(/\r?\n/).forEach(function (raw) {
      const line = raw.split('#')[0].trim();
      if (!line) return;
      const parts = line.split(/\s+/);
      if (parts.length < 2) return;
      const sink = parts[0];
      if (sink !== '0.0.0.0' && sink !== '127.0.0.1' && sink !== '::' && sink !== '::1') return;
      for (let i = 1; i < parts.length; i++) {
        const h = hostNorm(parts[i]);
        if (!h || h === 'localhost' || h === 'localhost.localdomain' || h === 'ip6-localhost' || h === 'ip6-loopback' || h === 'local') continue;
        if (out.indexOf(h) < 0) out.push(h);
      }
    });
    return out;
  }
  function addDomainRule(host, mode, pkg) {
    const h = hostNorm(host); if (!h) return false;
    S.log.domains = S.log.domains.filter(function (d) { return !(d.host === h && (d.pkg || null) === (pkg || null)); });
    S.log.domains.push({ host: h, mode: mode, pkg: pkg || null });
    S.log.domains.sort(function (a, b) { return a.host < b.host ? -1 : 1; });
    return true;
  }
  function removeDomainRule(host, pkg) {
    const h = hostNorm(host);
    const before = S.log.domains.length;
    S.log.domains = S.log.domains.filter(function (d) { return !(d.host === h && (d.pkg || null) === (pkg || null)); });
    return S.log.domains.length < before;
  }
  function logHost(r) { return r.dname || D.IP_NAMES[r.daddr] || r.daddr; }
  // Round 6 — the anti-push master switch is part of the verdict, so the log tells the truth.
  // Stream Hold Mode forces the push + overlay + tracker + port blocks on while it runs.
  function holdProf(id) { return !!(S.live.mode && S.live.profile && S.live.profile[id]); }
  function effectivePush() {
    if (holdProf('push')) return Object.assign({}, S.push, { global: true, mqtt: true, overlay: true });
    return S.push;
  }
  function holdBlocksHost(host) {
    const h = String(host || '').toLowerCase();
    // ad block engine + advertising ID: neither is allowed in Stream Hold VPN
    if (holdProf('adId') && D.AD_ID_HOSTS.some(function (x) { return h === x || h.indexOf(x) >= 0; })) return 'HOLD_AD_ID_BLOCKED';
    if (holdProf('adblock') && D.AD_BLOCKLIST.some(function (x) { return h === x || h.indexOf(x) >= 0 || h.endsWith('.' + x); })) return 'HOLD_AD_BLOCKED';
    // zero-IP-trace: IP echo / whoami / fingerprint hosts are dropped while the hold runs
    if (holdProf('noStun') && D.IP_ECHO_HOSTS.some(function (x) { return h === x || h.indexOf(x) >= 0; })) return 'HOLD_NO_STUN';
    if (holdProf('ttlNorm') && D.FINGERPRINT_HOSTS.some(function (x) { return h.indexOf(x) >= 0; })) return 'HOLD_TTL_NORM';
    if (holdProf('fb') && D.FB_TRACKERS.some(function (x) { return h === x || h.indexOf(x) >= 0 || h.endsWith('.' + x); })) return 'HOLD_FB_TRACKER_BLOCKED';
    if (holdProf('bgTrackers') && D.BG_TRACKERS.some(function (x) { return h.indexOf(x) >= 0; })) return 'HOLD_BG_TRACKER_BLOCKED';
    if (holdProf('overlay') && (h.indexOf('overlay.') === 0 || h.indexOf('banner.') === 0 || h.indexOf('float.') === 0 || h.indexOf('popup.') === 0)) return 'HOLD_OVERLAY_BLOCKED';
    if (holdProf('popup') && (h.indexOf('promo.') === 0 || h.indexOf('inappmessaging') >= 0 || h.indexOf('clevertap') >= 0 || h.indexOf('moengage') >= 0)) return 'HOLD_POPUP_BLOCKED';
    return null;
  }
  function holdBlocksPort(port, proto) {
    if (holdProf('portscan') && D.UNSECURED_PORTS[port]) return true;
    if (holdProf('tls13') && port === 80) return true;                        // cleartext HTTP
    if (holdProf('dohOnly') && port === D.DNS_PLAIN_PORT) return true;         // plaintext DNS
    if (holdProf('dohOnly') && port === D.DOT_PORT) return false;              // DoT to the pinned resolver is allowed
    if (holdProf('noStun') && D.STUN_PORTS.indexOf(port) >= 0) return true;    // STUN/TURN reveals the real address
    if (holdProf('noLeak') && (port === 5353 || port === 1900 || port === 137 || port === 139)) return true; // mDNS/SSDP/NetBIOS
    if (proto === 1 && holdProf('noIcmp')) return true;                        // ICMP: traceroute / TTL probe
    return false;
  }
  function zeroLogHeld() { return holdProf('zeroLog'); }
  // ---- Round 7: anti-footprint probe + SSD write prevention (mirror AntiFingerprint.kt / WriteGuardPolicy.kt)
  function fpApplied(row) { return !!(S.live.mode && row.item && S.live.profile[row.item]); }
  function fpProbe() {
    const rows = D.FOOTPRINT.rows, applied = rows.map(fpApplied);
    const before = D.fpId(rows.map(function (r) { return r.surface + '|' + r.raw; }));
    const after = D.fpId(rows.map(function (r, i) { return r.surface + '|' + (applied[i] ? r.held : r.raw); }));
    let normalized = 0, proxyPending = 0, impossible = 0;
    rows.forEach(function (r, i) {
      if (r.tier === 'C') impossible++;
      else if (applied[i]) normalized++;
      else if (r.tier === 'B') proxyPending++;
    });
    return { rows: rows, applied: applied, before: before, after: after, normalized: normalized, proxyPending: proxyPending, impossible: impossible };
  }
  function holdWriteGuard() { return S.live.mode && S.live.writeGuard.on; }
  function writePlanNow(minutes) { return D.writePlan(S.live.writeGuard, !!S.live.mode, minutes || 1); }
  function logBlocked(r) {
    return !r.allowed || domainBlocked(logHost(r), r.pkg)
      || D.pushEvaluate(effectivePush(), { pkg: r.pkg, host: logHost(r), port: r.dport }).blocked
      || !!holdBlocksHost(logHost(r)) || holdBlocksPort(r.dport, r.proto)
      || (holdProf('noLeak') && r.ipv === 6);
  }
  function logProtoLabel(r) { return r.proto === 6 ? 'TCP' : (r.proto === 17 ? 'UDP' : 'IP' + r.proto); }
  function logPortLabel(r) { return D.PORT_NAMES[r.dport] || String(r.dport); }
  function fmtBytes(n) { if (n >= 1e6) return (n / 1e6).toFixed(1) + ' MB'; if (n >= 1e3) return Math.round(n / 1e3) + ' kB'; return n + ' B'; }
  function ago(ms) { const s = Math.max(0, Math.floor((now() - ms) / 1000)); return s < 60 ? s + 's' : (s < 3600 ? Math.floor(s / 60) + 'm' : Math.floor(s / 3600) + 'h'); }

  // ------------------------------------------------------------------ round 6 helpers
  // VPN switch (mirrors feature/tunnel/VpnSwitch.kt)
  function vpnInfo() { return D.VPN_STATES[S.vpn.state] || D.VPN_STATES.OFF; }
  function kickBackoff(n) { const b = D.ANTI_KICK.backoff; return b[Math.max(0, Math.min(b.length - 1, n))]; }
  // anti-kick (mirrors feature/guard/AntiKickPolicy.kt readiness)
  function antiKickGaps() {
    const v = S.vpn, g = [];
    if (!v.antiKick) g.push('Anti-kick watchdog is off');
    else if (!v.reconnect) g.push('Reconnect on revoke is off — a revoke is only reported');
    if (!v.alwaysOn) g.push('Always-on VPN is off in Android Settings');
    if (!v.batteryOk) g.push('Battery use is not Unrestricted');
    if (v.blockOtherVpn && v.competingVpn) g.push('A competing VPN app is installed');
    if (v.lastReason === 'RETRIES_EXHAUSTED') g.push('Reconnect gave up after the attempt cap — start the VPN by hand');
    return g;
  }
  function antiKickStatus() {
    const gaps = antiKickGaps();
    if (!S.vpn.antiKick) return { status: 'DISARMED', headline: 'Disarmed — nothing will restart the VPN if it is kicked', gaps: gaps };
    return { status: gaps.length ? 'DEGRADED' : 'ARMED', headline: gaps.length ? 'Armed with gaps — recovery may fail' : 'Armed — a revoke or a dead tunnel is rebuilt automatically', gaps: gaps };
  }

  // ------------------------------------------------------------------ round 8 helpers: anti battery kill
  // Mirrors feature/guard/AntiBatteryKillPolicy.kt — targets APP / MODES / VPN_FW, readiness, recovery plan.
  const BATT_BUCKETS = ['ACTIVE', 'WORKING_SET', 'FREQUENT', 'RARE', 'RESTRICTED'];
  function batteryOpt() { return !!S.vpn.batteryOk; }
  function battRank() { const i = BATT_BUCKETS.indexOf(S.batt.bucket); return i < 0 ? 0 : i; }
  function battCtx() {
    return { opt: batteryOpt(), alwaysOn: !!S.vpn.alwaysOn, fwOn: !!S.vpn.on, vpnUp: S.vpn.state === 'ON', streamOn: !!S.stream.active,
      holdActive: !!S.live.mode, holdState: S.live.state, lockdown: !!S.tiles.lockdown, isolOn: !!S.iso.session };
  }
  function battModesLabel(c) {
    const m = [];
    if (c.streamOn) m.push('Stream Mode');
    if (c.holdActive) m.push('Stream Hold');
    if (c.lockdown) m.push('Lockdown');
    if (c.isolOn) m.push('Isolation Box');
    return m.length ? m.join(' · ') : 'no mode armed right now';
  }
  function battReadiness() {
    const b = S.batt, c = battCtx(), out = [];
    // APP — the process itself
    const ga = [];
    if (b.on) {
      if (!c.opt) ga.push('battery use is not Unrestricted — "Fix Battery" has no handler (AB-01)');
      if (!b.fgs) ga.push('no foreground-service restart guard');
      if (!b.exitInfo) ga.push('no death-cause detection: a kill leaves no trace');
      if (!b.standbyAware) ga.push('Doze / standby bucket is not read');
      if (battRank() >= 4) ga.push('bucket RESTRICTED: Android refuses background FGS starts');
      else if (battRank() === 3) ga.push('bucket RARE: jobs only in the maintenance window');
      if (b.saver) ga.push('battery saver is on: jobs and network restricted');
      if (b.doze) ga.push('device is in Doze: alarms and jobs deferred');
    }
    out.push({ id: 'APP', label: 'App process', sub: 'kill cause recorded · restart guard · exemptions', status: !b.on ? 'DISARMED' : (ga.length ? 'DEGRADED' : 'ARMED'), gaps: ga });
    // MODES — Stream Mode, Stream Hold, Lockdown, Isolation Box
    const gm = [];
    if (b.on) {
      if (!b.holdLatch) gm.push('no hold latch: a kill ends Stream Hold silently');
      if (!b.modeGuard) gm.push('no mode guard: lockdown / Isolation Box / stream shields are not re-asserted');
      if (!b.bootRestart) gm.push('boot receiver only starts the VPN when autoStartOnBoot is on');
      if (!c.opt) gm.push('battery use is not Unrestricted');
      if (battRank() >= 3) gm.push('bucket ' + b.bucket + ' defers the restart');
      if (b.doze) gm.push('Doze: the restart waits for the maintenance window');
    }
    out.push({ id: 'MODES', label: 'Modes · ' + battModesLabel(c), sub: 'hold latch · mode guard · boot restart', status: !b.on ? 'DISARMED' : (gm.length ? 'DEGRADED' : 'ARMED'), gaps: gm });
    // VPN + firewall pref
    const gv = [];
    if (!c.fwOn) gv.push('VPN shield is OFF — nothing to keep alive');
    if (b.on) {
      if (!b.watchdog) gv.push('watchdog gate is inverted: it only restarts when autoStartOnBoot is on (AB-02)');
      if (!c.opt) gv.push('battery use is not Unrestricted');
      if (!c.alwaysOn) gv.push('Always-on VPN is off: a process kill leaves the tunnel down');
      if (battRank() >= 4) gv.push('bucket RESTRICTED: the persisted job never runs while idle');
      if (b.doze) gv.push('Doze: the watchdog waits for the maintenance window');
    }
    out.push({ id: 'VPN_FW', label: 'VPN tunnel + firewall pref', sub: 'always-on rebind · fixed watchdog · isFirewallEnabled', status: !b.on ? 'DISARMED' : (gv.length ? 'DEGRADED' : 'ARMED'), gaps: gv });
    return out;
  }
  function battOverall() {
    if (!S.batt.on) return { status: 'DISARMED', headline: 'Disarmed — a battery kill takes the tunnel and every mode with it' };
    const rd = battReadiness();
    const gaps = rd.reduce(function (n, t) { return n + t.gaps.length; }, 0);
    return { status: gaps ? 'DEGRADED' : 'ARMED', headline: gaps ? gaps + ' gap' + (gaps === 1 ? '' : 's') + ' — the OS can still end the tunnel or a mode' : 'Armed — exemption, restart, hold latch, mode guard, death-cause and the fixed watchdog are in place' };
  }
  function battAssets() {
    const b = S.batt, c = battCtx(), rows = [];
    rows.push({ id: 'app', name: 'App process', badge: !b.on ? 'UNGUARDED' : ((b.fgs && b.exitInfo) ? 'WATCHED' : 'AT RISK'), cls: (b.on && b.fgs && b.exitInfo) ? 'st-live' : 'st-partial', note: !b.on ? 'master arm is off' : (b.exitInfo ? 'kill cause recorded · in-process restart cannot fire on a process kill' : 'a kill leaves no trace and no alert') });
    rows.push({ id: 'stream', name: 'Stream Mode', badge: !c.streamOn ? 'IDLE' : (b.modeGuard && b.on ? 'RE-ARMED' : 'DROPPED'), cls: !c.streamOn ? 'st-by-design' : ((b.modeGuard && b.on) ? 'st-live' : 'st-missing'), note: 'per-app stream columns survive in the DB; DND / overlay / anti-popup shields need the new process' });
    rows.push({ id: 'hold', name: 'Stream Hold VPN', badge: !c.holdActive ? 'IDLE' : (b.holdLatch && b.on ? 'RESUMED' : 'ENDS SILENTLY'), cls: !c.holdActive ? 'st-by-design' : ((b.holdLatch && b.on) ? 'st-live' : 'st-missing'), note: 'latched: room, pinned endpoints, holdActiveAt, held-or-holding state' });
    rows.push({ id: 'lockdown', name: 'Lockdown', badge: !c.lockdown ? 'OFF' : (b.modeGuard && b.on ? 'RE-ASSERTED' : 'REVERTED'), cls: !c.lockdown ? 'st-by-design' : ((b.modeGuard && b.on) ? 'st-live' : 'st-missing'), note: 'prefs.isLockdownMode is on disk; the tile and the rule set are re-applied from it' });
    rows.push({ id: 'iso', name: 'Isolation Box', badge: !c.isolOn ? 'OFF' : (b.modeGuard && b.on ? 'RE-ARMED' : 'DISARMED'), cls: !c.isolOn ? 'st-by-design' : ((b.modeGuard && b.on) ? 'st-live' : 'st-missing'), note: 'isolation_session_active + IsolationBoxService (specialUse FGS, stopWithTask=false)' });
    rows.push({ id: 'vpn', name: 'VPN tunnel', badge: c.alwaysOn ? 'OS REBINDS' : (b.watchdog && b.on ? 'WATCHDOG' : 'STAYS DOWN'), cls: (c.alwaysOn || (b.watchdog && b.on)) ? 'st-live' : 'st-missing', note: c.alwaysOn ? 'Always-on VPN + SUPPORTS_ALWAYS_ON: Android re-binds the service itself' : 'nothing restarts us without always-on except the watchdog job' });
    rows.push({ id: 'fw', name: 'Firewall pref', badge: (c.alwaysOn || (b.watchdog && b.on)) ? 'REWRITTEN ON' : 'HALF-UP RISK', cls: (c.alwaysOn || (b.watchdog && b.on)) ? 'st-live' : 'st-partial', note: 'prefs.isFirewallEnabled stays true across a kill — the shield reads ON while the tunnel is gone' });
    return rows;
  }
  function battSimLabel(what) { const s = D.ANTI_BATTERY.sims.filter(function (x) { return x[0] === what; })[0]; return s ? s[1] : what; }
  function battKillsToday() { const t = now() - 86400000; return (S.batt.kills || []).filter(function (k) { return k.at >= t; }).length; }
  function battStep(list, code, ok, text) { list.push({ code: code, ok: !!ok, text: text }); }
  function battSim(what) {
    const b = S.batt, v = S.vpn, steps = [];
    const fatal = what === 'forcestop';
    const env = what === 'doze' || what === 'bucket' || what === 'saver';
    const dies = what === 'process' || what === 'hibernate';
    if (what === 'doze') b.doze = true;
    if (what === 'saver') b.saver = true;
    if (what === 'bucket') b.bucket = 'RESTRICTED';
    if (!b.on) {
      b.last = { what: what, at: now(), recovered: false, steps: [{ code: 'AB_DISARMED', ok: false, text: 'Master arm is off: the kill is not detected, nothing is restarted, the mode is not re-asserted' }] };
      b.kills.unshift({ at: now(), what: what, label: battSimLabel(what), recovered: false });
      toast(battSimLabel(what) + ' — anti battery kill is OFF: nothing was restored');
      return b.last;
    }
    const c = battCtx();
    let recovered = false;
    // 1) tunnel + firewall pref
    if (c.fwOn) {
      if (fatal) {
        v.state = 'KILLED';
        battStep(steps, 'AB_FORCE_STOP', false, 'force-stop: Android clears every job and alarm and blocks restarts until you open the app — isFirewallEnabled stays true, so the shield reads ON with no tunnel (half-up)');
      } else if (env) {
        recovered = true;
        battStep(steps, 'AB_TUNNEL_HELD', true, 'the foreground service is not killed — the tunnel stays up' + ((what === 'doze' || battRank() >= 4) ? ', but jobs and inexact alarms wait for the maintenance window' : ''));
      } else if (c.alwaysOn) {
        recovered = true;
        battStep(steps, 'AB_ALWAYS_ON', true, 'Android re-bound the service from Always-on VPN (android.net.VpnService.SUPPORTS_ALWAYS_ON=true) — no user action, and with "Block connections without VPN" there is no leak window');
      } else if (b.watchdog) {
        vpnRevoked('BATTERY_KILL');
        recovered = v.state === 'RECONNECTING' || v.state === 'ON';
        battStep(steps, 'AB_WATCHDOG_REARM', recovered, recovered
          ? 'corrected watchdog: the persisted job restarts the tunnel whenever isFirewallEnabled (today it is gated on autoStartOnBoot && prepare()!=null) — attempt ' + v.attempts + ' of ' + D.ANTI_KICK.maxAttempts + ', backoff ' + kickBackoff(v.attempts - 1) + ' s'
          : 'the watchdog was asked to rebuild but the tunnel stayed down: ' + (v.antiKick ? 'reconnect on revoke is off' : 'anti-kick is off'));
      } else {
        v.state = 'KILLED';
        battStep(steps, 'AB_WATCHDOG_GATE', false, 'watchdog gate is still inverted (shouldRun = !isFirewallEnabled || autoStartOnBoot): isFirewallEnabled stays true forever and nothing brings the tunnel back');
      }
      if (c.alwaysOn && fatal) battStep(steps, 'AB_ALWAYS_ON', false, 'Always-on VPN does not survive force-stop — Android keeps the app stopped until it is launched again');
      if (what === 'hibernate' && !fatal && !c.alwaysOn && b.watchdog) battStep(steps, 'AB_OEM_DEFER', false, 'OEM hibernate: the persisted job does not run until the device is unlocked');
    } else {
      battStep(steps, 'AB_SHIELD_OFF', false, 'the VPN shield was already OFF — there is no tunnel to keep alive');
    }
    // 2) death cause + alert
    if (dies || fatal) {
      battStep(steps, 'AB_EXIT_INFO', b.exitInfo, b.exitInfo
        ? 'ActivityManager.getHistoricalProcessExitReasons → REASON_SIGNALED / REASON_LOW_MEMORY (API 30+) + heartbeat gap "tunnel down 4 min 12 s"'
        : 'the kill is invisible: no ApplicationExitInfo read, no heartbeat file — the shield shows ON and nobody knows why');
      battStep(steps, 'AB_KILL_ALERT', b.alert, b.alert ? 'notification + log: "Android killed the firewall at ' + fmtTime(now()) + ' — ' + battSimLabel(what) + '"' : 'the user is never told the firewall died');
    }
    // 3) Stream Hold
    if (S.live.mode) {
      if (b.holdLatch && !fatal) {
        S.live.resumed = (S.live.resumed || 0) + 1;
        battStep(steps, 'AB_HOLD_LATCH', true, 'hold latch: room ' + ((S.live.room && S.live.room.roomId) || '—') + ', its ' + ((S.live.room && S.live.room.endpoints.length) || 0) + ' pinned endpoints and holdActiveAt were on disk → hold resumed (' + S.live.state + ', resume #' + S.live.resumed + ')');
      } else {
        S.live.mode = false; S.live.state = 'IDLE'; S.live.room = null; S.live.endedAt = 0; S.live.blockedEnds = 0; S.live.endHost = ''; S.live.endPath = '';
        S.log.rows = S.log.rows.filter(function (r) { return !r.hold; });
        battStep(steps, 'AB_HOLD_LOST', false, fatal ? 'force-stop: nothing is left to resume from — Stream Hold ends without a word and the RAM ring is gone' : 'no hold latch: Stream Hold ended silently and the held room is the app\'s business again');
      }
    }
    // 4) modes: lockdown tile, isolation session, stream shields
    if (fatal || !b.modeGuard) {
      if (S.iso.session) { S.iso.session = false; battStep(steps, 'AB_MODE_GUARD', false, 'Isolation Box session (isolation_session_active) is not re-asserted — the box is disarmed'); }
      if (S.tiles.lockdown) { S.tiles.lockdown = false; battStep(steps, 'AB_MODE_GUARD', false, 'Lockdown reverted to OFF — the block-all kill switch is not re-armed'); }
      if (S.stream.active) battStep(steps, 'AB_MODE_GUARD', false, 'Stream Mode: DND / overlay / anti-popup shields are not re-armed on the new process');
    } else {
      battStep(steps, 'AB_MODE_GUARD', true, 'mode guard re-asserts from prefs on restart: lockdown ' + (c.lockdown ? 'ON' : 'off') + ' · Isolation Box ' + (c.isolOn ? 'armed' : 'off') + ' · Stream Mode ' + (c.streamOn ? 'on' : 'off'));
    }
    // 5) boot restart + OEM guide
    if (dies || fatal) {
      battStep(steps, 'AB_BOOT_RESTART', b.bootRestart, b.bootRestart
        ? 'BOOT_COMPLETED + MY_PACKAGE_REPLACED restart the firewall, the Isolation Box and the last armed mode (today the receiver only starts the VPN when autoStartOnBoot && prepare()==null)'
        : 'the boot receiver is gated on autoStartOnBoot: after a reboot the firewall stays down');
      battStep(steps, 'AB_OEM_GUIDE', b.oem, b.oem
        ? 'OEM guide shown for the detected vendor: autostart ON, battery "No restrictions", never-sleeping list, lock in recents'
        : 'no OEM guide (MIUI/HyperOS, One UI, ColorOS, OxygenOS, EMUI, OriginOS): ' + D.ANTI_BATTERY.oem.length + ' known system killers can still hibernate the process');
    }
    b.last = { what: what, at: now(), recovered: recovered, steps: steps };
    b.kills.unshift({ at: now(), what: what, label: battSimLabel(what), recovered: recovered });
    if (b.kills.length > 20) b.kills.length = 20;
    toast(battSimLabel(what) + (recovered ? ' → tunnel restored' : ' → tunnel down') + ' · ' + steps.filter(function (s) { return !s.ok; }).length + ' gap' + (steps.filter(function (s) { return !s.ok; }).length === 1 ? '' : 's') + ' shown');
    return b.last;
  }
  function vpnRevoked(reason) {
    const v = S.vpn, K = D.ANTI_KICK;
    v.revokedAt = now(); v.lastReason = reason;
    if (!v.antiKick) { v.state = 'REVOKED'; v.attempts = 0; v.rearmAt = 0; toast('VPN revoked · anti-kick is OFF — the tunnel stays down until you turn it on'); return; }
    v.attempts += 1;
    if (!v.reconnect) { v.state = 'REVOKED'; v.rearmAt = 0; toast('VPN revoked · reconnect is off — reported only (attempt ' + v.attempts + ' of ' + K.maxAttempts + ')'); return; }
    if (v.attempts > K.maxAttempts) {
      v.state = 'REVOKED'; v.on = false; v.rearmAt = 0; v.lastReason = 'RETRIES_EXHAUSTED';
      toast('Gave up after ' + K.maxAttempts + ' attempts — the off-switch is now written (isFirewallEnabled=false)');
      return;
    }
    const delay = kickBackoff(v.attempts - 1);
    v.rearmAt = now() + delay * 1000;
    v.state = delay === 0 ? 'ON' : 'RECONNECTING';
    toast(delay === 0 ? 'VPN slot taken — tunnel rebuilt automatically (attempt ' + v.attempts + ' of ' + K.maxAttempts + ')'
      : 'VPN slot taken — rebuilding in ' + delay + ' s (attempt ' + v.attempts + ' of ' + K.maxAttempts + ')');
  }
  // ---------------------------------------------------------------- round 8b: sinkhole (attack cut + auto-seal + 24x7 total scanner)
  // Works in EVERY mode. Mirrors feature/guard/SinkholeAutoSeal.kt + AttackSinkholePolicy.kt.
  function attackAllowed() { return S.attack.on; }
  function sinkholeModeId() {
    if (S.live.mode) return 'STREAM_HOLD';
    if (S.stream.active) return 'STREAM_MODE';
    if (S.tiles.lockdown) return 'LOCKDOWN';
    if (S.iso.session) return 'ISOLATION_BOX';
    return 'NORMAL';
  }
  function sinkholeModeLabel(id) {
    const r = D.SINKHOLE.modeRows.filter(function (m) { return m[0] === id; })[0];
    return r ? r[1] : id;
  }
  function sinkholePinned() {
    const set = {};
    if (S.live.mode && S.live.room) S.live.room.endpoints.forEach(function (e) { set[hostNorm(e.host)] = true; });
    return set;
  }
  function sinkholeAllowedSet() {
    const set = {};
    D.SINKHOLE.allowHosts.forEach(function (h) { set[hostNorm(h)] = true; });
    (S.push.exempt || []).forEach(function (h) { set[hostNorm(h)] = true; });
    return set;
  }
  function sinkholeRule(host) {
    const h = hostNorm(host);
    for (let i = 0; i < S.log.domains.length; i++) { const d = S.log.domains[i]; if (!d.pkg && d.host === h) return d; }
    return null;
  }
  function sinkholeCatLabel(c) {
    const r = D.SINKHOLE.cats.filter(function (x) { return x[0] === c; })[0];
    return r ? r[1] : c;
  }
  // indicator classifier — a host is a candidate only when it can be classified
  const SINKHOLE_HINTS = [
    ['TRACKERS', /analytics|telemetry|metric|measure|track|collector|stats|scorecard|app-measurement|adjust\.com|appsflyer/],
    ['ADS', /(^|[.-])(ad|ads|adnet|adserver|adservice|doubleclick|bidstream|rtb|promo-net|adnxs|adsrv)([.-]|$)/],
    ['PUSH', /push|fcm\.googleapis|mtalk|xmpush|mipush|onesignal|onesig|jpush|getui|heytapmobi/],
    ['LOG', /crash|sentry|bugsnag|logsink|log-va|firebaselogging|flurry|instabug|appcenter/],
    ['C2', /(^|[.-])(c2|beacon|dropzone|exfil)([.-]|$)/],
    ['CONTROL', /popup|popup-host|overlay|float-ad|remote-ctl|inapp|in-app/]
  ];
  function sinkholeClassify(host) {
    const h = hostNorm(host);
    if (!h || h.indexOf('.') < 0) return null;
    const inList = function (arr) { return !!arr && arr.some(function (x) { return hostMatches(x, h); }); };
    if (inList(D.AD_ID_HOSTS)) return 'TRACKERS';
    if (inList(D.FB_TRACKERS)) return 'TRACKERS';
    if (inList(D.BG_TRACKERS)) return 'TRACKERS';
    if (inList(D.FINGERPRINT_HOSTS)) return 'TRACKERS';
    if (inList(D.IP_ECHO_HOSTS)) return 'TRACKERS';
    if (inList(D.AD_BLOCKLIST)) return 'ADS';
    for (let i = 0; i < SINKHOLE_HINTS.length; i++) if (SINKHOLE_HINTS[i][1].test(h)) return SINKHOLE_HINTS[i][0];
    return null;
  }
  // the total scanner: every source, deduped, classified, verdicted
  function sinkholeScan() {
    const pinned = sinkholePinned(), allowed = sinkholeAllowedSet(), map = {};
    function add(host, cat, src, trusted) {
      const h = hostNorm(host);
      if (!h || h.indexOf('.') < 0) return;
      const c = trusted ? cat : sinkholeClassify(h);
      if (!c) return;
      const cur = map[h];
      if (cur) { if (cur.srcs.indexOf(src) < 0) cur.srcs.push(src); return; }
      map[h] = { host: h, cat: c, srcs: [src] };
    }
    (S.attack.pending || []).forEach(function (p) { add(p.host, p.cat, 'discovery', true); });
    S.log.dns.forEach(function (q) { add(q.qname, null, 'dnslog', false); });
    S.log.rows.forEach(function (r) { if (r.dname) add(r.dname, null, 'flows', false); });
    S.stream.hosts.forEach(function (h) {
      const c = h.signal === 'TELEMETRY' ? 'TRACKERS' : (h.signal === 'PUSH_CONTROL' ? 'PUSH' : ((h.signal === 'OVERLAY_CONFIG' || h.signal === 'SESSION_CUT') ? 'CONTROL' : null));
      if (c) add(h.host, c, 'stream', true);
    });
    (S.attack.sinkholed || []).forEach(function (x) { add(x.host, 'C2', 'cuts', true); });
    S.log.domains.forEach(function (d) { if (d.host.indexOf('*') < 0) add(d.host, d.cat || sinkholeClassify(d.host), 'rules', true); });
    const hosts = Object.keys(map).sort().map(function (h) {
      const x = map[h], rule = sinkholeRule(h);
      let verdict = 'SEAL';
      if (pinned[h]) verdict = 'PINNED';
      else if (rule && rule.mode === 'BLOCK') verdict = 'SEALED';
      else if (rule && rule.mode === 'ALLOW') verdict = 'ALLOWED';
      else if (allowed[h]) verdict = 'ALLOWED';
      return { host: h, cat: x.cat, srcs: x.srcs, verdict: verdict };
    });
    const counts = { SEAL: 0, SEALED: 0, PINNED: 0, ALLOWED: 0 };
    hosts.forEach(function (x) { counts[x.verdict] += 1; });
    return { hosts: hosts, counts: counts, candidates: hosts.filter(function (x) { return x.verdict === 'SEAL'; }), at: now() };
  }
  function autoSealRun(trigger) {
    const a = S.attack;
    if (!a.on || !a.autoSeal) return { sealed: 0, ran: false };
    const scan = sinkholeScan(), mode = sinkholeModeId(), inHold = mode === 'STREAM_HOLD';
    const done = [];
    scan.candidates.forEach(function (x) {
      addDomainRule(x.host, 'BLOCK', null);
      const rule = sinkholeRule(x.host);
      if (rule && inHold) rule.hold = true;   // RAM-only while a hold runs (zero-log + write guard)
      done.push(x.host);
      a.sealed.unshift({ host: x.host, cat: x.cat, at: now(), mode: mode, trigger: trigger, ram: inHold });
    });
    if (done.length) {
      a.sealedTotal += done.length;
      a.sealByMode[mode] = (a.sealByMode[mode] || 0) + done.length;
      a.pending = (a.pending || []).filter(function (p) { return done.indexOf(hostNorm(p.host)) < 0; });
      if (a.sealed.length > 80) a.sealed.length = 80;
    }
    const bySrc = {};
    scan.hosts.forEach(function (x) { x.srcs.forEach(function (s) { bySrc[s] = (bySrc[s] || 0) + 1; }); });
    a.lastScan = { at: now(), mode: mode, trigger: trigger, total: scan.hosts.length, candidates: scan.candidates.length, sealed: done.length, pinned: scan.counts.PINNED, allowed: scan.counts.ALLOWED, bySrc: bySrc };
    return { sealed: done.length, ran: true, mode: mode };
  }

  // ---------------------------------------------------------------- round 8c: attack prevention, 6 classes
  // DDoS · mining · phishing/fake page · load · virus · malware (mirrors feature/guard/ThreatPreventionPolicy.kt)
  function threatKey(id) { return String(id || '').toLowerCase(); }
  function threatArmed(id) { return !!S.threat[threatKey(id)]; }
  function threatArmedCount() { return D.THREATS.filter(function (t) { return threatArmed(t.id); }).length; }
  function threatSim(id) {
    const T = D.THREATS.filter(function (t) { return t.id === id; })[0];
    if (!T) return null;
    const on = threatArmed(id), steps = [], S0 = D.ATTACK.sample;
    function step(code, ok, text) { steps.push({ code: code, ok: ok, text: text }); }
    if (!on) {
      step('TH_OFF', false, T.name + ' prevention is OFF — this class is only logged, nothing is blocked or cut');
      sinkholeRow(S0.ip, 'attack-sample.example', 80, 'not blocked', { scan: true });
    } else if (id === 'DDOS') {
      step('TH_RATE_LIMIT', true, 'token bucket: 1 400 pps from ' + S0.ip + ' > ' + attackPps() + ' pps → every packet from that source dropped inside the 1 s window');
      step('TH_CUT', true, S0.ip + '/24 null-routed for ' + D.ATTACK.blockMinutes + ' min (doubling to ' + D.ATTACK.rampMinutes + ' on repeat)');
      step('TH_SYN_CAP', true, 'half-open SYN cap 64 per source — the phone never allocates 1 400 sockets, RAM stays flat');
      sinkholeRow(S0.ip, S0.host, 443, 'syn flood', { sink: true });
      if (S.attack.on && !S.attack.sinkholed.some(function (x) { return x.ip === S0.ip; })) S.attack.sinkholed.push({ ip: S0.ip, host: S0.host, ports: [80, 443], at: now(), minutes: D.ATTACK.blockMinutes, hits: 1 });
    } else if (id === 'MINING') {
      step('TH_PORT', true, 'stratum port 3333 blocked in both directions (also ' + D.MINING_PORTS.slice(1).join('/') + ')');
      addDomainRule('pool.minexmr.com', 'BLOCK', null);
      step('TH_POOL', true, 'pool.minexmr.com → 0.0.0.0 (CRYPTO_MINERS category) — no share is ever submitted');
      step('TH_CPU', true, 'app com.vendor.live flagged: 41 % CPU, device hot, battery draining — offer "block this app\'s mining ports"');
      sinkholeRow('198.51.100.44', 'pool.minexmr.com', 3333, 'stratum', { sink: true });
    } else if (id === 'PHISH') {
      addDomainRule('faceb00k-verify.example', 'BLOCK', null);
      step('TH_HOMOGRAPH', true, 'faceb00k-verify.example → brand token "facebook" + edit distance 1 → 0.0.0.0 before the page is fetched');
      step('TH_PUNYCODE', true, 'xn-- lookalike check on the registrable domain (punycode decoded and compared to ' + D.THREAT_BRANDS.length + ' brands)');
      step('TH_SCHEME', true, 'javascript: / file:// / intent: blocked in the hardened WebView; plaintext login form → banner');
      sinkholeRow('192.0.2.77', 'faceb00k-verify.example', 443, 'phishing page', { sink: true });
    } else if (id === 'LOAD') {
      step('TH_CONN_CAP', true, 'connection table 420 → capped at 96 per UID; oldest idle connection evicted first');
      step('TH_HALF_OPEN', true, 'half-open (SYN, no ACK) capped at 64 per UID — slowloris sockets are closed after 10 s');
      step('TH_DNS_PACE', true, 'one DNS query in flight per UID, 250 ms pacing → a DNS flood is queued, not amplified');
      step('TH_RING_TRIM', true, 'log ring trimmed to 64 kB on memory pressure (round 7 trimRing) — the tunnel keeps what it needs');
      sinkholeRow(S0.ip, 'load-sample.example', 443, 'slowloris', { scan: true });
    } else if (id === 'VIRUS') {
      addDomainRule('free-cleaner.apk.evil.example', 'BLOCK', null);
      step('TH_EXT', true, '.apk over http from a non-store host → blocked before the first byte');
      step('TH_FEED', true, 'free-cleaner.apk.evil.example is in the malware feed → 0.0.0.0 + source cut');
      step('TH_INSTALLER', true, 'install from an unknown installer (DeviceSecurityAuditor.TRUSTED_INSTALLERS miss) → quarantine flag on the new UID');
      sinkholeRow('203.0.113.120', 'free-cleaner.apk.evil.example', 80, 'trojan apk', { sink: true });
    } else {
      addDomainRule('c2.dropzone-9.example', 'BLOCK', null);
      step('TH_C2_HOST', true, 'c2.dropzone-9.example → C2 list → 0.0.0.0; beacon never reaches the server');
      step('TH_C2_PORT', true, 'TCP 4444 dropped (also ' + D.C2_PORTS.slice(1, 9).join('/') + ') — the port list is not what carries this, the host is');
      step('TH_DGA', true, 'DGA score on that UID: 7 NXDOMAIN in 60 s → UID flagged in the audit');
      step('TH_DNS_TUNNEL', true, 'DNS tunnel heuristic: 46 unique subdomains under one parent in 60 s → queries dropped');
      sinkholeRow('198.51.100.77', 'c2.dropzone-9.example', 4444, 'c2 beacon', { sink: true });
      if (S.attack.on && !S.attack.sinkholed.some(function (x) { return x.ip === '198.51.100.77'; })) S.attack.sinkholed.push({ ip: '198.51.100.77', host: 'c2.dropzone-9.example', ports: [4444], at: now(), minutes: D.ATTACK.blockMinutes, hits: 1 });
    }
    S.threat.counts[id] = (S.threat.counts[id] || 0) + 1;
    S.threat.events = (S.threat.events || 0) + 1;
    S.threat.last = { id: id, at: now(), on: on, steps: steps };
    toast(T.name + (on ? ' → blocked' : ' → only logged') + ' · ' + T.sim);
    return S.threat.last;
  }
  // Paranoid Zero-Trust base: active only while the hold runs and the profile item is on.
  function paranoidActive() { return !!(S.live.mode && S.live.profile && S.live.profile.paranoid); }
  function attackPps() { return paranoidActive() ? D.PARANOID.ddosPps : D.ATTACK.floodPps; }
  function sinkholeCount() { return S.attack.sinkholed.length; }
  function sinkholeRow(ip, host, port, dname, extra) {
    S.log.rows.push(Object.assign({ pkg: 'com.vendor.live', ipv: 4, proto: 6, daddr: ip, dport: port, allowed: false, count: 1, sent: 0, received: 0, at: now(), dname: dname }, extra || {}));
  }
  // live hold (mirrors feature/stream/LiveHoldPolicy.kt)
  function liveRoom() { return S.live.room || D.LIVE_ROOM; }
  function liveHeldMs() { return (S.live.endedAt && S.live.state === 'HELD') ? now() - S.live.endedAt : 0; }
  function liveAddEndRow(host, path, blocked) {
    const ex = S.stream.hosts.filter(function (x) { return x.host === host && x.path === path; })[0];
    if (ex) { ex.n += 1; ex.verdict = blocked ? 'block' : 'allow'; }
    else S.stream.hosts.push({ host: host, path: path, signal: 'SESSION_CUT', verdict: blocked ? 'block' : 'allow', n: 1 });
  }
  // Stream Hold Mode also freezes anti-overlay / anti-popup / anti-push / BG+FB trackers / port-scan on.
  function holdApplyProfile() {
    const pkg = (S.live.room && S.live.room.pkg) || 'com.vendor.live';
    const rows = [
      { host: 'popup.bigo.tv', ip: '34.107.221.82', port: 443, prof: 'overlay' },
      { host: 'api2.vendor.com', ip: '34.107.221.82', port: 443, prof: 'popup' },
      { host: 'connect.facebook.net', ip: '157.240.22.174', port: 443, prof: 'fb' },
      { host: 'graph.facebook.com', ip: '157.240.22.174', port: 443, prof: 'fb' },
      { host: 'app-measurement.com', ip: '142.250.1.99', port: 443, prof: 'bgTrackers' },
      { host: 'appsflyer.com', ip: '52.143.99.7', port: 443, prof: 'bgTrackers' }
    ];
    rows.forEach(function (x) {
      if (!holdProf(x.prof)) return;
      if (S.log.rows.some(function (r) { return r.hold && logHost(r) === x.host && r.dport === x.port; })) return;
      S.log.rows.push({ pkg: pkg, ipv: 4, proto: 6, daddr: x.ip, dport: x.port, allowed: false, count: 1, sent: 0, received: 0, at: now(), dname: x.host, hold: true });
    });
    if (holdProf('portscan')) {
      Object.keys(D.UNSECURED_PORTS).slice(0, 4).forEach(function (port) {
        const name = 'inbound scan · ' + port + '/' + D.UNSECURED_PORTS[port];
        if (S.log.rows.some(function (r) { return r.hold && r.dname === name; })) return;
        S.log.rows.push({ pkg: pkg, ipv: 4, proto: 6, daddr: '0.0.0.0', dport: parseInt(port, 10), allowed: false, count: 1, sent: 0, received: 0, at: now(), dname: name, hold: true });
      });
    }
    if (holdProf('paranoid')) {
      // Zero-Trust default block: an app with no allow-list entry is cut, tracked for FG+BG trackers.
      const zt = [{ pkg: 'com.oem.bloat', host: 'stats.unknown-sdk.example', port: 443 }];
      zt.forEach(function (x) {
        if (S.log.rows.some(function (r) { return r.hold && r.dname === x.host; })) return;
        S.log.rows.push({ pkg: x.pkg, ipv: 4, proto: 6, daddr: '198.51.100.23', dport: x.port, allowed: false, count: 1, sent: 0, received: 0, at: now(), dname: x.host, hold: true, zt: true });
      });
    }
    // ---- round 6.4: zero IP trace / zero log / no fingerprint / no tracing — visible in the log
    const zeroRows = [
      { prof: 'adblock', host: 'pagead2.googlesyndication.com', ip: '142.250.1.155', port: 443, proto: 6 },
      { prof: 'adId', host: 'adid.googleapis.com', ip: '142.250.1.156', port: 443, proto: 6 },
      { prof: 'noStun', host: 'api.ipify.org', ip: '104.26.13.31', port: 443, proto: 6 },
      { prof: 'noStun', host: 'stun.l.google.com', ip: '142.250.1.127', port: 19302, proto: 17 },
      { prof: 'dohOnly', host: 'dns.plaintext.example', ip: '9.9.9.9', port: 53, proto: 17 },
      { prof: 'tls13', host: 'insecure.vendor.com', ip: '34.107.221.82', port: 80, proto: 6 },
      { prof: 'noIcmp', host: 'traceroute probe · ICMP', ip: '203.0.113.66', port: 0, proto: 1 },
      { prof: 'noLeak', host: 'mdns query · 5353', ip: '224.0.0.251', port: 5353, proto: 17 },
      { prof: 'noLeak', host: 'ipv6 leak attempt', ip: '2a00:1450:4001:82a::200e', port: 443, proto: 6, ipv: 6 }
    ];
    zeroRows.forEach(function (x) {
      if (!holdProf(x.prof)) return;
      if (S.log.rows.some(function (r) { return r.hold && r.dname === x.host; })) return;
      S.log.rows.push({ pkg: pkg, ipv: x.ipv || 4, proto: x.proto, daddr: x.ip, dport: x.port, allowed: false, count: 1, sent: 0, received: 0, at: now(), dname: x.host, hold: true, zero: true });
    });
  }
  function streamTimeLeft() {
    if (!S.stream.autoExitMin) return 0;
    return Math.max(0, Math.ceil((S.stream.startedAt + S.stream.autoExitMin * 60000 - now()) / 60000));
  }

  // ------------------------------------------------------------------ actions
  let toastTimer = null;
  function toast(text, undo) {
    S.toast = { text: text, undo: undo || null };
    if (toastTimer) clearTimeout(toastTimer);
    const id = S.toast;
    toastTimer = setTimeout(function () {
      if (S.toast === id) { S.toast = null; render(); }
    }, undo ? 9000 : 4200);
  }
  function applyUndo() {
    const fn = S.toast && S.toast.undo;
    if (fn) { try { fn(); } catch (e) { /* */ } }
    S.toast = null; render();
  }

  function act(kind, d) {
    const a = S.apps.filter(function (x) { return x.pkg === d.pkg; })[0];
    switch (kind) {
      case 'tab': S.view = d.v; S.sheet = null; S.focus = null; break;
      case 'open-app': S.sheet = { type: 'app', pkg: d.pkg, showQuick: false }; S.openGroups = {}; break;
      case 'quick-more': if (S.sheet) S.sheet.showQuick = !S.sheet.showQuick; break;
      case 'close-sheet': S.sheet = null; break;
      case 'toggle-action': {
        const act0 = D.BY_ID[d.id]; if (!act0 || !a) return;
        const old = a.vals[act0.flag];
        if (act0.danger === 2 && !old) { S.dialog = { text: 'Turn ON "' + act0.label + '" for ' + a.name + '? ' + act0.help, ok: function () { setFlag(a, act0, !old); } }; render(); return; }
        setFlag(a, act0, !old);
        break;
      }
      case 'nav': {
        if (!a) return;
        if (d.id === 'nav_permissions') { S.sheet = null; S.view = 'permissions'; S.perms.query = a.name; S.perms.tab = a.sys && !a.core ? 'SYSTEM' : 'INSTALLED'; S.perms.filter = 'ALL'; S.perms.expanded[a.pkg] = true; }
        else if (d.id === 'nav_isolation_box') { a.iso = !a.iso; if (!a.iso) delete S.iso.wifiAllowed[a.pkg]; toast(a.name + (a.iso ? ' is now in the Isolation Box' : ' left the Isolation Box')); }
        else if (d.id === 'nav_isolation_wifi') { toggleIsoWifi(a); }
        else if (d.id === 'nav_stream_mode') { startStream(a.pkg); S.sheet = null; S.view = 'stream'; }
        else if (d.id === 'nav_connections') { toast(a.name + ': ' + a.blocked24h + ' flows blocked in 24 h · ' + a.entries.length + ' permission entries'); }
        else if (d.id === 'nav_rules_sheet') { S.docsOpen = true; toast('All 60 switches are the sections below — use search to jump.'); }
        else if (d.id === 'reset_app') { a.vals = D.defaultValues(); a.custom = false; toast('Reset ' + a.name + ' to defaults (no rule — the Defaults decide again)', null); }
        else if (d.id === 'copy_adb') { toast('Copied ADB script for ' + a.pkg + ' (' + a.entries.length + ' commands)'); }
        else if (d.id === 'view_logs') { toast(a.name + ': last reason codes — STREAM_OVERLAY_BLOCKED x12, STREAM_PIN_BLOCKED x3, ADS_BLOCKED x41'); }
        break;
      }
      case 'app-search': S.searchApp = d.v; S.focus = 'f_appSearch'; render(); return;
      case 'net-master-quick': S.net = D.netToggleMaster(S.net); toast('All networks: ' + (D.netMasterState(S.net).allOn ? 'ON' : (D.netMasterState(S.net).allOff ? 'OFF' : D.netMasterState(S.net).label))); break;
      case 'net-master-top': S.net = D.netToggleMaster(S.net); break;
      case 'net-master': S.net = D.netSetMaster(d.on === '1'); break;
      case 'net-toggle': if (d.id) { S.net[d.id] = !(S.net[d.id] !== false); } break;
      case 'iso-mode': S.iso.mode = d.m; if (d.m !== 'ALLOWLIST') S.iso.wifiAllowed = {}; break;
      case 'iso-wifi': if (a) toggleIsoWifi(a); break;
      case 'iso-inbox': if (a) { a.iso = !a.iso; if (!a.iso) delete S.iso.wifiAllowed[a.pkg]; } break;
      case 'iso-global': S.iso[d.k] = !S.iso[d.k]; break;
      case 'iso-session': S.iso.session = !S.iso.session; break;
      case 'perm-tab': S.perms.tab = d.t; break;
      case 'perm-filter': S.perms.filter = d.f; break;
      case 'perm-preset': S.perms.preset = d.p; break;
      case 'perm-scope': S.perms.scope = d.s; break;
      case 'perm-sort': S.perms.sort = S.perms.sort === 'risk' ? 'name' : 'risk'; break;
      case 'perm-expand': S.perms.expanded[d.pkg] = !S.perms.expanded[d.pkg]; break;
      case 'perm-query': S.perms.query = d.v; S.focus = 'f_permQuery'; render(); return;
      case 'perm-toggle-entry': { if (!a) return; const e = a.entries.filter(function (x) { return x.p === d.p; })[0]; if (!e) return; e.allowed = !e.allowed; if (e.allowed) e.drift = false; toast((e.allowed ? 'Allowed ' : 'Cut ') + e.label + ' for ' + a.name); break; }
      case 'perm-cut-app': { if (!a) return; const snap = a.entries.map(function (e) { return e.allowed; }); a.entries.forEach(function (e) { if (e.granted) e.allowed = false; }); toast('Cut ' + a.name + ' — pilot shows ' + permCounts(a).cut + ' cut permissions', function () { a.entries.forEach(function (e, i) { e.allowed = snap[i]; }); }); break; }
      case 'perm-restore': if (a) { a.entries.forEach(function (e) { e.allowed = true; e.drift = false; }); toast('Restored policies for ' + a.name); } break;
      case 'perm-seal': if (a) { a.vals.applyRules = true; a.vals.allowWifi = false; a.vals.allowSim1 = false; a.vals.allowSim2 = false; a.vals.allowOtherNetwork = false; a.vals.allowBackground = false; a.vals.allowScreenOff = false; toast(a.name + ' network sealed (rules ON, all transports blocked)'); } break;
      case 'perm-bulk': { doBulk(); break; }
      case 'perm-gap': S.perms.gaps[d.id] = !S.perms.gaps[d.id]; break;
      case 'dialog-ok': { const f = S.dialog && S.dialog.ok; S.dialog = null; if (f) f(); break; }
      case 'dialog-cancel': S.dialog = null; break;
      case 'toast-undo': applyUndo(); return;
      case 'toast-close': S.toast = null; S.undo = null; break;
      case 'stream-start': { const pkg = d.pkg || S.stream.pkg || 'com.vendor.live'; startStream(pkg); break; }
      case 'stream-stop': stopStream('Stopped by user'); break;
      case 'stream-preset': S.stream.preset = d.p; if (S.stream.active) applyStreamToApp(); break;
      case 'stream-auto': S.stream.autoExitMin = parseInt(d.m, 10) || 0; break;
      case 'stream-req': S.stream.reqs[d.id] = !S.stream.reqs[d.id]; break;
      case 'stream-test': S.stream.test = d.v; S.focus = 'f_streamTest'; render(); return;
      // ---- Round 5: defaults, tiles, log, domains
      case 'def-toggle': {
        const k = d.k;
        if (k === 'homeOnly') {
          S.defaults.homeSsids = S.defaults.homeSsids.length ? [] : D.HOME_SSIDS.slice();
          toast('Wi-Fi rules ' + (S.defaults.homeSsids.length ? 'only on ' + D.HOME_SSIDS.join(', ') + ' (other Wi-Fi uses mobile rules)' : 'on every SSID'));
        } else {
          S.defaults[k] = !S.defaults[k];
          toast(k + ' ' + (S.defaults[k] ? 'ON' : 'OFF') + ' · new app: ' + D.newAppVerdict(S.defaults));
        }
        break;
      }
      case 'tile': {
        if (!d.id) break;
        S.tiles[d.id] = !S.tiles[d.id];
        const t = D.TILES.filter(function (x) { return x.id === d.id; })[0];
        toast((t ? t.label : d.id) + ' tile ' + (S.tiles[d.id] ? 'ON' : 'OFF') + ' · ' + (t ? t.desc : ''));
        break;
      }
      case 'matrix-cell': {
        if (!a) return;
        const kind = d.kind, sc = d.screen;
        const res = D.decideNet(S.defaults, appPolicy(a), { kind: kind, screen: sc });
        if (sc === 'ON') {
          const key = kind === 'WIFI' ? 'screenWifi' : 'screenMobile';
          if (res.reason === 'SCREEN_ON_ALLOW' && a.vals[key]) { a.vals[key] = false; toast('Removed the per-app screen-on override'); }
          else if (res.reason === 'SCREEN_ON_ALLOW') { toast('Allowed by the global Defaults override — turn it off in Apps → Defaults'); return; }
          else {
            relatedApps(a).forEach(function (t) { t.vals[key] = true; t.custom = true; });
            toast('Allowed on ' + (kind === 'WIFI' ? 'Wi-Fi' : 'mobile') + ' while the screen is on (planned column ' + key + ')');
          }
        } else if (kind === 'WIFI') {
          const nv = !a.vals.allowWifi;
          relatedApps(a).forEach(function (t) { t.vals.allowWifi = nv; t.custom = true; });
          toast('Wi-Fi ' + (nv ? 'allowed' : 'blocked') + ' for ' + a.name);
        } else {
          const nv = !(a.vals.allowSim1 || a.vals.allowSim2);
          relatedApps(a).forEach(function (t) { t.vals.allowSim1 = nv; t.vals.allowSim2 = nv; t.vals.allowOtherNetwork = nv; t.custom = true; });
          toast('Mobile ' + (nv ? 'allowed' : 'blocked') + ' for ' + a.name);
        }
        break;
      }
      case 'log-tab': S.log.tab = d.t; break;
      case 'log-decision': S.log.decision = d.d; break;
      case 'log-app': S.log.app = d.p || null; break;
      case 'log-filtering': S.log.filtering = !S.log.filtering; toast('Filter traffic ' + (S.log.filtering ? 'ON — allowed flows logged, address rules available' : 'OFF — blocked flows only')); break;
      case 'log-names': S.log.showNames = !S.log.showNames; break;
      case 'log-notify': S.log.notify = !S.log.notify; toast('Notify on access ' + (S.log.notify ? 'ON' : 'OFF')); break;
      case 'log-row': S.logsheet = d.k; break;
      case 'log-close': S.logsheet = null; break;
      case 'log-act': doLogAct(d.k, d.a); break;
      case 'dns-toggle': {
        const r = S.log.dns[parseInt(d.i, 10)]; if (!r) break;
        const v = domainRuleFor(r.qname, r.pkg);
        if (!v.allowed) { addDomainRule(r.qname, 'ALLOW', r.pkg); toast('Allowing ' + r.qname + ' for ' + appName(r.pkg) + ' — app rule wins'); }
        else { addDomainRule(r.qname, 'BLOCK', null); toast('Blocking ' + r.qname + ' globally'); }
        break;
      }
      case 'dom-mode': { const dd = S.log.domains[parseInt(d.i, 10)]; if (dd) { dd.mode = dd.mode === 'BLOCK' ? 'ALLOW' : 'BLOCK'; toast(dd.host + ' → ' + dd.mode); } break; }
      case 'dom-remove': { const dd = S.log.domains[parseInt(d.i, 10)]; if (dd) { removeDomainRule(dd.host, dd.pkg); toast('Removed rule for ' + dd.host); } break; }
      case 'hosts-demo': S.log.hostsText = D.HOSTS_DEMO; break;
      case 'hosts-import': {
        const names = parseHosts(S.log.hostsText);
        let added = 0;
        names.forEach(function (nn) { if (!S.log.domains.some(function (x) { return x.host === nn && !x.pkg; })) { addDomainRule(nn, 'BLOCK', null); added++; } });
        toast(added + ' host names imported as BLOCK rules (' + names.length + ' parsed)');
        break;
      }
      case 'stream-host-act': {
        const h = S.stream.hosts[parseInt(d.i, 10)];
        if (!h) return;
        h.verdict = d.dec;
        toast(d.dec === 'block' ? 'Blocked ' + h.host + ' (saved as endpoint rule)' : (d.dec === 'always' ? 'Always allow ' + h.host + ' for this app' : 'Allowed ' + h.host));
        break;
      }
      // ---- Round 6: VPN on/off switch, anti-kick, anti-push, live hold
      case 'vpn-toggle': {
        const v = S.vpn;
        if (v.on) {
          v.on = false; v.state = 'OFF'; v.attempts = 0; v.rearmAt = 0; v.lastReason = 'USER_STOPPED';
          toast('VPN OFF · isFirewallEnabled=false — the watchdog, tile and onRevoke path will not restart it');
        } else {
          v.on = true; v.state = 'ON'; v.attempts = 0; v.rearmAt = 0; v.lastReason = null;
          toast('VPN ON · tunnel up' + (v.antiKick ? ' · anti-kick watchdog armed' : ' · anti-kick is OFF'));
        }
        break;
      }
      case 'vpn-opt': {
        const k = d.k, names = { antiKick: 'Anti-kick watchdog', reconnect: 'Reconnect on revoke', alert: 'Alert on revoke', blockOtherVpn: 'Flag competing VPN apps', warnAlwaysOn: 'Warn when Always-on VPN is off', warnBattery: 'Warn when battery is restricted' };
        if (!(k in S.vpn)) break;
        S.vpn[k] = !S.vpn[k];
        toast((names[k] || k) + ' ' + (S.vpn[k] ? 'ON' : 'OFF') + (k === 'antiKick' && !S.vpn[k] ? ' — the watchdog is disarmed' : ''));
        break;
      }
      case 'vpn-sim': {
        const v = S.vpn;
        if (d.what === 'revoke') {
          if (!v.on) { toast('VPN is off — there is no tunnel slot to take'); break; }
          vpnRevoked('REVOKED_BY_OTHER');
        } else if (d.what === 'tunnel-died') {
          if (v.state !== 'ON') { toast('No live tunnel to kill'); break; }
          vpnRevoked('TUNNEL_DIED');
        } else if (d.what === 'alwayson') {
          v.alwaysOn = !v.alwaysOn; toast('Always-on VPN ' + (v.alwaysOn ? 'ON' : 'OFF — the OS will not restart us after a kill'));
        } else if (d.what === 'battery') {
          v.batteryOk = !v.batteryOk; toast('Battery use ' + (v.batteryOk ? 'Unrestricted' : 'Optimised — Doze can freeze the tunnel'));
        } else if (d.what === 'competing') {
          v.competingVpn = !v.competingVpn; toast(v.competingVpn ? 'A competing VPN app is installed' : 'No competing VPN app');
        }
        break;
      }
      case 'vpn-reset': {
        S.vpn.attempts = 0; S.vpn.lastReason = null; S.vpn.rearmAt = 0;
        if (S.vpn.on) S.vpn.state = 'ON';
        toast('Watchdog re-armed from zero');
        break;
      }
      case 'batt-toggle': {
        S.batt.on = !S.batt.on;
        toast('Anti battery kill ' + (S.batt.on ? 'ARMED' : 'DISARMED — a kill takes the tunnel and the modes with it'));
        break;
      }
      case 'batt-set': {
        const k = d.k, names = {};
        D.ANTI_BATTERY.controls.forEach(function (c2) { names[c2[0]] = c2[1]; });
        if (!(k in S.batt)) break;
        S.batt[k] = !S.batt[k];
        toast((names[k] || k) + ' ' + (S.batt[k] ? 'ON' : 'OFF'));
        break;
      }
      case 'batt-fix': {
        S.vpn.batteryOk = !S.vpn.batteryOk;
        toast(S.vpn.batteryOk ? 'Battery use: Unrestricted (simulated grant) — ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS needs no permission'
          : 'Battery exemption revoked — Doze and the standby bucket decide again');
        break;
      }
      case 'batt-env': {
        const k = d.what;
        if (k === 'doze') S.batt.doze = !S.batt.doze;
        else if (k === 'saver') S.batt.saver = !S.batt.saver;
        else if (k === 'bucket') { const i = BATT_BUCKETS.indexOf(S.batt.bucket); S.batt.bucket = BATT_BUCKETS[(i + 1) % BATT_BUCKETS.length]; }
        toast('Battery state: bucket ' + S.batt.bucket + ' · doze ' + (S.batt.doze ? 'on' : 'off') + ' · saver ' + (S.batt.saver ? 'on' : 'off'));
        break;
      }
      case 'batt-sim': battSim(d.what); break;
      case 'push-toggle': {
        const k = { global: 'global', mqtt: 'mqtt', overlay: 'overlay' }[d.k] || d.k;
        S.push[k] = !S.push[k];
        const cov = D.pushCoverage(S.push);
        toast((k === 'global' ? 'Anti-push master' : (k === 'mqtt' ? 'Block MQTT / FCM ports' : 'Block overlay signalling')) + ' ' + (S.push[k] ? 'ON' : 'OFF') +
          (k === 'global' && S.push.global ? ' — ' + (cov.fcm + cov.vendor + cov.prompt + cov.overlay) + ' hosts + ' + cov.ports + ' ports blocked' : ''));
        break;
      }
      case 'push-exempt': {
        const p = d.p;
        const i = S.push.exempt.indexOf(p);
        if (i >= 0) { S.push.exempt.splice(i, 1); toast(appName(p) + ' back under anti-push'); }
        else { S.push.exempt.push(p); toast(appName(p) + ' allowed to receive push (its FCM/vendor hosts are exempt)'); }
        break;
      }
      case 'live-capture': {
        const L = S.live, R = D.LIVE_ROOM;
        if (!L.on) { toast('Live Hold is OFF'); break; }
        L.mode = true;
        L.room = { pkg: (S.stream.active ? S.stream.pkg : R.pkg), roomId: R.roomId, endpoints: R.endpoints.map(function (e) { return Object.assign({}, e); }), capturedAt: now() };
        L.state = 'HOLDING'; L.startedAt = now(); L.endedAt = 0;
        holdApplyProfile();
        toast('Room ' + R.roomId + ' captured from the flows already open — ' + L.room.endpoints.length + ' endpoints pinned, profile frozen on');
        break;
      }
      case 'hold-mode-start': {
        const L = S.live, R = D.LIVE_ROOM;
        const pkg = S.stream.active ? S.stream.pkg : (S.stream.pkg || R.pkg);
        if (!S.stream.active) startStream(pkg);
        // Hold keepalive: our own auto-off timer must never end the session while a room is held.
        S.stream.autoExitMin = 0;
        L.mode = true;
        L.room = { pkg: pkg, roomId: R.roomId, endpoints: R.endpoints.map(function (e) { return Object.assign({}, e); }), capturedAt: now() };
        L.state = 'HOLDING'; L.startedAt = now(); L.endedAt = 0;
        holdApplyProfile();
        toast('Stream Hold Mode ON · base Paranoid Zero-Trust · room ' + R.roomId + ' pinned · anti-end + overlay/popup/notif/trackers/port-scan on · sinkhole auto-seal on (pinned room hosts never sealed)');
        break;
      }
      case 'hold-mode-stop': {
        const L = S.live;
        L.mode = false; L.state = 'IDLE'; L.room = null; L.endedAt = 0; L.blockedEnds = 0; L.endHost = ''; L.endPath = '';
        S.log.rows = S.log.rows.filter(function (r) { return !r.hold; });
        // seals made during the hold were RAM-only (zero-log + write guard) — persist them now
        S.log.domains.forEach(function (d) { if (d.hold) delete d.hold; });
        toast('Stream Hold VPN OFF — hold released, zero-log ring cleared, the room is the app\'s business again');
        break;
      }
      case 'hold-prof': {
        const k = d.k;
        if (!S.live.profile || !(k in S.live.profile)) break;
        S.live.profile[k] = !S.live.profile[k];
        const item = D.HOLD_PROFILE.filter(function (x) { return x.id === k; })[0];
        if (S.live.mode && S.live.profile[k]) holdApplyProfile();
        toast((item ? item.label : k) + ' ' + (S.live.profile[k] ? 'ON — ' + D.holdProfileCount(k, S.live.profile) + ' blocked' : 'OFF') + (S.live.mode ? ' · in Stream Hold Mode' : ' · applies when Stream Hold Mode starts'));
        break;
      }
      case 'hold-goto': S.view = 'stream'; S.sheet = null; break;
      case 'live-toggle': {
        const k = d.k;
        if (!(k in S.live)) break;
        S.live[k] = !S.live[k];
        if (k === 'on' && !S.live.on) { S.live.mode = false; S.live.state = 'IDLE'; S.live.endedAt = 0; }
        if (k === 'antiEnd' && !S.live.antiEnd && S.live.state === 'HELD') { S.live.state = 'RELEASED'; S.live.endedAt = 0; }
        toast(({ on: 'Live Hold', antiEnd: 'Anti-end (keep the room when the live ends)', pinIp: 'Pin room IP', freeze: 'Freeze last frame' }[k] || k) + ' ' + (S.live[k] ? 'ON' : 'OFF'));
        break;
      }
      case 'live-end': {
        const L = S.live, R = D.LIVE_ROOM;
        if (L.state !== 'HOLDING' && L.state !== 'HELD') { toast('Not in a viewing room — capture the room first'); break; }
        L.endHost = R.endHost; L.endPath = R.endPath; L.endedAt = now();
        if (L.antiEnd && S.vpn.state !== 'OFF') {
          L.blockedEnds += 1; L.state = 'HELD';
          liveAddEndRow(R.endHost, R.endPath, true);
          S.stream.counters.SESSION_CUT = (S.stream.counters.SESSION_CUT || 0) + 1;
          toast('Live ended — end signal dropped (LIVE_HOLD_END_BLOCKED) · still in room-' + R.roomId.replace('room-', ''));
        } else {
          L.state = 'RELEASED'; liveAddEndRow(R.endHost, R.endPath, false);
          toast(L.antiEnd ? 'Live ended — VPN is off, nothing is holding the room' : 'Live ended — anti-end is OFF, the hold released');
        }
        break;
      }
      case 'live-inband': {
        const L = S.live;
        if (L.state !== 'HOLDING' && L.state !== 'HELD') { toast('Not in a viewing room'); break; }
        L.state = 'RELEASED'; L.endedAt = now();
        toast('In-band end frame (TLS / WebSocket close) cannot be dropped — the hold released. Only the control-plane signal is blockable');
        break;
      }
      case 'live-reenter': {
        const L = S.live, R = D.LIVE_ROOM;
        L.room = { pkg: R.pkg, roomId: R.roomId, endpoints: R.endpoints.map(function (e) { return Object.assign({}, e); }), capturedAt: now() };
        L.state = 'HOLDING'; L.startedAt = now(); L.endedAt = 0;
        toast('Back in room-' + R.roomId.replace('room-', '') + ' · hold re-armed on the same endpoints');
        break;
      }
      case 'live-release': {
        S.live.state = 'RELEASED'; S.live.endedAt = 0;
        toast('Hold released — the room is the app\'s business again');
        break;
      }
      // ---- Round 7: anti-footprint probe + SSD write prevention + hardening toggles
      case 'fp-probe': {
        S.fp.ran = true;
        const p = fpProbe();
        toast('Fingerprint probe: ' + p.normalized + ' normalized · ' + p.proxyPending + ' waiting on the proxy tier · ' + p.impossible + ' cannot be fixed rootless' +
          (S.live.mode ? '' : ' · hold not running'));
        break;
      }
      case 'write-master': {
        S.live.writeGuard.on = !S.live.writeGuard.on;
        toast('SSD write prevention ' + (S.live.writeGuard.on ? 'ARMED — nothing is written while the hold runs' : 'OFF — the firewall writes to flash again'));
        break;
      }
      case 'write-toggle': {
        const k = d.k;
        if (!(k in S.live.writeGuard)) break;
        S.live.writeGuard[k] = !S.live.writeGuard[k];
        const c = D.WRITE_GUARD.controls.filter(function (x) { return x[0] === k; })[0];
        toast((c ? c[1] : k) + ' ' + (S.live.writeGuard[k] ? 'ON' : 'OFF'));
        break;
      }
      case 'write-sim': {
        const w = S.live.writes, plan = writePlanNow(1);
        w.minutes += 1; w.skipped += plan.skippedOps; w.bytes += plan.bytes; w.ram = Math.min(D.WRITE_GUARD.ringKb * 1024, w.ram + plan.ram);
        w.written += plan.written; w.last = plan.decisions;
        const total = w.bytes + w.written;
        w.percent = total > 0 ? Math.floor(w.bytes * 100 / total) : 0;
        toast('1 held minute: ' + plan.skippedOps + ' writes skipped · ' + Math.round(plan.bytes / 1024) + ' kB not committed · ' + Math.round(plan.ram / 1024) + ' kB in RAM' +
          (plan.written ? ' · ' + Math.round(plan.written / 1024) + ' kB still written' : ' · 0 kB written') + (S.live.mode ? '' : ' (hold not running — the plan assumes it)'));
        break;
      }
      case 'hard-toggle': {
        const k = d.k;
        if (!(k in S.hard)) break;
        S.hard[k] = !S.hard[k];
        const f = D.HARDENING.filter(function (x) { return x.key === k; })[0];
        toast((f ? f.id + ' · ' + f.title : k) + ' → ' + (S.hard[k] ? 'FIXED' : 'OPEN'));
        break;
      }
      // ---- Round 8b: sinkhole — attack cut + auto-seal + 24x7 total scanner, in every mode
      case 'attack-toggle': {
        S.attack.on = !S.attack.on;
        toast('Sinkhole ' + (S.attack.on ? 'ARMED — cut + auto-seal active in every mode' : 'OFF — attackers and discovered hosts are only logged'));
        break;
      }
      case 'attack-opt': {
        const k = d.k, names = { autoSeal: 'Auto-seal new hosts', scan24x7: '24×7 sweep loop' };
        if (!(k in S.attack)) break;
        S.attack[k] = !S.attack[k];
        toast((names[k] || k) + ' ' + (S.attack[k] ? 'ON' : 'OFF') + (k === 'scan24x7' && !S.attack[k] ? ' — the scanner only runs when you tap Scan' : ''));
        break;
      }
      case 'attack-scan-all': {
        const sc = sinkholeScan();
        toast('Total scan: ' + sc.hosts.length + ' hosts from ' + D.SINKHOLE.sources.length + ' sources · ' + sc.candidates.length + ' candidates · ' +
          sc.counts.SEALED + ' sealed · ' + sc.counts.PINNED + ' pinned · ' + sc.counts.ALLOWED + ' allowed · mode ' + sinkholeModeLabel(sinkholeModeId()));
        break;
      }
      case 'attack-discover': {
        const a = S.attack, pool = D.SINKHOLE.pool;
        let added = 0;
        for (let i = 0; i < 2; i++) {
          const h = pool[a.discCursor % pool.length]; a.discCursor += 1;
          if (!sinkholeRule(h[0]) && !a.pending.some(function (p) { return hostNorm(p.host) === h[0]; })) {
            a.pending.push({ host: h[0], cat: h[1], at: now(), src: 'discovery' }); added += 1;
          }
        }
        toast(added ? added + ' new host' + (added === 1 ? '' : 's') + ' discovered in the background' : 'Discovery found nothing new');
        break;
      }
      case 'attack-scan': {
        const a = S.attack, S0 = D.ATTACK.sample;
        a.scans += 1;
        if (!a.on) { toast('Sinkhole is OFF — the scan was logged, nothing was cut'); sinkholeRow(S0.ip, S0.host, 23, S0.host, { scan: true }); break; }
        if (sinkholePinned()[hostNorm(S0.host)]) {
          a.suppressed += 1;
          toast('Attacker host ' + S0.host + ' is a pinned room endpoint — cut skipped so the hold cannot be disturbed');
          break;
        }
        const mins = D.ATTACK.blockMinutes;
        const ex = a.sinkholed.filter(function (x) { return x.ip === S0.ip; })[0];
        if (ex) { ex.hits += 1; ex.minutes = Math.min(D.ATTACK.rampMinutes, ex.minutes * 2); ex.at = now(); }
        else a.sinkholed.push({ ip: S0.ip, host: S0.host, ports: S0.ports.slice(), at: now(), minutes: mins, hits: 1 });
        // sinkhole: drop the source + answer its name with 0.0.0.0 + cut its /24 for the window — in every mode
        S0.ports.slice(0, 2).forEach(function (p) { sinkholeRow(S0.ip, S0.host, p, S0.host, { sink: true }); });
        addDomainRule(S0.host, 'BLOCK', null);
        toast('Sinkhole: ' + S0.ip + ' cut for ' + (ex ? 'growth window' : mins + ' min') + ' · ' + S0.ports.length + ' probes dropped · ' + S0.host + ' → 0.0.0.0 · mode ' + sinkholeModeLabel(sinkholeModeId()));
        break;
      }
      case 'attack-release': {
        if (d && d.ip) S.attack.sinkholed = S.attack.sinkholed.filter(function (x) { return x.ip !== d.ip; });
        else S.attack.sinkholed = [];
        toast('Sinkhole cut entries released');
        break;
      }
      case 'threat-toggle': {
        const k = threatKey(d.k || '');
        if (!(k in S.threat)) break;
        S.threat[k] = !S.threat[k];
        toast((d.k || '') + ' prevention ' + (S.threat[k] ? 'ARMED' : 'OFF — that attack class is only logged now'));
        break;
      }
      case 'threat-sim': threatSim(d.id); break;
      case 'reset-demo': S = freshState(); S.stream.counters = zeroCounters(); S.stream.hosts = seedHosts(); S.stream.hosts.forEach(function (h) { S.stream.counters[h.signal] += h.n; }); try { localStorage.removeItem(LSKEY); } catch (e) { } break;
      default: break;
    }
    // auto-seal runs after every state change → "in every mode", no tap needed
    if (kind !== 'tab' && kind !== 'open-app' && kind !== 'close-sheet' && kind !== 'log-row' &&
        kind !== 'log-close' && kind !== 'toast-close' && kind !== 'toast-undo' && kind !== 'hosts-import') autoSealRun('act:' + kind);
    render();
  }

  function setFlag(app, action, value) {
    // Round 5 — a shared UID is one kernel identity: the engine already applies the change to the
    // whole group, so the UI does too (feature/apps/RelatedUids.kt).
    const targets = relatedApps(app);
    const snap = targets.map(function (t) { return { app: t, old: t.vals[action.flag], custom: t.custom }; });
    targets.forEach(function (t) { t.vals[action.flag] = value; t.custom = true; });
    toast(action.label + ' → ' + D.stateLabel(action, value) + ' for ' + app.name +
      (targets.length > 1 ? ' +' + (targets.length - 1) + ' sharing UID' : ''),
      function () { snap.forEach(function (s) { s.app.vals[action.flag] = s.old; s.app.custom = s.custom; }); });
  }

  function toggleIsoWifi(app) {
    const cur = isoWifiAllowed(app.pkg);
    if (S.iso.mode !== 'ALLOWLIST') { S.iso.mode = 'ALLOWLIST'; }
    if (cur) delete S.iso.wifiAllowed[app.pkg]; else S.iso.wifiAllowed[app.pkg] = true;
    toast(app.name + ': Wi-Fi in box → ' + (cur ? 'OFF' : 'ON'));
  }

  function doBulk() {
    const p = D.PERM_PRESETS.filter(function (x) { return x.id === S.perms.preset; })[0];
    const domains = D.PRESET_DOMAINS[S.perms.preset] || [];
    let targets = S.apps.filter(function (app) {
      const inTab = S.perms.tab === 'SYSTEM' ? (app.sys && !app.core) : !(app.sys && !app.core);
      const scopeOk = S.perms.scope === 'CURRENT_TAB' ? inTab : !app.core;
      return scopeOk && app.entries.some(function (e) { return e.granted && domains.indexOf(e.domain) >= 0; });
    });
    if (!targets.length) { toast('No matching apps for ' + p.label); return; }
    const names = targets.slice(0, 3).map(function (x) { return x.name; }).join(', ') + (targets.length > 3 ? ' +' + (targets.length - 3) + ' more' : '');
    S.dialog = {
      text: 'Cut ' + p.label + ' permissions for ' + targets.length + ' apps (' + names + ')' + (p.seal ? ' and block their network' : '') + '? This does not revoke OS grants — it cuts the app ability to use them through the VPN.',
      ok: function () {
        const snapshot = targets.map(function (t) { return { app: t, allowed: t.entries.map(function (e) { return e.allowed; }), vals: Object.assign({}, t.vals) }; });
        targets.forEach(function (t) {
          t.entries.forEach(function (e) { if (domains.indexOf(e.domain) >= 0) e.allowed = false; });
          if (p.seal) { t.vals.applyRules = true; t.vals.allowWifi = false; t.vals.allowSim1 = false; t.vals.allowSim2 = false; t.vals.allowOtherNetwork = false; t.vals.allowBackground = false; }
        });
        toast('Cut ' + p.label + ' for ' + targets.length + ' apps', function () { snapshot.forEach(function (s) { s.app.entries.forEach(function (e, i) { e.allowed = s.allowed[i]; }); s.app.vals = s.vals; }); });
      },
    };
  }

  function applyStreamToApp() {
    const app = appByPkg(S.stream.pkg); if (!app) return;
    const p = streamProfile();
    const w = {
      applyRules: true, isLivestreamSafe: true, streamHoldEnabled: true, streamMediaOnlyMode: p.mediaOnly,
      streamDisablePinLockTrigger: true, streamBlockServerCutSignals: true, streamBlockOverlayEnabled: true,
      blockOverlayTriggers: true, blockPushInApp: true, blockPushForeground: true, blockPushBackground: false,
      blockTelemetryFingerprinting: true, blockAutoUpdateEndpoints: true, allowForeground: true, allowBackground: true,
      allowScreenOff: true, bypassLockdown: true, blockIncomingData: false, blockOutgoingData: false,
      perAppKillSwitch: false, blockCloudStorageExfil: false, blockDirectRawIp: false, blockShortConnections: false, allowAdsOverride: true,
    };
    Object.keys(w).forEach(function (k) { app.vals[k] = w[k]; });
  }

  function startStream(pkg) {
    const app = appByPkg(pkg); if (!app) return;
    S.stream.active = true; S.stream.pkg = pkg; S.stream.startedAt = now();
    S.stream.restore = snapshotApp(app);
    applyStreamToApp();
    S.stream.counters = zeroCounters();
    S.stream.hosts = seedHosts();
    S.stream.hosts.forEach(function (h) { S.stream.counters[h.signal] = (S.stream.counters[h.signal] || 0) + h.n; });
    toast('Stream Mode ON for ' + app.name + ' — tunnel frozen, DND requested', null);
  }
  function snapshotApp(app) { return { vals: Object.assign({}, app.vals) }; }
  function stopStream(reason) {
    if (!S.stream.active) return;
    const app = appByPkg(S.stream.pkg);
    if (app && S.stream.restore) { app.vals = Object.assign({}, S.stream.restore.vals); }
    S.stream.active = false; S.stream.restore = null;
    const pkgName = app ? app.name : 'app';
    S.stream.pkg = null; S.stream.startedAt = 0; S.stream.autoExitMin = 0;
    toast('Stream Mode OFF (' + reason + ') — ' + pkgName + ' restored, one deferred reconfigure applied');
  }

  // ------------------------------------------------------------------ render
  function render() {
    const main = document.getElementById('main');
    const keep = main ? main.scrollTop : 0;
    const parts = [];
    parts.push(topbar());
    parts.push('<main id="main">' + viewHtml() + '</main>');
    parts.push(tabbar());
    if (S.sheet) parts.push(sheetHtml());
    if (S.logsheet) parts.push(logSheetHtml());
    if (S.dialog) parts.push('<div class="scrim"></div><div class="dialog"><p>' + esc(S.dialog.text) + '</p><div class="dialog-btns"><button class="btn ghost" data-act="dialog-cancel">Cancel</button><button class="btn primary" data-act="dialog-ok">Confirm</button></div></div>');
    if (S.toast) parts.push('<div class="toast"><span>' + esc(S.toast.text) + '</span>' + (S.toast.undo ? '<button class="toast-undo" data-act="toast-undo">UNDO</button>' : '') + '<button class="toast-x" data-act="toast-close">×</button></div>');
    $proto.innerHTML = parts.join('');
    const m2 = document.getElementById('main');
    if (m2) m2.scrollTop = keep;
    if (S.focus) {
      const el = document.getElementById(S.focus);
      if (el) { el.focus(); try { el.setSelectionRange(el.value.length, el.value.length); } catch (e) { /* */ } }
    }
    save();
  }

  function topbar() {
    const ms = D.netMasterState(S.net);
    const vst = vpnInfo();
    return '<header class="top">' +
      '<div class="brand"><span class="logo">NF</span><div><div class="ttl">NetFVP Super</div><div class="sub">reference build · v2</div></div></div>' +
      '<div class="topright"><button class="vpn-pill ' + (vst.up ? 'on' : (S.vpn.state === 'OFF' ? 'off' : 'mid')) + '" data-act="vpn-toggle" id="top_vpn" title="VPN on/off switch"><span class="dot"></span>VPN ' + vst.label + '</button>' +
      '<button class="master-pill ' + (ms.allOn ? 'on' : (ms.allOff ? 'off' : 'mixed')) + '" data-act="net-master-quick" title="All networks (standalone switch)">' +
      '<span class="dot"></span>All networks <b>' + ms.on + '/' + ms.total + '</b></button></div>' +
      '</header>';
  }

  function tabbar() {
    const tabs = [['home', 'Home'], ['apps', 'Apps'], ['isolation', 'Isolate'], ['network', 'Network'], ['permissions', 'Perms'], ['stream', 'Stream'], ['log', 'Log'], ['docs', 'Docs']];
    return '<nav class="tabs">' + tabs.map(function (t) {
      return '<button class="tab ' + (S.view === t[0] ? 'sel' : '') + '" data-act="tab" data-v="' + t[0] + '">' + t[1] + '</button>';
    }).join('') + '</nav>';
  }

  function viewHtml() {
    switch (S.view) {
      case 'apps': return viewApps();
      case 'network': return viewNetwork();
      case 'isolation': return viewIsolation();
      case 'permissions': return viewPermissions();
      case 'stream': return viewStream();
      case 'log': return viewLog();
      case 'docs': return viewDocs();
      default: return viewHome();
    }
  }

  // ------------------------------------------------------------------ HOME
  function viewHome() {
    const streamApp = S.stream.active ? appByPkg(S.stream.pkg) : appByPkg(S.stream.pkg || 'com.vendor.live');
    const isoCount = S.apps.filter(function (a) { return a.iso; }).length;
    const wifiCount = Object.keys(S.iso.wifiAllowed).filter(function (k) { return S.iso.wifiAllowed[k]; }).length;
    const cutTotal = S.apps.reduce(function (n, a) { return n + permCounts(a).cut; }, 0);
    const blocked = S.apps.reduce(function (n, a) { return n + a.blocked24h; }, 0);
    let h = '';
    h += vpnCardHtml(blocked);
    h += antiKickCardHtml();
    h += antiBatteryHtml();
    h += attackCardHtml();
    h += threatCardHtml();
    h += antiPushCardHtml();
    if (!S.stream.active) {
      h += '<button class="streamcard" data-act="stream-start" data-pkg="' + esc(streamApp ? streamApp.pkg : '') + '">' +
        '<div class="sc-ico">▶</div><div class="sc-body"><div class="sc-t">STREAM MODE</div><div class="sc-s">No popup · no overlay · no push · no PIN · no cut</div></div>' +
        '<div class="sc-for">' + esc(streamApp ? streamApp.name : 'pick app') + '</div></button>';
    } else {
      const a = appByPkg(S.stream.pkg);
      h += '<button class="streamcard on" data-act="tab" data-v="stream"><div class="sc-ico">●</div><div class="sc-body"><div class="sc-t">STREAM MODE ON · ' + esc(a ? a.name : '') + '</div>' +
        '<div class="sc-s">overlay ' + (S.stream.counters.OVERLAY_CONFIG || 0) + ' · pin ' + (S.stream.counters.PIN_CHALLENGE || 0) + ' · cut ' + (S.stream.counters.SESSION_CUT || 0) + ' · push ' + (S.stream.counters.PUSH_CONTROL || 0) + ' blocked</div></div>' +
        '<div class="sc-for">' + fmtTime(now() - S.stream.startedAt) + '</div></button>';
    }
    const cards = [
      ['apps', 'Apps & rules', S.apps.length + ' apps · 60 switches each · ' + cutTotal + ' permissions cut'],
      ['network', 'Network control', D.netMasterState(S.net).label],
      ['log', 'Access & DNS log', S.log.rows.length + ' flows · ' + S.log.domains.length + ' domain rules · ' + (S.log.filtering ? 'filtering on' : 'blocked only')],
      ['isolation', 'Isolation Box', isoCount + ' apps in box · Wi-Fi in box: ' + wifiCount + ' app' + (wifiCount === 1 ? '' : 's') + ' · ' + S.iso.mode],
      ['permissions', 'Permission Manager', 'readiness · presets · cut-off · OS drift'],
      ['docs', 'Handoff reference', '60-column table, ids, routes, NetGuard comparison'],
    ];
    h += cards.map(function (c) {
      return '<button class="card link" data-act="tab" data-v="' + c[0] + '"><div><div class="ct">' + c[1] + '</div><div class="cs">' + esc(c[2]) + '</div></div><div class="chev">›</div></button>';
    }).join('');
    // Round 6 — Stream Hold Mode (live hold + anti-end) entry on Home
    if (S.live.on) {
      const L = S.live, R = liveRoom();
      if (L.mode && L.room) {
        h += '<button class="streamcard hold on" data-act="hold-goto"><div class="sc-ico">' + (L.state === 'HELD' ? '⏸' : '▶') + '</div><div class="sc-body"><div class="sc-t">STREAM HOLD VPN · ' + esc(R.roomId) + (L.state === 'HELD' ? ' · HELD AFTER END' : ' · HOLDING') + '</div>' +
          '<div class="sc-s">' + L.room.endpoints.length + ' endpoints pinned · base ' + (L.profile.paranoid ? 'Paranoid Zero-Trust' : 'hold only') + ' · anti-end ' + (L.antiEnd ? 'on' : 'OFF') + ' · ' + L.blockedEnds + ' end signal' + (L.blockedEnds === 1 ? '' : 's') + ' dropped</div></div>' +
          '<div class="sc-for">' + (L.state === 'HELD' ? fmtTime(liveHeldMs()) : 'hold') + '</div></button>';
      } else {
        h += '<button class="streamcard hold" data-act="hold-mode-start"><div class="sc-ico">⏸</div><div class="sc-body"><div class="sc-t">STREAM HOLD VPN</div><div class="sc-s">' + (S.live.profile.paranoid ? 'Paranoid Zero-Trust · zero IP trace · zero log · ' : '') + 'keeps the room you are in · anti-end drops the live-ended signal</div></div><div class="sc-for">start</div></button>';
      }
    }
    // Round 5 — NetGuard-style Quick Settings tiles (concept; TileService code is P-40)
    h += '<div class="sec-t">Quick tiles <span class="tiny">TileService · NetGuard has 4 + 2 widgets</span></div>';
    h += '<div class="tiles">' + D.TILES.map(function (t) {
      const on = !!S.tiles[t.id];
      return '<button class="tile ' + (on ? 'on' : '') + '" data-act="tile" data-id="' + t.id + '" title="' + esc(t.desc) + '" aria-pressed="' + on + '">' +
        '<span class="tile-ico">' + (t.id === 'main' ? '◈' : (t.id === 'lockdown' ? '⛨' : (t.id === 'filter' ? '⧗' : '∿'))) + '</span>' + esc(t.label) + '</button>';
    }).join('') + '</div>';
    h += '<div class="foot"><button class="btn ghost small" data-act="reset-demo">Reset demo data</button><span class="tiny">state is saved locally</span></div>';
    return h;
  }

  // ------------------------------------------------------------------ Round 6 cards
  // The VPN on/off switch: one control, one source of truth (prefs.isFirewallEnabled).
  function vpnCardHtml(blocked) {
    const v = S.vpn, st = vpnInfo();
    const rearm = v.state === 'RECONNECTING' ? Math.max(0, Math.ceil((v.rearmAt - now()) / 1000)) : 0;
    let h = '<section class="card vpn ' + (st.up ? 'up' : 'down') + '">';
    h += '<div class="row between"><div><div class="kicker">VPN SHIELD · ' + (v.on ? 'ON' : 'OFF') + '</div><div class="big ' + (st.up ? 'ok' : 'bad') + '" id="vpn_state">' + st.label + '</div></div>' +
      '<button class="sw big ' + (v.on ? 'on' : '') + '" role="switch" aria-checked="' + v.on + '" aria-label="VPN on/off switch" data-act="vpn-toggle" id="vpn_switch"><i></i></button></div>';
    h += '<div class="tiny">' + esc(st.sub) + '</div>';
    if (st.warn) h += '<div class="banner bad">' + esc(st.warn) + '</div>';
    if (v.state === 'RECONNECTING') h += '<div class="banner info" id="vpn_rearm">Rebuilding the tunnel in ' + rearm + ' s · attempt ' + v.attempts + ' of ' + D.ANTI_KICK.maxAttempts + '</div>';
    h += '<div class="meter"><i style="width:' + (st.up ? 78 : 0) + '%"></i></div>';
    h += '<div class="tiny">' + (st.up ? '10.215.173.1/2 · DoH active · ' + S.apps.length + ' apps managed · ' + blocked + ' flows blocked today'
      : 'Tunnel down — every app can reach the internet, no rules, no log, no anti-push') + '</div>';
    h += '<div class="row gap2 vpnbtns">' +
      '<button class="pillbtn" data-act="vpn-sim" data-what="revoke">Simulate revoke</button>' +
      '<button class="pillbtn" data-act="vpn-sim" data-what="tunnel-died">Simulate silent kill</button>' +
      '</div>';
    h += '</section>';
    return h;
  }

  // Anti-kick: global watchdog status + the per-app flags that finally mean something.
  function antiKickCardHtml() {
    const v = S.vpn, ks = antiKickStatus();
    const perApp = S.apps.filter(function (a) { return a.vals.antiKickEnabled; }).length;
    let h = '<div class="sec-t">Anti-kick <span class="tiny">watchdog · revoke recovery</span></div>';
    h += '<section class="card ctrl ' + (ks.status === 'ARMED' ? 'ok' : (ks.status === 'DISARMED' ? 'bad' : 'warn')) + '">';
    h += '<div class="row between"><b>Watchdog ' + ks.status + '</b><span class="badge ' + (ks.status === 'ARMED' ? 'st-live' : (ks.status === 'DISARMED' ? 'st-missing' : 'st-partial')) + '">' + ks.status + '</span></div>';
    h += '<div class="tiny">' + esc(ks.headline) + '</div>';
    if (ks.gaps.length) h += '<ul class="gaplist">' + ks.gaps.map(function (g) { return '<li>' + esc(g) + '</li>'; }).join('') + '</ul>';
    h += '<div class="tiny mono">attempts ' + v.attempts + '/' + D.ANTI_KICK.maxAttempts + ' · backoff ' + D.ANTI_KICK.backoff.join(' / ') + ' s · last ' + esc(v.lastReason || '—') + '</div>';
    h += logSwitch('vpn-opt', v.antiKick, 'Anti-kick watchdog', 'Master arm switch — prefs.preventAutoDisconnect');
    if (v.antiKick) {
      h += logSwitch('vpn-opt', v.reconnect, 'Reconnect on revoke', 'Rebuild the tunnel after onRevoke / a silent kill — prefs.autoReconnectOnRevoke', 'reconnect');
      h += logSwitch('vpn-opt', v.alert, 'Alert on revoke', 'Raise the "VPN hijack / kill attempt" threat + notification', 'alert');
      h += logSwitch('vpn-opt', v.blockOtherVpn, 'Flag competing VPN apps', 'Warn + name the other VPN app on the revoke notification', 'blockOtherVpn');
      h += logSwitch('vpn-opt', v.warnAlwaysOn, 'Warn when Always-on VPN is off', 'Android won\'t restart us after a force-stop unless Always-on is set', 'warnAlwaysOn');
      h += logSwitch('vpn-opt', v.batteryOk, 'Battery use: unrestricted', 'Ignore battery optimisation — otherwise Doze freezes the tunnel', 'batteryOk');
      h += '<div class="row gap2 vpnbtns">' +
        '<button class="pillbtn ' + (v.alwaysOn ? 'on' : '') + '" data-act="vpn-sim" data-what="alwayson">Always-on VPN ' + (v.alwaysOn ? 'ON' : 'OFF') + '</button>' +
        '<button class="pillbtn ' + (v.competingVpn ? 'on' : '') + '" data-act="vpn-sim" data-what="competing">Competing VPN ' + (v.competingVpn ? 'installed' : 'none') + '</button>' +
        '<button class="pillbtn" data-act="vpn-reset">Re-arm from zero</button>' +
        '</div>';
    }
    h += '<div class="hint">' + perApp + ' of ' + S.apps.length + ' apps have the per-app <b>anti_kick</b> flag on. That flag can only drop the side-channel kick endpoints (/kick, /room/close, /session/end) — it cannot stop the OS force-stop. The global watchdog above is what actually brings the tunnel back.</div>';
    h += '</section>';
    return h;
  }

  // Anti-push: the global master switch that exists in the APK but is buried in Simple rules.
  // Round 8 — anti battery kill: the app, the modes, and the VPN + firewall pref, in one readiness surface.
  function antiBatteryHtml() {
    const b = S.batt, A = D.ANTI_BATTERY, ov = battOverall(), rd = battReadiness(), as = battAssets();
    const badgeOf = function (st) { return st === 'ARMED' ? 'st-live' : (st === 'DISARMED' ? 'st-missing' : 'st-partial'); };
    let h = '<div class="sec-t">Anti battery kill <span class="tiny">app · modes · VPN + firewall</span></div>';
    h += '<section class="card ctrl ' + (ov.status === 'ARMED' ? 'ok' : (ov.status === 'DISARMED' ? 'bad' : 'warn')) + '">';
    h += '<div class="row between"><b>Kill-proofing</b><span class="badge ' + badgeOf(ov.status) + '" id="batt_state">' + ov.status + '</span></div>';
    h += '<div class="tiny">' + esc(ov.headline) + '</div>';
    h += '<div class="pinlist" id="batt_targets">' + rd.map(function (t) {
      return '<div class="pinrow" data-t="' + t.id + '"><span class="mono">' + t.id + '</span><span class="grow"><b>' + esc(t.label) + '</b><i>' +
        esc(t.gaps.length ? t.gaps.join(' · ') : t.sub) + '</i></span><span class="badge ' + badgeOf(t.status) + '">' + t.status + '</span></div>';
    }).join('') + '</div>';
    h += logSwitch('batt-toggle', b.on, 'Anti battery kill', 'Master arm — ARM / DISARM');
    if (b.on) {
      h += A.controls.map(function (c2) { return logSwitch('batt-set', !!b[c2[0]], c2[1], c2[2], c2[0]); }).join('');
      h += '<div class="row gap2 vpnbtns">' +
        '<button class="pillbtn ' + (batteryOpt() ? 'on' : '') + '" data-act="batt-fix">Battery exemption ' + (batteryOpt() ? 'GRANTED' : 'not granted') + '</button>' +
        '<button class="pillbtn ' + (b.doze ? 'on' : '') + '" data-act="batt-env" data-what="doze">Doze ' + (b.doze ? 'ON' : 'off') + '</button>' +
        '<button class="pillbtn ' + (b.saver ? 'on' : '') + '" data-act="batt-env" data-what="saver">Saver ' + (b.saver ? 'ON' : 'off') + '</button>' +
        '<button class="pillbtn ' + (battRank() >= 3 ? 'on' : '') + '" data-act="batt-env" data-what="bucket">Bucket ' + esc(b.bucket) + '</button>' +
        '</div>';
      h += '<div class="tiny mono" id="batt_env">opt ' + (batteryOpt() ? 'isIgnoringBatteryOptimizations=true' : 'isIgnoringBatteryOptimizations=false') +
        ' · bucket ' + esc(b.bucket) + ' · doze ' + (b.doze ? 'yes' : 'no') + ' · saver ' + (b.saver ? 'yes' : 'no') + '</div>';
      h += '<div class="sec-t flush">If the OS kills the process now</div>';
      h += '<div class="pinlist" id="batt_assets">' + as.map(function (r) {
        return '<div class="pinrow" data-a="' + r.id + '"><span class="mono">' + r.id + '</span><span class="grow"><b>' + esc(r.name) + '</b><i>' + esc(r.note) +
          '</i></span><span class="badge ' + r.cls + '">' + esc(r.badge) + '</span></div>';
      }).join('') + '</div>';
      h += '<div class="sec-t flush">Simulate a kill</div>';
      h += '<div class="fchips">' + A.sims.map(function (s) {
        return '<button class="pillbtn ' + (b.last && b.last.what === s[0] ? 'on' : '') + '" data-act="batt-sim" data-what="' + s[0] + '" title="' + esc(s[2]) + '">' + esc(s[1]) + '</button>';
      }).join('') + '</div>';
      if (b.last) {
        const L = b.last, bad = L.steps.filter(function (s) { return !s.ok; }).length;
        h += '<div class="row between" id="batt_plan_head"><b>' + esc(battSimLabel(L.what)) + ' · ' + ago(L.at) + ' ago</b><span class="badge ' + (bad ? 'st-partial' : 'st-live') + '">' +
          (bad ? bad + ' gap' + (bad === 1 ? '' : 's') : 'all steps ok') + '</span></div>';
        h += '<div class="pinlist" id="batt_plan">' + L.steps.map(function (s) {
          return '<div class="pinrow" data-c="' + s.code + '"><span class="mono">' + s.code.replace('AB_', '') + '</span><span class="grow"><i>' + esc(s.text) +
            '</i></span><span class="badge ' + (s.ok ? 'st-live' : 'st-missing') + '">' + (s.ok ? 'OK' : 'GAP') + '</span></div>';
        }).join('') + '</div>';
      }
      h += '<div class="tiny mono" id="batt_kills">' + battKillsToday() + ' kill' + (battKillsToday() === 1 ? '' : 's') + ' in 24 h · restored ' +
        b.kills.filter(function (k) { return k.recovered; }).length + ' · last ' + (b.kills[0] ? esc(b.kills[0].label) + ' ' + ago(b.kills[0].at) + ' ago' : '—') + '</div>';
      if (b.oem) {
        h += '<div class="pinlist" id="batt_oem">' + A.oem.map(function (o) {
          return '<div class="pinrow"><span class="mono">' + esc(o[1]) + '</span><span class="grow"><b>' + esc(o[0]) + '</b><i>' + esc(o[2]) + '</i></span></div>';
        }).join('') + '</div>';
      }
      h += '<div class="hint">' + esc(A.doctrine) + '</div>';
      h += '<ul class="gaplist">' + A.limits.map(function (x) { return '<li>' + esc(x) + '</li>'; }).join('') + '</ul>';
    } else if (b.last) {
      h += '<div class="sec-t flush">Last simulated kill</div>';
      h += '<div class="pinlist" id="batt_plan">' + b.last.steps.map(function (s) {
        return '<div class="pinrow" data-c="' + s.code + '"><span class="mono">' + s.code.replace('AB_', '') + '</span><span class="grow"><i>' + esc(s.text) +
          '</i></span><span class="badge st-missing">GAP</span></div>';
      }).join('') + '</div>';
      h += '<div class="tiny mono" id="batt_kills">' + battKillsToday() + ' kill' + (battKillsToday() === 1 ? '' : 's') + ' in 24 h · last ' + (b.kills[0] ? esc(b.kills[0].label) + ' ' + ago(b.kills[0].at) + ' ago' : '—') + '</div>';
    }
    h += '</section>';
    return h;
  }

  // Sinkhole — attack cut + auto-seal + 24x7 total scanner. Active in EVERY mode (round 8b).
  function attackCardHtml() {
    const a = S.attack, D0 = D.ATTACK, S0 = D.SINKHOLE;
    const scan = sinkholeScan(), mode = sinkholeModeId(), running = a.on && a.autoSeal && a.scan24x7;
    let h = '<div class="sec-t">Sinkhole <span class="tiny">attack cut · auto-seal · 24×7 scanner</span></div>';
    h += '<section class="card ctrl ' + (a.on ? 'ok' : '') + '">';
    h += '<div class="row between"><b>Attack cut + auto-seal</b><span class="badge ' + (a.on ? 'st-live' : 'st-by-design') + '" id="atk_state">' + (a.on ? 'ARMED' : 'OFF') + '</span></div>';
    h += '<div class="tiny">' + (a.on
      ? 'Every mode: port scan > ' + D0.scanPortThreshold + ' ports or > ' + attackPps() + ' pps' + (paranoidActive() ? ' (strict 60 PPS from Paranoid Zero-Trust)' : '') +
        ' → the source is cut for ' + D0.blockMinutes + ' min (doubling to ' + D0.rampMinutes + '), its name answers 0.0.0.0, its packets are dropped. Newly found tracker / ad / push / log / C2 hosts are sealed into the DNS blocklist by themselves.'
      : 'Nothing is cut and nothing is sealed — attackers and newly discovered hosts are only logged.') + '</div>';
    h += '<div class="coverage"><div class="cov"><b>' + a.scans + '</b><span>attacks seen</span></div><div class="cov"><b>' + a.sinkholed.length + '</b><span>cut now</span></div><div class="cov"><b>' + a.sealedTotal + '</b><span>sealed total</span></div><div class="cov"><b>' + scan.counts.SEAL + '</b><span>candidates left</span></div><div class="cov"><b>' + a.sweeps + '</b><span>sweeps</span></div></div>';
    h += logSwitch('attack-toggle', a.on, 'Sinkhole armed (cut + auto-seal)', 'prefs.sinkhole_auto_seal is a dormant pref today — nothing reads it (SK-01)');
    if (a.on) {
      h += logSwitch('attack-opt', a.autoSeal, 'Auto-seal new hosts', 'Seal every classified candidate the scanner finds — no "Seal All (N)" tap, no waiting for the Traffic screen', 'autoSeal');
      h += logSwitch('attack-opt', a.scan24x7, '24×7 sweep loop — nonstop', 'Runs inside the VpnService loop, the process that is already alive: every ' + Math.round(S0.intervalMs / 1000) + ' s, in every mode', 'scan24x7');
      h += '<div class="row between"><b>Total scanner</b><span class="badge ' + (running ? 'st-live' : 'st-partial') + '" id="scan_state">' + (running ? 'RUNNING 24×7' : 'PAUSED') + '</span></div>';
      h += '<div class="tiny mono" id="scan_tick">sweeps ' + a.sweeps + ' · last ' + (a.lastSweepAt ? ago(a.lastSweepAt) + ' ago' : '—') + ' · sealed ' + a.sealedTotal + ' · every ' + Math.round(S0.intervalMs / 1000) + ' s while the VPN runs</div>';
      h += '<div class="coverage" id="scan_modes">' + S0.modeRows.map(function (m) {
        const n = a.sealByMode[m[0]] || 0;
        return '<div class="cov" data-m="' + m[0] + '"><b>' + (a.autoSeal && a.scan24x7 ? '✓' : '–') + ' ' + n + '</b><span>' + esc(m[1]) + '</span></div>';
      }).join('') + '</div>';
      h += '<div class="tiny">now: <b>' + esc(sinkholeModeLabel(mode)) + '</b> · pinned room hosts are never sealed' + (mode === 'STREAM_HOLD' ? ' · seals made in hold stay RAM-only until the hold stops (zero-log + write guard)' : '') + '</div>';
      h += '<div class="fchips"><button class="pillbtn" data-act="attack-scan-all">Scan all sources now</button>' +
        '<button class="pillbtn" data-act="attack-discover">Simulate new discovery</button>' +
        '<button class="pillbtn" data-act="attack-scan">Simulate port scan</button>' +
        (a.sinkholed.length ? '<button class="pillbtn" data-act="attack-release">Release cuts</button>' : '') + '</div>';
      const ls = a.lastScan;
      if (ls) h += '<div class="tiny mono" id="scan_last">' + esc(sinkholeModeLabel(ls.mode)) + ' · ' + esc(ls.trigger) + ' · ' + ago(ls.at) + ' ago · ' + ls.total + ' hosts · ' +
        ls.candidates + ' candidates · ' + ls.sealed + ' sealed this sweep · ' + ls.pinned + ' pinned · ' + ls.allowed + ' allowed</div>';
      h += '<div class="pinlist" id="scan_report">' + S0.sources.map(function (s) {
        const n = ls && ls.bySrc ? (ls.bySrc[s[0]] || 0) : 0;
        return '<div class="pinrow" data-s="' + s[0] + '"><span class="mono">' + s[0] + '</span><span class="grow"><b>' + esc(s[1]) + '</b><i>' + esc(s[2]) + '</i></span><span class="badge ' + (n ? 'st-live' : 'st-by-design') + '">' + n + ' hosts</span></div>';
      }).join('') + '</div>';
      const cand = (a.pending || []).map(function (p) { return { host: hostNorm(p.host), cat: p.cat, srcs: ['discovery'], verdict: 'SEAL' }; })
        .concat(a.sealed.slice(0, 8).map(function (x) { return { host: x.host, cat: x.cat, srcs: [x.trigger], verdict: 'SEALED', ram: x.ram }; }))
        .concat(scan.hosts.filter(function (x) { return x.verdict === 'PINNED'; }).slice(0, 4));
      if (cand.length) {
        h += '<div class="pinlist" id="scan_cands">' + cand.map(function (x) {
          const cls = x.verdict === 'SEALED' ? (x.ram ? 'st-partial' : 'st-live') : (x.verdict === 'PINNED' ? 'st-by-design' : 'st-missing');
          const word = x.verdict === 'SEALED' ? (x.ram ? 'SEALED · RAM' : 'SEALED') : x.verdict;
          return '<div class="pinrow" data-h="' + esc(x.host) + '"><span class="mono">' + esc(x.cat) + '</span><span class="grow"><b>' + esc(x.host) + '</b><i>' + esc(x.srcs.join(' · ')) + '</i></span><span class="badge ' + cls + '">' + word + '</span></div>';
        }).join('') + '</div>';
      }
      if (a.sinkholed.length) {
        h += '<div class="pinlist" id="atk_cuts">' + a.sinkholed.map(function (x) {
          return '<div class="pinrow"><span class="mono">' + esc(x.ip) + '</span><span class="grow"><b>' + esc(x.host) + '</b><i>' + x.ports.join('/') + ' · ' + x.hits + '× · cut ' + (x.minutes) + ' min ' + ago(x.at) + ' ago</i></span>' +
            '<button class="btn ghost small" data-act="attack-release" data-ip="' + esc(x.ip) + '">Release</button></div>';
        }).join('') + '</div>';
      }
      if (paranoidActive() && !a.on) h += '<div class="banner info">Paranoid Zero-Trust threshold is active at 60 PPS for detection — the cut is off while the sinkhole is disarmed.</div>';
      h += '<div class="hint">' + esc(S0.doctrine) + '</div>';
      h += '<ul class="gaplist">' + S0.limits.map(function (x) { return '<li>' + esc(x) + '</li>'; }).join('') + '</ul>';
    }
    h += '<div class="hint">' + esc(D0.limits) + '</div>';
    h += '</section>';
    return h;
  }

  // Attack prevention — 6 classes: DDoS, mining, phishing/fake page, load, virus, malware (round 8c).
  function threatCardHtml() {
    const T = S.threat, list = D.THREATS, n = threatArmedCount();
    let h = '<div class="sec-t">Attack prevention <span class="tiny">DDoS · mining · phishing · load · virus · malware</span></div>';
    h += '<section class="card ctrl ' + (n === list.length ? 'ok' : (n ? 'warn' : '')) + '">';
    h += '<div class="row between"><b>6 attack classes</b><span class="badge ' + (n === list.length ? 'st-live' : (n ? 'st-partial' : 'st-by-design')) + '" id="threat_state">' + n + '/' + list.length + (n === list.length ? ' ARMED' : (n ? ' PARTIAL' : ' OFF')) + '</span></div>';
    h += '<div class="pinlist" id="threat_rows">' + list.map(function (t) {
      return '<div class="pinrow" data-t="' + t.id + '"><span class="mono">' + t.id + '</span><span class="grow"><b>' + esc(t.name) + '</b><i>' + esc(t.sub) + '</i></span><span class="badge ' +
        (threatArmed(t.id) ? 'st-live' : 'st-by-design') + '">' + (threatArmed(t.id) ? 'ARMED' : 'OFF') + '</span></div>';
    }).join('') + '</div>';
    h += list.map(function (t) { return logSwitch('threat-toggle', threatArmed(t.id), t.name, t.sub, t.id); }).join('');
    h += '<div class="fchips">' + list.map(function (t) {
      return '<button class="pillbtn ' + (T.last && T.last.id === t.id ? 'on' : '') + '" data-act="threat-sim" data-id="' + t.id + '" title="' + esc(t.sim) + '">Try ' + t.id.toLowerCase() + '</button>';
    }).join('') + '</div>';
    if (T.last) {
      const L = T.last, bad = L.steps.filter(function (s) { return !s.ok; }).length;
      const TX = list.filter(function (x) { return x.id === L.id; })[0];
      h += '<div class="row between" id="threat_head"><b>' + esc(TX ? TX.name : L.id) + ' · ' + esc(TX ? TX.sim : '') + '</b><span class="badge ' + (bad ? 'st-missing' : 'st-live') + '" id="threat_verdict">' + (bad ? 'PASSED' : 'BLOCKED') + '</span></div>';
      h += '<div class="pinlist" id="threat_plan">' + L.steps.map(function (s) {
        return '<div class="pinrow" data-c="' + s.code + '"><span class="mono">' + s.code.replace('TH_', '') + '</span><span class="grow"><i>' + esc(s.text) +
          '</i></span><span class="badge ' + (s.ok ? 'st-live' : 'st-missing') + '">' + (s.ok ? 'OK' : 'GAP') + '</span></div>';
      }).join('') + '</div>';
      if (TX) {
        h += '<div class="tiny mono" id="threat_evidence">' + esc(L.id) + ' evidence: ' + esc(TX.evidence) + '</div>';
        if (TX.ports && TX.ports.length) h += '<div class="tiny mono">ports ' + TX.ports.join(' / ') + '</div>';
        if (TX.hosts && TX.hosts.length) h += '<div class="tiny mono">hosts ' + esc(TX.hosts.slice(0, 5).join(' · ')) + '</div>';
        h += '<ul class="gaplist">' + TX.mech.map(function (m) { return '<li>' + esc(m) + '</li>'; }).join('') + '<li>' + esc(TX.limit) + '</li></ul>';
      }
    }
    h += '<div class="tiny mono" id="threat_counts">events ' + (T.events || 0) + ' · ' + list.map(function (t) { return t.id + ' ' + (T.counts[t.id] || 0); }).join(' · ') + '</div>';
    h += '</section>';
    return h;
  }

  function antiPushCardHtml() {
    const forced = holdProf('push');
    const p = effectivePush(), cov = D.pushCoverage(p);
    const hostsBlocked = cov.fcm + cov.vendor + cov.prompt + cov.overlay;
    const exemptable = S.apps.filter(function (a) { return !a.sys && D.ANTI_PUSH.core.indexOf(a.pkg) < 0; }).slice(0, 4);
    let h = '<div class="sec-t">Anti-push messaging <span class="tiny">FCM · vendor push · prompts · overlays</span></div>';
    h += '<section class="card ctrl ' + (p.global ? 'ok' : '') + '">';
    h += '<div class="row between"><b>Push Messaging Blocker</b><span class="badge ' + (p.global ? 'st-live' : 'st-by-design') + '">' + (p.global ? 'BLOCKING' : 'OFF') + (forced ? ' · HOLD MODE' : '') + '</span></div>';
    if (forced) h += '<div class="banner info">Stream Hold Mode is forcing this on for the whole device while it runs — release the hold to go back to the switch below.</div>';
    h += '<div class="tiny">' + (p.global ? hostsBlocked + ' hosts + ' + cov.ports + ' ports dropped for every app except the exempt ones, before Lockdown overrides' : 'Nothing is blocked — every push ping reaches its app') + '</div>';
    h += logSwitch('push-toggle', p.global, 'Block push messaging (all apps)', 'prefs.blockPushGlobal — the master switch');
    if (p.global) {
      h += logSwitch('push-toggle', p.mqtt, 'Block MQTT / FCM ports', '1883, 8883, 5228-5230 — prefs.blockPushMqttPorts (read by no engine path today)');
      h += logSwitch('push-toggle', p.overlay, 'Block overlay signalling', 'popup / banner / float trigger hosts — prefs.blockOverlaySignalingGlobal');
      h += '<div class="coverage"><div class="cov"><b>' + cov.fcm + '</b><span>FCM / MTalk</span></div><div class="cov"><b>' + cov.vendor + '</b><span>vendor push</span></div><div class="cov"><b>' + cov.prompt + '</b><span>in-app prompts</span></div><div class="cov"><b>' + cov.overlay + '</b><span>overlay hosts</span></div><div class="cov"><b>' + cov.ports + '</b><span>push ports</span></div></div>';
      h += '<div class="sec-t flush">Push allow-list <span class="tiny">tap to exempt an app</span></div>';
      h += '<div class="row gap2">' + exemptable.map(function (a) {
        const on = p.exempt.indexOf(a.pkg) >= 0;
        return '<button class="pillbtn ' + (on ? 'on' : '') + '" data-act="push-exempt" data-p="' + esc(a.pkg) + '">' + esc(a.name) + (on ? ' ✓' : '') + '</button>';
      }).join('') + '</div>';
      h += '<div class="hint"><b>Play services and GSF are always exempt</b> — FCM shares their UID with Play and sign-in, so cutting it breaks the phone. ' + esc(D.ANTI_PUSH.limit) + '</div>';
    }
    h += '</section>';
    return h;
  }

  // ------------------------------------------------------------------ APPS
  function viewApps() {
    const q = S.searchApp.trim().toLowerCase();
    const list = S.apps.filter(function (a) { return !q || a.name.toLowerCase().indexOf(q) >= 0 || a.pkg.toLowerCase().indexOf(q) >= 0; });
    let h = '<div class="pad">';
    h += '<div class="row between"><h2>Apps &amp; rules</h2><span class="tiny">tap ⋮ for the controller</span></div>';
    h += defaultsCard();
    h += '<input id="f_appSearch" class="inp" data-input="appSearch" placeholder="Search apps" value="' + esc(S.searchApp) + '">';
    h += '<div class="list">' + list.map(appRow).join('') + '</div>';
    h += '<div class="hint">Every row has the same <b>⋮</b> controller: 60 grouped switches, quick grid, search and the nav entries (Permissions, Isolation Wi-Fi, Stream Mode).</div>';
    h += '</div>';
    return h;
  }

  // Round 5 — "Defaults (white/blacklist)", the NetGuard settings card that NetFVP lacked.
  function defaultsCard() {
    const d = S.defaults;
    const n = D.defaultBlockedCount(d, S.apps);
    const untouched = S.apps.filter(function (a) { return !a.custom; }).length;
    const rows = [
      ['blockWifiByDefault', 'Block Wi-Fi by default', 'whitelist_wifi — new & untouched apps get no Wi-Fi'],
      ['blockMobileByDefault', 'Block mobile by default', 'whitelist_other — new & untouched apps get no mobile data'],
      ['blockRoamingByDefault', 'Block roaming by default', 'whitelist_roaming'],
      ['applyScreenOnRules', "Apply 'when screen on' rules", 'screen_on — the two overrides below only apply while the screen is on'],
      ['allowWifiScreenOn', 'Allow Wi-Fi when screen on', 'screen_wifi — global override'],
      ['allowMobileScreenOn', 'Allow mobile when screen on', 'screen_other — global override'],
      ['meteredWifiUsesMobileRules', 'Metered Wi-Fi uses mobile rules', 'metered — paid/hotspot Wi-Fi counts as mobile'],
      ['homeOnly', 'Wi-Fi rules only on home SSIDs', 'wifi_homes — ' + D.HOME_SSIDS.join(', ') + '; every other Wi-Fi uses mobile rules'],
    ];
    let h = '<section class="card defaults"><div class="row between"><div><div class="kicker">DEFAULTS (WHITE/BLACKLIST)</div>' +
      '<div class="ct">' + esc(D.newAppVerdict(d)) + '</div>' +
      '<div class="cs">' + n + ' of ' + S.apps.length + ' apps have no rule yet (' + untouched + ' untouched) → decided by these defaults.</div></div></div>';
    h += rows.map(function (r) {
      const k = r[0];
      const v = k === 'homeOnly' ? d.homeSsids.length > 0 : !!d[k];
      return '<div class="actrow sm"><div class="grow"><div class="al">' + esc(r[1]) + '</div><div class="ah">' + esc(r[2]) + '</div></div>' +
        '<button class="sw ' + (v ? 'on' : '') + '" role="switch" aria-checked="' + v + '" data-act="def-toggle" data-k="' + k + '" aria-label="' + esc(r[1]) + '"><i></i></button></div>';
    }).join('');
    h += '<div class="hint">Adopted from NetGuard: a <b>default mode</b> so a freshly installed app is blocked until you allow it, instead of being allowed until you open a 60-switch sheet.</div></section>';
    return h;
  }

  function appRow(a) {
    const badges = [];
    if (a.iso) badges.push('<span class="badge iso">ISO</span>');
    if (S.stream.active && S.stream.pkg === a.pkg) badges.push('<span class="badge stream">STREAM</span>');
    if (a.vals.isPaymentApp) badges.push('<span class="badge pay">PAY</span>');
    if (a.sys) badges.push('<span class="badge sys">SYS</span>');
    if (!a.custom) badges.push('<span class="badge def">DEFAULT</span>');
    if (isShared(a)) badges.push('<span class="badge uid">UID</span>');
    function pill(on, label) {
      return '<span class="pill ' + (on ? 'on' : 'off') + '">' + label + '</span>';
    }
    const w = netDecide(a, 'WIFI', 'ON').allowed, m = netDecide(a, 'MOBILE', 'ON').allowed, off = !!a.vals.allowScreenOff;
    return '<div class="approw" data-act="open-app" data-pkg="' + esc(a.pkg) + '">' +
      '<div class="appico" style="background:' + a.color + '22;color:' + a.color + ';border-color:' + a.color + '55">' + esc(a.glyph) + '</div>' +
      '<div class="appmid"><div class="appname">' + esc(a.name) + ' ' + badges.join('') + '</div>' +
      '<div class="apppkg">' + esc(a.pkg) + '</div>' +
      '<div class="pills">' + pill(w, 'Wi-Fi') + pill(m, 'Mobile') + pill(off, 'Screen off') + pill(!!a.vals.allowForeground, 'FG') + pill(!!a.vals.allowBackground, 'BG') + '</div></div>' +
      '<button class="dots" data-act="open-app" data-pkg="' + esc(a.pkg) + '" aria-label="More actions for ' + esc(a.name) + '">⋮</button>' +
      '</div>';
  }

  // ------------------------------------------------------------------ APP SHEET (overflow controller)
  function sheetHtml() {
    if (S.sheet.type !== 'app') return '';
    const a = appByPkg(S.sheet.pkg); if (!a) return '';
    const q = (S.sheet.q || '').trim().toLowerCase();
    const total = D.ACTIONS.length;
    const on = protectionsOn(a);
    let h = '<div class="scrim" data-act="close-sheet"></div>';
    h += '<div class="sheet" role="dialog" aria-label="App controls"><div class="grab"></div>';
    h += '<div class="sheet-head"><div class="appico" style="background:' + a.color + '22;color:' + a.color + ';border-color:' + a.color + '55">' + esc(a.glyph) + '</div>' +
      '<div class="grow"><div class="appname">' + esc(a.name) + '</div><div class="apppkg">' + esc(a.pkg) + (a.iso ? ' · in Isolation Box' : '') + '</div></div>' +
      '<button class="btn ghost small" data-act="close-sheet">Close</button></div>';
    h += '<div class="sheet-sum"><span class="chip">' + on + ' of ' + total + ' protections on</span><div class="tiny">' + esc(plainSummary(a)) + '</div></div>';

    // Round 5 — NetGuard-style 2x2 matrix (Wi-Fi / mobile x screen on / off) + shared UID row
    const mtx = D.netMatrix(S.defaults, appPolicy(a));
    h += '<div class="sec-t">Network × screen <span class="tiny">defaults + per-app columns, live</span></div><div class="matrix">';
    h += mtx.map(function (c) {
      return '<button class="mcell ' + (c.allowed ? 'ok' : 'bad') + '" data-act="matrix-cell" data-pkg="' + esc(a.pkg) + '" data-kind="' + c.net + '" data-screen="' + c.screen + '">' +
        '<b>' + (c.net === 'WIFI' ? 'Wi-Fi' : 'Mobile') + ' · ' + (c.screen === 'ON' ? 'screen on' : 'screen off') + '</b>' +
        '<span>' + (c.allowed ? 'ALLOWED' : 'BLOCKED') + '</span><i>' + esc(c.reason) + '</i></button>';
    }).join('');
    h += '</div>';
    if (a.sharedUid) {
      const rel = relatedApps(a);
      h += '<div class="hint uidhint"><b>Shared UID</b> <span class="flag">' + esc(a.sharedUid) + '</span> — ' +
        rel.length + ' apps share one kernel identity (' + esc(rel.map(function (x) { return x.name; }).join(', ')) + '). A switch you flip here is applied to all of them.' +
        (conflictFlag(a) ? ' <b class="warn-txt">Conflicting values found — they will be aligned on the next change.</b>' : '') + '</div>';
    }
    // quick grid — first 12 by default (MAX_QUICK in the Kotlin kit), the rest behind one tap
    const quick = D.ACTIONS.filter(function (x) { return x.compact; });
    const shown = S.sheet.showQuick ? quick : quick.slice(0, 12);
    h += '<div class="sec-t">Quick grid <span class="tiny">' + quick.length + ' one-tap pills</span></div><div class="qgrid">';
    h += shown.map(function (x) {
      const v = !!a.vals[x.flag];
      return '<button class="qpill ' + (v ? 'on' : 'off') + '" data-act="toggle-action" data-id="' + x.id + '" data-pkg="' + esc(a.pkg) + '" aria-checked="' + v + '">' +
        '<i></i>' + esc(x.label) + '</button>';
    }).join('');
    h += '<button class="qpill more" data-act="quick-more">' + (S.sheet.showQuick ? 'Show less' : 'Show all ' + quick.length) + '</button>';
    h += '</div>';
    if (q) h += '<div class="hint">Filtering by “' + esc(q) + '”</div>';
    // groups
    D.GROUPS.forEach(function (g) {
      const items = D.ACTIONS.filter(function (x) { return x.group === g[0] && (!q || x.label.toLowerCase().indexOf(q) >= 0 || x.help.toLowerCase().indexOf(q) >= 0 || g[0].toLowerCase().indexOf(q) >= 0); });
      if (!items.length) return;
      const key = a.pkg + '|' + g[0];
      const collapsedDefault = (g[0] === 'SYSTEM' || g[0] === 'CONTENT');
      const open = q ? true : (S.openGroups[key] !== undefined ? S.openGroups[key] : !collapsedDefault);
      const onCount = items.filter(function (x) { return a.vals[x.flag]; }).length;
      h += '<div class="sec-h" data-act="toggle-group" data-key="' + esc(key) + '"><span>' + esc(g[1]) + '</span><span class="tiny">' + onCount + '/' + items.length + ' ' + (open ? '▾' : '▸') + '</span></div>';
      if (open) {
        h += '<div class="sec-body">' + items.map(function (x) {
          const v = !!a.vals[x.flag];
          return '<div class="actrow"><div class="grow"><div class="al">' + esc(x.label) + (x.danger === 2 ? ' <span class="badge risk">RISKY</span>' : (x.danger === 1 ? ' <span class="badge caution">CAUTION</span>' : '')) + '</div><div class="ah">' + esc(x.help) + ' <span class="flag">' + x.flag + '</span></div></div>' +
            '<button class="sw ' + (v ? 'on' : '') + '" role="switch" aria-checked="' + v + '" data-act="toggle-action" data-id="' + x.id + '" data-pkg="' + esc(a.pkg) + '"><i></i></button></div>';
        }).join('') + '</div>';
      }
    });
    // nav
    h += '<div class="sec-t">Navigation</div><div class="navlist">';
    D.NAV_ACTIONS.forEach(function (n) {
      if (n.id === 'nav_isolation_wifi' && !a.iso) return;
      let st = '';
      if (n.id === 'nav_permissions') st = 'OS permissions, drift & cut-off';
      if (n.id === 'nav_connections') st = a.blocked24h + ' blocked / 24h';
      if (n.id === 'nav_isolation_box') st = a.iso ? 'In box — tap to remove' : 'Isolate this app';
      if (n.id === 'nav_isolation_wifi') st = isoWifiAllowed(a.pkg) ? 'Wi-Fi allowed in box' : 'Wi-Fi sealed in box';
      if (n.id === 'nav_stream_mode') st = S.stream.active && S.stream.pkg === a.pkg ? 'Stream Mode active' : 'Mark stream-safe & start';
      if (n.id === 'nav_rules_sheet') st = 'All 60 switches, grouped';
      if (n.id === 'reset_app') st = 'Undo every per-app change';
      if (n.id === 'copy_adb') st = 'ADB commands for this app';
      if (n.id === 'view_logs') st = 'Reason codes for blocked flows';
      h += '<button class="navrow" data-act="nav" data-id="' + n.id + '" data-pkg="' + esc(a.pkg) + '"><div><div class="al">' + esc(n.label) + '</div><div class="ah">' + esc(st) + '</div></div><div class="chev">›</div></button>';
    });
    h += '</div><div class="sheet-pad"></div></div>';
    return h;
  }

  // ------------------------------------------------------------------ NETWORK
  function viewNetwork() {
    const ms = D.netMasterState(S.net);
    let h = '<div class="pad">';
    h += '<div class="row between"><h2>Network control</h2><span class="tiny">generated from NetworkCatalog</span></div>';
    // surface 1
    h += '<div class="card master"><div class="row between"><div><div class="kicker">SURFACE 1 · TOP SWITCH</div><div class="ct">All networks</div><div class="cs">' + esc(ms.label) + '</div></div>' +
      '<button class="sw big ' + (ms.allOn ? 'on' : '') + '" role="switch" aria-checked="' + ms.allOn + '" data-act="net-master-top"><i></i></button></div>' +
      '<div class="tiny">Toggles: all-on → all-off, anything else → all-on.</div></div>';
    // groups
    D.NET_GROUPS.forEach(function (g) {
      const cats = D.NET_CATS.filter(function (c) { return D.KIND_TO_GROUP[c.kind] === g.id; });
      h += '<div class="sec-t">' + esc(g.title) + ' <span class="tiny">' + esc(g.sub) + '</span></div>';
      h += cats.map(function (c) {
        const v = c.state ? true : (S.net[c.id] !== false);
        const off = c.state;
        const isProt = !!c.prot && !c.state;
        const badge = c.prot
          ? (c.state ? '' : (c.exists ? ' <span class="badge live">live pref</span>' : ' <span class="badge new">NEW PREF</span>'))
          : (c.isNew ? ' <span class="badge new">NEW</span>' : '');
        const stateTxt = c.id === 'p_https' ? 'allowed · encrypted' : (c.id === 'p_tls_old' ? 'warn only' : 'state row');
        return '<div class="netrow' + (c.prot ? ' prot' : '') + '"><div class="grow"><div class="al">' + esc(c.label) + badge +
          (c.globalKey ? ' <span class="flag">' + esc(c.globalKey) + '</span>' : '') +
          '</div><div class="ah">' + esc(c.desc) + (c.appFlag ? ' · per-app: <span class="flag">' + esc(c.appFlag) + '</span>' : '') + '</div></div>' +
          (off ? '<span class="badge state">' + stateTxt + '</span>'
            : (isProt ? '<span class="protword ' + (v ? 'bad' : 'ok') + '">' + (v ? 'BLOCKED' : 'ALLOWED') + '</span>' : '') +
              '<button class="sw ' + (v ? 'on' : '') + '" role="switch" aria-checked="' + v + '" data-act="net-toggle" data-id="' + c.id + '" aria-label="' + esc(c.label) + '"><i></i></button>') +
          '</div>';
      }).join('');
      if (g.id === 'protocols') {
        const armed = cats.filter(function (c) { return c.prot && !c.state && S.net[c.id] !== false; }).length;
        const blocks = cats.filter(function (c) { return c.prot && !c.state; }).length;
        h += '<div class="hint prot"><b>' + armed + ' of ' + blocks + ' protocol blocks armed.</b> Switch ON = traffic on those ports is dropped. ' +
          'URL scheme: <span class="flag">http://</span> → blocked by Block plain HTTP · <span class="flag">https://</span> → allowed (encrypted, only SNI visible) · ' +
          '<span class="flag">ftp://</span> → nothing blocks it in the shipped APK until <span class="flag">blockFtpProtocolGlobal</span> exists.</div>';
      }
    });
    h += '<div class="netbottom"><div class="nb-txt"><b>' + esc(ms.label) + '</b><span class="tiny">SURFACE 2 · UNDER THE MENU (explicit)</span></div>' +
      '<div class="row gap"><button class="btn ghost" data-act="net-master" data-on="0">ALL OFF</button><button class="btn primary" data-act="net-master" data-on="1">ALL ON</button></div></div>';
    h += '<div class="hint">Surface 3 is the pill in the header on every screen: <b>All networks ' + ms.on + '/' + ms.total + '</b>. All three read and write the same map, so they can never disagree.</div>';
    h += '</div>';
    return h;
  }

  // ------------------------------------------------------------------ ISOLATION
  function viewIsolation() {
    const isoApps = S.apps.filter(function (a) { return a.iso; });
    const wifiCount = Object.keys(S.iso.wifiAllowed).filter(function (k) { return S.iso.wifiAllowed[k]; }).length;
    const fp = isoFingerprint();
    let h = '<div class="pad">';
    h += '<div class="row between"><h2>Isolation Box</h2><button class="sw ' + (S.iso.session ? 'on' : '') + '" role="switch" data-act="iso-session"><i></i></button></div>';
    h += '<div class="stats"><div class="stat"><b>' + isoApps.length + '</b><span>apps in box</span></div><div class="stat"><b>' + wifiCount + '</b><span>Wi-Fi allowed in box</span></div><div class="stat"><b>' + S.iso.leaks + '</b><span>leaks blocked</span></div></div>';
    h += '<div class="fpg"><div class="tiny">ACTIVE POLICY SHA-256 FINGERPRINT (v2 — includes the Wi-Fi policy)</div><div class="hash">' + fp + '</div></div>';
    h += '<div class="sec-t">Wi-Fi in the box</div><div class="modes">';
    D.ISO_MODES.forEach(function (m) {
      h += '<button class="mode ' + (S.iso.mode === m.id ? 'sel' : '') + '" data-act="iso-mode" data-m="' + m.id + '"><b>' + esc(m.label) + '</b><span>' + esc(m.desc) + '</span></button>';
    });
    h += '</div>';
    if (S.iso.mode === 'ALLOWLIST' && wifiCount === 0) h += '<div class="warn">No app can use Wi-Fi in the box — tick the apps that should.</div>';
    h += '<div class="sec-t">Box rules</div>';
    [['airgap', '100% Offline (air-gap)', 'Cuts all internet for isolated apps.'],
    ['bgLan', 'Block background & LAN scans', 'Stops isolated apps from sending data when closed or scanning the local network.'],
    ['stripAds', 'Block ads & trackers inside box', 'For all boxed apps, even if ads are allowed elsewhere.'],
    ['cleartext', 'Force HTTPS/TLS & DoH', 'Blocks port 80, plain DNS 53, QUIC and STUN leaks.'],
    ['ipLoc', 'Block IP sharing & location lookups', 'Stops real-IP and geo-IP lookups.'],
    ['proxy', 'Prefer proxy tunnel (SOCKS5/Tor)', 'Flags isolated apps for the upstream proxy.'],
    ['wipe', 'Clear clipboard on exit', 'Erases copied passwords/links when the box is turned off.']].forEach(function (r) {
      const v = !!S.iso[r[0]];
      h += '<div class="actrow"><div class="grow"><div class="al">' + r[1] + '</div><div class="ah">' + r[2] + '</div></div><button class="sw ' + (v ? 'on' : '') + '" data-act="iso-global" data-k="' + r[0] + '"><i></i></button></div>';
    });
    h += '<div class="sec-t">Apps <span class="tiny">per-app Wi-Fi pill = one tap</span></div>';
    h += S.apps.map(function (a) {
      const wOn = isoWifiAllowed(a.pkg);
      return '<div class="isorow"><div class="appico" style="background:' + a.color + '22;color:' + a.color + ';border-color:' + a.color + '55">' + esc(a.glyph) + '</div>' +
        '<div class="grow"><div class="appname">' + esc(a.name) + '</div><div class="apppkg">' + esc(a.pkg) + '</div></div>' +
        (a.iso ? '<button class="pillbtn ' + (wOn ? 'on' : 'off') + '" data-act="iso-wifi" data-pkg="' + esc(a.pkg) + '">Wi-Fi: ' + (S.iso.mode === 'INHERIT' ? 'app rule' : (S.iso.mode === 'ALL_BLOCKED' ? 'sealed' : (wOn ? 'ON in box' : 'OFF in box'))) + '</button>' : '') +
        '<button class="btn ghost small" data-act="iso-inbox" data-pkg="' + esc(a.pkg) + '">' + (a.iso ? 'In Box' : 'Isolate') + '</button>' +
        '<button class="dots" data-act="open-app" data-pkg="' + esc(a.pkg) + '">⋮</button></div>';
    }).join('');
    h += '<div class="hint">Enforcement order: air-gap → background/screen-off → per-app Wi-Fi allow-list → cellular/other transports → normal app rules. Reasons: <span class="flag">ISOLATION_WIFI_BLOCKED</span> <span class="flag">ISOLATION_WIFI_ALLOWLISTED</span> <span class="flag">ISOLATION_AIRGAP</span>.</div>';
    h += '</div>';
    return h;
  }

  // ------------------------------------------------------------------ PERMISSIONS
  function permCards() {
    const q = S.perms.query.trim().toLowerCase();
    const f = S.perms.filter;
    const tab = S.perms.tab;
    let list = S.apps.filter(function (a) {
      const inTab = tab === 'SYSTEM' ? (a.sys && !a.core) : !(a.sys && !a.core);
      if (!inTab) return false;
      if (q && a.name.toLowerCase().indexOf(q) < 0 && a.pkg.toLowerCase().indexOf(q) < 0) return false;
      const c = permCounts(a);
      if (f === 'CUT') return c.cut > 0;
      if (f === 'DRIFT') return c.drift > 0;
      if (f !== 'ALL') return a.entries.some(function (e) { return e.domain === f; });
      return true;
    });
    list.sort(function (x, y) {
      if (S.perms.sort === 'name') return x.name.localeCompare(y.name);
      return (permCounts(y).cut + permCounts(y).drift) - (permCounts(x).cut + permCounts(x).drift);
    });
    return list;
  }

  function viewPermissions() {
    const gaps = D.READINESS.filter(function (g) { return !S.perms.gaps[g.id]; });
    const cards = permCards();
    const allCut = S.apps.reduce(function (n, a) { return n + permCounts(a).cut; }, 0);
    const drift = S.apps.reduce(function (n, a) { return n + permCounts(a).drift; }, 0);
    let h = '<div class="pad">';
    h += '<div class="row between"><h2>Permission Manager</h2><button class="btn ghost small" data-act="perm-sort">Sort: ' + S.perms.sort + '</button></div>';
    h += '<div class="hint">route <span class="flag">' + esc(routeForView()) + '</span> — reachable from every app ⋮ → Permissions &amp; audit</div>';
    if (gaps.length) {
      h += '<div class="warn"><b>' + gaps.length + ' permission' + (gaps.length > 1 ? 's' : '') + ' missing — some rules cannot work</b>' +
        gaps.map(function (g) { return '<div class="gapline"><div><b>' + g.label + '</b><div class="ah">' + esc(g.why) + '</div></div><button class="btn ghost small" data-act="perm-gap" data-id="' + g.id + '">Grant</button></div>'; }).join('') + '</div>';
    } else {
      h += '<div class="ok-banner">All required permissions present — per-SIM, generation, foreground and background rules are fully enforceable.</div>';
    }
    h += '<div class="stats"><div class="stat"><b>' + cards.length + '</b><span>apps listed</span></div><div class="stat"><b>' + allCut + '</b><span>permissions cut</span></div><div class="stat"><b>' + drift + '</b><span>OS drift</span></div></div>';
    h += '<div class="row gap2"><button class="chipbtn ' + (S.perms.tab === 'INSTALLED' ? 'sel' : '') + '" data-act="perm-tab" data-t="INSTALLED">Installed</button>' +
      '<button class="chipbtn ' + (S.perms.tab === 'SYSTEM' ? 'sel' : '') + '" data-act="perm-tab" data-t="SYSTEM">System (non-core)</button></div>';
    h += '<input id="f_permQuery" class="inp" data-input="permQuery" placeholder="Search apps" value="' + esc(S.perms.query) + '">';
    h += '<div class="fchips">' + D.PERM_FILTERS.map(function (f) {
      return '<button class="chipbtn ' + (S.perms.filter === f.id ? 'sel' : '') + '" data-act="perm-filter" data-f="' + f.id + '">' + f.label + '</button>';
    }).join('') + '</div>';
    // bulk bar
    h += '<div class="bulk"><div class="sec-t">One-click bulk cut</div><div class="fchips">' + D.PERM_PRESETS.map(function (p) {
      return '<button class="chipbtn ' + (S.perms.preset === p.id ? 'sel' : '') + '" data-act="perm-preset" data-p="' + p.id + '">' + p.label + (p.seal ? ' + net' : '') + '</button>';
    }).join('') + '</div><div class="row between"><div class="row gap2"><button class="chipbtn ' + (S.perms.scope === 'CURRENT_TAB' ? 'sel' : '') + '" data-act="perm-scope" data-s="CURRENT_TAB">This tab</button>' +
      '<button class="chipbtn ' + (S.perms.scope === 'ALL_NON_CORE' ? 'sel' : '') + '" data-act="perm-scope" data-s="ALL_NON_CORE">All non-core</button></div>' +
      '<button class="btn primary small" data-act="perm-bulk">Cut ' + D.PERM_PRESETS.filter(function (p) { return p.id === S.perms.preset; })[0].label + '</button></div></div>';
    // cards
    if (!cards.length) h += '<div class="hint">No apps match this filter.</div>';
    h += cards.map(function (a) {
      const c = permCounts(a);
      const open = !!S.perms.expanded[a.pkg];
      let s = '<div class="pcard"><div class="pcard-head" data-act="perm-expand" data-pkg="' + esc(a.pkg) + '">' +
        '<div class="appico" style="background:' + a.color + '22;color:' + a.color + ';border-color:' + a.color + '55">' + esc(a.glyph) + '</div>' +
        '<div class="grow"><div class="appname">' + esc(a.name) + (a.core ? ' <span class="badge sys">CORE OS</span>' : '') + (a.sideload ? ' <span class="badge risk">SIDELOAD</span>' : '') + '</div>' +
        '<div class="apppkg">' + esc(a.pkg) + '</div></div>' +
        '<div class="pnums"><span class="' + (c.cut ? 'nbad' : 'ngood') + '">' + c.cut + ' cut</span><span class="' + (c.drift ? 'nbad' : 'ngood') + '">' + c.drift + ' drift</span></div>' +
        '<div class="chev">' + (open ? '▾' : '›') + '</div></div>';
      if (open) {
        s += '<div class="pbody">' + a.entries.map(function (e) {
          return '<div class="actrow sm"><div class="grow"><div class="al">' + esc(e.label) + ' <span class="flag">' + e.domain + '</span>' + (e.drift ? ' <span class="badge caution">DRIFT</span>' : '') + '</div>' +
            '<div class="ah">' + (e.granted ? 'OS: GRANTED' : 'OS: DENIED') + ' · ' + (e.allowed ? 'allowed by policy' : 'CUT by policy') + '</div></div>' +
            '<button class="sw ' + (e.allowed ? 'on' : '') + '" role="switch" data-act="perm-toggle-entry" data-pkg="' + esc(a.pkg) + '" data-p="' + esc(e.p) + '"><i></i></button></div>';
        }).join('') +
          '<div class="row gap2 pacts"><button class="btn ghost small" data-act="perm-cut-app" data-pkg="' + esc(a.pkg) + '">Cut app</button>' +
          '<button class="btn ghost small" data-act="perm-restore" data-pkg="' + esc(a.pkg) + '">Restore</button>' +
          '<button class="btn ghost small" data-act="perm-seal" data-pkg="' + esc(a.pkg) + '">Seal network</button></div></div>';
      }
      s += '</div>';
      return s;
    }).join('');
    h += '</div>';
    return h;
  }
  function routeForView() {
    const o = { installed: null, filter: null };
    return 'permissions' + (S.perms.query ? '?pkg=' + S.perms.query : (S.perms.filter !== 'ALL' ? '?filter=' + S.perms.filter.toLowerCase() : ''));
  }

  // ------------------------------------------------------------------ STREAM
  function viewStream() {
    const p = streamProfile();
    const a = S.stream.active ? appByPkg(S.stream.pkg) : null;
    let h = '<div class="pad">';
    h += '<div class="row between"><h2>Stream Mode</h2><span class="tiny">' + esc(S.stream.preset) + (paranoidActive() ? ' · base ' + D.PARANOID.id : '') + '</span></div>';
    h += liveHoldHtml();
    if (!S.stream.active) {
      h += '<div class="hint">One tap applies the whole profile below to the chosen app and freezes tunnel reconfiguration. No popup · no overlay · no push · no PIN · no cut trigger.</div>';
      h += '<div class="sec-t">App</div>' + S.apps.filter(function (x) { return !x.sys || x.pkg === 'com.vendor.live'; }).map(function (x) {
        return '<button class="pickrow ' + (S.stream.pkg === x.pkg ? 'sel' : '') + '" data-act="stream-start" data-pkg="' + esc(x.pkg) + '"><div class="appico" style="background:' + x.color + '22;color:' + x.color + ';border-color:' + x.color + '55">' + esc(x.glyph) + '</div><div class="grow"><div class="al">' + esc(x.name) + '</div><div class="ah">' + esc(x.pkg) + (x.vals.isLivestreamSafe ? ' · already stream-safe' : '') + '</div></div><div class="chev">›</div></button>';
      }).join('');
      h += streamPresetSelector();
      h += streamReqHtml();
      h += '<div class="warn"><b>What a VPN cannot stop</b>' + D.STREAM_WARNINGS.map(function (w) { return '<div class="ah">• ' + esc(w) + '</div>'; }).join('') + '</div>';
      h += '<button class="btn primary wide" data-act="stream-start" data-pkg="' + esc(S.stream.pkg || 'com.vendor.live') + '">Start Stream Mode</button>';
    } else {
      h += '<section class="card streamon"><div class="row between"><div><div class="kicker">● ACTIVE</div><div class="ct">' + esc(a.name) + '</div><div class="cs">' + esc(a.pkg) + '</div></div><div class="bigtime" id="stream_elapsed">' + fmtTime(now() - S.stream.startedAt) + '</div></div>' +
        '<div class="tiny">Tunnel frozen · policy-only changes · deferred reconfigure applied once at exit</div></section>';
      h += '<div class="sec-t">Blocked in this session</div><div class="cgrid">';
      ['OVERLAY_CONFIG', 'PIN_CHALLENGE', 'SESSION_CUT', 'IN_APP_PROMPT', 'PUSH_CONTROL', 'TELEMETRY', 'TRACKING', 'MEDIA_CDN'].forEach(function (id) {
        const s = D.SIGNAL_BY_ID[id];
        h += '<div class="cbox ' + (s.block ? 'blk' : 'alw') + '"><b id="cnt_' + id + '">' + (S.stream.counters[id] || 0) + '</b><span>' + esc(s.label) + '</span></div>';
      });
      h += '</div>';
      h += '<div class="sec-t">Stream traffic <span class="tiny">tap a row to decide</span></div>';
      h += S.stream.hosts.map(function (hh, i) {
        return '<div class="hostrow"><div class="grow"><div class="al">' + esc(hh.host) + '<span class="flag">' + esc(hh.path) + '</span></div><div class="ah">' + esc(D.SIGNAL_BY_ID[hh.signal].label) + ' · x' + hh.n + '</div></div>' +
          '<div class="hbtns"><button class="hb ' + (hh.verdict === 'allow' ? 'sel' : '') + '" data-act="stream-host-act" data-i="' + i + '" data-dec="allow">Allow</button>' +
          '<button class="hb ' + (hh.verdict === 'block' ? 'sel' : '') + '" data-act="stream-host-act" data-i="' + i + '" data-dec="block">Block</button>' +
          '<button class="hb ' + (hh.verdict === 'always' ? 'sel' : '') + '" data-act="stream-host-act" data-i="' + i + '" data-dec="always">Always</button></div></div>';
      }).join('');
      h += streamPresetSelector();
      h += '<div class="sec-t">Auto-off</div><div class="fchips">' + [0, 30, 60, 120].map(function (m) {
        return '<button class="chipbtn ' + (S.stream.autoExitMin === m ? 'sel' : '') + '" data-act="stream-auto" data-m="' + m + '">' + (m === 0 ? 'off' : m + ' min') + '</button>';
      }).join('') + (S.stream.autoExitMin ? '<span class="tiny">auto-off in ' + streamTimeLeft() + ' min</span>' : '') + '</div>';
      h += streamReqHtml();
      h += '<div class="warn"><b>What a VPN cannot stop</b>' + D.STREAM_WARNINGS.map(function (w) { return '<div class="ah">• ' + esc(w) + '</div>'; }).join('') + '</div>';
      h += '<button class="btn danger wide" data-act="stream-stop">END STREAM MODE</button>';
    }
    // classifier playground
    const cls = D.classify(S.stream.test);
    h += '<div class="sec-t">Classifier check <span class="tiny">role-based, vendor-agnostic</span></div>';
    h += '<input id="f_streamTest" class="inp mono" data-input="streamTest" placeholder="host/path" value="' + esc(S.stream.test) + '">';
    h += '<div class="clsout"><div class="row between"><b>' + esc(cls.host || '—') + '</b><span class="chip">' + cls.signal + '</span></div>' +
      '<div class="ah">' + esc(D.SIGNAL_BY_ID[cls.signal].why) + '</div>' +
      '<div class="verdict ' + (streamAllows(cls.signal) ? 'ok' : 'bad') + '">Stream Mode verdict: ' + (streamAllows(cls.signal) ? 'ALLOW' : 'BLOCK (' + (['OVERLAY_CONFIG', 'PIN_CHALLENGE', 'SESSION_CUT', 'IN_APP_PROMPT'].indexOf(cls.signal) >= 0 ? 'STREAM_' + cls.signal.split('_')[0] + '_BLOCKED' : 'STREAM_' + cls.signal + '_BLOCKED') + ')') + '</div></div>';
    h += '</div>';
    return h;
  }

  // Round 6 — STREAM HOLD MODE: the umbrella for Live Hold (pin the room the viewer is ALREADY in)
  // and the anti-end mechanism (drop the server's end-of-stream signal).
  function liveHoldHtml() {
    const L = S.live, R = liveRoom();
    const badge = { IDLE: 'st-by-design', HOLDING: 'st-live', HELD: 'st-partial', RELEASED: 'st-missing' }[L.state] || 'st-by-design';
    const title = { IDLE: 'OFF', HOLDING: 'HOLDING', HELD: 'HELD AFTER END', RELEASED: 'RELEASED' }[L.state] || L.state;
    const held = liveHeldMs();
    const active = L.mode && !!L.room;
    let h = '<div class="sec-t">Stream Hold VPN <span class="tiny">hold · anti-end · zero IP trace · zero log</span></div>';
    h += '<section class="card ctrl livehold ' + (L.state === 'HELD' ? 'held' : (L.state === 'HOLDING' ? 'ok' : '')) + '">';
    h += '<div class="row between"><div><div class="kicker">' + (active ? '● STREAM HOLD VPN' : 'STREAM HOLD VPN') + '</div><b>Hold the room you are already in</b></div><span class="badge ' + badge + '" id="hold_state">' + title + '</span></div>';
    if (!active) {
      h += '<div class="tiny">One tap: starts Stream Mode for the app, captures the room from the flows it already has open (no new connection, no guessing), pins those endpoints and drops the server\'s end-of-stream call — so the room stays when the live ends.</div>';
      h += '<div class="row gap2 vpnbtns"><button class="btn primary small" data-act="hold-mode-start">Start Stream Hold Mode</button>' +
        (L.state === 'RELEASED' || L.room ? '<button class="pillbtn" data-act="live-capture">Capture room again</button>' : '') + '</div>';
    } else {
      h += '<div class="tiny">room ' + esc(L.room.roomId) + ' · ' + esc(appName(L.room.pkg)) + ' · captured ' + ago(L.room.capturedAt) + ' ago' +
        (L.state === 'HELD' ? ' · <b>held <span id="hold_elapsed">' + fmtTime(held) + '</span> after the live ended</b>' : '') + '</div>';
      h += '<div class="pinlist">' + L.room.endpoints.map(function (e) {
        return '<div class="pinrow"><span class="mono">' + esc(e.ip) + '</span><span class="grow"><b>' + esc(e.host) + '</b><i>' + esc(e.role.replace('_', ' ').toLowerCase()) + ' · :' + e.port + '</i></span>' +
          (L.pinIp ? '<span class="badge st-live">PINNED</span>' : '<span class="badge state">no pin</span>') + '</div>';
      }).join('') + '</div>';
      h += '<div class="tiny mono" id="hold_latch">hold latch ' + ((S.batt.on && S.batt.holdLatch) ? 'ARMED — room + ' + L.room.endpoints.length + ' pins + holdActiveAt on disk · resumed ' + (L.resumed || 0) + '× after a kill' : 'OFF — a battery kill ends this hold silently') + '</div>';
      if (L.state === 'HELD') {
        const cls = D.holdClassify(L.endHost, L.endPath);
        h += '<div class="banner info">Server sent <span class="mono">' + esc(L.endHost) + esc(L.endPath) + '</span> — ' + esc(cls.label) + ' dropped · <b>' + L.blockedEnds + '</b> end signal' + (L.blockedEnds === 1 ? '' : 's') + ' blocked · still in ' + esc(L.room.roomId) + '</div>';
      }
      h += '<div class="row gap2 vpnbtns">' +
        (L.state === 'HOLDING' ? '<button class="pillbtn on" data-act="live-end">Simulate live ended</button>' : '') +
        (L.state === 'HOLDING' || L.state === 'HELD' ? '<button class="pillbtn" data-act="live-inband">In-band end (TLS frame)</button><button class="pillbtn" data-act="live-release">Release hold</button>' : '') +
        (L.state === 'RELEASED' ? '<button class="pillbtn" data-act="live-reenter">Re-enter room</button>' : '') +
        '<button class="pillbtn" data-act="hold-mode-stop">Stop Stream Hold Mode</button>' +
        '</div>';
    }
    h += logSwitch('live-toggle', L.on, 'Live Hold', 'feature switch of Stream Hold Mode: pin the viewing room + drop end-of-stream signals', 'on');
    if (L.on) {
      h += logSwitch('live-toggle', L.antiEnd, 'Anti-end — keep the room when the live ends', 'Drop /live/end, /room/close, /session/end so the app never learns the stream ended', 'antiEnd');
      h += logSwitch('live-toggle', L.pinIp, 'Pin the viewing-room IP', 'Keep the room endpoints allowed even if rules/defaults change, screen off or background', 'pinIp');
      h += logSwitch('live-toggle', L.freeze, 'Freeze the last frame', 'App-side: hold the player on the last decoded frame instead of closing the room UI', 'freeze');
      const groups = [
        ['frozen', 'Also frozen ON in this mode', 'protection profile'],
        ['hold', 'Keep the stream alive', 'what it takes to hold'],
        ['block', 'Ad block + advertising ID', 'not allowed in this mode'],
        ['zero', 'Zero IP trace · zero log · no fingerprinting · no tracing', 'privacy of the hold'],
        ['fp', 'Anti-footprint', 'tier A local · tier B proxy · tier C impossible rootless'],
        ['perf', 'Stream resilience', 'what else keeps a long hold alive and cheap'],
      ];
      groups.forEach(function (g) {
        const items = D.HOLD_PROFILE.filter(function (it) { return (it.group || 'frozen') === g[0]; });
        h += '<div class="sec-t flush">' + g[1] + ' <span class="tiny">' + g[2] + '</span></div>';
        h += '<div class="prof">' + items.map(function (it) {
          const on = !!L.profile[it.id], n = D.holdProfileCount(it.id, L.profile);
          return '<button class="profrow ' + (on ? 'on' : '') + '" data-act="hold-prof" data-k="' + it.id + '" aria-pressed="' + on + '" title="' + esc(it.sub) + '">' +
            '<b>' + esc(it.label) + '</b><span>' + (on ? n + ' on · ' : 'off · ') + esc(it.sub) + '</span></button>';
        }).join('') + '</div>';
      });
      h += fpCardHtml();
      h += writeCardHtml();
      if (L.mode && L.profile.paranoid) {
        h += '<div class="banner info"><b>Base profile: ' + esc(D.PARANOID.title) + '</b> — ' + esc(D.PARANOID.sub) + '. The hold runs on top of it: the pinned room outranks Zero-Trust, so the room is never cut by its own profile.</div>';
        h += '<div class="pinlist">' + D.PARANOID.mechanisms.map(function (m) {
          return '<div class="pinrow"><span class="badge st-partial">' + esc(m[0]) + '</span><span class="grow"><b>' + esc(m[1]) + '</b><i>' + esc(m[2]) + '</i></span></div>';
        }).join('') + '</div>';
        h += '<div class="hint"><b>PCAP cost.</b> ' + (zeroLogHeld()
          ? 'Full PCAP would record addresses and ports — <b>zero log overrides it OFF</b> for this hold. Nothing is written to disk.'
          : 'Full PCAP records addresses and ports on this device only, for the hold window. It is on because Paranoid Zero-Trust turns it on — take that profile item off if you do not want the recording.') + '</div>';
      }
      if (L.mode && L.profile.zeroLog) {
        h += '<div class="banner info"><b>Zero log:</b> flows stay in a RAM ring only, no disk write, no PCAP, no export; everything is cleared when the hold stops. <b>Zero IP trace:</b> STUN/TURN, IP-echo, IPv6, ICMP/traceroute, mDNS/SSDP/NetBIOS and plaintext DNS are dropped. <b>No fingerprint:</b> TTL fixed to 64, IPv4 options dropped, fingerprint hosts cut.</div>';
        h += '<div class="hint">' + esc(D.ZERO_TRACE_NOTE) + '</div>';
      }
      if (L.mode && (L.profile.adblock || L.profile.adId)) {
        h += '<div class="banner info"><b>Ad block engine ' + (L.profile.adblock ? 'ON' : 'off') + '</b> — ' + (L.profile.adblock ? D.AD_BLOCKLIST.length + ' ad networks / ad-frame hosts cut before a frame can render' : 'ad hosts reach the app') + ' · <b>advertising ID ' + (L.profile.adId ? 'NOT ALLOWED' : 'allowed') + '</b>' + (L.profile.adId ? ' — GAID/AAID/OAID sync, measurement and AdServices hosts dropped' : '') + '.</div>';
        h += '<div class="hint">' + esc(D.AD_NOTE) + '</div>';
      }
      h += '<div class="tiny mono antirules">end paths: ' + D.LIVE_HOLD_END.paths.join(' ') + ' · hosts: ' + D.LIVE_HOLD_END.hosts.join(' ') + ' · ws close ' + D.LIVE_HOLD_END.wsCodes.join('/') + '</div>';
      h += '<div class="hint"><b>Honest limits.</b> ' + esc(D.LIVE_HOLD_END.note) + ' The hold can also outlive an end you asked for: it keeps the room, not the video. ' +
        '<b>Anti-notification</b> needs Do Not Disturb access — the only supported way for an app to mute other apps\' heads-up popups; NetFVP cannot remove its own ongoing notification while the mode runs, and notifications an app already posted before the mode started stay in the shade.</div>';
      if (L.mode) h += '<div class="banner info">Sinkhole stays on in Stream Hold (every mode): new candidates are sealed automatically, a pinned room host is <b>never</b> sealed, and a cut aimed at a pinned endpoint is skipped. Seals made during the hold stay in RAM until the hold stops.</div>';
    }
    h += '</section>';
    return h;
  }

  // Round 7 — anti-footprint probe: raw → held per surface, with the honest tier of each layer.
  function fpCardHtml() {
    const p = fpProbe();
    let h = '<div class="sec-t flush">Anti-footprint probe <span class="tiny">what the server can see</span></div>';
    h += '<div class="row gap2 vpnbtns"><button class="pillbtn" data-act="fp-probe">' + (S.fp.ran ? 'Re-run probe' : 'Run probe') + '</button>' +
      '<span class="tiny mono">' + (S.fp.ran ? 'id ' + p.before + ' → ' + p.after : p.rows.length + ' surfaces · TCP/IP · DNS · TLS · HTTP · egress') + '</span></div>';
    if (!S.fp.ran) {
      h += '<div class="hint">' + esc(D.FOOTPRINT.tierNote) + '</div>';
      return h;
    }
    h += '<div class="banner info"><b>' + p.normalized + ' normalized</b> · ' + p.proxyPending + ' waiting on the proxy tier · ' + p.impossible + ' cannot be fixed rootless' +
      (S.live.mode ? '' : ' · <b>hold is not running</b>, so nothing is applied yet') + '</div>';
    h += '<div class="pinlist">' + p.rows.map(function (r, i) {
      const on = p.applied[i];
      const tierTxt = r.tier === 'A' ? 'A · local' : (r.tier === 'B' ? 'B · proxy' : 'C · kernel');
      const st = r.tier === 'C' ? 'st-missing' : (on ? 'st-live' : 'st-partial');
      return '<div class="pinrow"><span class="badge ' + st + '">' + tierTxt + '</span>' +
        '<span class="grow"><b>' + esc(r.surface) + '</b><i>raw: ' + esc(r.raw) + '</i><i>held: ' + esc(on ? r.held : r.raw) + '</i></span>' +
        '<span class="badge ' + (on ? 'st-live' : (r.tier === 'C' ? 'st-missing' : 'st-partial')) + '">' + esc(on ? r.heldBadge : r.rawBadge) + '</span></div>';
    }).join('') + '</div>';
    h += '<div class="hint"><b>Tiers.</b> ' + esc(D.FOOTPRINT.tierNote) + '</div>';
    h += '<div class="hint"><b>Limits.</b> ' + esc(D.FOOTPRINT.limits) + '</div>';
    return h;
  }

  // Round 7 — SSD / flash write prevention while the hold runs.
  function writeCardHtml() {
    const g = S.live.writeGuard, w = S.live.writes, p = writePlanNow(1);
    let h = '<div class="sec-t flush">SSD write prevention <span class="tiny">flash wear + forensic residue</span></div>';
    h += '<div class="actrow sm"><div class="grow"><div class="al">Write guard ' + (S.live.mode ? (g.on ? '· ARMED' : '· OFF') : '· armed for the next hold') + '</div>' +
      '<div class="ah">while the hold runs the firewall writes nothing to flash: RAM ring only, log DB in memory, PCAP closed, jobs cancelled, one commit at release</div></div>' +
      '<button class="sw ' + (g.on ? 'on' : '') + '" role="switch" aria-checked="' + g.on + '" data-act="write-master" aria-label="SSD write prevention"><i></i></button></div>';
    if (g.on) {
      h += '<div class="pinlist">' + D.WRITE_GUARD.controls.map(function (c) {
        const on = !!g[c[0]];
        return '<div class="pinrow"><span class="grow"><b>' + esc(c[1]) + '</b><i>' + esc(c[2]) + '</i></span>' +
          '<button class="sw ' + (on ? 'on' : '') + '" role="switch" aria-checked="' + on + '" data-act="write-toggle" data-k="' + c[0] + '" aria-label="' + esc(c[1]) + '"><i></i></button></div>';
      }).join('') + '</div>';
      h += '<div class="cgrid">' +
        '<div class="cbox"><b id="wr_skipped">' + w.skipped + '</b><span>writes skipped</span></div>' +
        '<div class="cbox"><b id="wr_kb">' + Math.round(w.bytes / 1024) + ' kB</b><span>not committed</span></div>' +
        '<div class="cbox"><b id="wr_ram">' + Math.round(w.ram / 1024) + ' kB</b><span>RAM ring</span></div>' +
        '<div class="cbox"><b id="wr_written">' + Math.round(w.written / 1024) + ' kB</b><span>still written</span></div></div>';
      h += '<div class="row gap2 vpnbtns"><button class="pillbtn" data-act="write-sim">Simulate 1 held minute</button>' +
        '<span class="tiny" id="wr_rate">' + (w.minutes ? w.minutes + ' min simulated · ' + (w.percent || 0) + '% avoided' :
          'per held minute: ' + p.percent + '% avoided · ' + Math.round(p.bytes / 1024) + ' kB not committed · 0 kB written') + '</span></div>';
      if (w.last) {
        h += '<div class="pinlist">' + w.last.map(function (d) {
          const st = d.action === 'WRITE' ? 'st-missing' : (d.action === 'RAM_RING' ? 'st-partial' : 'st-live');
          return '<div class="pinrow"><span class="badge ' + st + '">' + d.action + '</span><span class="grow"><b>' + esc(d.label) + '</b><i>' + esc(d.what) + ' — ' + esc(d.reason) + '</i></span>' +
            '<span class="tiny mono">' + Math.round(d.bytes / 1024) + ' kB</span></div>';
        }).join('') + '</div>';
      }
      h += '<div class="tiny mono antirules">' + esc(D.WRITE_GUARD.pragmas.join(' · ')) + '</div>';
      h += '<div class="hint"><b>Limits.</b> ' + esc(D.WRITE_GUARD.limits) + '</div>';
    }
    return h;
  }

  function streamPresetSelector() {
    return '<div class="sec-t">Preset</div><div class="fchips">' + D.STREAM_PRESETS.map(function (p) {
      return '<button class="chipbtn ' + (S.stream.preset === p.id ? 'sel' : '') + '" data-act="stream-preset" data-p="' + p.id + '" title="' + esc(p.desc) + '">' + p.label + '</button>';
    }).join('') + '</div><div class="ah presets">' + esc(streamProfile().desc) + '</div>';
  }
  function streamReqHtml() {
    let h = '<div class="sec-t">Needs (one-time grants)</div>';
    h += D.STREAM_REQS.map(function (r) {
      const ok = !!S.stream.reqs[r.id];
      return '<div class="actrow sm"><div class="grow"><div class="al">' + (ok ? '<span class="tick">✓</span> ' : '<span class="cross">✗</span> ') + esc(r.title) + (r.optional ? ' <span class="badge state">optional</span>' : '') + '</div><div class="ah">' + esc(r.why) + ' <span class="flag">' + esc(r.api) + '</span></div></div>' +
        '<button class="btn ghost small" data-act="stream-req" data-id="' + r.id + '">' + (ok ? 'Revoke' : 'Grant') + '</button></div>';
    }).join('');
    return h;
  }

  // ------------------------------------------------------------------ DOCS
  function viewDocs() {
    let h = '<div class="pad">';
    h += '<div class="row between"><h2>Handoff reference</h2><span class="tiny">' + D.ACTIONS.length + ' actions · 64 entity columns</span></div>';
    // ---- Round 7: release hardening audit (whole-codebase pass, 11-HANDDOWN-AUDIT.md)
    const hardFixed = D.HARDENING.filter(function (f) { return !!S.hard[f.key]; }).length;
    const hardOpen = D.HARDENING.length - hardFixed;
    const bm = D.backupMeter(!!S.hard.backupV4);
    h += '<div class="sec-t">Release hardening audit <span class="tiny">round 7 · X-ids from the hand-down note</span></div>';
    h += '<div class="banner info"><b id="hard_meter">' + hardFixed + ' of ' + D.HARDENING.length + ' fixed</b> · ' + hardOpen + ' open · ' +
      D.HARDENING.filter(function (f) { return !S.hard[f.key] && f.sev === 'P0'; }).length + ' P0 still open' +
      ' · manifest: ' + (S.hard.debug ? 'debuggable stripped' : 'debuggable=true') + ' · backup: <b id="backup_meter">' + bm.prefs + ' prefs · ' + bm.policy + ' policy flags</b>' + (bm.format ? ' · format checked' : ' · NO format check') + '</div>';
    h += '<div class="tiny">Backup cover: ' + esc(bm.note) + (bm.critical ? ' · security-critical lost: ' + bm.critical : '') + '</div>';
    h += '<div class="tblwrap"><table class="tbl stack"><thead><tr><th>id</th><th>sev</th><th>finding · evidence</th><th>fix</th><th>state</th></tr></thead><tbody>';
    h += D.HARDENING.map(function (f) {
      const on = !!S.hard[f.key];
      return '<tr>' +
        '<td data-label="id" class="mono"><b>' + f.id + '</b></td>' +
        '<td data-label="sev"><span class="badge ' + (on ? 'st-live' : (f.sev === 'P0' ? 'st-missing' : 'st-partial')) + '">' + f.sev + '</span></td>' +
        '<td data-label="finding"><b>' + esc(f.title) + '</b><i class="ah">' + esc(f.evidence) + '</i></td>' +
        '<td data-label="fix">' + esc(f.fix) + '</td>' +
        '<td data-label="state"><button class="chipbtn ' + (on ? 'sel' : '') + '" data-act="hard-toggle" data-k="' + f.key + '" aria-pressed="' + on + '">' + (on ? 'FIXED' : 'open') + '</button></td>' +
        '</tr>';
    }).join('');
    h += '</tbody></table></div>';
    h += '<div class="hint">Each row is a finding from the round-7 whole-codebase pass with the file:line evidence and the fix. The <b>FIXED/open</b> pill is the checklist: it also drives the manifest / backup meters above. ' +
      'Backup <b>v3 → v4</b> is the <span class="flag">X-07</span> row. Full text in <b>11-HANDDOWN-AUDIT.md</b>, prompts P-54…P-61.</div>';
    h += '<div class="sec-t">Where is HTTP / HTTPS / FTP / port blocking today? <span class="tiny">shipped v1.0 APK</span></div>';
    h += '<div class="tblwrap"><table class="tbl prot"><thead><tr><th>protocol</th><th>port</th><th>backing pref / flag</th><th>where the user finds it</th><th>status</th></tr></thead><tbody>';
    h += D.PROTO_WHERE.map(function (r) {
      return '<tr>' +
        '<td data-label="protocol"><b>' + esc(r[0]) + '</b></td>' +
        '<td data-label="port" class="mono">' + esc(r[1]) + '</td>' +
        '<td data-label="pref" class="mono">' + esc(r[2]) + '</td>' +
        '<td data-label="where">' + esc(r[3]) + '</td>' +
        '<td data-label="status"><span class="badge st-' + r[4].toLowerCase().replace(' ', '-') + '">' + r[4] + '</span></td>' +
        '</tr>';
    }).join('');
    h += '</tbody></table></div>';
    h += '<div class="hint">Legend — <b>LIVE</b> screen switch exists · <b>PARTIAL</b> per-app only or only via a Security-warning one-tap · <b>PREF</b> the pref exists but no screen ever writes it · <b>MISSING</b> nothing blocks it · <b>BY DESIGN</b> encrypted path, not blocked. ' +
      'The new <b>Protocols &amp; unsecured ports</b> group in the Network tab promotes all of the PREF / PARTIAL / MISSING rows to one visible switch each and adds the five missing prefs (<span class="flag">blockFtpProtocolGlobal</span>, <span class="flag">blockTftpGlobal</span>, <span class="flag">blockTelnetGlobal</span>, <span class="flag">blockPlainMailGlobal</span>, <span class="flag">tlsMinVersion</span>).</div>';
    h += '<div class="row between"><h2>Per-app actions</h2><span class="tiny">' + D.ACTIONS.length + ' actions · 64 entity columns</span></div>';
    h += '<div class="row between"><h2>Adopted from NetGuard 2.337</h2><span class="tiny">round 5 · ideas re-implemented, GPLv3 code not copied</span></div>';
    h += '<div class="tblwrap"><table class="tbl prot"><thead><tr><th>module</th><th>what it adds to NetFVP</th></tr></thead><tbody>' +
      [['feature/policy/DefaultModePolicy.kt', 'Defaults (white/blacklist): new apps blocked on Wi-Fi/mobile/roaming, screen-on overrides, home SSIDs, metered Wi-Fi → mobile rules, national/EU roaming exceptions, 2×2 matrix + decide() reason codes.'],
       ['feature/apps/RelatedUids.kt', 'android:sharedUserId groups: one switch flips the whole UID group, conflict + label helpers.'],
       ['feature/log/FlowLogModel.kt', 'Access + DNS log rows, merge/filter/summary, per-row actions (allow/block app, allow/block address, show names, copy, whois), honest LogCost strings.'],
       ['feature/domain/DomainRuleSet.kt', 'Hostname allow/block rules (global or per-app), wildcards, precedence app-allow › app-block › global-allow › global-block, hosts-file parser.'],
       ['feature/settings/EngineOptions.kt', 'All 55 NetGuard settings as data with inNetFvp / round5Kit / stillMissing() — tiles, widgets, pcap, speed graph, subnet, handover, dns2 …']]
        .map(function (r) { return '<tr><td class="mono">' + esc(r[0]) + '</td><td>' + esc(r[1]) + '</td></tr>'; }).join('') +
      '</tbody></table></div>';
    h += '<div class="hint">NetGuard is GPLv3: only behaviour and UX were adopted, re-implemented in our own Kotlin kit — no NetGuard source, class or string is copied. Full comparison + prompts P-35…P-40 in <b>09-NETGUARD-COMPARISON.md</b> and <b>05-AI-STUDIO-PROMPTS.md</b>.</div>';
    h += '<div class="hint">Every per-app column of <span class="flag">AppRuleEntity</span> maps to exactly one action id. The Kotlin catalog test fails if a column is added without an action, so this table and the app can never drift apart.</div>';
    h += '<div class="tblwrap"><table class="tbl"><thead><tr><th>id</th><th>column</th><th>group</th><th>def</th><th>1-tap</th></tr></thead><tbody>';
    h += D.ACTIONS.map(function (a) {
      return '<tr><td class="mono">' + a.id + '</td><td class="mono">' + a.flag + '</td><td>' + a.group.toLowerCase() + '</td><td>' + (a.def ? 'on' : 'off') + '</td><td>' + (a.compact ? '●' : '○') + '</td></tr>';
    }).join('');
    h += '</tbody></table></div>';
    h += '<div class="sec-t">Routes</div><div class="code">permissions\npermissions?pkg=com.vendor.live\npermissions?tab=system&filter=drift\n# deep link: open_route="permissions?pkg=..."</div>';
    h += '<div class="sec-t">Surfaces per control</div><div class="code">All networks: top switch (toggle) · bottom ALL OFF / ALL ON (explicit) · header pill (explicit)\nIsolation Wi-Fi: box mode selector · per-app pill · app ⋮ → Isolation Box Wi-Fi\nStream Mode: home card · app ⋮ → Start Stream Mode · ongoing notification\nPermissions: app ⋮ → Permissions &amp; audit · Tools tab · deep link</div>';
    h += '<div class="sec-t">Anti battery kill <span class="tiny">AB-01…AB-10 · 12-ANTI-BATTERY-KILL.md</span></div>';
    h += '<div class="tblwrap"><table class="tbl stack"><thead><tr><th>id</th><th>finding</th></tr></thead><tbody>';
    h += D.ANTI_BATTERY.findings.map(function (f) {
      return '<tr><td data-label="id" class="mono">' + f.id + ' · ' + f.sev + '</td><td data-label="finding"><b>' + esc(f.title) + '</b><i>' + esc(f.evidence) + '</i><i>FIX: ' + esc(f.fix) + '</i></td></tr>';
    }).join('');
    h += '</tbody></table></div>';
    h += '<div class="sec-t">Exemption intents · OEM killers</div><div class="code">' +
      esc(D.ANTI_BATTERY.intents.join('\n') + '\n\n' + D.ANTI_BATTERY.oem.map(function (o) { return o[1] + '  ← ' + o[0] + ' — ' + o[2]; }).join('\n')) + '</div>';
    h += '<div class="sec-t">Auto-seal sinkhole · 24×7 total scanner <span class="tiny">SK-01…SK-08 · sinkhole_auto_seal pref</span></div>';
    h += '<div class="tblwrap"><table class="tbl stack"><thead><tr><th>id</th><th>finding</th></tr></thead><tbody>';
    h += D.SINKHOLE.findings.map(function (f) {
      return '<tr><td data-label="id" class="mono">' + f.id + ' · ' + f.sev + '</td><td data-label="finding"><b>' + esc(f.title) + '</b><i>' + esc(f.evidence) + '</i><i>FIX: ' + esc(f.fix) + '</i></td></tr>';
    }).join('');
    h += '</tbody></table></div>';
    h += '<div class="code">' + esc(D.SINKHOLE.sources.map(function (s) { return s[0] + '  ← ' + s[1] + ' — ' + s[2]; }).join('\n') +
      '\n\nseals in every mode: ' + D.SINKHOLE.modeRows.map(function (m) { return m[1]; }).join(' · ')) + '</div>';
    h += '<div class="sec-t">Attack prevention classes <span class="tiny">TH-01…TH-07 · 13-SINKHOLE-THREAT-PREVENTION.md</span></div>';
    h += '<div class="tblwrap"><table class="tbl stack"><thead><tr><th>id</th><th>class</th></tr></thead><tbody>';
    h += D.THREATS.map(function (t) {
      return '<tr><td data-label="id" class="mono">' + t.id + '</td><td data-label="class"><b>' + esc(t.name) + '</b> — ' + esc(t.sub) + '<i>EVIDENCE: ' + esc(t.evidence) +
        '</i><i>MECH: ' + esc(t.mech.join(' · ')) + '</i><i>LIMIT: ' + esc(t.limit) + '</i></td></tr>';
    }).join('');
    h += '</tbody></table></div>';
    h += '</div>';
    return h;
  }

  // ------------------------------------------------------------------ LOG (access / DNS / domains) — Round 5
  function appName(pkg) { const a = appByPkg(pkg); return a ? a.name : pkg; }
  function mergedLogRows() {
    const map = {};
    S.log.rows.forEach(function (r) {
      const k = r.pkg + '|' + r.proto + '|' + r.daddr + '|' + r.dport;
      const o = map[k];
      if (!o) { map[k] = Object.assign({}, r, { key: k }); return; }
      o.count += r.count; o.sent += r.sent; o.received += r.received;
      o.allowed = o.allowed || r.allowed; o.at = Math.max(o.at, r.at);
    });
    return Object.keys(map).map(function (k) { return map[k]; }).sort(function (a, b) { return b.at - a.at; });
  }
  function visibleLogRows() {
    const L = S.log, q = L.query.trim().toLowerCase();
    return mergedLogRows().filter(function (r) {
      const blocked = logBlocked(r);
      if (!blocked && !L.filtering) return false;         // allowed flows need "Filter traffic"
      if (L.decision === 'BLOCKED' && !blocked) return false;
      if (L.decision === 'ALLOWED' && blocked) return false;
      if (L.app && r.pkg !== L.app) return false;
      if (q && (logHost(r) + ' ' + r.daddr + ' ' + appName(r.pkg) + ' ' + logPortLabel(r) + ' ' + r.dport).toLowerCase().indexOf(q) < 0) return false;
      return true;
    });
  }
  function logSwitch(act, on, label, sub, k) {
    return '<div class="actrow sm"><div class="grow"><div class="al">' + esc(label) + '</div><div class="ah">' + esc(sub) + '</div></div>' +
      '<button class="sw ' + (on ? 'on' : '') + '" role="switch" aria-checked="' + on + '" data-act="' + act + '"' + (k ? ' data-k="' + esc(k) + '"' : '') + ' aria-label="' + esc(label) + '"><i></i></button></div>';
  }
  function viewLog() {
    const L = S.log;
    let h = '<div class="pad">';
    h += '<div class="row between"><h2>Log</h2><span class="tiny">access · DNS · domain rules</span></div>';
    if (zeroLogHeld()) h += '<div class="banner info"><b>Zero log is on</b> (Stream Hold VPN): these rows live in a RAM ring only — nothing is written to disk, no PCAP, no export, and the ring is cleared when the hold stops.</div>';
    h += '<div class="seg">' + [['ACCESS', 'Access'], ['DNS', 'DNS'], ['DOMAINS', 'Domains']].map(function (t) {
      return '<button class="segbtn ' + (L.tab === t[0] ? 'sel' : '') + '" data-act="log-tab" data-t="' + t[0] + '">' + t[1] + '</button>';
    }).join('') + '</div>';
    if (L.tab === 'ACCESS') h += logAccessHtml();
    else if (L.tab === 'DNS') h += logDnsHtml();
    else h += logDomainsHtml();
    h += '</div>';
    return h;
  }
  function logAccessHtml() {
    const L = S.log;
    const all = mergedLogRows();
    const blocked = all.filter(logBlocked).length;
    const rows = visibleLogRows();
    let h = '<div class="logsw">' +
      logSwitch('log-filtering', L.filtering, 'Filter traffic', 'log allowed flows and enable per-address allow/block') +
      logSwitch('log-names', L.showNames, 'Show names', 'resolve addresses with the DNS log') +
      logSwitch('log-notify', L.notify, 'Notify on access', 'notify on the first flow of a newly installed app') + '</div>';
    h += '<div class="fchips">' + [['ALL', 'All'], ['BLOCKED', 'Blocked'], ['ALLOWED', 'Allowed']].map(function (c) {
      return '<button class="chipbtn ' + (L.decision === c[0] ? 'sel' : '') + '" data-act="log-decision" data-d="' + c[0] + '">' + c[1] + '</button>';
    }).join('');
    const pkgs = [];
    all.forEach(function (r) { if (pkgs.indexOf(r.pkg) < 0) pkgs.push(r.pkg); });
    h += '<button class="chipbtn ' + (!L.app ? 'sel' : '') + '" data-act="log-app" data-p="">All apps</button>';
    pkgs.slice(0, 4).forEach(function (p) {
      h += '<button class="chipbtn ' + (L.app === p ? 'sel' : '') + '" data-act="log-app" data-p="' + esc(p) + '">' + esc(appName(p)) + '</button>';
    });
    h += '</div>';
    h += '<input id="f_logQuery" class="inp" data-input="logQuery" placeholder="Search host, address, port, app" value="' + esc(L.query) + '">';
    h += '<div class="tiny logsum">' + all.length + ' flows · ' + blocked + ' blocked · ' + (all.length - blocked) + ' allowed · ' + (L.filtering ? 'filtering on' : 'blocked flows logged only') + '</div>';
    if (!rows.length) h += '<div class="hint">No rows match.' + (L.filtering ? '' : ' Allowed flows are only logged while <b>Filter traffic</b> is on.') + '</div>';
    h += rows.map(function (r) {
      const blk = logBlocked(r);
      const a = appByPkg(r.pkg);
      const host = L.showNames ? logHost(r) : r.daddr;
      return '<button class="lrow ' + (blk ? 'blk' : 'ok') + '" data-act="log-row" data-k="' + esc(r.key) + '">' +
        '<span class="lico" style="background:' + (a ? a.color : '#64748b') + '22;color:' + (a ? a.color : '#94a3b8') + ';border-color:' + (a ? a.color : '#64748b') + '55">' + esc(a ? a.glyph : '?') + '</span>' +
        '<span class="lmid"><b>' + esc(host) + '</b><i>' + esc(appName(r.pkg)) + ' · ' + logProtoLabel(r) + ' ' + logPortLabel(r) + ' · ' + r.count + '× · ' + fmtBytes(r.sent + r.received) + '</i></span>' +
        '<span class="lright"><span class="badge ' + (blk ? 'st-missing' : 'st-live') + '">' + (blk ? 'BLOCKED' : 'ALLOWED') + '</span><em>' + ago(r.at) + '</em></span></button>';
    }).join('');
    h += '<div class="hint">Tap a row: allow/block the app, allow/block that address (needs <b>Filter traffic</b>), show names, copy, whois.</div>';
    return h;
  }
  function logDnsHtml() {
    const L = S.log;
    const rows = L.dns.map(function (r, i) { return { r: r, i: i }; }).sort(function (a, b) { return b.r.count - a.r.count; });
    const blockedCount = rows.filter(function (x) { return domainBlocked(x.r.qname, x.r.pkg); }).length;
    let h = '<div class="tiny logsum">' + rows.length + ' names · ' + blockedCount + ' blocked by a domain rule</div>';
    h += rows.map(function (x) {
      const r = x.r;
      const v = domainRuleFor(r.qname, r.pkg);
      const blk = !v.allowed;
      return '<div class="lrow static ' + (blk ? 'blk' : 'ok') + '"><span class="lmid"><b>' + esc(r.qname) + '</b>' +
        '<i>' + esc(appName(r.pkg)) + ' · ' + r.count + ' queries · ' + esc(v.reason) + '</i></span>' +
        '<button class="btn ghost small" data-act="dns-toggle" data-i="' + x.i + '">' + (blk ? 'Allow' : 'Block') + '</button></div>';
    }).join('');
    h += '<div class="hint">Block adds a global BLOCK rule for the name. Allow adds an app-scoped ALLOW that beats a global block. Order: app-allow › app-block › global-allow › global-block, most specific pattern first.</div>';
    return h;
  }
  function logDomainsHtml() {
    const L = S.log;
    let h = '<div class="tiny logsum">' + L.domains.length + ' rules · ' + L.domains.filter(function (d) { return d.mode === 'BLOCK'; }).length + ' block · ' + L.domains.filter(function (d) { return d.mode === 'ALLOW'; }).length + ' allow</div>';
    h += L.domains.map(function (d, i) {
      return '<div class="lrow static ' + (d.mode === 'BLOCK' ? 'blk' : 'ok') + '"><span class="lmid"><b>' + esc(d.host) + '</b><i>' + (d.pkg ? 'app: ' + esc(appName(d.pkg)) : 'global') + '</i></span>' +
        '<button class="chipbtn ' + (d.mode === 'BLOCK' ? 'sel' : '') + '" data-act="dom-mode" data-i="' + i + '">' + d.mode + '</button>' +
        '<button class="btn ghost small" data-act="dom-remove" data-i="' + i + '" aria-label="Remove rule">✕</button></div>';
    }).join('');
    h += '<div class="sec-t">Hosts file <span class="tiny">0.0.0.0 name — loopback lines ignored</span></div>';
    h += '<textarea id="f_hosts" class="inp mono ta" data-input="hostsText" rows="5" placeholder="paste a hosts file here">' + esc(L.hostsText) + '</textarea>';
    h += '<div class="row gap"><button class="btn ghost small" data-act="hosts-demo">Fill sample</button><button class="btn primary small" data-act="hosts-import">Import hosts</button></div>';
    h += '<div class="hint">Imported names become global BLOCK rules (DomainRuleSet.fromHosts). If a hosts URL is ever added it must name the URL and say a third-party list is downloaded.</div>';
    return h;
  }
  function logSheetHtml() {
    const row = mergedLogRows().filter(function (r) { return r.key === S.logsheet; })[0];
    if (!row) return '';
    const blocked = logBlocked(row);
    const host = logHost(row);
    let h = '<div class="scrim" data-act="log-close"></div><div class="sheet small" role="dialog" aria-label="Flow actions"><div class="grab"></div>';
    h += '<div class="sheet-head"><div class="grow"><div class="appname">' + esc(host) + '</div>' +
      '<div class="apppkg">' + esc(appName(row.pkg)) + ' · ' + logProtoLabel(row) + ' ' + row.dport + ' (' + logPortLabel(row) + ') · ' + (blocked ? 'BLOCKED' : 'ALLOWED') + '</div></div>' +
      '<button class="btn ghost small" data-act="log-close">Close</button></div>';
    h += '<div class="actrow sm"><div class="grow"><div class="al">' + row.count + '× · ' + fmtBytes(row.sent) + ' sent · ' + fmtBytes(row.received) + ' received</div>' +
      '<div class="ah">' + esc(row.ipv === 6 ? 'IPv6' : 'IPv4') + ' · first seen ' + ago(row.at) + ' ago · <span class="flag">' + esc(row.daddr) + '</span></div></div></div>';
    h += '<div class="sec-t">Actions <span class="tiny">NetGuard log menu</span></div><div class="navlist">';
    const app = appByPkg(row.pkg);
    h += '<button class="navrow" data-act="log-act" data-k="' + esc(row.key) + '" data-a="' + (blocked ? 'ALLOW_APP' : 'BLOCK_APP') + '">' +
      '<div><div class="al">' + (blocked ? 'Allow ' : 'Block ') + esc(app ? app.name : row.pkg) + '</div><div class="ah">app rule: allowWifi / allowSim1 / allowSim2 / allowOtherNetwork → ' + (blocked ? 'allowed' : 'blocked') + '</div></div><div class="chev">›</div></button>';
    if (S.log.filtering) {
      h += '<button class="navrow" data-act="log-act" data-k="' + esc(row.key) + '" data-a="' + (blocked ? 'ALLOW_HOST' : 'BLOCK_HOST') + '">' +
        '<div><div class="al">' + (blocked ? 'Allow ' : 'Block ') + esc(host) + '</div><div class="ah">' + (blocked ? 'app-scoped ALLOW' : 'global BLOCK domain rule') + '</div></div><div class="chev">›</div></button>';
    } else {
      h += '<div class="hint">Address rules need <b>Filter traffic</b> — turn it on in the Access tab ("Access rules take precedence over other rules").</div>';
    }
    h += '<button class="navrow" data-act="log-act" data-k="' + esc(row.key) + '" data-a="RESOLVE"><div><div class="al">Show names</div><div class="ah">resolve ' + esc(row.daddr) + ' with the DNS log</div></div><div class="chev">›</div></button>';
    h += '<button class="navrow" data-act="log-act" data-k="' + esc(row.key) + '" data-a="COPY"><div><div class="al">Copy address</div><div class="ah">' + esc(row.daddr) + ':' + row.dport + '</div></div><div class="chev">›</div></button>';
    h += '<button class="navrow" data-act="log-act" data-k="' + esc(row.key) + '" data-a="WHOIS"><div><div class="al">Whois</div><div class="ah">needs the network — offline in this build</div></div><div class="chev">›</div></button>';
    h += '</div><div class="sheet-pad"></div></div>';
    return h;
  }
  function doLogAct(key, action) {
    const row = mergedLogRows().filter(function (r) { return r.key === key; })[0];
    if (!row) { S.logsheet = null; return; }
    const host = logHost(row);
    const blocked = logBlocked(row);
    if (action === 'BLOCK_APP' || action === 'ALLOW_APP') {
      const app = appByPkg(row.pkg); if (!app) { S.logsheet = null; return; }
      const on = action === 'ALLOW_APP';
      const targets = relatedApps(app);
      targets.forEach(function (t) {
        t.vals.allowWifi = on; t.vals.allowSim1 = on; t.vals.allowSim2 = on; t.vals.allowOtherNetwork = on; t.vals.allowRoaming = on;
        if (on) t.vals.applyRules = true;
        t.custom = true;
      });
      S.log.rows.forEach(function (r) { if (r.pkg === row.pkg && r.proto === row.proto && r.daddr === row.daddr && r.dport === row.dport) r.allowed = on; });
      toast((on ? 'Allowed ' : 'Blocked ') + app.name + ' on all networks' + (targets.length > 1 ? ' (+' + (targets.length - 1) + ' sharing UID)' : ''));
    } else if (action === 'BLOCK_HOST' || action === 'ALLOW_HOST') {
      if (!S.log.filtering) { toast('Turn Filter traffic on first — address rules need it'); S.logsheet = null; return; }
      const mode = action === 'ALLOW_HOST' ? 'ALLOW' : 'BLOCK';
      const pkg = mode === 'ALLOW' ? row.pkg : null;
      addDomainRule(host, mode, pkg);
      toast(mode + ' rule for ' + host + (pkg ? ' (app ' + appName(pkg) + ')' : ' (global)'));
    } else if (action === 'RESOLVE') { S.log.showNames = true; toast('Show names ON'); }
    else if (action === 'COPY') { toast('Copied ' + row.daddr + ':' + row.dport); }
    else if (action === 'WHOIS') { toast('Whois needs the network — not available offline'); }
    S.logsheet = null;
  }

  // ------------------------------------------------------------------ wire
  document.addEventListener('click', function (ev) {
    const el = ev.target.closest('[data-act]');
    if (!el) return;
    if (el.dataset.act === 'toggle-group') { S.openGroups = S.openGroups || {}; const k = el.dataset.key; const cur = S.openGroups[k]; const g = k.split('|')[1]; const def = !(g === 'SYSTEM' || g === 'CONTENT'); S.openGroups[k] = cur === undefined ? !def : !cur; render(); return; }
    ev.preventDefault();
    act(el.dataset.act, el.dataset);
  });
  document.addEventListener('input', function (ev) {
    const el = ev.target.closest('[data-input]');
    if (!el) return;
    const k = el.dataset.input;
    if (k === 'appSearch') { S.searchApp = el.value; S.focus = 'f_appSearch'; render(); }
    else if (k === 'permQuery') { S.perms.query = el.value; S.focus = 'f_permQuery'; render(); }
    else if (k === 'streamTest') { S.stream.test = el.value; S.focus = 'f_streamTest'; render(); }
    else if (k === 'logQuery') { S.log.query = el.value; S.focus = 'f_logQuery'; render(); }
    else if (k === 'hostsText') { S.log.hostsText = el.value; S.focus = 'f_hosts'; render(); }
  });

  // live counters + auto-exit timer
  setInterval(function () {
    if (!S.stream.active) return;
    const inc = { MEDIA_CDN: 6 + Math.floor(Math.random() * 8), MEDIA_CONTROL: Math.random() < 0.4 ? 1 : 0, TELEMETRY: Math.random() < 0.5 ? 1 + Math.floor(Math.random() * 2) : 0, OVERLAY_CONFIG: Math.random() < 0.15 ? 1 : 0, PUSH_CONTROL: Math.random() < 0.1 ? 1 : 0 };
    Object.keys(inc).forEach(function (k) { S.stream.counters[k] = (S.stream.counters[k] || 0) + inc[k]; const el = document.getElementById('cnt_' + k); if (el) el.textContent = S.stream.counters[k]; });
    const el = document.getElementById('stream_elapsed'); if (el) el.textContent = fmtTime(now() - S.stream.startedAt);
    if (S.stream.autoExitMin && !S.live.mode && now() >= S.stream.startedAt + S.stream.autoExitMin * 60000) { stopStream('Timer finished'); render(); }
  }, 1000);

  // VPN reconnect timer + silent-kill watchdog (mirrors feature/tunnel/VpnSwitch.kt + feature/guard/AntiKickPolicy.kt)
  setInterval(function () {
    const v = S.vpn;
    if (!v.on) return;
    if (v.state === 'RECONNECTING') {
      if (v.rearmAt && now() >= v.rearmAt) {
        v.state = 'ON'; v.rearmAt = 0;
        toast('Tunnel rebuilt automatically (attempt ' + v.attempts + ' of ' + D.ANTI_KICK.maxAttempts + ')');
        render();
      } else {
        const vr = document.getElementById('vpn_rearm');
        if (vr) vr.textContent = 'Rebuilding the tunnel in ' + Math.max(0, Math.ceil((v.rearmAt - now()) / 1000)) + ' s · attempt ' + v.attempts + ' of ' + D.ANTI_KICK.maxAttempts;
      }
    } else if (v.state === 'REVOKED' && v.antiKick && v.reconnect && v.attempts === 0) {
      // watchdog tick found a dead tunnel that never reported a revoke
      vpnRevoked('TUNNEL_DIED');
      render();
    }
  }, 1000);

  // expose for tests
  window.NETFVP_APP = {
    state: function () { return S; }, act: act, render: render, version: 'ref-v2-prototype',
  };

  // sinkhole 24x7 sweep loop (mirrors SinkholeAutoSeal.sweep — runs inside the VpnService loop in the app)
  setInterval(function () {
    const a = S.attack;
    if (!a.on || !a.autoSeal || !a.scan24x7) return;
    if (S.vpn.state !== 'ON') return;
    a.sweeps += 1; a.lastSweepAt = now();
    if (a.sweeps % D.SINKHOLE.discoverEvery === 0) {
      const pool = D.SINKHOLE.pool, h = pool[a.discCursor % pool.length]; a.discCursor += 1;
      if (!sinkholeRule(h[0]) && !a.pending.some(function (p) { return hostNorm(p.host) === h[0]; })) a.pending.push({ host: h[0], cat: h[1], at: now(), src: 'discovery' });
    }
    const r = autoSealRun('24×7 sweep');
    if (r.sealed > 0) { render(); return; }
    const el = document.getElementById('scan_tick');
    if (el) el.textContent = 'sweeps ' + a.sweeps + ' · last ' + ago(a.lastSweepAt) + ' ago · sealed ' + a.sealedTotal + ' · every ' + Math.round(D.SINKHOLE.intervalMs / 1000) + ' s while the VPN runs';
    const st = document.getElementById('scan_state'); if (st) st.textContent = 'RUNNING 24×7';
  }, D.SINKHOLE.intervalMs);

  autoSealRun('start');
  render();
})();
```

