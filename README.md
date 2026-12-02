<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8">
  <meta name="viewport"
        content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
  <title>Mobile Racing Demo</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      overflow: hidden;
      background: #101820;
      color: white;
      font-family: system-ui, sans-serif;
      touch-action: none;
    }
    canvas { display: block; }
    #hud {
      position: fixed;
      inset: 12px 12px auto 12px;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      z-index: 2;
      pointer-events: none;
      text-shadow: 0 2px 5px #000;
    }
    #speed { font-size: 30px; font-weight: 800; }
    #info { text-align: right; line-height: 1.6; }
    #menu {
      position: fixed;
      top: 12px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 3;
      display: flex;
      gap: 8px;
    }
    button {
      border: 1px solid #ffffff66;
      border-radius: 10px;
      padding: 10px 14px;
      color: white;
      background: #17212ddd;
      font-size: 14px;
      font-weight: 700;
      touch-action: none;
    }
    button.active { background: #e33b2f; }
    #controls {
      position: fixed;
      inset: auto 14px 18px 14px;
      display: flex;
      justify-content: space-between;
      align-items: end;
      z-index: 3;
    }
    .cluster { display: flex; gap: 10px; align-items: end; }
    .control {
      width: 72px;
      height: 68px;
      font-size: 23px;
      background: #17212dcc;
      user-select: none;
      -webkit-user-select: none;
    }
    .pedal { width: 78px; height: 80px; }
    #drs { width: 74px; height: 56px; font-size: 16px; }
    #hint {
      position: fixed;
      bottom: 112px;
      left: 50%;
      transform: translateX(-50%);
      color: #fff;
      text-shadow: 0 2px 5px #000;
      font-size: 13px;
      white-space: nowrap;
      pointer-events: none;
    }
  </style>
</head>
<body>
  <div id="hud">
    <div id="speed">0 <small>km/h</small></div>
    <div id="info">
      <div id="trackName">모나코풍 서킷</div>
      <div id="gear">기어 N</div>
      <div id="status">DRS 대기</div>
    </div>
  </div>

  <div id="menu">
    <button id="monaco" class="active">모나코풍</button>
    <button id="miami">마이애미풍</button>
  </div>

  <div id="hint">키보드 WASD / 방향키 또는 화면 버튼으로 조작</div>

  <div id="controls">
    <div class="cluster">
      <button class="control" id="left">◀</button>
      <button class="control" id="right">▶</button>
    </div>
    <div class="cluster">
      <button class="control" id="drs">DRS</button>
      <button class="control pedal" id="brake">■</button>
      <button class="control pedal" id="gas">▲</button>
    </div>
  </div>

  <script type="module">
    import * as THREE from
      "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js";

    // ---------- Three.js 장면 ----------
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x9bc7e5);
    scene.fog = new THREE.Fog(0x9bc7e5, 180, 520);

    const camera = new THREE.PerspectiveCamera(
      62, innerWidth / innerHeight, 0.1, 1000
    );

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setPixelRatio(Math.min(devicePixelRatio, 1.7));
    renderer.setSize(innerWidth, innerHeight);
   
