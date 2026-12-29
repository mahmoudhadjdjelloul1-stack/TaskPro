<!DOCTYPE html>
<html lang="ar" dir="rtl" data-theme="dark" data-accent="purple">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="TaskPro">
<meta name="theme-color" content="#0b0920">
<link rel="manifest" href="manifest.webmanifest"><link rel="apple-touch-icon" href="icon.png"><link rel="icon" href="icon.png">
<title>TaskPro</title>
<style>
:root{--bg1:#0b0920;--bg2:#170f3d;--card:rgba(255,255,255,.055);--bd:rgba(255,255,255,.11);--tx:#fff;--mu:#aba8cd;--pu:#8b5cf6;--pu2:#5b3df5;--pu3:#7a4dff;--gr:#22c55e;--or:#f59e0b;--pk:#f43f5e;--bl:#3b82f6;--cy:#06b6d4;--nav:rgba(22,14,54,.94);--in:rgba(255,255,255,.07);color-scheme:dark}
:root[data-accent=blue]{--pu:#3b82f6;--pu2:#2563eb;--pu3:#60a5fa}
:root[data-accent=emerald]{--pu:#10b981;--pu2:#059669;--pu3:#34d399}
:root[data-accent=rose]{--pu:#f43f5e;--pu2:#e11d48;--pu3:#fb7185}
:root[data-accent=amber]{--pu:#f59e0b;--pu2:#d97706;--pu3:#fbbf24}
:root[data-theme=light]{--bg1:#f6f4ff;--bg2:#ebe7ff;--card:#fff;--bd:#e1dcf6;--tx:#1b1740;--mu:#6e6a93;--nav:rgba(255,255,255,.95);--in:#f1eeff;color-scheme:light}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;min-height:100vh;background:linear-gradient(180deg,var(--bg1),var(--bg2)) fixed;color:var(--tx);font-family:-apple-system,"SF Pro Text",Arial,sans-serif;padding:0 16px calc(190px + env(safe-area-inset-bottom,0px));line-height:1.5}
button{font-family:inherit;color:inherit;border:0;cursor:pointer}
svg{display:block}
.top{display:flex;align-items:center;gap:10px;padding:calc(12px + env(safe-area-inset-top,0px)) 0 14px}
.logo{width:54px;height:54px;border-radius:18px;background:linear-gradient(135deg,var(--pu),var(--pu2));display:grid;place-items:center;color:#fff;box-shadow:0 8px 22px rgba(91,61,245,.45);flex:none}
.brand{flex:1;min-width:0}.brand b{font-size:27px;font-weight:800;letter-spacing:.2px;line-height:1.1;display:block}.brand b i{font-style:normal;background:linear-gradient(135deg,var(--pu3),var(--pu2));-webkit-background-clip:text;background-clip:text;color:transparent}.brand span{color:var(--mu);font-size:12px}
.rb{width:42px;height:42px;border-radius:50%;background:var(--card);border:1px solid var(--bd);display:grid;place-items:center;padding:0;font-size:10px;font-weight:700;position:relative;flex:none}.rb small{position:absolute;bottom:-15px;font-size:10px;color:var(--mu)}
.page{display:none}.page.on{display:block}
.hero{position:relative;height:150px;border-radius:24px;overflow:hidden;border:1px solid var(--bd);margin:6px 0 14px}
.hero svg{position:absolute;inset:0;width:100%;height:100%}
.hero .tx{position:absolute;right:18px;top:0;bottom:0;width:56%;display:flex;flex-direction:column;justify-content:center;color:#fff;text-shadow:0 2px 12px rgba(0,0,0,.45)}.hero .tx b{font-size:19px;line-height:1.35}.hero .tx span{font-size:13px;opacity:.85;margin-top:4px}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:14px}
.st{background:var(--card);border:1px solid var(--bd);border-radius:20px;padding:12px 4px 10px;text-align:center}
.st .ic{width:36px;height:36px;border-radius:50%;margin:0 auto 6px;display:grid;place-items:center;color:#fff}.st b{display:block;font-size:24px;line-height:1.1}.st span{font-size:11px;color:var(--mu)}
.qadd{display:flex;gap:8px;margin-bottom:12px}.qadd input{margin:0;flex:1;padding:12px 14px;font-size:14.5px;border-radius:16px}.qadd button{flex:none;padding:0 14px;border-radius:16px;background:linear-gradient(135deg,var(--pu),var(--pu2));color:#fff;font-weight:700;font-size:18px}.qadd button.mic{background:var(--card);border:1px solid var(--bd);color:var(--tx);font-size:17px;width:48px;padding:0;box-shadow:none}.qadd button.mic.on{background:rgba(244,63,94,.22);border-color:var(--pk);color:#ff7a94}
.addb{display:flex;align-items:center;justify-content:center;gap:10px;width:100%;padding:16px;border-radius:999px;background:linear-gradient(90deg,var(--pu),var(--pu2));color:#fff;font-size:16.5px;font-weight:700;box-shadow:0 10px 26px rgba(91,61,245,.4);margin-bottom:12px;position:relative}.addb svg{position:absolute;inset-inline-end:20px;top:50%;transform:translateY(-50%)}
.chips{display:flex;gap:6px;margin-bottom:10px;overflow-x:auto;scrollbar-width:none}.chips::-webkit-scrollbar{display:none}
.chip{display:flex;align-items:center;gap:5px;padding:9px 11px;border-radius:16px;background:var(--card);border:1px solid var(--bd);font-size:12px;font-weight:600;white-space:nowrap;color:var(--mu);flex:none}.chip.on{background:linear-gradient(135deg,var(--pu),var(--pu2));color:#fff;border-color:transparent;box-shadow:0 6px 18px rgba(91,61,245,.35)}
.tk{position:relative;display:flex;align-items:center;gap:10px;padding:12px;padding-inline-start:18px;border-radius:20px;background:var(--card);border:1px solid var(--bd);margin-bottom:12px;overflow:hidden;touch-action:pan-y;transition:transform .18s ease,opacity .18s ease}
.tk.dragging{opacity:.45;outline:2px dashed var(--pu)}
.tk:before{content:"";position:absolute;inset-block:0;inset-inline-start:0;width:6px;background:var(--c)}
.tk.pk{--c:var(--pk)}.tk.or{--c:var(--or)}.tk.bl{--c:var(--bl)}.tk.dn{--c:var(--pu)}
.ck{width:42px;height:42px;border-radius:50%;border:2.5px solid var(--mu);background:transparent;display:grid;place-items:center;padding:0;flex:none;color:#fff}.tk.dn .ck{background:var(--pu);border-color:var(--pu);box-shadow:0 4px 14px rgba(139,92,246,.45)}
.bd{flex:1;min-width:0}.bd b{display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;font-size:16px;line-height:1.3;word-break:break-word}.bd em{display:block;font-style:normal;font-size:13px;color:var(--mu);overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.bd span{display:flex;align-items:center;gap:5px;font-size:11.5px;color:var(--mu);margin-top:3px;white-space:nowrap;flex-wrap:wrap}.bd span.ov{color:var(--pk)}
.catpill{display:inline-flex;align-items:center;gap:3px;padding:2px 7px;border-radius:999px;font-size:10.5px;font-weight:700;background:var(--in);color:var(--tx);text-decoration:none}
.hstreak{display:inline-flex;align-items:center;gap:3px;padding:2px 7px;border-radius:999px;font-size:10.5px;font-weight:700;background:rgba(245,158,11,.2);color:#fbbf24}
.hweek{display:flex;gap:4px;margin-top:6px;align-items:center}
.hweek i{width:14px;height:14px;border-radius:4px;background:var(--in);display:grid;place-items:center;font-style:normal;font-size:8px;color:var(--mu)}
.hweek i.ok{background:var(--gr);color:#fff}
.hweek i.td{outline:1.5px solid var(--pu)}
.subbar{height:5px;border-radius:5px;background:var(--in);overflow:hidden;margin-top:6px;width:100%}.subbar i{display:block;height:100%;background:linear-gradient(90deg,var(--pu),var(--cy))}
.tk.dn .bd b{opacity:.75}
.bg{display:flex;align-items:center;gap:4px;padding:5px 10px;border-radius:999px;font-size:11.5px;font-weight:700;white-space:nowrap}.rt{display:flex;flex-direction:column;align-items:flex-end;gap:3px;flex:none}
.bg.pk{background:rgba(244,63,94,.18);color:#ff7a94}.bg.or{background:rgba(245,158,11,.2);color:#fbbf24}.bg.bl{background:rgba(59,130,246,.2);color:#6aa5ff}.bg.g{background:rgba(34,197,94,.2);color:#4ade80}
.mn{background:none;padding:2px 6px;color:var(--mu);flex:none}
.ord{display:flex;gap:3px}.ord button{background:var(--in);border-radius:8px;padding:2px 7px;font-size:10.5px;color:var(--mu)}
.empty{text-align:center;color:var(--mu);padding:28px 10px}
h2{font-size:14px;color:var(--mu);margin:18px 4px 10px;font-weight:700}
.card{background:var(--card);border:1px solid var(--bd);border-radius:20px;padding:16px;margin-bottom:12px}
input,select{width:100%;background:var(--in);color:var(--tx);border:1px solid var(--bd);border-radius:14px;padding:13px;font-size:16px;font-family:inherit;margin-bottom:10px;outline:none}input:focus{border-color:var(--pu)}
.btn{display:block;width:100%;padding:14px;border-radius:16px;background:linear-gradient(90deg,var(--pu),var(--pu2));color:#fff;font-size:15.5px;font-weight:700;text-align:center;margin-top:8px}.btn.s{background:var(--in);color:var(--tx)}.btn.x{background:rgba(244,63,94,.16);color:#ff7a94}
.seg{display:flex;gap:6px;margin-bottom:12px;flex-wrap:wrap}.seg button{flex:1;min-width:54px;padding:10px 6px;border-radius:14px;background:var(--in);border:1.5px solid transparent;font-size:12px;font-weight:600;color:var(--mu)}.seg button.on{border-color:var(--pu);color:var(--tx);background:rgba(139,92,246,.2)}
.seg button.pk.on{border-color:var(--pk);background:rgba(244,63,94,.18)}.seg button.or.on{border-color:var(--or);background:rgba(245,158,11,.18)}.seg button.bl.on{border-color:var(--bl);background:rgba(59,130,246,.18)}
.lbl{font-size:12px;color:var(--mu);font-weight:700;margin:2px 2px 6px}
.subrow{display:flex;align-items:center;gap:8px;margin-bottom:8px}.subrow input[type=checkbox]{width:20px;height:20px;margin:0;accent-color:var(--pu)}.subrow span{flex:1;font-size:14px}.subrow button{background:none;color:var(--pk);padding:4px 8px;font-size:14px}
.subadd{display:flex;gap:8px;margin-bottom:10px}.subadd input{margin:0;flex:1;padding:10px 12px;font-size:14px}.subadd button{width:auto;padding:0 16px;margin:0;border-radius:14px;background:var(--pu);color:#fff;font-weight:700}
.tpls{display:flex;gap:6px;overflow-x:auto;margin-bottom:10px}.tpls button{flex:none;padding:7px 11px;border-radius:12px;background:var(--in);border:1px solid var(--bd);font-size:12px;font-weight:600}.tpls .tx{background:rgba(244,63,94,.16);color:#ff7a94;padding:7px 9px}
.acdots{display:flex;gap:10px;justify-content:center}.acdots button{width:38px;height:38px;border-radius:50%;border:3px solid transparent;padding:0}.acdots button.on{border-color:#fff;transform:scale(1.1)}
.hmap{display:grid;grid-template-columns:repeat(7,1fr);gap:6px;margin-top:8px}.hmap i{display:block;aspect-ratio:1;border-radius:6px;background:var(--in)}.hmap i.l1{background:rgba(139,92,246,.3)}.hmap i.l2{background:rgba(139,92,246,.55)}.hmap i.l3{background:var(--pu)}.hmap i.l4{background:#22c55e}
.rew{display:flex;align-items:center;gap:10px;padding:10px 12px;border-radius:14px;background:var(--in);margin-bottom:8px}.rew b{flex:1;font-size:14px}.rew span{font-size:12px;color:#fbbf24;font-weight:700}.rew button{padding:7px 12px;border-radius:10px;background:var(--pu);color:#fff;font-size:12px;font-weight:700}.rew button.x{background:rgba(244,63,94,.2);color:#ff7a94;padding:7px 9px}
.cal-h{display:flex;align-items:center;justify-content:space-between;margin-bottom:10px}.cal-h button{background:var(--in);padding:8px 14px;border-radius:12px;font-weight:700;font-size:16px}
.cal-g{display:grid;grid-template-columns:repeat(7,1fr);gap:5px;text-align:center}.cal-dow{font-size:11px;color:var(--mu);padding-bottom:4px}
.cal-d{padding:8px 2px;border-radius:12px;background:var(--in);font-size:13px;position:relative;min-height:44px;display:flex;flex-direction:column;align-items:center;justify-content:center;cursor:pointer}
.cal-d.out{opacity:.35;cursor:default}.cal-d.tod{outline:2px solid var(--pu)}.cal-d.sel{background:linear-gradient(135deg,var(--pu),var(--pu2));color:#fff;font-weight:700}
.cal-dot{width:6px;height:6px;border-radius:50%;background:#22c55e;margin-top:2px}
.wk-row{display:flex;align-items:center;justify-content:space-between;padding:10px 12px;border-radius:14px;background:var(--in);margin-bottom:7px;cursor:pointer}.wk-row.sel{outline:2px solid var(--pu);background:rgba(139,92,246,.16)}
.cmp-pill{display:inline-block;padding:4px 10px;border-radius:999px;font-size:12px;font-weight:700;margin-top:6px}.cmp-pill.up{background:rgba(34,197,94,.18);color:#4ade80}.cmp-pill.dn{background:rgba(244,63,94,.18);color:#ff7a94}
#ov{position:fixed;inset:0;background:rgba(5,3,20,.6);display:none;align-items:flex-end;z-index:30;-webkit-backdrop-filter:blur(4px);backdrop-filter:blur(4px)}
.sheet{width:100%;max-height:92vh;overflow:auto;background:var(--bg2);border-radius:28px 28px 0 0;border:1px solid var(--bd);padding:18px 18px calc(22px + env(safe-area-inset-bottom,0px))}.sheet h3{margin:0 0 14px;font-size:19px}
.fab{position:fixed;inset-inline-end:18px;bottom:calc(106px + env(safe-area-inset-bottom,0px));width:62px;height:62px;border-radius:50%;background:linear-gradient(135deg,var(--pu),var(--pu2));color:#fff;display:grid;place-items:center;padding:0;box-shadow:0 10px 26px rgba(91,61,245,.55);z-index:6}
.wave{position:fixed;left:0;right:0;bottom:0;height:130px;width:100%;pointer-events:none;z-index:4}
nav{position:fixed;left:12px;right:12px;bottom:calc(10px + env(safe-area-inset-bottom,0px));background:var(--nav);border:1px solid var(--bd);border-radius:30px;display:flex;padding:7px;z-index:5;-webkit-backdrop-filter:blur(18px);backdrop-filter:blur(18px)}
nav a{flex:1;display:flex;flex-direction:column;align-items:center;gap:2px;padding:8px 2px;border-radius:24px;text-decoration:none;color:var(--mu);font-size:11px;font-weight:600}nav a.on{background:linear-gradient(135deg,var(--pu),var(--pu2));color:#fff}
.ring{width:132px;height:132px;border-radius:50%;display:grid;place-items:center;margin:0 auto 8px}.ring div{width:100px;height:100px;border-radius:50%;background:var(--bg2);display:grid;place-items:center;font-size:26px;font-weight:800}
.bars{display:flex;align-items:flex-end;gap:8px;height:130px;margin-top:6px}.bars div{flex:1;text-align:center;font-size:11px;color:var(--mu);height:100%;display:flex;flex-direction:column;justify-content:flex-end;gap:5px}.bars i{display:block;border-radius:8px 8px 4px 4px;background:linear-gradient(180deg,var(--pu),var(--pu2));min-height:4px}.bars b{font-size:12px;color:var(--tx)}
.two{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:12px}.two .card{margin:0;text-align:center}.two b{display:block;font-size:26px}.two span{font-size:12px;color:var(--mu)}
.leg{display:flex;align-items:center;gap:8px;font-size:13px;margin:4px 0}.leg i{width:10px;height:10px;border-radius:50%;display:block}
.av{width:96px;height:96px;border-radius:50%;margin:6px auto 12px;background:linear-gradient(135deg,var(--pu),var(--pu2));display:grid;place-items:center;font-size:46px;box-shadow:0 10px 26px rgba(91,61,245,.45)}
.avs{display:flex;gap:8px;justify-content:center;margin-bottom:12px;flex-wrap:wrap}.avs button{width:42px;height:42px;border-radius:50%;background:var(--in);font-size:22px;padding:0;border:2px solid transparent}.avs button.on{border-color:var(--pu)}
.xp{height:10px;border-radius:6px;background:var(--in);overflow:hidden;margin:8px 0 4px}.xp i{display:block;height:100%;background:linear-gradient(90deg,var(--pu),var(--pu2))}
.bgs{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}.bgs div{text-align:center;font-size:11px;color:var(--mu);padding:10px 2px;border-radius:16px;background:var(--in);filter:grayscale(1);opacity:.5}.bgs div.on{filter:none;opacity:1;color:var(--tx)}.bgs span{display:block;font-size:26px}
.back{display:inline-block;color:var(--pu);font-weight:700;text-decoration:none;margin:4px 0 8px}.back:before{content:"‹ "}[dir=rtl] .back:before{content:"› "}
textarea{width:100%;height:80px;background:var(--in);color:var(--tx);border:1px solid var(--bd);border-radius:14px;padding:10px;font-size:12px;direction:ltr;margin-bottom:8px}
#toast{position:fixed;top:calc(12px + env(safe-area-inset-top,0px));left:50%;transform:translateX(-50%);background:var(--pu);color:#fff;padding:9px 18px;border-radius:22px;font-weight:700;font-size:14px;display:none;z-index:50;box-shadow:0 8px 20px rgba(0,0,0,.35)}
#undo{position:fixed;bottom:calc(96px + env(safe-area-inset-bottom,0px));left:16px;right:16px;background:#1f194d;border:1px solid var(--pu);color:#fff;border-radius:18px;padding:12px 16px;display:none;align-items:center;justify-content:space-between;z-index:65;box-shadow:0 12px 30px rgba(0,0,0,.5)}#undo button{background:var(--pu);color:#fff;padding:7px 14px;border-radius:12px;font-weight:700}
.cfx{position:fixed;top:-40px;font-size:26px;z-index:60;pointer-events:none;animation:fall 2s linear forwards}@keyframes fall{to{transform:translateY(112vh) rotate(360deg)}}
.spin{display:inline-block;animation:sp 1s linear infinite}@keyframes sp{to{transform:rotate(360deg)}}
.gc .gh{display:flex;justify-content:space-between;align-items:center;margin-bottom:4px}.gc .gh span{font-weight:700;color:#fbbf24}
.nx{background:linear-gradient(135deg,rgba(139,92,246,.25),rgba(91,61,245,.12))}.nx b{display:block;font-size:18px;margin:2px 0 6px}.nx .btn{margin-top:4px;padding:12px}
.ovc{display:flex;align-items:center;gap:10px;border-color:rgba(244,63,94,.4);background:rgba(244,63,94,.1)}.ovc span{flex:1;font-size:14px}.ovc .btn{width:auto;margin:0;padding:10px 14px;font-size:13px}
.bkc{display:flex;align-items:center;gap:10px;border-color:rgba(245,158,11,.45);background:rgba(245,158,11,.12)}.bkc span{flex:1;font-size:13.5px}.bkc .btn{width:auto;margin:0;padding:10px 14px;font-size:13px}
.nbn{position:fixed;top:calc(10px + env(safe-area-inset-top,0px));left:12px;right:12px;background:linear-gradient(135deg,var(--pu),var(--pu2));color:#fff;border-radius:18px;padding:12px 16px;z-index:70;display:none;align-items:center;justify-content:space-between;gap:10px;box-shadow:0 12px 30px rgba(0,0,0,.45)}.nbn .nbx{flex:1;min-width:0}.nbn b{display:block}.nbn span{font-size:13px;opacity:.9}.nbn button{background:rgba(255,255,255,.22);color:#fff;padding:7px 12px;border-radius:10px;font-weight:700;font-size:12px;flex:none}
.nbn.ok{background:linear-gradient(135deg,#10b981,#059669)}
.two2{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:10px;margin-top:12px}.two2>div{min-width:0}.two2 input{min-width:0;width:100%;max-width:100%;-webkit-appearance:none;appearance:none;text-align:center;display:block}.sr{display:flex;gap:8px;margin-top:6px}.sr input{margin:0;flex:1}.pl{flex:none;width:52px;border-radius:14px;background:linear-gradient(135deg,var(--pu),var(--pu2));color:#fff;display:grid;place-items:center;padding:0}

/* ===== TaskPro visual refresh ===== */
:root{--shadow:0 14px 34px rgba(3,2,18,.18);--glass:rgba(255,255,255,.065)}
body{background:radial-gradient(ellipse at 92% 0%,rgba(139,92,246,.19),transparent 34rem),radial-gradient(ellipse at 0% 38%,rgba(59,130,246,.09),transparent 28rem),linear-gradient(180deg,var(--bg1),var(--bg2)) fixed;letter-spacing:.05px}
.top{position:relative;padding-top:calc(15px + env(safe-area-inset-top,0px));padding-bottom:17px}
.logo{border-radius:19px;box-shadow:0 10px 28px rgba(91,61,245,.34)}
.brand b{font-size:29px;letter-spacing:-.7px}
.rb{background:var(--glass);backdrop-filter:blur(14px);box-shadow:0 5px 16px rgba(0,0,0,.08)}
.hero{height:166px;border-radius:27px;margin:5px 0 16px;box-shadow:var(--shadow);border-color:rgba(255,255,255,.15)}
.hero:after{content:"";position:absolute;inset:0;pointer-events:none;background:linear-gradient(90deg,transparent 20%,rgba(12,7,40,.22) 100%)}
.hero .tx{z-index:1;right:20px;width:59%}.hero .tx b{font-size:21px;letter-spacing:-.3px}.hero .tx span{font-size:13px;line-height:1.55}
.stats{gap:9px;margin-bottom:15px}
.st{border-radius:19px;padding:13px 3px 11px;background:linear-gradient(150deg,var(--card),rgba(255,255,255,.025));box-shadow:0 7px 20px rgba(0,0,0,.06);transition:transform .2s ease}
.st:active,.tk:active{transform:scale(.985)}
.st .ic{width:38px;height:38px;box-shadow:0 5px 14px rgba(0,0,0,.12)}.st b{font-size:25px;font-weight:800;letter-spacing:-.5px}.st span{font-size:10.5px;font-weight:600}
.card{border-radius:22px;padding:17px;box-shadow:0 8px 24px rgba(0,0,0,.055)}
.qadd{gap:9px;margin:2px 0 13px}.qadd input{border-radius:17px;min-height:49px;background:var(--glass)}.qadd button{width:52px;border-radius:17px;box-shadow:0 7px 17px rgba(91,61,245,.28)}
.addb{min-height:54px;border-radius:18px;margin-bottom:15px;box-shadow:0 10px 24px rgba(91,61,245,.28)}
.chips{padding:2px 1px 5px;gap:7px}.chip{border-radius:14px;padding:9px 13px;border-color:var(--bd);font-weight:650}.chip.on{box-shadow:0 6px 15px rgba(91,61,245,.22)}
.tk{border-radius:19px;padding:13px 12px;padding-inline-start:17px;box-shadow:0 6px 20px rgba(0,0,0,.045)}.tk:before{width:5px}.ck{width:39px;height:39px}.bd b{font-size:15.5px;font-weight:750}.bd em{font-size:12.5px}.bg{border-radius:10px;padding:5px 8px}
h2{font-size:15px;color:var(--tx);margin:20px 3px 11px;font-weight:800}
.page{animation:tpPageIn .24s ease both}@keyframes tpPageIn{from{opacity:.45;transform:translateY(5px)}to{opacity:1;transform:translateY(0)}}
input,select,textarea{border-radius:15px;background:var(--glass);border-color:var(--bd);transition:border-color .18s,box-shadow .18s}
input:focus,select:focus,textarea:focus{border-color:var(--pu);box-shadow:0 0 0 3px rgba(139,92,246,.12)}
.btn{border-radius:15px;box-shadow:0 5px 14px rgba(91,61,245,.12)}.btn.s{box-shadow:none}.seg button{border-radius:13px;min-height:40px}
.cal-d{border-radius:13px;min-height:46px}.cal-d.sel{box-shadow:0 6px 15px rgba(91,61,245,.25)}.cal-h button{border-radius:13px}
.sheet{border-radius:28px 28px 0 0;box-shadow:0 -15px 45px rgba(0,0,0,.25)}.sheet h3{font-size:21px;font-weight:800}
.fab{width:58px;height:58px;border:4px solid var(--bg2);box-shadow:0 9px 24px rgba(91,61,245,.38)}
nav{background:var(--nav);border:1px solid var(--bd);box-shadow:0 -8px 28px rgba(0,0,0,.13);backdrop-filter:blur(22px);-webkit-backdrop-filter:blur(22px);padding-bottom:calc(7px + env(safe-area-inset-bottom,0px))}
nav a{border-radius:15px;transition:background .18s,transform .18s}nav a.on{background:rgba(139,92,246,.14)}nav a.on span{filter:drop-shadow(0 3px 8px rgba(139,92,246,.28))}
.wave{opacity:.72;pointer-events:none}#toast{max-width:calc(100vw - 30px);text-align:center}#ov{z-index:80}#undo{z-index:75}.nbn{z-index:90}
.project-head{display:flex;align-items:center;justify-content:space-between;gap:8px;margin:18px 2px 9px}.project-head h2{margin:0}.project-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px;margin-bottom:14px}.project-card{min-width:0;text-align:start;padding:12px 10px;border:1px solid var(--bd);border-radius:17px;background:var(--card);color:var(--tx);position:relative}.project-card.active{border-color:var(--pu);box-shadow:0 0 0 2px rgba(139,92,246,.16)}.project-card b{display:block;font-size:13px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.project-card small{display:block;color:var(--mu);font-size:10px;margin-top:4px}.project-card .pbar{height:5px;background:var(--in);border-radius:8px;margin-top:9px;overflow:hidden}.project-card .pbar i{display:block;height:100%;background:var(--pu)}.project-card .pemoji{font-size:19px;display:block;margin-bottom:5px}.project-card .pdesc{display:block;color:var(--mu);font-size:10px;line-height:1.35;margin-top:4px;white-space:normal;overflow:hidden;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical}.project-form{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-top:12px}.project-form .wide{grid-column:1/-1}.project-form label{display:block;color:var(--mu);font-size:12px;margin:0 0 5px}.project-form input,.project-form textarea{width:100%;margin:0}.project-form textarea{min-height:70px;resize:vertical}.project-form input[type=color]{height:45px;padding:5px}.project-actions{display:flex;gap:7px;margin:8px 0}.project-actions button{flex:1;padding:10px;border-radius:12px;background:var(--in);color:var(--tx)}.project-row{display:flex;align-items:center;gap:9px;padding:11px 0;border-bottom:1px solid var(--bd)}.project-row:last-child{border:0}.project-row .grow{flex:1;min-width:0}.project-row small{display:block;color:var(--mu)}.project-row button{background:var(--in);border-radius:10px;padding:8px;color:var(--tx)}@media(max-width:370px){.project-grid{gap:5px}.project-card{padding:10px 7px}.project-card b{font-size:11px}}
@media(min-width:600px){body{max-width:620px;margin:0 auto;padding-left:22px;padding-right:22px}.hero{height:185px}.stats{gap:12px}.st{padding:16px 8px}.tk{padding:15px}}
@media(max-width:370px){body{padding-left:11px;padding-right:11px}.brand b{font-size:25px}.stats{gap:6px}.st b{font-size:21px}.st span{font-size:9.5px}.hero .tx{width:63%}.hero .tx b{font-size:18px}nav a{font-size:10px}}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{animation-duration:.01ms!important;transition-duration:.01ms!important;scroll-behavior:auto!important}}

.plan-hour{display:grid;grid-template-columns:58px 1fr;gap:10px;min-height:48px;border-top:1px solid var(--bd);padding:5px 0}
.plan-time{font-size:12px;color:var(--mu);padding-top:8px;font-variant-numeric:tabular-nums}
.plan-slot{min-width:0;display:flex;flex-direction:column;gap:5px}
.plan-task{display:block;text-align:start;padding:8px 11px;border-radius:12px;background:rgba(139,92,246,.16);border-inline-start:3px solid var(--pu);width:100%}
.plan-task b,.plan-task small{display:block}.plan-task small{color:var(--mu);font-size:11px;margin-top:2px}
/* Smart dashboard + Kanban */
.kb-toolbar{display:flex;gap:8px;margin:8px 0 12px}.kb-toolbar .chip{flex:1;justify-content:center}
.kanban{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px;overflow-x:auto;align-items:start}
.kb-col{min-width:0;background:var(--card);border:1px solid var(--bd);border-radius:15px;padding:8px}
.kb-col h3{font-size:12px;margin:2px 0 9px;color:var(--mu);display:flex;justify-content:space-between;gap:4px}
.kb-item{padding:9px 8px;background:var(--in);border:1px solid var(--bd);border-radius:12px;margin-bottom:7px;min-width:0}
.kb-item b{display:block;font-size:12px;line-height:1.35;overflow-wrap:anywhere}
.kb-item small{display:block;color:var(--mu);font-size:10px;margin-top:4px}
.kb-item select{padding:7px 5px;font-size:11px;margin:7px 0 0;border-radius:9px}
.smart-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:9px}
.smart-metric{padding:13px;border:1px solid var(--bd);background:var(--card);border-radius:16px;min-width:0}
.smart-metric b{display:block;font-size:23px;line-height:1.2}.smart-metric span{display:block;color:var(--mu);font-size:11px;margin-top:4px}
.smart-progress{height:9px;background:var(--in);border-radius:20px;overflow:hidden;margin:10px 0 7px}.smart-progress i{display:block;height:100%;background:linear-gradient(90deg,var(--pu),var(--cy));border-radius:20px}
.smart-tip{border-inline-start:3px solid var(--pu);padding:10px 12px;background:var(--in);border-radius:12px;margin-top:10px;font-size:13px}
.week-goal-form{display:flex;gap:8px;align-items:center;margin-top:10px}.week-goal-form input{margin:0;min-width:0;flex:1}.week-goal-form button{padding:12px 14px;border-radius:12px;background:var(--pu);color:#fff;font-weight:700}
@media(max-width:370px){.kanban{grid-template-columns:repeat(3,145px)}.kb-col{min-width:145px}.smart-grid{gap:6px}}

.plan-add{background:transparent;border:1px dashed var(--bd);border-radius:10px;color:var(--mu);padding:5px;width:100%;text-align:center}
.plan-uns{border-top:1px solid var(--bd);padding-top:10px;margin-top:10px;display:flex;flex-wrap:wrap;gap:6px}
.plan-uns button{padding:7px 10px;border-radius:10px;background:var(--in);font-size:12px}

.trash-row,.activity-row{display:flex;align-items:center;gap:9px;padding:10px 0;border-bottom:1px solid var(--bd)}.trash-row:last-child,.activity-row:last-child{border:0}.trash-row .grow,.activity-row .grow{flex:1;min-width:0}.trash-row small,.activity-row small{display:block;color:var(--mu);font-size:11px;margin-top:3px}.trash-row button{padding:8px 10px;border-radius:10px;background:var(--in);color:var(--tx);white-space:nowrap}.activity-row{align-items:flex-start}.activity-row .ico{font-size:18px}
</style>
</head>
<body>
<div id="toast"></div>
<div class="nbn" id="nb"></div>
<div id="undo"><span id="undot"></span><button onclick="undoDel()" data-i="undo"></button></div>
<header class="top">
<div class="logo"><svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12.5l4.5 4.5L19 7.5"/></svg></div>
<div class="brand"><b>Task<i>Pro</i></b><span id="syncLbl" data-i="tag"></span></div>
<button class="rb" onclick="openReview()" title="Evening Review" aria-label="Evening Review" style="font-size:18px">🌙</button>
<button class="rb" onclick="cycLang()"><span id="gl"></span><small id="gc"></small></button>
<button class="rb" onclick="location.hash='#set'"><span id="gear"></span></button>
</header>

<section class="page" id="p-home">
<div class="hero"><svg viewBox="0 0 340 150" preserveAspectRatio="xMidYMid slice"><defs><linearGradient id="sk" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#2a1a66"/><stop offset=".55" stop-color="#7a3a9e"/><stop offset="1" stop-color="#e0649f"/></linearGradient></defs>
<rect width="340" height="150" fill="url(#sk)"/><g fill="#fff" opacity=".8"><circle cx="210" cy="26" r="1.1"/><circle cx="262" cy="14" r="1.3"/><circle cx="300" cy="40" r="1"/><circle cx="170" cy="12" r="1"/><circle cx="320" cy="18" r="1.1"/></g>
<path d="M0 150V112l55-30 38 28 58-60 72 66 40-30 77 44v40z" fill="#241556"/><path d="M0 150v-20l70-32 52 34 62-46 74 52 82-24v36z" fill="#140b3a"/>
<path d="M0 150v-10l20-12 16 14 18-20 18 22 20-16 20 22z" fill="#0d0728"/>
<path d="M60 88L116 30" stroke="#3b6cf5" stroke-width="7" stroke-linecap="round"/><path d="M104 20l22 4-6 22-8-6-8-8z" fill="#3b6cf5"/>
<g transform="translate(58 90)"><circle r="40" fill="#f4f1ff"/><circle r="30" fill="#e8344f"/><circle r="20" fill="#f4f1ff"/><circle r="10" fill="#e8344f"/></g></svg>
<div class="tx"><b id="hq"></b><span id="hq2"></span></div></div>
<div class="stats" id="stats"></div>
<div id="bkrem"></div><div id="gcard"></div><div id="ovr"></div><div id="nxt"></div>
<div class="project-head"><h2 id="projectsTitle"></h2><button class="chip" onclick="openProjects()" id="manageProjectsBtn"></button></div><div id="projectCards" class="project-grid"></div>
<div class="qadd"><input id="qa" data-p="qa_ph" onkeydown="if(event.key==='Enter')quickAdd()"><button type="button" class="mic" id="micBtn" onclick="startVoice()" title="Voice">🎤</button><button onclick="quickAdd()">+</button></div>
<button class="addb" onclick="openSheet()"><span data-i="add"></span><span id="plus"></span></button>
<div class="chips" id="chips"></div>
<div class="chips" id="cchips"></div>
<div id="list"></div>
</section>

<section class="page" id="p-cal">
<div class="card"><div class="cal-h"><button onclick="shiftDayPlan(-1)">‹</button><b id="planDate"></b><button onclick="shiftDayPlan(1)">›</button></div><div class="lbl" id="planSummary"></div><div id="dailyPlanner"></div></div>
<div class="seg" id="calModes" style="margin-bottom:10px"></div>
<div class="card">
<div class="cal-h">
<button onclick="shiftCal(-1)">‹</button>
<b id="calTitle"></b>
<button onclick="shiftCal(1)">›</button>
</div>
<div id="calBody"></div>
</div>
<h2 id="calSelHdr"></h2>
<div id="calList"></div>
</section>

<section class="page" id="p-tasks">
<div class="sr"><input id="tq" data-p="search" oninput="renderTasks()" autocomplete="off"><button class="pl" id="plb" onclick="openSheet()"></button></div>
<div class="chips" id="tchips" style="margin-top:10px"></div>
<button class="btn s" style="margin-top:4px" onclick="openReview()" data-i="rev_btn"></button>
<button class="btn s" style="margin-top:4px" onclick="location.hash='#prof';setTimeout(function(){var e=document.getElementById('trashPanel');if(e)e.scrollIntoView({behavior:'smooth'})},180)">🗑️ سلة المحذوفات</button>
<div class="kb-toolbar"><button class="chip on" id="listViewBtn" onclick="setTaskView('list')">☷</button><button class="chip" id="kanbanViewBtn" onclick="setTaskView('kanban')">▦</button></div>
<div id="tl"></div><div id="kanbanBoard" style="display:none"></div>
</section>

<section class="page" id="p-stats"><div id="sv"></div></section>
<section class="page" id="p-prof"><div id="pv"></div><div id="extraTools"></div></section>

<section class="page" id="p-focus">
<a class="back" href="#home" data-i="back"></a>
<h2 data-i="f_t"></h2>
<div class="card" style="text-align:center"><div class="ring" id="fr"><div id="fc">25:00</div></div>
<select id="ft" onchange="F.task=this.value"></select><div class="seg" id="fd"></div>
<div class="seg" style="margin-bottom:10px"><button id="fgo" onclick="fgo()" style="background:linear-gradient(90deg,var(--pu),var(--pu2));color:#fff"></button><button onclick="frs()" data-i="rst"></button></div>
<div class="seg" style="margin:0"><button id="wnb" onclick="toggleWN()" data-i="wn_off"></button><button onclick="setBreak()" data-i="f_brk"></button></div>
<p class="lbl" id="fst" style="margin:12px 0 0"></p></div>
</section>

<section class="page" id="p-set">
<a class="back" href="#home" data-i="back"></a>
<h2 data-i="se_lang"></h2><div class="card"><div class="seg" id="lg" style="margin:0"></div></div>
<h2 data-i="se_theme"></h2><div class="card"><div class="seg" id="thg" style="margin:0"></div></div>
<h2 data-i="se_acc"></h2><div class="card"><div class="acdots" id="acg"></div></div>
<h2 data-i="se_goal"></h2><div class="card"><div class="seg" id="goalg" style="margin:0"></div></div>
<h2 data-i="se_rem"></h2><div class="card"><div class="lbl" data-i="al_t"></div><div class="seg" id="alg"></div>
<button class="btn s" style="margin-top:0" onclick="askNotif()" data-i="n_btn"></button><p class="lbl" id="nst"></p>
<div class="two2"><div><div class="lbl" data-i="mt"></div><input type="time" id="mtm" onchange="S.mt=this.value;save()" style="margin:0"></div><div><div class="lbl" data-i="et"></div><input type="time" id="etm" onchange="S.et=this.value;save()" style="margin:0"></div></div>
<button class="btn s" onclick="calRoutine()" data-i="cal_r"></button><button class="btn s" onclick="calAll()" data-i="cal_a"></button><p class="lbl" data-i="n_note" style="line-height:1.6"></p></div>
<h2 data-i="se_bk"></h2><div class="card">
<p class="lbl" id="bkst" style="margin-bottom:8px"></p>
<div class="seg"><button onclick="dlJSON()" data-i="exp_f"></button><button onclick="$('jf').click()" data-i="imp_f"></button></div>
<button class="btn s" onclick="restorePreImport()" data-i="restore_bak"></button>
<input type="file" id="jf" accept=".json,application/json" style="display:none" onchange="impFile(event)">
<textarea id="xd" spellcheck="false"></textarea><div class="seg" style="margin:0"><button onclick="expD()" data-i="exp"></button><button onclick="impD()" data-i="imp"></button></div><p class="lbl" style="margin-top:10px" data-i="bkn"></p><p class="lbl" id="xm"></p></div>
<button class="btn x" onclick="resetAll()" data-i="se_reset"></button>
</section>

<button class="fab" onclick="location.hash='#focus'" id="fab"></button>
<svg class="wave" viewBox="0 0 400 130" preserveAspectRatio="none"><defs><linearGradient id="wv" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#6d3cf0" stop-opacity=".0"/><stop offset=".45" stop-color="#6d3cf0" stop-opacity=".55"/><stop offset="1" stop-color="#2d1485" stop-opacity=".9"/></linearGradient></defs><path d="M0 60C60 20 120 20 190 50S320 90 400 40V130H0z" fill="url(#wv)"/></svg>
<nav>
<a href="#home" data-n="home"><span id="n1"></span><i data-i="n_home" style="font-style:normal"></i></a>
<a href="#cal" data-n="cal"><span id="n5"></span><i data-i="n_cal" style="font-style:normal"></i></a>
<a href="#tasks" data-n="tasks"><span id="n2"></span><i data-i="n_tasks" style="font-style:normal"></i></a>
<a href="#stats" data-n="stats"><span id="n3"></span><i data-i="n_stats" style="font-style:normal"></i></a>
<a href="#prof" data-n="prof"><span id="n4"></span><i data-i="n_prof" style="font-style:normal"></i></a>
</nav>
<div id="ov" onclick="if(event.target===this)closeSheet()"><div class="sheet" id="sheet"></div></div>

<script>
var $=function(i){return document.getElementById(i)},K='tp_v1',PRE_BAK='tp_pre_import_bak',LC=['ar','en','fr'],LOC={ar:'ar-u-nu-latn',en:'en',fr:'fr'},LI=0;
var D={
tag:['نظّم • خطّط • أنجز','Organize • Plan • Achieve','Organise • Planifie • Réussis'],
q:['كل يوم فرصة جديدة للإنجاز','Every day is a new chance to achieve','Chaque jour est une nouvelle chance de réussir'],
qa_ph:['إضافة ذكية: قراءة غداً 18:00 #شخصي !عالي','Quick add: Read tomorrow 18:00 #pers !h','Ajout rapide : Lire demain 18:00 #pers !h'],
add:['إضافة مهمة جديدة (تفاصيل كاملة)','Add new task (full details)','Nouvelle tâche (détails)'],
projects_title:['مشاريعي','My projects','Mes projets'],manage_projects:['إدارة','Manage','Gérer'],project_all:['كل المشاريع','All projects','Tous les projets'],project_none:['بدون مشروع','No project','Sans projet'],project_pick:['المشروع','Project','Projet'],project_add:['إضافة مشروع','Add project','Ajouter un projet'],project_name:['اسم المشروع','Project name','Nom du projet'],project_empty:['مازال ما عندك حتى مشروع. أضف أول مشروع.','No projects yet. Add your first project.','Aucun projet. Ajoutez le premier.'],project_tasks:['مهمة','tasks','tâches'],project_done:['مكتملة','done','terminées'],project_delete:['حذف','Delete','Supprimer'],project_edit:['تعديل','Edit','Modifier'],project_confirm:['حذف المشروع؟ المهام تبقى محفوظة بلا مشروع.','Delete project? Its tasks will remain, unassigned.','Supprimer le projet ? Les tâches resteront sans projet.'],project_saved:['تم حفظ المشروع','Project saved','Projet enregistré'],project_default_study:['الدراسة','Study','Études'],project_default_fit:['الرياضة','Fitness','Sport'],project_default_work:['العمل','Work','Travail'],
s_tot:['المهام الكلية','Total tasks','Total'],s_done:['المكتملة','Completed','Terminées'],s_pend:['المعلقة','Pending','En attente'],s_prog:['نسبة الإنجاز','Progress','Progression'],
f_all:['الكل','All','Tout'],f_today:['اليوم','Today','Aujourd’hui'],f_week:['الأسبوع','This week','Semaine'],f_pri:['الأولوية','Priority','Priorité'],
tf_all:['الكل','All','Tout'],tf_pend:['معلقة','Pending','En attente'],tf_done:['مكتملة','Done','Terminées'],tf_time:['بوقت','Timed','Planifiées'],tf_url:['برابط','Linked','Avec lien'],
p_h:['عالية','High','Haute'],p_m:['متوسطة','Medium','Moyenne'],p_l:['منخفضة','Low','Basse'],done:['مكتملة','Done','Terminée'],
today:['اليوم','Today','Aujourd’hui'],tmr:['غدًا','Tomorrow','Demain'],yst:['أمس','Yesterday','Hier'],over:['متأخرة','Overdue','En retard'],r_d:['يوميًا','Daily','Quotidien'],r_w:['أسبوعيًا','Weekly','Hebdo'],
n_home:['الرئيسية','Home','Accueil'],n_cal:['التقويم','Calendar','Calendrier'],n_tasks:['مهامي','My Tasks','Mes tâches'],n_stats:['الإحصائيات','Stats','Stats'],n_prof:['الملف الشخصي','Profile','Profil'],
s_new:['مهمة جديدة','New task','Nouvelle tâche'],s_edit:['تعديل المهمة','Edit task','Modifier la tâche'],f_title:['عنوان المهمة','Task title','Titre de la tâche'],f_note:['ملاحظة (اختياري)','Note (optional)','Note (facultatif)'],f_url:['رابط / مرفق (اختياري)','Link / URL (optional)','Lien (facultatif)'],bad_url:['الرابط غير آمن (استعمل http:// أو https://)','Unsafe URL (use http:// or https://)','URL non sécurisée (http/https)'],open_url:['🔗 فتح الرابط','🔗 Open link','🔗 Ouvrir'],f_date:['التاريخ','Date','Date'],f_time:['وقت البداية','Start time','Heure de début'],f_endtime:['وقت النهاية','End time','Heure de fin'],f_lead:['تذكير قبل الوقت','Reminder lead','Rappel avant'],lead_0:['في الموعد','At time','À l’heure'],f_pri2:['الأولوية','Priority','Priorité'],f_rep:['التكرار','Repeat','Répétition'],f_days:['أيام الأسبوع (للتكرار الأسبوعي)','Weekdays (for weekly)','Jours (hebdo)'],f_cat:['التصنيف','Category','Catégorie'],f_sub:['خطوات فرعية (اختياري)','Subtasks (optional)','Sous-tâches (facultatif)'],sub_ph:['أضف خطوة فرعية...','Add a subtask...','Ajouter une étape...'],r_n:['مرة واحدة','Once','Une fois'],
snz_10:['+10د','+10m','+10m'],snz_60:['+1س','+1h','+1h'],snz_tmr:['للغد','Tomorrow','Demain'],
tpl_t:['قوالب سريعة','Quick templates','Modèles rapides'],tpl_save:['💾 حفظ كقالب مخصص','💾 Save as template','💾 Sauver modèle'],tpl_saved:['تم حفظ القالب ✅','Template saved ✅','Modèle sauvegardé ✅'],tp1:['📚 مذاكرة امتحان','📚 Exam Study','📚 Révision'],tp2:['💪 حصة رياضة','💪 Workout','💪 Sport'],tp3:['🗓️ تخطيط الأسبوع','🗓️ Weekly Plan','🗓️ Plan semaine'],
c_all:['كل التصنيفات','All categories','Toutes'],c_gen:['📌 عام','📌 General','📌 Général'],c_work:['💼 عمل','💼 Work','💼 Travail'],c_study:['📚 دراسة','📚 Study','📚 Études'],c_fit:['💪 رياضة','💪 Fitness','💪 Sport'],c_pers:['🌿 شخصي','🌿 Personal','🌿 Perso'],
rev_btn:['🌙 مراجعة اليوم وتخطيط الغد','🌙 Evening review & plan tomorrow','🌙 Bilan du soir'],rev_t:['مراجعة مهام اليوم','Today’s review','Bilan du jour'],rev_empty:['ممتاز! لا توجد مهام غير مكتملة اليوم 🎉','Awesome! All tasks done for today 🎉','Bravo ! Aucune tâche restante 🎉'],mv_tmr:['للغد','Tomorrow','Demain'],
cal_m_day:['يومي','Day','Jour'],cal_m_week:['أسبوعي','Week','Semaine'],cal_m_month:['شهري','Month','Mois'],
cal_hdr:['مهام اليوم المحدد: ','Tasks for selected day: ','Tâches du jour : '],cal_empty:['لا توجد مهام في هذا اليوم','No tasks on this day','Aucune tâche ce jour'],
save:['حفظ','Save','Enregistrer'],cancel:['إلغاء','Cancel','Annuler'],del:['حذف','Delete','Supprimer'],undo:['تراجع','Undo','Annuler'],del_msg:['تم حذف المهمة','Task deleted','Tâche supprimée'],need:['اكتب عنوان المهمة','Enter a task title','Saisis un titre'],
empty:['ما كاين حتى مهمة هنا. أضف أول مهمة!','No tasks here yet. Add your first one!','Aucune tâche ici. Ajoute la première !'],search:['ابحث في مهامك...','Search your tasks...','Rechercher...'],
g_over:['متأخرة','Overdue','En retard'],g_today:['اليوم','Today','Aujourd’hui'],g_up:['قادمة','Upcoming','À venir'],g_done:['المكتملة','Completed','Terminées'],
st_week:['آخر 7 أيام','Last 7 days','7 derniers jours'],st_hmap:['التقويم الحراري (35 يوم)','Activity Heatmap (35 days)','Calendrier (35 jours)'],st_pri:['توزيع الأولويات','Priority split','Répartition'],st_streak:['أيام متتالية','Day streak','Jours de suite'],st_best:['أفضل يوم','Best day','Meilleur jour'],
st_cmp:['مقارنة الأداء الأسبوعي','Weekly performance comparison','Comparaison hebdomadaire'],st_top_cat:['أكثر تصنيف إنجازاً','Top category','Catégorie principale'],st_wk_rate:['نسبة إنجاز الأسبوع','Weekly rate','Taux hebdo'],st_prev_wk:['الأسبوع السابق','Previous week','Semaine préc.'],
share_btn:['📤 شارك إنجازي كنص','📤 Share as text','📤 Partager en texte'],share_img:['🖼️ بطاقة تقدم كصورة','🖼️ Share progress card','🖼️ Carte progrès (image)'],
share_txt:['إنجازي على TaskPro اليوم: {d}/{t} مهمة مكتملة ({p}%) | السلسلة: {s} يوم 🔥 | المستوى {l}','My TaskPro progress today: {d}/{t} tasks done ({p}%) | Streak: {s} days 🔥 | Level {l}','Mes progrès sur TaskPro : {d}/{t} tâches ({p}%) | Série : {s} j 🔥 | Niveau {l}'],
bk_rem:['مرّ أسبوع دون نسخة احتياطية! احفظ بياناتك الآن.','A week without a backup! Save your data now.','Une semaine sans sauvegarde ! Sauvegarde maintenant.'],bk_now:['💾 احفظ نسخة','💾 Backup','💾 Sauvegarder'],
bk_last:['آخر نسخة: ','Last backup: ','Dernière sauvegarde : '],bk_never:['لم تحفظ نسخة احتياطية بعد','No backup saved yet','Aucune sauvegarde encore'],bk_perm:[' | تخزين دائم: ',' | Persistent storage: ',' | Stockage persistant : '],
restore_bak:['↩️ استعادة نسخة ما قبل الاستيراد','↩️ Restore pre-import backup','↩️ Restaurer avant import'],
pr_name:['اسمك','Your name','Ton nom'],pr_lvl:['المستوى','Level','Niveau'],pr_user:['مستخدم','User','Utilisateur'],pr_next:['للمستوى التالي','to next level','avant le niveau suivant'],pr_bad:['الإنجازات','Achievements','Succès'],b1:['أول مهمة','First task','1ère tâche'],b2:['10 مهام','10 tasks','10 tâches'],b3:['50 مهمة','50 tasks','50 tâches'],b4:['أسبوع متواصل','7-day streak','7 jours'],
rk1:['مبتدئ','Beginner','Débutant'],rk2:['منظم','Organizer','Organisé'],rk3:['مثابر','Consistent','Persévérant'],rk4:['محترف','Pro','Pro'],rk5:['أسطورة','Legend','Légende'],
rew_t:['متجر المكافآت (بـ XP)','XP Rewards Shop','Boutique XP'],rew_ph:['مكافأة (مثال: قهوة، ألعاب...)','Reward (e.g. Coffee, Gaming...)','Récompense...'],rew_ok:['مبروك! استمتع بمكافأتك 🎉','Enjoy your reward 🎉','Profite de ta récompense 🎉'],rew_no:['نقاط XP غير كافية','Not enough XP','XP insuffisant'],rew_b:['صرف','Redeem','Utiliser'],
acc_t:['الحساب والمزامنة السحابية','Account & Cloud Sync','Compte & Sync'],acc_off:['غير مسجل الدخول (حفظ محلي)','Not signed in (local)','Déconnecté (local)'],acc_on:['متصل: {e} ({m})','Signed in: {e} ({m})','Connecté : {e} ({m})'],acc_in:['دخول','Sign in','Connexion'],acc_up:['حساب جديد','Sign up','Inscription'],acc_out:['خروج','Sign out','Déconnexion'],acc_sync:['☁️ مزامنة الآن','☁️ Sync now','☁️ Synchroniser'],acc_syncing:['جارٍ المزامنة...','Syncing...','Synchronisation...'],acc_cfg:['إعدادات Supabase (اختياري للمزامنة بين الأجهزة)','Supabase config (optional cross-device sync)','Config Supabase (optionnel)'],acc_save:['حفظ إعدادات السحابة','Save cloud config','Enregistrer'],acc_synced:['تمت المزامنة السحابية ✅','Cloud sync complete ✅','Synchronisé ✅'],acc_fail:['فشلت المزامنة أو البيانات غير مكتملة','Sync failed or missing config','Échec de sync'],
se_lang:['اللغة','Language','Langue'],se_theme:['المظهر','Appearance','Apparence'],se_acc:['لون التطبيق','Accent color','Couleur'],th_dark:['داكن','Dark','Sombre'],th_light:['فاتح','Light','Clair'],se_bk:['نسخ احتياطي وحماية البيانات','Backup & data protection','Sauvegarde et protection'],exp:['تصدير نص','Export text','Exporter texte'],imp:['استيراد نص','Import text','Importer texte'],exp_f:['💾 حفظ ملف JSON','💾 Save JSON file','💾 Fichier JSON'],imp_f:['📂 استيراد ملف JSON','📂 Load JSON file','📂 Charger JSON'],
bkn:['للنقل لهاتف آخر: احفظ ملف JSON (مع بصمة سلامة) أو صدّر النص. يُحفظ تلقائياً احتياط قبل الاستيراد.','To transfer to another phone: save JSON (with integrity checksum) or export text. Auto-backup saved before import.','Pour changer de téléphone : exporte en JSON (avec contrôle d’intégrité). Sauvegarde auto avant import.'],
copied:['تم النسخ ✅','Copied ✅','Copié ✅'],cpman:['انسخ النص يدويًا','Copy the text manually','Copie le texte à la main'],imported:['تم الاستيراد ودمج البيانات ✅','Imported & merged ✅','Importé et fusionné ✅'],bad:['النص أو بصمة الملف غير صالحة','Invalid text or checksum','Texte ou contrôle invalide'],se_reset:['مسح كل البيانات','Erase all data','Effacer toutes les données'],cres:['مسح كل المهام والبيانات؟','Erase all tasks and data?','Effacer toutes les données ?'],back:['رجوع','Back','Retour'],
sd1:['ممارسة الرياضة','Work out','Faire du sport'],sd2:['مذاكرة الرياضيات','Study Math','Réviser les maths'],sd3:['قراءة كتاب مفيد','Read a useful book','Lire un livre utile'],sd4:['تعلم لغة جديدة','Learn a new language','Apprendre une langue'],
cal:['تذكير في التقويم','Add reminder to Calendar','Rappel dans le Calendrier'],clr:['🧹 مسح المهام المكتملة','🧹 Clear completed tasks','🧹 Effacer les tâches terminées'],cclr:['مسح المهام المكتملة؟ تبقى نقاطك وإحصائياتك.','Clear completed tasks? Your points and stats are kept.','Effacer les tâches terminées ? Points et stats conservés.'],party:['🎉 برافو! أكملت كل مهامك','🎉 Great job! All tasks done','🎉 Bravo ! Tout est terminé'],
goal:['هدف اليوم','Daily goal','Objectif du jour'],goal_u:['مهام','tasks','tâches'],goal_ok:['🎯 حققت هدف اليوم!','🎯 Daily goal reached!','🎯 Objectif atteint !'],nxt:['التالي عليك الآن','Up next for you','À faire maintenant'],
f_t:['وضع التركيز','Focus mode','Mode concentration'],f_start:['ابدأ التركيز','Start focus','Démarrer'],f_pause:['إيقاف مؤقت','Pause','Pause'],f_resume:['استئناف','Resume','Reprendre'],rst:['إعادة','Reset','Réinitialiser'],f_free:['تركيز حر (بدون مهمة)','Free focus (no task)','Concentration libre'],f_brk:['☕ استراحة 5د','☕ 5m Break','☕ Pause 5m'],wn_off:['🎧 ضوضاء بيضاء: إيقاف','🎧 White noise: Off','🎧 Bruit blanc : Off'],wn_on:['🎧 ضوضاء بيضاء: تشغيل','🎧 White noise: On','🎧 Bruit blanc : On'],
f_stat:['اليوم: {m} دقيقة • {s} جلسات','Today: {m} min • {s} sessions','Aujourd’hui : {m} min • {s} sessions'],f_end:['🎉 انتهى وقت التركيز','🎉 Focus session finished','🎉 Session terminée'],f_end_d:['أحسنت! خذ استراحة قصيرة الآن.','Well done! Take a short break now.','Bien joué ! Fais une courte pause.'],f_mark:['تعلّم المهمة كمكتملة؟','Mark the task as done?','Marquer la tâche comme terminée ?'],
ov_n:['{n} مهام متأخرة','{n} overdue tasks','{n} tâches en retard'],ov_b:['تأجيل ذكي','Smart reschedule','Replanifier'],ov_all:['نقل الكل لليوم','Move all to today','Tout aujourd’hui'],ov_spr:['توزيع على 3 أيام','Spread over 3 days','Répartir sur 3 jours'],due_now:['حان وقت المهمة','Time for this task','C’est l’heure'],due_lead:['بعد {m} دقيقة • {t}','In {m} min • {t}','Dans {m} min • {t}'],
dg:['اليوم عندك {a} مهام، و{b} متأخرة','Today: {a} tasks, {b} overdue','Aujourd’hui : {a} tâches, {b} en retard'],
voice_unsup:['الإدخال الصوتي غير مدعوم في هذا المتصفح','Voice input not supported','Voix non prise en charge'],
se_goal:['هدف اليوم (عدد المهام)','Daily goal (tasks)','Objectif du jour (tâches)'],se_rem:['التذكيرات والتنبيهات','Reminders & alerts','Rappels et alertes'],al_t:['تنبيهات وصوت داخل التطبيق','In-app alerts & sound','Alertes et sons dans l’app'],on:['مفعّل','On','Activé'],off:['متوقف','Off','Désactivé'],
n_btn:['🔔 فعّل إشعارات النظام','🔔 Enable system notifications','🔔 Activer les notifications'],n_unsup:['الإشعارات غير مدعومة هنا','Notifications aren’t supported here','Notifications non prises en charge'],
n_inst:['زد التطبيق للشاشة الرئيسية أولًا (Add to Home Screen)، افتحه منها، ثم فعّل الإشعارات','Add the app to your Home Screen first, open it from there, then enable notifications','Ajoute d’abord l’app à l’écran d’accueil, ouvre-la de là, puis active les notifications'],
n_ok:['الإشعارات مفعّلة ✅','Notifications enabled ✅','Notifications activées ✅'],n_no:['الإشعارات محظورة. فعّلها من إعدادات الآيفون ← الإشعارات','Notifications are blocked. Enable them in iPhone Settings → Notifications','Notifications bloquées. Active-les dans Réglages → Notifications'],n_idle:['لم تُفعّل بعد','Not enabled yet','Pas encore activées'],
mt:['تخطيط الصباح','Morning plan','Plan du matin'],et:['مراجعة المساء','Evening review','Bilan du soir'],cal_r:['📅 أضف روتين يومي للتقويم','📅 Add daily routine to Calendar','📅 Ajouter la routine au Calendrier'],cal_a:['📅 أضف كل مهامي القادمة للتقويم','📅 Add all upcoming tasks to Calendar','📅 Ajouter toutes mes tâches au Calendrier'],
rt_m:['خطّط ليومك','Plan your day','Planifie ta journée'],rt_e:['راجع يومك','Review your day','Fais le bilan de ta journée'],
n_note:['الإشعارات الفورية على iPhone تصل فقط والتطبيق مفتوح أو مستخدم قريباً. للتنبيه المضمون حتى والتطبيق مغلق، استعمل زر "تذكير في التقويم (.ics)" لإضافتها مباشرة لتقويم iPhone.','Instant alerts on iPhone arrive while the app is open or recently used. For guaranteed alerts when closed, use Calendar reminders (.ics).','Les alertes sur iPhone fonctionnent quand l’app est ouverte. Pour des alertes garanties, utilise les rappels Calendrier (.ics).'],
wk:['مراجعة الأسبوع','Weekly review','Bilan de la semaine'],wk_c:['مهام منجزة هذا الأسبوع','tasks done this week','tâches faites cette semaine'],wk_vs:['مقارنة بالأسبوع الماضي','vs last week','vs semaine dernière'],wk_f:['دقائق تركيز','focus minutes','minutes de concentration'],
tip1:['انقل المهام المتأخرة لليوم وابدأ بأصغرها.','Move overdue tasks to today and start with the smallest.','Déplace les tâches en retard à aujourd’hui et commence par la plus petite.'],tip2:['ابدأ بمهمة واحدة كل يوم، الانتظام أهم من الكمية.','Do one task a day. Consistency beats volume.','Fais une tâche par jour. La régularité compte plus que la quantité.'],tip3:['انتظام ممتاز! زد هدفك اليومي مهمة واحدة.','Great consistency! Raise your daily goal by one.','Excellente régularité ! Augmente ton objectif d’une tâche.']};
var CATS=['gen','work','study','fit','pers'],ACCS=[['purple','#8b5cf6'],['blue','#3b82f6'],['emerald','#10b981'],['rose','#f43f5e'],['amber','#f59e0b']];
function T(k){return D[k][LI]}
function esc(s){return String(s||'').replace(/[&<>"]/g,function(c){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]})}
function safeUrl(u){var s=String(u||'').trim();if(!s)return '';if(/^https?:\/\//i.test(s))return s;if(/^[a-z0-9-]+(\.[a-z0-9-]+)+([\/?#].*)?$/i.test(s))return 'https://'+s;return ''}
function vib(ms){try{if(navigator.vibrate)navigator.vibrate(ms||15)}catch(e){}}
var IC={check:'<path d="M5 12.5l4.5 4.5L19 7.5"/>',clock:'<circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/>',plus:'<path d="M12 5v14M5 12h14"/>',dots:'<circle cx="12" cy="5" r="1.7" fill="currentColor"/><circle cx="12" cy="12" r="1.7" fill="currentColor"/><circle cx="12" cy="19" r="1.7" fill="currentColor"/>',
star:'<path fill="currentColor" stroke="none" d="M12 3l2.7 5.6 6.1.9-4.4 4.3 1 6.1L12 17l-5.4 2.9 1-6.1L3.2 9.5l6.1-.9z"/>',heart:'<path fill="currentColor" stroke="none" d="M12 20s-7-4.4-7-10a4 4 0 0 1 7-2.5A4 4 0 0 1 19 10c0 5.6-7 10-7 10z"/>',pie:'<path fill="currentColor" stroke="none" d="M12 3a9 9 0 1 0 9 9h-9z"/>',
flame:'<path fill="currentColor" stroke="none" d="M12 2c1 4 5 5.5 5 10a5 5 0 0 1-10 0c0-2 1-3 2-4 0 2 1 3 2 3 0-3-1-5 1-9z"/>',bolt:'<path fill="currentColor" stroke="none" d="M13 2L4 14h7l-1 8 9-12h-7z"/>',
home:'<path d="M3 11l9-8 9 8M5 10v10h14V10"/>',tasks:'<rect x="4" y="3" width="16" height="18" rx="3"/><path d="M8.5 12l2.5 2.5 4.5-5"/>',stats:'<path d="M5 20V11M12 20V4M19 20v-6"/>',user:'<circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 3.5-6 8-6s8 2 8 6"/>',
globe:'<circle cx="12" cy="12" r="9"/><path d="M3 12h18M12 3c3 3 3 15 0 18M12 3c-3 3-3 15 0 18"/>',gear:'<circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/>',
grid:'<rect x="4" y="4" width="7" height="7" rx="1.5"/><rect x="13" y="4" width="7" height="7" rx="1.5"/><rect x="4" y="13" width="7" height="7" rx="1.5"/><rect x="13" y="13" width="7" height="7" rx="1.5"/>',cal:'<rect x="4" y="5" width="16" height="15" rx="3"/><path d="M4 10h16M9 3v4M15 3v4"/>'};
function ic(n,s){s=s||22;return '<svg viewBox="0 0 24 24" width="'+s+'" height="'+s+'" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">'+IC[n]+'</svg>'}

/* بيانات */
function p2(n){return n<10?'0'+n:''+n}
function ds(d){return d.getFullYear()+'-'+p2(d.getMonth()+1)+'-'+p2(d.getDate())}
function pd(s){var a=(s||'').split('-');return new Date(+a[0]||2026,(+a[1]||1)-1,+a[2]||1)}
function add(n){var d=new Date();d.setDate(d.getDate()+n);return ds(d)}
function addFrom(baseStr,n){var d=pd(baseStr);d.setDate(d.getDate()+n);return ds(d)}
function today(){return ds(new Date())}
function cleanSbUrl(u){return String(u||'').trim().replace(/^\[+|\]+$/g,'').replace(/\/+$/,'')}
function cleanSbKey(k){return String(k||'').trim().replace(/^\[+|\]+$/g,'')}
var S=load(),LAST_DEL=null,UNDO_T=null,PERSIST_OK=null,DRAG_ID=null;
S.trash=Array.isArray(S.trash)?S.trash:[];S.activityLog=Array.isArray(S.activityLog)?S.activityLog:[];S.notes=Array.isArray(S.notes)?S.notes:[];S.dailyChallenges=S.dailyChallenges||{};safeTrash();
if(!S.weeklyGoal)S.weeklyGoal=15;
if(!Array.isArray(S.projects)){S.projects=[{id:'study',name:TProjectName('study'),emoji:'📚',color:'#8b5cf6'},{id:'fit',name:TProjectName('fit'),emoji:'💪',color:'#22c55e'},{id:'work',name:TProjectName('work'),emoji:'💼',color:'#3b82f6'}];try{localStorage.setItem(K,JSON.stringify(S))}catch(e){}}
function TProjectName(k){var a={study:['الدراسة','Study','Études'],fit:['الرياضة','Fitness','Sport'],work:['العمل','Work','Travail']};return a[k][LI]}

function syncPlain(o){var x=JSON.parse(JSON.stringify(o||{}));delete x._syncUpdatedAt;return x}
function syncMap(list){var m={};(list||[]).forEach(function(x){if(x&&x.id!==undefined)m[String(x.id)]=JSON.stringify(syncPlain(x))});return m}
var SYNC_BASE_TASKS=syncMap(S.tasks),SYNC_BASE_PROJECTS=syncMap(S.projects),SYNC_DELETED_TASKS=S.deletedTaskIds||{},SYNC_DELETED_PROJECTS=S.deletedProjectIds||{};
function trackSyncChanges(){
 var now=Date.now(),curT=syncMap(S.tasks),curP=syncMap(S.projects),oldT=SYNC_BASE_TASKS||{},oldP=SYNC_BASE_PROJECTS||{};
 S.deletedTaskIds=S.deletedTaskIds||{};S.deletedProjectIds=S.deletedProjectIds||{};
 (S.tasks||[]).forEach(function(x){var id=String(x.id);if(curT[id]!==oldT[id])x._syncUpdatedAt=now;delete S.deletedTaskIds[id]});
 Object.keys(oldT).forEach(function(id){if(!curT[id])S.deletedTaskIds[id]=now});
 (S.projects||[]).forEach(function(x){var id=String(x.id);if(curP[id]!==oldP[id])x._syncUpdatedAt=now;delete S.deletedProjectIds[id]});
 Object.keys(oldP).forEach(function(id){if(!curP[id])S.deletedProjectIds[id]=now});
 SYNC_BASE_TASKS=syncMap(S.tasks);SYNC_BASE_PROJECTS=syncMap(S.projects);
}
function resetSyncBaseline(){SYNC_BASE_TASKS=syncMap(S.tasks);SYNC_BASE_PROJECTS=syncMap(S.projects)}
function mergeSyncRecords(localList,remoteList,localDeletes,remoteDeletes,remoteFallback,localFallback){
 var deletes={},out={},all={};
 [localDeletes||{},remoteDeletes||{}].forEach(function(src){Object.keys(src).forEach(function(id){deletes[id]=Math.max(Number(deletes[id])||0,Number(src[id])||0)})});
 function add(list,fallback){(list||[]).forEach(function(item){if(!item||item.id===undefined)return;var id=String(item.id),copy=JSON.parse(JSON.stringify(item)),ts=Number(copy._syncUpdatedAt)||fallback||0,old=all[id];if(!old||ts>=old.ts)all[id]={item:copy,ts:ts}})}
 add(remoteList,remoteFallback);add(localList,localFallback);
 Object.keys(all).forEach(function(id){if((Number(deletes[id])||0)>=all[id].ts){return}out[id]=all[id].item});
 return {items:Object.keys(out).map(function(id){return out[id]}),deletes:deletes};
}
function safeBackupData(){
 var data=JSON.parse(JSON.stringify(S));
 if(data.account){data.account={email:data.account.email||'',mode:data.account.mode||''};}
 if(data.cloud){data.cloud={url:data.cloud.url||'',key:''};}
 return data;
}
function load(){var d=null;try{d=JSON.parse(localStorage.getItem(K))}catch(e){}if(!d||!Array.isArray(d.tasks))d={tasks:[],name:'',av:'🙂',th:'dark',acc:'purple',lang:'',since:today(),flt:'all',cflt:'all',tflt:'all',seeded:false,spent:0,rewards:[],tpls:[],updatedAt:Date.now(),lastBackup:'',account:null,cloud:{url:'',key:''}};if(!d.cflt)d.cflt='all';if(!d.tflt)d.tflt='all';if(!d.acc)d.acc='purple';if(!d.spent)d.spent=0;if(!Array.isArray(d.rewards))d.rewards=[{t:'استراحة 30 دقيقة ☕',c:50},{t:'جلسة ألعاب 🎮',c:100}];if(!Array.isArray(d.tpls))d.tpls=[];if(!d.cloud)d.cloud={url:'',key:''};d.cloud.url=cleanSbUrl(d.cloud.url);d.cloud.key=cleanSbKey(d.cloud.key);return d}
function save(skipSync){trackSyncChanges();S.updatedAt=Date.now();try{localStorage.setItem(K,JSON.stringify(S))}catch(e){}if(!skipSync&&S.account&&S.account.token&&S.cloud&&S.cloud.url&&S.cloud.key)syncCloud(false)}
function seed(){if(S.seeded)return;S.seeded=true;var i=Date.now();S.tasks=[{id:i+1,order:0,title:T('sd1'),note:'',url:'',date:add(-1),time:'',lead:0,pri:'m',cat:'fit',rep:'n',days:[],done:true,doneAt:add(-1)},{id:i+2,order:1,title:T('sd2'),note:'',url:'',date:today(),time:'16:00',lead:10,pri:'h',cat:'study',rep:'n',days:[],sub:[{t:'مراجعة الدرس',d:true},{t:'حل تمرينين',d:false}],done:false},{id:i+3,order:2,title:T('sd3'),note:'',url:'',date:add(1),time:'18:00',lead:0,pri:'m',cat:'pers',rep:'d',days:[],dd:{},sub:[],done:false},{id:i+4,order:3,title:T('sd4'),note:'',url:'',date:add(3),time:'20:00',lead:0,pri:'l',cat:'study',rep:'n',days:[],sub:[],done:false}];save(true)}
function appears(t,d){if(!t.rep||t.rep==='n')return t.date===d;if(d<(t.date||'0000-00-00'))return false;var dow=pd(d).getDay();if(t.rep==='d')return true;if(t.rep==='w'){if(Array.isArray(t.days)&&t.days.length)return t.days.indexOf(dow)>-1;return dow===pd(t.date).getDay()}return t.date===d}
function appearsInRange(t,days){for(var i=0;i<days.length;i++){if(appears(t,days[i]))return true}return false}
function isDone(t,d){return (!t.rep||t.rep==='n')?!!t.done:!!(t.dd&&t.dd[d])}
function habitStreak(t){if(!t.rep||t.rep==='n')return 0;var dd=t.dd||{},n=0,c=new Date();if(!dd[ds(c)])c.setDate(c.getDate()-1);for(var i=0;i<365;i++){var k=ds(c);if(dd[k]){n++;c.setDate(c.getDate()-1)}else if(!appears(t,k)){c.setDate(c.getDate()-1)}else break}return n}
function habitWeekHtml(t){if(!t.rep||t.rep==='n')return '';var dd=t.dd||{},td=today(),h='<div class="hweek">';for(var i=6;i>=0;i--){var k=add(-i),ok=!!dd[k],lbl=pd(k).toLocaleDateString(LOC[LC[LI]],{weekday:'narrow'});h+='<i class="'+(ok?'ok':'')+(k===td?' td':'')+'" title="'+k+'">'+(ok?'✓':lbl)+'</i>'}return h+'</div>'}
function events(){var e=(S.hist||[]).slice();S.tasks.forEach(function(t){if(!t.rep||t.rep==='n'){if(t.done)e.push(t.doneAt||t.date)}else for(var k in (t.dd||{}))e.push(k)});return e}
function totalXP(){return events().length*10+fsess()*5}
function availXP(){return Math.max(0,totalXP()-(S.spent||0))}
function dayLbl(s){var n=Math.round((pd(s)-pd(today()))/864e5);if(n===0)return T('today');if(n===1)return T('tmr');if(n===-1)return T('yst');return pd(s).toLocaleDateString(LOC[LC[LI]],{weekday:'short',day:'numeric',month:'numeric'})}
function allDone(){var d=today();return S.tasks.length>0&&S.tasks.every(function(t){return isDone(t,d)})}
function todayCnt(){var d=today();return events().filter(function(e){return e===d}).length}
function popSound(){if(S.alerts===false)return;try{unlockAudio();if(!AC)return;var o=AC.createOscillator(),g=AC.createGain();o.type='sine';o.frequency.setValueAtTime(520,AC.currentTime);o.frequency.exponentialRampToValueAtTime(880,AC.currentTime+.09);g.gain.setValueAtTime(.1,AC.currentTime);g.gain.exponentialRampToValueAtTime(.001,AC.currentTime+.14);o.connect(g);g.connect(AC.destination);o.start();o.stop(AC.currentTime+.15)}catch(e){}}
function tog(id){var t=S.tasks.filter(function(x){return x.id===id})[0];if(!t)return;var d=today(),was=allDone(),c0=todayCnt(),g=S.goal||3;if(!t.rep||t.rep==='n'){t.done=!t.done;t.doneAt=t.done?d:null}else{t.dd=t.dd||{};if(t.dd[d])delete t.dd[d];else t.dd[d]=1}if(isDone(t,d)){popSound();vib(20);audit('complete',t)}else{audit('reopen',t)}save();render();
 if(!was&&allDone())party();else if(c0<g&&todayCnt()>=g)party(T('goal_ok'))}
function moveTask(id,dir){S.tasks.sort(function(a,b){return (a.order||0)-(b.order||0)});var i=S.tasks.findIndex(function(x){return x.id===id});if(i<0)return;var j=i+dir;if(j<0||j>=S.tasks.length)return;var tmp=S.tasks[i];S.tasks[i]=S.tasks[j];S.tasks[j]=tmp;S.tasks.forEach(function(x,idx){x.order=idx});save();render()}
function reorderTask(fromId,toId){if(fromId===toId)return;S.tasks.sort(function(a,b){return (a.order||0)-(b.order||0)});var fi=S.tasks.findIndex(function(x){return x.id===fromId}),ti=S.tasks.findIndex(function(x){return x.id===toId});if(fi<0||ti<0)return;var moved=S.tasks.splice(fi,1)[0];S.tasks.splice(ti,0,moved);S.tasks.forEach(function(x,idx){x.order=idx});save();render()}
function party(m){toast(m||T('party'));var E=['🎉','✨','⭐','🎊','💜'];for(var i=0;i<26;i++){var e=document.createElement('span');e.className='cfx';e.textContent=E[i%5];e.style.left=Math.random()*100+'vw';e.style.animationDelay=(Math.random()*.6)+'s';e.style.animationDuration=(1.6+Math.random()*1.2)+'s';document.body.appendChild(e);setTimeout((function(x){return function(){x.remove()}})(e),3300)}}
function quickAdd(){var raw=($('qa').value||'').trim();if(!raw)return;
 var dt=today(),tm='',pri='m',cat='gen',t=raw;
 if(/(غداً|غدا|tomorrow|demain)/i.test(t)){dt=add(1);t=t.replace(/(غداً|غدا|tomorrow|demain)/ig,'')}
 var m=t.match(/\b([01]?\d|2[0-3]):([0-5]\d)\b/);if(m){tm=p2(+m[1])+':'+m[2];t=t.replace(m[0],'')}
 if(/!(عالي|عالية|h|high|haute)/i.test(t)){pri='h';t=t.replace(/!(عالي|عالية|h|high|haute)/ig,'')}
 else if(/!(منخفض|منخفضة|l|low|basse)/i.test(t)){pri='l';t=t.replace(/!(منخفض|منخفضة|l|low|basse)/ig,'')}
 if(/#(عمل|work|travail)/i.test(t)){cat='work';t=t.replace(/#(عمل|work|travail)/ig,'')}
 else if(/#(دراسة|study|etudes)/i.test(t)){cat='study';t=t.replace(/#(دراسة|study|etudes)/ig,'')}
 else if(/#(رياضة|fit|sport)/i.test(t)){cat='fit';t=t.replace(/#(رياضة|fit|sport)/ig,'')}
 else if(/#(شخصي|pers|personal)/i.test(t)){cat='pers';t=t.replace(/#(شخصي|pers|personal)/ig,'')}
 t=t.replace(/\s+/g,' ').trim()||raw;
 S.tasks.push({id:Date.now(),order:S.tasks.length,title:t,note:'',url:'',date:dt,time:tm,lead:0,pri:pri,cat:cat,rep:'n',days:[],sub:[],done:false});
 $('qa').value='';save();vib(15);toast('✅ '+t);render()}
function startVoice(){
 var SR=window.SpeechRecognition||window.webkitSpeechRecognition;
 if(!SR){toast(T('voice_unsup'));return}
 var r=new SR(),b=$('micBtn');
 r.lang=LI===0?'ar-DZ':LI===1?'en-US':'fr-FR';
 r.onstart=function(){if(b)b.classList.add('on')};
 r.onend=function(){if(b)b.classList.remove('on')};
 r.onerror=function(){if(b)b.classList.remove('on')};
 r.onresult=function(e){var txt=e.results&&e.results[0]&&e.results[0][0]&&e.results[0][0].transcript;if(txt){$('qa').value=($('qa').value?$('qa').value+' ':'')+txt;$('qa').focus()}};
 try{r.start()}catch(e){}
}
function clrDone(){if(!confirm(T('cclr')))return;S.hist=S.hist||[];S.tasks=S.tasks.filter(function(t){if((!t.rep||t.rep==='n')&&t.done){S.hist.push(t.doneAt||t.date);return false}return true});save();render()}
function audit(action,task){S.activityLog=S.activityLog||[];S.activityLog.unshift({id:'a'+Date.now()+Math.random().toString(16).slice(2,6),action:action,title:task&&task.title?String(task.title).slice(0,120):'',taskId:task?task.id:null,at:Date.now()});if(S.activityLog.length>300)S.activityLog.length=300}
function safeTrash(){S.trash=S.trash||[];var cut=Date.now()-30*86400000;S.trash=S.trash.filter(function(x){return x&&x.task&&Number(x.deletedAt||0)>=cut})}
function softDel(id){var idx=S.tasks.findIndex(function(x){return String(x.id)===String(id)});if(idx<0)return;var task=S.tasks[idx];LAST_DEL={task:task,idx:idx};S.trash=S.trash||[];S.trash.unshift({task:JSON.parse(JSON.stringify(task)),deletedAt:Date.now(),deletedId:'d'+Date.now()+String(id)});S.tasks.splice(idx,1);audit('delete',task);safeTrash();save();render();
 $('undot').textContent=T('del_msg');$('undo').style.display='flex';clearTimeout(UNDO_T);UNDO_T=setTimeout(function(){$('undo').style.display='none';LAST_DEL=null},5000)}
function undoDel(){if(!LAST_DEL)return;var task=LAST_DEL.task;S.tasks.splice(Math.min(LAST_DEL.idx,S.tasks.length),0,task);var ix=(S.trash||[]).findIndex(function(x){return String(x.task.id)===String(task.id)});if(ix>-1)S.trash.splice(ix,1);audit('restore',task);LAST_DEL=null;clearTimeout(UNDO_T);$('undo').style.display='none';save();render()}
function restoreTrash(i){var x=(S.trash||[])[i];if(!x||!x.task)return;if(S.tasks.some(function(t){return String(t.id)===String(x.task.id)})){toast('Task already exists');return}S.tasks.push(x.task);S.trash.splice(i,1);audit('restore',x.task);save();renderProf();render()}
function purgeTrash(i){var x=(S.trash||[])[i];if(!x||!confirm(uiText('confirmPermanent')))return;S.trash.splice(i,1);audit('permanent',x.task);save();renderProf()}
function clearActivity(){if(!confirm(uiText('clearActivityConfirm')))return;S.activityLog=[];save();renderProf()}
function icsEv(o){var cl=function(x){return String(x||'').replace(/[,;\\]/g,' ')},dt=o.date.replace(/-/g,''),tm=(o.time||'09:00').replace(':','')+'00';
 var L=['BEGIN:VEVENT','UID:tp-'+o.id+'-'+Date.now()+'@taskpro','DTSTAMP:'+dt+'T'+tm,'DTSTART:'+dt+'T'+tm,'DURATION:PT30M','SUMMARY:'+cl(o.title)];
 if(o.rep==='d')L.push('RRULE:FREQ=DAILY');if(o.rep==='w')L.push('RRULE:FREQ=WEEKLY');if(o.note)L.push('DESCRIPTION:'+cl(o.note));
 L.push('BEGIN:VALARM','TRIGGER:-PT'+(o.lead||0)+'M','ACTION:DISPLAY','DESCRIPTION:'+cl(o.title),'END:VALARM','END:VEVENT');return L}
function icsDl(evs){var L=['BEGIN:VCALENDAR','VERSION:2.0','PRODID:-//TaskPro//EN'];evs.forEach(function(e){L=L.concat(e)});L.push('END:VCALENDAR');
 var a=document.createElement('a');a.href=URL.createObjectURL(new Blob([L.join('\r\n')],{type:'text/calendar'}));a.download='taskpro.ics';document.body.appendChild(a);a.click();a.remove()}
function mkICS(){icsDl([icsEv({id:ED.id||0,title:$('sT').value.trim()||T('s_new'),note:$('sN').value.trim(),date:$('sD').value||today(),time:$('sH').value,endTime:$('sEndH').value,lead:ED.lead,rep:ED.rep})])}
function calAll(){var d=today(),ev=[];S.tasks.forEach(function(t){if(isDone(t,d)&&(!t.rep||t.rep==='n'))return;var o={id:t.id,title:t.title,note:t.note,time:t.time,lead:t.lead||0,rep:t.rep,date:t.date};
 if(!t.rep||t.rep==='n'){if(t.done||t.date<d)return}else{var x=pd(t.date),n=0;while(ds(x)<d&&n<400){x.setDate(x.getDate()+(t.rep==='w'?7:1));n++}o.date=ds(x)}ev.push(icsEv(o))});if(!ev.length){toast(T('empty'));return}icsDl(ev.slice(0,80))}
function calRoutine(){icsDl([icsEv({id:'m',title:T('rt_m'),date:today(),time:S.mt||'08:00',lead:0,rep:'d'}),icsEv({id:'e',title:T('rt_e'),date:today(),time:S.et||'21:00',lead:0,rep:'d'})])}
function sorter(a,b){var d=today(),x=isDone(a,d)-isDone(b,d);if(x)return x;return (a.order||0)-(b.order||0)}
function filt(f){var d=today(),e=add(6),wkDays=[];for(var i=0;i<=6;i++)wkDays.push(add(i));var cf=S.cflt||'all',L=S.tasks.filter(function(t){
 if(cf!=='all'&&(t.cat||'gen')!==cf)return false;
 if(f==='today')return (!t.rep||t.rep==='n')?(t.date===d||(t.date<d&&!t.done)):appears(t,d);
 if(f==='week')return (!t.rep||t.rep==='n')?(t.date<=e&&(t.date>=d||!t.done)):appearsInRange(t,wkDays);
 if(f==='pri')return t.pri==='h';return true});return L.sort(sorter)}

/* واجهة */
function card(t,refDate){var d=refDate||today(),dn=isDone(t,d),ov=(!t.rep||t.rep==='n')&&!dn&&t.date<d,pc={h:'pk',m:'or',l:'bl'}[t.pri||'m'],pi={h:'star',m:'pie',l:'heart'}[t.pri||'m'],when=((!t.rep||t.rep==='n')?dayLbl(t.date):T(t.rep==='d'?'r_d':'r_w'))+(t.time?' • '+t.time:'')+(t.lead?' (-'+t.lead+'m)':'');
 var cat=t.cat||'gen',sb=t.sub||[],sd=sb.filter(function(x){return x.d}).length,sp=sb.length?Math.round(sd*100/sb.length):0;
 var su=safeUrl(t.url),urlH=su?' <a class="catpill" href="'+esc(su)+'" target="_blank" rel="noopener noreferrer" onclick="event.stopPropagation()">'+T('open_url')+'</a>':'';
 var isRep=t.rep&&t.rep!=='n',hs=isRep?habitStreak(t):0,habH=isRep?' <span class="hstreak">🔥 '+hs+'</span>':'';
 return '<div class="tk '+(dn?'dn':pc)+'" data-id="'+t.id+'" draggable="true"><button class="ck" onclick="tog('+t.id+')">'+(dn?ic('check',24):'')+'</button><div class="bd" onclick="openSheet('+t.id+')"><b>'+esc(t.title)+'</b>'+(t.note?'<em>'+esc(t.note)+'</em>':'')+'<span class="'+(ov?'ov':'')+'">'+ic('clock',14)+(ov?T('over')+' · ':'')+when+' <span class="catpill">'+T('c_'+cat)+'</span>'+(t.projectId&&S.projects?function(){var pr=S.projects.filter(function(x){return String(x.id)===String(t.projectId)})[0];return pr?' <span class="catpill">'+esc(pr.emoji||'📁')+' '+esc(pr.name)+'</span>':''}():'')+habH+(sb.length?' <span class="catpill">✓ '+sd+'/'+sb.length+'</span>':'')+urlH+'</span>'+(isRep?habitWeekHtml(t):'')+(sb.length?'<div class="subbar"><i style="width:'+sp+'%"></i></div>':'')+'</div><div class="rt"><div class="ord"><button onclick="moveTask('+t.id+',-1)">▲</button><button onclick="moveTask('+t.id+',1)">▼</button><button class="mn" onclick="openSheet('+t.id+')">'+ic('dots',18)+'</button></div><div class="bg '+(dn?'g':pc)+'">'+(dn?ic('check',14)+T('done'):ic(pi,14)+T('p_'+(t.pri||'m')))+'</div></div></div>'}
function bindSwipe(){[].forEach.call(document.querySelectorAll('.tk'),function(el){
 var sx=0,sy=0,dx=0,id=+el.dataset.id,mv=false;
 el.addEventListener('touchstart',function(e){sx=e.touches[0].clientX;sy=e.touches[0].clientY;dx=0;mv=false},{passive:true});
 el.addEventListener('touchmove',function(e){var x=e.touches[0].clientX-sx,y=e.touches[0].clientY-sy;if(!mv&&Math.abs(x)>12&&Math.abs(x)>Math.abs(y)*1.3)mv=true;if(mv){dx=x;el.style.transition='none';el.style.transform='translateX('+Math.max(-110,Math.min(110,dx))+'px)';el.style.opacity=Math.max(.4,1-Math.abs(dx)/180)}},{passive:true});
 el.addEventListener('touchend',function(){el.style.transition='';el.style.transform='';el.style.opacity='';if(mv&&dx>85)tog(id);else if(mv&&dx<-85)softDel(id)});
 el.addEventListener('dragstart',function(){DRAG_ID=id;el.classList.add('dragging')});
 el.addEventListener('dragend',function(){DRAG_ID=null;el.classList.remove('dragging')});
 el.addEventListener('dragover',function(e){e.preventDefault()});
 el.addEventListener('drop',function(e){e.preventDefault();if(DRAG_ID&&DRAG_ID!==id)reorderTask(DRAG_ID,id)});
})}
function render(){
 var d=today(),tot=S.tasks.length,cm=S.tasks.filter(function(t){return isDone(t,d)}).length,pe=tot-cm,pg=tot?Math.round(cm*100/tot):0;
 $('hq').textContent=T('q');$('hq2').textContent=LI?D.q[0]:D.q[1];
 var C=[['#6d4aff','check',tot,'s_tot','var(--tx)'],['#22c55e','check',cm,'s_done','#4ade80'],['#f59e0b','clock',pe,'s_pend','#fbbf24'],['#f43f5e','flame',pg+'%','s_prog','#ff7a94']];
 $('stats').innerHTML=C.map(function(c){return '<div class="st"><div class="ic" style="background:'+c[0]+'">'+ic(c[1],20)+'</div><b>'+c[2]+'</b><span style="color:'+c[4]+'">'+T(c[3])+'</span></div>'}).join('');
 var F=[['all','grid','f_all'],['today','cal','f_today'],['week','stats','f_week'],['pri','star','f_pri']];
 $('chips').innerHTML=F.map(function(f){return '<button class="chip '+(S.flt===f[0]?'on':'')+'" onclick="S.flt=\''+f[0]+'\';save(true);render()">'+ic(f[1],14)+T(f[2])+'</button>'}).join('');
 $('cchips').innerHTML=['all'].concat(CATS).map(function(c){return '<button class="chip '+((S.cflt||'all')===c?'on':'')+'" onclick="S.cflt=\''+c+'\';save(true);render()">'+T('c_'+c)+'</button>'}).join('');
 var L=filt(S.flt).filter(function(t){return ACTIVE_PROJECT==='all'||String(t.projectId||'')===String(ACTIVE_PROJECT)});$('list').innerHTML=L.length?L.map(function(t){return card(t,d)}).join(''):'<div class="empty">'+T('empty')+'</div>';
 renderCal();renderTasks();renderStats();renderProf();updateSyncUI();bindSwipe();
}

/* التقويم المتطور */
var CAL_MODE='month',CAL_CUR=new Date(new Date().getFullYear(),new Date().getMonth(),1),CAL_SEL=today();
function setCalMode(m){CAL_MODE=m;renderCal()}
function shiftCal(d){
 if(CAL_MODE==='day'){CAL_SEL=addFrom(CAL_SEL,d);var dt=pd(CAL_SEL);CAL_CUR=new Date(dt.getFullYear(),dt.getMonth(),1)}
 else if(CAL_MODE==='week'){CAL_SEL=addFrom(CAL_SEL,d*7);var dt2=pd(CAL_SEL);CAL_CUR=new Date(dt2.getFullYear(),dt2.getMonth(),1)}
 else{CAL_CUR=new Date(CAL_CUR.getFullYear(),CAL_CUR.getMonth()+d,1)}
 renderCal()
}

function shiftDayPlan(n){CAL_SEL=addFrom(CAL_SEL,n);var dt=pd(CAL_SEL);CAL_CUR=new Date(dt.getFullYear(),dt.getMonth(),1);renderCal()}
function addAtTime(time){openSheet();setTimeout(function(){if($('sD'))$('sD').value=CAL_SEL;if($('sH'))$('sH').value=time;var a=time.split(':').map(Number),m=a[0]*60+a[1]+60;if($('sEndH'))$('sEndH').value=p2(Math.floor(m/60)%24)+':'+p2(m%60);},80)}
function renderDailyPlanner(){
 var host=$('dailyPlanner');if(!host)return;
 var date=CAL_SEL||today(),dt=pd(date);
 $('planDate').textContent=dt.toLocaleDateString(LOC[LC[LI]],{weekday:'long',day:'numeric',month:'long'});
 var tasks=S.tasks.filter(function(t){return appears(t,date)&&t.time&&!isDone(t,date)}).sort(function(a,b){return a.time.localeCompare(b.time)});
 $('planSummary').textContent=tasks.length+' '+T('project_tasks');
 var html='';
 for(var h=6;h<=23;h++){
  var key=p2(h)+':00',items=tasks.filter(function(t){return Number(t.time.split(':')[0])===h});
  html+='<div class="plan-hour"><div class="plan-time">'+key+'</div><div class="plan-slot">'+(items.length?items.map(function(t){
   var pr=(S.projects||[]).filter(function(p){return String(p.id)===String(t.projectId||'')})[0],end=t.endTime||'';
   return '<button class="plan-task" onclick="openSheet('+Number(t.id)+')"><b>'+esc(t.title)+'</b><small>'+esc(t.time)+(end?' – '+esc(end):'')+(pr?' · '+esc(pr.emoji||'📁')+' '+esc(pr.name):'')+'</small></button>';
  }).join(''):'<button class="plan-add" onclick="addAtTime(\''+key+'\')">＋</button>')+'</div></div>';
 }
 var uns= S.tasks.filter(function(t){return appears(t,date)&&!t.time&&!isDone(t,date)});
 if(uns.length)html+='<div class="plan-uns"><b>بدون توقيت / Unscheduled</b>'+uns.map(function(t){return '<button onclick="openSheet('+Number(t.id)+')">'+esc(t.title)+'</button>'}).join('')+'</div>';
 host.innerHTML=html;
}
function renderCal(){
 renderDailyPlanner();
 $('calModes').innerHTML=[['day','cal_m_day'],['week','cal_m_week'],['month','cal_m_month']].map(function(m){return '<button class="'+(CAL_MODE===m[0]?'on':'')+'" onclick="setCalMode(\''+m[0]+'\')">'+T(m[1])+'</button>'}).join('');
 var selDt=pd(CAL_SEL),body='';
 if(CAL_MODE==='day'){
  $('calTitle').textContent=selDt.toLocaleDateString(LOC[LC[LI]],{weekday:'long',day:'numeric',month:'long',year:'numeric'});
  var dtList=S.tasks.filter(function(t){return appears(t,CAL_SEL)});
  var dnCnt=dtList.filter(function(t){return isDone(t,CAL_SEL)}).length;
  body='<div class="lbl" style="text-align:center;margin:4px 0 0">'+dnCnt+' / '+dtList.length+' '+T('s_done')+'</div>';
 }else if(CAL_MODE==='week'){
  var startKey=addFrom(CAL_SEL,-selDt.getDay()),endKey=addFrom(startKey,6);
  $('calTitle').textContent=startKey+' → '+endKey;
  var rows='';
  for(var i=0;i<7;i++){
   var k=addFrom(startKey,i),arr=S.tasks.filter(function(t){return appears(t,k)}),dn=arr.filter(function(t){return isDone(t,k)}).length;
   var lbl=pd(k).toLocaleDateString(LOC[LC[LI]],{weekday:'short',day:'numeric',month:'short'});
   rows+='<div class="wk-row'+(k===CAL_SEL?' sel':'')+'" onclick="CAL_SEL=\''+k+'\';renderCal()"><b>'+lbl+'</b><span class="lbl" style="margin:0">'+dn+'/'+arr.length+'</span></div>';
  }
  body=rows;
 }else{
  var y=CAL_CUR.getFullYear(),m=CAL_CUR.getMonth();
  $('calTitle').textContent=CAL_CUR.toLocaleDateString(LOC[LC[LI]],{month:'long',year:'numeric'});
  var firstDow=new Date(y,m,1).getDay(),daysInMonth=new Date(y,m+1,0).getDate();
  var dows=[];for(var k=0;k<7;k++)dows.push(new Date(2026,11,20+k).toLocaleDateString(LOC[LC[LI]],{weekday:'short'}));
  var h='<div class="cal-g">'+dows.map(function(x){return '<div class="cal-dow">'+x+'</div>'}).join('');
  for(var b=0;b<firstDow;b++)h+='<div class="cal-d out"></div>';
  for(var day=1;day<=daysInMonth;day++){
   var key=y+'-'+p2(m+1)+'-'+p2(day);
   var has=S.tasks.some(function(t){return appears(t,key)});
   var cls='cal-d'+(key===today()?' tod':'')+(key===CAL_SEL?' sel':'');
   h+='<div class="'+cls+'" onclick="CAL_SEL=\''+key+'\';renderCal()">'+day+(has?'<span class="cal-dot"></span>':'')+'</div>';
  }
  body=h+'</div>';
 }
 $('calBody').innerHTML=body;
 $('calSelHdr').textContent=T('cal_hdr')+CAL_SEL;
 var list=S.tasks.filter(function(t){return appears(t,CAL_SEL)}).sort(sorter);
 $('calList').innerHTML=list.length?list.map(function(t){return card(t,CAL_SEL)}).join(''):'<div class="empty">'+T('cal_empty')+'</div>';
 bindSwipe();
}
function renderTasks(){
 var tf=S.tflt||'all';
 $('tchips').innerHTML=['all','pend','done','time','url'].map(function(k){return '<button class="chip '+(tf===k?'on':'')+'" onclick="S.tflt=\''+k+'\';save(true);renderTasks()">'+T('tf_'+k)+'</button>'}).join('');
 var d=today(),q=($('tq').value||'').trim().toLowerCase(),L=S.tasks.filter(function(t){
  if(ACTIVE_PROJECT!=='all'&&String(t.projectId||'')!==String(ACTIVE_PROJECT))return false;
  if(q&&(t.title+' '+(t.note||'')).toLowerCase().indexOf(q)<0)return false;
  if(tf==='pend'&&isDone(t,d))return false;
  if(tf==='done'&&!isDone(t,d))return false;
  if(tf==='time'&&!t.time)return false;
  if(tf==='url'&&!safeUrl(t.url))return false;
  return true;
 }).sort(sorter),G=[['g_over',[]],['g_today',[]],['g_up',[]],['g_done',[]]];
 L.forEach(function(t){if(isDone(t,d))G[3][1].push(t);else if((!t.rep||t.rep==='n')&&t.date<d)G[0][1].push(t);else if((!t.rep||t.rep==='n')&&t.date>d)G[2][1].push(t);else if(t.rep&&t.rep!=='n'&&!appears(t,d))G[2][1].push(t);else G[1][1].push(t)});
 var h=G.map(function(g){return g[1].length?'<h2>'+T(g[0])+' · '+g[1].length+'</h2>'+g[1].map(function(t){return card(t,d)}).join(''):''}).join('');$('tl').innerHTML=(h||'<div class="empty">'+T('empty')+'</div>')+(G[3][1].some(function(t){return !t.rep||t.rep==='n'})?'<button class="btn s" onclick="clrDone()">'+T('clr')+'</button>':'')}
var TASK_VIEW='list';
function setTaskView(v){TASK_VIEW=v==='kanban'?'kanban':'list';renderTasks()}
function setKanbanStatus(id,status){var t=S.tasks.filter(function(x){return String(x.id)===String(id)})[0];if(!t)return;var done=isDone(t,today());if(status==='done'&&!done)tog(t.id);else if(status!=='done'&&done)tog(t.id);t.kanbanStatus=status==='done'?'done':status;audit('edit',t);save();renderTasks()}
function renderKanban(){var host=$('kanbanBoard');if(!host)return;var d=today(),q=($('tq').value||'').trim().toLowerCase(),tf=S.tflt||'all',items=S.tasks.filter(function(t){if(ACTIVE_PROJECT!=='all'&&String(t.projectId||'')!==String(ACTIVE_PROJECT))return false;if(q&&(t.title+' '+(t.note||'')).toLowerCase().indexOf(q)<0)return false;if(tf==='pend'&&isDone(t,d))return false;if(tf==='done'&&!isDone(t,d))return false;if(tf==='time'&&!t.time)return false;if(tf==='url'&&!safeUrl(t.url))return false;return true});
 var cols=[['todo','kb_wait'],['doing','kb_doing'],['done','kb_done']];host.innerHTML='<div class="kanban">'+cols.map(function(col){var arr=items.filter(function(t){return isDone(t,d)?col[0]==='done':(t.kanbanStatus==='doing'?'doing':'todo')===col[0]});return '<div class="kb-col"><h3><span>'+smartText(col[1])+'</span><span>'+arr.length+'</span></h3>'+(arr.length?arr.map(function(t){var pr=(S.projects||[]).filter(function(p){return String(p.id)===String(t.projectId||'')})[0];return '<div class="kb-item"><b>'+esc(t.title)+'</b><small>'+(t.date?esc(t.date):'')+(pr?' · '+esc(pr.emoji||'📁')+' '+esc(pr.name):'')+'</small><select aria-label="'+smartText('kb_move')+'" onchange="setKanbanStatus('+Number(t.id)+',this.value)"><option value="todo" '+(col[0]==='todo'?'selected':'')+'>'+smartText('kb_wait')+'</option><option value="doing" '+(col[0]==='doing'?'selected':'')+'>'+smartText('kb_doing')+'</option><option value="done" '+(col[0]==='done'?'selected':'')+'>'+smartText('kb_done')+'</option></select><button class="chip" style="margin-top:5px;width:100%;justify-content:center" onclick="openSheet('+Number(t.id)+')">✎</button></div>'}).join(''):'<div class="empty" style="padding:12px 2px;font-size:11px">'+smartText('kb_empty')+'</div>')+'</div>'}).join('')+'</div>';
}
var _renderTasksBase=renderTasks;renderTasks=function(){_renderTasksBase();var list=$('tl'),board=$('kanbanBoard'),lb=$('listViewBtn'),kb=$('kanbanViewBtn');if(list)list.style.display=TASK_VIEW==='list'?'block':'none';if(board)board.style.display=TASK_VIEW==='kanban'?'block':'none';if(lb)lb.classList.toggle('on',TASK_VIEW==='list');if(kb)kb.classList.toggle('on',TASK_VIEW==='kanban');if(lb)lb.innerHTML='☷ '+smartText('view_list');if(kb)kb.innerHTML='▦ '+smartText('view_board');if(TASK_VIEW==='kanban')renderKanban()};
function openReview(){var d=today(),L=S.tasks.filter(function(t){return !isDone(t,d)&&((!t.rep||t.rep==='n')?t.date<=d:appears(t,d))});
 $('sheet').innerHTML='<h3>'+T('rev_t')+'</h3>'+(L.length?L.map(function(t){return '<div class="rew"><b>'+esc(t.title)+'</b>'+((!t.rep||t.rep==='n')?'<button onclick="mvTmr('+t.id+')">'+T('mv_tmr')+'</button>':'')+'<button class="x" onclick="softDel('+t.id+');openReview()">✕</button></div>'}).join(''):'<div class="empty">'+T('rev_empty')+'</div>')+'<button class="btn s" onclick="closeSheet()">'+T('cancel')+'</button>';
 $('ov').style.display='flex'}
function mvTmr(id){var t=S.tasks.filter(function(x){return x.id===id})[0];if(t){t.date=add(1);save();render();openReview()}}
function openOverdueSheet(){
 var d=today(),L=S.tasks.filter(function(t){return (!t.rep||t.rep==='n')&&!t.done&&t.date<d});
 if(!L.length){closeSheet();return}
 $('sheet').innerHTML='<h3>⚠️ '+T('ov_n').replace('{n}',L.length)+'</h3>'+
 '<div class="seg"><button onclick="rescueAll(0)">'+T('ov_all')+'</button><button onclick="rescueAll(3)">'+T('ov_spr')+'</button></div>'+
 L.map(function(t){return '<div class="rew"><b>'+esc(t.title)+'</b><button onclick="mvTaskDate('+t.id+',0)">'+T('today')+'</button><button onclick="mvTaskDate('+t.id+',1)">'+T('mv_tmr')+'</button></div>'}).join('')+
 '<button class="btn s" onclick="closeSheet()">'+T('cancel')+'</button>';
 $('ov').style.display='flex';
}
function mvTaskDate(id,off){var t=S.tasks.filter(function(x){return x.id===id})[0];if(t){t.date=add(off);save();render();openOverdueSheet()}}
function rescueAll(spreadDays){
 var d=today(),idx=0;
 S.tasks.forEach(function(t){if((!t.rep||t.rep==='n')&&!t.done&&t.date<d){t.date=spreadDays?add(idx%spreadDays):d;idx++}});
 save();closeSheet();render();
}
function streak(ev){var set={};ev.forEach(function(e){set[e]=1});var n=0,c=new Date();if(!set[ds(c)])c.setDate(c.getDate()-1);while(set[ds(c)]){n++;c.setDate(c.getDate()-1)}return n}
function shareProg(){var d=today(),tot=S.tasks.length,cm=S.tasks.filter(function(t){return isDone(t,d)}).length,pg=tot?Math.round(cm*100/tot):0,ev=events(),lv=Math.floor(totalXP()/100)+1;
 var txt=T('share_txt').replace('{d}',cm).replace('{t}',tot).replace('{p}',pg).replace('{s}',streak(ev)).replace('{l}',lv);
 if(navigator.share)navigator.share({text:txt}).catch(function(){});else if(navigator.clipboard)navigator.clipboard.writeText(txt).then(function(){toast(T('copied'))})}
function shareProgImg(){
 var d=today(),tot=S.tasks.length,cm=S.tasks.filter(function(t){return isDone(t,d)}).length,pg=tot?Math.round(cm*100/tot):0,ev=events(),sk=streak(ev),lv=Math.floor(totalXP()/100)+1,rk=rankName(lv),nm=S.name||T('pr_user');
 var cv=document.createElement('canvas');cv.width=1080;cv.height=1080;var x=cv.getContext('2d');
 var bg=x.createLinearGradient(0,0,1080,1080);bg.addColorStop(0,'#170f3d');bg.addColorStop(.55,'#2a1a66');bg.addColorStop(1,'#5b3df5');
 x.fillStyle=bg;x.fillRect(0,0,1080,1080);
 x.fillStyle='rgba(255,255,255,0.06)';x.beginPath();x.roundRect(70,70,940,940,60);x.fill();
 x.strokeStyle='rgba(255,255,255,0.16)';x.lineWidth=3;x.stroke();
 x.textAlign='center';x.fillStyle='#fff';x.font='800 68px -apple-system,Arial';x.fillText('TaskPro',540,175);
 x.fillStyle='#aba8cd';x.font='600 34px -apple-system,Arial';x.fillText(nm+' • '+d,540,235);
 var cx=540,cy=480,r=170;
 x.strokeStyle='rgba(255,255,255,0.12)';x.lineWidth=34;x.beginPath();x.arc(cx,cy,r,0,Math.PI*2);x.stroke();
 var rg=x.createLinearGradient(cx-r,cy,cx+r,cy);rg.addColorStop(0,'#8b5cf6');rg.addColorStop(1,'#06b6d4');
 x.strokeStyle=rg;x.lineCap='round';x.beginPath();x.arc(cx,cy,r,-Math.PI/2,-Math.PI/2+Math.PI*2*(pg/100));x.stroke();
 x.fillStyle='#fff';x.font='800 96px -apple-system,Arial';x.fillText(pg+'%',cx,cy+28);
 x.fillStyle='#aba8cd';x.font='600 30px -apple-system,Arial';x.fillText(cm+' / '+tot+' '+T('s_done'),cx,cy+86);
 var cards=[[sk+' 🔥',T('st_streak')],[T('pr_lvl')+' '+lv,rk]];
 cards.forEach(function(c,i){var bx=140+i*420,by=740;x.fillStyle='rgba(255,255,255,0.08)';x.beginPath();x.roundRect(bx,by,380,150,32);x.fill();x.fillStyle='#fff';x.font='800 48px -apple-system,Arial';x.fillText(c[0],bx+190,by+74);x.fillStyle='#fbbf24';x.font='600 28px -apple-system,Arial';x.fillText(c[1],bx+190,by+120)});
 x.fillStyle='rgba(255,255,255,0.55)';x.font='600 26px -apple-system,Arial';x.fillText(T('tag'),540,955);
 cv.toBlob(function(blob){
  if(!blob){toast(T('bad'));return}
  var file=new File([blob],'taskpro-progress.png',{type:'image/png'});
  if(navigator.canShare&&navigator.canShare({files:[file]})){navigator.share({files:[file],title:'TaskPro'}).catch(function(){})}
  else{var a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='taskpro-progress.png';document.body.appendChild(a);a.click();a.remove();toast(T('copied'))}
 },'image/png');
}
function weekStats(offsetWeeks){
 var base=offsetWeeks*7,done=0,total=0,focusMin=0;
 for(var i=0;i<7;i++){
  var d=add(base-i),arr=S.tasks.filter(function(t){return appears(t,d)});
  total+=arr.length;done+=arr.filter(function(t){return isDone(t,d)}).length;
  var f=(S.focus&&S.focus[d])||{};focusMin+=(f.m||0);
 }
 return {done:done,total:total,pct:total?Math.round(done*100/total):0,focusMin:focusMin};
}
function topCategory(){
 var map={};S.tasks.forEach(function(t){var c=t.cat||'gen';map[c]=(map[c]||0)+(isDone(t,today())?1:0.5)});
 var best='gen',mx=-1;for(var k in map){if(map[k]>mx){mx=map[k];best=k}}return T('c_'+best);
}
function renderStats(){
 var d=today(),ev=events(),tot=S.tasks.length,cm=S.tasks.filter(function(t){return isDone(t,d)}).length,pg=tot?Math.round(cm*100/tot):0,cnt={};ev.forEach(function(e){cnt[e]=(cnt[e]||0)+1});
 var best=0;for(var k in cnt)best=Math.max(best,cnt[k]);var days=[],mx=1;for(var i=6;i>=0;i--){var x=add(-i);days.push([x,cnt[x]||0]);mx=Math.max(mx,cnt[x]||0)}
 var hm=[];for(var j=34;j>=0;j--){var dx=add(-j),c=cnt[dx]||0,lv=c>=5?'l4':c>=3?'l3':c>=2?'l2':c>=1?'l1':'';hm.push('<i class="'+lv+'" title="'+dx+': '+c+'"></i>')}
 var pc={h:0,m:0,l:0};S.tasks.forEach(function(t){pc[t.pri||'m']++});var a=tot?pc.h*100/tot:0,b=a+(tot?pc.m*100/tot:0);
 var w0=weekStats(0),w1=weekStats(-1),diffPct=w0.pct-w1.pct;
 $('sv').innerHTML='<div class="card"><div class="ring" style="background:conic-gradient(var(--pu) 0 '+pg+'%,var(--in) '+pg+'% 100%)"><div>'+pg+'%</div></div><div style="text-align:center;color:var(--mu);font-size:13px">'+T('s_prog')+'</div><button class="btn" style="margin-top:12px" onclick="shareProgImg()">'+T('share_img')+'</button><button class="btn s" onclick="shareProg()">'+T('share_btn')+'</button></div>'+
 '<h2>'+T('st_cmp')+'</h2><div class="card"><div class="two" style="margin-bottom:8px"><div class="card"><b>'+w0.pct+'%</b><span>'+T('st_wk_rate')+' ('+w0.done+'/'+w0.total+')</span></div><div class="card"><b>'+w1.pct+'%</b><span>'+T('st_prev_wk')+' ('+w1.done+'/'+w1.total+')</span></div></div>'+
 '<div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:6px"><span class="cmp-pill '+(diffPct>=0?'up':'dn')+'">'+(diffPct>=0?'▲ +':'▼ ')+diffPct+'%</span><span class="lbl" style="margin:0">'+T('st_top_cat')+': <b>'+topCategory()+'</b></span></div></div>'+
 '<div class="two"><div class="card"><b>'+streak(ev)+' 🔥</b><span>'+T('st_streak')+'</span></div><div class="card"><b>'+best+'</b><span>'+T('st_best')+'</span></div></div>'+
 '<h2>'+T('st_hmap')+'</h2><div class="card"><div class="hmap">'+hm.join('')+'</div></div>'+
 '<h2>'+T('st_week')+'</h2><div class="card"><div class="bars">'+days.map(function(x){return '<div><b>'+(x[1]||'')+'</b><i style="height:'+Math.round(x[1]*85/mx)+'%"></i>'+pd(x[0]).toLocaleDateString(LOC[LC[LI]],{weekday:'short'})+'</div>'}).join('')+'</div></div>'+
 '<h2>'+T('st_pri')+'</h2><div class="card">'+(tot?'<div class="ring" style="width:110px;height:110px;background:conic-gradient(var(--pk) 0 '+a+'%,var(--or) '+a+'% '+b+'%,var(--bl) '+b+'% 100%)"><div style="width:76px;height:76px;font-size:20px">'+tot+'</div></div>':'')+
 [['pk','h'],['or','m'],['bl','l']].map(function(p){return '<div class="leg"><i style="background:var(--'+p[0]+')"></i>'+T('p_'+p[1])+' · '+pc[p[1]]+'</div>'}).join('')+'</div>'}
function fsess(){var n=0,f=S.focus||{};for(var k in f)n+=f[k].s;return n}
function weekCard(){var ev=events(),cnt=0,prv=0,fm=0,i;for(i=0;i<7;i++){cnt+=ev.filter(function(e){return e===add(-i)}).length;var f=(S.focus||{})[add(-i)];if(f)fm+=f.m}for(i=7;i<14;i++)prv+=ev.filter(function(e){return e===add(-i)}).length;
 var od=S.tasks.filter(function(t){return (!t.rep||t.rep==='n')&&!t.done&&t.date<today()}).length,tip=od?'tip1':streak(ev)>=3?'tip3':'tip2',df=cnt-prv;
 return '<h2>'+T('wk')+'</h2><div class="card"><div class="two" style="margin-bottom:10px"><div class="card"><b>'+cnt+'</b><span>'+T('wk_c')+'</span></div><div class="card"><b>'+fm+'</b><span>'+T('wk_f')+'</span></div></div><div class="lbl">'+(df>=0?'▲ +':'▼ ')+df+' '+T('wk_vs')+'</div><p style="margin:8px 0 0">💡 '+T(tip)+'</p></div>'}
var _rs=renderStats;renderStats=function(){_rs();$('sv').insertAdjacentHTML('beforeend',weekCard())};
function smartText(k){var x={dash:['لوحة التحكم الذكية','Smart Dashboard','Tableau de bord intelligent'],dash_sub:['نظرة سريعة على إنتاجيتك','A quick look at your productivity','Aperçu rapide de votre productivité'],m_over:['المهام المتأخرة','Overdue tasks','Tâches en retard'],m_today:['المتبقية اليوم','Due today','À faire aujourd’hui'],m_week:['إنجازات هذا الأسبوع','Completed this week','Terminées cette semaine'],m_focus:['دقائق التركيز هذا الأسبوع','Focus minutes this week','Minutes de concentration cette semaine'],smart_tip:['اقتراح لك','Your next suggestion','Suggestion pour vous'],tip_over:['ابدأ بمهمة متأخرة ثم قسّمها إلى خطوات صغيرة.','Start with an overdue task and break it into small steps.','Commence par une tâche en retard et divise-la en petites étapes.'],tip_today:['ابدأ بأعلى مهمة أولوية مستحقة اليوم.','Start with the highest-priority task due today.','Commence par la tâche prioritaire due aujourd’hui.'],tip_clear:['أحسنت! لا توجد مهام عاجلة. استغل الوقت في هدفك الأسبوعي.','Great! Nothing urgent. Use the time toward your weekly goal.','Bravo ! Rien d’urgent. Avance vers ton objectif hebdomadaire.'],week_goal:['الهدف الأسبوعي','Weekly goal','Objectif hebdomadaire'],week_target:['عدد المهام المطلوب إكمالها هذا الأسبوع','Tasks to complete this week','Tâches à terminer cette semaine'],week_save:['حفظ الهدف','Save goal','Enregistrer'],week_left:['المتبقي لتحقيق الهدف','Left to reach your goal','Restantes pour atteindre l’objectif'],kb_wait:['قيد الانتظار','To do','À faire'],kb_doing:['قيد التنفيذ','In progress','En cours'],kb_done:['مكتملة','Completed','Terminées'],kb_move:['غيّر الحالة','Change status','Changer le statut'],kb_empty:['لا توجد مهام','No tasks','Aucune tâche'],view_list:['القائمة','List','Liste'],view_board:['لوحة Kanban','Kanban board','Tableau Kanban'],goal_saved:['تم حفظ الهدف الأسبوعي','Weekly goal saved','Objectif hebdomadaire enregistré']};return (x[k]||[k,k,k])[LI]}
function mondayOf(dateStr){var d=pd(dateStr),dow=(d.getDay()+6)%7;d.setDate(d.getDate()-dow);return ds(d)}
function weeklyDoneCount(){var start=mondayOf(today());return events().filter(function(e){return e>=start&&e<=today()}).length}
function smartDashHtml(){
 var d=today(),over=S.tasks.filter(function(t){return (!t.rep||t.rep==='n')&&!isDone(t,d)&&t.date<d}).length;
 var due=S.tasks.filter(function(t){return appears(t,d)&&!isDone(t,d)}).length;
 var done=weeklyDoneCount(),fm=0,st=mondayOf(d);for(var k in (S.focus||{})){if(k>=st&&k<=d)fm+=(S.focus[k].m||0)}
 var goal=Math.max(1,Number(S.weeklyGoal)||15),pct=Math.min(100,Math.round(done*100/goal));
 var urgent=S.tasks.filter(function(t){return !isDone(t,d)&&((!t.rep||t.rep==='n')?t.date<=d:appears(t,d))}).sort(function(a,b){var r={h:0,m:1,l:2};return (r[a.pri||'m']-r[b.pri||'m'])||sorter(a,b)})[0];
 var tip=over?smartText('tip_over'):urgent?smartText('tip_today'):smartText('tip_clear');
 return '<h2>'+smartText('dash')+'</h2><div class="lbl">'+smartText('dash_sub')+'</div><div class="smart-grid"><div class="smart-metric"><b>'+over+'</b><span>⚠️ '+smartText('m_over')+'</span></div><div class="smart-metric"><b>'+due+'</b><span>📌 '+smartText('m_today')+'</span></div><div class="smart-metric"><b>'+done+'</b><span>✅ '+smartText('m_week')+'</span></div><div class="smart-metric"><b>'+fm+'</b><span>⏱️ '+smartText('m_focus')+'</span></div></div>'+
 '<div class="smart-tip"><b>💡 '+smartText('smart_tip')+'</b><br>'+tip+(urgent?'<br><button class="chip" style="margin-top:8px" onclick="openSheet('+Number(urgent.id)+')">'+esc(urgent.title)+'</button>':'')+'</div>'+
 '<h2>'+smartText('week_goal')+'</h2><div class="card"><div style="display:flex;justify-content:space-between;gap:8px"><b>'+done+' / '+goal+'</b><span class="lbl">'+pct+'%</span></div><div class="smart-progress"><i style="width:'+pct+'%"></i></div><div class="lbl">'+Math.max(0,goal-done)+' '+smartText('week_left')+'</div><div class="week-goal-form"><input id="weeklyGoalInput" type="number" min="1" max="500" value="'+goal+'" inputmode="numeric"><button onclick="saveWeeklyGoal()">'+smartText('week_save')+'</button></div></div>';
}
function saveWeeklyGoal(){var n=Math.floor(Number($('weeklyGoalInput').value));if(!Number.isFinite(n)||n<1||n>500){toast('1–500');return}S.weeklyGoal=n;S.weeklyGoalUpdatedAt=Date.now();save();renderStats();toast(smartText('goal_saved'))}
var _rsSmart=renderStats;renderStats=function(){_rsSmart();$('sv').insertAdjacentHTML('afterbegin',smartDashHtml())};

var AVS=['🙂','😎','🦁','🚀','🌟','🎯'];
function rankName(lv){return T(lv>=10?'rk5':lv>=7?'rk4':lv>=4?'rk3':lv>=2?'rk2':'rk1')}
function addRew(){var t=($('rn').value||'').trim(),c=parseInt($('rc').value,10)||50;if(!t)return;S.rewards.push({t:t,c:c});save();renderProf()}
function buyRew(i){var r=S.rewards[i];if(!r)return;if(availXP()<r.c){toast(T('rew_no'));return}S.spent=(S.spent||0)+r.c;save();party(T('rew_ok'));renderProf()}
function delRew(i){S.rewards.splice(i,1);save();renderProf()}
function uiText(k){var a={trashTitle:['سلة المحذوفات','Recycle bin','Corbeille'],trashEmpty:['سلة المحذوفات فارغة','Trash is empty','Corbeille vide'],restore:['استرجاع','Restore','Restaurer'],permanent:['حذف نهائي','Delete forever','Supprimer définitivement'],deletedOn:['حُذفت','Deleted','Supprimée'],daysLeft:['يوم متبقٍ','days left','jours restants'],activityTitle:['سجل التعديلات','Activity log','Historique'],activityEmpty:['لا توجد تعديلات بعد','No activity yet','Aucune activité'],clearActivity:['مسح السجل','Clear log','Effacer'],confirmPermanent:['حذف المهمة نهائياً؟ لا يمكن التراجع.','Delete this task forever? This cannot be undone.','Supprimer définitivement ? Action irréversible.'],clearActivityConfirm:['مسح سجل التعديلات؟','Clear the activity log?','Effacer l’historique ?'],create:['أُنشئت مهمة','Task created','Tâche créée'],edit:['عُدّلت مهمة','Task edited','Tâche modifiée'],complete:['اكتملت مهمة','Task completed','Tâche terminée'],reopen:['أُعيد فتح مهمة','Task reopened','Tâche rouverte'],delete:['نُقلت إلى المحذوفات','Moved to trash','Déplacée vers la corbeille'],restoreEvent:['تم استرجاع المهمة','Task restored','Tâche restaurée'],permanentEvent:['حُذفت نهائياً','Permanently deleted','Supprimée définitivement'],other:['تحديث','Updated','Mise à jour']};return (a[k]||[k,k,k])[LI]||k}
function renderTrashHtml(){safeTrash();var rows=(S.trash||[]).map(function(x,i){var days=Math.max(0,30-Math.floor((Date.now()-x.deletedAt)/86400000));return '<div class="trash-row"><div class="grow"><b>'+esc(x.task.title||'Untitled')+'</b><small>'+uiText('deletedOn')+' '+new Date(x.deletedAt).toLocaleDateString()+' · '+days+' '+uiText('daysLeft')+'</small></div><button onclick="restoreTrash('+i+')">↩ '+uiText('restore')+'</button><button onclick="purgeTrash('+i+')">✕</button></div>'}).join('');return '<h2 id="trashPanel">🗑️ '+uiText('trashTitle')+' ('+(S.trash||[]).length+')</h2><div class="card">'+(rows||'<div class="lbl">'+uiText('trashEmpty')+'</div>')+'</div>'}
function renderActivityHtml(){var rows=(S.activityLog||[]).slice(0,60).map(function(x){var labels={create:'create',edit:'edit',complete:'complete',reopen:'reopen',delete:'delete',restore:'restoreEvent',permanent:'permanentEvent'};var icons={create:'＋',edit:'✎',complete:'✓',reopen:'↻',delete:'🗑️',restore:'↩',permanent:'✕'};return '<div class="activity-row"><span class="ico">'+(icons[x.action]||'•')+'</span><div class="grow"><b>'+uiText(labels[x.action]||'other')+'</b>'+(x.title?'<small>'+esc(x.title)+'</small>':'')+'<small>'+new Date(x.at).toLocaleString()+'</small></div></div>'}).join('');return '<h2>🕘 '+uiText('activityTitle')+'</h2><div class="card">'+(rows||'<div class="lbl">'+uiText('activityEmpty')+'</div>')+'<button class="btn s" onclick="clearActivity()">'+uiText('clearActivity')+'</button></div>'}
function renderProf(){
 var ev=events(),xp=totalXP(),axp=availXP(),lv=Math.floor(xp/100)+1,nx=100-xp%100,sk=streak(ev),nm=S.name||'';
 var cloudOn=!!(S.account&&S.account.token&&S.cloud&&S.cloud.url&&S.cloud.key);
 var accTxt=S.account?T('acc_on').replace('{e}',esc(S.account.email)).replace('{m}',cloudOn?'Cloud':'Local'):T('acc_off');
 var syncBtnTxt=SYNC_BUSY?'<span class="spin">⏳</span> '+T('acc_syncing'):T('acc_sync');
 $('pv').innerHTML='<div class="av">'+S.av+'</div><div class="avs">'+AVS.map(function(a){return '<button class="'+(a===S.av?'on':'')+'" onclick="S.av=\''+a+'\';save();renderProf()">'+a+'</button>'}).join('')+'</div>'+
 '<div class="lbl">'+T('pr_name')+'</div><input id="pn" maxlength="20" value="'+esc(nm)+'" placeholder="'+T('pr_user')+'" oninput="S.name=this.value;save(true)">'+
 '<div class="card"><div style="display:flex;justify-content:space-between"><b>'+T('pr_lvl')+' '+lv+' • '+rankName(lv)+'</b><span class="lbl">'+axp+' / '+xp+' XP</span></div><div class="xp"><i style="width:'+(xp%100)+'%"></i></div><span class="lbl">'+nx+' XP '+T('pr_next')+'</span></div>'+
 '<h2>'+T('acc_t')+'</h2><div class="card"><div class="lbl" id="accSt">'+accTxt+'</div>'+
 '<input id="accEmail" type="email" placeholder="Email" value="'+esc((S.account&&S.account.email)||'')+'">'+
 '<input id="accPass" type="password" placeholder="Password">'+
 '<div class="seg"><button onclick="authAction(\'login\')">'+T('acc_in')+'</button><button onclick="authAction(\'signup\')">'+T('acc_up')+'</button><button onclick="authAction(\'logout\')">'+T('acc_out')+'</button></div>'+
 '<button class="btn s" id="syncBtn" onclick="syncCloud(true)">'+syncBtnTxt+'</button>'+
 '<div class="lbl" style="margin-top:12px">'+T('acc_cfg')+'</div>'+
 '<input id="sbUrl" placeholder="https://xxx.supabase.co" value="'+esc((S.cloud&&S.cloud.url)||'')+'">'+
 '<input id="sbKey" placeholder="Supabase Anon / Publishable Key" value="'+esc((S.cloud&&S.cloud.key)||'')+'">'+
 '<button class="btn s" onclick="saveCloudCfg()">'+T('acc_save')+'</button></div>'+
 '<h2>'+T('pr_bad')+'</h2><div class="bgs">'+[[ev.length>=1,'🎯','b1'],[ev.length>=10,'⭐','b2'],[ev.length>=50,'🏆','b3'],[sk>=7,'🔥','b4']].map(function(b){return '<div class="'+(b[0]?'on':'')+'"><span>'+b[1]+'</span>'+T(b[2])+'</div>'}).join('')+'</div>'+
 '<h2>'+T('rew_t')+' ('+axp+' XP)</h2><div class="card">'+
 (S.rewards||[]).map(function(r,i){return '<div class="rew"><b>'+esc(r.t)+'</b><span>'+r.c+' XP</span><button onclick="buyRew('+i+')">'+T('rew_b')+'</button><button class="x" onclick="delRew('+i+')">✕</button></div>'}).join('')+
 '<div class="subadd" style="margin-top:10px;margin-bottom:0"><input id="rn" placeholder="'+T('rew_ph')+'"><input id="rc" type="number" placeholder="50" style="flex:0 0 70px;text-align:center"><button onclick="addRew()">+</button></div></div>'+renderTrashHtml()+renderActivityHtml()}

/* الحساب والمزامنة السحابية */
function saveCloudCfg(){
 var u=cleanSbUrl($('sbUrl').value),k=cleanSbKey($('sbKey').value);
 if(k.indexOf('sb_secret_')===0){toast('Secret key not allowed');return}
 S.cloud={url:u,key:k};
 if($('sbUrl'))$('sbUrl').value=u;
 if($('sbKey'))$('sbKey').value=k;
 save(true);updateSyncUI();toast(T('copied'))
}
function authAction(mode){
 var email=($('accEmail').value||'').trim(),pass=($('accPass').value||'').trim();
 if(mode==='logout'){S.account=null;save(true);updateSyncUI();renderProf();return}
 if(!email){toast(T('acc_fail'));return}
 var u=cleanSbUrl((S.cloud&&S.cloud.url)||($('sbUrl')&&$('sbUrl').value)||''),k=cleanSbKey((S.cloud&&S.cloud.key)||($('sbKey')&&$('sbKey').value)||'');
 if(!u||!k){S.account={email:email,mode:'local'};save(true);updateSyncUI();renderProf();toast(T('copied'));return}
 if(k.indexOf('sb_secret_')===0){toast('Secret key not allowed');return}
 S.cloud={url:u,key:k};
 var ep=mode==='signup'?'/auth/v1/signup':'/auth/v1/token?grant_type=password';
 fetch(u+ep,{method:'POST',headers:{'Content-Type':'application/json','apikey':k,'Authorization':'Bearer '+k},body:JSON.stringify({email:email,password:pass})})
 .then(function(r){return r.json().catch(function(){return {}}).then(function(j){if(!r.ok)throw new Error(j.error_description||j.msg||j.message||('Auth '+r.status));return j})})
 .then(function(j){
  var sess=j.session||j,tok=sess.access_token,usr=j.user||sess.user||{};
  if(!tok){toast(mode==='signup'?'Check email to confirm':'Auth failed');return}
  S.account={email:email,token:tok,refreshToken:sess.refresh_token||'',userId:usr.id||'',expiresAt:sess.expires_at?Number(sess.expires_at)*1000:(Date.now()+(Number(sess.expires_in)||3600)*1000)};
  save(true);updateSyncUI();renderProf();syncCloud(true);
 }).catch(function(err){toast((err&&err.message)||T('acc_fail'))})
}
function refreshCloudSession(force){
 var acc=S.account||{},u=cleanSbUrl((S.cloud&&S.cloud.url)||''),k=cleanSbKey((S.cloud&&S.cloud.key)||'');
 if(!acc.refreshToken){if(!force&&acc.token)return Promise.resolve(acc.token);return Promise.reject(new Error('Session expired. Please sign in again.'));}
 if(!force&&acc.expiresAt&&Date.now()<Number(acc.expiresAt)-60000)return Promise.resolve(acc.token);
 return fetch(u+'/auth/v1/token?grant_type=refresh_token',{method:'POST',headers:{'Content-Type':'application/json','apikey':k,'Authorization':'Bearer '+k},body:JSON.stringify({refresh_token:acc.refreshToken})})
 .then(function(r){return r.json().catch(function(){return {}}).then(function(j){if(!r.ok)throw new Error(j.error_description||j.message||('Refresh '+r.status));return j})})
 .then(function(j){S.account=Object.assign({},acc,{token:j.access_token,refreshToken:j.refresh_token||acc.refreshToken,userId:(j.user&&j.user.id)||acc.userId,expiresAt:j.expires_at?Number(j.expires_at)*1000:Date.now()+(Number(j.expires_in)||3600)*1000});try{localStorage.setItem(K,JSON.stringify(S))}catch(e){}return S.account.token})
}
function cloudFetch(url,options,retried){
 options=options||{};options.headers=options.headers||{};
 options.headers.apikey=cleanSbKey((S.cloud&&S.cloud.key)||'');
 options.headers.Authorization='Bearer '+(S.account&&S.account.token||'');
 return fetch(url,options).then(function(r){
  if(r.status===401&&!retried)return refreshCloudSession(true).then(function(){return cloudFetch(url,options,true)});
  return r;
 });
}
function mergeCloudPayload(remotePayload,localSnapshot,remoteUpdated){
 var rp=remotePayload||{},lf=localSnapshot||{},rf=Number(rp.updatedAt)||remoteUpdated||0,lfTime=Number(lf.updatedAt)||Date.now();
 var tm=mergeSyncRecords(lf.tasks,rp.tasks,lf.deletedTaskIds,rp.deletedTaskIds,rf,lfTime);
 var pm=mergeSyncRecords(lf.projects,rp.projects,lf.deletedProjectIds,rp.deletedProjectIds,rf,lfTime);
 var merged=Object.assign({},rp,lf,{
  tasks:tm.items,projects:pm.items,deletedTaskIds:tm.deletes,deletedProjectIds:pm.deletes,
  hist:(lf.hist||[]).length?(lf.hist||[]):(rp.hist||[]),
  focus:Object.assign({},rp.focus||{},lf.focus||{}),
  rewards:lf.rewards||rp.rewards||[],tpls:lf.tpls||rp.tpls||[],
  spent:Math.max(Number(lf.spent)||0,Number(rp.spent)||0),
  weeklyGoal:(Number(lf.weeklyGoalUpdatedAt)||0)>=(Number(rp.weeklyGoalUpdatedAt)||0)?(Number(lf.weeklyGoal)||Number(rp.weeklyGoal)||15):(Number(rp.weeklyGoal)||Number(lf.weeklyGoal)||15),
  weeklyGoalUpdatedAt:Math.max(Number(lf.weeklyGoalUpdatedAt)||0,Number(rp.weeklyGoalUpdatedAt)||0),
  updatedAt:Math.max(lfTime,rf,Date.now())
 });
 return merged;
}
var SYNC_BUSY=false,SYNC_QUEUED=false,SYNC_QUEUED_MANUAL=false;
function syncCloud(manual){
 if(SYNC_BUSY){SYNC_QUEUED=true;SYNC_QUEUED_MANUAL=SYNC_QUEUED_MANUAL||!!manual;return}
 var u=cleanSbUrl((S.cloud&&S.cloud.url)||''),k=cleanSbKey((S.cloud&&S.cloud.key)||'');
 if(!S.account||!S.account.token||!u||!k){if(manual)toast(T('acc_fail'));return}
 var uid=S.account.userId;if(!uid){if(manual)toast('Missing user ID, sign in again');return}
 S.cloud={url:u,key:k};
 var startUpdated=Number(S.updatedAt)||0,snapshot;
 try{snapshot=JSON.parse(JSON.stringify(S))}catch(e){if(manual)toast(T('acc_fail'));return}
 SYNC_BUSY=true;updateSyncUI();var sb=$('syncBtn');if(sb)sb.innerHTML='<span class="spin">⏳</span> '+T('acc_syncing');
 refreshCloudSession(false).then(function(){
  return cloudFetch(u+'/rest/v1/user_backups?user_id=eq.'+encodeURIComponent(uid)+'&select=payload,updated_at',{headers:{'Accept':'application/json'}});
 }).then(function(r){return r.json().catch(function(){return []}).then(function(rows){if(!r.ok)throw new Error((rows&&rows.message)||('Fetch '+r.status));return rows})})
 .then(function(rows){
  if((Number(S.updatedAt)||0)>startUpdated){SYNC_QUEUED=true;return {queued:true}}
  var remote=rows&&rows[0],rp=remote&&remote.payload,remoteTime=remote?(Date.parse(remote.updated_at)||Number(rp&&rp.updatedAt)||0):0;
  var merged=mergeCloudPayload(rp,snapshot,remoteTime),stamp=Math.max(Date.now(),startUpdated+1,remoteTime+1);
  merged.updatedAt=stamp;
  var keepCloud=S.cloud,keepAcc=S.account;
  S=Object.assign({},S,merged,{cloud:keepCloud,account:keepAcc,updatedAt:stamp});
  resetSyncBaseline();
  try{localStorage.setItem(K,JSON.stringify(S))}catch(e){}
  var payload=JSON.parse(JSON.stringify(merged));
  delete payload.account;delete payload.cloud;
  return cloudFetch(u+'/rest/v1/user_backups?on_conflict=user_id',{
   method:'POST',
   headers:{'Content-Type':'application/json','Prefer':'resolution=merge-duplicates,return=minimal'},
   body:JSON.stringify({user_id:uid,payload:payload,updated_at:new Date(stamp).toISOString()})
  }).then(function(r){return r.text().then(function(txt){if(!r.ok)throw new Error(txt||('Sync '+r.status));return {uploaded:true}})});
 }).then(function(result){if(result&&result.uploaded){render();if(manual)toast(T('acc_synced'))}})
 .catch(function(err){if(manual)toast((err&&err.message)||T('acc_fail'))})
 .then(function(){
  SYNC_BUSY=false;updateSyncUI();var sb2=$('syncBtn');if(sb2)sb2.innerHTML=T('acc_sync');
  if(SYNC_QUEUED){var nextManual=SYNC_QUEUED_MANUAL;SYNC_QUEUED=false;SYNC_QUEUED_MANUAL=false;syncCloud(nextManual)}
 });
}
function updateSyncUI(){
 var on=!!(S.account&&S.account.token&&S.cloud&&S.cloud.url&&S.cloud.key);
 if(SYNC_BUSY){$('syncLbl').innerHTML='<span class="spin">⏳</span> '+T('acc_syncing');return}
 $('syncLbl').textContent=on?'☁️ '+S.account.email:(S.account?S.account.email:T('tag'));
}

/* نافذة المهمة والقوالب المخصصة */
var ED={id:null,pri:'m',rep:'n',cat:'gen',days:[],lead:0,sub:[]};
function useTpl(n){
 if(n===1){$('sT').value=T('tp1');ED.cat='study';ED.pri='h';ED.sub=[{t:'مراجعة الملخص',d:false},{t:'حل تمارين سابقة',d:false},{t:'مراجعة سريعة',d:false}]}
 if(n===2){$('sT').value=T('tp2');ED.cat='fit';ED.pri='m';ED.sub=[{t:'إحماء 5 دقائق',d:false},{t:'التمرين الرئيسي',d:false},{t:'إطالة',d:false}]}
 if(n===3){$('sT').value=T('tp3');ED.cat='work';ED.pri='m';ED.sub=[{t:'مراجعة الأسبوع الماضي',d:false},{t:'تحديد أهم 3 أهداف',d:false}]}
 segs();drawSubs()}
function useCustomTpl(i){var tp=(S.tpls||[])[i];if(!tp)return;$('sT').value=tp.title;$('sN').value=tp.note||'';ED.cat=tp.cat||'gen';ED.pri=tp.pri||'m';ED.sub=(tp.sub||[]).map(function(x){return{t:x.t,d:false}});segs();drawSubs()}
function saveAsTpl(){var ti=($('sT').value||'').trim();if(!ti){toast(T('need'));return}S.tpls=S.tpls||[];S.tpls.push({title:ti,note:$('sN').value.trim(),cat:ED.cat,pri:ED.pri,sub:ED.sub.map(function(x){return{t:x.t,d:false}})});save();toast(T('tpl_saved'));if(!ED.id)openSheet()}
function delCustomTpl(i){S.tpls.splice(i,1);save();openSheet()}
function snoozeED(minsAdd){
 if(minsAdd==='tmr'){$('sD').value=add(1);return}
 var dt=pd($('sD').value||today()),tm=($('sH').value||'09:00').split(':');
 dt.setHours(+tm[0]||9,+tm[1]||0,0,0);dt.setMinutes(dt.getMinutes()+minsAdd);
 $('sD').value=ds(dt);$('sH').value=p2(dt.getHours())+':'+p2(dt.getMinutes());
}
function openSheet(id){var t=id?S.tasks.filter(function(x){return x.id===id})[0]:null;
 ED={id:id||null,pri:t?(t.pri||'m'):'m',rep:t?(t.rep||'n'):'n',cat:t?(t.cat||'gen'):'gen',days:t&&Array.isArray(t.days)?t.days.slice():[],lead:t?(t.lead||0):0,sub:t&&t.sub?t.sub.map(function(x){return{t:x.t,d:!!x.d}}):[]};
 var ctpls=(S.tpls||[]).map(function(tp,i){return '<button onclick="useCustomTpl('+i+')">'+esc(tp.title)+'</button><button class="tx" onclick="delCustomTpl('+i+')">✕</button>'}).join('');
 $('sheet').innerHTML='<h3>'+T(t?'s_edit':'s_new')+'</h3>'+
 (!t?'<div class="lbl">'+T('tpl_t')+'</div><div class="tpls"><button onclick="useTpl(1)">'+T('tp1')+'</button><button onclick="useTpl(2)">'+T('tp2')+'</button><button onclick="useTpl(3)">'+T('tp3')+'</button>'+ctpls+'</div>':'')+
 '<input id="sT" maxlength="60" placeholder="'+T('f_title')+'" value="'+(t?esc(t.title):'')+'"><input id="sN" maxlength="80" placeholder="'+T('f_note')+'" value="'+(t?esc(t.note||''):'')+'"><input id="sU" type="url" placeholder="'+T('f_url')+'" value="'+(t?esc(t.url||''):'')+'">'+
 '<div class="lbl">'+T('f_cat')+'</div><div class="seg" id="sC"></div>'+
 '<div class="lbl">'+T('project_pick')+'</div><select id="sProject"><option value="">'+T('project_none')+'</option>'+(S.projects||[]).map(function(p){return '<option value="'+esc(p.id)+'" '+(t&&String(t.projectId||'')===String(p.id)?'selected':'')+'>'+esc((p.emoji||'📁')+' '+p.name)+'</option>'}).join('')+'</select>'+
 '<div class="lbl">'+T('f_date')+'</div><input id="sD" type="date" value="'+(t?t.date:today())+'"><div class="lbl">'+T('f_time')+'</div><input id="sH" type="time" value="'+(t?t.time||'':'')+'"><div class="lbl">'+T('f_endtime')+'</div><input id="sEndH" type="time" value="'+(t?t.endTime||'':'')+'">'+
 '<div class="seg"><button type="button" onclick="snoozeED(10)">'+T('snz_10')+'</button><button type="button" onclick="snoozeED(60)">'+T('snz_60')+'</button><button type="button" onclick="snoozeED(\'tmr\')">'+T('snz_tmr')+'</button></div>'+
 '<div class="lbl">'+T('f_lead')+'</div><div class="seg" id="sL"></div>'+
 '<div class="lbl">'+T('f_pri2')+'</div><div class="seg" id="sP"></div><div class="lbl">'+T('f_rep')+'</div><div class="seg" id="sR"></div>'+
 '<div class="lbl">'+T('f_days')+'</div><div class="seg" id="sW"></div>'+
 '<div class="lbl">'+T('f_sub')+'</div><div id="subL"></div><div class="subadd"><input id="subIn" placeholder="'+T('sub_ph')+'" onkeydown="if(event.key===\'Enter\'){addSub();event.preventDefault()}"><button type="button" onclick="addSub()">+</button></div>'+
 '<button class="btn s" onclick="saveAsTpl()">'+T('tpl_save')+'</button>'+
 '<button class="btn s" onclick="mkICS()">🔔 '+T('cal')+'</button><button class="btn" onclick="saveTask()">'+T('save')+'</button>'+(t?'<button class="btn x" onclick="delTask()">'+T('del')+'</button>':'')+'<button class="btn s" onclick="closeSheet()">'+T('cancel')+'</button>';
 segs();drawSubs();$('ov').style.display='flex';if(!t)setTimeout(function(){$('sT').focus()},250)}
function segs(){
 $('sC').innerHTML=CATS.map(function(c){return '<button class="'+(ED.cat===c?'on':'')+'" onclick="ED.cat=\''+c+'\';segs()">'+T('c_'+c)+'</button>'}).join('');
 $('sL').innerHTML=[0,10,30].map(function(n){return '<button class="'+(ED.lead===n?'on':'')+'" onclick="ED.lead='+n+';segs()">'+(n?n+'m':T('lead_0'))+'</button>'}).join('');
 $('sP').innerHTML=[['h','pk'],['m','or'],['l','bl']].map(function(p){return '<button class="'+p[1]+(ED.pri===p[0]?' on':'')+'" onclick="ED.pri=\''+p[0]+'\';segs()">'+T('p_'+p[0])+'</button>'}).join('');
 $('sR').innerHTML=[['n','r_n'],['d','r_d'],['w','r_w']].map(function(r){return '<button class="'+(ED.rep===r[0]?'on':'')+'" onclick="ED.rep=\''+r[0]+'\';segs()">'+T(r[1])+'</button>'}).join('');
 var dn=[];for(var k=0;k<7;k++)dn.push(new Date(2026,11,20+k).toLocaleDateString(LOC[LC[LI]],{weekday:'short'}));
 $('sW').innerHTML=dn.map(function(lb,i){var on=ED.days.indexOf(i)>-1;return '<button class="'+(on?'on':'')+'" onclick="toggleDay('+i+')">'+lb+'</button>'}).join('')}
function toggleDay(i){var k=ED.days.indexOf(i);if(k>-1)ED.days.splice(k,1);else ED.days.push(i);segs()}
function drawSubs(){$('subL').innerHTML=ED.sub.map(function(s,i){return '<div class="subrow"><input type="checkbox" '+(s.d?'checked':'')+' onchange="ED.sub['+i+'].d=this.checked;drawSubs()"><span style="'+(s.d?'text-decoration:line-through;opacity:.6':'')+'">'+esc(s.t)+'</span><button onclick="ED.sub.splice('+i+',1);drawSubs()">✕</button></div>'}).join('')}
function addSub(){var v=($('subIn').value||'').trim();if(!v)return;ED.sub.push({t:v,d:false});$('subIn').value='';drawSubs()}
function closeSheet(){$('ov').style.display='none'}
function saveTask(){var ti=$('sT').value.trim();if(!ti){toast(T('need'));return}
 var rawU=($('sU').value||'').trim(),cleanU=safeUrl(rawU);
 if(rawU&&!cleanU){toast(T('bad_url'));return}
 var o={title:ti,note:$('sN').value.trim(),url:cleanU,date:$('sD').value||today(),time:$('sH').value,endTime:$('sEndH').value,lead:ED.lead,pri:ED.pri,rep:ED.rep,days:ED.days.slice(),cat:ED.cat,sub:ED.sub,projectId:$('sProject').value||''};
 if(ED.id){var t=S.tasks.filter(function(x){return x.id===ED.id})[0];if(!t)return;if(t.rep!==o.rep){t.done=false;t.dd={}}for(var k in o)t[k]=o[k];audit('edit',t)}else{o.id=Date.now();o.order=S.tasks.length;o.done=false;S.tasks.push(o);audit('create',o)}
 save();vib(15);closeSheet();render()}
function delTask(){var id=ED.id;closeSheet();softDel(id)}

/* لوحة الرئيسية، التركيز، التنبيهات، حماية البيانات */
function needBackup(){if(!S.tasks.length)return false;var ref=S.lastBackup||S.since||today();return Math.round((pd(today())-pd(ref))/864e5)>=7}
function reqPersist(){if(navigator.storage&&navigator.storage.persist){navigator.storage.persist().then(function(g){PERSIST_OK=g;bkStatus()}).catch(function(){PERSIST_OK=false})}}
function bkStatus(){var el=$('bkst');if(!el)return;var last=S.lastBackup?T('bk_last')+S.lastBackup:T('bk_never');var p=PERSIST_OK===null?'':T('bk_perm')+(PERSIST_OK?'✅':'⚠️');el.textContent=last+p}
var ACTIVE_PROJECT='all';
function renderProjects(){
 var title=$('projectsTitle'),manage=$('manageProjectsBtn'),host=$('projectCards');if(!host)return;
 title.textContent=T('projects_title');manage.textContent='＋ '+T('manage_projects');
 var ps=S.projects||[];
 var allDone=S.tasks.filter(function(t){return isDone(t,today())}).length;
 var allHtml='<button class="project-card '+(ACTIVE_PROJECT==='all'?'active':'')+'" onclick="filterProject(\'all\')"><span class="pemoji">🗂️</span><b>'+T('project_all')+'</b><small>'+S.tasks.length+' '+T('project_tasks')+'</small><div class="pbar"><i style="width:'+(S.tasks.length?Math.round(allDone*100/S.tasks.length):0)+'%"></i></div></button>';
 host.innerHTML=allHtml+ps.map(function(p){var tasks=S.tasks.filter(function(t){return String(t.projectId||'')===String(p.id)}),done=tasks.filter(function(t){return isDone(t,today())}).length,pc=tasks.length?Math.round(done*100/tasks.length):0;return '<button class="project-card '+(ACTIVE_PROJECT===String(p.id)?'active':'')+'" style="border-top:3px solid '+esc(p.color||'#8b5cf6')+'" onclick="filterProject(\''+String(p.id).replace(/'/g,'')+'\')"><span class="pemoji">'+esc(p.emoji||'📁')+'</span><b>'+esc(p.name)+'</b>'+(p.description?'<span class="pdesc">'+esc(p.description)+'</span>':'')+'<small>'+done+'/'+tasks.length+' '+T('project_done')+' · '+pc+'%</small><div class="pbar"><i style="width:'+pc+'%;background:'+esc(p.color||'#8b5cf6')+'"></i></div></button>'}).join('');
}
function filterProject(id){ACTIVE_PROJECT=id;render();}
function extraToolsText(k){var a={challenge:'التحديات اليومية',notes:'دفتر الملاحظات',analytics:'التحليلات الذكية',addNote:'إضافة ملاحظة',notePh:'اكتب ملاحظتك هنا...',save:'حفظ',done:'مكتمل',challengeDone:'أنجزت تحدي اليوم! أحسنت.',challengeOpen:'تحدي اليوم',tasksChallenge:'أكمل 3 مهام اليوم',focusChallenge:'أنجز جلسة تركيز واحدة',noteEmpty:'لا توجد ملاحظات بعد',delete:'حذف',insight:'ملاحظة ذكية',insightEmpty:'أكمل بعض المهام حتى تظهر تحليلات أدق.'};return a[k]||k}
function ensureExtraData(){S.dailyChallenges=S.dailyChallenges||{};S.notes=Array.isArray(S.notes)?S.notes:[]}
function dailyChallenge(){ensureExtraData();var d=today(),c=S.dailyChallenges[d];if(!c){c={type:(Math.floor(Date.now()/86400000)%2?'tasks':'focus'),done:false};S.dailyChallenges[d]=c;save(true)}return c}
function completeChallenge(){var c=dailyChallenge();c.done=true;save();renderExtraTools();toast(extraToolsText('challengeDone'))}
function addNotebookNote(){ensureExtraData();var el=$('noteDraft'),v=(el&&el.value||'').trim();if(!v)return;S.notes.unshift({id:'n'+Date.now(),text:v,createdAt:Date.now(),updatedAt:Date.now()});S.notes=S.notes.slice(0,100);save();renderExtraTools()}
function deleteNotebookNote(id){ensureExtraData();S.notes=S.notes.filter(function(n){return String(n.id)!==String(id)});save();renderExtraTools()}
function renderExtraTools(){var host=$('extraTools');if(!host)return;ensureExtraData();var c=dailyChallenge(),d=today(),done=S.tasks.filter(function(t){return isDone(t,d)}).length,focus=(S.focus||{})[d]||{m:0,s:0},week=weekStats(0),over=S.tasks.filter(function(t){return !isDone(t,d)&&(!t.rep||t.rep==='n')&&t.date<d}).length,rate=S.tasks.length?Math.round(S.tasks.filter(function(t){return isDone(t,d)}).length*100/S.tasks.length):0;var insight=over?('لديك '+over+' مهام متأخرة. ابدأ بالأقدم منها.'):done>=3?'إنجازك اليوم ممتاز؛ حافظ على نفس الوتيرة.':focus.m>=25?'أنجزت وقت تركيز جيداً. حاول إكمال مهمة صغيرة الآن.':'ابدأ بمهمة ذات أولوية عالية، ثم راجع تقدمك.';
host.innerHTML='<h2>🎯 '+extraToolsText('challenge')+'</h2><div class="card"><b>'+extraToolsText('challengeOpen')+'</b><p class="lbl">'+(c.type==='tasks'?extraToolsText('tasksChallenge'):extraToolsText('focusChallenge'))+'</p><div class="lbl">'+(c.done?'✅ '+extraToolsText('done'):(c.type==='tasks'?done+'/3 مهام مكتملة':focus.s+'/1 جلسة تركيز'))+'</div><button class="btn s" '+(c.done?'disabled':'')+' onclick="completeChallenge()">'+(c.done?'تم إنجاز التحدي':'إنجاز التحدي')+'</button></div>'+
'<h2>📝 '+extraToolsText('notes')+'</h2><div class="card"><textarea id="noteDraft" maxlength="1000" placeholder="'+extraToolsText('notePh')+'"></textarea><button class="btn s" onclick="addNotebookNote()">＋ '+extraToolsText('addNote')+'</button>'+(S.notes.length?S.notes.map(function(n){return '<div class="activity-row"><div class="grow"><b>'+esc(n.text)+'</b><small>'+new Date(n.updatedAt||n.createdAt).toLocaleString()+'</small></div><button class="chip" onclick="deleteNotebookNote(\''+String(n.id).replace(/'/g,'')+'\')">✕</button></div>'}).join(''):'<p class="lbl">'+extraToolsText('noteEmpty')+'</p>')+'</div>'+
'<h2>📊 '+extraToolsText('analytics')+'</h2><div class="card"><div class="two"><div><b>'+done+'</b><span>مهام مكتملة اليوم</span></div><div><b>'+week.pct+'%</b><span>إنجاز هذا الأسبوع</span></div><div><b>'+focus.m+'</b><span>دقائق التركيز اليوم</span></div><div><b>'+over+'</b><span>مهام متأخرة</span></div></div><div class="xp"><i style="width:'+rate+'%"></i></div><b>'+extraToolsText('insight')+'</b><p class="lbl">'+insight+'</p></div>'}
function openProjects(){
 var ps=S.projects||[];
 $('sheet').innerHTML='<h3>'+T('projects_title')+'</h3>'+ps.map(function(p,i){var count=S.tasks.filter(function(t){return String(t.projectId||'')===String(p.id)}).length;return '<div class="project-row"><span style="font-size:22px">'+esc(p.emoji||'📁')+'</span><div class="grow"><b>'+esc(p.name)+'</b><small>'+(p.description?esc(p.description)+' · ':'')+count+' '+T('project_tasks')+'</small></div><button onclick="editProject('+i+')">✎</button><button onclick="deleteProject('+i+')">✕</button></div>'}).join('')+'<button class="btn" onclick="projectForm()">＋ '+T('project_add')+'</button><button class="btn s" onclick="closeSheet()">'+T('cancel')+'</button>';
 $('ov').style.display='flex';
}
function projectForm(index){
 var p=index===undefined?null:(S.projects||[])[index];
 $('sheet').innerHTML='<h3>'+(p?T('project_edit'):T('project_add'))+'</h3><div class="project-form"><div><label>الاسم / Name</label><input id="pfName" maxlength="40" placeholder="'+T('project_name')+'" value="'+esc(p?p.name:'')+'"></div><div><label>الأيقونة / Icon</label><input id="pfEmoji" maxlength="4" value="'+esc(p&&p.emoji?p.emoji:'📁')+'" placeholder="📁"></div><div><label>اللون / Color</label><input id="pfColor" type="color" value="'+esc(p&&/^#[0-9a-fA-F]{6}$/.test(p.color||'')?p.color:'#8b5cf6')+'"></div><div class="wide"><label>الوصف / Description (اختياري)</label><textarea id="pfDesc" maxlength="160" placeholder="ما الهدف من هذا المشروع؟">'+esc(p&&p.description?p.description:'')+'</textarea></div></div><button class="btn" onclick="saveProjectForm('+(index===undefined?'-1':index)+')">حفظ / Save</button><button class="btn s" onclick="openProjects()">رجوع / Back</button>';
}
function addProject(){projectForm()}
function saveProjectForm(index){
 var name=($('pfName').value||'').trim();if(!name){toast(T('need'));return}
 var item={name:name,emoji:($('pfEmoji').value||'📁').trim()||'📁',color:$('pfColor').value||'#8b5cf6',description:($('pfDesc').value||'').trim()};
 if(index>=0){var p=(S.projects||[])[index];if(!p)return;Object.assign(p,item)}else{S.projects=S.projects||[];S.projects.push(Object.assign({id:'p'+Date.now()},item))}
 save();render();openProjects();toast(T('project_saved'));
}
function editProject(i){projectForm(i)}
function deleteProject(i){var p=(S.projects||[])[i];if(!p||!confirm(T('project_confirm')))return;S.tasks.forEach(function(t){if(String(t.projectId||'')===String(p.id))delete t.projectId});S.projects.splice(i,1);if(ACTIVE_PROJECT===String(p.id))ACTIVE_PROJECT='all';save();render();openProjects()}
function renderHomeExtra(){var d=today(),ev=events(),tc=todayCnt(),g=S.goal||3,pc=Math.min(100,Math.round(tc*100/g));
 $('bkrem').innerHTML=needBackup()?'<div class="card bkc"><span>💾 '+T('bk_rem')+'</span><button class="btn s" onclick="dlJSON()">'+T('bk_now')+'</button></div>':'';
 $('gcard').innerHTML='<div class="card gc"><div class="gh"><b>'+T('goal')+'</b><span>🔥 '+streak(ev)+'</span></div><div class="xp"><i style="width:'+pc+'%"></i></div><div class="lbl" style="margin:0">'+tc+' / '+g+' '+T('goal_u')+(tc>=g?' ✅':'')+'</div></div>';
 var R={h:0,m:1,l:2},c=S.tasks.filter(function(t){return !isDone(t,d)&&((!t.rep||t.rep==='n')?t.date<=d:appears(t,d))}).sort(function(a,b){return (R[a.pri]-R[b.pri])||sorter(a,b)})[0];
 $('nxt').innerHTML=c?'<div class="card nx"><div class="lbl">⚡ '+T('nxt')+'</div><b>'+esc(c.title)+'</b><button class="btn" onclick="startFocus('+c.id+')">'+T('f_start')+'</button></div>':'';
 var od=S.tasks.filter(function(t){return (!t.rep||t.rep==='n')&&!t.done&&t.date<d}).length;
 $('ovr').innerHTML=od?'<div class="card ovc"><span>⚠️ '+T('ov_n').replace('{n}',od)+'</span><button class="btn s" onclick="openOverdueSheet()">'+T('ov_b')+'</button></div>':''}
var _r=render;render=function(){_r();renderHomeExtra();renderProjects();renderExtraTools();bkStatus()};
var F={run:false,end:0,left:0,tot:25,task:'',wl:null,wn:null,brk:false};
function startFocus(id){F.task=String(id);F.left=0;F.run=false;F.brk=false;location.hash='#focus'}
function focusUI(){var sel=$('ft'),d=today();sel.innerHTML='<option value="">'+T('f_free')+'</option>'+S.tasks.filter(function(t){return !isDone(t,d)}).map(function(t){return '<option value="'+t.id+'">'+esc(t.title)+'</option>'}).join('');sel.value=F.task||'';
 $('fd').innerHTML=[15,25,45].map(function(m){return '<button class="'+(F.tot===m&&!F.brk?'on':'')+'" onclick="setFm('+m+')">'+m+'′</button>'}).join('');$('wnb').textContent=T(F.wn?'wn_on':'wn_off');fdraw();var f=(S.focus||{})[d]||{m:0,s:0};$('fst').textContent=T('f_stat').replace('{m}',f.m).replace('{s}',f.s)}
function setFm(m){if(F.run)return;F.brk=false;F.tot=m;F.left=0;focusUI()}
function setBreak(){if(F.run)return;F.brk=true;F.tot=5;F.left=0;focusUI()}
function toggleWN(){unlockAudio();if(!AC)return;if(F.wn){try{F.wn.stop()}catch(e){}F.wn=null;$('wnb').textContent=T('wn_off');return}
 var sz=AC.sampleRate*2,buf=AC.createBuffer(1,sz,AC.sampleRate),dt=buf.getChannelData(0),last=0;for(var i=0;i<sz;i++){var w=Math.random()*2-1;dt[i]=(last+(0.02*w))/1.02;last=dt[i];dt[i]*=1.8}
 var src=AC.createBufferSource();src.buffer=buf;src.loop=true;var g=AC.createGain();g.gain.value=.12;src.connect(g);g.connect(AC.destination);src.start();F.wn=src;$('wnb').textContent=T('wn_on')}
function fdraw(){var tot=F.tot*60000,left=F.run?Math.max(0,F.end-Date.now()):(F.left||tot),s=Math.ceil(left/1000),pc=Math.round((1-left/tot)*100);$('fc').textContent=p2(Math.floor(s/60))+':'+p2(s%60);$('fr').style.background='conic-gradient('+(F.brk?'var(--gr)':'var(--pu)')+' 0 '+pc+'%,var(--in) '+pc+'% 100%)';$('fgo').textContent=F.run?T('f_pause'):(F.left?T('f_resume'):T('f_start'))}
function fgo(){unlockAudio();vib(15);if(F.run){F.left=F.end-Date.now();F.run=false;fdraw();return}F.task=$('ft').value;if(!F.left)F.left=F.tot*60000;F.end=Date.now()+F.left;F.run=true;try{if(navigator.wakeLock)navigator.wakeLock.request('screen').then(function(l){F.wl=l}).catch(function(){})}catch(e){}fdraw()}
function frs(){F.run=false;F.left=0;if(F.wl){try{F.wl.release()}catch(e){}F.wl=null}fdraw()}
function fdone(){F.run=false;F.left=0;if(F.wl){try{F.wl.release()}catch(e){}F.wl=null}if(!F.brk){S.focus=S.focus||{};var d=today(),f=S.focus[d]||{m:0,s:0};f.m+=F.tot;f.s+=1;S.focus[d]=f;save()}vib([200,100,200,100,300]);notify(T('f_end'),T('f_end_d'),true);fdraw();focusUI();
 var t=!F.brk&&F.task&&S.tasks.filter(function(x){return String(x.id)===String(F.task)})[0];if(t&&!isDone(t,today())&&confirm(T('f_mark')))tog(t.id);else render()}
var AC=null,TK=0;
function unlockAudio(){try{AC=AC||new (window.AudioContext||window.webkitAudioContext)();if(AC.state==='suspended')AC.resume()}catch(e){}}
function beep(){if(!AC)return;[0,.25,.5].forEach(function(t){var o=AC.createOscillator(),g=AC.createGain();o.frequency.value=880;o.connect(g);g.connect(AC.destination);g.gain.value=.15;o.start(AC.currentTime+t);o.stop(AC.currentTime+t+.16)})}
function snoozeTask(id){var t=S.tasks.filter(function(x){return x.id===id})[0];if(!t)return;var dt=new Date();dt.setMinutes(dt.getMinutes()+10);t.date=ds(dt);t.time=p2(dt.getHours())+':'+p2(dt.getMinutes());save();$('nb').style.display='none';toast(T('snz_10')+' • '+t.time);render()}
function banner(t,b,ok,tid){var e=$('nb');e.className='nbn'+(ok?' ok':'');e.innerHTML='<div class="nbx" onclick="$(\'nb\').style.display=\'none\'"><b>'+esc(t)+'</b><span>'+esc(b||'')+'</span></div>'+(tid?'<button onclick="snoozeTask('+tid+')">'+T('snz_10')+'</button>':'');e.style.display='flex';clearTimeout(banner.t);banner.t=setTimeout(function(){e.style.display='none'},9000)}
function notify(t,b,ok,tid){banner(t,b,ok,tid);beep();if(window.Notification&&Notification.permission==='granted'){try{navigator.serviceWorker.ready.then(function(r){r.showNotification(t,{body:b,icon:'icon-192.png',badge:'icon-192.png',tag:'tp-'+Date.now(),vibrate:[200,100,200]})})}catch(e){try{new Notification(t,{body:b})}catch(x){}}}}
function mins(s){var a=s.split(':');return (+a[0])*60+(+a[1])}
function checkDue(){if(S.alerts===false)return;var d=today(),n=new Date(),nowM=n.getHours()*60+n.getMinutes();S.nf=S.nf||{};
 S.tasks.forEach(function(t){if(!t.time||isDone(t,d)||!appears(t,d))return;
  var lead=t.lead||0,target=mins(t.time)-lead,k=t.id+'|'+d+'|'+lead+'|'+t.time;
  if(S.nf[k])return;
  if(nowM>=target&&nowM-target<=5){S.nf[k]=1;var msg=lead?T('due_lead').replace('{m}',lead).replace('{t}',t.time):(T('due_now')+' • '+t.time);notify(t.title,msg,false,t.id)}
 });
 var ks=Object.keys(S.nf);if(ks.length>400)ks.forEach(function(k){if(k.split('|')[1]!==d)delete S.nf[k]});save(true)}
function tickAll(){if(F.run){fdraw();if(Date.now()>=F.end)fdone()}if(++TK%30===0)checkDue()}
function digest(){var d=today();if(S.alerts===false||S.dg===d)return;var a=S.tasks.filter(function(t){return !isDone(t,d)&&appears(t,d)}).length,b=S.tasks.filter(function(t){return (!t.rep||t.rep==='n')&&!t.done&&t.date<d}).length;if(a+b===0)return;S.dg=d;save(true);banner('TaskPro',T('dg').replace('{a}',a).replace('{b}',b))}
function standalone(){return navigator.standalone===true||(window.matchMedia&&matchMedia('(display-mode: standalone)').matches)}
function nStatus(){var e=$('nst');if(!e)return;var ios=/iPhone|iPad/.test(navigator.userAgent);if(!('Notification' in window)){e.textContent=T(ios&&!standalone()?'n_inst':'n_unsup');return}var p=Notification.permission;e.textContent=p==='granted'?T('n_ok'):p==='denied'?T('n_no'):T('n_idle')}
async function askNotif(){var ios=/iPhone|iPad/.test(navigator.userAgent);if(ios&&!standalone()){toast(T('n_inst'));return}if(!('Notification' in window)){toast(T('n_unsup'));return}try{await Notification.requestPermission()}catch(e){}nStatus()}
function setsUI(){
 $('goalg').innerHTML=[1,2,3,5,7,10].map(function(n){return '<button class="'+((S.goal||3)===n?'on':'')+'" onclick="S.goal='+n+';save();setsUI();render()">'+n+'</button>'}).join('');
 $('acg').innerHTML=ACCS.map(function(a){return '<button style="background:'+a[1]+'" class="'+((S.acc||'purple')===a[0]?'on':'')+'" onclick="setAcc(\''+a[0]+'\')"></button>'}).join('');
 $('alg').innerHTML=[true,false].map(function(v){return '<button class="'+((S.alerts!==false)===v?'on':'')+'" onclick="S.alerts='+v+';save(true);setsUI()">'+T(v?'on':'off')+'</button>'}).join('');$('mtm').value=S.mt||'08:00';$('etm').value=S.et||'21:00';nStatus();bkStatus()}
function setAcc(a){S.acc=a;save();document.documentElement.setAttribute('data-accent',a);setsUI();vib(10)}
function toast(t){var e=$('toast');e.textContent=t;e.style.display='block';setTimeout(function(){e.style.display='none'},2800)}

/* حماية النسخ الاحتياطي */
function calcChecksum(str){var sum=0;for(var i=0;i<str.length;i++)sum=(sum*31+str.charCodeAt(i))>>>0;return sum.toString(16)}
function buildBackupBundle(){var data=safeBackupData(),raw=JSON.stringify(data);return {app:'TaskPro',version:3,exportedAt:new Date().toISOString(),checksum:calcChecksum(raw),data:data}}
function dlJSON(){S.lastBackup=today();save(true);var b=buildBackupBundle();var a=document.createElement('a');a.href=URL.createObjectURL(new Blob([JSON.stringify(b,null,2)],{type:'application/json'}));a.download='taskpro-backup-v2.json';document.body.appendChild(a);a.click();a.remove();render();toast(T('copied'))}
function impFile(e){var f=e.target.files[0];if(!f)return;var r=new FileReader();r.onload=function(){$('xd').value=r.result;impD()};r.readAsText(f);e.target.value=''}
function expD(){S.lastBackup=today();save(true);var t=JSON.stringify(buildBackupBundle());$('xd').value=t;try{navigator.clipboard.writeText(t).then(function(){$('xm').textContent=T('copied')},function(){$('xm').textContent=T('cpman')})}catch(e){$('xm').textContent=T('cpman')}render()}
function impD(){try{var p=JSON.parse($('xd').value);var inc=p;
 if(p&&p.data&&Array.isArray(p.data.tasks)){
  if(p.checksum&&calcChecksum(JSON.stringify(p.data))!==p.checksum)throw 0;
  inc=p.data;
 }
 if(!inc||!Array.isArray(inc.tasks))throw 0;
 try{localStorage.setItem(PRE_BAK,JSON.stringify(S))}catch(e){}
 var keepCloud=S.cloud,keepAcc=S.account;
 S=Object.assign({},S,inc,{tasks:JSON.parse(JSON.stringify(inc.tasks)),cloud:keepCloud,account:keepAcc,updatedAt:Date.now()});
 S.lastBackup=today();resetSyncBaseline();save(true);render();setLang(LI);$('xm').textContent=T('imported')}catch(e){$('xm').textContent=T('bad')}}
function restorePreImport(){try{var raw=localStorage.getItem(PRE_BAK);if(!raw){toast(T('bad'));return}var bak=JSON.parse(raw);if(!bak||!Array.isArray(bak.tasks)){toast(T('bad'));return}S=bak;S.updatedAt=Date.now();resetSyncBaseline();save(true);render();setLang(LI);toast(T('imported'))}catch(e){toast(T('bad'))}}
function resetAll(){if(!confirm(T('cres')))return;try{localStorage.removeItem(K)}catch(e){}S=load();S.lang=LC[LI];S.seeded=false;seed();setLang(LI)}
function cycLang(){setLang((LI+1)%3)}
function setTh(k){S.th=k;save();setLang(LI)}
function setLang(i){LI=i;S.lang=LC[i];save(true);var r=document.documentElement;r.lang=LC[i];r.dir=i?'ltr':'rtl';r.setAttribute('data-theme',S.th==='light'?'light':'dark');r.setAttribute('data-accent',S.acc||'purple');
 var m=document.querySelector('meta[name=theme-color]');if(m)m.content=S.th==='light'?'#f6f4ff':'#0b0920';
 [].forEach.call(document.querySelectorAll('[data-i]'),function(e){e.textContent=T(e.dataset.i)});[].forEach.call(document.querySelectorAll('[data-p]'),function(e){e.placeholder=T(e.dataset.p)});
 $('gl').innerHTML=ic('globe',22);$('gc').textContent=['AR','EN','FR'][i];$('gear').innerHTML=ic('gear',22);$('plus').innerHTML=ic('plus',26);$('fab').innerHTML=ic('bolt',28);
 [['n1','home'],['n5','cal'],['n2','tasks'],['n3','stats'],['n4','user']].forEach(function(p){var el=$(p[0]);if(el)el.innerHTML=ic(p[1],24)});
 $('lg').innerHTML=['العربية','English','Français'].map(function(n,k){return '<button class="'+(k===i?'on':'')+'" onclick="setLang('+k+')">'+n+'</button>'}).join('');
 $('thg').innerHTML=['dark','light'].map(function(k){return '<button class="'+(S.th===k||(k==='dark'&&S.th!=='light')?'on':'')+'" onclick="setTh(\''+k+'\')">'+T('th_'+k)+'</button>'}).join('');
 document.title='TaskPro';$('plb').innerHTML=ic('plus',24);setsUI();render()}
function route(){var h=(location.hash||'#home').slice(1);
 if(h==='new'){location.hash='#home';setTimeout(function(){openSheet()},50);return}
 if(!$('p-'+h))h='home';var nm=h==='set'?'prof':h==='focus'?'home':h;
 [].forEach.call(document.querySelectorAll('.page'),function(p){p.classList.toggle('on',p.id==='p-'+h)});
 [].forEach.call(document.querySelectorAll('nav a'),function(a){a.classList.toggle('on',a.dataset.n===nm)});$('fab').style.display=(h==='home'||h==='tasks')?'grid':'none';if(h==='focus')focusUI();if(h==='cal')renderCal();window.scrollTo(0,0)}
window.addEventListener('hashchange',route);
if('serviceWorker' in navigator)window.addEventListener('load',function(){navigator.serviceWorker.register('sw.js').catch(function(){})});
(function(){var l=S.lang||(navigator.language||'ar').slice(0,2),i=LC.indexOf(l);LI=i<0?0:i;seed();setLang(LI);reqPersist()})();route();digest();nStatus();checkDue();setInterval(tickAll,500);document.addEventListener('touchstart',unlockAudio,{once:true});
</script>
</body>
</html>
