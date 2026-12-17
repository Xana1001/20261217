---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://xana1001.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://xana1001.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/Xana1001/20261217
📝 **HackMD 筆記**：https://hackmd.io/@Xuu-07/S17g4GbWQl
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:34:58

:::success
```tex!
【角色】你是熟悉 three.js 和p5.js網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 糖果小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來，另外開一個甜點店，進入之後，可以有簡單的加減乘除數學題
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 粉色地板、十字道路、4 棟顏色不同的房子（方塊加四角錐屋頂，多邊形方塊與圓形屋頂，桃果形狀的房子）、多棵不同顏色的樹；甜點店是淺藍色大房子，屋頂招牌用 CanvasTexture 寫「CANDY甜點店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子，帶著一隻貓；遊戲在 game/index.html，數學題目內容寫在math/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】方向鍵或 WASD 走路和轉彎，碰到房子停住；走到甜點店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、甜點店招牌和主角
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到甜點店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
**index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>3D 糖果小鎮 - CANDY甜點店</title>
  <!-- 使用本機 importmap 指定 three 模組路徑，不連外網 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>
  <style>
    /* 重置預設邊距並鎖定全螢幕，避免手機滑動捲動頁面 */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #1a1025;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }

    /* 3D 畫布容器佔滿整個螢幕 */
    #canvas-container {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
    }

    /* 進出店門時的黑幕轉場層 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background-color: #000000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.45s ease;
      z-index: 20;
    }

    #fade-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* 遊戲全螢幕 iframe 蓋在 3D 畫面上方 */
    #game-iframe {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      display: none;
      z-index: 30;
      background: #000;
    }

    #game-iframe.visible {
      display: block;
    }

    /* 畫面提示文字（桌機預設在下方中央） */
    #prompt-text {
      position: fixed;
      left: 50%;
      bottom: 32px;
      transform: translateX(-50%);
      padding: 10px 22px;
      border-radius: 999px;
      background: rgba(35, 16, 52, 0.85);
      color: #fff6fb;
      border: 2px solid #ff77c8;
      font-size: 18px;
      font-weight: bold;
      letter-spacing: 1px;
      box-shadow: 0 6px 20px rgba(255, 119, 200, 0.35);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.2s ease;
      z-index: 15;
      white-space: nowrap;
    }

    #prompt-text.show {
      opacity: 1;
    }

    /* 畫面上方中央的過關橫幅 */
    #clear-banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(-120px);
      padding: 14px 30px;
      border-radius: 18px;
      background: linear-gradient(135deg, #ff4fb8, #ff99d6);
      color: #ffffff;
      font-size: 24px;
      font-weight: 900;
      letter-spacing: 1.5px;
      box-shadow: 0 10px 28px rgba(255, 79, 184, 0.5);
      border: 3px solid #fff0f8;
      transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.35s ease;
      opacity: 0;
      pointer-events: none;
      z-index: 25;
      white-space: nowrap;
    }

    #clear-banner.show {
      transform: translateX(-50%) translateY(0);
      opacity: 1;
    }

    /* 手機版虛擬控制按鈕容器（桌機隱藏） */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 16;
    }

    /* 左下角方向鍵九宮格容器 */
    #dpad {
      position: fixed;
      left: 22px;
      bottom: 22px;
      width: 156px;
      height: 156px;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: repeat(3, 1fr);
      gap: 6px;
      pointer-events: auto;
    }

    .dir-btn {
      background: rgba(42, 22, 62, 0.78);
      border: 2px solid rgba(255, 145, 212, 0.85);
      border-radius: 12px;
      color: #ffffff;
      font-size: 22px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
    }

    .dir-btn:active,
    .dir-btn.pressed {
      background: #ff66c4;
      transform: scale(0.95);
    }

    /* 右下角圓形 E 開門按鈕 */
    #btn-e {
      position: fixed;
      right: 26px;
      bottom: 34px;
      width: 78px;
      height: 78px;
      border-radius: 50%;
      background: linear-gradient(145deg, #ff5ec4, #d9389c);
      border: 3px solid #ffe6f5;
      color: #ffffff;
      font-size: 28px;
      font-weight: 900;
      box-shadow: 0 8px 22px rgba(255, 94, 196, 0.45);
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: auto;
      touch-action: none;
    }

    #btn-e:active,
    #btn-e.pressed {
      transform: scale(0.93);
      background: #ff85d2;
    }

    /* 手機或小螢幕版面：顯示方向鍵與 E 鍵，提示文字改放畫面上方 */
    @media (max-width: 900px), (pointer: coarse) {
      #mobile-controls {
        display: block;
      }

      #prompt-text {
        top: 20px;
        bottom: auto;
        font-size: 16px;
        padding: 8px 18px;
      }

      #clear-banner {
        top: 68px;
        font-size: 19px;
        padding: 10px 20px;
      }
    }
  </style>
</head>
<body>
  <!-- 3D 場景渲染容器 -->
  <div id="canvas-container"></div>

  <!-- 進出店門黑幕 -->
  <div id="fade-overlay"></div>

  <!-- 遊戲全螢幕 iframe -->
  <iframe id="game-iframe" title="電玩闖關遊戲"></iframe>

  <!-- 提示文字 -->
  <div id="prompt-text">按 E 開門</div>

  <!-- 過關橫幅 -->
  <div id="clear-banner">闖關完成！得分 0 / 3</div>

  <!-- 手機觸控控制區 -->
  <div id="mobile-controls">
    <div id="dpad">
      <div></div>
      <button class="dir-btn" id="btn-up" aria-label="向上">↑</button>
      <div></div>
      <button class="dir-btn" id="btn-left" aria-label="向左">←</button>
      <div></div>
      <button class="dir-btn" id="btn-right" aria-label="向右">→</button>
      <div></div>
      <button class="dir-btn" id="btn-down" aria-label="向下">↓</button>
      <div></div>
    </div>
    <button id="btn-e" aria-label="開門">E</button>
  </div>

  <script type="module">
    import * as THREE from "three";

    // =========================================================
    // 1. 初始化 Three.js 場景、相機與渲染器
    // =========================================================
    const container = document.getElementById("canvas-container");
    const promptEl = document.getElementById("prompt-text");
    const clearBannerEl = document.getElementById("clear-banner");
    const fadeOverlayEl = document.getElementById("fade-overlay");
    const gameIframeEl = document.getElementById("game-iframe");

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xffd6eb); // 柔和糖果粉天空背景
    scene.fog = new THREE.Fog(0xffd6eb, 28, 65);

    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      150
    );

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    // =========================================================
    // 2. 燈光設定（環境光 + 平行方向光與陰影）
    // =========================================================
    const hemiLight = new THREE.HemisphereLight(0xfff0f8, 0xff9ec7, 0.95);
    hemiLight.position.set(0, 25, 0);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight(0xffffff, 1.1);
    dirLight.position.set(14, 24, 16);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 1024;
    dirLight.shadow.mapSize.height = 1024;
    dirLight.shadow.camera.near = 2;
    dirLight.shadow.camera.far = 70;
    const d = 24;
    dirLight.shadow.camera.left = -d;
    dirLight.shadow.camera.right = d;
    dirLight.shadow.camera.top = d;
    dirLight.shadow.camera.bottom = -d;
    scene.add(dirLight);

    // =========================================================
    // 3. 40×40 粉色地板與十字道路
    // =========================================================
    const TOWN_SIZE = 40;
    const HALF_TOWN = TOWN_SIZE / 2; // 20

    const groundGeo = new THREE.BoxGeometry(TOWN_SIZE, 1, TOWN_SIZE);
    const groundMat = new THREE.MeshStandardMaterial({
      color: 0xff99cc,
      roughness: 0.75
    });
    const groundMesh = new THREE.Mesh(groundGeo, groundMat);
    groundMesh.position.set(0, -0.5, 0);
    groundMesh.receiveShadow = true;
    scene.add(groundMesh);

    // 十字道路材質（奶油白／淺米色道路）
    const roadMat = new THREE.MeshStandardMaterial({
      color: 0xfff5e4,
      roughness: 0.85
    });

    // 東西向道路（沿 X 軸貫穿）
    const roadEW = new THREE.Mesh(new THREE.BoxGeometry(TOWN_SIZE, 0.08, 4.4), roadMat);
    roadEW.position.set(0, 0.04, 0);
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 南北向道路（沿 Z 軸貫穿）
    const roadNS = new THREE.Mesh(new THREE.BoxGeometry(4.4, 0.08, TOWN_SIZE), roadMat);
    roadNS.position.set(0, 0.04, 0);
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    // 道路中央虛線裝飾
    const lineMat = new THREE.MeshStandardMaterial({ color: 0xffb3d9, roughness: 0.6 });
    for (let i = -18; i <= 18; i += 3) {
      if (Math.abs(i) < 2) continue;
      const dashEW = new THREE.Mesh(new THREE.BoxGeometry(1.4, 0.09, 0.22), lineMat);
      dashEW.position.set(i, 0.045, 0);
      scene.add(dashEW);

      const dashNS = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.09, 1.4), lineMat);
      dashNS.position.set(0, 0.045, i);
      scene.add(dashNS);
    }

    // =========================================================
    // 4. 碰撞箱管理（避免主角穿過房子）
    // =========================================================
    const colliders = []; // 每個元素：{ minX, maxX, minZ, maxZ }

    function addBoxCollider(cx, cz, width, depth) {
      colliders.push({
        minX: cx - width / 2,
        maxX: cx + width / 2,
        minZ: cz - depth / 2,
        maxZ: cz + depth / 2
      });
    }

    // =========================================================
    // 5. 建立「CANDY甜點店」（淺藍色大房子 + 霓虹粉紅招牌 + 轉軸門）
    // =========================================================
    const shopGroup = new THREE.Group();
    const shopX = -9.5;
    const shopZ = -9.5;
    shopGroup.position.set(shopX, 0, shopZ);
    scene.add(shopGroup);

    const shopW = 7.6;
    const shopH = 4.2;
    const shopD = 6.4;

    // 淺藍色大房子主體（留出前門位置，用四塊牆壁圍出門洞方便主角走進店內）
    const lightBlueMat = new THREE.MeshStandardMaterial({
      color: 0x8fd8ff,
      roughness: 0.5
    });
    const trimPinkMat = new THREE.MeshStandardMaterial({
      color: 0xff66c4,
      roughness: 0.4
    });

    // 後牆
    const backWall = new THREE.Mesh(new THREE.BoxGeometry(shopW, shopH, 0.4), lightBlueMat);
    backWall.position.set(0, shopH / 2, -shopD / 2 + 0.2);
    backWall.castShadow = true;
    backWall.receiveShadow = true;
    shopGroup.add(backWall);

    // 左牆
    const leftWall = new THREE.Mesh(new THREE.BoxGeometry(0.4, shopH, shopD), lightBlueMat);
    leftWall.position.set(-shopW / 2 + 0.2, shopH / 2, 0);
    leftWall.castShadow = true;
    leftWall.receiveShadow = true;
    shopGroup.add(leftWall);

    // 右牆
    const rightWall = new THREE.Mesh(new THREE.BoxGeometry(0.4, shopH, shopD), lightBlueMat);
    rightWall.position.set(shopW / 2 - 0.2, shopH / 2, 0);
    rightWall.castShadow = true;
    rightWall.receiveShadow = true;
    shopGroup.add(rightWall);

    // 前牆左側（門寬約 1.8，從 x = -0.9 到 0.9）
    const doorWidth = 1.8;
    const doorHeight = 2.5;
    const sideWallW = (shopW - doorWidth) / 2;

    const frontLeftWall = new THREE.Mesh(new THREE.BoxGeometry(sideWallW, shopH, 0.4), lightBlueMat);
    frontLeftWall.position.set(-(doorWidth / 2 + sideWallW / 2), shopH / 2, shopD / 2 - 0.2);
    frontLeftWall.castShadow = true;
    frontLeftWall.receiveShadow = true;
    shopGroup.add(frontLeftWall);

    // 前牆右側
    const frontRightWall = new THREE.Mesh(new THREE.BoxGeometry(sideWallW, shopH, 0.4), lightBlueMat);
    frontRightWall.position.set(doorWidth / 2 + sideWallW / 2, shopH / 2, shopD / 2 - 0.2);
    frontRightWall.castShadow = true;
    frontRightWall.receiveShadow = true;
    shopGroup.add(frontRightWall);

    // 門上方牆面
    const lintelH = shopH - doorHeight;
    const frontTopWall = new THREE.Mesh(new THREE.BoxGeometry(doorWidth, lintelH, 0.4), lightBlueMat);
    frontTopWall.position.set(0, doorHeight + lintelH / 2, shopD / 2 - 0.2);
    frontTopWall.castShadow = true;
    shopGroup.add(frontTopWall);

    // 粉紅色屋頂造型
    const shopRoof = new THREE.Mesh(
      new THREE.BoxGeometry(shopW + 0.8, 0.8, shopD + 0.8),
      trimPinkMat
    );
    shopRoof.position.set(0, shopH + 0.4, 0);
    shopRoof.castShadow = true;
    shopGroup.add(shopRoof);

    // 用 CanvasTexture 製作屋頂招牌「CANDY甜點店」（霓虹粉紅字）
    const signCanvas = document.createElement("canvas");
    signCanvas.width = 1024;
    signCanvas.height = 256;
    const sCtx = signCanvas.getContext("2d");

    // 招牌底板
    sCtx.fillStyle = "#1b0b2e";
    sCtx.fillRect(0, 0, signCanvas.width, signCanvas.height);

    // 霓虹粉紅邊框
    sCtx.strokeStyle = "#ff4fd8";
    sCtx.lineWidth = 14;
    sCtx.strokeRect(18, 18, signCanvas.width - 36, signCanvas.height - 36);

    // 霓虹粉紅字體發光效果
    sCtx.font = "bold 108px 'Microsoft JhengHei', sans-serif";
    sCtx.textAlign = "center";
    sCtx.textBaseline = "middle";
    sCtx.shadowColor = "#ff2ec4";
    sCtx.shadowBlur = 32;
    sCtx.fillStyle = "#ff85e4";
    sCtx.fillText("CANDY甜點店", signCanvas.width / 2, signCanvas.height / 2 + 6);

    const signTexture = new THREE.CanvasTexture(signCanvas);
    signTexture.colorSpace = THREE.SRGBColorSpace;
    const signBoard = new THREE.Mesh(
      new THREE.BoxGeometry(6.4, 1.5, 0.35),
      new THREE.MeshStandardMaterial({
        map: signTexture,
        emissiveMap: signTexture,
        emissive: new THREE.Color(0xff66cc),
        emissiveIntensity: 0.55,
        roughness: 0.3
      })
    );
    signBoard.position.set(0, shopH + 1.55, shopD / 2 - 0.3);
    signBoard.castShadow = true;
    shopGroup.add(signBoard);

    // 門的轉軸（pivot 放在門左邊緣，讓門可以繞著門邊轉開）
    const doorPivot = new THREE.Group();
    doorPivot.position.set(-doorWidth / 2, 0, shopD / 2 - 0.2);
    shopGroup.add(doorPivot);

    const doorPanel = new THREE.Mesh(
      new THREE.BoxGeometry(doorWidth, doorHeight, 0.16),
      new THREE.MeshStandardMaterial({ color: 0xffb6e6, roughness: 0.4 })
    );
    // 門板中心相對於轉軸往右偏移一半寬度，使門邊剛好在轉軸上
    doorPanel.position.set(doorWidth / 2, doorHeight / 2, 0);
    doorPanel.castShadow = true;
    doorPivot.add(doorPanel);

    // 門把裝飾
    const knob = new THREE.Mesh(
      new THREE.SphereGeometry(0.11, 16, 16),
      new THREE.MeshStandardMaterial({ color: 0xffe066, metalness: 0.4, roughness: 0.2 })
    );
    knob.position.set(doorWidth - 0.25, 1.15, 0.14);
    doorPivot.add(knob);

    // 甜點店碰撞箱（留出門前一小塊通道讓玩家靠近門口按 E）
    addBoxCollider(shopX - (doorWidth / 2 + sideWallW / 2), shopZ + shopD / 2 - 0.2, sideWallW, 0.6);
    addBoxCollider(shopX + (doorWidth / 2 + sideWallW / 2), shopZ + shopD / 2 - 0.2, sideWallW, 0.6);
    addBoxCollider(shopX, shopZ - shopD / 2 + 0.2, shopW, 0.6);
    addBoxCollider(shopX - shopW / 2 + 0.2, shopZ, 0.6, shopD);
    addBoxCollider(shopX + shopW / 2 - 0.2, shopZ, 0.6, shopD);

    // 門的世界座標位置（用於偵測是否在 2 公尺內）
    const doorWorldPos = new THREE.Vector3(shopX, 0, shopZ + shopD / 2 + 0.3);

    // =========================================================
    // 6. 建立其餘 3 棟不同造型的彩色房子
    //    - 房子 2：方塊身體 + 四角錐屋頂
    //    - 房子 3：多邊形方塊（六角柱）+ 圓形屋頂
    //    - 房子 4：桃果形狀的房子（LatheGeometry 旋轉曲面）
    // =========================================================

    // 房子 2：黃色方塊 + 草莓紅四角錐屋頂
    const h2X = 9.5;
    const h2Z = -9.5;
    const house2 = new THREE.Group();
    house2.position.set(h2X, 0, h2Z);
    const h2Body = new THREE.Mesh(
      new THREE.BoxGeometry(4.6, 3.2, 4.6),
      new THREE.MeshStandardMaterial({ color: 0xffe066, roughness: 0.6 })
    );
    h2Body.position.y = 1.6;
    h2Body.castShadow = true;
    h2Body.receiveShadow = true;
    const h2Roof = new THREE.Mesh(
      new THREE.ConeGeometry(3.8, 2.4, 4), // 4 邊形角錐屋頂
      new THREE.MeshStandardMaterial({ color: 0xff5c77, roughness: 0.5 })
    );
    h2Roof.position.y = 3.2 + 1.2;
    h2Roof.rotation.y = Math.PI / 4;
    h2Roof.castShadow = true;
    house2.add(h2Body, h2Roof);
    scene.add(house2);
    addBoxCollider(h2X, h2Z, 4.8, 4.8);

    // 房子 3：薄荷綠多邊形方塊（六角柱）+ 薰衣草紫圓形屋頂
    const h3X = 9.5;
    const h3Z = 9.5;
    const house3 = new THREE.Group();
    house3.position.set(h3X, 0, h3Z);
    const h3Body = new THREE.Mesh(
      new THREE.CylinderGeometry(2.7, 2.7, 3.2, 6), // 六角多邊形方塊屋身
      new THREE.MeshStandardMaterial({ color: 0x8ef0c8, roughness: 0.6 })
    );
    h3Body.position.y = 1.6;
    h3Body.castShadow = true;
    h3Body.receiveShadow = true;
    const h3Roof = new THREE.Mesh(
      new THREE.SphereGeometry(2.85, 24, 16, 0, Math.PI * 2, 0, Math.PI / 2), // 半圓形屋頂
      new THREE.MeshStandardMaterial({ color: 0xb39ddb, roughness: 0.5 })
    );
    h3Roof.position.y = 3.2;
    h3Roof.castShadow = true;
    house3.add(h3Body, h3Roof);
    scene.add(house3);
    addBoxCollider(h3X, h3Z, 5.2, 5.2);

    // 房子 4：桃果形狀的房子（使用 LatheGeometry 勾勒水蜜桃輪廓）
    const h4X = -9.5;
    const h4Z = 9.5;
    const house4 = new THREE.Group();
    house4.position.set(h4X, 0, h4Z);

    const peachPoints = [
      new THREE.Vector2(0.01, 0.0),
      new THREE.Vector2(1.9, 0.2),
      new THREE.Vector2(2.75, 1.3),
      new THREE.Vector2(2.85, 2.5),
      new THREE.Vector2(2.1, 3.6),
      new THREE.Vector2(0.75, 4.2),
      new THREE.Vector2(0.01, 4.35)
    ];
    const peachGeo = new THREE.LatheGeometry(peachPoints, 28);
    const peachMat = new THREE.MeshStandardMaterial({ color: 0xff9478, roughness: 0.5 });
    const peachBody = new THREE.Mesh(peachGeo, peachMat);
    peachBody.castShadow = true;
    peachBody.receiveShadow = true;

    // 桃果頂部小綠葉
    const leafMesh = new THREE.Mesh(
      new THREE.ConeGeometry(0.45, 1.1, 6),
      new THREE.MeshStandardMaterial({ color: 0x5cd68d, roughness: 0.5 })
    );
    leafMesh.position.set(0.35, 4.55, 0);
    leafMesh.rotation.z = -0.5;
    leafMesh.castShadow = true;

    house4.add(peachBody, leafMesh);
    scene.add(house4);
    addBoxCollider(h4X, h4Z, 5.4, 5.4);

    // =========================================================
    // 7. 建立多棵不同顏色的糖果樹
    // =========================================================
    const treeConfigs = [
      { x: -16, z: -4, crownColor: 0xff69b4, type: "cone" },
      { x: -4, z: -16, crownColor: 0x7be0ad, type: "sphere" },
      { x: 4, z: -16, crownColor: 0xffd166, type: "dodeca" },
      { x: 16, z: -4, crownColor: 0xa0c4ff, type: "sphere" },
      { x: 16, z: 4, crownColor: 0xff85a1, type: "cone" },
      { x: 4, z: 16, crownColor: 0xb8f2e6, type: "dodeca" },
      { x: -4, z: 16, crownColor: 0xffb5a7, type: "sphere" },
      { x: -16, z: 4, crownColor: 0xcaffbf, type: "cone" },
      { x: -16, z: -16, crownColor: 0xfde4cf, type: "dodeca" },
      { x: 16, z: -16, crownColor: 0xcbdbff, type: "sphere" },
      { x: 16, z: 16, crownColor: 0xffccd5, type: "cone" },
      { x: -16, z: 16, crownColor: 0xa8e6cf, type: "dodeca" }
    ];

    const trunkMat = new THREE.MeshStandardMaterial({ color: 0x8d5b4c, roughness: 0.8 });

    treeConfigs.forEach((cfg) => {
      const tree = new THREE.Group();
      tree.position.set(cfg.x, 0, cfg.z);

      const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.38, 1.6, 8), trunkMat);
      trunk.position.y = 0.8;
      trunk.castShadow = true;
      tree.add(trunk);

      let crownGeo;
      if (cfg.type === "cone") {
        crownGeo = new THREE.ConeGeometry(1.45, 2.7, 10);
      } else if (cfg.type === "dodeca") {
        crownGeo = new THREE.DodecahedronGeometry(1.35, 0);
      } else {
        crownGeo = new THREE.SphereGeometry(1.35, 16, 14);
      }

      const crownMat = new THREE.MeshStandardMaterial({ color: cfg.crownColor, roughness: 0.6 });
      const crown = new THREE.Mesh(crownGeo, crownMat);
      crown.position.y = 2.55;
      crown.castShadow = true;
      tree.add(crown);

      scene.add(tree);
      addBoxCollider(cfg.x, cfg.z, 1.4, 1.4);
    });

    // =========================================================
    // 8. 建立主角（方塊身體、球形頭、圓柱手腳、紅帽子）與隨行小貓
    // =========================================================
    const playerGroup = new THREE.Group();
    // 初始位置放在十字道路中央偏南一點，清楚看到小鎮、甜點店招牌與主角
    playerGroup.position.set(0, 0, 5.5);
    scene.add(playerGroup);

    // 身體可動骨架群組（方便做跳躍與舉手慶祝）
    const playerRig = new THREE.Group();
    playerGroup.add(playerRig);

    const skinMat = new THREE.MeshStandardMaterial({ color: 0xffe0bd, roughness: 0.6 });
    const shirtMat = new THREE.MeshStandardMaterial({ color: 0x6ec6ff, roughness: 0.5 });
    const pantsMat = new THREE.MeshStandardMaterial({ color: 0x5c6bc0, roughness: 0.6 });
    const redHatMat = new THREE.MeshStandardMaterial({ color: 0xff3b5c, roughness: 0.4 });

    // 方塊身體
    const bodyMesh = new THREE.Mesh(new THREE.BoxGeometry(0.85, 1.0, 0.55), shirtMat);
    bodyMesh.position.y = 1.25;
    bodyMesh.castShadow = true;
    playerRig.add(bodyMesh);

    // 球形頭
    const headMesh = new THREE.Mesh(new THREE.SphereGeometry(0.48, 20, 18), skinMat);
    headMesh.position.y = 2.22;
    headMesh.castShadow = true;
    playerRig.add(headMesh);

    // 紅色帽子（帽沿圓盤 + 帽頂半球/圓錐）
    const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.62, 0.62, 0.08, 20), redHatMat);
    hatBrim.position.y = 2.55;
    hatBrim.castShadow = true;
    const hatTop = new THREE.Mesh(new THREE.SphereGeometry(0.47, 20, 14, 0, Math.PI * 2, 0, Math.PI / 2), redHatMat);
    hatTop.position.y = 2.56;
    hatTop.castShadow = true;
    playerRig.add(hatBrim, hatTop);

    // 左右手臂（圓柱， pivot 設在肩膀方便擺動與舉手）
    const armGeo = new THREE.CylinderGeometry(0.14, 0.13, 0.75, 12);
    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.58, 1.65, 0);
    const leftArmMesh = new THREE.Mesh(armGeo, skinMat);
    leftArmMesh.position.y = -0.32;
    leftArmMesh.castShadow = true;
    leftArmPivot.add(leftArmMesh);
    playerRig.add(leftArmPivot);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.58, 1.65, 0);
    const rightArmMesh = new THREE.Mesh(armGeo, skinMat);
    rightArmMesh.position.y = -0.32;
    rightArmMesh.castShadow = true;
    rightArmPivot.add(rightArmMesh);
    playerRig.add(rightArmPivot);

    // 左右腿（圓柱，pivot 設在臀部方便走路擺動）
    const legGeo = new THREE.CylinderGeometry(0.16, 0.15, 0.75, 12);
    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.22, 0.75, 0);
    const leftLegMesh = new THREE.Mesh(legGeo, pantsMat);
    leftLegMesh.position.y = -0.375;
    leftLegMesh.castShadow = true;
    leftLegPivot.add(leftLegMesh);
    playerRig.add(leftLegPivot);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.22, 0.75, 0);
    const rightLegMesh = new THREE.Mesh(legGeo, pantsMat);
    rightLegMesh.position.y = -0.375;
    rightLegMesh.castShadow = true;
    rightLegPivot.add(rightLegMesh);
    playerRig.add(rightLegPivot);

    // 帶著的一隻小貓（獨立放在場景中跟隨主角）
    const catGroup = new THREE.Group();
    catGroup.position.set(1.15, 0, 6.2);
    const catMat = new THREE.MeshStandardMaterial({ color: 0xfff8f0, roughness: 0.5 });
    const catPinkMat = new THREE.MeshStandardMaterial({ color: 0xff9ebb, roughness: 0.5 });

    const catBody = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.36, 0.65), catMat);
    catBody.position.y = 0.25;
    catBody.castShadow = true;

    const catHead = new THREE.Mesh(new THREE.SphereGeometry(0.3, 16, 14), catMat);
    catHead.position.set(0, 0.55, 0.25);
    catHead.castShadow = true;

    const earGeo = new THREE.ConeGeometry(0.11, 0.22, 4);
    const leftEar = new THREE.Mesh(earGeo, catPinkMat);
    leftEar.position.set(-0.16, 0.82, 0.25);
    const rightEar = new THREE.Mesh(earGeo, catPinkMat);
    rightEar.position.set(0.16, 0.82, 0.25);

    const tail = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.06, 0.55, 8), catMat);
    tail.position.set(0, 0.45, -0.42);
    tail.rotation.x = 0.6;

    catGroup.add(catBody, catHead, leftEar, rightEar, tail);
    scene.add(catGroup);

    // =========================================================
    // 9. 輸入狀態（鍵盤方向鍵/WASD/E + 手機觸控按鈕）
    // =========================================================
    const keys = {
      up: false,
      down: false,
      left: false,
      right: false
    };

    // 遊戲狀態控制變數
    let isEnteringShop = false;   // 正在開門並自動走進店內
    let isInGame = false;         // 正在玩 p5.js 遊戲
    let isExitingShop = false;    // 破關後從店內跑出、跳躍與舉手慶祝
    let doorTargetAngle = 0;      // 門目標旋轉角度（0 為關，約 -1.55 弧度為開）
    let walkCycle = 0;            // 行走擺動相位
    let celebrateTimer = 0;       // 慶祝動作計時器
    let bannerTimeoutId = null;   // 過關橫幅自動隱藏計時器

    function canControlPlayer() {
      return !isEnteringShop && !isInGame && !isExitingShop;
    }

    function triggerInteractE() {
      if (!canControlPlayer()) return;
      const distToDoor = playerGroup.position.distanceTo(doorWorldPos);
      if (distToDoor <= 2.0) {
        startEnterShopSequence();
      }
    }

    window.addEventListener("keydown", (e) => {
      if (isInGame) return; // 遊戲進行中交由 iframe 處理鍵盤
      const code = e.code;
      if (code === "ArrowUp" || code === "KeyW") keys.up = true;
      if (code === "ArrowDown" || code === "KeyS") keys.down = true;
      if (code === "ArrowLeft" || code === "KeyA") keys.left = true;
      if (code === "ArrowRight" || code === "KeyD") keys.right = true;
      if (code === "KeyE") {
        e.preventDefault();
        triggerInteractE();
      }
    });

    window.addEventListener("keyup", (e) => {
      const code = e.code;
      if (code === "ArrowUp" || code === "KeyW") keys.up = false;
      if (code === "ArrowDown" || code === "KeyS") keys.down = false;
      if (code === "ArrowLeft" || code === "KeyA") keys.left = false;
      if (code === "ArrowRight" || code === "KeyD") keys.right = false;
    });

    // 綁定手機虛擬按鍵事件
    function bindHoldButton(btnId, keyName) {
      const btn = document.getElementById(btnId);
      if (!btn) return;
      const press = (ev) => {
        ev.preventDefault();
        keys[keyName] = true;
        btn.classList.add("pressed");
      };
      const release = (ev) => {
        ev.preventDefault();
        keys[keyName] = false;
        btn.classList.remove("pressed");
      };
      btn.addEventListener("pointerdown", press);
      btn.addEventListener("pointerup", release);
      btn.addEventListener("pointerleave", release);
      btn.addEventListener("pointercancel", release);
    }

    bindHoldButton("btn-up", "up");
    bindHoldButton("btn-down", "down");
    bindHoldButton("btn-left", "left");
    bindHoldButton("btn-right", "right");

    const btnE = document.getElementById("btn-e");
    btnE.addEventListener("pointerdown", (ev) => {
      ev.preventDefault();
      btnE.classList.add("pressed");
      triggerInteractE();
    });
    btnE.addEventListener("pointerup", () => btnE.classList.remove("pressed"));
    btnE.addEventListener("pointerleave", () => btnE.classList.remove("pressed"));

    // =========================================================
    // 10. 碰撞檢測與移動輔助函式
    // =========================================================
    const PLAYER_RADIUS = 0.55;
    const PLAYABLE_LIMIT = HALF_TOWN - 1.0; // 限制在 40×40 小鎮邊界內

    function isPositionBlocked(x, z) {
      // 1. 不可走出小鎮邊界
      if (x < -PLAYABLE_LIMIT || x > PLAYABLE_LIMIT || z < -PLAYABLE_LIMIT || z > PLAYABLE_LIMIT) {
        return true;
      }
      // 2. 不可穿過房子與樹木碰撞箱
      for (const box of colliders) {
        const closestX = Math.max(box.minX, Math.min(x, box.maxX));
        const closestZ = Math.max(box.minZ, Math.min(z, box.maxZ));
        const dx = x - closestX;
        const dz = z - closestZ;
        if (dx * dx + dz * dz < PLAYER_RADIUS * PLAYER_RADIUS) {
          return true;
        }
      }
      return false;
    }

    // =========================================================
    // 11. 開門 → 走進店內 → 畫面變黑 → 載入 game/index.html
    // =========================================================
    function startEnterShopSequence() {
      isEnteringShop = true;
      keys.up = keys.down = keys.left = keys.right = false;
      promptEl.classList.remove("show");

      // 門繞著門邊轉開
      doorTargetAngle = -Math.PI * 0.48;

      // 稍微等門轉開一點，讓主角自動走進門裡
      setTimeout(() => {
        const targetInsideX = shopX;
        const targetInsideZ = shopZ + shopD / 2 - 1.2;

        const walkInInterval = setInterval(() => {
          const dx = targetInsideX - playerGroup.position.x;
          const dz = targetInsideZ - playerGroup.position.z;
          const dist = Math.hypot(dx, dz);

          if (dist > 0.12) {
            playerGroup.position.x += (dx / dist) * 0.12;
            playerGroup.position.z += (dz / dist) * 0.12;
            playerGroup.rotation.y = Math.atan2(dx, dz);
            walkCycle += 0.35;
          } else {
            clearInterval(walkInInterval);
            // 畫面變黑
            fadeOverlayEl.classList.add("active");

            setTimeout(() => {
              isEnteringShop = false;
              isInGame = true;
              gameIframeEl.classList.add("visible");
              // 每次進入重新載入 game/index.html，載入後讓 iframe 取得鍵盤焦點
              gameIframeEl.src = "game/index.html";
              gameIframeEl.onload = () => {
                try {
                  gameIframeEl.contentWindow.focus();
                } catch (_) {
                  // 忽略跨來源或特殊環境焦點限制
                }
              };
            }, 480);
          }
        }, 16);
      }, 320);
    }

    // =========================================================
    // 12. 接收遊戲破關 postMessage → 關掉遊戲 → 跑出、跳躍舉手、關門
    // =========================================================
    window.addEventListener("message", (event) => {
      const data = event.data;
      if (!data || data.type !== "game-cleared") return;

      const score = typeof data.score === "number" ? data.score : 0;

      // 關閉遊戲 iframe 並淡出黑幕
      isInGame = false;
      gameIframeEl.classList.remove("visible");
      gameIframeEl.src = "about:blank";
      fadeOverlayEl.classList.remove("active");

      // 主角放在門內準備往外跑出來
      playerGroup.position.set(shopX, 0, shopZ + shopD / 2 - 0.8);
      playerGroup.rotation.y = 0; // 面向 +Z（往外走）
      doorTargetAngle = -Math.PI * 0.48;

      // 顯示上方過關橫幅
      clearBannerEl.textContent = `闖關完成！得分 ${score} / 3`;
      clearBannerEl.classList.add("show");
      if (bannerTimeoutId) clearTimeout(bannerTimeoutId);
      bannerTimeoutId = setTimeout(() => {
        clearBannerEl.classList.remove("show");
      }, 4200);

      // 開始從門裡往外跑，接著跳一下並舉起雙手
      isExitingShop = true;
      celebrateTimer = 0;

      const exitTargetZ = shopZ + shopD / 2 + 2.2;
      const runOutInterval = setInterval(() => {
        if (playerGroup.position.z < exitTargetZ) {
          playerGroup.position.z += 0.14;
          walkCycle += 0.4;
        } else {
          clearInterval(runOutInterval);
          // 跑出來後進入跳躍與舉手慶祝階段（約 1.1 秒）
          celebrateTimer = 1.1;
          setTimeout(() => {
            isExitingShop = false;
            leftArmPivot.rotation.x = 0;
            rightArmPivot.rotation.x = 0;
            playerRig.position.y = 0;
            // 門關上，玩家可以繼續走
            doorTargetAngle = 0;
          }, 1100);
        }
      }, 16);
    });

    // =========================================================
    // 13. 主動畫迴圈（移動、擺動、跟隨相機、門動畫、提示文字）
    // =========================================================
    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      // 1. 門平滑轉開／關上
      doorPivot.rotation.y += (doorTargetAngle - doorPivot.rotation.y) * Math.min(1, dt * 8);

      // 2. 玩家控制移動與轉向
      let moveX = 0;
      let moveZ = 0;
      if (canControlPlayer()) {
        if (keys.up) moveZ -= 1;
        if (keys.down) moveZ += 1;
        if (keys.left) moveX -= 1;
        if (keys.right) moveX += 1;
      }

      const isMovingManually = moveX !== 0 || moveZ !== 0;

      if (isMovingManually) {
        const len = Math.hypot(moveX, moveZ);
        moveX /= len;
        moveZ /= len;

        const speed = 6.5; // 每秒移動公尺數
        const nextX = playerGroup.position.x + moveX * speed * dt;
        const nextZ = playerGroup.position.z + moveZ * speed * dt;

        // 分軸檢測碰撞，讓貼著牆壁滑行更順暢
        if (!isPositionBlocked(nextX, playerGroup.position.z)) {
          playerGroup.position.x = nextX;
        }
        if (!isPositionBlocked(playerGroup.position.x, nextZ)) {
          playerGroup.position.z = nextZ;
        }

        // 轉向面向移動方向
        playerGroup.rotation.y = Math.atan2(moveX, moveZ);
        walkCycle += dt * 11;
      }

      // 3. 手腳擺動或慶祝跳躍舉手
      if (isExitingShop && celebrateTimer > 0) {
        celebrateTimer = Math.max(0, celebrateTimer - dt);
        const progress = 1 - celebrateTimer / 1.1;
        // 跳一下（拋物線高度）
        playerRig.position.y = Math.sin(progress * Math.PI) * 1.15;
        // 舉起雙手（往上方抬起）
        leftArmPivot.rotation.x = -Math.PI * 0.85;
        rightArmPivot.rotation.x = -Math.PI * 0.85;
        leftLegPivot.rotation.x = 0.25;
        rightLegPivot.rotation.x = -0.25;
      } else if (isMovingManually || isEnteringShop || isExitingShop) {
        playerRig.position.y = Math.abs(Math.sin(walkCycle)) * 0.08;
        const swing = Math.sin(walkCycle) * 0.7;
        leftArmPivot.rotation.x = swing;
        rightArmPivot.rotation.x = -swing;
        leftLegPivot.rotation.x = -swing * 0.85;
        rightLegPivot.rotation.x = swing * 0.85;
      } else {
        // 站立待機復位
        playerRig.position.y *= 0.8;
        leftArmPivot.rotation.x *= 0.8;
        rightArmPivot.rotation.x *= 0.8;
        leftLegPivot.rotation.x *= 0.8;
        rightLegPivot.rotation.x *= 0.8;
      }

      // 4. 隨行小貓平滑跟在主角後方側邊
      const behindOffset = new THREE.Vector3(0.95, 0, 1.1).applyAxisAngle(
        new THREE.Vector3(0, 1, 0),
        playerGroup.rotation.y
      );
      const desiredCatX = playerGroup.position.x + behindOffset.x;
      const desiredCatZ = playerGroup.position.z + behindOffset.z;
      const catDx = desiredCatX - catGroup.position.x;
      const catDz = desiredCatZ - catGroup.position.z;
      catGroup.position.x += catDx * Math.min(1, dt * 5);
      catGroup.position.z += catDz * Math.min(1, dt * 5);
      if (Math.hypot(catDx, catDz) > 0.02) {
        catGroup.rotation.y = Math.atan2(catDx, catDz);
        catGroup.position.y = Math.abs(Math.sin(walkCycle * 1.2)) * 0.12;
      } else {
        catGroup.position.y *= 0.85;
      }

      // 5. 走到甜點店門口 2 公尺內顯示「按 E 開門」
      const distToDoor = playerGroup.position.distanceTo(doorWorldPos);
      if (canControlPlayer() && distToDoor <= 2.0) {
        promptEl.textContent = "按 E 開門";
        promptEl.classList.add("show");
      } else {
        promptEl.classList.remove("show");
      }

      // 6. 相機在主角後上方跟隨
      const camDesiredPos = new THREE.Vector3(
        playerGroup.position.x,
        playerGroup.position.y + 7.5,
        playerGroup.position.z + 10.5
      );
      camera.position.lerp(camDesiredPos, Math.min(1, dt * 6));
      camera.lookAt(
        playerGroup.position.x,
        playerGroup.position.y + 1.4,
        playerGroup.position.z - 1.0
      );

      renderer.render(scene, camera);
    }

    animate();

    // =========================================================
    // 14. 視窗大小改變時自動更新相機與渲染器比例
    // =========================================================
    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  </script>
</body>
</html>
```
:::
:::info
**math/index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CANDY甜點店 - 數學小挑戰</title>
  <style>
    /* 糖果甜點店風格版面設定 */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: linear-gradient(135deg, #ffe3f1 0%, #d9f2ff 100%);
      padding: 20px;
    }

    .card {
      width: 100%;
      max-width: 440px;
      background: #ffffff;
      border-radius: 24px;
      padding: 28px 24px;
      box-shadow: 0 12px 32px rgba(255, 105, 180, 0.22);
      border: 3px solid #ff99cc;
      text-align: center;
    }

    h1 {
      color: #e6399b;
      font-size: 24px;
      margin-bottom: 6px;
    }

    .subtitle {
      color: #6c6380;
      font-size: 14px;
      margin-bottom: 20px;
    }

    .status-bar {
      display: flex;
      justify-content: space-between;
      background: #fff0f7;
      padding: 10px 16px;
      border-radius: 14px;
      margin-bottom: 20px;
      color: #8c2d64;
      font-weight: bold;
      font-size: 15px;
    }

    .question-box {
      font-size: 36px;
      font-weight: 900;
      color: #2c2240;
      background: #f5fbff;
      border: 2px dashed #8fd8ff;
      border-radius: 18px;
      padding: 24px 12px;
      margin-bottom: 18px;
    }

    .answer-row {
      display: flex;
      gap: 10px;
      margin-bottom: 14px;
    }

    input[type="number"] {
      flex: 1;
      padding: 12px 14px;
      font-size: 20px;
      border: 2px solid #ffb3d9;
      border-radius: 12px;
      text-align: center;
      outline: none;
    }

    input[type="number"]:focus {
      border-color: #ff4fb8;
    }

    button {
      padding: 12px 20px;
      font-size: 17px;
      font-weight: bold;
      border: none;
      border-radius: 12px;
      cursor: pointer;
      background: #ff4fb8;
      color: #ffffff;
      transition: transform 0.12s ease, opacity 0.15s ease;
    }

    button:active {
      transform: scale(0.96);
    }

    .feedback {
      min-height: 28px;
      font-size: 16px;
      font-weight: bold;
      margin-bottom: 12px;
    }

    .ok {
      color: #198754;
    }

    .err {
      color: #d6336c;
    }

    .restart-btn {
      background: #6ec6ff;
      width: 100%;
      margin-top: 6px;
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>CANDY甜點店 數學小測驗</h1>
    <p class="subtitle">完成加減乘除挑戰，幫小貓挑出最甜的糖果吧！</p>

    <div class="status-bar">
      <span id="progress-text">第 1 / 5 題</span>
      <span id="score-text">得分：0</span>
    </div>

    <div class="question-box" id="question-text">載入中...</div>

    <div class="answer-row">
      <input type="number" id="answer-input" placeholder="輸入答案" autocomplete="off" />
      <button id="submit-btn">送出</button>
    </div>

    <div class="feedback" id="feedback-text"></div>
    <button class="restart-btn" id="restart-btn" style="display: none;">再玩一次</button>
  </div>

  <script>
    // 題目總數設定
    const TOTAL_QUESTIONS = 5;
    let currentIndex = 0;
    let score = 0;
    let currentAnswer = 0;

    const progressEl = document.getElementById("progress-text");
    const scoreEl = document.getElementById("score-text");
    const questionEl = document.getElementById("question-text");
    const inputEl = document.getElementById("answer-input");
    const submitBtn = document.getElementById("submit-btn");
    const feedbackEl = document.getElementById("feedback-text");
    const restartBtn = document.getElementById("restart-btn");

    // 隨機產生整數輔助函式
    function randInt(min, max) {
      return Math.floor(Math.random() * (max - min + 1)) + min;
    }

    // 產生加減乘除題目（除法確保整除、減法避免負數）
    function generateQuestion() {
      const ops = ["+", "-", "×", "÷"];
      const op = ops[randInt(0, ops.length - 1)];
      let a = 0;
      let b = 0;

      if (op === "+") {
        a = randInt(5, 30);
        b = randInt(5, 30);
        currentAnswer = a + b;
      } else if (op === "-") {
        a = randInt(15, 45);
        b = randInt(1, a - 1);
        currentAnswer = a - b;
      } else if (op === "×") {
        a = randInt(2, 9);
        b = randInt(2, 9);
        currentAnswer = a * b;
      } else {
        b = randInt(2, 9);
        currentAnswer = randInt(2, 9);
        a = b * currentAnswer;
      }

      questionEl.textContent = `${a} ${op} ${b} = ?`;
      progressEl.textContent = `第 ${currentIndex + 1} / ${TOTAL_QUESTIONS} 題`;
      inputEl.value = "";
      inputEl.focus();
    }

    // 檢查作答結果並進入下一題或顯示總分
    function checkAnswer() {
      if (currentIndex >= TOTAL_QUESTIONS) return;
      const raw = inputEl.value.trim();
      if (raw === "") {
        feedbackEl.textContent = "請先輸入數字答案喔！";
        feedbackEl.className = "feedback err";
        return;
      }

      const userAns = Number(raw);
      if (userAns === currentAnswer) {
        score += 1;
        scoreEl.textContent = `得分：${score}`;
        feedbackEl.textContent = "答對了！甜甜圈加一顆～";
        feedbackEl.className = "feedback ok";
      } else {
        feedbackEl.textContent = `可惜答錯了，正確答案是 ${currentAnswer}`;
        feedbackEl.className = "feedback err";
      }

      currentIndex += 1;
      if (currentIndex < TOTAL_QUESTIONS) {
        setTimeout(() => {
          feedbackEl.textContent = "";
          generateQuestion();
        }, 750);
      } else {
        questionEl.textContent = `測驗結束！總分 ${score} / ${TOTAL_QUESTIONS}`;
        submitBtn.disabled = true;
        inputEl.disabled = true;
        restartBtn.style.display = "block";
      }
    }

    // 重新開始測驗
    function restartQuiz() {
      currentIndex = 0;
      score = 0;
      scoreEl.textContent = "得分：0";
      feedbackEl.textContent = "";
      submitBtn.disabled = false;
      inputEl.disabled = false;
      restartBtn.style.display = "none";
      generateQuestion();
    }

    submitBtn.addEventListener("click", checkAnswer);
    inputEl.addEventListener("keydown", (e) => {
      if (e.key === "Enter") checkAnswer();
    });
    restartBtn.addEventListener("click", restartQuiz);

    // 初始化第一題
    generateQuestion();
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---

## 詢問AI_2

> 需求卡｜結果：成功｜2026/12/17 15:04:35

:::success
```tex!
【角色】你是熟悉 three.js 和p5.js網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 糖果小鎮網頁：主角可以走進甜點店玩 p5.js 遊戲，闖關完成後從店裡跑出來，另外開一個甜點店，進入之後，可以有簡單的加減乘除數學題
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 粉色地板、十字道路、4 棟顏色不同的房子（方塊加糖果形狀的屋頂，多邊形方塊與圓形屋頂，棒棒糖形狀的房子，拐杖糖形狀的房子）、多棵不同顏色的樹；甜點店是淺藍色大房子，屋頂招牌用 CanvasTexture 寫「CANDY甜點店」（霓虹粉紅字）；棒棒糖店是紅白配色大房子，屋頂招牌用 CanvasTexture 寫「棒棒糖店」（霓虹藍色字）；主角用方塊身體、球形頭、圓柱手腳組成，戴藍色帽子，帶著一隻兔子；小鎮上有許多居民在走路；遊戲在 game/index.html，數學題目內容寫在math/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】方向鍵或 WASD 走路和轉彎，碰到房子停住；走到甜點店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、甜點店招牌和主角
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到甜點店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_2
::::spoiler 按下顯示_程式碼_2
:::info
**index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>3D 糖果小鎮 - CANDY甜點店與棒棒糖店</title>
  <!-- 使用本機 importmap 指定 three 模組路徑，不連外網 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>
  <style>
    /* 重置預設邊距並鎖定全螢幕，避免手機滑動捲動頁面 */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #1a1025;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }

    /* 3D 畫布容器佔滿整個螢幕 */
    #canvas-container {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
    }

    /* 進出店門時的黑幕轉場層 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background-color: #000000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.45s ease;
      z-index: 20;
    }

    #fade-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* 遊戲／數學測驗全螢幕 iframe 蓋在 3D 畫面上方 */
    #game-iframe {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      display: none;
      z-index: 30;
      background: #000;
    }

    #game-iframe.visible {
      display: block;
    }

    /* 畫面提示文字（桌機預設在下方中央） */
    #prompt-text {
      position: fixed;
      left: 50%;
      bottom: 32px;
      transform: translateX(-50%);
      padding: 10px 22px;
      border-radius: 999px;
      background: rgba(35, 16, 52, 0.85);
      color: #fff6fb;
      border: 2px solid #ff77c8;
      font-size: 18px;
      font-weight: bold;
      letter-spacing: 1px;
      box-shadow: 0 6px 20px rgba(255, 119, 200, 0.35);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.2s ease;
      z-index: 15;
      white-space: nowrap;
    }

    #prompt-text.show {
      opacity: 1;
    }

    /* 畫面上方中央的過關橫幅 */
    #clear-banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(-120px);
      padding: 14px 30px;
      border-radius: 18px;
      background: linear-gradient(135deg, #ff4fb8, #ff99d6);
      color: #ffffff;
      font-size: 24px;
      font-weight: 900;
      letter-spacing: 1.5px;
      box-shadow: 0 10px 28px rgba(255, 79, 184, 0.5);
      border: 3px solid #fff0f8;
      transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.35s ease;
      opacity: 0;
      pointer-events: none;
      z-index: 25;
      white-space: nowrap;
    }

    #clear-banner.show {
      transform: translateX(-50%) translateY(0);
      opacity: 1;
    }

    /* 手機版虛擬控制按鈕容器（桌機隱藏） */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 16;
    }

    /* 左下角方向鍵九宮格容器 */
    #dpad {
      position: fixed;
      left: 22px;
      bottom: 22px;
      width: 156px;
      height: 156px;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: repeat(3, 1fr);
      gap: 6px;
      pointer-events: auto;
    }

    .dir-btn {
      background: rgba(42, 22, 62, 0.78);
      border: 2px solid rgba(255, 145, 212, 0.85);
      border-radius: 12px;
      color: #ffffff;
      font-size: 22px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
    }

    .dir-btn:active,
    .dir-btn.pressed {
      background: #ff66c4;
      transform: scale(0.95);
    }

    /* 右下角圓形 E 開門按鈕 */
    #btn-e {
      position: fixed;
      right: 26px;
      bottom: 34px;
      width: 78px;
      height: 78px;
      border-radius: 50%;
      background: linear-gradient(145deg, #ff5ec4, #d9389c);
      border: 3px solid #ffe6f5;
      color: #ffffff;
      font-size: 28px;
      font-weight: 900;
      box-shadow: 0 8px 22px rgba(255, 94, 196, 0.45);
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: auto;
      touch-action: none;
    }

    #btn-e:active,
    #btn-e.pressed {
      transform: scale(0.93);
      background: #ff85d2;
    }

    /* 手機或小螢幕版面：顯示方向鍵與 E 鍵，提示文字改放畫面上方 */
    @media (max-width: 900px), (pointer: coarse) {
      #mobile-controls {
        display: block;
      }

      #prompt-text {
        top: 20px;
        bottom: auto;
        font-size: 16px;
        padding: 8px 18px;
      }

      #clear-banner {
        top: 68px;
        font-size: 19px;
        padding: 10px 20px;
      }
    }
  </style>
</head>
<body>
  <!-- 3D 場景渲染容器 -->
  <div id="canvas-container"></div>

  <!-- 進出店門黑幕 -->
  <div id="fade-overlay"></div>

  <!-- 遊戲／數學測驗全螢幕 iframe -->
  <iframe id="game-iframe" title="小鎮互動遊戲視窗"></iframe>

  <!-- 提示文字 -->
  <div id="prompt-text">按 E 開門</div>

  <!-- 過關橫幅 -->
  <div id="clear-banner">闖關完成！得分 0 / 3</div>

  <!-- 手機觸控控制區 -->
  <div id="mobile-controls">
    <div id="dpad">
      <div></div>
      <button class="dir-btn" id="btn-up" aria-label="向上">↑</button>
      <div></div>
      <button class="dir-btn" id="btn-left" aria-label="向左">←</button>
      <div></div>
      <button class="dir-btn" id="btn-right" aria-label="向右">→</button>
      <div></div>
      <button class="dir-btn" id="btn-down" aria-label="向下">↓</button>
      <div></div>
    </div>
    <button id="btn-e" aria-label="開門">E</button>
  </div>

  <script type="module">
    import * as THREE from "three";

    // =========================================================
    // 1. 初始化 Three.js 場景、相機與渲染器
    // =========================================================
    const container = document.getElementById("canvas-container");
    const promptEl = document.getElementById("prompt-text");
    const clearBannerEl = document.getElementById("clear-banner");
    const fadeOverlayEl = document.getElementById("fade-overlay");
    const gameIframeEl = document.getElementById("game-iframe");

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xffd6eb); // 柔和糖果粉天空背景
    scene.fog = new THREE.Fog(0xffd6eb, 28, 68);

    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      150
    );

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    // =========================================================
    // 2. 燈光設定（環境光 + 平行方向光與陰影）
    // =========================================================
    const hemiLight = new THREE.HemisphereLight(0xfff0f8, 0xff9ec7, 0.95);
    hemiLight.position.set(0, 25, 0);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight(0xffffff, 1.1);
    dirLight.position.set(14, 24, 16);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 1024;
    dirLight.shadow.mapSize.height = 1024;
    dirLight.shadow.camera.near = 2;
    dirLight.shadow.camera.far = 70;
    const d = 24;
    dirLight.shadow.camera.left = -d;
    dirLight.shadow.camera.right = d;
    dirLight.shadow.camera.top = d;
    dirLight.shadow.camera.bottom = -d;
    scene.add(dirLight);

    // =========================================================
    // 3. 40×40 粉色地板與十字道路
    // =========================================================
    const TOWN_SIZE = 40;
    const HALF_TOWN = TOWN_SIZE / 2; // 20

    const groundGeo = new THREE.BoxGeometry(TOWN_SIZE, 1, TOWN_SIZE);
    const groundMat = new THREE.MeshStandardMaterial({
      color: 0xff99cc,
      roughness: 0.75
    });
    const groundMesh = new THREE.Mesh(groundGeo, groundMat);
    groundMesh.position.set(0, -0.5, 0);
    groundMesh.receiveShadow = true;
    scene.add(groundMesh);

    // 十字道路材質（奶油白／淺米色道路）
    const roadMat = new THREE.MeshStandardMaterial({
      color: 0xfff5e4,
      roughness: 0.85
    });

    // 東西向道路（沿 X 軸貫穿）
    const roadEW = new THREE.Mesh(new THREE.BoxGeometry(TOWN_SIZE, 0.08, 4.4), roadMat);
    roadEW.position.set(0, 0.04, 0);
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 南北向道路（沿 Z 軸貫穿）
    const roadNS = new THREE.Mesh(new THREE.BoxGeometry(4.4, 0.08, TOWN_SIZE), roadMat);
    roadNS.position.set(0, 0.04, 0);
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    // 道路中央虛線裝飾
    const lineMat = new THREE.MeshStandardMaterial({ color: 0xffb3d9, roughness: 0.6 });
    for (let i = -18; i <= 18; i += 3) {
      if (Math.abs(i) < 2) continue;
      const dashEW = new THREE.Mesh(new THREE.BoxGeometry(1.4, 0.09, 0.22), lineMat);
      dashEW.position.set(i, 0.045, 0);
      scene.add(dashEW);

      const dashNS = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.09, 1.4), lineMat);
      dashNS.position.set(0, 0.045, i);
      scene.add(dashNS);
    }

    // =========================================================
    // 4. 碰撞箱管理（避免主角穿過房子）
    // =========================================================
    const colliders = []; // 每個元素：{ minX, maxX, minZ, maxZ }

    function addBoxCollider(cx, cz, width, depth) {
      colliders.push({
        minX: cx - width / 2,
        maxX: cx + width / 2,
        minZ: cz - depth / 2,
        maxZ: cz + depth / 2
      });
    }

    // 建立霓虹招牌紋理輔助函式（使用 CanvasTexture）
    function createNeonSignTexture(text, borderColor, textColor, glowColor) {
      const signCanvas = document.createElement("canvas");
      signCanvas.width = 1024;
      signCanvas.height = 256;
      const sCtx = signCanvas.getContext("2d");

      sCtx.fillStyle = "#1b0b2e";
      sCtx.fillRect(0, 0, signCanvas.width, signCanvas.height);

      sCtx.strokeStyle = borderColor;
      sCtx.lineWidth = 14;
      sCtx.strokeRect(18, 18, signCanvas.width - 36, signCanvas.height - 36);

      sCtx.font = "bold 104px 'Microsoft JhengHei', sans-serif";
      sCtx.textAlign = "center";
      sCtx.textBaseline = "middle";
      sCtx.shadowColor = glowColor;
      sCtx.shadowBlur = 32;
      sCtx.fillStyle = textColor;
      sCtx.fillText(text, signCanvas.width / 2, signCanvas.height / 2 + 6);

      const tex = new THREE.CanvasTexture(signCanvas);
      tex.colorSpace = THREE.SRGBColorSpace;
      return tex;
    }

    // =========================================================
    // 5. 共用商店建立函式（留出前門洞、裝上轉軸門與屋頂霓虹招牌）
    // =========================================================
    const shops = []; // 存放兩間可進入的店面資訊

    function createEnterableShop(options) {
      const {
        name,
        x,
        z,
        wallColor,
        roofColor,
        doorColor,
        signText,
        signBorder,
        signTextColor,
        signGlow,
        targetUrl,
        totalScore
      } = options;

      const group = new THREE.Group();
      group.position.set(x, 0, z);
      scene.add(group);

      const shopW = 7.2;
      const shopH = 4.2;
      const shopD = 6.0;
      const doorWidth = 1.8;
      const doorHeight = 2.5;
      const sideWallW = (shopW - doorWidth) / 2;

      const wallMat = new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.5 });
      const roofMat = new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.4 });

      // 後牆
      const backWall = new THREE.Mesh(new THREE.BoxGeometry(shopW, shopH, 0.4), wallMat);
      backWall.position.set(0, shopH / 2, -shopD / 2 + 0.2);
      backWall.castShadow = true;
      backWall.receiveShadow = true;
      group.add(backWall);

      // 左牆與右牆
      const leftWall = new THREE.Mesh(new THREE.BoxGeometry(0.4, shopH, shopD), wallMat);
      leftWall.position.set(-shopW / 2 + 0.2, shopH / 2, 0);
      leftWall.castShadow = true;
      leftWall.receiveShadow = true;
      group.add(leftWall);

      const rightWall = new THREE.Mesh(new THREE.BoxGeometry(0.4, shopH, shopD), wallMat);
      rightWall.position.set(shopW / 2 - 0.2, shopH / 2, 0);
      rightWall.castShadow = true;
      rightWall.receiveShadow = true;
      group.add(rightWall);

      // 前牆左、右、上方
      const frontLeftWall = new THREE.Mesh(new THREE.BoxGeometry(sideWallW, shopH, 0.4), wallMat);
      frontLeftWall.position.set(-(doorWidth / 2 + sideWallW / 2), shopH / 2, shopD / 2 - 0.2);
      frontLeftWall.castShadow = true;
      group.add(frontLeftWall);

      const frontRightWall = new THREE.Mesh(new THREE.BoxGeometry(sideWallW, shopH, 0.4), wallMat);
      frontRightWall.position.set(doorWidth / 2 + sideWallW / 2, shopH / 2, shopD / 2 - 0.2);
      frontRightWall.castShadow = true;
      group.add(frontRightWall);

      const lintelH = shopH - doorHeight;
      const frontTopWall = new THREE.Mesh(new THREE.BoxGeometry(doorWidth, lintelH, 0.4), wallMat);
      frontTopWall.position.set(0, doorHeight + lintelH / 2, shopD / 2 - 0.2);
      frontTopWall.castShadow = true;
      group.add(frontTopWall);

      // 屋頂
      const roof = new THREE.Mesh(new THREE.BoxGeometry(shopW + 0.8, 0.8, shopD + 0.8), roofMat);
      roof.position.set(0, shopH + 0.4, 0);
      roof.castShadow = true;
      group.add(roof);

      // 屋頂霓虹招牌
      const signTexture = createNeonSignTexture(signText, signBorder, signTextColor, signGlow);
      const signBoard = new THREE.Mesh(
        new THREE.BoxGeometry(6.2, 1.5, 0.35),
        new THREE.MeshStandardMaterial({
          map: signTexture,
          emissiveMap: signTexture,
          emissive: new THREE.Color(signGlow),
          emissiveIntensity: 0.55,
          roughness: 0.3
        })
      );
      signBoard.position.set(0, shopH + 1.55, shopD / 2 - 0.3);
      signBoard.castShadow = true;
      group.add(signBoard);

      // 門的轉軸（pivot 放在門左邊緣）
      const doorPivot = new THREE.Group();
      doorPivot.position.set(-doorWidth / 2, 0, shopD / 2 - 0.2);
      group.add(doorPivot);

      const doorPanel = new THREE.Mesh(
        new THREE.BoxGeometry(doorWidth, doorHeight, 0.16),
        new THREE.MeshStandardMaterial({ color: doorColor, roughness: 0.4 })
      );
      doorPanel.position.set(doorWidth / 2, doorHeight / 2, 0);
      doorPanel.castShadow = true;
      doorPivot.add(doorPanel);

      const knob = new THREE.Mesh(
        new THREE.SphereGeometry(0.11, 16, 16),
        new THREE.MeshStandardMaterial({ color: 0xffe066, metalness: 0.4, roughness: 0.2 })
      );
      knob.position.set(doorWidth - 0.25, 1.15, 0.14);
      doorPivot.add(knob);

      // 商店碰撞箱（留出門前通道）
      addBoxCollider(x - (doorWidth / 2 + sideWallW / 2), z + shopD / 2 - 0.2, sideWallW, 0.6);
      addBoxCollider(x + (doorWidth / 2 + sideWallW / 2), z + shopD / 2 - 0.2, sideWallW, 0.6);
      addBoxCollider(x, z - shopD / 2 + 0.2, shopW, 0.6);
      addBoxCollider(x - shopW / 2 + 0.2, z, 0.6, shopD);
      addBoxCollider(x + shopW / 2 - 0.2, z, 0.6, shopD);

      shops.push({
        name,
        x,
        z,
        shopD,
        doorPivot,
        doorTargetAngle: 0,
        doorWorldPos: new THREE.Vector3(x, 0, z + shopD / 2 + 0.3),
        targetUrl,
        totalScore
      });
    }

    // 商店 A：CANDY甜點店（淺藍色大房子、霓虹粉紅字，進入玩 game/index.html）
    createEnterableShop({
      name: "CANDY甜點店",
      x: -9.5,
      z: -8.5,
      wallColor: 0x8fd8ff,
      roofColor: 0xff66c4,
      doorColor: 0xffb6e6,
      signText: "CANDY甜點店",
      signBorder: "#ff4fd8",
      signTextColor: "#ff85e4",
      signGlow: "#ff2ec4",
      targetUrl: "game/index.html",
      totalScore: 3
    });

    // 商店 B：棒棒糖店（紅白配色大房子、霓虹藍色字，進入玩 math/index.html）
    createEnterableShop({
      name: "棒棒糖店",
      x: 9.5,
      z: -8.5,
      wallColor: 0xffffff,
      roofColor: 0xff3b5c,
      doorColor: 0xff5e78,
      signText: "棒棒糖店",
      signBorder: "#33b8ff",
      signTextColor: "#80d8ff",
      signGlow: "#0099ff",
      targetUrl: "math/index.html",
      totalScore: 5
    });

    // =========================================================
    // 6. 建立 4 棟顏色不同的造型房子
    //    - 房子 1：方塊加糖果形狀屋頂
    //    - 房子 2：多邊形方塊與圓形屋頂
    //    - 房子 3：棒棒糖形狀的房子
    //    - 房子 4：拐杖糖形狀的房子
    // =========================================================

    // 房子 1：黃色方塊 + 螺旋糖果形狀屋頂
    const h1X = -10.5, h1Z = 8.5;
    const house1 = new THREE.Group();
    house1.position.set(h1X, 0, h1Z);
    const h1Body = new THREE.Mesh(
      new THREE.BoxGeometry(4.2, 3.0, 4.2),
      new THREE.MeshStandardMaterial({ color: 0xffe066, roughness: 0.6 })
    );
    h1Body.position.y = 1.5;
    h1Body.castShadow = true;
    const candyRoof1 = new THREE.Mesh(
      new THREE.TorusGeometry(1.5, 0.55, 16, 28),
      new THREE.MeshStandardMaterial({ color: 0xff5c8a, roughness: 0.4 })
    );
    candyRoof1.rotation.x = Math.PI / 2;
    candyRoof1.position.y = 3.2;
    candyRoof1.castShadow = true;
    const candyRoof2 = new THREE.Mesh(
      new THREE.SphereGeometry(1.0, 16, 16),
      new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.4 })
    );
    candyRoof2.position.y = 3.5;
    house1.add(h1Body, candyRoof1, candyRoof2);
    scene.add(house1);
    addBoxCollider(h1X, h1Z, 4.4, 4.4);

    // 房子 2：薄荷綠多邊形方塊（六角柱）+ 紫色圓形屋頂
    const h2X = 10.5, h2Z = 8.5;
    const house2 = new THREE.Group();
    house2.position.set(h2X, 0, h2Z);
    const h2Body = new THREE.Mesh(
      new THREE.CylinderGeometry(2.5, 2.5, 3.0, 6),
      new THREE.MeshStandardMaterial({ color: 0x8ef0c8, roughness: 0.6 })
    );
    h2Body.position.y = 1.5;
    h2Body.castShadow = true;
    const h2Roof = new THREE.Mesh(
      new THREE.SphereGeometry(2.65, 24, 16, 0, Math.PI * 2, 0, Math.PI / 2),
      new THREE.MeshStandardMaterial({ color: 0xb39ddb, roughness: 0.5 })
    );
    h2Roof.position.y = 3.0;
    h2Roof.castShadow = true;
    house2.add(h2Body, h2Roof);
    scene.add(house2);
    addBoxCollider(h2X, h2Z, 4.8, 4.8);

    // 房子 3：棒棒糖形狀的房子（白色粗棒 + 彩色大圓盤糖果屋身）
    const h3X = -15.5, h3Z = -0.5;
    const house3 = new THREE.Group();
    house3.position.set(h3X, 0, h3Z);
    const stick = new THREE.Mesh(
      new THREE.CylinderGeometry(0.45, 0.55, 2.8, 12),
      new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.5 })
    );
    stick.position.y = 1.4;
    stick.castShadow = true;
    const popHead = new THREE.Mesh(
      new THREE.CylinderGeometry(2.2, 2.2, 1.1, 24),
      new THREE.MeshStandardMaterial({ color: 0xff85c0, roughness: 0.35 })
    );
    popHead.rotation.z = Math.PI / 2;
    popHead.position.y = 3.8;
    popHead.castShadow = true;
    const popRing = new THREE.Mesh(
      new THREE.TorusGeometry(1.5, 0.25, 12, 24),
      new THREE.MeshStandardMaterial({ color: 0xffe066, roughness: 0.3 })
    );
    popRing.rotation.y = Math.PI / 2;
    popRing.position.set(0.56, 3.8, 0);
    house3.add(stick, popHead, popRing);
    scene.add(house3);
    addBoxCollider(h3X, h3Z, 3.0, 3.2);

    // 房子 4：拐杖糖形狀的房子（用 CatmullRomCurve3 + TubeGeometry 彎成拐杖糖）
    const h4X = 15.5, h4Z = -0.5;
    const house4 = new THREE.Group();
    house4.position.set(h4X, 0, h4Z);
    const caneCurve = new THREE.CatmullRomCurve3([
      new THREE.Vector3(0, 0, 0),
      new THREE.Vector3(0, 3.4, 0),
      new THREE.Vector3(0.4, 4.7, 0),
      new THREE.Vector3(1.5, 4.7, 0),
      new THREE.Vector3(1.9, 3.6, 0)
    ]);
    const caneGeo = new THREE.TubeGeometry(caneCurve, 28, 0.65, 14, false);
    const caneMesh = new THREE.Mesh(
      caneGeo,
      new THREE.MeshStandardMaterial({ color: 0xff3b5c, roughness: 0.4 })
    );
    caneMesh.castShadow = true;
    // 拐杖糖白色裝飾環
    for (let i = 0; i < 4; i++) {
      const band = new THREE.Mesh(
        new THREE.TorusGeometry(0.67, 0.14, 10, 18),
        new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.5 })
      );
      band.rotation.x = Math.PI / 2;
      band.position.y = 0.7 + i * 0.8;
      house4.add(band);
    }
    house4.add(caneMesh);
    scene.add(house4);
    addBoxCollider(h4X + 0.5, h4Z, 3.2, 2.2);

    // =========================================================
    // 7. 建立多棵不同顏色的糖果樹
    // =========================================================
    const treeConfigs = [
      { x: -16, z: -15, crownColor: 0xff69b4, type: "cone" },
      { x: -4, z: -16, crownColor: 0x7be0ad, type: "sphere" },
      { x: 4, z: -16, crownColor: 0xffd166, type: "dodeca" },
      { x: 16, z: -15, crownColor: 0xa0c4ff, type: "sphere" },
      { x: 4, z: 16, crownColor: 0xb8f2e6, type: "dodeca" },
      { x: -4, z: 16, crownColor: 0xffb5a7, type: "sphere" },
      { x: 16, z: 15, crownColor: 0xffccd5, type: "cone" },
      { x: -16, z: 15, crownColor: 0xa8e6cf, type: "dodeca" }
    ];

    const trunkMat = new THREE.MeshStandardMaterial({ color: 0x8d5b4c, roughness: 0.8 });

    treeConfigs.forEach((cfg) => {
      const tree = new THREE.Group();
      tree.position.set(cfg.x, 0, cfg.z);

      const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.38, 1.6, 8), trunkMat);
      trunk.position.y = 0.8;
      trunk.castShadow = true;
      tree.add(trunk);

      let crownGeo;
      if (cfg.type === "cone") {
        crownGeo = new THREE.ConeGeometry(1.45, 2.7, 10);
      } else if (cfg.type === "dodeca") {
        crownGeo = new THREE.DodecahedronGeometry(1.35, 0);
      } else {
        crownGeo = new THREE.SphereGeometry(1.35, 16, 14);
      }

      const crown = new THREE.Mesh(
        crownGeo,
        new THREE.MeshStandardMaterial({ color: cfg.crownColor, roughness: 0.6 })
      );
      crown.position.y = 2.55;
      crown.castShadow = true;
      tree.add(crown);

      scene.add(tree);
      addBoxCollider(cfg.x, cfg.z, 1.4, 1.4);
    });

    // =========================================================
    // 8. 建立主角（方塊身體、球形頭、圓柱手腳、藍色帽子）與隨行兔子
    // =========================================================
    const playerGroup = new THREE.Group();
    playerGroup.position.set(0, 0, 5.5);
    scene.add(playerGroup);

    const playerRig = new THREE.Group();
    playerGroup.add(playerRig);

    const skinMat = new THREE.MeshStandardMaterial({ color: 0xffe0bd, roughness: 0.6 });
    const shirtMat = new THREE.MeshStandardMaterial({ color: 0xffb3d9, roughness: 0.5 });
    const pantsMat = new THREE.MeshStandardMaterial({ color: 0x5c6bc0, roughness: 0.6 });
    const blueHatMat = new THREE.MeshStandardMaterial({ color: 0x2979ff, roughness: 0.4 });

    // 方塊身體
    const bodyMesh = new THREE.Mesh(new THREE.BoxGeometry(0.85, 1.0, 0.55), shirtMat);
    bodyMesh.position.y = 1.25;
    bodyMesh.castShadow = true;
    playerRig.add(bodyMesh);

    // 球形頭
    const headMesh = new THREE.Mesh(new THREE.SphereGeometry(0.48, 20, 18), skinMat);
    headMesh.position.y = 2.22;
    headMesh.castShadow = true;
    playerRig.add(headMesh);

    // 藍色帽子（帽沿圓盤 + 帽頂半球）
    const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.62, 0.62, 0.08, 20), blueHatMat);
    hatBrim.position.y = 2.55;
    hatBrim.castShadow = true;
    const hatTop = new THREE.Mesh(new THREE.SphereGeometry(0.47, 20, 14, 0, Math.PI * 2, 0, Math.PI / 2), blueHatMat);
    hatTop.position.y = 2.56;
    hatTop.castShadow = true;
    playerRig.add(hatBrim, hatTop);

    // 左右圓柱手臂（pivot 在肩膀）
    const armGeo = new THREE.CylinderGeometry(0.14, 0.13, 0.75, 12);
    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.58, 1.65, 0);
    const leftArmMesh = new THREE.Mesh(armGeo, skinMat);
    leftArmMesh.position.y = -0.32;
    leftArmMesh.castShadow = true;
    leftArmPivot.add(leftArmMesh);
    playerRig.add(leftArmPivot);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.58, 1.65, 0);
    const rightArmMesh = new THREE.Mesh(armGeo, skinMat);
    rightArmMesh.position.y = -0.32;
    rightArmMesh.castShadow = true;
    rightArmPivot.add(rightArmMesh);
    playerRig.add(rightArmPivot);

    // 左右圓柱腿（pivot 在臀部）
    const legGeo = new THREE.CylinderGeometry(0.16, 0.15, 0.75, 12);
    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.22, 0.75, 0);
    const leftLegMesh = new THREE.Mesh(legGeo, pantsMat);
    leftLegMesh.position.y = -0.375;
    leftLegMesh.castShadow = true;
    leftLegPivot.add(leftLegMesh);
    playerRig.add(leftLegPivot);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.22, 0.75, 0);
    const rightLegMesh = new THREE.Mesh(legGeo, pantsMat);
    rightLegMesh.position.y = -0.375;
    rightLegMesh.castShadow = true;
    rightLegPivot.add(rightLegMesh);
    playerRig.add(rightLegPivot);

    // 隨行的小兔子（長耳朵、圓尾巴、白色身體）
    const rabbitGroup = new THREE.Group();
    rabbitGroup.position.set(1.15, 0, 6.2);
    const rabbitMat = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.5 });
    const rabbitPinkMat = new THREE.MeshStandardMaterial({ color: 0xffa6c9, roughness: 0.5 });

    const rBody = new THREE.Mesh(new THREE.SphereGeometry(0.32, 16, 14), rabbitMat);
    rBody.position.y = 0.3;
    rBody.scale.set(0.9, 0.85, 1.2);
    rBody.castShadow = true;

    const rHead = new THREE.Mesh(new THREE.SphereGeometry(0.26, 16, 14), rabbitMat);
    rHead.position.set(0, 0.62, 0.25);
    rHead.castShadow = true;

    const earGeo = new THREE.CylinderGeometry(0.06, 0.08, 0.48, 10);
    const leftEar = new THREE.Mesh(earGeo, rabbitPinkMat);
    leftEar.position.set(-0.12, 0.98, 0.22);
    leftEar.rotation.z = 0.12;
    const rightEar = new THREE.Mesh(earGeo, rabbitPinkMat);
    rightEar.position.set(0.12, 0.98, 0.22);
    rightEar.rotation.z = -0.12;

    const rTail = new THREE.Mesh(new THREE.SphereGeometry(0.12, 12, 12), rabbitMat);
    rTail.position.set(0, 0.28, -0.38);

    rabbitGroup.add(rBody, rHead, leftEar, rightEar, rTail);
    scene.add(rabbitGroup);

    // =========================================================
    // 9. 小鎮居民（在道路上來回散步並擺動手腳）
    // =========================================================
    const npcs = [];
    const npcColors = [0xff8a80, 0xffd180, 0xa7ffeb, 0x80d8ff, 0xea80fc, 0xccff90, 0xff9e80, 0x8c9eff];

    for (let i = 0; i < 8; i++) {
      const npc = new THREE.Group();
      const shirtColor = npcColors[i % npcColors.length];
      const npcBody = new THREE.Mesh(
        new THREE.BoxGeometry(0.65, 0.85, 0.45),
        new THREE.MeshStandardMaterial({ color: shirtColor, roughness: 0.6 })
      );
      npcBody.position.y = 1.05;
      npcBody.castShadow = true;

      const npcHead = new THREE.Mesh(new THREE.SphereGeometry(0.36, 14, 12), skinMat);
      npcHead.position.y = 1.8;
      npcHead.castShadow = true;

      const npcLLeg = new THREE.Mesh(
        new THREE.CylinderGeometry(0.12, 0.11, 0.6, 8),
        pantsMat
      );
      npcLLeg.position.set(-0.16, 0.3, 0);

      const npcRLeg = new THREE.Mesh(
        new THREE.CylinderGeometry(0.12, 0.11, 0.6, 8),
        pantsMat
      );
      npcRLeg.position.set(0.16, 0.3, 0);

      npc.add(npcBody, npcHead, npcLLeg, npcRLeg);

      // 一半在東西向道路走，一半在南北向道路走
      const isEW = i % 2 === 0;
      const laneOffset = i % 4 < 2 ? -1.2 : 1.2;
      const startPos = -14 + (i * 3.8);
      if (isEW) {
        npc.position.set(startPos, 0, laneOffset);
      } else {
        npc.position.set(laneOffset, 0, startPos);
      }

      scene.add(npc);
      npcs.push({
        group: npc,
        leftLeg: npcLLeg,
        rightLeg: npcRLeg,
        isEW,
        dir: i % 4 < 2 ? 1 : -1,
        speed: 1.8 + (i % 3) * 0.5,
        phase: i * 1.1
      });
    }

    // =========================================================
    // 10. 輸入狀態（鍵盤方向鍵/WASD/E + 手機觸控按鈕）
    // =========================================================
    const keys = { up: false, down: false, left: false, right: false };

    let isEnteringShop = false;
    let isInGame = false;
    let isExitingShop = false;
    let activeShop = null; // 記錄目前正在互動的商店（甜點店或棒棒糖店）
    let walkCycle = 0;
    let celebrateTimer = 0;
    let bannerTimeoutId = null;

    function canControlPlayer() {
      return !isEnteringShop && !isInGame && !isExitingShop;
    }

    // 找出目前距離主角 2 公尺內最近的商店
    function getNearbyShop() {
      for (const s of shops) {
        if (playerGroup.position.distanceTo(s.doorWorldPos) <= 2.0) {
          return s;
        }
      }
      return null;
    }

    function triggerInteractE() {
      if (!canControlPlayer()) return;
      const nearby = getNearbyShop();
      if (nearby) {
        activeShop = nearby;
        startEnterShopSequence(nearby);
      }
    }

    window.addEventListener("keydown", (e) => {
      if (isInGame) return;
      const code = e.code;
      if (code === "ArrowUp" || code === "KeyW") keys.up = true;
      if (code === "ArrowDown" || code === "KeyS") keys.down = true;
      if (code === "ArrowLeft" || code === "KeyA") keys.left = true;
      if (code === "ArrowRight" || code === "KeyD") keys.right = true;
      if (code === "KeyE") {
        e.preventDefault();
        triggerInteractE();
      }
    });

    window.addEventListener("keyup", (e) => {
      const code = e.code;
      if (code === "ArrowUp" || code === "KeyW") keys.up = false;
      if (code === "ArrowDown" || code === "KeyS") keys.down = false;
      if (code === "ArrowLeft" || code === "KeyA") keys.left = false;
      if (code === "ArrowRight" || code === "KeyD") keys.right = false;
    });

    function bindHoldButton(btnId, keyName) {
      const btn = document.getElementById(btnId);
      if (!btn) return;
      const press = (ev) => {
        ev.preventDefault();
        keys[keyName] = true;
        btn.classList.add("pressed");
      };
      const release = (ev) => {
        ev.preventDefault();
        keys[keyName] = false;
        btn.classList.remove("pressed");
      };
      btn.addEventListener("pointerdown", press);
      btn.addEventListener("pointerup", release);
      btn.addEventListener("pointerleave", release);
      btn.addEventListener("pointercancel", release);
    }

    bindHoldButton("btn-up", "up");
    bindHoldButton("btn-down", "down");
    bindHoldButton("btn-left", "left");
    bindHoldButton("btn-right", "right");

    const btnE = document.getElementById("btn-e");
    btnE.addEventListener("pointerdown", (ev) => {
      ev.preventDefault();
      btnE.classList.add("pressed");
      triggerInteractE();
    });
    btnE.addEventListener("pointerup", () => btnE.classList.remove("pressed"));
    btnE.addEventListener("pointerleave", () => btnE.classList.remove("pressed"));

    // =========================================================
    // 11. 碰撞檢測
    // =========================================================
    const PLAYER_RADIUS = 0.55;
    const PLAYABLE_LIMIT = HALF_TOWN - 1.0;

    function isPositionBlocked(x, z) {
      if (x < -PLAYABLE_LIMIT || x > PLAYABLE_LIMIT || z < -PLAYABLE_LIMIT || z > PLAYABLE_LIMIT) {
        return true;
      }
      for (const box of colliders) {
        const closestX = Math.max(box.minX, Math.min(x, box.maxX));
        const closestZ = Math.max(box.minZ, Math.min(z, box.maxZ));
        const dx = x - closestX;
        const dz = z - closestZ;
        if (dx * dx + dz * dz < PLAYER_RADIUS * PLAYER_RADIUS) {
          return true;
        }
      }
      return false;
    }

    // =========================================================
    // 12. 開門 → 走進店內 → 畫面變黑 → 載入對應頁面
    // =========================================================
    function startEnterShopSequence(shop) {
      isEnteringShop = true;
      keys.up = keys.down = keys.left = keys.right = false;
      promptEl.classList.remove("show");

      shop.doorTargetAngle = -Math.PI * 0.48;

      setTimeout(() => {
        const targetInsideX = shop.x;
        const targetInsideZ = shop.z + shop.shopD / 2 - 1.1;

        const walkInInterval = setInterval(() => {
          const dx = targetInsideX - playerGroup.position.x;
          const dz = targetInsideZ - playerGroup.position.z;
          const dist = Math.hypot(dx, dz);

          if (dist > 0.12) {
            playerGroup.position.x += (dx / dist) * 0.12;
            playerGroup.position.z += (dz / dist) * 0.12;
            playerGroup.rotation.y = Math.atan2(dx, dz);
            walkCycle += 0.35;
          } else {
            clearInterval(walkInInterval);
            fadeOverlayEl.classList.add("active");

            setTimeout(() => {
              isEnteringShop = false;
              isInGame = true;
              gameIframeEl.classList.add("visible");
              gameIframeEl.src = shop.targetUrl;
              gameIframeEl.onload = () => {
                try {
                  gameIframeEl.contentWindow.focus();
                } catch (_) {}
              };
            }, 480);
          }
        }, 16);
      }, 320);
    }

    // =========================================================
    // 13. 接收 postMessage { type: "game-cleared", score } 回到小鎮慶祝
    // =========================================================
    window.addEventListener("message", (event) => {
      const data = event.data;
      if (!data || data.type !== "game-cleared") return;

      const shop = activeShop || shops[0];
      const score = typeof data.score === "number" ? data.score : 0;

      isInGame = false;
      gameIframeEl.classList.remove("visible");
      gameIframeEl.src = "about:blank";
      fadeOverlayEl.classList.remove("active");

      playerGroup.position.set(shop.x, 0, shop.z + shop.shopD / 2 - 0.7);
      playerGroup.rotation.y = 0;
      shop.doorTargetAngle = -Math.PI * 0.48;

      clearBannerEl.textContent = `闖關完成！得分 ${score} / ${shop.totalScore}`;
      clearBannerEl.classList.add("show");
      if (bannerTimeoutId) clearTimeout(bannerTimeoutId);
      bannerTimeoutId = setTimeout(() => {
        clearBannerEl.classList.remove("show");
      }, 4200);

      isExitingShop = true;
      celebrateTimer = 0;

      const exitTargetZ = shop.z + shop.shopD / 2 + 2.2;
      const runOutInterval = setInterval(() => {
        if (playerGroup.position.z < exitTargetZ) {
          playerGroup.position.z += 0.14;
          walkCycle += 0.4;
        } else {
          clearInterval(runOutInterval);
          celebrateTimer = 1.1;
          setTimeout(() => {
            isExitingShop = false;
            leftArmPivot.rotation.x = 0;
            rightArmPivot.rotation.x = 0;
            playerRig.position.y = 0;
            shop.doorTargetAngle = 0;
          }, 1100);
        }
      }, 16);
    });

    // =========================================================
    // 14. 主動畫迴圈
    // =========================================================
    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      // 1. 所有商店門平滑開關
      for (const s of shops) {
        s.doorPivot.rotation.y += (s.doorTargetAngle - s.doorPivot.rotation.y) * Math.min(1, dt * 8);
      }

      // 2. 更新小鎮居民散步動畫
      for (const n of npcs) {
        n.phase += dt * 7;
        if (n.isEW) {
          n.group.position.x += n.dir * n.speed * dt;
          if (n.group.position.x > 16) n.dir = -1;
          if (n.group.position.x < -16) n.dir = 1;
          n.group.rotation.y = n.dir > 0 ? Math.PI / 2 : -Math.PI / 2;
        } else {
          n.group.position.z += n.dir * n.speed * dt;
          if (n.group.position.z > 16) n.dir = -1;
          if (n.group.position.z < -16) n.dir = 1;
          n.group.rotation.y = n.dir > 0 ? 0 : Math.PI;
        }
        const legSwing = Math.sin(n.phase) * 0.45;
        n.leftLeg.rotation.x = legSwing;
        n.rightLeg.rotation.x = -legSwing;
      }

      // 3. 主角移動與轉向
      let moveX = 0;
      let moveZ = 0;
      if (canControlPlayer()) {
        if (keys.up) moveZ -= 1;
        if (keys.down) moveZ += 1;
        if (keys.left) moveX -= 1;
        if (keys.right) moveX += 1;
      }

      const isMovingManually = moveX !== 0 || moveZ !== 0;

      if (isMovingManually) {
        const len = Math.hypot(moveX, moveZ);
        moveX /= len;
        moveZ /= len;

        const speed = 6.5;
        const nextX = playerGroup.position.x + moveX * speed * dt;
        const nextZ = playerGroup.position.z + moveZ * speed * dt;

        if (!isPositionBlocked(nextX, playerGroup.position.z)) {
          playerGroup.position.x = nextX;
        }
        if (!isPositionBlocked(playerGroup.position.x, nextZ)) {
          playerGroup.position.z = nextZ;
        }

        playerGroup.rotation.y = Math.atan2(moveX, moveZ);
        walkCycle += dt * 11;
      }

      // 4. 手腳擺動或慶祝跳躍舉手
      if (isExitingShop && celebrateTimer > 0) {
        celebrateTimer = Math.max(0, celebrateTimer - dt);
        const progress = 1 - celebrateTimer / 1.1;
        playerRig.position.y = Math.sin(progress * Math.PI) * 1.15;
        leftArmPivot.rotation.x = -Math.PI * 0.85;
        rightArmPivot.rotation.x = -Math.PI * 0.85;
        leftLegPivot.rotation.x = 0.25;
        rightLegPivot.rotation.x = -0.25;
      } else if (isMovingManually || isEnteringShop || isExitingShop) {
        playerRig.position.y = Math.abs(Math.sin(walkCycle)) * 0.08;
        const swing = Math.sin(walkCycle) * 0.7;
        leftArmPivot.rotation.x = swing;
        rightArmPivot.rotation.x = -swing;
        leftLegPivot.rotation.x = -swing * 0.85;
        rightLegPivot.rotation.x = swing * 0.85;
      } else {
        playerRig.position.y *= 0.8;
        leftArmPivot.rotation.x *= 0.8;
        rightArmPivot.rotation.x *= 0.8;
        leftLegPivot.rotation.x *= 0.8;
        rightLegPivot.rotation.x *= 0.8;
      }

      // 5. 隨行兔子平滑跟隨主角
      const behindOffset = new THREE.Vector3(0.95, 0, 1.1).applyAxisAngle(
        new THREE.Vector3(0, 1, 0),
        playerGroup.rotation.y
      );
      const desiredRabbitX = playerGroup.position.x + behindOffset.x;
      const desiredRabbitZ = playerGroup.position.z + behindOffset.z;
      const rDx = desiredRabbitX - rabbitGroup.position.x;
      const rDz = desiredRabbitZ - rabbitGroup.position.z;
      rabbitGroup.position.x += rDx * Math.min(1, dt * 5);
      rabbitGroup.position.z += rDz * Math.min(1, dt * 5);
      if (Math.hypot(rDx, rDz) > 0.02) {
        rabbitGroup.rotation.y = Math.atan2(rDx, rDz);
        rabbitGroup.position.y = Math.abs(Math.sin(walkCycle * 1.3)) * 0.22;
      } else {
        rabbitGroup.position.y *= 0.85;
      }

      // 6. 靠近任一商店門口 2 公尺內顯示「按 E 開門」
      const nearby = getNearbyShop();
      if (canControlPlayer() && nearby) {
        promptEl.textContent = `按 E 開門（${nearby.name}）`;
        promptEl.classList.add("show");
      } else {
        promptEl.classList.remove("show");
      }

      // 7. 相機在主角後上方跟隨
      const camDesiredPos = new THREE.Vector3(
        playerGroup.position.x,
        playerGroup.position.y + 7.5,
        playerGroup.position.z + 10.5
      );
      camera.position.lerp(camDesiredPos, Math.min(1, dt * 6));
      camera.lookAt(
        playerGroup.position.x,
        playerGroup.position.y + 1.4,
        playerGroup.position.z - 1.0
      );

      renderer.render(scene, camera);
    }

    animate();

    // 視窗大小改變時自動更新相機與渲染器比例
    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  </script>
</body>
</html>
```
:::
:::info
**math/index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>棒棒糖店 - 數學小挑戰</title>
  <style>
    /* 紅白棒棒糖風格版面設定 */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: linear-gradient(135deg, #ffe3e8 0%, #e0f4ff 100%);
      padding: 20px;
    }

    .card {
      width: 100%;
      max-width: 440px;
      background: #ffffff;
      border-radius: 24px;
      padding: 28px 24px;
      box-shadow: 0 12px 32px rgba(255, 59, 92, 0.22);
      border: 3px solid #ff5e78;
      text-align: center;
    }

    h1 {
      color: #d9264c;
      font-size: 24px;
      margin-bottom: 6px;
    }

    .subtitle {
      color: #6c6380;
      font-size: 14px;
      margin-bottom: 20px;
    }

    .status-bar {
      display: flex;
      justify-content: space-between;
      background: #fff0f3;
      padding: 10px 16px;
      border-radius: 14px;
      margin-bottom: 20px;
      color: #9e1f3a;
      font-weight: bold;
      font-size: 15px;
    }

    .question-box {
      font-size: 36px;
      font-weight: 900;
      color: #2c2240;
      background: #f5fbff;
      border: 2px dashed #33b8ff;
      border-radius: 18px;
      padding: 24px 12px;
      margin-bottom: 18px;
    }

    .answer-row {
      display: flex;
      gap: 10px;
      margin-bottom: 14px;
    }

    input[type="number"] {
      flex: 1;
      padding: 12px 14px;
      font-size: 20px;
      border: 2px solid #ff8fa3;
      border-radius: 12px;
      text-align: center;
      outline: none;
    }

    input[type="number"]:focus {
      border-color: #33b8ff;
    }

    button {
      padding: 12px 20px;
      font-size: 17px;
      font-weight: bold;
      border: none;
      border-radius: 12px;
      cursor: pointer;
      background: #ff3b5c;
      color: #ffffff;
      transition: transform 0.12s ease;
    }

    button:active {
      transform: scale(0.96);
    }

    .feedback {
      min-height: 28px;
      font-size: 16px;
      font-weight: bold;
      margin-bottom: 12px;
    }

    .ok {
      color: #198754;
    }

    .err {
      color: #d6336c;
    }

    .return-btn {
      background: #33b8ff;
      width: 100%;
      margin-top: 8px;
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>棒棒糖店 數學小測驗</h1>
    <p class="subtitle">完成 5 題加減乘除挑戰，就可以帶著得分回到小鎮喔！</p>

    <div class="status-bar">
      <span id="progress-text">第 1 / 5 題</span>
      <span id="score-text">得分：0</span>
    </div>

    <div class="question-box" id="question-text">載入中...</div>

    <div class="answer-row">
      <input type="number" id="answer-input" placeholder="輸入答案" autocomplete="off" />
      <button id="submit-btn">送出</button>
    </div>

    <div class="feedback" id="feedback-text"></div>
    <button class="return-btn" id="return-btn" style="display: none;">回到糖果小鎮</button>
  </div>

  <script>
    const TOTAL_QUESTIONS = 5;
    let currentIndex = 0;
    let score = 0;
    let currentAnswer = 0;

    const progressEl = document.getElementById("progress-text");
    const scoreEl = document.getElementById("score-text");
    const questionEl = document.getElementById("question-text");
    const inputEl = document.getElementById("answer-input");
    const submitBtn = document.getElementById("submit-btn");
    const feedbackEl = document.getElementById("feedback-text");
    const returnBtn = document.getElementById("return-btn");

    // 隨機產生整數輔助函式
    function randInt(min, max) {
      return Math.floor(Math.random() * (max - min + 1)) + min;
    }

    // 產生加減乘除題目（除法確保整除、減法避免負數）
    function generateQuestion() {
      const ops = ["+", "-", "×", "÷"];
      const op = ops[randInt(0, ops.length - 1)];
      let a = 0;
      let b = 0;

      if (op === "+") {
        a = randInt(5, 30);
        b = randInt(5, 30);
        currentAnswer = a + b;
      } else if (op === "-") {
        a = randInt(15, 45);
        b = randInt(1, a - 1);
        currentAnswer = a - b;
      } else if (op === "×") {
        a = randInt(2, 9);
        b = randInt(2, 9);
        currentAnswer = a * b;
      } else {
        b = randInt(2, 9);
        currentAnswer = randInt(2, 9);
        a = b * currentAnswer;
      }

      questionEl.textContent = `${a} ${op} ${b} = ?`;
      progressEl.textContent = `第 ${currentIndex + 1} / ${TOTAL_QUESTIONS} 題`;
      inputEl.value = "";
      inputEl.focus();
    }

    // 檢查答案並進入下一題
    function checkAnswer() {
      if (currentIndex >= TOTAL_QUESTIONS) return;
      const raw = inputEl.value.trim();
      if (raw === "") {
        feedbackEl.textContent = "請先輸入數字答案喔！";
        feedbackEl.className = "feedback err";
        return;
      }

      const userAns = Number(raw);
      if (userAns === currentAnswer) {
        score += 1;
        scoreEl.textContent = `得分：${score}`;
        feedbackEl.textContent = "答對了！棒棒糖加一支～";
        feedbackEl.className = "feedback ok";
      } else {
        feedbackEl.textContent = `答錯了，正確答案是 ${currentAnswer}`;
        feedbackEl.className = "feedback err";
      }

      currentIndex += 1;
      if (currentIndex < TOTAL_QUESTIONS) {
        setTimeout(() => {
          feedbackEl.textContent = "";
          generateQuestion();
        }, 700);
      } else {
        questionEl.textContent = `測驗完成！總分 ${score} / ${TOTAL_QUESTIONS}`;
        submitBtn.disabled = true;
        inputEl.disabled = true;
        returnBtn.style.display = "block";
      }
    }

    // 送出 postMessage 通知外層 3D 小鎮關閉視窗並顯示得分
    returnBtn.addEventListener("click", () => {
      window.parent.postMessage({ type: "game-cleared", score }, "*");
    });

    submitBtn.addEventListener("click", checkAnswer);
    inputEl.addEventListener("keydown", (e) => {
      if (e.key === "Enter") checkAnswer();
    });

    generateQuestion();
  </script>
</body>
</html>
```
:::
::::

![貼圖_2]()

---

## 詢問AI_3

> 需求卡｜結果：成功｜2026/12/17 15:23:01

:::success
```tex!
【角色】你是熟悉 three.js 和p5.js網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 糖果小鎮網頁：主角可以走進甜點店玩 p5.js 遊戲，闖關完成後從店裡跑出來，另外開一個甜點店，進入之後，可以有簡單的加減乘除數學題
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 粉色地板、十字道路、4 棟顏色不同的房子（方塊加糖果形狀的屋頂，多邊形方塊與圓形屋頂，棒棒糖形狀的房子，拐杖糖形狀的房子）、多棵不同顏色的樹；甜點店是淺藍色大房子，屋頂招牌用 CanvasTexture 寫「CANDY甜點店」（霓虹粉紅字）；棒棒糖店是紅白配色大房子，屋頂招牌用 CanvasTexture 寫「棒棒糖店」（霓虹藍色字）；主角用方塊身體、球形頭、圓柱手腳組成，戴藍色帽子，帶著一隻兔子；小鎮上有許多居民在走路；遊戲在 game/index.html，數學題目內容寫在math/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方，畫面視角要可以隨著滑鼠移動
【互動】方向鍵或 WASD 走路和轉彎，碰到房子停住；走到甜點店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、甜點店招牌和主角
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到甜點店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_3
::::spoiler 按下顯示_程式碼_3
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>3D 糖果小鎮 - CANDY甜點店與棒棒糖店</title>
  <!-- 使用本機 importmap 指定 three 模組路徑，不連外網 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>
  <style>
    /* 重置預設邊距並鎖定全螢幕，避免手機滑動捲動頁面 */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #1a1025;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }

    /* 3D 畫布容器佔滿整個螢幕 */
    #canvas-container {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
      cursor: grab;
    }

    #canvas-container:active {
      cursor: grabbing;
    }

    /* 進出店門時的黑幕轉場層 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background-color: #000000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.45s ease;
      z-index: 20;
    }

    #fade-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* 遊戲／數學測驗全螢幕 iframe 蓋在 3D 畫面上方 */
    #game-iframe {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      display: none;
      z-index: 30;
      background: #000;
    }

    #game-iframe.visible {
      display: block;
    }

    /* 畫面提示文字（桌機預設在下方中央） */
    #prompt-text {
      position: fixed;
      left: 50%;
      bottom: 32px;
      transform: translateX(-50%);
      padding: 10px 22px;
      border-radius: 999px;
      background: rgba(35, 16, 52, 0.85);
      color: #fff6fb;
      border: 2px solid #ff77c8;
      font-size: 18px;
      font-weight: bold;
      letter-spacing: 1px;
      box-shadow: 0 6px 20px rgba(255, 119, 200, 0.35);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.2s ease;
      z-index: 15;
      white-space: nowrap;
    }

    #prompt-text.show {
      opacity: 1;
    }

    /* 畫面上方中央的過關橫幅 */
    #clear-banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(-120px);
      padding: 14px 30px;
      border-radius: 18px;
      background: linear-gradient(135deg, #ff4fb8, #ff99d6);
      color: #ffffff;
      font-size: 24px;
      font-weight: 900;
      letter-spacing: 1.5px;
      box-shadow: 0 10px 28px rgba(255, 79, 184, 0.5);
      border: 3px solid #fff0f8;
      transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.35s ease;
      opacity: 0;
      pointer-events: none;
      z-index: 25;
      white-space: nowrap;
    }

    #clear-banner.show {
      transform: translateX(-50%) translateY(0);
      opacity: 1;
    }

    /* 手機版虛擬控制按鈕容器（桌機隱藏） */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 16;
    }

    /* 左下角方向鍵九宮格容器 */
    #dpad {
      position: fixed;
      left: 22px;
      bottom: 22px;
      width: 156px;
      height: 156px;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: repeat(3, 1fr);
      gap: 6px;
      pointer-events: auto;
    }

    .dir-btn {
      background: rgba(42, 22, 62, 0.78);
      border: 2px solid rgba(255, 145, 212, 0.85);
      border-radius: 12px;
      color: #ffffff;
      font-size: 22px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
    }

    .dir-btn:active,
    .dir-btn.pressed {
      background: #ff66c4;
      transform: scale(0.95);
    }

    /* 右下角圓形 E 開門按鈕 */
    #btn-e {
      position: fixed;
      right: 26px;
      bottom: 34px;
      width: 78px;
      height: 78px;
      border-radius: 50%;
      background: linear-gradient(145deg, #ff5ec4, #d9389c);
      border: 3px solid #ffe6f5;
      color: #ffffff;
      font-size: 28px;
      font-weight: 900;
      box-shadow: 0 8px 22px rgba(255, 94, 196, 0.45);
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: auto;
      touch-action: none;
    }

    #btn-e:active,
    #btn-e.pressed {
      transform: scale(0.93);
      background: #ff85d2;
    }

    /* 手機或小螢幕版面：顯示方向鍵與 E 鍵，提示文字改放畫面上方 */
    @media (max-width: 900px), (pointer: coarse) {
      #mobile-controls {
        display: block;
      }

      #prompt-text {
        top: 20px;
        bottom: auto;
        font-size: 16px;
        padding: 8px 18px;
      }

      #clear-banner {
        top: 68px;
        font-size: 19px;
        padding: 10px 20px;
      }
    }
  </style>
</head>
<body>
  <!-- 3D 場景渲染容器 -->
  <div id="canvas-container"></div>

  <!-- 進出店門黑幕 -->
  <div id="fade-overlay"></div>

  <!-- 遊戲／數學測驗全螢幕 iframe -->
  <iframe id="game-iframe" title="小鎮互動遊戲視窗"></iframe>

  <!-- 提示文字 -->
  <div id="prompt-text">按 E 開門</div>

  <!-- 過關橫幅 -->
  <div id="clear-banner">闖關完成！得分 0 / 3</div>

  <!-- 手機觸控控制區 -->
  <div id="mobile-controls">
    <div id="dpad">
      <div></div>
      <button class="dir-btn" id="btn-up" aria-label="向上">↑</button>
      <div></div>
      <button class="dir-btn" id="btn-left" aria-label="向左">←</button>
      <div></div>
      <button class="dir-btn" id="btn-right" aria-label="向右">→</button>
      <div></div>
      <button class="dir-btn" id="btn-down" aria-label="向下">↓</button>
      <div></div>
    </div>
    <button id="btn-e" aria-label="開門">E</button>
  </div>

  <script type="module">
    import * as THREE from "three";

    // =========================================================
    // 1. 初始化 Three.js 場景、相機與渲染器
    // =========================================================
    const container = document.getElementById("canvas-container");
    const promptEl = document.getElementById("prompt-text");
    const clearBannerEl = document.getElementById("clear-banner");
    const fadeOverlayEl = document.getElementById("fade-overlay");
    const gameIframeEl = document.getElementById("game-iframe");

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xffd6eb); // 柔和糖果粉天空背景
    scene.fog = new THREE.Fog(0xffd6eb, 28, 68);

    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      150
    );

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    // =========================================================
    // 2. 燈光設定（環境光 + 平行方向光與陰影）
    // =========================================================
    const hemiLight = new THREE.HemisphereLight(0xfff0f8, 0xff9ec7, 0.95);
    hemiLight.position.set(0, 25, 0);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight(0xffffff, 1.1);
    dirLight.position.set(14, 24, 16);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 1024;
    dirLight.shadow.mapSize.height = 1024;
    dirLight.shadow.camera.near = 2;
    dirLight.shadow.camera.far = 70;
    const d = 24;
    dirLight.shadow.camera.left = -d;
    dirLight.shadow.camera.right = d;
    dirLight.shadow.camera.top = d;
    dirLight.shadow.camera.bottom = -d;
    scene.add(dirLight);

    // =========================================================
    // 3. 40×40 粉色地板與十字道路
    // =========================================================
    const TOWN_SIZE = 40;
    const HALF_TOWN = TOWN_SIZE / 2; // 20

    const groundGeo = new THREE.BoxGeometry(TOWN_SIZE, 1, TOWN_SIZE);
    const groundMat = new THREE.MeshStandardMaterial({
      color: 0xff99cc,
      roughness: 0.75
    });
    const groundMesh = new THREE.Mesh(groundGeo, groundMat);
    groundMesh.position.set(0, -0.5, 0);
    groundMesh.receiveShadow = true;
    scene.add(groundMesh);

    // 十字道路材質（奶油白／淺米色道路）
    const roadMat = new THREE.MeshStandardMaterial({
      color: 0xfff5e4,
      roughness: 0.85
    });

    // 東西向道路（沿 X 軸貫穿）
    const roadEW = new THREE.Mesh(new THREE.BoxGeometry(TOWN_SIZE, 0.08, 4.4), roadMat);
    roadEW.position.set(0, 0.04, 0);
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 南北向道路（沿 Z 軸貫穿）
    const roadNS = new THREE.Mesh(new THREE.BoxGeometry(4.4, 0.08, TOWN_SIZE), roadMat);
    roadNS.position.set(0, 0.04, 0);
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    // 道路中央虛線裝飾
    const lineMat = new THREE.MeshStandardMaterial({ color: 0xffb3d9, roughness: 0.6 });
    for (let i = -18; i <= 18; i += 3) {
      if (Math.abs(i) < 2) continue;
      const dashEW = new THREE.Mesh(new THREE.BoxGeometry(1.4, 0.09, 0.22), lineMat);
      dashEW.position.set(i, 0.045, 0);
      scene.add(dashEW);

      const dashNS = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.09, 1.4), lineMat);
      dashNS.position.set(0, 0.045, i);
      scene.add(dashNS);
    }

    // =========================================================
    // 4. 碰撞箱管理（避免主角穿過房子）
    // =========================================================
    const colliders = []; // 每個元素：{ minX, maxX, minZ, maxZ }

    function addBoxCollider(cx, cz, width, depth) {
      colliders.push({
        minX: cx - width / 2,
        maxX: cx + width / 2,
        minZ: cz - depth / 2,
        maxZ: cz + depth / 2
      });
    }

    // 建立霓虹招牌紋理輔助函式（使用 CanvasTexture）
    function createNeonSignTexture(text, borderColor, textColor, glowColor) {
      const signCanvas = document.createElement("canvas");
      signCanvas.width = 1024;
      signCanvas.height = 256;
      const sCtx = signCanvas.getContext("2d");

      sCtx.fillStyle = "#1b0b2e";
      sCtx.fillRect(0, 0, signCanvas.width, signCanvas.height);

      sCtx.strokeStyle = borderColor;
      sCtx.lineWidth = 14;
      sCtx.strokeRect(18, 18, signCanvas.width - 36, signCanvas.height - 36);

      sCtx.font = "bold 104px 'Microsoft JhengHei', sans-serif";
      sCtx.textAlign = "center";
      sCtx.textBaseline = "middle";
      sCtx.shadowColor = glowColor;
      sCtx.shadowBlur = 32;
      sCtx.fillStyle = textColor;
      sCtx.fillText(text, signCanvas.width / 2, signCanvas.height / 2 + 6);

      const tex = new THREE.CanvasTexture(signCanvas);
      tex.colorSpace = THREE.SRGBColorSpace;
      return tex;
    }

    // =========================================================
    // 5. 共用商店建立函式（留出前門洞、裝上轉軸門與屋頂霓虹招牌）
    // =========================================================
    const shops = []; // 存放兩間可進入的店面資訊

    function createEnterableShop(options) {
      const {
        name,
        x,
        z,
        wallColor,
        roofColor,
        doorColor,
        signText,
        signBorder,
        signTextColor,
        signGlow,
        targetUrl,
        totalScore
      } = options;

      const group = new THREE.Group();
      group.position.set(x, 0, z);
      scene.add(group);

      const shopW = 7.2;
      const shopH = 4.2;
      const shopD = 6.0;
      const doorWidth = 1.8;
      const doorHeight = 2.5;
      const sideWallW = (shopW - doorWidth) / 2;

      const wallMat = new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.5 });
      const roofMat = new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.4 });

      // 後牆
      const backWall = new THREE.Mesh(new THREE.BoxGeometry(shopW, shopH, 0.4), wallMat);
      backWall.position.set(0, shopH / 2, -shopD / 2 + 0.2);
      backWall.castShadow = true;
      backWall.receiveShadow = true;
      group.add(backWall);

      // 左牆與右牆
      const leftWall = new THREE.Mesh(new THREE.BoxGeometry(0.4, shopH, shopD), wallMat);
      leftWall.position.set(-shopW / 2 + 0.2, shopH / 2, 0);
      leftWall.castShadow = true;
      leftWall.receiveShadow = true;
      group.add(leftWall);

      const rightWall = new THREE.Mesh(new THREE.BoxGeometry(0.4, shopH, shopD), wallMat);
      rightWall.position.set(shopW / 2 - 0.2, shopH / 2, 0);
      rightWall.castShadow = true;
      rightWall.receiveShadow = true;
      group.add(rightWall);

      // 前牆左、右、上方
      const frontLeftWall = new THREE.Mesh(new THREE.BoxGeometry(sideWallW, shopH, 0.4), wallMat);
      frontLeftWall.position.set(-(doorWidth / 2 + sideWallW / 2), shopH / 2, shopD / 2 - 0.2);
      frontLeftWall.castShadow = true;
      group.add(frontLeftWall);

      const frontRightWall = new THREE.Mesh(new THREE.BoxGeometry(sideWallW, shopH, 0.4), wallMat);
      frontRightWall.position.set(doorWidth / 2 + sideWallW / 2, shopH / 2, shopD / 2 - 0.2);
      frontRightWall.castShadow = true;
      group.add(frontRightWall);

      const lintelH = shopH - doorHeight;
      const frontTopWall = new THREE.Mesh(new THREE.BoxGeometry(doorWidth, lintelH, 0.4), wallMat);
      frontTopWall.position.set(0, doorHeight + lintelH / 2, shopD / 2 - 0.2);
      frontTopWall.castShadow = true;
      group.add(frontTopWall);

      // 屋頂
      const roof = new THREE.Mesh(new THREE.BoxGeometry(shopW + 0.8, 0.8, shopD + 0.8), roofMat);
      roof.position.set(0, shopH + 0.4, 0);
      roof.castShadow = true;
      group.add(roof);

      // 屋頂霓虹招牌
      const signTexture = createNeonSignTexture(signText, signBorder, signTextColor, signGlow);
      const signBoard = new THREE.Mesh(
        new THREE.BoxGeometry(6.2, 1.5, 0.35),
        new THREE.MeshStandardMaterial({
          map: signTexture,
          emissiveMap: signTexture,
          emissive: new THREE.Color(signGlow),
          emissiveIntensity: 0.55,
          roughness: 0.3
        })
      );
      signBoard.position.set(0, shopH + 1.55, shopD / 2 - 0.3);
      signBoard.castShadow = true;
      group.add(signBoard);

      // 門的轉軸（pivot 放在門左邊緣）
      const doorPivot = new THREE.Group();
      doorPivot.position.set(-doorWidth / 2, 0, shopD / 2 - 0.2);
      group.add(doorPivot);

      const doorPanel = new THREE.Mesh(
        new THREE.BoxGeometry(doorWidth, doorHeight, 0.16),
        new THREE.MeshStandardMaterial({ color: doorColor, roughness: 0.4 })
      );
      doorPanel.position.set(doorWidth / 2, doorHeight / 2, 0);
      doorPanel.castShadow = true;
      doorPivot.add(doorPanel);

      const knob = new THREE.Mesh(
        new THREE.SphereGeometry(0.11, 16, 16),
        new THREE.MeshStandardMaterial({ color: 0xffe066, metalness: 0.4, roughness: 0.2 })
      );
      knob.position.set(doorWidth - 0.25, 1.15, 0.14);
      doorPivot.add(knob);

      // 商店碰撞箱（留出門前通道）
      addBoxCollider(x - (doorWidth / 2 + sideWallW / 2), z + shopD / 2 - 0.2, sideWallW, 0.6);
      addBoxCollider(x + (doorWidth / 2 + sideWallW / 2), z + shopD / 2 - 0.2, sideWallW, 0.6);
      addBoxCollider(x, z - shopD / 2 + 0.2, shopW, 0.6);
      addBoxCollider(x - shopW / 2 + 0.2, z, 0.6, shopD);
      addBoxCollider(x + shopW / 2 - 0.2, z, 0.6, shopD);

      shops.push({
        name,
        x,
        z,
        shopD,
        doorPivot,
        doorTargetAngle: 0,
        doorWorldPos: new THREE.Vector3(x, 0, z + shopD / 2 + 0.3),
        targetUrl,
        totalScore
      });
    }

    // 商店 A：CANDY甜點店（淺藍色大房子、霓虹粉紅字，進入玩 game/index.html）
    createEnterableShop({
      name: "CANDY甜點店",
      x: -9.5,
      z: -8.5,
      wallColor: 0x8fd8ff,
      roofColor: 0xff66c4,
      doorColor: 0xffb6e6,
      signText: "CANDY甜點店",
      signBorder: "#ff4fd8",
      signTextColor: "#ff85e4",
      signGlow: "#ff2ec4",
      targetUrl: "game/index.html",
      totalScore: 3
    });

    // 商店 B：棒棒糖店（紅白配色大房子、霓虹藍色字，進入玩 math/index.html）
    createEnterableShop({
      name: "棒棒糖店",
      x: 9.5,
      z: -8.5,
      wallColor: 0xffffff,
      roofColor: 0xff3b5c,
      doorColor: 0xff5e78,
      signText: "棒棒糖店",
      signBorder: "#33b8ff",
      signTextColor: "#80d8ff",
      signGlow: "#0099ff",
      targetUrl: "math/index.html",
      totalScore: 5
    });

    // =========================================================
    // 6. 建立 4 棟顏色不同的造型房子
    //    - 房子 1：方塊加糖果形狀屋頂
    //    - 房子 2：多邊形方塊與圓形屋頂
    //    - 房子 3：棒棒糖形狀的房子
    //    - 房子 4：拐杖糖形狀的房子
    // =========================================================

    // 房子 1：黃色方塊 + 螺旋糖果形狀屋頂
    const h1X = -10.5, h1Z = 8.5;
    const house1 = new THREE.Group();
    house1.position.set(h1X, 0, h1Z);
    const h1Body = new THREE.Mesh(
      new THREE.BoxGeometry(4.2, 3.0, 4.2),
      new THREE.MeshStandardMaterial({ color: 0xffe066, roughness: 0.6 })
    );
    h1Body.position.y = 1.5;
    h1Body.castShadow = true;
    const candyRoof1 = new THREE.Mesh(
      new THREE.TorusGeometry(1.5, 0.55, 16, 28),
      new THREE.MeshStandardMaterial({ color: 0xff5c8a, roughness: 0.4 })
    );
    candyRoof1.rotation.x = Math.PI / 2;
    candyRoof1.position.y = 3.2;
    candyRoof1.castShadow = true;
    const candyRoof2 = new THREE.Mesh(
      new THREE.SphereGeometry(1.0, 16, 16),
      new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.4 })
    );
    candyRoof2.position.y = 3.5;
    house1.add(h1Body, candyRoof1, candyRoof2);
    scene.add(house1);
    addBoxCollider(h1X, h1Z, 4.4, 4.4);

    // 房子 2：薄荷綠多邊形方塊（六角柱）+ 紫色圓形屋頂
    const h2X = 10.5, h2Z = 8.5;
    const house2 = new THREE.Group();
    house2.position.set(h2X, 0, h2Z);
    const h2Body = new THREE.Mesh(
      new THREE.CylinderGeometry(2.5, 2.5, 3.0, 6),
      new THREE.MeshStandardMaterial({ color: 0x8ef0c8, roughness: 0.6 })
    );
    h2Body.position.y = 1.5;
    h2Body.castShadow = true;
    const h2Roof = new THREE.Mesh(
      new THREE.SphereGeometry(2.65, 24, 16, 0, Math.PI * 2, 0, Math.PI / 2),
      new THREE.MeshStandardMaterial({ color: 0xb39ddb, roughness: 0.5 })
    );
    h2Roof.position.y = 3.0;
    h2Roof.castShadow = true;
    house2.add(h2Body, h2Roof);
    scene.add(house2);
    addBoxCollider(h2X, h2Z, 4.8, 4.8);

    // 房子 3：棒棒糖形狀的房子（白色粗棒 + 彩色大圓盤糖果屋身）
    const h3X = -15.5, h3Z = -0.5;
    const house3 = new THREE.Group();
    house3.position.set(h3X, 0, h3Z);
    const stick = new THREE.Mesh(
      new THREE.CylinderGeometry(0.45, 0.55, 2.8, 12),
      new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.5 })
    );
    stick.position.y = 1.4;
    stick.castShadow = true;
    const popHead = new THREE.Mesh(
      new THREE.CylinderGeometry(2.2, 2.2, 1.1, 24),
      new THREE.MeshStandardMaterial({ color: 0xff85c0, roughness: 0.35 })
    );
    popHead.rotation.z = Math.PI / 2;
    popHead.position.y = 3.8;
    popHead.castShadow = true;
    const popRing = new THREE.Mesh(
      new THREE.TorusGeometry(1.5, 0.25, 12, 24),
      new THREE.MeshStandardMaterial({ color: 0xffe066, roughness: 0.3 })
    );
    popRing.rotation.y = Math.PI / 2;
    popRing.position.set(0.56, 3.8, 0);
    house3.add(stick, popHead, popRing);
    scene.add(house3);
    addBoxCollider(h3X, h3Z, 3.0, 3.2);

    // 房子 4：拐杖糖形狀的房子（用 CatmullRomCurve3 + TubeGeometry 彎成拐杖糖）
    const h4X = 15.5, h4Z = -0.5;
    const house4 = new THREE.Group();
    house4.position.set(h4X, 0, h4Z);
    const caneCurve = new THREE.CatmullRomCurve3([
      new THREE.Vector3(0, 0, 0),
      new THREE.Vector3(0, 3.4, 0),
      new THREE.Vector3(0.4, 4.7, 0),
      new THREE.Vector3(1.5, 4.7, 0),
      new THREE.Vector3(1.9, 3.6, 0)
    ]);
    const caneGeo = new THREE.TubeGeometry(caneCurve, 28, 0.65, 14, false);
    const caneMesh = new THREE.Mesh(
      caneGeo,
      new THREE.MeshStandardMaterial({ color: 0xff3b5c, roughness: 0.4 })
    );
    caneMesh.castShadow = true;
    // 拐杖糖白色裝飾環
    for (let i = 0; i < 4; i++) {
      const band = new THREE.Mesh(
        new THREE.TorusGeometry(0.67, 0.14, 10, 18),
        new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.5 })
      );
      band.rotation.x = Math.PI / 2;
      band.position.y = 0.7 + i * 0.8;
      house4.add(band);
    }
    house4.add(caneMesh);
    scene.add(house4);
    addBoxCollider(h4X + 0.5, h4Z, 3.2, 2.2);

    // =========================================================
    // 7. 建立多棵不同顏色的糖果樹
    // =========================================================
    const treeConfigs = [
      { x: -16, z: -15, crownColor: 0xff69b4, type: "cone" },
      { x: -4, z: -16, crownColor: 0x7be0ad, type: "sphere" },
      { x: 4, z: -16, crownColor: 0xffd166, type: "dodeca" },
      { x: 16, z: -15, crownColor: 0xa0c4ff, type: "sphere" },
      { x: 4, z: 16, crownColor: 0xb8f2e6, type: "dodeca" },
      { x: -4, z: 16, crownColor: 0xffb5a7, type: "sphere" },
      { x: 16, z: 15, crownColor: 0xffccd5, type: "cone" },
      { x: -16, z: 15, crownColor: 0xa8e6cf, type: "dodeca" }
    ];

    const trunkMat = new THREE.MeshStandardMaterial({ color: 0x8d5b4c, roughness: 0.8 });

    treeConfigs.forEach((cfg) => {
      const tree = new THREE.Group();
      tree.position.set(cfg.x, 0, cfg.z);

      const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.38, 1.6, 8), trunkMat);
      trunk.position.y = 0.8;
      trunk.castShadow = true;
      tree.add(trunk);

      let crownGeo;
      if (cfg.type === "cone") {
        crownGeo = new THREE.ConeGeometry(1.45, 2.7, 10);
      } else if (cfg.type === "dodeca") {
        crownGeo = new THREE.DodecahedronGeometry(1.35, 0);
      } else {
        crownGeo = new THREE.SphereGeometry(1.35, 16, 14);
      }

      const crown = new THREE.Mesh(
        crownGeo,
        new THREE.MeshStandardMaterial({ color: cfg.crownColor, roughness: 0.6 })
      );
      crown.position.y = 2.55;
      crown.castShadow = true;
      tree.add(crown);

      scene.add(tree);
      addBoxCollider(cfg.x, cfg.z, 1.4, 1.4);
    });

    // =========================================================
    // 8. 建立主角（方塊身體、球形頭、圓柱手腳、藍色帽子）與隨行兔子
    // =========================================================
    const playerGroup = new THREE.Group();
    playerGroup.position.set(0, 0, 5.5);
    scene.add(playerGroup);

    const playerRig = new THREE.Group();
    playerGroup.add(playerRig);

    const skinMat = new THREE.MeshStandardMaterial({ color: 0xffe0bd, roughness: 0.6 });
    const shirtMat = new THREE.MeshStandardMaterial({ color: 0xffb3d9, roughness: 0.5 });
    const pantsMat = new THREE.MeshStandardMaterial({ color: 0x5c6bc0, roughness: 0.6 });
    const blueHatMat = new THREE.MeshStandardMaterial({ color: 0x2979ff, roughness: 0.4 });

    // 方塊身體
    const bodyMesh = new THREE.Mesh(new THREE.BoxGeometry(0.85, 1.0, 0.55), shirtMat);
    bodyMesh.position.y = 1.25;
    bodyMesh.castShadow = true;
    playerRig.add(bodyMesh);

    // 球形頭
    const headMesh = new THREE.Mesh(new THREE.SphereGeometry(0.48, 20, 18), skinMat);
    headMesh.position.y = 2.22;
    headMesh.castShadow = true;
    playerRig.add(headMesh);

    // 藍色帽子（帽沿圓盤 + 帽頂半球）
    const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.62, 0.62, 0.08, 20), blueHatMat);
    hatBrim.position.y = 2.55;
    hatBrim.castShadow = true;
    const hatTop = new THREE.Mesh(new THREE.SphereGeometry(0.47, 20, 14, 0, Math.PI * 2, 0, Math.PI / 2), blueHatMat);
    hatTop.position.y = 2.56;
    hatTop.castShadow = true;
    playerRig.add(hatBrim, hatTop);

    // 左右圓柱手臂（pivot 在肩膀）
    const armGeo = new THREE.CylinderGeometry(0.14, 0.13, 0.75, 12);
    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.58, 1.65, 0);
    const leftArmMesh = new THREE.Mesh(armGeo, skinMat);
    leftArmMesh.position.y = -0.32;
    leftArmMesh.castShadow = true;
    leftArmPivot.add(leftArmMesh);
    playerRig.add(leftArmPivot);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.58, 1.65, 0);
    const rightArmMesh = new THREE.Mesh(armGeo, skinMat);
    rightArmMesh.position.y = -0.32;
    rightArmMesh.castShadow = true;
    rightArmPivot.add(rightArmMesh);
    playerRig.add(rightArmPivot);

    // 左右圓柱腿（pivot 在臀部）
    const legGeo = new THREE.CylinderGeometry(0.16, 0.15, 0.75, 12);
    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.22, 0.75, 0);
    const leftLegMesh = new THREE.Mesh(legGeo, pantsMat);
    leftLegMesh.position.y = -0.375;
    leftLegMesh.castShadow = true;
    leftLegPivot.add(leftLegMesh);
    playerRig.add(leftLegPivot);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.22, 0.75, 0);
    const rightLegMesh = new THREE.Mesh(legGeo, pantsMat);
    rightLegMesh.position.y = -0.375;
    rightLegMesh.castShadow = true;
    rightLegPivot.add(rightLegMesh);
    playerRig.add(rightLegPivot);

    // 隨行的小兔子（長耳朵、圓尾巴、白色身體）
    const rabbitGroup = new THREE.Group();
    rabbitGroup.position.set(1.15, 0, 6.2);
    const rabbitMat = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.5 });
    const rabbitPinkMat = new THREE.MeshStandardMaterial({ color: 0xffa6c9, roughness: 0.5 });

    const rBody = new THREE.Mesh(new THREE.SphereGeometry(0.32, 16, 14), rabbitMat);
    rBody.position.y = 0.3;
    rBody.scale.set(0.9, 0.85, 1.2);
    rBody.castShadow = true;

    const rHead = new THREE.Mesh(new THREE.SphereGeometry(0.26, 16, 14), rabbitMat);
    rHead.position.set(0, 0.62, 0.25);
    rHead.castShadow = true;

    const earGeo = new THREE.CylinderGeometry(0.06, 0.08, 0.48, 10);
    const leftEar = new THREE.Mesh(earGeo, rabbitPinkMat);
    leftEar.position.set(-0.12, 0.98, 0.22);
    leftEar.rotation.z = 0.12;
    const rightEar = new THREE.Mesh(earGeo, rabbitPinkMat);
    rightEar.position.set(0.12, 0.98, 0.22);
    rightEar.rotation.z = -0.12;

    const rTail = new THREE.Mesh(new THREE.SphereGeometry(0.12, 12, 12), rabbitMat);
    rTail.position.set(0, 0.28, -0.38);

    rabbitGroup.add(rBody, rHead, leftEar, rightEar, rTail);
    scene.add(rabbitGroup);

    // =========================================================
    // 9. 小鎮居民（在道路上來回散步並擺動手腳）
    // =========================================================
    const npcs = [];
    const npcColors = [0xff8a80, 0xffd180, 0xa7ffeb, 0x80d8ff, 0xea80fc, 0xccff90, 0xff9e80, 0x8c9eff];

    for (let i = 0; i < 8; i++) {
      const npc = new THREE.Group();
      const shirtColor = npcColors[i % npcColors.length];
      const npcBody = new THREE.Mesh(
        new THREE.BoxGeometry(0.65, 0.85, 0.45),
        new THREE.MeshStandardMaterial({ color: shirtColor, roughness: 0.6 })
      );
      npcBody.position.y = 1.05;
      npcBody.castShadow = true;

      const npcHead = new THREE.Mesh(new THREE.SphereGeometry(0.36, 14, 12), skinMat);
      npcHead.position.y = 1.8;
      npcHead.castShadow = true;

      const npcLLeg = new THREE.Mesh(
        new THREE.CylinderGeometry(0.12, 0.11, 0.6, 8),
        pantsMat
      );
      npcLLeg.position.set(-0.16, 0.3, 0);

      const npcRLeg = new THREE.Mesh(
        new THREE.CylinderGeometry(0.12, 0.11, 0.6, 8),
        pantsMat
      );
      npcRLeg.position.set(0.16, 0.3, 0);

      npc.add(npcBody, npcHead, npcLLeg, npcRLeg);

      const isEW = i % 2 === 0;
      const laneOffset = i % 4 < 2 ? -1.2 : 1.2;
      const startPos = -14 + (i * 3.8);
      if (isEW) {
        npc.position.set(startPos, 0, laneOffset);
      } else {
        npc.position.set(laneOffset, 0, startPos);
      }

      scene.add(npc);
      npcs.push({
        group: npc,
        leftLeg: npcLLeg,
        rightLeg: npcRLeg,
        isEW,
        dir: i % 4 < 2 ? 1 : -1,
        speed: 1.8 + (i % 3) * 0.5,
        phase: i * 1.1
      });
    }

    // =========================================================
    // 10. 滑鼠控制視角變數與事件監聽
    // =========================================================
    let camYaw = 0;       // 左右旋轉角度（弧度）
    let camPitch = 0.58;  // 上下俯仰角度（弧度）
    const CAM_DIST = 12.2;
    let lastMouseX = null;
    let lastMouseY = null;

    window.addEventListener("mousemove", (e) => {
      // 遊戲視窗開啟時不轉動 3D 相機
      if (isInGame) {
        lastMouseX = null;
        lastMouseY = null;
        return;
      }

      if (lastMouseX === null || lastMouseY === null) {
        lastMouseX = e.clientX;
        lastMouseY = e.clientY;
        return;
      }

      const dx = e.clientX - lastMouseX;
      const dy = e.clientY - lastMouseY;
      lastMouseX = e.clientX;
      lastMouseY = e.clientY;

      // 滑鼠左右移動調整水平視角、上下移動調整俯仰角
      const sensitivity = 0.0045;
      camYaw -= dx * sensitivity;
      camPitch = Math.max(0.18, Math.min(1.22, camPitch + dy * sensitivity));
    });

    // 滑鼠離開視窗時重設前一次座標，避免再進入時視角突跳
    window.addEventListener("mouseleave", () => {
      lastMouseX = null;
      lastMouseY = null;
    });

    // =========================================================
    // 11. 輸入狀態（鍵盤方向鍵/WASD/E + 手機觸控按鈕）
    // =========================================================
    const keys = { up: false, down: false, left: false, right: false };

    let isEnteringShop = false;
    let isInGame = false;
    let isExitingShop = false;
    let activeShop = null;
    let walkCycle = 0;
    let celebrateTimer = 0;
    let bannerTimeoutId = null;

    function canControlPlayer() {
      return !isEnteringShop && !isInGame && !isExitingShop;
    }

    function getNearbyShop() {
      for (const s of shops) {
        if (playerGroup.position.distanceTo(s.doorWorldPos) <= 2.0) {
          return s;
        }
      }
      return null;
    }

    function triggerInteractE() {
      if (!canControlPlayer()) return;
      const nearby = getNearbyShop();
      if (nearby) {
        activeShop = nearby;
        startEnterShopSequence(nearby);
      }
    }

    window.addEventListener("keydown", (e) => {
      if (isInGame) return;
      const code = e.code;
      if (code === "ArrowUp" || code === "KeyW") keys.up = true;
      if (code === "ArrowDown" || code === "KeyS") keys.down = true;
      if (code === "ArrowLeft" || code === "KeyA") keys.left = true;
      if (code === "ArrowRight" || code === "KeyD") keys.right = true;
      if (code === "KeyE") {
        e.preventDefault();
        triggerInteractE();
      }
    });

    window.addEventListener("keyup", (e) => {
      const code = e.code;
      if (code === "ArrowUp" || code === "KeyW") keys.up = false;
      if (code === "ArrowDown" || code === "KeyS") keys.down = false;
      if (code === "ArrowLeft" || code === "KeyA") keys.left = false;
      if (code === "ArrowRight" || code === "KeyD") keys.right = false;
    });

    function bindHoldButton(btnId, keyName) {
      const btn = document.getElementById(btnId);
      if (!btn) return;
      const press = (ev) => {
        ev.preventDefault();
        keys[keyName] = true;
        btn.classList.add("pressed");
      };
      const release = (ev) => {
        ev.preventDefault();
        keys[keyName] = false;
        btn.classList.remove("pressed");
      };
      btn.addEventListener("pointerdown", press);
      btn.addEventListener("pointerup", release);
      btn.addEventListener("pointerleave", release);
      btn.addEventListener("pointercancel", release);
    }

    bindHoldButton("btn-up", "up");
    bindHoldButton("btn-down", "down");
    bindHoldButton("btn-left", "left");
    bindHoldButton("btn-right", "right");

    const btnE = document.getElementById("btn-e");
    btnE.addEventListener("pointerdown", (ev) => {
      ev.preventDefault();
      btnE.classList.add("pressed");
      triggerInteractE();
    });
    btnE.addEventListener("pointerup", () => btnE.classList.remove("pressed"));
    btnE.addEventListener("pointerleave", () => btnE.classList.remove("pressed"));

    // =========================================================
    // 12. 碰撞檢測
    // =========================================================
    const PLAYER_RADIUS = 0.55;
    const PLAYABLE_LIMIT = HALF_TOWN - 1.0;

    function isPositionBlocked(x, z) {
      if (x < -PLAYABLE_LIMIT || x > PLAYABLE_LIMIT || z < -PLAYABLE_LIMIT || z > PLAYABLE_LIMIT) {
        return true;
      }
      for (const box of colliders) {
        const closestX = Math.max(box.minX, Math.min(x, box.maxX));
        const closestZ = Math.max(box.minZ, Math.min(z, box.maxZ));
        const dx = x - closestX;
        const dz = z - closestZ;
        if (dx * dx + dz * dz < PLAYER_RADIUS * PLAYER_RADIUS) {
          return true;
        }
      }
      return false;
    }

    // =========================================================
    // 13. 開門 → 走進店內 → 畫面變黑 → 載入對應頁面
    // =========================================================
    function startEnterShopSequence(shop) {
      isEnteringShop = true;
      keys.up = keys.down = keys.left = keys.right = false;
      promptEl.classList.remove("show");

      shop.doorTargetAngle = -Math.PI * 0.48;

      setTimeout(() => {
        const targetInsideX = shop.x;
        const targetInsideZ = shop.z + shop.shopD / 2 - 1.1;

        const walkInInterval = setInterval(() => {
          const dx = targetInsideX - playerGroup.position.x;
          const dz = targetInsideZ - playerGroup.position.z;
          const dist = Math.hypot(dx, dz);

          if (dist > 0.12) {
            playerGroup.position.x += (dx / dist) * 0.12;
            playerGroup.position.z += (dz / dist) * 0.12;
            playerGroup.rotation.y = Math.atan2(dx, dz);
            walkCycle += 0.35;
          } else {
            clearInterval(walkInInterval);
            fadeOverlayEl.classList.add("active");

            setTimeout(() => {
              isEnteringShop = false;
              isInGame = true;
              gameIframeEl.classList.add("visible");
              gameIframeEl.src = shop.targetUrl;
              gameIframeEl.onload = () => {
                try {
                  gameIframeEl.contentWindow.focus();
                } catch (_) {}
              };
            }, 480);
          }
        }, 16);
      }, 320);
    }

    // =========================================================
    // 14. 接收 postMessage { type: "game-cleared", score } 回到小鎮慶祝
    // =========================================================
    window.addEventListener("message", (event) => {
      const data = event.data;
      if (!data || data.type !== "game-cleared") return;

      const shop = activeShop || shops[0];
      const score = typeof data.score === "number" ? data.score : 0;

      isInGame = false;
      gameIframeEl.classList.remove("visible");
      gameIframeEl.src = "about:blank";
      fadeOverlayEl.classList.remove("active");

      playerGroup.position.set(shop.x, 0, shop.z + shop.shopD / 2 - 0.7);
      playerGroup.rotation.y = 0;
      shop.doorTargetAngle = -Math.PI * 0.48;

      clearBannerEl.textContent = `闖關完成！得分 ${score} / ${shop.totalScore}`;
      clearBannerEl.classList.add("show");
      if (bannerTimeoutId) clearTimeout(bannerTimeoutId);
      bannerTimeoutId = setTimeout(() => {
        clearBannerEl.classList.remove("show");
      }, 4200);

      isExitingShop = true;
      celebrateTimer = 0;

      const exitTargetZ = shop.z + shop.shopD / 2 + 2.2;
      const runOutInterval = setInterval(() => {
        if (playerGroup.position.z < exitTargetZ) {
          playerGroup.position.z += 0.14;
          walkCycle += 0.4;
        } else {
          clearInterval(runOutInterval);
          celebrateTimer = 1.1;
          setTimeout(() => {
            isExitingShop = false;
            leftArmPivot.rotation.x = 0;
            rightArmPivot.rotation.x = 0;
            playerRig.position.y = 0;
            shop.doorTargetAngle = 0;
          }, 1100);
        }
      }, 16);
    });

    // =========================================================
    // 15. 主動畫迴圈
    // =========================================================
    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      // 1. 所有商店門平滑開關
      for (const s of shops) {
        s.doorPivot.rotation.y += (s.doorTargetAngle - s.doorPivot.rotation.y) * Math.min(1, dt * 8);
      }

      // 2. 更新小鎮居民散步動畫
      for (const n of npcs) {
        n.phase += dt * 7;
        if (n.isEW) {
          n.group.position.x += n.dir * n.speed * dt;
          if (n.group.position.x > 16) n.dir = -1;
          if (n.group.position.x < -16) n.dir = 1;
          n.group.rotation.y = n.dir > 0 ? Math.PI / 2 : -Math.PI / 2;
        } else {
          n.group.position.z += n.dir * n.speed * dt;
          if (n.group.position.z > 16) n.dir = -1;
          if (n.group.position.z < -16) n.dir = 1;
          n.group.rotation.y = n.dir > 0 ? 0 : Math.PI;
        }
        const legSwing = Math.sin(n.phase) * 0.45;
        n.leftLeg.rotation.x = legSwing;
        n.rightLeg.rotation.x = -legSwing;
      }

      // 3. 主角移動與轉向
      let inputX = 0;
      let inputZ = 0;
      if (canControlPlayer()) {
        if (keys.up) inputZ -= 1;
        if (keys.down) inputZ += 1;
        if (keys.left) inputX -= 1;
        if (keys.right) inputX += 1;
      }

      const isMovingManually = inputX !== 0 || inputZ !== 0;

      if (isMovingManually) {
        const len = Math.hypot(inputX, inputZ);
        const nx = inputX / len;
        const nz = inputZ / len;

        // 依目前滑鼠相機角度計算世界座標的前後左右移動方向
        const moveX = nx * Math.cos(camYaw) + nz * Math.sin(camYaw);
        const moveZ = -nx * Math.sin(camYaw) + nz * Math.cos(camYaw);

        const speed = 6.5;
        const nextX = playerGroup.position.x + moveX * speed * dt;
        const nextZ = playerGroup.position.z + moveZ * speed * dt;

        if (!isPositionBlocked(nextX, playerGroup.position.z)) {
          playerGroup.position.x = nextX;
        }
        if (!isPositionBlocked(playerGroup.position.x, nextZ)) {
          playerGroup.position.z = nextZ;
        }

        playerGroup.rotation.y = Math.atan2(moveX, moveZ);
        walkCycle += dt * 11;
      }

      // 4. 手腳擺動或慶祝跳躍舉手
      if (isExitingShop && celebrateTimer > 0) {
        celebrateTimer = Math.max(0, celebrateTimer - dt);
        const progress = 1 - celebrateTimer / 1.1;
        playerRig.position.y = Math.sin(progress * Math.PI) * 1.15;
        leftArmPivot.rotation.x = -Math.PI * 0.85;
        rightArmPivot.rotation.x = -Math.PI * 0.85;
        leftLegPivot.rotation.x = 0.25;
        rightLegPivot.rotation.x = -0.25;
      } else if (isMovingManually || isEnteringShop || isExitingShop) {
        playerRig.position.y = Math.abs(Math.sin(walkCycle)) * 0.08;
        const swing = Math.sin(walkCycle) * 0.7;
        leftArmPivot.rotation.x = swing;
        rightArmPivot.rotation.x = -swing;
        leftLegPivot.rotation.x = -swing * 0.85;
        rightLegPivot.rotation.x = swing * 0.85;
      } else {
        playerRig.position.y *= 0.8;
        leftArmPivot.rotation.x *= 0.8;
        rightArmPivot.rotation.x *= 0.8;
        leftLegPivot.rotation.x *= 0.8;
        rightLegPivot.rotation.x *= 0.8;
      }

      // 5. 隨行兔子平滑跟隨主角
      const behindOffset = new THREE.Vector3(0.95, 0, 1.1).applyAxisAngle(
        new THREE.Vector3(0, 1, 0),
        playerGroup.rotation.y
      );
      const desiredRabbitX = playerGroup.position.x + behindOffset.x;
      const desiredRabbitZ = playerGroup.position.z + behindOffset.z;
      const rDx = desiredRabbitX - rabbitGroup.position.x;
      const rDz = desiredRabbitZ - rabbitGroup.position.z;
      rabbitGroup.position.x += rDx * Math.min(1, dt * 5);
      rabbitGroup.position.z += rDz * Math.min(1, dt * 5);
      if (Math.hypot(rDx, rDz) > 0.02) {
        rabbitGroup.rotation.y = Math.atan2(rDx, rDz);
        rabbitGroup.position.y = Math.abs(Math.sin(walkCycle * 1.3)) * 0.22;
      } else {
        rabbitGroup.position.y *= 0.85;
      }

      // 6. 靠近任一商店門口 2 公尺內顯示「按 E 開門」
      const nearby = getNearbyShop();
      if (canControlPlayer() && nearby) {
        promptEl.textContent = `按 E 開門（${nearby.name}）`;
        promptEl.classList.add("show");
      } else {
        promptEl.classList.remove("show");
      }

      // 7. 相機依滑鼠水平／垂直角度繞著主角後上方跟隨
      const horizDist = Math.cos(camPitch) * CAM_DIST;
      const camDesiredPos = new THREE.Vector3(
        playerGroup.position.x + Math.sin(camYaw) * horizDist,
        playerGroup.position.y + 1.4 + Math.sin(camPitch) * CAM_DIST,
        playerGroup.position.z + Math.cos(camYaw) * horizDist
      );
      camera.position.lerp(camDesiredPos, Math.min(1, dt * 8));
      camera.lookAt(
        playerGroup.position.x,
        playerGroup.position.y + 1.4,
        playerGroup.position.z
      );

      renderer.render(scene, camera);
    }

    animate();

    // 視窗大小改變時自動更新相機與渲染器比例
    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  </script>
</body>
</html>
```
:::
::::

![貼圖_3]()

---


## 作業檢核清單

> 完成 1 / 8 項（打包時間：2026/12/17 15:48:58）

- [x] 有詢問 AI 的筆記紀錄（3 段）
- [ ] 驗收條件全部通過（0 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
