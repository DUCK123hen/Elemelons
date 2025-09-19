# Elemelons<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>Elemelons - Demo (Three.js)</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <style>
    html,body{height:100%;margin:0;overflow:hidden;background:#111}
    canvas{display:block}
    #ui{position:absolute;left:10px;top:10px;color:#fff;font-family:sans-serif}
    #message{position:absolute;left:50%;top:10%;transform:translateX(-50%);background:rgba(0,0,0,0.6);padding:20px;border-radius:8px;color:#fff;display:none}
    #hud{position:absolute;right:10px;top:10px;color:#fff;font-family:sans-serif;text-align:right}
    .btn{background:#2b2b2b;padding:6px 10px;border-radius:6px;border:1px solid #444;cursor:pointer;margin:4px}
  </style>
</head>
<body>
<div id="ui">
  <div>WASD / Mouse: move & look • Space: jump • Click: punch / use ability</div>
  <div style="margin-top:6px">Objective: Find and beat the 5 temples (Lightning, Fire, Water, Earth, Air)</div>
</div>
<div id="hud"></div>
<div id="message"></div>
<script type="module">
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.152.2/build/three.module.js';
import { OrbitControls } from 'https://cdn.jsdelivr.net/npm/three@0.152.2/examples/jsm/controls/OrbitControls.js';

// Simple single-file demo game: Elemelons
// Scenes: City -> Cutscene -> Melon Land

let scene, camera, renderer, clock;
let controls; // only for debug camera switching
let player, keys = {}, velocity = new THREE.Vector3(), onGround = false;
let state = 'city'; // 'city','cutscene','melon','boss','win'
let melonTypes = ['lightning','fire','water','earth','air'];
let collected = {};
let temples = [];
let enemies = [];
let messageEl = document.getElementById('message');
let hud = document.getElementById('hud');
let punchCooldown = 0;
let abilityCooldown = 0;

init();
animate();

function init(){
  clock = new THREE.Clock();
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x87ceeb);
  camera = new THREE.PerspectiveCamera(75,innerWidth/innerHeight,0.1,1000);
  renderer = new THREE.WebGLRenderer({antialias:true});
  renderer.setSize(innerWidth,innerHeight);
  document.body.appendChild(renderer.domElement);

  // lighting
  const hemi = new THREE.HemisphereLight(0xffffff,0x444444,1.0);
  scene.add(hemi);
  const dir = new THREE.DirectionalLight(0xffffff,0.6);
  dir.position.set(5,10,2);
  scene.add(dir);

  // player
  player = new THREE.Object3D();
  player.position.set(0,1.5,10);
  scene.add(player);
  camera.position.set(0,1.7,0);
  player.add(camera);

  // city ground & simple buildings
  createCity();

  // NPC - kidnapper
  const kidnapper = makeNPC();
  kidnapper.position.set(2,0,7);
  kidnapper.name = 'kidnapper';
  scene.add(kidnapper);

  // event handlers
  window.addEventListener('resize',onResize);
  window.addEventListener('keydown',e=>keys[e.code]=true);
  window.addEventListener('keyup',e=>keys[e.code]=false);
  window.addEventListener('mousedown',onMouseDown);

  showMessage('CITY: Walk to the man and press Click to punch (it will trigger the cutscene).');
}

function createCity(){
  const ground = new THREE.Mesh(new THREE.PlaneGeometry(200,200), new THREE.MeshLambertMaterial({color:0x333333}));
  ground.rotation.x = -Math.PI/2; scene.add(ground);
  for(let i=0;i<12;i++){
    const b = new THREE.Mesh(new THREE.BoxGeometry(2,Math.random()*6+2,2), new THREE.MeshLambertMaterial({color:0x888888}));
    b.position.set((Math.random()*2-1)*30, (b.geometry.parameters.height)/2, (Math.random()*2-1)*30);
    scene.add(b);
  }
}

function makeNPC(){
  const g = new THREE.Group();
  const body = new THREE.Mesh(new THREE.BoxGeometry(0.8,1.8,0.6), new THREE.MeshStandardMaterial({color:0x884422}));
  body.position.y = 0.9; g.add(body);
  const head = new THREE.Mesh(new THREE.SphereGeometry(0.35,8,6), new THREE.MeshStandardMaterial({color:0xffcc99}));
  head.position.y = 1.8; g.add(head);
  return g;
}

function onMouseDown(){
  if(state==='city'){
    // if near kidnapper, trigger cutscene
    const k = scene.getObjectByName('kidnapper');
    if(k && player.position.distanceTo(k.position) < 3){
      startCutscene(k);
      return;
    }
  }
  if(punchCooldown <= 0){
    punchCooldown = 0.6;
    // simple punch: push forward small distance and check enemies
    const forward = new THREE.Vector3(0,0,-1).applyQuaternion(player.quaternion);
    const hitBoxCenter = player.position.clone().add(forward.clone().multiplyScalar(1.5));
    // damage any enemy within range
    for(const e of enemies){
      if(e.position.distanceTo(hitBoxCenter) < 1.5){
        e.health -= 3;
      }
    }
  }
  // use ability if we have one
  if(abilityCooldown <= 0){
    useAbility();
  }
}

function startCutscene(npc){
  state = 'cutscene';
  showMessage('Kidnapper: "Here — take this or else."\n*He teleports you to Melon Land!*',3);
  // small animation: NPC waves then teleport
  setTimeout(()=>{
    teleportToMelonLand();
  }, 2600);
}

function teleportToMelonLand(){
  // clear city objects
  for(let i=scene.children.length-1;i>=0;i--){
    const obj = scene.children[i];
    if(obj!==player && obj.type!=='HemisphereLight' && obj.type!=='DirectionalLight') scene.remove(obj);
  }
  scene.background = new THREE.Color(0x002244);
  // new ground (soft green)
  const ground = new THREE.Mesh(new THREE.PlaneGeometry(300,300), new THREE.MeshLambertMaterial({color:0x226644}));
  ground.rotation.x = -Math.PI/2; scene.add(ground);
  // spawn temples
  spawnTemples();
  // position player
  player.position.set(0,1.5,50);
  state = 'melon';
  showMessage('Welcome to Melon Land. Find the 5 temples and defeat the bosses. Each temple grants an Elemelon.',5);
}

function spawnTemples(){
  temples = [];
  const positions = [new THREE.Vector3(40,0,40), new THREE.Vector3(-50,0,20), new THREE.Vector3(20,0,-40), new THREE.Vector3(-30,0,-60), new THREE.Vector3(60,0,-20)];
  for(let i=0;i<5;i++){
    const t = makeTemple(melonTypes[i]);
    t.position.copy(positions[i]);
    scene.add(t);
    temples.push({obj:t,type:melonTypes[i],cleared:false});
  }
  // friendly guide
  const guide = makeNPC(); guide.position.set(2,0,47); guide.name='guide'; scene.add(guide);
}

function makeTemple(type){
  const g = new THREE.Group();
  const base = new THREE.Mesh(new THREE.CylinderGeometry(3,3,1,12), new THREE.MeshStandardMaterial({color:0x222222})); g.add(base);
  const pillar = new THREE.Mesh(new THREE.CylinderGeometry(1.2,1.2,6,10), new THREE.MeshStandardMaterial({color:colorFor(type)})); pillar.position.y = 3.5; g.add(pillar);

  const melon = new THREE.Mesh(new THREE.SphereGeometry(0.9,16,12), new THREE.MeshStandardMaterial({emissive:colorFor(type), emissiveIntensity:0.5, color:0x111111}));
  melon.position.y = 5.2; g.add(melon);
  return g;
}

function colorFor(type){
  switch(type){
    case 'lightning': return 0xffee88;
    case 'fire': return 0xff5533;
    case 'water': return 0x3399ff;
    case 'earth': return 0x996633;
    case 'air': return 0xccffff;
  }
}

function useAbility(){
  // pick first collected melon ability (or cycle). For demo, using lightning dash if owned, etc.
  abilityCooldown = 1.0;
  if(collected['lightning']){
    // short dash
    const forward = new THREE.Vector3(0,0,-1).applyQuaternion(player.quaternion);
    player.position.add(forward.multiplyScalar(6));
  } else if(collected['fire']){
    // projectile (damages nearby enemies)
    for(const e of enemies) e.health -= 4;
  } else if(collected['water']){
    // heal
    player.health = Math.min((player.health||10)+3,10);
  } else if(collected['earth']){
    // shield (temporary)
    player.shield = 2.5; setTimeout(()=>player.shield=0,2500);
  } else if(collected['air']){
    // extra jump boost
    velocity.y = 6;
  }
}

function animate(){
  requestAnimationFrame(animate);
  const dt = Math.min(clock.getDelta(),0.05);
  update(dt);
  renderer.render(scene,camera);
}

function update(dt){
  punchCooldown = Math.max(0,punchCooldown-dt);
  abilityCooldown = Math.max(0,abilityCooldown-dt);

  if(state==='melon' || state==='city'){
    // simple movement
    const speed = 6;
    const forward = new THREE.Vector3();
    camera.getWorldDirection(forward);
    forward.y = 0; forward.normalize();
    const right = new THREE.Vector3().crossVectors(new THREE.Vector3(0,1,0), forward).normalize();
    let move = new THREE.Vector3();
    if(keys['KeyW']) move.add(forward);
    if(keys['KeyS']) move.sub(forward);
    if(keys['KeyA']) move.add(right);
    if(keys['KeyD']) move.sub(right);
    if(move.length()>0) move.normalize().multiplyScalar(speed*dt);
    player.position.add(move);

    // gravity
    velocity.y -= 9.8*dt;
    player.position.y += velocity.y*dt;
    if(player.position.y < 1.5){ player.position.y = 1.5; velocity.y = 0; onGround=true; }

    if(keys['Space'] && onGround){ velocity.y = 5; onGround=false; }

    // rotate player with mouse (simple)
    // get mouse from pointer lock? fallback: orbit controls for debug
    // we will allow mousemove to rotate camera
  }

  // check temple encounters
  if(state==='melon'){
    for(const t of temples){
      if(!t.cleared && player.position.distanceTo(t.obj.position) < 5){
        // start temple boss
        startTempleBoss(t);
        break;
      }
    }
  }

  // update enemies: simple AI
  for(let i=enemies.length-1;i>=0;i--){
    const e = enemies[i];
    if(e.health<=0){ scene.remove(e); enemies.splice(i,1); continue; }
    const dir = player.position.clone().sub(e.position); dir.y=0; if(dir.length()>0.01) dir.normalize();
    e.position.add(dir.multiplyScalar(1.2*dt));
    // attack if close
    if(e.position.distanceTo(player.position) < 1.5){
      if(!player._hitTimer){ player._hitTimer = 0; }
      player._hitTimer -= dt; if(player._hitTimer<=0){
        const dmg = 1;
        if(player.shield){ player.shield -= dmg; }
        else { player.health = (player.health||10) - dmg; }
        player._hitTimer = 1.0;
      }
    }
  }

  // update HUD
  updateHUD();

  // win condition: all temples cleared
  if(state==='melon' && temples.every(t=>t.cleared)){
    // spawn final boss
    startFinalBoss();
  }
}

function startTempleBoss(t){
  state = 'boss';
  showMessage('Temple of '+t.type.toUpperCase()+" — Defeat the boss!",3);
  // spawn boss near temple
  const b = makeEnemy(t.type); b.position.copy(t.obj.position).add(new THREE.Vector3(0,0,6)); scene.add(b); enemies.push(b);
  // set boss metadata
  b._onDefeat = ()=>{
    t.cleared = true; scene.remove(t.obj);
    // grant melon
    collected[t.type]=true;
    state = 'melon';
    showMessage('You collected the '+t.type+' Elemelon!',3);
  };
}

function makeEnemy(type){
  const e = new THREE.Mesh(new THREE.SphereGeometry(1.0,12,10), new THREE.MeshStandardMaterial({color:colorFor(type)}));
  e.health = 12;
  e.type = type;
  return e;
}

function startFinalBoss(){
  state = 'boss';
  showMessage('All Elemelons collected. The kidnapper returns for a final fight!',4);
  const boss = makeEnemy('final'); boss.material.color.set(0x1122ff); boss.position.set(0,0,0); boss.health = 60; boss.name='finalboss'; scene.add(boss); enemies.push(boss);
  boss._onDefeat = ()=>{ state='win'; showMessage('You defeated the Kidnapper! You win!',5); };
}

function makeEnemy(type){
  const mat = new THREE.MeshStandardMaterial({color: (type==='final'?0x4422ff:colorFor(type))});
  const e = new THREE.Mesh(new THREE.SphereGeometry(1.2,12,10), mat);
  e.health = (type==='final'?80:14);
  e.type = type;
  return e;
}

function updateHUD(){
  hud.innerHTML = '';
  hud.innerHTML += '<div>Health: '+Math.max(0,Math.round((player.health||10)))+'</div>';
  hud.innerHTML += '<div>Shield: '+(player.shield?player.shield.toFixed(1):'0')+'</div>';
  hud.innerHTML += '<div>Elems: '+melonTypes.map(t=> collected[t]?t[0].toUpperCase():'_').join(' ')+'</div>';
}

// very simple collision and defeat checks run outside update loop too
setInterval(()=>{
  // if enemies near 0 health, trigger onDefeat
  for(let i=enemies.length-1;i>=0;i--){
    if(enemies[i].health <= 0){
      const cb = enemies[i]._onDefeat; const pos = enemies[i].position.clone();
      scene.remove(enemies[i]); enemies.splice(i,1);
      if(cb) cb();
    }
  }
},200);

// mouse look (simple)
let isPointerLocked = false;
document.body.addEventListener('click', ()=>{ if(!isPointerLocked) document.body.requestPointerLock(); });

document.addEventListener('pointerlockchange', ()=>{ isPointerLocked = document.pointerLockElement === document.body; });

document.addEventListener('mousemove', (e)=>{
  if(!isPointerLocked) return;
  const movementX = e.movementX||0; const movementY = e.movementY||0;
  player.rotation.y -= movementX * 0.002;
  camera.rotation.x -= movementY * 0.002; camera.rotation.x = Math.max(-1.2, Math.min(1.2, camera.rotation.x));
});

function showMessage(text,secs=0){ messageEl.style.display='block'; messageEl.innerText = text; if(secs>0) setTimeout(()=>messageEl.style.display='none',secs*1000); }

function onResize(){ camera.aspect = innerWidth/innerHeight; camera.updateProjectionMatrix(); renderer.setSize(innerWidth,innerHeight); }

// small debug: raycast to detect clicking an object (e.g., punch kidnapper to trigger cutscene also)
renderer.domElement.addEventListener('click', (ev)=>{
  // pick objects under center of screen ray
  // left empty for simplicity
});

</script>
</body>
</html>
