<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Blox Cookie</title>
<link href="https://fonts.googleapis.com/css2?family=Bangers&family=Outfit:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0;}
:root{
  --gold:#ffd700;--blue:#4a9eff;--text:#ddeeff;--muted:#556688;--dim:#2a3550;
  --surface:rgba(255,255,255,0.04);--surface2:rgba(255,255,255,0.07);
  --border:rgba(255,255,255,0.08);--border2:rgba(255,255,255,0.14);
}
body{font-family:'Outfit',sans-serif;background:#07071a;color:var(--text);min-height:100vh;overflow:hidden;user-select:none;}

/* ═══ DOODLE SVG BACKGROUNDS ═══ */
.bg-canvas{position:fixed;inset:0;z-index:0;opacity:0;transition:opacity 1.6s ease;pointer-events:none;}
.bg-canvas.active{opacity:1;}
.bg-canvas svg{width:100%;height:100%;position:absolute;inset:0;}

/* ═══ LAYOUT ═══ */
.app{position:relative;z-index:1;display:flex;flex-direction:column;height:100vh;max-width:1300px;margin:0 auto;padding:10px 13px;gap:8px;}

/* TOPBAR */
.topbar{display:flex;align-items:center;justify-content:space-between;padding:0 2px 8px;border-bottom:1px solid var(--border);flex-shrink:0;gap:6px;flex-wrap:wrap;}
.logo{font-family:'Bangers',cursive;font-size:24px;letter-spacing:2px;background:linear-gradient(120deg,#ffd700 0%,#ff7700 50%,#ff44ff 100%);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;white-space:nowrap;}
.topstats{display:flex;gap:4px;}
.tstat{background:var(--surface);border:1px solid var(--border);border-radius:9px;padding:3px 10px;text-align:center;min-width:66px;}
.tstat-v{font-family:'Bangers',cursive;font-size:15px;color:var(--gold);letter-spacing:1px;}
.tstat-l{font-size:8px;color:var(--muted);text-transform:uppercase;letter-spacing:1px;}
.token-row{display:flex;gap:5px;}
.tok-badge{background:rgba(255,220,80,0.08);border:1px solid rgba(255,220,80,0.22);border-radius:9px;padding:3px 10px;display:flex;align-items:center;gap:5px;cursor:default;}
.tok-badge.pulse{animation:tokpulse 0.4s ease;}
@keyframes tokpulse{0%,100%{transform:scale(1);}50%{transform:scale(1.1);box-shadow:0 0 14px rgba(255,220,0,0.5);}}
.choc-badge{background:rgba(150,80,20,0.15);border:1px solid rgba(180,100,30,0.3);border-radius:9px;padding:3px 10px;display:flex;align-items:center;gap:5px;cursor:default;}
.choc-badge.pulse{animation:tokpulse 0.4s ease;}
.badge-ic{font-size:15px;line-height:1;}
.badge-v{font-family:'Bangers',cursive;font-size:15px;letter-spacing:1px;}
.tok-v{color:#ffe060;}.choc-v{color:#d4844a;}
.badge-l{font-size:7px;color:var(--muted);text-transform:uppercase;letter-spacing:1px;}
.top-btns{display:flex;gap:4px;flex-wrap:wrap;}
.top-btn{border-radius:9px;padding:5px 11px;font-family:'Bangers',cursive;font-size:14px;letter-spacing:1.5px;cursor:pointer;transition:all 0.16s;position:relative;white-space:nowrap;}
.btn-shop{background:linear-gradient(135deg,rgba(255,180,0,0.18),rgba(255,80,0,0.12));border:1px solid rgba(255,160,0,0.35);color:#ffcc55;}
.btn-shop:hover{background:linear-gradient(135deg,rgba(255,180,0,0.3),rgba(255,80,0,0.22));border-color:rgba(255,200,0,0.6);transform:translateY(-1px);}
.btn-workshop{background:linear-gradient(135deg,rgba(100,180,255,0.15),rgba(60,100,200,0.1));border:1px solid rgba(100,180,255,0.28);color:#88ccff;}
.btn-workshop:hover{background:linear-gradient(135deg,rgba(100,180,255,0.28),rgba(60,100,200,0.18));border-color:rgba(140,200,255,0.5);transform:translateY(-1px);}
.btn-forge{background:linear-gradient(135deg,rgba(255,100,50,0.18),rgba(200,50,10,0.12));border:1px solid rgba(255,120,50,0.3);color:#ff9966;}
.btn-forge:hover{background:linear-gradient(135deg,rgba(255,100,50,0.3),rgba(200,50,10,0.22));border-color:rgba(255,150,80,0.5);transform:translateY(-1px);}
.btn-inv{background:linear-gradient(135deg,rgba(180,100,255,0.15),rgba(120,50,200,0.1));border:1px solid rgba(180,100,255,0.28);color:#cc88ff;}
.btn-inv:hover{background:linear-gradient(135deg,rgba(180,100,255,0.28),rgba(120,50,200,0.2));border-color:rgba(200,140,255,0.5);transform:translateY(-1px);}
.btn-ping{position:absolute;top:3px;right:3px;width:6px;height:6px;border-radius:50%;background:#ff4444;animation:ping 1.5s ease-in-out infinite;}
@keyframes ping{0%,100%{transform:scale(1);opacity:1;}50%{transform:scale(1.6);opacity:0.5;}}

/* GAME AREA */
.game-area{flex:1;display:grid;grid-template-columns:210px 1fr;gap:9px;min-height:0;position:relative;}

/* UPGRADES */
.upgrades-panel{display:flex;flex-direction:column;gap:5px;overflow-y:auto;padding-right:3px;}
.upgrades-panel::-webkit-scrollbar{width:3px;}
.upgrades-panel::-webkit-scrollbar-thumb{background:var(--dim);border-radius:99px;}
.panel-title{font-family:'Bangers',cursive;font-size:13px;letter-spacing:2px;color:var(--blue);padding-bottom:5px;border-bottom:1px solid var(--border);flex-shrink:0;}
.upg{background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:6px 9px;cursor:pointer;display:flex;align-items:center;gap:7px;width:100%;text-align:left;color:var(--text);transition:background 0.13s,border-color 0.13s,transform 0.1s;}
.upg:hover:not(:disabled){background:rgba(74,158,255,0.1);border-color:rgba(74,158,255,0.3);transform:translateX(2px);}
.upg:disabled{opacity:0.26;cursor:not-allowed;}
.upg.owned{border-color:rgba(80,220,120,0.2);background:rgba(80,220,120,0.04);}
.upg-ic{font-size:18px;flex-shrink:0;line-height:1;}
.upg-inf{flex:1;min-width:0;}
.upg-nm{font-weight:700;font-size:11px;color:#c8deff;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.upg-ds{font-size:9px;color:var(--muted);}
.upg-ct{font-family:'Bangers',cursive;font-size:12px;color:var(--gold);flex-shrink:0;}
.upg-cn{font-size:8px;background:rgba(80,220,120,0.15);color:#50dc78;padding:1px 5px;border-radius:99px;flex-shrink:0;}

/* CENTER */
.center{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;position:relative;}
.cookie-wrap{position:relative;width:172px;height:172px;display:flex;align-items:center;justify-content:center;cursor:pointer;flex-shrink:0;}
.c-ring{position:absolute;width:166px;height:166px;border-radius:50%;border:1.5px solid rgba(255,215,0,0.18);animation:cspin 10s linear infinite;}
.c-ring2{position:absolute;width:148px;height:148px;border-radius:50%;border:1px dashed rgba(255,215,0,0.1);animation:cspin 16s linear infinite reverse;}
@keyframes cspin{to{transform:rotate(360deg);}}
.c-glow{position:absolute;width:134px;height:134px;border-radius:50%;background:radial-gradient(circle,rgba(255,180,50,0.18) 0%,transparent 70%);animation:cglow 2.2s ease-in-out infinite;}
@keyframes cglow{0%,100%{transform:scale(1);opacity:0.5;}50%{transform:scale(1.18);opacity:1;}}
.cookie-emoji{font-size:114px;line-height:1;position:relative;z-index:2;transition:transform 0.08s ease;filter:drop-shadow(0 0 13px rgba(255,180,0,0.55));}
.cookie-wrap:active .cookie-emoji{transform:scale(0.86);}
.cookie-wrap:hover .cookie-emoji{filter:drop-shadow(0 0 26px rgba(255,210,0,0.85));}
.fruit-badge{position:absolute;top:1px;right:1px;z-index:3;font-size:22px;animation:fbadge 1.8s ease-in-out infinite;}
.sword-badge{position:absolute;bottom:1px;left:1px;z-index:3;font-size:22px;animation:fbadge 2s ease-in-out infinite reverse;}
@keyframes fbadge{0%,100%{transform:translateY(0) rotate(-6deg);}50%{transform:translateY(-5px) rotate(6deg);}}

/* Floating token/choc spawns near cookie */
.spawn-float{position:fixed;font-size:28px;cursor:pointer;animation:spawnPop 0.3s cubic-bezier(0.175,0.885,0.32,1.275) forwards;filter:drop-shadow(0 0 8px rgba(255,220,0,0.9));z-index:500;transition:transform 0.1s;}
.spawn-float:hover{transform:scale(1.25)!important;}
.spawn-float:active{transform:scale(0.88)!important;}
@keyframes spawnPop{from{transform:scale(0) rotate(-20deg);opacity:0;}to{transform:scale(1) rotate(0deg);opacity:1;}}
.spawn-float.collect{animation:spawnCollect 0.35s ease-in forwards;}
@keyframes spawnCollect{to{transform:scale(0) translateY(-28px);opacity:0;}}

.click-hint{font-size:10px;color:var(--muted);letter-spacing:0.5px;}
.mbar{width:100%;max-width:290px;background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:6px 10px;}
.mbar-row{display:flex;justify-content:space-between;margin-bottom:4px;}
.mbar-lbl{font-size:8px;color:var(--muted);text-transform:uppercase;letter-spacing:1px;}
.mbar-val{font-size:8px;color:var(--blue);font-weight:600;}
.mbar-track{background:rgba(255,255,255,0.05);border-radius:99px;height:5px;overflow:hidden;}
.mbar-fill{height:100%;border-radius:99px;background:linear-gradient(90deg,#4a9eff,#aa50ff);transition:width 0.4s ease;}
.power-slot{width:100%;max-width:290px;background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:7px 10px;display:flex;align-items:center;gap:8px;min-height:48px;}
.ps-icon{font-size:19px;}
.ps-info{flex:1;}
.ps-name{font-weight:700;font-size:10px;color:#c8deff;}
.ps-desc{font-size:9px;color:var(--muted);}
.ps-cd{font-family:'Bangers',cursive;font-size:13px;color:var(--gold);min-width:26px;text-align:right;}
.ps-use{background:linear-gradient(135deg,rgba(255,160,0,0.22),rgba(255,60,0,0.12));border:1px solid rgba(255,160,0,0.35);border-radius:7px;padding:3px 8px;color:#ffcc55;font-family:'Bangers',cursive;font-size:12px;letter-spacing:1px;cursor:pointer;transition:all 0.13s;flex-shrink:0;}
.ps-use:hover{background:rgba(255,160,0,0.35);transform:scale(1.05);}
.ps-use:disabled{opacity:0.3;cursor:not-allowed;transform:none;}
.ps-empty{font-size:10px;color:var(--muted);text-align:center;width:100%;}
.boost-bar{width:100%;max-width:290px;background:rgba(255,200,0,0.06);border:1px solid rgba(255,200,0,0.18);border-radius:8px;padding:5px 10px;font-size:9px;font-weight:600;color:#ffcc55;text-align:center;display:none;animation:boostpulse 2s ease-in-out infinite;}
@keyframes boostpulse{0%,100%{box-shadow:0 0 6px rgba(255,200,0,0.1);}50%{box-shadow:0 0 18px rgba(255,200,0,0.3);}}

/* BOSS COOKIE */
.boss-area{width:100%;max-width:290px;background:rgba(180,20,20,0.08);border:1px solid rgba(220,50,50,0.3);border-radius:10px;padding:10px 12px;display:none;flex-direction:column;gap:6px;animation:bossPulse 2s ease-in-out infinite;}
.boss-area.visible{display:flex;}
@keyframes bossPulse{0%,100%{box-shadow:0 0 8px rgba(220,50,50,0.2);}50%{box-shadow:0 0 22px rgba(220,50,50,0.5);}}
.boss-header{display:flex;align-items:center;gap:8px;}
.boss-emoji{font-size:30px;animation:bossShake 0.5s ease-in-out infinite;}
@keyframes bossShake{0%,100%{transform:rotate(-4deg);}50%{transform:rotate(4deg);}}
.boss-info{flex:1;}
.boss-name{font-family:'Bangers',cursive;font-size:16px;letter-spacing:1.5px;color:#ff6666;}
.boss-sub{font-size:9px;color:var(--muted);}
.boss-hp-track{background:rgba(255,255,255,0.06);border-radius:99px;height:8px;overflow:hidden;position:relative;}
.boss-hp-fill{height:100%;border-radius:99px;background:linear-gradient(90deg,#ff2222,#ff8800);transition:width 0.3s ease;}
.boss-hp-text{font-size:9px;color:#ff8888;text-align:right;margin-top:2px;}
.boss-slay-btn{background:linear-gradient(135deg,rgba(220,50,50,0.25),rgba(180,20,20,0.15));border:1px solid rgba(220,80,50,0.4);border-radius:8px;padding:6px 14px;color:#ff8888;font-family:'Bangers',cursive;font-size:15px;letter-spacing:2px;cursor:pointer;transition:all 0.14s;}
.boss-slay-btn:hover:not(:disabled){background:rgba(220,50,50,0.35);transform:scale(1.03);}
.boss-slay-btn:disabled{opacity:0.3;cursor:not-allowed;}
.boss-req{font-size:9px;color:var(--muted);text-align:center;}

/* ═══ OVERLAYS ═══ */
.overlay{position:absolute;inset:0;z-index:100;background:rgba(4,4,18,0.97);border-radius:12px;display:none;flex-direction:column;overflow:hidden;border:1px solid var(--border2);}
.overlay.open{display:flex;animation:ovIn 0.22s ease;}
@keyframes ovIn{from{opacity:0;transform:scale(0.97);}to{opacity:1;transform:scale(1);}}
.ov-header{display:flex;align-items:center;justify-content:space-between;padding:10px 16px 8px;border-bottom:1px solid var(--border);flex-shrink:0;}
.ov-title{font-family:'Bangers',cursive;font-size:19px;letter-spacing:2px;color:var(--gold);}
.ov-close{background:var(--surface2);border:1px solid var(--border);border-radius:7px;padding:3px 10px;color:var(--muted);font-size:11px;font-weight:600;cursor:pointer;transition:all 0.13s;}
.ov-close:hover{border-color:rgba(255,100,100,0.4);color:#ff8888;}

/* FRUIT SHOP */
.shop-body{display:grid;grid-template-columns:1fr 1fr;flex:1;min-height:0;}
.shop-list{border-right:1px solid var(--border);overflow-y:auto;padding:7px;display:flex;flex-direction:column;gap:5px;}
.shop-list::-webkit-scrollbar,.smith-right::-webkit-scrollbar,.forge-right::-webkit-scrollbar,.inv-body::-webkit-scrollbar{width:3px;}
.shop-list::-webkit-scrollbar-thumb,.smith-right::-webkit-scrollbar-thumb,.forge-right::-webkit-scrollbar-thumb,.inv-body::-webkit-scrollbar-thumb{background:var(--dim);border-radius:99px;}
.fruit-row{background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:8px 10px;cursor:pointer;display:flex;align-items:center;gap:8px;transition:background 0.12s,border-color 0.12s,transform 0.1s;position:relative;}
.fruit-row:hover{background:var(--surface2);border-color:var(--border2);transform:translateX(3px);}
.fruit-row.equipped-row{border-color:rgba(80,220,120,0.35);background:rgba(80,220,120,0.04);}
.fr-icon{font-size:24px;flex-shrink:0;line-height:1;}
.fr-right{flex:1;min-width:0;}
.fr-name{font-weight:700;font-size:12px;color:var(--text);}
.fr-rarity{font-size:8px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;padding:1px 5px;border-radius:99px;display:inline-block;margin-top:2px;}
.r-common{background:rgba(150,150,150,0.18);color:#999;}
.r-uncommon{background:rgba(80,200,80,0.18);color:#50dc78;}
.r-rare{background:rgba(60,120,255,0.18);color:#6aabff;}
.r-legendary{background:rgba(255,180,0,0.18);color:#ffc040;}
.r-mythical{background:rgba(200,50,255,0.18);color:#dd80ff;}
.fr-status{font-size:8px;font-weight:700;letter-spacing:1px;text-transform:uppercase;color:var(--muted);flex-shrink:0;}
.fr-status.owned-s{color:#50dc78;}.fr-status.equipped-s{color:var(--gold);}
.shop-detail{padding:16px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:11px;overflow-y:auto;}
.sd-empty{font-size:12px;color:var(--muted);text-align:center;line-height:1.9;}
.sd-icon{font-size:62px;line-height:1;filter:drop-shadow(0 0 20px rgba(255,200,0,0.4));animation:sdFloat 2s ease-in-out infinite;}
@keyframes sdFloat{0%,100%{transform:translateY(0);}50%{transform:translateY(-7px);}}
.sd-name{font-family:'Bangers',cursive;font-size:24px;letter-spacing:2px;text-align:center;}
.sd-power-name{font-family:'Bangers',cursive;font-size:14px;letter-spacing:1.5px;color:#ffcc55;text-align:center;}
.sd-desc{font-size:11px;color:var(--muted);text-align:center;line-height:1.7;max-width:190px;}
.sd-passives{display:flex;gap:6px;justify-content:center;}
.sd-passive{background:var(--surface);border:1px solid var(--border);border-radius:6px;padding:2px 8px;font-size:10px;font-weight:600;color:var(--blue);}
.sd-cost{font-family:'Bangers',cursive;font-size:18px;color:var(--gold);}
.sd-btn{background:linear-gradient(135deg,rgba(255,180,0,0.25),rgba(255,80,0,0.15));border:1px solid rgba(255,180,0,0.45);border-radius:9px;padding:8px 24px;color:#ffdd88;font-family:'Bangers',cursive;font-size:16px;letter-spacing:2px;cursor:pointer;transition:all 0.14s;width:100%;max-width:180px;}
.sd-btn:hover:not(:disabled){background:linear-gradient(135deg,rgba(255,180,0,0.4),rgba(255,80,0,0.25));transform:translateY(-2px);box-shadow:0 5px 20px rgba(255,160,0,0.28);}
.sd-btn:disabled{opacity:0.35;cursor:not-allowed;transform:none;}
.sd-btn.equip-btn{background:linear-gradient(135deg,rgba(80,220,120,0.2),rgba(40,180,80,0.1));border-color:rgba(80,220,120,0.35);color:#88ffaa;}
.sd-btn.equip-btn:hover:not(:disabled){background:linear-gradient(135deg,rgba(80,220,120,0.35),rgba(40,180,80,0.2));}
.sd-no-afford{font-size:9px;color:#ff6655;text-align:center;}

/* WORKSHOP */
.smith-body{flex:1;display:grid;grid-template-columns:1fr 1fr;min-height:0;}
.smith-left{border-right:1px solid var(--border);padding:14px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:13px;}
.smith-anvil{font-size:58px;animation:smithFloat 2s ease-in-out infinite;}
@keyframes smithFloat{0%,100%{transform:translateY(0) rotate(-3deg);}50%{transform:translateY(-5px) rotate(3deg);}}
.smith-tok-row{display:flex;align-items:center;gap:7px;}
.smith-tok-ic{font-size:26px;}
.smith-tok-info{font-family:'Bangers',cursive;font-size:18px;color:#ffe060;letter-spacing:1px;}
.smith-tok-sub{font-size:9px;color:var(--muted);}
.smith-forge-btn{background:linear-gradient(135deg,rgba(100,180,255,0.22),rgba(60,80,220,0.15));border:1px solid rgba(100,180,255,0.4);border-radius:10px;padding:8px 24px;color:#88ccff;font-family:'Bangers',cursive;font-size:18px;letter-spacing:2px;cursor:pointer;transition:all 0.15s;}
.smith-forge-btn:hover:not(:disabled){background:linear-gradient(135deg,rgba(100,180,255,0.38),rgba(60,80,220,0.25));transform:translateY(-2px);box-shadow:0 5px 22px rgba(80,140,255,0.3);}
.smith-forge-btn:disabled{opacity:0.3;cursor:not-allowed;transform:none;}
.smith-cost-note{font-size:10px;color:var(--muted);text-align:center;}
.smith-need{font-size:9px;color:#ff6655;text-align:center;}
.smith-right{padding:12px;display:flex;flex-direction:column;gap:5px;overflow-y:auto;}
.smith-section-title{font-family:'Bangers',cursive;font-size:12px;letter-spacing:2px;color:var(--blue);padding-bottom:4px;border-bottom:1px solid var(--border);flex-shrink:0;}
.item-card{background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:8px 10px;display:flex;align-items:center;gap:8px;transition:border-color 0.2s;}
.item-card.active-bg{border-color:rgba(255,215,0,0.45);background:rgba(255,215,0,0.06);}
.item-ic{font-size:22px;flex-shrink:0;line-height:1;}
.item-inf{flex:1;}
.item-nm{font-weight:700;font-size:11px;color:#c8deff;}
.item-ds{font-size:9px;color:var(--muted);}
.item-set-btn{background:var(--surface2);border:1px solid var(--border);border-radius:6px;padding:2px 8px;font-size:9px;font-weight:700;color:var(--muted);cursor:pointer;transition:all 0.12s;flex-shrink:0;}
.item-set-btn:hover{border-color:rgba(255,215,0,0.4);color:var(--gold);}
.item-set-btn.set-active{background:rgba(255,215,0,0.12);border-color:rgba(255,215,0,0.4);color:var(--gold);}
.item-none{font-size:10px;color:var(--muted);text-align:center;padding:18px 0;}

/* FORGE (Weapon RNG) */
.forge-body{flex:1;display:grid;grid-template-columns:1fr 1fr;min-height:0;}
.forge-left{border-right:1px solid var(--border);padding:14px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:11px;}
.forge-anvil{font-size:54px;animation:smithFloat 1.5s ease-in-out infinite;}
.forge-reqs{display:flex;flex-direction:column;gap:5px;width:100%;}
.req-row{display:flex;align-items:center;justify-content:space-between;background:var(--surface);border:1px solid var(--border);border-radius:7px;padding:5px 10px;font-size:11px;}
.req-ic{font-size:16px;}
.req-label{flex:1;margin-left:6px;color:var(--text);}
.req-val{font-family:'Bangers',cursive;font-size:13px;}
.req-ok{color:#50dc78;}.req-no{color:#ff6655;}
.forge-rng-btn{background:linear-gradient(135deg,rgba(255,100,50,0.25),rgba(200,50,10,0.15));border:1px solid rgba(255,120,50,0.45);border-radius:10px;padding:8px 24px;color:#ff9966;font-family:'Bangers',cursive;font-size:17px;letter-spacing:2px;cursor:pointer;transition:all 0.15s;}
.forge-rng-btn:hover:not(:disabled){background:linear-gradient(135deg,rgba(255,100,50,0.4),rgba(200,50,10,0.25));transform:translateY(-2px);box-shadow:0 5px 20px rgba(255,100,50,0.3);}
.forge-rng-btn:disabled{opacity:0.3;cursor:not-allowed;transform:none;}
.forge-cost-note{font-size:9px;color:var(--muted);text-align:center;line-height:1.6;}
.forge-right{padding:12px;display:flex;flex-direction:column;gap:5px;overflow-y:auto;}
.sword-card{background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:8px 10px;display:flex;align-items:center;gap:8px;}
.sword-card.equip-sword{border-color:rgba(255,180,0,0.4);background:rgba(255,180,0,0.05);}
.sw-ic{font-size:24px;flex-shrink:0;line-height:1;}
.sw-inf{flex:1;min-width:0;}
.sw-nm{font-weight:700;font-size:11px;color:var(--gold);}
.sw-attr{font-size:9px;color:var(--muted);margin-top:1px;}
.sw-rarity{font-size:8px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;padding:1px 5px;border-radius:99px;display:inline-block;margin-top:2px;}
.sw-equip-btn{background:var(--surface2);border:1px solid var(--border);border-radius:6px;padding:2px 8px;font-size:9px;font-weight:700;color:var(--muted);cursor:pointer;transition:all 0.12s;flex-shrink:0;}
.sw-equip-btn:hover{border-color:rgba(255,215,0,0.4);color:var(--gold);}
.sw-equip-btn.sw-active{background:rgba(255,215,0,0.12);border-color:rgba(255,215,0,0.4);color:var(--gold);}

/* INVENTORY */
.inv-body{flex:1;overflow-y:auto;padding:12px;display:flex;flex-direction:column;gap:12px;}
.inv-section-title{font-family:'Bangers',cursive;font-size:14px;letter-spacing:2px;color:var(--blue);padding-bottom:5px;border-bottom:1px solid var(--border);}
.inv-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(130px,1fr));gap:7px;}
.inv-card{background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:8px 10px;text-align:center;transition:border-color 0.2s,background 0.2s;}
.inv-card.inv-active{border-color:rgba(255,215,0,0.45);background:rgba(255,215,0,0.06);}
.inv-card-ic{font-size:26px;margin-bottom:4px;}
.inv-card-nm{font-size:10px;font-weight:700;color:#c8deff;}
.inv-card-ds{font-size:8px;color:var(--muted);margin-top:2px;}
.inv-card-btn{margin-top:5px;background:var(--surface2);border:1px solid var(--border);border-radius:5px;padding:2px 8px;font-size:8px;font-weight:700;color:var(--muted);cursor:pointer;transition:all 0.12s;}
.inv-card-btn:hover{border-color:rgba(255,215,0,0.4);color:var(--gold);}
.inv-card-btn.inv-set{background:rgba(255,215,0,0.12);border-color:rgba(255,215,0,0.4);color:var(--gold);}
.inv-empty{font-size:11px;color:var(--muted);text-align:center;padding:14px;}

/* VFX */
.floatie{position:fixed;font-family:'Bangers',cursive;font-size:16px;pointer-events:none;animation:floatUp 0.85s ease-out forwards;z-index:9999;letter-spacing:1px;}
@keyframes floatUp{0%{opacity:1;transform:translateY(0) scale(1);}100%{opacity:0;transform:translateY(-70px) scale(0.6);}}
.particle{position:fixed;pointer-events:none;border-radius:50%;animation:pBurst var(--dur,0.8s) ease-out forwards;z-index:9998;}
@keyframes pBurst{0%{transform:translate(0,0) scale(1);opacity:1;}100%{transform:translate(var(--tx),var(--ty)) scale(0);opacity:0;}}
.flash{position:fixed;inset:0;z-index:9997;pointer-events:none;opacity:0;}
.flash.go{animation:flashOut 0.65s ease-out forwards;}
@keyframes flashOut{0%{opacity:0.4;}100%{opacity:0;}}
.toast{position:fixed;bottom:16px;left:50%;transform:translateX(-50%) translateY(65px);background:#09091e;border:1px solid rgba(255,215,0,0.35);border-radius:9px;padding:7px 18px;font-size:11px;font-weight:700;color:var(--gold);z-index:9999;transition:transform 0.27s ease,opacity 0.27s ease;opacity:0;white-space:nowrap;box-shadow:0 0 20px rgba(255,200,0,0.18);}
.toast.show{transform:translateX(-50%) translateY(0);opacity:1;}
.tok-earned{position:fixed;font-family:'Bangers',cursive;font-size:20px;pointer-events:none;z-index:9999;animation:tokFloat 1s ease-out forwards;}
@keyframes tokFloat{0%{opacity:1;transform:translateY(0) scale(1.2);}100%{opacity:0;transform:translateY(-80px) scale(0.7);}}
.fruit-acquired,.item-pop,.weapon-pop,.boss-dead{position:fixed;top:50%;left:50%;transform:translate(-50%,-50%) scale(0.5);z-index:9996;pointer-events:none;text-align:center;opacity:0;}
.fruit-acquired.go,.item-pop.go,.weapon-pop.go,.boss-dead.go{animation:acqAnim 1.6s ease-out forwards;}
@keyframes acqAnim{0%{opacity:0;transform:translate(-50%,-50%) scale(0.4);}20%{opacity:1;transform:translate(-50%,-50%) scale(1.08);}65%{opacity:1;transform:translate(-50%,-50%) scale(1);}100%{opacity:0;transform:translate(-50%,-60%) scale(0.9);}}
.fa-icon{font-size:70px;display:block;filter:drop-shadow(0 0 26px gold);}
.fa-text{font-family:'Bangers',cursive;font-size:20px;letter-spacing:3px;color:var(--gold);text-shadow:0 0 16px rgba(255,200,0,0.8);display:block;margin-top:4px;}
.fa-name{font-family:'Bangers',cursive;font-size:14px;letter-spacing:2px;color:#ffddaa;display:block;margin-top:2px;}
.item-pop-inner,.weapon-pop-inner,.boss-dead-inner{background:rgba(4,4,20,0.92);border-radius:16px;padding:20px 30px;border:2px solid rgba(100,180,255,0.4);}
.weapon-pop-inner{border-color:rgba(255,180,0,0.5);}
.boss-dead-inner{border-color:rgba(255,80,80,0.5);}
</style>
</head>
<body>

<!-- DOODLE BACKGROUNDS (SVG inline) -->
<div class="bg-canvas active" id="bg-default">
<svg viewBox="0 0 1400 900" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
  <rect width="1400" height="900" fill="#07071a"/>
  <circle cx="200" cy="450" r="300" fill="rgba(30,60,180,0.1)"/>
  <circle cx="1200" cy="250" r="250" fill="rgba(120,30,200,0.08)"/>
  <!-- doodle stars -->
  <g stroke="rgba(255,255,255,0.12)" stroke-width="1.5" fill="none">
    <path d="M100,80 L104,92 L116,92 L107,100 L110,112 L100,105 L90,112 L93,100 L84,92 L96,92Z"/>
    <path d="M1300,150 L1303,160 L1313,160 L1306,166 L1308,176 L1300,170 L1292,176 L1294,166 L1287,160 L1297,160Z"/>
    <path d="M700,50 L703,60 L713,60 L706,66 L708,76 L700,70 L692,76 L694,66 L687,60 L697,60Z"/>
  </g>
  <!-- dots -->
  <g fill="rgba(255,255,255,0.15)">
    <circle cx="350" cy="120" r="2"/><circle cx="900" cy="80" r="2"/><circle cx="1100" cy="600" r="2"/>
    <circle cx="50" cy="700" r="2"/><circle cx="450" cy="800" r="2"/><circle cx="1250" cy="750" r="2"/>
  </g>
</svg>
</div>

<div class="bg-canvas" id="bg-grandma">
<svg viewBox="0 0 1400 900" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
  <rect width="1400" height="900" fill="#1a0d05"/>
  <!-- warm kitchen glow -->
  <ellipse cx="300" cy="400" rx="350" ry="300" fill="rgba(180,100,40,0.2)"/>
  <ellipse cx="1100" cy="600" rx="280" ry="220" fill="rgba(220,140,60,0.12)"/>
  <!-- doodle curtains top -->
  <path d="M0,0 Q100,80 200,30 Q300,80 400,20 Q500,80 600,25 Q700,80 800,20" stroke="rgba(220,160,80,0.3)" stroke-width="3" fill="rgba(180,100,40,0.1)"/>
  <!-- doodle kitchen tiles -->
  <g stroke="rgba(200,140,80,0.12)" stroke-width="1" fill="none">
    <rect x="0" y="750" width="1400" height="150" fill="rgba(160,90,40,0.15)"/>
    <line x1="0" y1="770" x2="1400" y2="770"/><line x1="0" y1="810" x2="1400" y2="810"/><line x1="0" y1="850" x2="1400" y2="850"/>
    <line x1="60" y1="750" x2="60" y2="900"/><line x1="120" y1="750" x2="120" y2="900"/><line x1="180" y1="750" x2="180" y2="900"/>
    <line x1="240" y1="750" x2="240" y2="900"/><line x1="300" y1="750" x2="300" y2="900"/><line x1="360" y1="750" x2="360" y2="900"/>
    <line x1="420" y1="750" x2="420" y2="900"/><line x1="480" y1="750" x2="480" y2="900"/><line x1="540" y1="750" x2="540" y2="900"/>
    <line x1="600" y1="750" x2="600" y2="900"/><line x1="660" y1="750" x2="660" y2="900"/><line x1="720" y1="750" x2="720" y2="900"/>
    <line x1="780" y1="750" x2="780" y2="900"/><line x1="840" y1="750" x2="840" y2="900"/><line x1="900" y1="750" x2="900" y2="900"/>
    <line x1="960" y1="750" x2="960" y2="900"/><line x1="1020" y1="750" x2="1020" y2="900"/><line x1="1080" y1="750" x2="1080" y2="900"/>
    <line x1="1140" y1="750" x2="1140" y2="900"/><line x1="1200" y1="750" x2="1200" y2="900"/><line x1="1260" y1="750" x2="1260" y2="900"/>
    <line x1="1320" y1="750" x2="1320" y2="900"/><line x1="1380" y1="750" x2="1380" y2="900"/>
  </g>
  <!-- doodle cookie jars -->
  <g stroke="rgba(220,160,80,0.25)" stroke-width="2" fill="none">
    <ellipse cx="80" cy="700" rx="30" ry="40"/><rect x="50" y="655" width="60" height="10" rx="5"/>
    <ellipse cx="80" cy="700" rx="15" ry="8" fill="rgba(180,100,40,0.2)"/>
    <circle cx="80" cy="660" r="8" fill="rgba(220,140,60,0.3)"/>
    <ellipse cx="1320" cy="700" rx="30" ry="40"/><rect x="1290" y="655" width="60" height="10" rx="5"/>
    <circle cx="1320" cy="660" r="8" fill="rgba(220,140,60,0.3)"/>
  </g>
  <!-- doodle oven -->
  <g stroke="rgba(200,120,60,0.2)" stroke-width="2" fill="rgba(120,60,20,0.1)">
    <rect x="1150" y="500" width="200" height="220" rx="10"/>
    <rect x="1170" y="520" width="160" height="120" rx="8"/>
    <circle cx="1190" cy="680" r="15"/><circle cx="1250" cy="680" r="15"/><circle cx="1310" cy="680" r="15"/>
  </g>
  <!-- floating cookies doodles -->
  <g fill="rgba(220,160,80,0.18)" stroke="rgba(200,140,60,0.2)" stroke-width="1">
    <circle cx="600" cy="200" r="25"/><circle cx="595" cy="198" r="4"/><circle cx="610" cy="212" r="3"/><circle cx="585" cy="215" r="5"/>
    <circle cx="900" cy="350" r="20"/><circle cx="895" cy="348" r="3"/><circle cx="908" cy="358" r="4"/>
  </g>
  <!-- doodle text "Grandma's Kitchen" style wavy lines -->
  <path d="M200,100 Q250,90 300,100 Q350,110 400,100" stroke="rgba(220,160,80,0.2)" stroke-width="2" fill="none"/>
</svg>
</div>

<div class="bg-canvas" id="bg-christmas">
<svg viewBox="0 0 1400 900" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
  <rect width="1400" height="900" fill="#030d03"/>
  <ellipse cx="250" cy="400" rx="320" ry="280" fill="rgba(20,80,20,0.3)"/>
  <ellipse cx="1150" cy="200" rx="250" ry="200" fill="rgba(180,20,20,0.2)"/>
  <ellipse cx="700" cy="820" rx="400" ry="120" fill="rgba(200,220,255,0.08)"/>
  <!-- doodle trees -->
  <g stroke="rgba(40,160,40,0.3)" stroke-width="2" fill="none">
    <path d="M100,700 L100,400 M60,580 L100,520 L140,580 M50,640 L100,560 L150,640 M40,700 L100,600 L160,700"/>
    <path d="M1300,700 L1300,420 M1260,600 L1300,540 L1340,600 M1250,660 L1300,580 L1350,660 M1240,720 L1300,620 L1360,720"/>
    <path d="M700,850 L700,600 M665,730 L700,675 L735,730 M655,790 L700,720 L745,790 M645,850 L700,760 L755,850"/>
  </g>
  <!-- doodle snow -->
  <g fill="rgba(220,240,255,0.25)">
    <circle cx="150" cy="200" r="4"/><circle cx="400" cy="120" r="3"/><circle cx="700" cy="80" r="5"/>
    <circle cx="1000" cy="150" r="4"/><circle cx="1250" cy="100" r="3"/><circle cx="50" cy="350" r="3"/>
    <circle cx="800" cy="250" r="4"/><circle cx="1100" cy="320" r="3"/><circle cx="300" cy="50" r="5"/>
    <circle cx="550" cy="180" r="3"/><circle cx="1350" cy="280" r="4"/><circle cx="900" cy="60" r="3"/>
  </g>
  <!-- snowflake doodles -->
  <g stroke="rgba(200,220,255,0.3)" stroke-width="1.5" fill="none">
    <line x1="200" y1="300" x2="200" y2="340"/><line x1="180" y1="320" x2="220" y2="320"/>
    <line x1="186" y1="306" x2="214" y2="334"/><line x1="214" y1="306" x2="186" y2="334"/>
    <line x1="1000" y1="500" x2="1000" y2="540"/><line x1="980" y1="520" x2="1020" y2="520"/>
    <line x1="986" y1="506" x2="1014" y2="534"/><line x1="1014" y1="506" x2="986" y2="534"/>
  </g>
  <!-- ornament doodles -->
  <g stroke="rgba(220,60,60,0.3)" stroke-width="1.5" fill="rgba(200,30,30,0.15)">
    <circle cx="120" cy="550" r="12"/><circle cx="150" cy="600" r="10"/>
    <circle cx="1280" cy="580" r="12"/><circle cx="1250" cy="630" r="10"/>
    <circle cx="680" cy="680" r="12"/><circle cx="720" cy="720" r="10"/>
  </g>
  <!-- doodle lights string -->
  <path d="M0,60 Q100,80 200,55 Q300,80 400,50 Q500,80 600,55 Q700,80 800,50 Q900,80 1000,55 Q1100,80 1200,50 Q1300,80 1400,55" stroke="rgba(255,200,80,0.25)" stroke-width="1.5" fill="none"/>
  <g fill="rgba(255,200,80,0.4)"><circle cx="50" cy="70" r="4"/><circle cx="200" cy="55" r="4"/><circle cx="400" cy="50" r="4"/><circle cx="600" cy="55" r="4"/><circle cx="800" cy="50" r="4"/><circle cx="1000" cy="55" r="4"/><circle cx="1200" cy="50" r="4"/></g>
</svg>
</div>

<div class="bg-canvas" id="bg-workshop">
<svg viewBox="0 0 1400 900" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
  <rect width="1400" height="900" fill="#100a03"/>
  <ellipse cx="400" cy="450" rx="350" ry="300" fill="rgba(80,50,20,0.25)"/>
  <ellipse cx="1100" cy="300" rx="280" ry="220" fill="rgba(180,120,40,0.15)"/>
  <!-- riveted metal plates doodle -->
  <g stroke="rgba(160,100,40,0.2)" stroke-width="1.5" fill="none">
    <rect x="0" y="0" width="400" height="300"/><rect x="400" y="0" width="400" height="300"/>
    <rect x="800" y="0" width="300" height="300"/><rect x="1100" y="0" width="300" height="300"/>
    <rect x="0" y="300" width="350" height="300"/><rect x="350" y="300" width="350" height="300"/>
    <rect x="700" y="300" width="350" height="300"/><rect x="1050" y="300" width="350" height="300"/>
  </g>
  <!-- rivet circles -->
  <g fill="rgba(180,120,50,0.25)">
    <circle cx="20" cy="20" r="5"/><circle cx="380" cy="20" r="5"/><circle cx="20" cy="280" r="5"/><circle cx="380" cy="280" r="5"/>
    <circle cx="420" cy="20" r="5"/><circle cx="780" cy="20" r="5"/><circle cx="420" cy="280" r="5"/><circle cx="780" cy="280" r="5"/>
    <circle cx="820" cy="20" r="5"/><circle cx="1090" cy="20" r="5"/>
    <circle cx="1120" cy="20" r="5"/><circle cx="1380" cy="20" r="5"/>
  </g>
  <!-- doodle gears -->
  <g stroke="rgba(200,140,60,0.25)" stroke-width="2" fill="none">
    <circle cx="150" cy="750" r="60"/><circle cx="150" cy="750" r="45"/>
    <line x1="150" y1="685" x2="150" y2="670"/><line x1="150" y1="815" x2="150" y2="830"/>
    <line x1="85" y1="750" x2="70" y2="750"/><line x1="215" y1="750" x2="230" y2="750"/>
    <line x1="104" y1="704" x2="93" y2="693"/><line x1="196" y1="796" x2="207" y2="807"/>
    <line x1="196" y1="704" x2="207" y2="693"/><line x1="104" y1="796" x2="93" y2="807"/>
    <circle cx="1250" cy="750" r="50"/><circle cx="1250" cy="750" r="37"/>
    <line x1="1250" y1="695" x2="1250" y2="682"/><line x1="1250" y1="805" x2="1250" y2="818"/>
    <line x1="1195" y1="750" x2="1182" y2="750"/><line x1="1305" y1="750" x2="1318" y2="750"/>
  </g>
  <!-- doodle tools -->
  <g stroke="rgba(200,150,80,0.3)" stroke-width="2" fill="none">
    <line x1="50" y1="400" x2="80" y2="370"/><rect x="75" y="355" width="20" height="30" rx="4"/>
    <line x1="1350" y1="400" x2="1320" y2="370"/><rect x="1305" y="355" width="20" height="30" rx="4"/>
  </g>
  <!-- cargo crates -->
  <g stroke="rgba(160,100,40,0.2)" stroke-width="1.5" fill="rgba(100,60,20,0.12)">
    <rect x="900" y="700" width="100" height="80" rx="5"/>
    <line x1="900" y1="740" x2="1000" y2="740"/>
    <line x1="950" y1="700" x2="950" y2="780"/>
    <rect x="1050" y="720" width="80" height="70" rx="5"/>
    <line x1="1050" y1="755" x2="1130" y2="755"/>
    <line x1="1090" y1="720" x2="1090" y2="790"/>
  </g>
</svg>
</div>

<div class="bg-canvas" id="bg-boat">
<svg viewBox="0 0 1400 900" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
  <rect width="1400" height="900" fill="#010810"/>
  <ellipse cx="700" cy="300" rx="500" ry="280" fill="rgba(10,60,140,0.3)"/>
  <ellipse cx="200" cy="750" rx="300" ry="150" fill="rgba(20,100,180,0.15)"/>
  <!-- doodle ocean waves -->
  <g stroke="rgba(40,120,200,0.25)" stroke-width="2" fill="none">
    <path d="M0,600 Q100,570 200,600 Q300,630 400,600 Q500,570 600,600 Q700,630 800,600 Q900,570 1000,600 Q1100,630 1200,600 Q1300,570 1400,600"/>
    <path d="M0,650 Q100,620 200,650 Q300,680 400,650 Q500,620 600,650 Q700,680 800,650 Q900,620 1000,650 Q1100,680 1200,650 Q1300,620 1400,650"/>
    <path d="M0,700 Q100,670 200,700 Q300,730 400,700 Q500,670 600,700 Q700,730 800,700 Q900,670 1000,700 Q1100,730 1200,700 Q1300,670 1400,700"/>
    <path d="M0,750 Q100,720 200,750 Q300,780 400,750 Q500,720 600,750 Q700,780 800,750 Q900,720 1000,750 Q1100,780 1200,750 Q1300,720 1400,750"/>
  </g>
  <!-- doodle boat -->
  <g stroke="rgba(150,120,80,0.3)" stroke-width="2" fill="none">
    <path d="M500,550 Q700,580 900,550 L850,650 Q700,680 550,650Z" fill="rgba(100,70,30,0.2)"/>
    <line x1="700" y1="550" x2="700" y2="350"/>
    <path d="M700,350 L700,470 L820,420Z" fill="rgba(220,220,200,0.15)"/>
    <path d="M700,360 L700,460 L600,410Z" fill="rgba(220,220,200,0.1)"/>
    <line x1="550" y1="550" x2="500" y2="550"/><line x1="850" y1="550" x2="900" y2="550"/>
  </g>
  <!-- doodle fish doodle -->
  <g stroke="rgba(100,180,220,0.2)" stroke-width="1.5" fill="none">
    <path d="M150,700 Q180,690 200,700 Q180,710 150,700Z M140,700 L150,695 L150,705Z"/>
    <path d="M1200,650 Q1230,640 1250,650 Q1230,660 1200,650Z M1190,650 L1200,645 L1200,655Z"/>
  </g>
  <!-- stars on water reflection doodle -->
  <g fill="rgba(100,160,255,0.2)">
    <circle cx="200" cy="500" r="2"/><circle cx="500" cy="480" r="2"/><circle cx="800" cy="500" r="2"/>
    <circle cx="1100" cy="480" r="2"/><circle cx="350" cy="520" r="3"/><circle cx="650" cy="510" r="2"/>
  </g>
  <!-- anchor doodle -->
  <g stroke="rgba(150,180,220,0.25)" stroke-width="2" fill="none">
    <circle cx="100" cy="200" r="20"/><line x1="100" y1="220" x2="100" y2="280"/>
    <path d="M100,280 Q80,260 70,280 M100,280 Q120,260 130,280"/>
    <line x1="80" y1="200" x2="120" y2="200"/>
    <circle cx="1300" cy="300" r="16"/><line x1="1300" y1="316" x2="1300" y2="366"/>
    <path d="M1300,366 Q1283,350 1275,366 M1300,366 Q1317,350 1325,366"/>
    <line x1="1284" y1="300" x2="1316" y2="300"/>
  </g>
</svg>
</div>

<div class="bg-canvas" id="bg-bakery">
<svg viewBox="0 0 1400 900" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
  <rect width="1400" height="900" fill="#120800"/>
  <ellipse cx="350" cy="450" rx="350" ry="300" fill="rgba(220,140,60,0.22)"/>
  <ellipse cx="1050" cy="550" rx="280" ry="220" fill="rgba(200,80,30,0.15)"/>
  <!-- doodle shelves -->
  <g stroke="rgba(200,140,80,0.2)" stroke-width="2.5" fill="none">
    <line x1="0" y1="250" x2="350" y2="250"/><line x1="0" y1="430" x2="350" y2="430"/>
    <line x1="0" y1="610" x2="350" y2="610"/>
    <line x1="1050" y1="220" x2="1400" y2="220"/>
    <line x1="1050" y1="400" x2="1400" y2="400"/>
    <line x1="1050" y1="580" x2="1400" y2="580"/>
  </g>
  <!-- doodle bread/pastry on shelves -->
  <g stroke="rgba(220,160,80,0.3)" stroke-width="1.5" fill="rgba(180,100,40,0.18)">
    <!-- baguettes -->
    <ellipse cx="80" cy="248" rx="50" ry="10"/><ellipse cx="180" cy="248" rx="45" ry="10"/>
    <!-- round breads -->
    <circle cx="80" cy="428" r="18"/><circle cx="130" cy="428" r="15"/><circle cx="175" cy="428" r="18"/>
    <!-- croissants doodle -->
    <path d="M60,608 Q80,590 100,608 Q90,625 70,620Z"/>
    <path d="M130,608 Q150,590 170,608 Q160,625 140,620Z"/>
    <path d="M200,608 Q220,590 240,608 Q230,625 210,620Z"/>
    <!-- right shelf breads -->
    <circle cx="1100" cy="218" r="20"/><circle cx="1150" cy="218" r="16"/><circle cx="1200" cy="218" r="20"/>
    <ellipse cx="1280" cy="218" rx="55" ry="12"/><ellipse cx="1350" cy="218" rx="40" ry="10"/>
    <circle cx="1100" cy="398" r="18"/><circle cx="1155" cy="398" r="15"/>
    <path d="M1200,398 Q1220,380 1240,398 Q1230,415 1210,410Z"/>
    <path d="M1260,398 Q1280,380 1300,398 Q1290,415 1270,410Z"/>
  </g>
  <!-- doodle oven window -->
  <g stroke="rgba(220,120,50,0.3)" stroke-width="2" fill="rgba(100,50,10,0.2)">
    <rect x="550" y="600" width="300" height="200" rx="15"/>
    <rect x="570" y="620" width="260" height="160" rx="10"/>
    <circle cx="680" cy="700" r="50" fill="rgba(200,80,20,0.2)"/>
    <ellipse cx="700" cy="700" rx="30" ry="35" fill="rgba(220,100,30,0.25)"/>
  </g>
  <!-- steam wisps doodle -->
  <g stroke="rgba(255,200,150,0.2)" stroke-width="1.5" fill="none">
    <path d="M620,590 Q625,560 618,530 Q611,500 618,470"/>
    <path d="M680,590 Q685,555 678,520 Q671,485 678,450"/>
    <path d="M740,590 Q745,560 738,530 Q731,500 738,470"/>
  </g>
  <!-- price tags doodle -->
  <g stroke="rgba(220,160,80,0.2)" stroke-width="1" fill="rgba(180,100,40,0.1)">
    <rect x="50" y="200" width="40" height="25" rx="3"/>
    <rect x="110" y="200" width="40" height="25" rx="3"/>
    <rect x="1080" y="168" width="40" height="25" rx="3"/>
  </g>
</svg>
</div>

<div class="bg-canvas" id="bg-chinese">
<svg viewBox="0 0 1400 900" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
  <rect width="1400" height="900" fill="#0d0202"/>
  <ellipse cx="250" cy="350" rx="320" ry="280" fill="rgba(180,20,20,0.25)"/>
  <ellipse cx="1150" cy="600" rx="260" ry="200" fill="rgba(200,150,10,0.2)"/>
  <!-- doodle red lanterns -->
  <g stroke="rgba(220,60,60,0.5)" stroke-width="2" fill="rgba(180,20,20,0.3)">
    <!-- lantern 1 -->
    <ellipse cx="200" cy="150" rx="30" ry="45"/>
    <rect x="196" y="104" width="8" height="12"/><rect x="196" y="191" width="8" height="12"/>
    <line x1="200" y1="116" x2="200" y2="60"/>
    <g stroke="rgba(220,180,0,0.5)" stroke-width="1"><line x1="200" y1="203" x2="188" y2="240"/><line x1="200" y1="203" x2="200" y2="245"/><line x1="200" y1="203" x2="212" y2="240"/></g>
    <!-- lantern 2 -->
    <ellipse cx="500" cy="120" rx="25" ry="38"/>
    <rect x="497" y="81" width="6" height="10"/><rect x="497" y="158" width="6" height="10"/>
    <line x1="500" y1="91" x2="500" y2="50"/>
    <g stroke="rgba(220,180,0,0.5)" stroke-width="1"><line x1="500" y1="168" x2="490" y2="200"/><line x1="500" y1="168" x2="500" y2="205"/><line x1="500" y1="168" x2="510" y2="200"/></g>
    <!-- lantern 3 -->
    <ellipse cx="900" cy="100" rx="28" ry="42"/>
    <rect x="896" y="57" width="8" height="12"/><rect x="896" y="142" width="8" height="12"/>
    <line x1="900" y1="69" x2="900" y2="30"/>
    <g stroke="rgba(220,180,0,0.5)" stroke-width="1"><line x1="900" y1="154" x2="888" y2="190"/><line x1="900" y1="154" x2="900" y2="195"/><line x1="900" y1="154" x2="912" y2="190"/></g>
    <!-- lantern 4 -->
    <ellipse cx="1200" cy="160" rx="32" ry="48"/>
    <rect x="1196" y="111" width="8" height="14"/><rect x="1196" y="208" width="8" height="14"/>
    <line x1="1200" y1="125" x2="1200" y2="70"/>
    <g stroke="rgba(220,180,0,0.5)" stroke-width="1"><line x1="1200" y1="222" x2="1185" y2="265"/><line x1="1200" y1="222" x2="1200" y2="270"/><line x1="1200" y1="222" x2="1215" y2="265"/></g>
  </g>
  <!-- lantern connecting rope -->
  <path d="M200,60 Q350,40 500,50 Q700,30 900,30 Q1050,30 1200,70" stroke="rgba(180,60,60,0.3)" stroke-width="1.5" fill="none"/>
  <!-- doodle chinese pattern border -->
  <g stroke="rgba(200,140,20,0.2)" stroke-width="1.5" fill="none">
    <rect x="10" y="10" width="200" height="200" rx="5"/>
    <rect x="25" y="25" width="170" height="170" rx="5"/>
    <path d="M10,110 L25,110 M180,110 L210,110 M110,10 L110,25 M110,180 L110,210"/>
    <rect x="1190" y="700" width="200" height="190" rx="5"/>
    <rect x="1205" y="715" width="170" height="160" rx="5"/>
  </g>
  <!-- doodle chopsticks -->
  <g stroke="rgba(180,120,60,0.3)" stroke-width="2">
    <line x1="1100" y1="800" x2="1140" y2="880"/>
    <line x1="1115" y1="800" x2="1155" y2="880"/>
    <line x1="250" y1="800" x2="290" y2="880"/>
    <line x1="265" y1="800" x2="305" y2="880"/>
  </g>
  <!-- doodle lucky coins -->
  <g stroke="rgba(220,180,0,0.3)" stroke-width="1.5" fill="rgba(180,140,0,0.12)">
    <circle cx="700" cy="800" r="22"/><circle cx="700" cy="800" r="8"/>
    <circle cx="750" cy="820" r="18"/><circle cx="750" cy="820" r="6"/>
    <circle cx="660" cy="830" r="15"/><circle cx="660" cy="830" r="5"/>
  </g>
  <!-- doodle clouds for atmosphere -->
  <g stroke="rgba(200,100,100,0.15)" stroke-width="1.5" fill="none">
    <path d="M50,400 Q80,385 110,400 Q130,390 150,400 Q140,420 80,420Z"/>
    <path d="M1300,350 Q1330,335 1360,350 Q1380,340 1400,350 Q1390,370 1330,370Z"/>
  </g>
</svg>
</div>

<div class="bg-canvas" id="bg-jungle">
<svg viewBox="0 0 1400 900" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
  <rect width="1400" height="900" fill="#010d01"/>
  <ellipse cx="300" cy="500" rx="350" ry="350" fill="rgba(20,100,20,0.3)"/>
  <ellipse cx="1100" cy="300" rx="280" ry="250" fill="rgba(60,140,40,0.18)"/>
  <!-- doodle jungle leaves -->
  <g stroke="rgba(40,160,40,0.3)" stroke-width="2" fill="rgba(20,100,20,0.15)">
    <path d="M0,300 Q100,200 150,300 Q100,350 0,320Z"/>
    <path d="M0,500 Q120,380 170,480 Q120,540 0,520Z"/>
    <path d="M0,700 Q80,600 130,700 Q80,750 0,720Z"/>
    <path d="M1400,250 Q1280,150 1240,250 Q1280,300 1400,270Z"/>
    <path d="M1400,500 Q1260,380 1220,480 Q1260,540 1400,520Z"/>
    <path d="M1400,750 Q1300,650 1260,750 Q1300,800 1400,770Z"/>
    <!-- top canopy -->
    <path d="M200,0 Q300,80 250,160 Q180,80 200,0Z"/>
    <path d="M500,0 Q620,100 560,200 Q480,100 500,0Z"/>
    <path d="M800,0 Q920,80 860,180 Q780,80 800,0Z"/>
    <path d="M1100,0 Q1220,100 1160,200 Q1080,100 1100,0Z"/>
  </g>
  <!-- doodle vines -->
  <g stroke="rgba(60,140,40,0.2)" stroke-width="1.5" fill="none">
    <path d="M150,0 Q130,100 160,200 Q140,300 170,400 Q150,500 180,600"/>
    <path d="M1250,0 Q1270,100 1240,200 Q1260,300 1230,400"/>
    <path d="M700,0 Q720,80 700,160 Q680,240 700,320"/>
  </g>
  <!-- doodle flowers -->
  <g stroke="rgba(180,220,60,0.3)" stroke-width="1.5" fill="rgba(120,180,20,0.15)">
    <circle cx="300" cy="750" r="15"/><circle cx="285" cy="735" r="8"/><circle cx="315" cy="735" r="8"/>
    <circle cx="300" cy="768" r="8"/><circle cx="283" cy="760" r="7"/><circle cx="317" cy="760" r="7"/>
    <circle cx="1050" cy="800" r="12"/><circle cx="1038" cy="788" r="6"/><circle cx="1062" cy="788" r="6"/>
    <circle cx="1050" cy="812" r="6"/><circle cx="1036" cy="807" r="5"/><circle cx="1064" cy="807" r="5"/>
  </g>
  <!-- doodle fireflies -->
  <g fill="rgba(200,240,100,0.4)">
    <circle cx="600" cy="400" r="3"/><circle cx="750" cy="350" r="3"/><circle cx="900" cy="450" r="3"/>
    <circle cx="400" cy="600" r="3"/><circle cx="1000" cy="600" r="3"/>
  </g>
</svg>
</div>

<div class="bg-canvas" id="bg-volcano">
<svg viewBox="0 0 1400 900" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
  <rect width="1400" height="900" fill="#0d0200"/>
  <ellipse cx="700" cy="750" rx="500" ry="200" fill="rgba(220,60,10,0.3)"/>
  <ellipse cx="300" cy="300" rx="280" ry="220" fill="rgba(180,100,10,0.2)"/>
  <!-- doodle volcano -->
  <g stroke="rgba(200,80,20,0.3)" stroke-width="2" fill="rgba(100,30,5,0.2)">
    <path d="M500,900 L620,500 L700,450 L780,500 L900,900Z"/>
    <path d="M620,500 Q700,440 780,500"/>
  </g>
  <!-- lava flow doodle -->
  <g stroke="rgba(255,100,20,0.35)" stroke-width="3" fill="none">
    <path d="M680,460 Q690,520 670,580 Q680,640 660,700 Q670,760 650,820"/>
    <path d="M720,460 Q730,520 710,580 Q720,640 700,700"/>
  </g>
  <!-- ember sparks doodle -->
  <g fill="rgba(255,150,50,0.35)">
    <circle cx="600" cy="300" r="3"/><circle cx="650" cy="250" r="4"/><circle cx="700" cy="220" r="3"/>
    <circle cx="750" cy="260" r="4"/><circle cx="800" cy="300" r="3"/>
    <circle cx="580" cy="200" r="2"/><circle cx="820" cy="200" r="2"/>
    <circle cx="630" cy="160" r="3"/><circle cx="770" cy="170" r="3"/>
  </g>
  <!-- doodle rocks -->
  <g stroke="rgba(160,80,30,0.25)" stroke-width="2" fill="rgba(80,30,10,0.2)">
    <polygon points="50,800 130,720 220,800 180,880 80,880"/>
    <polygon points="1150,780 1250,700 1350,780 1320,880 1200,880"/>
    <polygon points="350,850 420,800 500,850 480,900 380,900"/>
  </g>
  <!-- doodle lava cracks in ground -->
  <g stroke="rgba(255,80,10,0.2)" stroke-width="1.5" fill="none">
    <path d="M0,850 Q100,830 200,850 Q250,840 300,855"/>
    <path d="M400,870 Q500,855 600,870 Q650,860 700,875"/>
    <path d="M800,850 Q900,835 1000,850 Q1050,840 1100,855"/>
    <path d="M1150,870 Q1250,855 1350,870 Q1380,862 1400,870"/>
  </g>
  <!-- smoke wisps doodle -->
  <g stroke="rgba(180,100,50,0.2)" stroke-width="2" fill="none">
    <path d="M680,440 Q660,380 680,320 Q660,260 680,200"/>
    <path d="M720,440 Q740,380 720,320 Q740,260 720,200"/>
    <path d="M700,440 Q710,370 700,300"/>
  </g>
</svg>
</div>

<div class="bg-canvas" id="bg-space">
<svg viewBox="0 0 1400 900" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
  <rect width="1400" height="900" fill="#000008"/>
  <ellipse cx="400" cy="400" rx="350" ry="300" fill="rgba(60,20,180,0.25)"/>
  <ellipse cx="1100" cy="600" rx="280" ry="220" fill="rgba(180,40,220,0.15)"/>
  <!-- doodle stars of all sizes -->
  <g fill="rgba(255,255,255,0.6)">
    <circle cx="100" cy="80" r="1.5"/><circle cx="250" cy="50" r="1"/><circle cx="400" cy="120" r="2"/>
    <circle cx="600" cy="40" r="1.5"/><circle cx="800" cy="90" r="1"/><circle cx="950" cy="60" r="2"/>
    <circle cx="1100" cy="100" r="1.5"/><circle cx="1300" cy="50" r="1"/><circle cx="50" cy="250" r="1"/>
    <circle cx="180" cy="300" r="2"/><circle cx="350" cy="280" r="1"/><circle cx="550" cy="320" r="1.5"/>
    <circle cx="750" cy="200" r="1"/><circle cx="1000" cy="280" r="2"/><circle cx="1200" cy="220" r="1.5"/>
    <circle cx="1380" cy="300" r="1"/><circle cx="80" cy="450" r="2"/><circle cx="300" cy="500" r="1"/>
    <circle cx="500" cy="480" r="1.5"/><circle cx="700" cy="520" r="1"/><circle cx="900" cy="460" r="2"/>
    <circle cx="1150" cy="480" r="1.5"/><circle cx="1350" cy="520" r="1"/><circle cx="150" cy="650" r="2"/>
    <circle cx="450" cy="700" r="1"/><circle cx="700" cy="680" r="1.5"/><circle cx="950" cy="720" r="1"/>
    <circle cx="1200" cy="680" r="2"/><circle cx="1370" cy="660" r="1.5"/>
  </g>
  <!-- doodle constellation lines -->
  <g stroke="rgba(150,150,255,0.18)" stroke-width="1" fill="none">
    <line x1="100" y1="80" x2="250" y2="50"/><line x1="250" y1="50" x2="400" y2="120"/>
    <line x1="400" y1="120" x2="600" y2="40"/><line x1="600" y1="40" x2="800" y2="90"/>
    <line x1="100" y1="80" x2="180" y2="300"/><line x1="400" y1="120" x2="350" y2="280"/>
  </g>
  <!-- doodle planet -->
  <g stroke="rgba(150,100,255,0.3)" stroke-width="2" fill="rgba(80,40,180,0.2)">
    <circle cx="1200" cy="180" r="80"/>
    <ellipse cx="1200" cy="180" rx="130" ry="25"/>
    <!-- planet bands -->
    <path d="M1130,160 Q1200,150 1270,160" stroke="rgba(180,140,255,0.3)" stroke-width="1.5" fill="none"/>
    <path d="M1128,190 Q1200,180 1272,190" stroke="rgba(180,140,255,0.3)" stroke-width="1.5" fill="none"/>
  </g>
  <!-- doodle rocket -->
  <g stroke="rgba(200,200,255,0.25)" stroke-width="1.5" fill="rgba(100,100,200,0.15)">
    <path d="M150,600 Q160,560 170,520 Q180,560 190,600Z"/>
    <rect x="153" y="600" width="34" height="50" rx="5"/>
    <path d="M145,650 L153,640 L153,660Z"/>
    <path d="M195,650 L187,640 L187,660Z"/>
    <ellipse cx="170" cy="630" rx="8" ry="8" fill="rgba(150,200,255,0.3)"/>
    <!-- exhaust -->
    <path d="M158,700 Q170,720 182,700" stroke="rgba(255,150,50,0.3)" fill="rgba(255,100,20,0.15)"/>
  </g>
  <!-- doodle nebula wisps -->
  <g stroke="rgba(180,80,220,0.15)" stroke-width="3" fill="none">
    <path d="M600,400 Q700,350 800,420 Q900,480 1000,440"/>
    <path d="M500,500 Q600,460 700,510 Q800,560 900,520"/>
  </g>
</svg>
</div>

<div class="bg-canvas" id="bg-desert">
<svg viewBox="0 0 1400 900" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
  <rect width="1400" height="900" fill="#0d0900"/>
  <!-- gradient sky to sand -->
  <rect width="1400" height="500" fill="rgba(200,130,20,0.08)"/>
  <ellipse cx="700" cy="400" rx="600" ry="250" fill="rgba(200,160,40,0.25)"/>
  <!-- doodle dunes -->
  <g stroke="rgba(180,140,40,0.25)" stroke-width="2" fill="rgba(140,100,20,0.15)">
    <path d="M0,600 Q350,450 700,550 Q1050,650 1400,550 L1400,900 L0,900Z"/>
    <path d="M0,700 Q250,600 600,650 Q950,700 1400,650 L1400,900 L0,900Z"/>
  </g>
  <!-- doodle cacti -->
  <g stroke="rgba(100,160,60,0.3)" stroke-width="2.5" fill="none">
    <line x1="150" y1="700" x2="150" y2="500"/>
    <line x1="150" y1="560" x2="100" y2="520"/><line x1="100" y1="520" x2="100" y2="490"/>
    <line x1="150" y1="600" x2="200" y2="560"/><line x1="200" y1="560" x2="200" y2="530"/>
    <line x1="1200" y1="680" x2="1200" y2="500"/>
    <line x1="1200" y1="550" x2="1150" y2="510"/><line x1="1150" y1="510" x2="1150" y2="485"/>
    <line x1="1200" y1="590" x2="1250" y2="550"/><line x1="1250" y1="550" x2="1250" y2="525"/>
  </g>
  <!-- doodle sun -->
  <g stroke="rgba(220,180,50,0.3)" stroke-width="2" fill="rgba(220,160,20,0.2)">
    <circle cx="700" cy="150" r="60"/>
    <line x1="700" y1="70" x2="700" y2="50"/><line x1="700" y1="230" x2="700" y2="250"/>
    <line x1="620" y1="150" x2="600" y2="150"/><line x1="780" y1="150" x2="800" y2="150"/>
    <line x1="643" y1="93" x2="629" y2="79"/><line x1="757" y1="207" x2="771" y2="221"/>
    <line x1="757" y1="93" x2="771" y2="79"/><line x1="643" y1="207" x2="629" y2="221"/>
  </g>
  <!-- doodle pyramids -->
  <g stroke="rgba(200,160,60,0.2)" stroke-width="2" fill="rgba(140,100,20,0.15)">
    <polygon points="200,700 350,400 500,700"/>
    <polygon points="900,700 1020,480 1140,700"/>
  </g>
  <!-- heat shimmer lines doodle -->
  <g stroke="rgba(220,160,40,0.12)" stroke-width="1.5" fill="none">
    <path d="M0,480 Q100,470 200,480 Q300,490 400,480 Q500,470 600,480 Q700,490 800,480 Q900,470 1000,480 Q1100,490 1200,480 Q1300,470 1400,480"/>
    <path d="M0,510 Q100,500 200,510 Q300,520 400,510 Q500,500 600,510 Q700,520 800,510 Q900,500 1000,510"/>
  </g>
</svg>
</div>

<div class="bg-canvas" id="bg-pirate">
<svg viewBox="0 0 1400 900" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
  <rect width="1400" height="900" fill="#030608"/>
  <ellipse cx="350" cy="400" rx="320" ry="280" fill="rgba(20,60,120,0.25)"/>
  <ellipse cx="1050" cy="600" rx="260" ry="200" fill="rgba(150,80,10,0.2)"/>
  <!-- dark ocean -->
  <g stroke="rgba(30,80,140,0.25)" stroke-width="2" fill="none">
    <path d="M0,550 Q100,520 200,550 Q300,580 400,550 Q500,520 600,550 Q700,580 800,550 Q900,520 1000,550 Q1100,580 1200,550 Q1300,520 1400,550"/>
    <path d="M0,620 Q100,590 200,620 Q300,650 400,620 Q500,590 600,620 Q700,650 800,620 Q900,590 1000,620 Q1100,650 1200,620 Q1300,590 1400,620"/>
    <path d="M0,700 Q100,670 200,700 Q300,730 400,700 Q500,670 600,700 Q700,730 800,700 Q900,670 1000,700 Q1100,730 1200,700 Q1300,670 1400,700"/>
  </g>
  <!-- doodle ship silhouette -->
  <g stroke="rgba(100,80,40,0.3)" stroke-width="2" fill="rgba(60,40,15,0.2)">
    <path d="M400,550 Q700,580 1000,550 L950,650 Q700,680 450,650Z"/>
    <!-- mast -->
    <line x1="700" y1="550" x2="700" y2="280"/>
    <line x1="550" y1="550" x2="550" y2="350"/>
    <!-- sails -->
    <path d="M700,290 L700,430 L830,380Z" fill="rgba(200,180,150,0.12)"/>
    <path d="M700,300 L700,420 L590,370Z" fill="rgba(200,180,150,0.1)"/>
    <path d="M550,360 L550,450 L640,410Z" fill="rgba(200,180,150,0.1)"/>
    <!-- flags -->
    <path d="M700,280 L730,295 L700,310Z" fill="rgba(50,50,50,0.4)"/>
    <!-- cannon holes on ship -->
    <circle cx="520" cy="610" r="8" fill="rgba(40,30,10,0.4)"/>
    <circle cx="580" cy="620" r="8" fill="rgba(40,30,10,0.4)"/>
    <circle cx="820" cy="610" r="8" fill="rgba(40,30,10,0.4)"/>
    <circle cx="880" cy="620" r="8" fill="rgba(40,30,10,0.4)"/>
  </g>
  <!-- skull and crossbones doodle -->
  <g stroke="rgba(200,200,200,0.2)" stroke-width="1.5" fill="none">
    <circle cx="100" cy="200" r="30"/><circle cx="90" cy="194" r="6"/><circle cx="110" cy="194" r="6"/>
    <path d="M88,215 Q100,225 112,215"/>
    <line x1="70" y1="240" x2="130" y2="280"/><line x1="130" y1="240" x2="70" y2="280"/>
    <circle cx="100" cy="260" r="8"/>
    <!-- smaller on right -->
    <circle cx="1300" cy="300" r="22"/><circle cx="1292" cy="295" r="5"/><circle cx="1308" cy="295" r="5"/>
    <path d="M1290,313 Q1300,320 1310,313"/>
    <line x1="1278" y1="332" x2="1322" y2="362"/><line x1="1322" y1="332" x2="1278" y2="362"/>
    <circle cx="1300" cy="347" r="6"/>
  </g>
  <!-- treasure chest doodle -->
  <g stroke="rgba(180,140,50,0.3)" stroke-width="2" fill="rgba(100,70,20,0.18)">
    <rect x="50" y="750" width="100" height="80" rx="8"/>
    <path d="M50,790 Q100,780 150,790"/>
    <circle cx="100" cy="790" r="10" fill="rgba(220,180,50,0.3)"/>
    <!-- arc top -->
    <path d="M55,750 Q100,720 145,750"/>
  </g>
  <!-- moon glow doodle -->
  <g stroke="rgba(150,180,220,0.2)" stroke-width="1.5" fill="rgba(100,130,180,0.1)">
    <circle cx="1250" cy="120" r="55"/>
    <circle cx="1230" cy="110" r="12" fill="rgba(50,80,130,0.3)"/>
    <circle cx="1260" cy="140" r="8" fill="rgba(50,80,130,0.2)"/>
  </g>
</svg>
</div>

<!-- VFX & POPUPS -->
<div class="flash" id="flash"></div>
<div class="fruit-acquired" id="fa"><span class="fa-icon" id="fa-icon"></span><span class="fa-text">FRUIT OBTAINED!</span><span class="fa-name" id="fa-name"></span></div>
<div class="item-pop" id="item-pop"><div class="item-pop-inner"><span class="fa-icon" id="ip-icon"></span><span class="fa-text" style="color:#88ccff">ITEM FORGED!</span><span class="fa-name" id="ip-name"></span></div></div>
<div class="weapon-pop" id="weapon-pop"><div class="weapon-pop-inner"><span class="fa-icon" id="wp-icon"></span><span class="fa-text" style="color:#ffd700">WEAPON FORGED!</span><span class="fa-name" id="wp-name"></span><span class="fa-name" id="wp-attr" style="color:#aabb88;font-size:11px;margin-top:3px;display:block;"></span></div></div>
<div class="boss-dead" id="boss-dead"><div class="boss-dead-inner"><span class="fa-icon">💀</span><span class="fa-text" style="color:#ff6666">BOSS SLAIN!</span><span class="fa-name" id="bd-reward"></span></div></div>
<div class="toast" id="toast"></div>

<div class="app">
  <div class="topbar">
    <div class="logo">🍪 BLOX COOKIE</div>
    <div class="topstats">
      <div class="tstat"><div class="tstat-v" id="ts-c">0</div><div class="tstat-l">Cookies</div></div>
      <div class="tstat"><div class="tstat-v" id="ts-cpc">1</div><div class="tstat-l">Per Click</div></div>
      <div class="tstat"><div class="tstat-v" id="ts-cps">0</div><div class="tstat-l">Per Sec</div></div>
      <div class="tstat"><div class="tstat-v" id="ts-cl">0</div><div class="tstat-l">Clicks</div></div>
    </div>
    <div class="token-row">
      <div class="tok-badge" id="tok-disp"><span class="badge-ic">🪙</span><span class="badge-v tok-v" id="tok-val">0</span><span class="badge-l">Tokens</span></div>
      <div class="choc-badge" id="choc-disp"><span class="badge-ic">🍫</span><span class="badge-v choc-v" id="choc-val">0</span><span class="badge-l">Choc Chips</span></div>
    </div>
    <div class="top-btns">
      <button class="top-btn btn-shop" onclick="openOverlay('shop')">🏪 FRUIT SHOP<span class="btn-ping"></span></button>
      <button class="top-btn btn-workshop" onclick="openOverlay('workshop')">🔧 WORKSHOP</button>
      <button class="top-btn btn-forge" onclick="openOverlay('forge')">⚔ FORGE</button>
      <button class="top-btn btn-inv" onclick="openOverlay('inventory')">🎒 INVENTORY</button>
    </div>
  </div>

  <div class="game-area" id="game-area">
    <div class="upgrades-panel">
      <div class="panel-title">⚙ UPGRADES</div>
      <div id="upg-list"></div>
    </div>

    <div class="center">
      <div class="cookie-wrap" id="cookie-btn">
        <div class="c-ring"></div><div class="c-ring2"></div><div class="c-glow"></div>
        <div class="cookie-emoji">🍪</div>
        <div class="fruit-badge" id="fruit-badge" style="display:none"></div>
        <div class="sword-badge" id="sword-badge" style="display:none"></div>
      </div>
      <div class="click-hint">click the cookie · 8% token · 0.1% choc chip</div>
      <div class="mbar">
        <div class="mbar-row"><span class="mbar-lbl">Milestone</span><span class="mbar-val" id="mbar-v">0/100</span></div>
        <div class="mbar-track"><div class="mbar-fill" id="mbar-f" style="width:0%"></div></div>
      </div>
      <div class="boost-bar" id="boost-bar"></div>
      <div class="power-slot" id="power-slot"><span class="ps-empty">Buy & equip a Blox Fruit to unlock powers</span></div>
      <!-- BOSS COOKIE (hidden until 2k clicks) -->
      <div class="boss-area" id="boss-area">
        <div class="boss-header">
          <div class="boss-emoji">😈</div>
          <div class="boss-info">
            <div class="boss-name">BOSS COOKIE</div>
            <div class="boss-sub">Requires equipped sword to damage</div>
          </div>
        </div>
        <div class="boss-hp-track"><div class="boss-hp-fill" id="boss-hp-fill" style="width:100%"></div></div>
        <div class="boss-hp-text" id="boss-hp-text">HP: 100 / 100</div>
        <button class="boss-slay-btn" id="boss-slay-btn" onclick="attackBoss()">⚔ ATTACK</button>
        <div class="boss-req" id="boss-req">Equip a sword to attack!</div>
      </div>
    </div>

    <!-- OVERLAYS -->
    <!-- Fruit Shop -->
    <div class="overlay" id="ov-shop">
      <div class="ov-header"><div class="ov-title">🏪 FRUIT SHOP</div><button class="ov-close" onclick="closeOverlay()">✕ CLOSE</button></div>
      <div class="shop-body">
        <div class="shop-list" id="shop-list"></div>
        <div class="shop-detail" id="shop-detail"><div class="sd-empty">Hover over a fruit<br>to see its details</div></div>
      </div>
    </div>

    <!-- Workshop -->
    <div class="overlay" id="ov-workshop">
      <div class="ov-header"><div class="ov-title">🔧 WORKSHOP</div><button class="ov-close" onclick="closeOverlay()">✕ CLOSE</button></div>
      <div class="smith-body">
        <div class="smith-left">
          <div class="smith-anvil">🔧</div>
          <div class="smith-tok-row">
            <span class="smith-tok-ic">🪙</span>
            <div><div class="smith-tok-info"><span id="ws-tok">0</span> / 10</div><div class="smith-tok-sub">tokens needed</div></div>
          </div>
          <button class="smith-forge-btn" id="ws-forge-btn" onclick="forgeItem()" disabled>🔧 CRAFT</button>
          <div class="smith-cost-note">10 Cookie Tokens = random background</div>
          <div class="smith-need" id="ws-need"></div>
        </div>
        <div class="smith-right">
          <div class="smith-section-title">🖼 YOUR BACKGROUNDS</div>
          <div id="items-list"><div class="item-none">No backgrounds yet.<br>Collect tokens &amp; craft!</div></div>
        </div>
      </div>
    </div>

    <!-- Forge (Weapons) -->
    <div class="overlay" id="ov-forge">
      <div class="ov-header"><div class="ov-title">⚔ FORGE</div><button class="ov-close" onclick="closeOverlay()">✕ CLOSE</button></div>
      <div class="forge-body">
        <div class="forge-left">
          <div class="forge-anvil">⚔</div>
          <div class="forge-reqs">
            <div class="req-row"><span class="req-ic">🪙</span><span class="req-label">Tokens</span><span class="req-val" id="fr-tok-v">0/40</span></div>
            <div class="req-row"><span class="req-ic">🍫</span><span class="req-label">Choc Chips</span><span class="req-val" id="fr-choc-v">0/5</span></div>
            <div class="req-row"><span class="req-ic">🖱</span><span class="req-label">Clicks</span><span class="req-val" id="fr-clk-v">0/1000</span></div>
          </div>
          <button class="forge-rng-btn" id="forge-rng-btn" onclick="forgeWeapon()" disabled>⚔ FORGE RNG</button>
          <div class="forge-cost-note">40 tokens + 5 choc chips + 1000 clicks<br><span style="color:#ff9966">Random legendary weapon!</span></div>
        </div>
        <div class="forge-right">
          <div class="smith-section-title">⚔ FORGED WEAPONS</div>
          <div id="forge-weapons-list"><div class="item-none">No weapons forged yet.</div></div>
        </div>
      </div>
    </div>

    <!-- Inventory -->
    <div class="overlay" id="ov-inventory">
      <div class="ov-header"><div class="ov-title">🎒 INVENTORY</div><button class="ov-close" onclick="closeOverlay()">✕ CLOSE</button></div>
      <div class="inv-body" id="inv-body">
        <div class="inv-section-title">🖼 BACKGROUNDS</div>
        <div class="inv-grid" id="inv-bgs"></div>
        <div class="inv-section-title">⚔ WEAPONS</div>
        <div class="inv-grid" id="inv-weapons"></div>
      </div>
    </div>

  </div>
</div>

<script>
// ═══════════════════════════════════════
// DATA
// ═══════════════════════════════════════
const UPGRADES=[
  {id:'cursor', ic:'👆',nm:'Auto Cursor',  ds:'+0.5/s',  cost:15,   cps:0.5,cpc:0},
  {id:'grandma',ic:'👵',nm:'Grandma',      ds:'+2/s',    cost:100,  cps:2,  cpc:0},
  {id:'bakery', ic:'🏠',nm:'Bakery',       ds:'+0.5/clk',cost:55,   cps:0,  cpc:0.5},
  {id:'farm',   ic:'🌾',nm:'Cookie Farm',  ds:'+8/s',    cost:500,  cps:8,  cpc:0},
  {id:'forge_u',ic:'🔨',nm:'Forge',        ds:'+2/clk',  cost:260,  cps:0,  cpc:2},
  {id:'factory',ic:'🏭',nm:'Factory',      ds:'+30/s',   cost:2000, cps:30, cpc:0},
  {id:'wizard', ic:'🧙',nm:'Wizard',       ds:'+8/clk',  cost:1200, cps:0,  cpc:8},
  {id:'portal', ic:'🌀',nm:'Portal',       ds:'+120/s',  cost:9000, cps:120,cpc:0},
  {id:'god',    ic:'🌟',nm:'Cookie God',   ds:'+25/clk', cost:5000, cps:0,  cpc:25},
];

const FRUITS=[
  {id:'flame', ic:'🔥',nm:'Flame Fruit',  rar:'uncommon',cost:200,  pnm:'Flame Burst',  pds:'20x click burst',         passCps:1,  passCpc:0,  cd:10,action:'burst',    mult:20,            glowColor:'rgba(255,80,0,0.5)',  pc:'#ff6600'},
  {id:'spin',  ic:'💨',nm:'Spin Fruit',   rar:'common',  cost:150,  pnm:'Wind Spin',    pds:'10 auto-clicks instantly', passCps:.5, passCpc:0,  cd:8, action:'autoclicks',clicks:10,          glowColor:'rgba(100,200,255,0.5)',pc:'#88ddff'},
  {id:'ice',   ic:'❄️',nm:'Ice Fruit',   rar:'uncommon',cost:350,  pnm:'Freeze Time',  pds:'3x CPS for 5s',           passCps:3,  passCpc:0,  cd:15,action:'cpsmulti',  mult:3,dur:5,        glowColor:'rgba(150,220,255,0.5)',pc:'#aaeeff'},
  {id:'dark',  ic:'🌑',nm:'Dark Fruit',   rar:'rare',    cost:1200, pnm:'Dark Matter',  pds:'Steal 5s of future CPS',  passCps:5,  passCpc:0,  cd:20,action:'stealcps',  secs:5,             glowColor:'rgba(100,0,220,0.5)', pc:'#aa44ff'},
  {id:'quake', ic:'🌍',nm:'Quake Fruit',  rar:'rare',    cost:2000, pnm:'Earthquake',   pds:'3 hits of 50x CPC',       passCps:0,  passCpc:5,  cd:25,action:'triplehit', mult:50,hits:3,     glowColor:'rgba(180,120,0,0.5)', pc:'#ddaa44'},
  {id:'light', ic:'⚡',nm:'Light Fruit',  rar:'legendary',cost:5000,pnm:'Light Speed',  pds:'4x CPC for 8s',           passCps:8,  passCpc:0,  cd:30,action:'cpcmulti',  mult:4,dur:8,        glowColor:'rgba(255,255,100,0.5)',pc:'#ffff66'},
  {id:'dragon',ic:'🐉',nm:'Dragon Fruit', rar:'legendary',cost:10000,pnm:'Dragon Rampage',pds:'100x burst + 20 CPS/6s',passCps:15, passCpc:10, cd:40,action:'dragon',  bMult:100,cpsBonus:20,cpsDur:6,glowColor:'rgba(255,40,40,0.5)',pc:'#ff4444'},
  {id:'spirit',ic:'👻',nm:'Spirit Fruit', rar:'mythical', cost:25000,pnm:'Soul Harvest', pds:'Doubles current cookies', passCps:20, passCpc:15, cd:60,action:'soulharvest',mult:2,            glowColor:'rgba(220,80,255,0.5)',pc:'#dd88ff'},
  {id:'leopard',ic:'🐆',nm:'Leopard Fruit',rar:'mythical',cost:50000,pnm:'Instinct',    pds:'10x everything for 10s',  passCps:30, passCpc:20, cd:90,action:'godmode',  mult:10,dur:10,       glowColor:'rgba(255,200,0,0.5)', pc:'#ffcc00'},
];

const BG_ITEMS=[
  {id:'grandma_k',ic:'👵',nm:"Grandma's Kitchen",  ds:'Warm amber kitchen doodles',  bg:'grandma'},
  {id:'christmas', ic:'🎄',nm:'Snowy Christmas',    ds:'Festive trees & lanterns',    bg:'christmas'},
  {id:'workshop2', ic:'🔧',nm:'Cargo Workshop',     ds:'Gears, crates & rivets',      bg:'workshop'},
  {id:'boat',      ic:'⚓',nm:'Fishing Boat',        ds:'Ocean waves & ship doodles',  bg:'boat'},
  {id:'bakery2',   ic:'🥐',nm:'The Grand Bakery',   ds:'Shelves of bread & pastries', bg:'bakery'},
  {id:'chinese',   ic:'🏮',nm:'Chinese Restaurant', ds:'Red lanterns & lucky coins',  bg:'chinese'},
  {id:'jungle',    ic:'🌿',nm:'Cookie Jungle',      ds:'Tropical leaves & fireflies', bg:'jungle'},
  {id:'volcano',   ic:'🌋',nm:'Volcanic Forge',     ds:'Lava & ember sparks doodles', bg:'volcano'},
  {id:'space',     ic:'🌌',nm:'Cookie Space',       ds:'Stars, planets & rocket',     bg:'space'},
  {id:'desert',    ic:'🏜️',nm:'Sahara Desert',     ds:'Dunes, cacti & pyramids',     bg:'desert'},
  {id:'pirate',    ic:'🏴‍☠️',nm:'Pirate Cove',    ds:'Ship, skull & treasure chest', bg:'pirate'},
];

const WEAPONS=[
  {id:'lollicrest',  ic:'🍭',nm:'Lollicrest',   attr:'Deals 12 damage per strike. Sweet as it is deadly.',        rar:'legendary', dmg:12},
  {id:'sugarfang',   ic:'🦷',nm:'Sugarfang',    attr:'Pierces 15 damage. Leaves a sugary sting.',                 rar:'legendary', dmg:15},
  {id:'candythorn',  ic:'🌹',nm:'Candythorn',   attr:'Jagged candy blade. 10 damage + bleeds for 2 more.',        rar:'rare',      dmg:10},
  {id:'gummveil',    ic:'🧸',nm:'Gummveil',     attr:'Soft but deadly. 8 damage. Hard to see coming.',            rar:'uncommon',  dmg:8},
  {id:'sprinklebane',ic:'✨',nm:'Sprinklebane',  attr:'Rains sprinkle shards. 14 damage to cookies.',             rar:'legendary', dmg:14},
  {id:'marshmourne', ic:'☁️',nm:'Marshmourne',  attr:'Legendary dark sword. 20 damage. Corrupts cookie dough.',   rar:'mythical',  dmg:20},
  {id:'taffyspire',  ic:'🗼',nm:'Taffyspire',   attr:'Towering taffy lance. 17 damage. Reaches far.',             rar:'legendary', dmg:17},
  {id:'pepperfrost', ic:'❄️',nm:'Pepperfrost',  attr:'Freezes on impact. 11 damage + slows the boss.',            rar:'rare',      dmg:11},
  {id:'gumdropius',  ic:'💧',nm:'Gumdropius',   attr:'Bouncing gum blade. 9 damage per hit.',                     rar:'uncommon',  dmg:9},
  {id:'jellybreaker',ic:'🎯',nm:'Jellybreaker', attr:'Explosive jelly impact. 13 damage in a burst.',             rar:'rare',      dmg:13},
  {id:'nougaslice',  ic:'🔪',nm:'Nougaslice',   attr:'Ultra thin nougat blade. 16 damage precision strikes.',     rar:'legendary', dmg:16},
  {id:'caramelthorn',ic:'🌿',nm:'Caramelthorn', attr:'Caramel-dripped thorns. 10 damage, entangles the boss.',    rar:'rare',      dmg:10},
  {id:'fondantrix',  ic:'💎',nm:'Fondantrix',   attr:'Royal fondant scepter. 19 damage. Used by Cookie Kings.',   rar:'mythical',  dmg:19},
  {id:'licorvex',    ic:'🐍',nm:'Licorvex',     attr:'Licorice whip. 7 damage but strikes twice.',                rar:'uncommon',  dmg:7},
  {id:'sugarclaw',   ic:'🦅',nm:'Sugarclaw',    attr:'Sugar crystal claws. 13 damage + 10% crit chance.',         rar:'rare',      dmg:13},
  {id:'cottonblade', ic:'🌸',nm:'Cottonblade',  attr:'Cotton candy sword. 6 damage but very light. Very fast.',   rar:'common',    dmg:6},
];

const MILESTONES=[100,500,2000,8000,25000,100000,500000,2000000,10000000];
const MNAMES=['First Bite','Getting Spicy','Cookie Hunter','Sea Warrior','Warlord','Yonko','Pirate King','Cookie God','MYTHICAL'];

// ═══════════════════════════════════════
// STATE
// ═══════════════════════════════════════
let cookies=0,totalEver=0,clicks=0;
let baseCps=0,baseCpc=1;
let upgOwned={};
let fruitOwned={},equipped=null,fruitCd={};
let tokens=0,chocChips=0;
let ownedBgs=[],activeBg='default';
let ownedWeapons=[],equippedWeapon=null;
let milestoneIdx=0;
let activeOverlay=null;
let hoveredFruit=null;
let activeSpawn=null,spawnCooldown=false;
let cpsBoost={mult:1,until:0},cpcBoost={mult:1,until:0},extraCps={v:0,until:0};

// Boss state
let bossActive=false,bossHp=100,bossMaxHp=100,bossDefeated=false;
const BOSS_SPAWN_CLICKS=2000;

// ═══════════════════════════════════════
// UTILS
// ═══════════════════════════════════════
function fmt(n){n=Math.floor(n);if(n>=1e12)return(n/1e12).toFixed(1)+'T';if(n>=1e9)return(n/1e9).toFixed(1)+'B';if(n>=1e6)return(n/1e6).toFixed(1)+'M';if(n>=1e3)return(n/1e3).toFixed(1)+'K';return n.toString();}
function ts(){return Date.now()/1000;}
function eCps(){let c=baseCps;if(ts()<cpsBoost.until)c*=cpsBoost.mult;if(ts()<extraCps.until)c+=extraCps.v;if(equipped){const f=FRUITS.find(x=>x.id===equipped);if(f)c+=f.passCps;}return c;}
function eCpc(){let c=baseCpc;if(ts()<cpcBoost.until)c*=cpcBoost.mult;if(equipped){const f=FRUITS.find(x=>x.id===equipped);if(f)c+=f.passCpc;}return c;}

// ═══════════════════════════════════════
// UPGRADES
// ═══════════════════════════════════════
function buildUpgrades(){
  const el=document.getElementById('upg-list');el.innerHTML='';
  UPGRADES.forEach(u=>{
    const cnt=upgOwned[u.id]||0;
    const btn=document.createElement('button');
    btn.className='upg'+(cnt>0?' owned':'');btn.id='ub-'+u.id;
    btn.innerHTML=`<span class="upg-ic">${u.ic}</span><div class="upg-inf"><div class="upg-nm">${u.nm}</div><div class="upg-ds">${u.ds}</div></div>${cnt>0?`<span class="upg-cn">×${cnt}</span>`:''}<span class="upg-ct">${fmt(u.cost)}</span>`;
    btn.disabled=cookies<u.cost;btn.onclick=()=>buyUpgrade(u.id);el.appendChild(btn);
  });
}
function buyUpgrade(id){
  const u=UPGRADES.find(x=>x.id===id);if(!u||cookies<u.cost)return;
  cookies-=u.cost;upgOwned[u.id]=(upgOwned[u.id]||0)+1;baseCps+=u.cps;baseCpc+=u.cpc;u.cost=Math.floor(u.cost*1.6);
  buildUpgrades();updateDisplay();toast(u.ic+' '+u.nm+' purchased!');
}

// ═══════════════════════════════════════
// OVERLAYS
// ═══════════════════════════════════════
const OVERLAYS=['shop','workshop','forge','inventory'];
function openOverlay(which){
  OVERLAYS.forEach(id=>document.getElementById('ov-'+id).classList.remove('open'));
  activeOverlay=which;
  document.getElementById('ov-'+which).classList.add('open');
  if(which==='shop'){buildShopList();renderShopDetail(null);}
  else if(which==='workshop')buildWorkshopUI();
  else if(which==='forge')buildForgeUI();
  else if(which==='inventory')buildInventoryUI();
}
function closeOverlay(){
  OVERLAYS.forEach(id=>document.getElementById('ov-'+id).classList.remove('open'));
  activeOverlay=null;
}

// ═══════════════════════════════════════
// FRUIT SHOP
// ═══════════════════════════════════════
function buildShopList(){
  const el=document.getElementById('shop-list');el.innerHTML='';
  FRUITS.forEach(f=>{
    const isOwned=!!fruitOwned[f.id],isEquipped=equipped===f.id;
    const row=document.createElement('div');
    row.className='fruit-row'+(isEquipped?' equipped-row':'');row.id='fr-'+f.id;
    row.innerHTML=`<span class="fr-icon">${f.ic}</span><div class="fr-right"><div class="fr-name">${f.nm}</div><span class="fr-rarity r-${f.rar}">${f.rar}</span></div><span class="fr-status ${isEquipped?'equipped-s':isOwned?'owned-s':''}">${isEquipped?'✓EQP':isOwned?'OWN':fmt(f.cost)+'🍪'}</span>`;
    row.addEventListener('mouseenter',()=>{hoveredFruit=f.id;renderShopDetail(f.id);});
    row.onclick=()=>handleFruitAction(f.id);el.appendChild(row);
  });
}
function renderShopDetail(id){
  const p=document.getElementById('shop-detail');
  if(!id){p.innerHTML='<div class="sd-empty">Hover over a fruit<br>to see its details</div>';return;}
  const f=FRUITS.find(x=>x.id===id);if(!f)return;
  const isOwned=!!fruitOwned[id],isEquipped=equipped===id,canAfford=cookies>=f.cost;
  const pv=[];if(f.passCps>0)pv.push(`+${f.passCps}/s`);if(f.passCpc>0)pv.push(`+${f.passCpc}/clk`);
  let btn='';
  if(isEquipped)btn=`<button class="sd-btn equip-btn" disabled>✓ EQUIPPED</button>`;
  else if(isOwned)btn=`<button class="sd-btn equip-btn" onclick="handleFruitAction('${id}')">EQUIP</button>`;
  else btn=`<div class="sd-cost">${fmt(f.cost)} 🍪</div><button class="sd-btn" onclick="handleFruitAction('${id}')" ${canAfford?'':'disabled'}>BUY</button>${!canAfford?`<div class="sd-no-afford">Need ${fmt(f.cost-Math.floor(cookies))} more</div>`:''}`;
  p.innerHTML=`<div class="sd-icon">${f.ic}</div><div class="sd-name">${f.nm}</div><div style="display:flex;gap:5px;justify-content:center;"><span class="fr-rarity r-${f.rar}">${f.rar}</span></div><div class="sd-power-name">⚡ ${f.pnm}</div><div class="sd-desc">${f.pds}</div>${pv.length?`<div class="sd-passives">${pv.map(x=>`<span class="sd-passive">${x}</span>`).join('')}</div>`:''}<div class="sd-desc" style="font-style:italic;font-size:10px">+${f.passCps}/s +${f.passCpc}/clk passive</div>${btn}`;
}
function handleFruitAction(id){
  const f=FRUITS.find(x=>x.id===id);if(!f)return;
  if(!fruitOwned[id]){
    if(cookies<f.cost){toast('❌ Not enough cookies!');return;}
    cookies-=f.cost;fruitOwned[id]=true;equipped=id;
    fruitBuyEffect(f);buildShopList();renderShopDetail(id);updateDisplay();buildPowerSlot();updateBadges();
    toast(f.ic+' '+f.nm+' obtained!');
  } else if(equipped!==id){
    equipped=id;buildShopList();renderShopDetail(id);buildPowerSlot();updateBadges();
    toast(f.ic+' '+f.nm+' equipped!');
  }
}

// ═══════════════════════════════════════
// WORKSHOP (backgrounds)
// ═══════════════════════════════════════
function buildWorkshopUI(){
  document.getElementById('ws-tok').textContent=tokens;
  const needEl=document.getElementById('ws-need');
  const btn=document.getElementById('ws-forge-btn');
  if(tokens<10){needEl.textContent='Need '+(10-tokens)+' more token'+(10-tokens!==1?'s':'');btn.disabled=true;}
  else{needEl.textContent='';btn.disabled=false;}
  buildItemsList();
}
function buildItemsList(){
  const el=document.getElementById('items-list');
  if(!ownedBgs.length){el.innerHTML='<div class="item-none">No backgrounds yet.<br>Collect tokens &amp; craft!</div>';return;}
  el.innerHTML='';
  ownedBgs.forEach(id=>{
    const item=BG_ITEMS.find(x=>x.id===id);if(!item)return;
    const isActive=activeBg===item.bg;
    const card=document.createElement('div');card.className='item-card'+(isActive?' active-bg':'');
    card.innerHTML=`<span class="item-ic">${item.ic}</span><div class="item-inf"><div class="item-nm">${item.nm}</div><div class="item-ds">${item.ds}</div></div><button class="item-set-btn ${isActive?'set-active':''}" onclick="setBackground('${item.bg}')">${isActive?'✓ ACTIVE':'SET BG'}</button>`;
    el.appendChild(card);
  });
}
function forgeItem(){
  if(tokens<10){toast('❌ Need 10 tokens!');return;}
  tokens-=10;updateBadgeDisplays();
  const item=BG_ITEMS[Math.floor(Math.random()*BG_ITEMS.length)];
  const isNew=!ownedBgs.includes(item.id);
  if(isNew)ownedBgs.push(item.id);
  itemForgeEffect(item);setBackground(item.bg);buildWorkshopUI();
  toast(isNew?`${item.ic} ${item.nm} crafted!`:`${item.ic} ${item.nm} re-crafted! BG set.`);
}
function setBackground(bgId){
  document.querySelectorAll('.bg-canvas').forEach(e=>e.classList.remove('active'));
  const t=document.getElementById('bg-'+bgId);
  if(t)t.classList.add('active');
  else document.getElementById('bg-default').classList.add('active');
  activeBg=bgId;buildItemsList();
  if(activeOverlay==='inventory')buildInventoryUI();
}

// ═══════════════════════════════════════
// FORGE (weapons)
// ═══════════════════════════════════════
function buildForgeUI(){
  const tok=tokens,choc=chocChips,clk=clicks;
  const tokOk=tok>=40,chocOk=choc>=5,clkOk=clk>=1000;
  document.getElementById('fr-tok-v').textContent=tok+'/40';
  document.getElementById('fr-tok-v').className='req-val '+(tokOk?'req-ok':'req-no');
  document.getElementById('fr-choc-v').textContent=choc+'/5';
  document.getElementById('fr-choc-v').className='req-val '+(chocOk?'req-ok':'req-no');
  document.getElementById('fr-clk-v').textContent=fmt(clk)+'/1000';
  document.getElementById('fr-clk-v').className='req-val '+(clkOk?'req-ok':'req-no');
  document.getElementById('forge-rng-btn').disabled=!(tokOk&&chocOk&&clkOk);
  buildWeaponsList();
}
function buildWeaponsList(){
  const el=document.getElementById('forge-weapons-list');
  if(!ownedWeapons.length){el.innerHTML='<div class="item-none">No weapons yet.<br>Use FORGE RNG!</div>';return;}
  el.innerHTML='';
  ownedWeapons.forEach(id=>{
    const w=WEAPONS.find(x=>x.id===id);if(!w)return;
    const isEq=equippedWeapon===id;
    const card=document.createElement('div');card.className='sword-card'+(isEq?' equip-sword':'');
    card.innerHTML=`<span class="sw-ic">${w.ic}</span><div class="sw-inf"><div class="sw-nm">${w.nm}</div><span class="sw-rarity r-${w.rar}">${w.rar}</span><div class="sw-attr">${w.attr.substring(0,60)}...</div></div><button class="sw-equip-btn ${isEq?'sw-active':''}" onclick="equipWeapon('${id}')">${isEq?'✓ EQP':'EQUIP'}</button>`;
    el.appendChild(card);
  });
}
function forgeWeapon(){
  if(tokens<40||chocChips<5||clicks<1000){toast('❌ Requirements not met!');return;}
  tokens-=40;chocChips-=5;updateBadgeDisplays();
  const w=WEAPONS[Math.floor(Math.random()*WEAPONS.length)];
  if(!ownedWeapons.includes(w.id))ownedWeapons.push(w.id);
  weaponForgeEffect(w);
  buildForgeUI();
  if(activeOverlay==='inventory')buildInventoryUI();
  toast(`⚔ ${w.nm} forged!`);
}
function equipWeapon(id){
  equippedWeapon=id;updateBadges();buildForgeUI();
  if(activeOverlay==='inventory')buildInventoryUI();
  const w=WEAPONS.find(x=>x.id===id);
  toast(`${w.ic} ${w.nm} equipped!`);
  updateBossReq();
}

// ═══════════════════════════════════════
// INVENTORY
// ═══════════════════════════════════════
function buildInventoryUI(){
  const bgsEl=document.getElementById('inv-bgs');
  if(!ownedBgs.length)bgsEl.innerHTML='<div class="inv-empty">No backgrounds yet</div>';
  else{
    bgsEl.innerHTML='';
    ownedBgs.forEach(id=>{
      const item=BG_ITEMS.find(x=>x.id===id);if(!item)return;
      const isA=activeBg===item.bg;
      bgsEl.innerHTML+=`<div class="inv-card ${isA?'inv-active':''}"><div class="inv-card-ic">${item.ic}</div><div class="inv-card-nm">${item.nm}</div><div class="inv-card-ds">${item.ds}</div><button class="inv-card-btn ${isA?'inv-set':''}" onclick="setBackground('${item.bg}')">${isA?'✓ ACTIVE':'SET BG'}</button></div>`;
    });
  }
  const wEl=document.getElementById('inv-weapons');
  if(!ownedWeapons.length)wEl.innerHTML='<div class="inv-empty">No weapons yet</div>';
  else{
    wEl.innerHTML='';
    ownedWeapons.forEach(id=>{
      const w=WEAPONS.find(x=>x.id===id);if(!w)return;
      const isEq=equippedWeapon===id;
      wEl.innerHTML+=`<div class="inv-card ${isEq?'inv-active':''}"><div class="inv-card-ic">${w.ic}</div><div class="inv-card-nm">${w.nm}</div><span class="fr-rarity r-${w.rar}" style="display:inline-block;margin:3px 0">${w.rar}</span><div class="inv-card-ds">${w.dmg} dmg</div><button class="inv-card-btn ${isEq?'inv-set':''}" onclick="equipWeapon('${id}');closeOverlay()">${isEq?'✓ EQUIPPED':'EQUIP'}</button></div>`;
    });
  }
}

// ═══════════════════════════════════════
// BOSS COOKIE
// ═══════════════════════════════════════
function checkBossSpawn(){
  if(!bossActive&&!bossDefeated&&clicks>=BOSS_SPAWN_CLICKS){
    bossActive=true;bossHp=100;bossMaxHp=100;
    document.getElementById('boss-area').classList.add('visible');
    updateBossUI();toast('😈 BOSS COOKIE has appeared! Equip a sword to fight!');
    doFlash('rgba(200,20,20,0.4)');
  }
}
function updateBossUI(){
  document.getElementById('boss-hp-fill').style.width=(bossHp/bossMaxHp*100)+'%';
  document.getElementById('boss-hp-text').textContent='HP: '+bossHp+' / '+bossMaxHp;
  updateBossReq();
}
function updateBossReq(){
  const req=document.getElementById('boss-req');
  const btn=document.getElementById('boss-slay-btn');
  if(!equippedWeapon){req.textContent='Equip a sword to attack!';btn.disabled=true;}
  else{const w=WEAPONS.find(x=>x.id===equippedWeapon);req.textContent=`${w.ic} ${w.nm} — ${w.dmg} dmg/hit`;btn.disabled=false;}
}
function attackBoss(){
  if(!bossActive||!equippedWeapon)return;
  const w=WEAPONS.find(x=>x.id===equippedWeapon);if(!w)return;
  bossHp=Math.max(0,bossHp-w.dmg);
  updateBossUI();
  doFlash('rgba(200,20,20,0.3)');
  // Particles from boss
  const ba=document.getElementById('boss-area').getBoundingClientRect();
  for(let i=0;i<12;i++)spawnParticle(ba.left+ba.width/2,ba.top+ba.height/2,'#ff4444');
  if(bossHp<=0){bossDefeated=true;bossActive=false;bossDead();}
}
function bossDead(){
  document.getElementById('boss-area').classList.remove('visible');
  // Reward: 100 bonus tokens
  const reward=100;tokens+=reward;chocChips+=20;updateBadgeDisplays();
  document.getElementById('bd-reward').textContent='+'+reward+' TOKENS & +20 CHOC CHIPS!';
  const bd=document.getElementById('boss-dead');
  bd.classList.remove('go');void bd.offsetWidth;bd.classList.add('go');
  doFlash('rgba(255,50,50,0.5)');
  const cx=window.innerWidth/2,cy=window.innerHeight/2;
  for(let i=0;i<60;i++)spawnParticle(cx,cy,['#ff4444','#ffaa00','#ffffff','#ff8800'][Math.floor(Math.random()*4)]);
  toast('🏆 BOSS COOKIE DEFEATED! +'+reward+' tokens, +20 choc chips!');
}

// ═══════════════════════════════════════
// SPAWN SYSTEM (tokens + choc chips)
// ═══════════════════════════════════════
const TOKEN_CHANCE=0.04;   // 4% (halved from 8%)
const CHOC_CHANCE=0.001;   // 0.1%

function trySpawn(ex,ey){
  if(activeSpawn||spawnCooldown)return;
  const roll=Math.random();
  let type=null;
  if(roll<CHOC_CHANCE)type='choc';
  else if(roll<CHOC_CHANCE+TOKEN_CHANCE)type='token';
  if(!type)return;
  spawnCooldown=true;setTimeout(()=>{spawnCooldown=false;},1800);
  const rect=document.getElementById('cookie-btn').getBoundingClientRect();
  const cx=rect.left+rect.width/2,cy=rect.top+rect.height/2;
  const ox=(Math.random()-0.5)*200,oy=(Math.random()-0.5)*160;
  const el=document.createElement('div');
  el.className='spawn-float';
  el.textContent=type==='choc'?'🍫':'🪙';
  el.style.left=(cx+ox-14)+'px';el.style.top=(cy+oy-14)+'px';
  el.onclick=()=>collectSpawn(el,type);
  document.body.appendChild(el);activeSpawn=el;
  setTimeout(()=>{if(activeSpawn===el){el.remove();activeSpawn=null;}},4500);
}

function collectSpawn(el,type){
  if(!el||!el.parentNode)return;
  el.classList.add('collect');activeSpawn=null;
  if(type==='token'){tokens++;updateBadgeDisplays();spawnTokEarned(el,'🪙 +1 Token','#ffe060');}
  else{chocChips++;updateBadgeDisplays();spawnTokEarned(el,'🍫 +1 Choc!','#d4844a');}
  setTimeout(()=>{if(el.parentNode)el.remove();},360);
  if(activeOverlay==='forge')buildForgeUI();
  if(activeOverlay==='workshop')buildWorkshopUI();
}
function spawnTokEarned(el,txt,color){
  const r=el.getBoundingClientRect();
  const d=document.createElement('div');
  d.className='tok-earned';d.textContent=txt;d.style.color=color;d.style.left=r.left+'px';d.style.top=r.top+'px';
  document.body.appendChild(d);setTimeout(()=>d.remove(),1050);
}
function updateBadgeDisplays(){
  document.getElementById('tok-val').textContent=tokens;
  document.getElementById('choc-val').textContent=chocChips;
  const td=document.getElementById('tok-disp'),cd=document.getElementById('choc-disp');
  td.classList.remove('pulse');void td.offsetWidth;td.classList.add('pulse');
  cd.classList.remove('pulse');void cd.offsetWidth;cd.classList.add('pulse');
}

// ═══════════════════════════════════════
// POWER SLOT
// ═══════════════════════════════════════
function buildPowerSlot(){
  const slot=document.getElementById('power-slot');
  if(!equipped){slot.innerHTML='<span class="ps-empty">Buy & equip a Blox Fruit to unlock powers</span>';return;}
  const f=FRUITS.find(x=>x.id===equipped);if(!f)return;
  const cdLeft=Math.max(0,Math.ceil((fruitCd[f.id]||0)-ts()));const ready=cdLeft===0;
  slot.innerHTML=`<span class="ps-icon">${f.ic}</span><div class="ps-info"><div class="ps-name">${f.pnm}</div><div class="ps-desc">${f.pds}</div></div>${cdLeft>0?`<span class="ps-cd">${cdLeft}s</span>`:''}<button class="ps-use" ${ready?'':'disabled'} onclick="usePower('${f.id}')">${ready?'⚡ USE':'CD'}</button>`;
}
function usePower(id){
  const f=FRUITS.find(x=>x.id===id);if(!f||ts()<(fruitCd[id]||0))return;
  fruitCd[id]=ts()+f.cd;let msg='';
  switch(f.action){
    case'burst':{const g=eCpc()*f.mult;cookies+=g;totalEver+=g;msg=`🔥 FLAME BURST! +${fmt(g)}!`;break;}
    case'autoclicks':{let g=0;for(let i=0;i<f.clicks;i++)g+=eCpc();cookies+=g;totalEver+=g;msg=`💨 WIND SPIN! +${fmt(g)}!`;break;}
    case'cpsmulti':{cpsBoost={mult:f.mult,until:ts()+f.dur};msg=`❄️ ${f.mult}x CPS for ${f.dur}s!`;break;}
    case'stealcps':{const g=eCps()*f.secs;cookies+=g;totalEver+=g;msg=`🌑 DARK MATTER +${fmt(g)}!`;break;}
    case'triplehit':{let g=0;for(let i=0;i<f.hits;i++)g+=eCpc()*f.mult;cookies+=g;totalEver+=g;msg=`🌍 EARTHQUAKE +${fmt(g)}!`;break;}
    case'cpcmulti':{cpcBoost={mult:f.mult,until:ts()+f.dur};msg=`⚡ ${f.mult}x CPC for ${f.dur}s!`;break;}
    case'dragon':{const b=eCpc()*f.bMult;cookies+=b;totalEver+=b;extraCps={v:f.cpsBonus,until:ts()+f.cpsDur};msg=`🐉 DRAGON +${fmt(b)}!`;break;}
    case'soulharvest':{const g=cookies*(f.mult-1);cookies*=f.mult;totalEver+=g;msg=`👻 DOUBLED to ${fmt(cookies)}!`;break;}
    case'godmode':{cpsBoost={mult:f.mult,until:ts()+f.dur};cpcBoost={mult:f.mult,until:ts()+f.dur};msg=`🐆 ${f.mult}x ALL for ${f.dur}s!`;break;}
  }
  doFlash(f.glowColor);
  const cb=document.getElementById('cookie-btn').getBoundingClientRect();
  for(let i=0;i<20;i++)spawnParticle(cb.left+cb.width/2,cb.top+cb.height/2,f.pc);
  toast(msg);buildPowerSlot();updateDisplay();
}

// ═══════════════════════════════════════
// CLICK HANDLER
// ═══════════════════════════════════════
document.getElementById('cookie-btn').addEventListener('click',function(e){
  const g=eCpc();cookies+=g;totalEver+=g;clicks++;
  spawnFloatie(e.clientX,e.clientY,g);
  trySpawn(e.clientX,e.clientY);
  checkBossSpawn();
  updateDisplay();refreshButtons();
});

// ═══════════════════════════════════════
// PASSIVE & TIMERS
// ═══════════════════════════════════════
setInterval(()=>{const g=eCps()/20;if(g>0){cookies+=g;totalEver+=g;updateDisplay();refreshButtons();}},50);
setInterval(()=>{
  buildPowerSlot();
  const t=ts(),parts=[];
  if(t<cpsBoost.until)parts.push(`⚡ CPS ${cpsBoost.mult}x (${Math.ceil(cpsBoost.until-t)}s)`);
  if(t<cpcBoost.until)parts.push(`🖱 CPC ${cpcBoost.mult}x (${Math.ceil(cpcBoost.until-t)}s)`);
  if(t<extraCps.until)parts.push(`🔥 +${extraCps.v} CPS (${Math.ceil(extraCps.until-t)}s)`);
  const bb=document.getElementById('boost-bar');
  if(parts.length){bb.textContent=parts.join(' · ');bb.style.display='block';}else bb.style.display='none';
},1000);

// ═══════════════════════════════════════
// DISPLAY
// ═══════════════════════════════════════
function updateDisplay(){
  document.getElementById('ts-c').textContent=fmt(cookies);
  document.getElementById('ts-cpc').textContent=fmt(eCpc());
  document.getElementById('ts-cps').textContent=fmt(eCps());
  document.getElementById('ts-cl').textContent=fmt(clicks);
  updateMilestone();
  if(activeOverlay==='shop')renderShopDetail(hoveredFruit||equipped);
  if(activeOverlay==='forge')buildForgeUI();
}
function refreshButtons(){UPGRADES.forEach(u=>{const b=document.getElementById('ub-'+u.id);if(b)b.disabled=cookies<u.cost;});}
function updateMilestone(){
  const cur=MILESTONES[milestoneIdx]||MILESTONES[MILESTONES.length-1];
  const prv=milestoneIdx>0?MILESTONES[milestoneIdx-1]:0;
  const pct=Math.min(100,((totalEver-prv)/(cur-prv))*100);
  document.getElementById('mbar-f').style.width=pct+'%';
  document.getElementById('mbar-v').textContent=fmt(totalEver)+'/'+fmt(cur);
  if(totalEver>=cur&&milestoneIdx<MILESTONES.length){toast('🏆 '+MNAMES[milestoneIdx]+'!');milestoneIdx++;}
}
function updateBadges(){
  const fb=document.getElementById('fruit-badge');
  if(equipped){const f=FRUITS.find(x=>x.id===equipped);fb.style.display='block';fb.textContent=f?f.ic:'';}
  else fb.style.display='none';
  const sb=document.getElementById('sword-badge');
  if(equippedWeapon){const w=WEAPONS.find(x=>x.id===equippedWeapon);sb.style.display='block';sb.textContent=w?w.ic:'';}
  else sb.style.display='none';
}

// ═══════════════════════════════════════
// VFX
// ═══════════════════════════════════════
function fruitBuyEffect(f){
  doFlash(f.glowColor);
  const cx=window.innerWidth/2,cy=window.innerHeight/2;
  for(let i=0;i<38;i++)spawnParticle(cx,cy,f.pc);
  const fa=document.getElementById('fa');
  document.getElementById('fa-icon').textContent=f.ic;
  document.getElementById('fa-name').textContent=f.nm.toUpperCase();
  fa.classList.remove('go');void fa.offsetWidth;fa.classList.add('go');
}
function itemForgeEffect(item){
  doFlash('rgba(100,180,255,0.35)');
  const cx=window.innerWidth/2,cy=window.innerHeight/2;
  for(let i=0;i<45;i++)spawnParticle(cx,cy,['#88ccff','#4a9eff','#ffffff','#aaddff'][Math.floor(Math.random()*4)]);
  const p=document.getElementById('item-pop');
  document.getElementById('ip-icon').textContent=item.ic;
  document.getElementById('ip-name').textContent=item.nm;
  p.classList.remove('go');void p.offsetWidth;p.classList.add('go');
}
function weaponForgeEffect(w){
  doFlash('rgba(255,180,0,0.4)');
  const cx=window.innerWidth/2,cy=window.innerHeight/2;
  for(let i=0;i<50;i++)spawnParticle(cx,cy,['#ffd700','#ff8800','#ffffff','#ffaa00'][Math.floor(Math.random()*4)]);
  const p=document.getElementById('weapon-pop');
  document.getElementById('wp-icon').textContent=w.ic;
  document.getElementById('wp-name').textContent=w.nm;
  document.getElementById('wp-attr').textContent=w.rar.toUpperCase()+' · '+w.dmg+' DMG';
  p.classList.remove('go');void p.offsetWidth;p.classList.add('go');
}
function spawnParticle(x,y,color){
  const el=document.createElement('div');el.className='particle';
  const size=3+Math.random()*6,angle=Math.random()*Math.PI*2,dist=50+Math.random()*160,dur=0.45+Math.random()*0.6;
  el.style.cssText=`width:${size}px;height:${size}px;background:${color};left:${x}px;top:${y}px;--tx:${Math.cos(angle)*dist}px;--ty:${Math.sin(angle)*dist}px;--dur:${dur}s;`;
  document.body.appendChild(el);setTimeout(()=>el.remove(),(dur+0.1)*1000);
}
function spawnFloatie(x,y,amt){
  const el=document.createElement('div');el.className='floatie';
  el.style.color=['#ffd700','#ffaa00','#ff8800','#ffee44'][Math.floor(Math.random()*4)];
  el.textContent='+'+fmt(amt);el.style.left=(x+(Math.random()*50-25))+'px';el.style.top=(y-10)+'px';
  document.body.appendChild(el);setTimeout(()=>el.remove(),870);
}
function doFlash(color){
  const el=document.getElementById('flash');el.style.background=color;
  el.classList.remove('go');void el.offsetWidth;el.classList.add('go');
}
let toastTmr;
function toast(msg){
  const el=document.getElementById('toast');el.textContent=msg;el.classList.add('show');
  clearTimeout(toastTmr);toastTmr=setTimeout(()=>el.classList.remove('show'),2800);
}

// Hover tracking
document.addEventListener('mouseover',e=>{const row=e.target.closest('.fruit-row');if(row){hoveredFruit=row.id.replace('fr-','');if(activeOverlay==='shop')renderShopDetail(hoveredFruit);}});
document.addEventListener('mouseout',e=>{const row=e.target.closest('.fruit-row');if(row)hoveredFruit=null;});

// ═══════════════════════════════════════
// INIT
// ═══════════════════════════════════════
buildUpgrades();buildPowerSlot();updateDisplay();updateBossReq();
</script>
</body>
</html>
