<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Subway Surfers 3D HD - Magnet, Aeroplane & Super Shoes</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; user-select: none; }
  body {
    background: #0f172a;
    overflow: hidden;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  }
  #ui {
    position: absolute;
    top: 15px;
    left: 15px;
    right: 15px;
    display: flex;
    justify-content: space-between;
    gap: 8px;
    color: #fff;
    font-weight: bold;
    font-size: 13px;
    z-index: 5;
    pointer-events: none;
  }
  .badge {
    background: rgba(15, 23, 42, 0.7);
    padding: 8px 13px;
    border-radius: 20px;
    border: 1px solid rgba(255,255,255,0.3);
    backdrop-filter: blur(6px);
    box-shadow: 0 4px 10px rgba(0,0,0,0.3);
  }
  #powerupHUD {
    position: absolute;
    top: 62px;
    left: 15px;
    display: flex;
    flex-direction: column;
    gap: 6px;
    z-index: 5;
    pointer-events: none;
  }
  .puBadge {
    background: rgba(0, 0, 0, 0.72);
    color: #fff;
    padding: 6px 12px;
    border-radius: 15px;
    font-size: 12px;
    font-weight: bold;
    border-left: 4px solid #00f5d4;
    display: none;
  }
  #boardBtn {
    position: absolute;
    bottom: 25px;
    right: 20px;
    background: linear-gradient(135deg, #00f5d4, #0072ff);
    color: #000;
    border: 2px solid #fff;
    padding: 12px 18px;
    font-size: 14px;
    font-weight: 800;
    border-radius: 30px;
    cursor: pointer;
    box-shadow: 0 5px 20px rgba(0, 245, 212, 0.6);
    z-index: 6;
    display: none;
  }
  #boardBtn:active { transform: scale(0.92); }

  /* Start / Tap to Continue Screen */
  #startScreen {
    position: absolute;
    inset: 0;
    background: linear-gradient(to bottom, rgba(15,23,42,0.12), rgba(15,23,42,0.82));
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    align-items: center;
    padding: 45px 20px 55px;
    z-index: 10;
    cursor: pointer;
  }
  .topHeader {
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .gameTitle {
    font-size: 26px;
    font-weight: 900;
    color: #ffcc00;
    text-shadow: 0 4px 12px rgba(0,0,0,0.85);
    letter-spacing: 1px;
  }
  #shopIconBtn {
    background: linear-gradient(135deg, #ff9f1c, #ff416c);
    border: 2px solid #fff;
    color: #fff;
    padding: 10px 14px;
    border-radius: 16px;
    font-size: 13px;
    font-weight: bold;
    display: flex;
    align-items: center;
    gap: 6px;
    cursor: pointer;
    box-shadow: 0 4px 15px rgba(255, 65, 108, 0.6);
  }
  #shopIconBtn:active { transform: scale(0.93); }

  .tapPrompt {
    font-size: 22px;
    font-weight: 900;
    color: #ffffff;
    text-shadow: 0 3px 12px rgba(0, 245, 212, 0.9);
    letter-spacing: 2px;
    animation: pulse 1.3s infinite;
    background: rgba(15, 23, 42, 0.68);
    padding: 12px 28px;
    border-radius: 30px;
    border: 2px solid #00f5d4;
    backdrop-filter: blur(4px);
  }
  @keyframes pulse {
    0%, 100% { transform: scale(1); opacity: 1; }
    50% { transform: scale(1.07); opacity: 0.78; }
  }

  /* Characters, Dresses & Skyboard Customization Modal */
  #customModal {
    position: absolute;
    inset: 0;
    background: rgba(10, 15, 30, 0.92);
    display: none;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    padding: 16px;
    z-index: 15;
    color: #fff;
  }
  .modalBox {
    background: #1e293b;
    border: 2px solid #38bdf8;
    border-radius: 20px;
    padding: 18px;
    width: 100%;
    max-width: 380px;
    text-align: center;
    max-height: 92vh;
    overflow-y: auto;
  }
  .modalBox h2 {
    color: #ffcc00;
    margin-bottom: 10px;
    font-size: 18px;
  }
  .sectionLabel {
    text-align: left;
    font-size: 12px;
    color: #94a3b8;
    margin: 9px 0 5px;
    font-weight: bold;
    text-transform: uppercase;
  }
  .gridOptions {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 8px;
    margin-bottom: 8px;
  }
  .gridThree {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 7px;
    margin-bottom: 8px;
  }
  .optCard {
    background: #0f172a;
    border: 2px solid #334155;
    border-radius: 12px;
    padding: 9px 6px;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    font-size: 12px;
    font-weight: bold;
    color: #e2e8f0;
  }
  .optCard.active {
    border-color: #00f5d4;
    background: rgba(0, 245, 212, 0.16);
    color: #fff;
  }
  .colorDot {
    width: 15px;
    height: 15px;
    border-radius: 50%;
    border: 1px solid #fff;
    flex-shrink: 0;
  }
  #closeModalBtn {
    margin-top: 10px;
    width: 100%;
    background: linear-gradient(135deg, #00f5d4, #0072ff);
    color: #000;
    border: none;
    padding: 12px;
    font-size: 15px;
    font-weight: 800;
    border-radius: 25px;
    cursor: pointer;
  }

  /* Game Over Overlay */
  #gameOverOverlay {
    position: absolute;
    inset: 0;
    background: rgba(10, 15, 30, 0.88);
    display: none;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    color: white;
    text-align: center;
    padding: 20px;
    z-index: 12;
  }
  #gameOverOverlay h1 {
    font-size: 36px;
    color: #ff416c;
    margin-bottom: 10px;
  }
  #gameOverOverlay p {
    font-size: 16px;
    color: #e2e8f0;
    margin-bottom: 24px;
    line-height: 1.6;
  }
  .btnRow {
    display: flex;
    gap: 12px;
  }
  .actionBtn {
    background: linear-gradient(135deg, #ff416c, #ff4b2b);
    color: white;
    border: none;
    padding: 14px 24px;
    font-size: 15px;
    font-weight: bold;
    border-radius: 30px;
    cursor: pointer;
  }
  .actionBtn.secondary {
    background: linear-gradient(135deg, #00c6ff, #0072ff);
  }
</style>
</head>
<body>

<div id="ui">
  <div class="badge">Score: <span id="scoreText">0</span></div>
  <div class="badge" style="color:#ffd700;">Coins: <span id="coinText">0</span></div>
  <div class="badge" style="color:#00f5d4;">Boards: <span id="boardText">2</span></div>
</div>

<!-- Active Powerups HUD -->
<div id="powerupHUD">
  <div class="puBadge" id="hudMagnet" style="border-color:#ff416c;">🧲 MAGNET: <span id="tMagnet">0</span>s</div>
  <div class="puBadge" id="hudPlane" style="border-color:#38bdf8;">✈️ AEROPLANE: <span id="tPlane">0</span>s</div>
  <div class="puBadge" id="hudShoes" style="border-color:#ff9f1c;">👟 HIGH JUMP: <span id="tShoes">0</span>s</div>
</div>

<button id="boardBtn">SKYBOARD</button>

<!-- Start Screen with Tap to Continue & Hero/Board Icon -->
<div id="startScreen">
  <div class="topHeader">
    <div class="gameTitle">SUBWAY 3D HD</div>
    <button id="shopIconBtn">👕 HERO & BOARD</button>
  </div>
  <div class="tapPrompt" id="tapStartText">TAP TO CONTINUE</div>
</div>

<!-- Characters, Dresses & Skyboard Selection UI -->
<div id="customModal">
  <div class="modalBox">
    <h2>🎮 CHARACTER, DRESS & BOARD</h2>

    <div class="sectionLabel">1. Select 3D Character</div>
    <div class="gridThree" id="charOptions">
      <div class="optCard active" data-char="backpack">
        <span class="colorDot" style="background:#f59e0b;"></span> Backpack Boy
      </div>
      <div class="optCard" data-char="yellowtee">
        <span class="colorDot" style="background:#facc15;"></span> Yellow Tee
      </div>
      <div class="optCard" data-char="explorer">
        <span class="colorDot" style="background:#ef4444;"></span> Cap Explorer
      </div>
    </div>

    <div class="sectionLabel">2. Change Dress Colors</div>
    <div class="gridOptions" id="dressOptions">
      <div class="optCard active" data-body="0xff9f1c" data-pants="0x334155" data-hat="0xe63946">
        <span class="colorDot" style="background:#ff9f1c;"></span> Default Outfit
      </div>
      <div class="optCard" data-body="0x00b4d8" data-pants="0x1e293b" data-hat="0xffbe0b">
        <span class="colorDot" style="background:#00b4d8;"></span> Aqua Runner
      </div>
      <div class="optCard" data-body="0xffbe0b" data-pants="0x1d3557" data-hat="0x8338ec">
        <span class="colorDot" style="background:#ffbe0b;"></span> Gold Champ
      </div>
      <div class="optCard" data-body="0x8338ec" data-pants="0x0f172a" data-hat="0x00f5d4">
        <span class="colorDot" style="background:#8338ec;"></span> Neon Cyber
      </div>
    </div>

    <div class="sectionLabel">3. Skyboards (Hoverboards)</div>
    <div class="gridOptions" id="boardOptions">
      <div class="optCard active" data-board="0x00f5d4" data-glow="0x008877">
        <span class="colorDot" style="background:#00f5d4;"></span> Neon Aqua
      </div>
      <div class="optCard" data-board="0xff4b2b" data-glow="0xaa1100">
        <span class="colorDot" style="background:#ff4b2b;"></span> Fire Flame
      </div>
      <div class="optCard" data-board="0xffd700" data-glow="0x997700">
        <span class="colorDot" style="background:#ffd700;"></span> Gold Star
      </div>
      <div class="optCard" data-board="0xff007f" data-glow="0x880044">
        <span class="colorDot" style="background:#ff007f;"></span> Galaxy Pink
      </div>
    </div>

    <button id="closeModalBtn">DONE & SAVE</button>
  </div>
</div>

<!-- Game Over Screen -->
<div id="gameOverOverlay">
  <h1>BUSTED!</h1>
  <p id="descText">Police & Puppy caught you!</p>
  <div class="btnRow">
    <button class="actionBtn secondary" id="overDressBtn">👕 HERO / DRESS</button>
    <button class="actionBtn" id="restartBtn">TAP TO RETRY</button>
  </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<script>
const scoreText = document.getElementById('scoreText');
const coinText = document.getElementById('coinText');
const boardText = document.getElementById('boardText');
const boardBtn = document.getElementById('boardBtn');

const hudMagnet = document.getElementById('hudMagnet');
const hudPlane = document.getElementById('hudPlane');
const hudShoes = document.getElementById('hudShoes');
const tMagnet = document.getElementById('tMagnet');
const tPlane = document.getElementById('tPlane');
const tShoes = document.getElementById('tShoes');

const startScreen = document.getElementById('startScreen');
const shopIconBtn = document.getElementById('shopIconBtn');
const customModal = document.getElementById('customModal');
const closeModalBtn = document.getElementById('closeModalBtn');
const gameOverOverlay = document.getElementById('gameOverOverlay');
const descText = document.getElementById('descText');
const restartBtn = document.getElementById('restartBtn');
const overDressBtn = document.getElementById('overDressBtn');

// HD Scene, Camera & Renderer
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x6ec6ff);
scene.fog = new THREE.FogExp2(0x87ceeb, 0.012);

const camera = new THREE.PerspectiveCamera(65, window.innerWidth / window.innerHeight, 0.1, 160);
camera.position.set(0, 4.8, 8.2);
camera.lookAt(0, 1.5, -10);

const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: "high-performance" });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
document.body.appendChild(renderer.domElement);

// HD Lights
const hemiLight = new THREE.HemisphereLight(0xffffff, 0x2d6a4f, 0.78);
hemiLight.position.set(0, 50, 0);
scene.add(hemiLight);

const dirLight = new THREE.DirectionalLight(0xfff5e4, 1.1);
dirLight.position.set(18, 35, 20);
dirLight.castShadow = true;
dirLight.shadow.mapSize.width = 1024;
dirLight.shadow.mapSize.height = 1024;
const d = 25;
dirLight.shadow.camera.left = -d;
dirLight.shadow.camera.right = d;
dirLight.shadow.camera.top = d;
dirLight.shadow.camera.bottom = -d;
scene.add(dirLight);

// Game State
const lanes = [-2.6, 0, 2.6];
let currentLane = 1;
let gameRunning = false;
let score = 0;
let coins = 0;
let boards = 2;
let speed = 0.42;
let frameCount = 0;

let isJumping = false;
let jumpVel = 0;
let playerY = 0;
let isSliding = false;
let slideTimer = 0;

// Powerup Timers
let hasBoard = false;
let boardTimer = 0;
let magnetTimer = 0;
let planeTimer = 0;
let shoesTimer = 0;
let invincibleTimer = 0;

// Railway Gravel Track Bed & Side Meadows
const trackBed = new THREE.Mesh(
  new THREE.PlaneGeometry(9.2, 220),
  new THREE.MeshStandardMaterial({ color: 0x4a4e69, roughness: 0.9 })
);
trackBed.rotation.x = -Math.PI / 2;
trackBed.position.z = -80;
trackBed.receiveShadow = true;
scene.add(trackBed);

const grassMat = new THREE.MeshStandardMaterial({ color: 0x2d6a4f, roughness: 0.85 });
const leftGrass = new THREE.Mesh(new THREE.PlaneGeometry(40, 220), grassMat);
leftGrass.rotation.x = -Math.PI / 2;
leftGrass.position.set(-24.6, 0.02, -80);
leftGrass.receiveShadow = true;

const rightGrass = new THREE.Mesh(new THREE.PlaneGeometry(40, 220), grassMat);
rightGrass.rotation.x = -Math.PI / 2;
rightGrass.position.set(24.6, 0.02, -80);
rightGrass.receiveShadow = true;
scene.add(leftGrass, rightGrass);

const curbGeo = new THREE.BoxGeometry(0.4, 0.25, 220);
const curbMat = new THREE.MeshStandardMaterial({ color: 0x6c757d, roughness: 0.7 });
const leftCurb = new THREE.Mesh(curbGeo, curbMat);
leftCurb.position.set(-4.6, 0.12, -80);
const rightCurb = new THREE.Mesh(curbGeo, curbMat);
rightCurb.position.set(4.6, 0.12, -80);
scene.add(leftCurb, rightCurb);

// Rails & Sleepers
const sleepers = [];
const sleeperGeo = new THREE.BoxGeometry(1.85, 0.12, 0.38);
const sleeperMat = new THREE.MeshStandardMaterial({ color: 0x5c4033, roughness: 0.8 });
const railGeo = new THREE.BoxGeometry(0.12, 0.16, 220);
const railMat = new THREE.MeshStandardMaterial({ color: 0xced4da, metalness: 0.8, roughness: 0.2 });

lanes.forEach(lx => {
  const r1 = new THREE.Mesh(railGeo, railMat);
  r1.position.set(lx - 0.65, 0.14, -80);
  const r2 = new THREE.Mesh(railGeo, railMat);
  r2.position.set(lx + 0.65, 0.14, -80);
  scene.add(r1, r2);

  for (let z = 12; z > -140; z -= 2) {
    const s = new THREE.Mesh(sleeperGeo, sleeperMat);
    s.position.set(lx, 0.06, z);
    s.receiveShadow = true;
    scene.add(s);
    sleepers.push(s);
  }
});

// --- HD 3D TREES & PLANTS ON BOTH SIDES ---
const sceneryItems = [];
const trunkMat = new THREE.MeshStandardMaterial({ color: 0x582f0e, roughness: 0.9 });
const leafMat1 = new THREE.MeshStandardMaterial({ color: 0x40916c, roughness: 0.7 });
const leafMat2 = new THREE.MeshStandardMaterial({ color: 0x52b788, roughness: 0.65 });
const bushMat = new THREE.MeshStandardMaterial({ color: 0x74c69d, roughness: 0.75 });
const flowerMat = new THREE.MeshStandardMaterial({ color: 0xffbe0b, emissive: 0x442200 });
const pinkFlowerMat = new THREE.MeshStandardMaterial({ color: 0xff4d6d, emissive: 0x330011 });

function createHDTree(scale = 1) {
  const tree = new THREE.Group();
  const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.42, 2.6, 10), trunkMat);
  trunk.position.y = 1.3;
  trunk.castShadow = true;
  tree.add(trunk);

  const c1 = new THREE.Mesh(new THREE.ConeGeometry(1.7, 2.4, 12), leafMat1);
  c1.position.y = 3.0;
  c1.castShadow = true;
  const c2 = new THREE.Mesh(new THREE.ConeGeometry(1.35, 2.1, 12), leafMat2);
  c2.position.y = 4.2;
  c2.castShadow = true;
  const c3 = new THREE.Mesh(new THREE.ConeGeometry(0.95, 1.7, 12), leafMat1);
  c3.position.y = 5.2;
  c3.castShadow = true;

  tree.add(c1, c2, c3);
  tree.scale.set(scale, scale, scale);
  return tree;
}

function createHDPlant() {
  const plant = new THREE.Group();
  const b1 = new THREE.Mesh(new THREE.DodecahedronGeometry(0.65, 1), bushMat);
  b1.position.set(0, 0.45, 0);
  b1.castShadow = true;
  const b2 = new THREE.Mesh(new THREE.DodecahedronGeometry(0.48, 1), leafMat2);
  b2.position.set(0.45, 0.35, 0.2);
  const b3 = new THREE.Mesh(new THREE.DodecahedronGeometry(0.45, 1), leafMat1);
  b3.position.set(-0.4, 0.35, -0.15);

  const f1 = new THREE.Mesh(new THREE.SphereGeometry(0.12, 8, 8), flowerMat);
  f1.position.set(0.1, 0.95, 0.2);
  const f2 = new THREE.Mesh(new THREE.SphereGeometry(0.11, 8, 8), pinkFlowerMat);
  f2.position.set(-0.35, 0.72, 0.15);

  plant.add(b1, b2, b3, f1, f2);
  return plant;
}

for (let z = 10; z > -145; z -= 6.5) {
  const leftTree = createHDTree(0.85 + Math.random() * 0.45);
  leftTree.position.set(-7.2 - Math.random() * 3.5, 0, z);
  leftTree.rotation.y = Math.random() * Math.PI;

  const rightTree = createHDTree(0.85 + Math.random() * 0.45);
  rightTree.position.set(7.2 + Math.random() * 3.5, 0, z - 2.5);
  rightTree.rotation.y = Math.random() * Math.PI;

  const leftPlant = createHDPlant();
  leftPlant.position.set(-5.5 - Math.random() * 1.2, 0, z - 3.2);

  const rightPlant = createHDPlant();
  rightPlant.position.set(5.5 + Math.random() * 1.2, 0, z - 1.0);

  scene.add(leftTree, rightTree, leftPlant, rightPlant);
  sceneryItems.push(leftTree, rightTree, leftPlant, rightPlant);
}

// --- 3D PLAYER WITH SEPARATE CHARACTER MODELS & DRESS COLORS ---
const playerGroup = new THREE.Group();
scene.add(playerGroup);

const skinMat = new THREE.MeshStandardMaterial({ color: 0xf4a261, roughness: 0.55 });
const hairMat = new THREE.MeshStandardMaterial({ color: 0x3b2314, roughness: 0.7 });
const shirtMat = new THREE.MeshStandardMaterial({ color: 0xff9f1c, roughness: 0.5 });
const pantsMat = new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.6 });
const backpackMat = new THREE.MeshStandardMaterial({ color: 0x1d3557, roughness: 0.6 });
const capMat = new THREE.MeshStandardMaterial({ color: 0xe63946, roughness: 0.5 });
const greenShortsMat = new THREE.MeshStandardMaterial({ color: 0x2a9d8f, roughness: 0.6 });
const shoeMat = new THREE.MeshStandardMaterial({ color: 0xf1faee, roughness: 0.4 });
const superShoeMat = new THREE.MeshStandardMaterial({ color: 0xff6b00, emissive: 0x552200, roughness: 0.3 });

function createAnimatedLimbs(legMaterial) {
  const group = new THREE.Group();

  const leftArmPivot = new THREE.Group();
  leftArmPivot.position.set(-0.56, 1.48, 0);
  const leftSleeve = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.12, 0.35, 10), shirtMat);
  leftSleeve.position.y = -0.16;
  const leftHand = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.1, 0.35, 10), skinMat);
  leftHand.position.y = -0.45;
  leftArmPivot.add(leftSleeve, leftHand);

  const rightArmPivot = new THREE.Group();
  rightArmPivot.position.set(0.56, 1.48, 0);
  const rightSleeve = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.12, 0.35, 10), shirtMat);
  rightSleeve.position.y = -0.16;
  const rightHand = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.1, 0.35, 10), skinMat);
  rightHand.position.y = -0.45;
  rightArmPivot.add(rightSleeve, rightHand);

  const leftLegPivot = new THREE.Group();
  leftLegPivot.position.set(-0.23, 0.62, 0);
  const leftLegMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.16, 0.14, 0.5, 12), legMaterial);
  leftLegMesh.position.y = -0.25;
  const leftShoe = new THREE.Mesh(new THREE.BoxGeometry(0.26, 0.16, 0.42), shoeMat);
  leftShoe.position.set(0, -0.54, -0.06);
  leftLegPivot.add(leftLegMesh, leftShoe);

  const rightLegPivot = new THREE.Group();
  rightLegPivot.position.set(0.23, 0.62, 0);
  const rightLegMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.16, 0.14, 0.5, 12), legMaterial);
  rightLegMesh.position.y = -0.25;
  const rightShoe = new THREE.Mesh(new THREE.BoxGeometry(0.26, 0.16, 0.42), shoeMat);
  rightShoe.position.set(0, -0.54, -0.06);
  rightLegPivot.add(rightLegMesh, rightShoe);

  group.add(leftArmPivot, rightArmPivot, leftLegPivot, rightLegPivot);
  return { group, leftArmPivot, rightArmPivot, leftLegPivot, rightLegPivot, leftShoe, rightShoe };
}

// 1. Backpack Boy (Distinct Hoodie + School Backpack + Spiky Hair)
const charBackpack = new THREE.Group();
const bpTorso = new THREE.Mesh(new THREE.BoxGeometry(0.92, 1.02, 0.62), s
