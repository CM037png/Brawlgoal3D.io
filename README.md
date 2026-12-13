<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Brawl Stars 3D FPS</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; -webkit-user-select: none; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
  body, html { width: 100%; height: 100%; overflow: hidden; background: #0f3d91; color: #fff; }
  canvas { display: block; width: 100%; height: 100%; }

  /* Fond stylisé Lobby */
  #lobby-bg {
    position: fixed; inset: 0; z-index: 1; pointer-events: none;
    background: repeating-conic-gradient(from 0deg at 50% 55%, #1659c7 0deg 15deg, #1b68e0 15deg 30deg);
    animation: spinBg 60s linear infinite;
    opacity: 0.92;
  }
  #lobby-vignette {
    position: fixed; inset: 0; z-index: 2; pointer-events: none;
    background: radial-gradient(circle at 50% 55%, transparent 25%, rgba(6, 24, 68, 0.75) 100%);
  }
  @keyframes spinBg { from { transform: scale(1.6) rotate(0deg); } to { transform: scale(1.6) rotate(360deg); } }

  /* Interface Lobby */
  #lobby-ui { position: fixed; inset: 0; z-index: 10; pointer-events: none; }
  .btn-bs {
    pointer-events: auto; cursor: pointer; border: 3px solid #000; border-radius: 12px;
    font-weight: 900; text-transform: uppercase; text-shadow: 0 2px 0 #000;
    box-shadow: 0 4px 0 #000; transition: transform 0.1s; display: flex; align-items: center; justify-content: center; gap: 6px;
  }
  .btn-bs:active { transform: translateY(3px); box-shadow: 0 1px 0 #000; }

  /* Haut Gauche : Profil & Trophées */
  #top-left { position: absolute; top: 14px; left: 14px; display: flex; gap: 10px; }
  .pill-card {
    pointer-events: auto; cursor: pointer; background: rgba(12, 32, 74, 0.92); border: 3px solid #000;
    border-radius: 12px; padding: 6px 12px; box-shadow: 0 4px 0 #000; display: flex; align-items: center; gap: 8px;
  }
  .avatar-box { width: 34px; height: 34px; border-radius: 8px; background: #ffbe0b; border: 2px solid #000; display: flex; align-items: center; justify-content: center; font-size: 18px; }

  /* Haut Droite : Ressources */
  #top-right { position: absolute; top: 14px; right: 14px; display: flex; gap: 8px; flex-wrap: wrap; justify-content: flex-end; }
  .res-pill { background: rgba(0,0,0,0.75); border: 2px solid #000; border-radius: 20px; padding: 5px 12px; font-weight: 800; font-size: 13px; display: flex; align-items: center; gap: 5px; }

  /* Colonne Gauche : Boutique, Brawlers, Route Starr */
  #left-col { position: absolute; left: 14px; top: 50%; transform: translateY(-50%); display: flex; flex-direction: column; gap: 12px; }
  .side-btn { width: 88px; height: 68px; flex-direction: column; font-size: 11px; color: #fff; }
  .btn-shop { background: linear-gradient(#ff4d6d, #c9184a); }
  .btn-brawlers { background: linear-gradient(#3a86ff, #1d4ed8); }
  .btn-starr { background: linear-gradient(#4cc9f0, #0077b6); }

  /* Colonne Droite : Amis, Club, Quêtes, Chat */
  #right-col { position: absolute; right: 14px; top: 50%; transform: translateY(-50%); display: flex; flex-direction: column; gap: 12px; }
  .btn-friends { background: linear-gradient(#38b000, #007200); position: relative; }
  .btn-club { background: linear-gradient(#f77f00, #d62828); }
  .btn-quests { background: linear-gradient(#9b5de5, #5a189a); }
  .notif-dot { position: absolute; top: -6px; right: -6px; background: #ff0055; border: 2px solid #000; border-radius: 50%; width: 20px; height: 20px; font-size: 11px; display: none; align-items: center; justify-content: center; }

  /* Bas Gauche : Brawl Pass & Prix Starr (5 victoires) */
  #bottom-left { position: absolute; bottom: 16px; left: 14px; display: flex; gap: 10px; align-items: flex-end; }
  .btn-pass { width: 135px; height: 64px; background: linear-gradient(#ffbe0b, #fb5607); color: #fff; font-size: 13px; flex-direction: column; }
  .btn-drop { width: 130px; height: 64px; background: linear-gradient(#ffd166, #f4a261); color: #fff; font-size: 12px; flex-direction: column; }
  .drop-ready { animation: pulseGold 1s infinite; background: linear-gradient(#ffe600, #ff8800) !important; }
  @keyframes pulseGold { 0%,100% { transform: scale(1); } 50% { transform: scale(1.06); } }

  /* Bas Droite : Mode & Jouer */
  #bottom-right { position: absolute; bottom: 16px; right: 14px; display: flex; gap: 10px; align-items: flex-end; }
  .btn-mode { height: 64px; padding: 0 14px; background: linear-gradient(#2ec4b6, #011627); color: #fff; font-size: 12px; flex-direction: column; }
  .btn-play { width: 145px; height: 68px; background: linear-gradient(#ffe600, #ffaa00); color: #fff; font-size: 22px; letter-spacing: 1px; }

  /* Bulles Pins équipe au-dessus des personnages 3D */
  #team-bubbles { position: absolute; inset: 0; pointer-events: none; display: flex; justify-content: center; align-items: center; gap: 130px; padding-bottom: 220px; }
  .pin-bubble { background: #fff; color: #000; border: 3px solid #000; border-radius: 16px; padding: 6px 12px; font-weight: 900; font-size: 16px; opacity: 0; transition: opacity 0.25s, transform 0.25s; transform: translateY(10px); box-shadow: 0 4px 0 #000; }
  .pin-bubble.show { opacity: 1; transform: translateY(0); }

  /* Notification Ami en ligne */
  #online-toast {
    position: fixed; top: -70px; left: 50%; transform: translateX(-50%); z-index: 60;
    background: #16a34a; border: 3px solid #000; border-radius: 12px; padding: 10px 18px;
    font-weight: 800; box-shadow: 0 4px 0 #000; transition: top 0.35s;
  }
  #online-toast.show { top: 16px; }

  /* Fenêtres Modales avec Croix */
  #modal-overlay {
    position: fixed; inset: 0; z-index: 40; background: rgba(7, 19, 48, 0.94);
    display: none; flex-direction: column; padding: 18px;
  }
  #modal-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; border-bottom: 3px solid rgba(255,255,255,0.15); padding-bottom: 10px; }
  #modal-title { font-size: 24px; font-weight: 900; text-transform: uppercase; color: #ffbe0b; text-shadow: 0 2px 0 #000; }
  #modal-close { width: 44px; height: 44px; background: #ef233c; color: #fff; font-size: 22px; }
  #modal-body { flex: 1; overflow-y: auto; padding-right: 4px; }

  .grid-cards { display: grid; grid-template-columns: repeat(auto-fill, minmax(145px, 1fr)); gap: 10px; }
  .brawler-card {
    background: #1e3a8a; border: 3px solid #000; border-radius: 12px; padding: 10px;
    display: flex; flex-direction: column; align-items: center; gap: 6px; cursor: pointer;
  }
  .brawler-card.locked { opacity: 0.5; filter: grayscale(0.7); }
  .brawler-card.selected { border-color: #ffe600; box-shadow: 0 0 12px #ffe600; }
  .badge-rarity { font-size: 10px; font-weight: 900; padding: 2px 8px; border-radius: 8px; background: #000; }

  /* Animation Prix Starr & Déblocage */
  #reward-overlay {
    position: fixed; inset: 0; z-index: 50; background: radial-gradient(circle, #3b82f6 0%, #090d16 100%);
    display: none; flex-direction: column; align-items: center; justify-content: center; gap: 20px; text-align: center;
  }
  #starr-icon { font-size: 110px; cursor: pointer; transition: transform 0.2s; filter: drop-shadow(0 0 25px #ffe600); }
  .spin-star { animation: starSpin 0.45s ease-out; }
  @keyframes starSpin { 0% { transform: scale(0.7) rotate(0deg); } 50% { transform: scale(1.35) rotate(180deg); } 100% { transform: scale(1) rotate(360deg); } }

  /* Interface Combat (PC + Mobile) */
  #game-ui { position: fixed; inset: 0; z-index: 20; display: none; pointer-events: none; }
  #hud-top { position: absolute; top: 12px; left: 12px; right: 12px; display: flex; justify-content: space-between; align-items: center; }
  .hud-box { background: rgba(0,0,0,0.7); border: 2px solid #000; border-radius: 10px; padding: 6px 12px; font-weight: 800; }
  #btn-quit { pointer-events: auto; background: #ef233c; color: #fff; padding: 8px 14px; font-size: 13px; }

  #crosshair {
    position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
    width: 22px; height: 22px; border: 3px solid rgba(255,255,255,0.85); border-radius: 50%;
  }
  #crosshair::after { content: ''; position: absolute; top: 50%; left: 50%; width: 4px; height: 4px; background: #ffe600; transform: translate(-50%,-50%); border-radius: 50%; }

  #bars-bottom { position: absolute; bottom: 18px; left: 50%; transform: translateX(-50%); display: flex; flex-direction: column; align-items: center; gap: 6px; width: 220px; }
  .bar-wrap { width: 100%; height: 16px; background: #111; border: 2px solid #000; border-radius: 8px; overflow: hidden; }
  #hp-fill { height: 100%; width: 100%; background: #22c55e; transition: width 0.1s; }
  #ammo-row { display: flex; gap: 4px; width: 100%; }
  .ammo-slot { flex: 1; height: 10px; background: #222; border: 2px solid #000; border-radius: 5px; overflow: hidden; }
  .ammo-fill { height: 100%; width: 100%; background: #f97316; }

  /* Contrôles Tactiles & Bouton Super */
  #joy-zone { position: absolute; bottom: 24px; left: 24px; width: 120px; height: 120px; border-radius: 50%; background: rgba(255,255,255,0.14); border: 2px solid rgba(255,255,255,0.35); pointer-events: auto; touch-action: none; }
  #joy-knob { position: absolute; top: 38px; left: 38px; width: 40px; height: 40px; border-radius: 50%; background: rgba(255,255,255,0.85); }

  #action-btns { position: absolute; bottom: 24px; right: 24px; display: flex; gap: 14px; align-items: flex-end; pointer-events: auto; }
  #btn-super {
    width: 74px; height: 74px; border-radius: 50%; background: #475569; border: 4px solid #000;
    color: #fff; font-weight: 900; font-size: 13px; box-shadow: 0 4px 0 #000; cursor: pointer;
  }
  #btn-super.ready { background: radial-gradient(#ffe600, #f59e0b); color: #000; animation: pulseGold 0.8s infinite; }
  #btn-attack {
    width: 88px; height: 88px; border-radius: 50%; background: radial-gradient(#ef4444, #b91c1c); border: 4px solid #000;
