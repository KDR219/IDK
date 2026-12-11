<!DOCTYPE html>
<html lang="no">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">

<title>Shadow Dungeon MVP</title>

<style>

html,
body{
margin:0;
overflow:hidden;
font-family:Arial,sans-serif;
background:black;
}

canvas{
display:block;
}

#hud{
position:absolute;
top:10px;
left:10px;
background:rgba(0,0,0,.6);
padding:12px;
color:white;
border-radius:10px;
z-index:5;
min-width:220px;
}

#dialogue{
position:absolute;
bottom:20px;
left:50%;
transform:translateX(-50%);
width:500px;
background:rgba(0,0,0,.9);
padding:15px;
color:white;
display:none;
border-radius:8px;
z-index:10;
}

#dialogText{
margin-bottom:10px;
}

#minimap{
position:absolute;
right:20px;
top:20px;
width:180px;
height:180px;
background:#111;
border:2px solid white;
border-radius:8px;
z-index:5;
}

button{
padding:8px 15px;
cursor:pointer;
}

</style>
</head>

<body>

<div id="hud">

<div>❤️ Health: <span id="health">100</span></div>

<div>⭐ XP: <span id="xp">0</span></div>

<div>🪙 Gold: <span id="gold">0</span></div>

<div>📜 Quest: <span id="quest">Talk to Eldar</span></div>

</div>

<canvas id="minimap"></canvas>

<div id="dialogue">

<div id="dialogText"></div>

<button id="closeDialog">
Close
</button>

</div>

<script type="module">

import * as THREE from
"https://cdn.jsdelivr.net/npm/three@0.160/build/three.module.js";

class Game{

constructor(){

this.scene=new THREE.Scene();

this.scene.fog=
new THREE.Fog(
0x88bbff,
50,
250
);

this.camera=
new THREE.PerspectiveCamera(
75,
window.innerWidth/window.innerHeight,
0.1,
1000
);

this.renderer=
new THREE.WebGLRenderer({
antialias:true
});

this.renderer.setSize(
window.innerWidth,
window.innerHeight
);

this.renderer.shadowMap.enabled=true;

document.body.appendChild(
this.renderer.domElement
);

this.keys={};

this.walkSpeed=.15;
this.runSpeed=.3;

this.health=100;
this.xp=0;
this.gold=0;

this.questStage=0;

this.trees=[];
this.enemies=[];

window.addEventListener(
"keydown",
e=>{
this.keys[e.key.toLowerCase()]=true;
}
);

window.addEventListener(
"keyup",
e=>{
this.keys[e.key.toLowerCase()]=false;
}
);

window.addEventListener(
"mousedown",
e=>{

if(e.button===0){

this.attack();
}

}
);

}init(){

const sun=
new THREE.DirectionalLight(
0xffffff,
2
);

sun.position.set(
50,
100,
50
);

sun.castShadow=true;

this.scene.add(sun);

this.scene.add(
new THREE.AmbientLight(
0xffffff,
1.5
)
);

const ground=
new THREE.Mesh(

new THREE.PlaneGeometry(
500,
500
),

new THREE.MeshStandardMaterial({
color:0x4b8c4f
})

);

ground.rotation.x=
-Math.PI/2;

ground.receiveShadow=true;

this.scene.add(
ground
);

this.player=
new THREE.Mesh(

new THREE.BoxGeometry(
1,
2,
1
),

new THREE.MeshStandardMaterial({
color:0x4488ff
})

);

this.player.position.y=1;

this.scene.add(
this.player
);

for(let i=0;i<100;i++){

const tree=
new THREE.Mesh(

new THREE.CylinderGeometry(
.7,
.7,
5
),

new THREE.MeshStandardMaterial({
color:0x6b4a2b
})

);

tree.position.set(

(Math.random()-.5)*300,

2.5,

(Math.random()-.5)*300

);

this.scene.add(tree);

this.trees.push(tree);

}

this.createVillage();

this.createEnemies();

}createVillage(){

this.eldar=
new THREE.Mesh(

new THREE.BoxGeometry(
1,
2,
1
),

new THREE.MeshStandardMaterial({
color:0xffaa00
})

);

this.eldar.position.set(
10,
1,
0
);

this.scene.add(
this.eldar
);

}createEnemies(){

for(let i=0;i<8;i++){

const enemy=
new THREE.Mesh(

new THREE.BoxGeometry(
1,
2,
1
),

new THREE.MeshStandardMaterial({
color:0xaa0000
})

);

enemy.position.set(

20+Math.random()*40,

1,

-20+Math.random()*40

);

enemy.userData={

health:50,
maxHealth:50

};

this.scene.add(
enemy
);

this.enemies.push(
enemy
);

}

}checkCollision(position){

for(const tree of this.trees){

const dx=
position.x-tree.position.x;

const dz=
position.z-tree.position.z;

const dist=
Math.sqrt(
dx*dx+dz*dz
);

if(dist<1.5){

return true;
}

}

return false;

}

updatePlayer(){

let speed=
this.walkSpeed;

if(this.keys["shift"]){

speed=
this.runSpeed;

}

const next=
this.player.position.clone();

if(this.keys["w"])
next.z-=speed;

if(this.keys["s"])
next.z+=speed;

if(this.keys["a"])
next.x-=speed;

if(this.keys["d"])
next.x+=speed;

if(!this.checkCollision(next)){

this.player.position.copy(
next
);

}

}attack(){

const attackRange=4;

for(const enemy of this.enemies){

const distance=
enemy.position.distanceTo(
this.player.position
);

if(distance<attackRange){

enemy.userData.health-=20;

enemy.material.color.set(
0xffff00
);

setTimeout(()=>{

if(enemy.parent){

enemy.material.color.set(
0xaa0000
);

}

},100);

if(
enemy.userData.health<=0
){

this.killEnemy(
enemy
);

}

break;

}

}

}

killEnemy(enemy){

this.scene.remove(
enemy
);

this.enemies=
this.enemies.filter(
e=>e!==enemy
);

this.xp+=25;

this.updateHud();

}
updateEnemies(){

for(const enemy of this.enemies){

const distance=
enemy.position.distanceTo(
this.player.position
);

if(distance<10){

enemy.lookAt(
this.player.position
);

enemy.position.lerp(
this.player.position,
0.003
);

}

if(distance<2){

this.health-=0.03;

if(this.health<0){

this.health=0;

}

}

}

}updateCamera(){

const target=
this.player.position.clone();

const offset=
new THREE.Vector3(
0,
6,
10
);

const desired=
target.clone().add(
offset
);

this.camera.position.lerp(
desired,
0.08
);

this.camera.lookAt(
target
);

}updateHud(){

document
.getElementById("health")
.textContent=
Math.floor(this.health);

document
.getElementById("xp")
.textContent=
this.xp;

document
.getElementById("gold")
.textContent=
this.gold;

}animate=()=>{

requestAnimationFrame(
this.animate
);

this.updatePlayer();

this.updateEnemies();

this.updateCamera();

this.updateHud();

this.renderer.render(
this.scene,
this.camera
);

}

start(){

this.init();

this.animate();

}

}

const game=
new Game();

game.start();

</script>

</body>
</html>// Feil
let s=keys.shift?.3:.15;

// Riktig
let s = keys.shift ? 0.3 : 0.15;
