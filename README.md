# GRAND-CRIMINAL-BUSTLE-
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Sandstone Strike - шутер от первого лица</title>
    <style>
        body { margin: 0; overflow: hidden; font-family: 'Arial', sans-serif; touch-action: none; }
        #ui {
            position: absolute;
            top: 20px;
            left: 20px;
            color: white;
            background: rgba(0,0,0,0.6);
            padding: 10px 15px;
            border-radius: 10px;
            pointer-events: none;
            z-index: 10;
            font-size: 18px;
            font-weight: bold;
            backdrop-filter: blur(5px);
        }
        #crystals {
            color: #ffd966;
        }
        #health {
            color: #ff6666;
        }
        #bomb-status {
            position: absolute;
            top: 20px;
            right: 20px;
            background: rgba(0,0,0,0.6);
            padding: 10px 15px;
            border-radius: 10px;
            color: #ffaa00;
            font-weight: bold;
            pointer-events: none;
            z-index: 10;
        }
        #controls {
            position: absolute;
            bottom: 20px;
            left: 0;
            right: 0;
            display: flex;
            justify-content: center;
            gap: 15px;
            padding: 10px;
            background: rgba(0,0,0,0.5);
            backdrop-filter: blur(5px);
            z-index: 20;
            touch-action: manipulation;
        }
        button {
            padding: 12px 20px;
            font-size: 16px;
            font-weight: bold;
            border: none;
            border-radius: 30px;
            background: #333;
            color: white;
            cursor: pointer;
            touch-action: manipulation;
            box-shadow: 0 2px 5px rgba(0,0,0,0.3);
        }
        button:active {
            transform: scale(0.95);
        }
        .shoot {
            background: #cc3333;
        }
        .reload {
            background: #3399cc;
        }
        .bomb {
            background: #ffaa33;
            color: black;
        }
        #operator-select {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: rgba(0,0,0,0.85);
            padding: 20px;
            border-radius: 20px;
            text-align: center;
            z-index: 30;
            color: white;
            backdrop-filter: blur(10px);
            width: 80%;
            max-width: 300px;
        }
        .op-btn {
            display: block;
            width: 100%;
            margin: 10px 0;
            background: #2c3e66;
        }
        #message {
            position: absolute;
            bottom: 100px;
            left: 0;
            right: 0;
            text-align: center;
            color: yellow;
            background: rgba(0,0,0,0.7);
            padding: 8px;
            font-size: 14px;
            pointer-events: none;
            z-index: 10;
        }
        .joystick-area {
            position: absolute;
            bottom: 80px;
            left: 20px;
            width: 140px;
            height: 140px;
            border-radius: 70px;
            background: rgba(255,255,255,0.2);
            z-index: 25;
            touch-action: none;
        }
        .look-area {
            position: absolute;
            bottom: 80px;
            right: 20px;
            width: 140px;
            height: 140px;
            border-radius: 70px;
            background: rgba(255,255,255,0.2);
            z-index: 25;
            touch-action: none;
        }
        @media (max-width: 768px) {
            button { padding: 8px 16px; font-size: 14px; }
            #ui { font-size: 14px; top: 10px; left: 10px; }
            #bomb-status { font-size: 12px; top: 10px; right: 10px; }
        }
    </style>
</head>
<body>
    <div id="ui">
        ❤️ Здоровье: <span id="health">100</span><br>
        💎 Кристаллы: <span id="crystals">0</span>
    </div>
    <div id="bomb-status">
        💣 Бомба: НЕ ЗАЛОЖЕНА
    </div>
    <div id="message"></div>
    <div id="controls">
        <button class="shoot" id="shootBtn">🔫 СТРЕЛЬБА</button>
        <button class="reload" id="reloadBtn">🔄 ПЕРЕЗАРЯДКА</button>
        <button class="bomb" id="bombBtn">💣 БОМБА / ОБЕЗВР.</button>
    </div>
    <div id="operator-select">
        <h3>ВЫБЕРИТЕ ОПЕРАТИВНИКА</h3>
        <button class="op-btn" data-op="assault">⚔️ ШТУРМОВИК (100 HP, средний урон)</button>
        <button class="op-btn" data-op="sapper">🧨 САПЁР (80 HP, быстрая установка бомбы)</button>
        <button class="op-btn" data-op="scout">🎯 РАЗВЕДЧИК (60 HP, высокий урон)</button>
    </div>

    <script type="importmap">
        {
            "imports": {
                "three": "https://unpkg.com/three@0.128.0/build/three.module.js"
            }
        }
    </script>

    <script type="module">
        import * as THREE from 'three';

        // --- НАСТРОЙКИ ТЕЛЕФОНА И УПРАВЛЕНИЯ ---
        let moveForward = false, moveBack = false, moveLeft = false, moveRight = false;
        let mouseX = 0, mouseY = 0;
        let pitch = 0, yaw = -Math.PI/2;
        let moveSpeed = 5;
        
        // Оперативники
        let operator = {
            type: 'assault',
            maxHealth: 100,
            health: 100,
            damage: 25,
            bombSpeed: 1.0, // множитель скорости установки
            speed: 5
        };
        
        let crystals = 0;
        let bombArmed = false;
        let bombDefusing = false;
        let bombTimer = null;
        let gameActive = true;
        let enemies = [];
        let bullets = [];
        let ammo = 30;
        let maxAmmo = 30;
        let reloading = false;
        let canShoot = true;
        let shootCooldown = 0.3;
        let lastShootTime = 0;
        
        // Сцена
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x87CEEB);
        scene.fog = new THREE.Fog(0x87CEEB, 20, 40);
        
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        camera.position.y = 1.6;
        
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.shadowMap.enabled = true;
        document.body.appendChild(renderer.domElement);
        
        // Освещение
        const ambientLight = new THREE.AmbientLight(0x404040);
        scene.add(ambientLight);
        const dirLight = new THREE.DirectionalLight(0xffffff, 1);
        dirLight.position.set(10, 20, 5);
        dirLight.castShadow = true;
        scene.add(dirLight);
        const fillLight = new THREE.PointLight(0xcc9966, 0.5);
        fillLight.position.set(0, 5, 0);
        scene.add(fillLight);
        
        // КАРТА SANDSTONE
        const groundMat = new THREE.MeshStandardMaterial({ color: 0xccaa77, roughness: 0.8 });
        const ground = new THREE.Mesh(new THREE.PlaneGeometry(40, 40), groundMat);
        ground.rotation.x = -Math.PI/2;
        ground.position.y = -0.1;
        ground.receiveShadow = true;
        scene.add(ground);
        
        // Стены и ящики (песчаный стиль)
        const wallMat = new THREE.MeshStandardMaterial({ color: 0xbc9a6c });
        const boxMat = new THREE.MeshStandardMaterial({ color: 0xad8a5c });
        // Стены по периметру
        const walls = [
            { w: 42, h: 3, d: 0.5, x: 0, z: -20, y: 1.5 },
            { w: 42, h: 3, d: 0.5, x: 0, z: 20, y: 1.5 },
            { w: 0.5, h: 3, d: 42, x: -20, z: 0, y: 1.5 },
            { w: 0.5, h: 3, d: 42, x: 20, z: 0, y: 1.5 }
        ];
        walls.forEach(w => {
            const wall = new THREE.Mesh(new THREE.BoxGeometry(w.w, w.h, w.d), wallMat);
            wall.position.set(w.x, w.y, w.z);
            wall.receiveShadow = true;
            wall.castShadow = true;
            scene.add(wall);
        });
        
        // Ящики
        const boxPositions = [[-5, -3], [5, -4], [-6, 4], [7, 3], [-2, 8], [2, -7], [8, -2], [-8, 2], [0, 0], [4, 6], [-4, -6]];
        boxPositions.forEach(pos => {
            const box = new THREE.Mesh(new THREE.BoxGeometry(1.2, 1.2, 1.2), boxMat);
            box.position.set(pos[0], 0.6, pos[1]);
            box.castShadow = true;
            box.receiveShadow = true;
            scene.add(box);
        });
        
        // Точка для бомбы (пьедестал)
        const bombPointGeo = new THREE.CylinderGeometry(0.8, 0.8, 0.2, 8);
        const bombPointMat = new THREE.MeshStandardMaterial({ color: 0xffaa33, emissive: 0x442200 });
        const bombBase = new THREE.Mesh(bombPointGeo, bombPointMat);
        bombBase.position.set(0, 0, 0);
        bombBase.receiveShadow = true;
        scene.add(bombBase);
        
        const bombGlow = new THREE.PointLight(0xff6600, 0.8, 10);
        bombGlow.position.set(0, 0.5, 0);
        scene.add(bombGlow);
        
        // Враги (простые боты)
        function createEnemy(x, z) {
            const geometry = new THREE.BoxGeometry(0.8, 1.6, 0.8);
            const material = new THREE.MeshStandardMaterial({ color: 0xaa3333 });
            const enemy = new THREE.Mesh(geometry, material);
            enemy.position.set(x, 0.8, z);
            enemy.castShadow = true;
            scene.add(enemy);
            return { mesh: enemy, health: 50, x, z, lastShot: 0 };
        }
        
        enemies.push(createEnemy(-6, -5));
        enemies.push(createEnemy(5, 6));
        enemies.push(createEnemy(-3, 7));
        enemies.push(createEnemy(4, -6));
        
        // Оружие (простой спрайт)
        const gunGeo = new THREE.BoxGeometry(0.2, 0.2, 0.6);
        const gunMat = new THREE.MeshStandardMaterial({ color: 0x444444 });
        const gun = new THREE.Mesh(gunGeo, gunMat);
        camera.add(gun);
        gun.position.set(0.3, -0.2, -0.5);
        scene.add(camera);
        
        // Управление на телефоне
        let touchMove = { x: 0, y: 0 };
        let touchLook = { x: 0, y: 0 };
        let activeMove = false, activeLook = false;
        
        const moveZone = document.createElement('div');
        moveZone.className = 'joystick-area';
        const lookZone = document.createElement('div');
        lookZone.className = 'look-area';
        document.body.appendChild(moveZone);
        document.body.appendChild(lookZone);
        
        moveZone.addEventListener('touchstart', (e) => { e.preventDefault(); activeMove = true; });
        moveZone.addEventListener('touchend', () => { activeMove = false; moveForward = moveBack = moveLeft = moveRight = false; });
        moveZone.addEventListener('touchmove', (e) => {
            e.preventDefault();
            if(!activeMove) return;
            const touch = e.touches[0];
            const rect = moveZone.getBoundingClientRect();
            let dx = (touch.clientX - rect.left - rect.width/2) / (rect.width/2);
            let dy = (touch.clientY - rect.top - rect.height/2) / (rect.height/2);
            dx = Math.min(1, Math.max(-1, dx));
            dy = Math.min(1, Math.max(-1, dy));
            moveForward = dy < -0.2;
            moveBack = dy > 0.2;
            moveLeft = dx < -0.2;
            moveRight = dx > 0.2;
        });
        
        lookZone.addEventListener('touchstart', (e) => { e.preventDefault(); activeLook = true; });
        lookZone.addEventListener('touchend', () => { activeLook = false; });
        lookZone.addEventListener('touchmove', (e) => {
            e.preventDefault();
            if(!activeLook) return;
            const touch = e.touches[0];
            const rect = lookZone.getBoundingClientRect();
            let dx = (touch.clientX - rect.left - rect.width/2) / (rect.width/2);
            let dy = (touch.clientY - rect.top - rect.height/2) / (rect.height/2);
            yaw += dx * 0.05;
            pitch += dy * 0.05;
            pitch = Math.min(Math.PI/2.2, Math.max(-Math.PI/2.2, pitch));
        });
        
        // Кнопки
        document.getElementById('shootBtn').addEventListener('click', () => shoot());
        document.getElementById('reloadBtn').addEventListener('click', () => reloadWeapon());
        document.getElementById('bombBtn').addEventListener('click', () => interactBomb());
        
        function shoot() {
            if(!gameActive) return;
            if(reloading) return;
            if(ammo <= 0) return;
            const now = performance.now() / 1000;
            if(now - lastShootTime < shootCooldown) return;
            ammo--;
            lastShootTime = now;
            updateUI();
            // Raycast
            const raycaster = new THREE.Raycaster();
            raycaster.setFromCamera(new THREE.Vector2(0,0), camera);
            const intersects = raycaster.intersectObjects(enemies.map(e => e.mesh));
            if(intersects.length > 0) {
                const hitEnemy = enemies.find(e => e.mesh === intersects[0].object);
                if(hitEnemy) {
                    hitEnemy.health -= operator.damage;
                    if(hitEnemy.health <= 0) {
                        scene.remove(hitEnemy.mesh);
                        enemies = enemies.filter(e => e !== hitEnemy);
                        crystals += 5;
                        updateUI();
                        showMessage("+5 кристаллов за убийство", 1000);
                        // Спавн нового врага через 5 сек
                        setTimeout(() => {
                            if(gameActive && enemies.length < 4) {
                                const angle = Math.random() * Math.PI * 2;
                                const r = 12;
                                const x = Math.cos(angle) * r;
                                const z = Math.sin(angle) * r;
                                enemies.push(createEnemy(x, z));
                            }
                        }, 5000);
                    }
                }
            }
            // Эффект выстрела
            gun.position.z = -0.4;
            setTimeout(() => { if(gun) gun.position.z = -0.5; }, 100);
        }
        
        function reloadWeapon() {
            if(reloading) return;
            if(ammo === maxAmmo) return;
            reloading = true;
            showMessage("Перезарядка...", 1500);
            setTimeout(() => {
                ammo = maxAmmo;
                reloading = false;
                updateUI();
            }, 1500);
        }
        
        function interactBomb() {
            if(!gameActive) return;
            const distToBomb = Math.hypot(camera.position.x, camera.position.z);
            if(distToBomb > 2.5) {
                showMessage("Подойдите ближе к бомбе (жёлтый круг)", 1000);
                return;
            }
            if(!bombArmed) {
                // Установка бомбы
                let time = 3000 / operator.bombSpeed;
                showMessage("Установка бомбы...", time);
                setTimeout(() => {
                    if(!bombArmed && gameActive && Math.hypot(camera.position.x, camera.position.z) < 3) {
                        bombArmed = true;
                        bombGlow.intensity = 1.5;
                        document.getElementById('bomb-status').innerHTML = "💣 Бомба: УСТАНОВЛЕНА! 10 сек до взрыва";
                        bombTimer = setTimeout(() => {
                            if(bombArmed && gameActive) {
                                showMessage("ВЗРЫВ! ПОБЕДА! +50 кристаллов", 3000);
                                crystals += 50;
                                updateUI();
                                resetRound(true);
                            }
                        }, 10000);
                        showMessage("Бомба установлена!", 1500);
                    }
                }, time);
            } else {
                // Обезвреживание
                showMessage("Обезвреживание бомбы... 5 сек", 5000);
                setTimeout(() => {
                    if(bombArmed && gameActive && Math.hypot(camera.position.x, camera.position.z) < 3) {
                        clearTimeout(bombTimer);
                        bombArmed = false;
                        bombGlow.intensity = 0.5;
                        document.getElementById('bomb-status').innerHTML = "💣 Бомба: ОБЕЗВРЕЖЕНА";
                        showMessage("Вы обезвредили бомбу! Победа защитников! -10 кристаллов", 2000);
                        crystals = Math.max(0, crystals - 10);
                        updateUI();
                        resetRound(false);
                    }
                }, 5000);
            }
        }
        
        function resetRound(victory) {
            gameActive = false;
            setTimeout(() => {
                // Сброс позиции
                camera.position.set(0, 1.6, 5);
                yaw = -Math.PI/2;
                pitch = 0;
                bombArmed = false;
                bombGlow.intensity = 0.5;
                if(bombTimer) clearTimeout(bombTimer);
                document.getElementById('bomb-status').innerHTML = "💣 Бомба: НЕ ЗАЛОЖЕНА";
                // Воскрешаем врагов
                enemies.forEach(e => scene.remove(e.mesh));
                enemies = [];
                enemies.push(createEnemy(-6, -5));
                enemies.push(createEnemy(5, 6));
                enemies.push(createEnemy(-3, 7));
                enemies.push(createEnemy(4, -6));
                operator.health = operator.maxHealth;
                ammo = maxAmmo;
                updateUI();
                gameActive = true;
                showMessage("Новый раунд!", 1500);
            }, 3000);
        }
        
        function updateUI() {
            document.getElementById('health').innerText = operator.health;
            document.getElementById('crystals').innerText = crystals;
        }
        
        function showMessage(msg, duration) {
            const msgDiv = document.getElementById('message');
            msgDiv.innerText = msg;
            setTimeout(() => { if(msgDiv.innerText === msg) msgDiv.innerText = ""; }, duration);
        }
        
        // Выбор оперативника
        document.querySelectorAll('.op-btn').forEach(btn => {
            btn.addEventListener('click', (e) => {
                const type = btn.dataset.op;
                if(type === 'assault') {
                    operator = { type: 'assault', maxHealth: 100, health: 100, damage: 25, bombSpeed: 1.0, speed: 5 };
                } else if(type === 'sapper') {
                    operator = { type: 'sapper', maxHealth: 80, health: 80, damage: 15, bombSpeed: 1.25, speed: 6 };
                } else if(type === 'scout') {
                    operator = { type: 'scout', maxHealth: 60, health: 60, damage: 40, bombSpeed: 0.8, speed: 7 };
                }
                moveSpeed = operator.speed;
                updateUI();
                document.getElementById('operator-select').style.display = 'none';
                gameActive = true;
            });
        });
        
        // Движение и коллизии
        function updateMovement(deltaTime) {
            let actualSpeed = moveSpeed * deltaTime;
            let move = new THREE.Vector3(0,0,0);
            if(moveForward) move.z -= 1;
            if(moveBack) move.z += 1;
            if(moveLeft) move.x -= 1;
            if(moveRight) move.x += 1;
            move.normalize();
            move.applyQuaternion(camera.quaternion);
            move.y = 0;
            let newX = camera.position.x + move.x * actualSpeed;
            let newZ = camera.position.z + move.z * actualSpeed;
            // Простая коллизия с ящиками и стенами
            if(Math.abs(newX) < 18 && Math.abs(newZ) < 18) {
                camera.position.x = newX;
                camera.position.z = newZ;
            }
        }
        
        // ИИ врагов
        function updateEnemies(deltaTime) {
            enemies.forEach(enemy => {
                if(!enemy.mesh.parent) return;
                const dx = camera.position.x - enemy.mesh.position.x;
                const dz = camera.position.z - enemy.mesh.position.z;
                const dist = Math.hypot(dx, dz);
                if(dist < 1.5) {
                    // Урон игроку
                    const now = performance.now() / 1000;
                    if(!enemy.lastShot || now - enemy.lastShot > 1.0) {
                        operator.health -= 10;
                        enemy.lastShot = now;
                        updateUI();
                        if(operator.health <= 0) {
                            showMessage("ВЫ ПОГИБЛИ! ПОРАЖЕНИЕ", 2000);
                            gameActive = false;
                            setTimeout(() => resetRound(false), 3000);
                        }
                    }
                } else {
                    // Движение к бомбе или к игроку
                    let targetX = bombArmed ? 0 : camera.position.x;
                    let targetZ = bombArmed ? 0 : camera.position.z;
                    let moveX = targetX - enemy.mesh.position.x;
                    let moveZ = targetZ - enemy.mesh.position.z;
                    let len = Math.hypot(moveX, moveZ);
                    if(len > 0.2) {
                        moveX /= len;
                        moveZ /= len;
                        enemy.mesh.position.x += moveX * 2.5 * deltaTime;
                        enemy.mesh.position.z += moveZ * 2.5 * deltaTime;
                        enemy.mesh.position.x = Math.min(17, Math.max(-17, enemy.mesh.position.x));
                        enemy.mesh.position.z = Math.min(17, Math.max(-17, enemy.mesh.position.z));
                    }
                }
            });
        }
        
        // Анимация
        let lastTime = performance.now();
        function animate() {
            const now = performance.now();
            let delta = Math.min(0.033, (now - lastTime) / 1000);
            lastTime = now;
            if(gameActive) {
                updateMovement(delta);
                updateEnemies(delta);
                // Камера
                camera.rotation.order = 'YXZ';
                camera.rotation.y = yaw;
                camera.rotation.x = pitch;
            }
            renderer.render(scene, camera);
            requestAnimationFrame(animate);
        }
        
        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });
        
        animate();
        updateUI();
        showMessage("Выберите оперативника и начните игру!", 3000);
    </script>
</body>
</html>
☐ 
