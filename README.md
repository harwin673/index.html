index.html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Neo 3D Racer Nitro</title>
<style>
body { margin: 0; overflow: hidden; background: black; font-family: Arial; }

button {
  position: absolute;
  bottom: 20px;
  width: 70px;
  height: 70px;
  font-size: 22px;
  border: none;
  border-radius: 50%;
  opacity: 0.8;
}

#left { left: 20px; background: cyan; }
#right { left: 110px; background: cyan; }
#nitro { right: 20px; background: magenta; }

#score {
  position: absolute;
  top: 20px;
  left: 20px;
  color: cyan;
  font-size: 18px;
}

#nitroBarContainer {
  position: absolute;
  top: 50px;
  left: 20px;
  width: 150px;
  height: 10px;
  background: #222;
}

#nitroBar {
  width: 0%;
  height: 100%;
  background: magenta;
}
</style>
</head>
<body>

<div id="score">Score: 0</div>
<div id="nitroBarContainer"><div id="nitroBar"></div></div>

<button id="left">◀</button>
<button id="right">▶</button>
<button id="nitro">🚀</button>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<script>
let scene = new THREE.Scene();
scene.fog = new THREE.Fog(0x000000, 10, 60);

let camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
camera.position.set(0, 5, 10);
camera.lookAt(0,0,0);

let renderer = new THREE.WebGLRenderer({antialias:true});
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// Light
let light = new THREE.PointLight(0x00ffff, 2, 50);
light.position.set(0,10,10);
scene.add(light);

// Road
let roadGeo = new THREE.PlaneGeometry(6, 200);
let roadMat = new THREE.MeshBasicMaterial({color:0x111111});
let road = new THREE.Mesh(roadGeo, roadMat);
road.rotation.x = -Math.PI/2;
scene.add(road);

// Player Car
let carGeo = new THREE.BoxGeometry(1,1,2);
let carMat = new THREE.MeshBasicMaterial({color:0xff00ff});
let car = new THREE.Mesh(carGeo, carMat);
car.position.y = 0.5;
scene.add(car);

// Neon trail
let trailGeo = new THREE.BoxGeometry(1.2,0.1,2);
let trailMat = new THREE.MeshBasicMaterial({color:0xff00ff});
let trail = new THREE.Mesh(trailGeo, trailMat);
trail.position.y = 0.05;
scene.add(trail);

let enemies = [];
let orbs = [];
let score = 0;
let gameOver = false;

let speed = 0.5;
let baseSpeed = 0.5;

let nitro = 0;
let maxNitro = 100;
let nitroActive = false;

// Controls
let moveLeft = false;
let moveRight = false;

document.getElementById("left").ontouchstart = () => moveLeft = true;
document.getElementById("left").ontouchend = () => moveLeft = false;
document.getElementById("right").ontouchstart = () => moveRight = true;
document.getElementById("right").ontouchend = () => moveRight = false;

document.getElementById("nitro").ontouchstart = () => {
  if(nitro > 20){
    nitroActive = true;
  }
};
document.getElementById("nitro").ontouchend = () => nitroActive = false;

function spawnEnemy(){
  let geo = new THREE.BoxGeometry(1,1,2);
  let mat = new THREE.MeshBasicMaterial({color:0x00ffff});
  let enemy = new THREE.Mesh(geo, mat);
  enemy.position.set((Math.random()*4)-2,0.5,-60);
  scene.add(enemy);
  enemies.push(enemy);
}

function spawnOrb(){
  let geo = new THREE.SphereGeometry(0.4,16,16);
  let mat = new THREE.MeshBasicMaterial({color:0xff00ff});
  let orb = new THREE.Mesh(geo, mat);
  orb.position.set((Math.random()*4)-2,0.5,-60);
  scene.add(orb);
  orbs.push(orb);
}

function animate(){
  if(gameOver) return;
  requestAnimationFrame(animate);

  // Move car
  if(moveLeft && car.position.x > -2.5) car.position.x -= 0.1;
  if(moveRight && car.position.x < 2.5) car.position.x += 0.1;

  // Nitro logic
  if(nitroActive && nitro > 0){
    speed = 1.2;
    nitro -= 1;
    trail.visible = true;
    trail.position.z = car.position.z - 1.5;
    trail.position.x = car.position.x;
  } else {
    speed = baseSpeed;
    trail.visible = false;
  }

  document.getElementById("nitroBar").style.width = (nitro/maxNitro*100) + "%";

  // Spawn enemies and orbs
  if(Math.random() < 0.02) spawnEnemy();
  if(Math.random() < 0.01) spawnOrb();

  enemies.forEach((enemy,index)=>{
    enemy.position.z += speed;

    if(
      Math.abs(enemy.position.x - car.position.x) < 1 &&
      Math.abs(enemy.position.z - car.position.z) < 1.5
    ){
      alert("Game Over! Score: " + score);
      location.reload();
    }

    if(enemy.position.z > 10){
      scene.remove(enemy);
      enemies.splice(index,1);
      score++;
      document.getElementById("score").innerText = "Score: " + score;
    }
  });

  orbs.forEach((orb,index)=>{
    orb.rotation.y += 0.1;
    orb.position.z += speed;

    if(
      Math.abs(orb.position.x - car.position.x) < 1 &&
      Math.abs(orb.position.z - car.position.z) < 1.5
    ){
      nitro = Math.min(maxNitro, nitro + 25);
      scene.remove(orb);
      orbs.splice(index,1);
    }

    if(orb.position.z > 10){
      scene.remove(orb);
      orbs.splice(index,1);
    }
  });

  renderer.render(scene, camera);
}

animate();
</script>
</body>
</html>
