// ==UserScript==
// @name         FireOPS-Geofs
// @namespace    http://tampermonkey.net/
// @version      O.1
// @description  Firefighting
// @author       Tokke_1111
// @match        https://www.geo-fs.com/geofs.php*
// @match        https://beta.geo-fs.com/geofs.php*
// @icon         https://www.google.com/s2/favicons?sz=64&domain=geo-fs.com
// @grant        none
// ==/UserScript==

(function() {
    if (typeof geofs === 'undefined' || typeof V3 === 'undefined') {
        console.error("❌ GeoFS engine not found!");
        return;
    }

    console.log("%c🚒 FIREFIGHTING SIMULATOR - ULTIMATE EDITION", "color: #ff4500; font-size: 20px; font-weight: bold;");
    console.log("%c🔥 B = Spawn Fire | 💧 Z = Drop Water | 🌊 C = Scoop Water | 📊 V = Toggle HUD | ❌ X = Clear", "color: cyan; font-size: 12px;");

    // ==========================================
    // GAME STATE
    // ==========================================
    const gameState = {
        waterLevel: 100,           // 0-100%
        maxWater: 100,
        waterPerDrop: 10,          // Usage per drop
        scoopRate: 2,              // % per second while scooping
        isScooping: false,
        score: 0,
        firesExtinguished: 0,
        hudVisible: true,
        lastWarningTime: 0,
        engineHeat: 0,             // overheat by fire
        maxHeat: 100
    };

    // ==========================================
    // TEXTURE GENERATION
    // ==========================================
    function createTexture(colors) {
        let c = document.createElement('canvas');
        c.width = 64; c.height = 64;
        let ctx = c.getContext('2d');
        let g = ctx.createRadialGradient(32,32,0,32,32,32);
        g.addColorStop(0, colors[0]);
        g.addColorStop(0.6, colors[1]);
        g.addColorStop(1, 'rgba(0,0,0,0)');
        ctx.fillStyle = g;
        ctx.beginPath();
        ctx.arc(32,32,32,0,Math.PI*2);
        ctx.fill();
        return c.toDataURL();
    }

    const fireTexSmall = createTexture(['rgba(255,255,0,1)', 'rgba(255,50,0,0.9)']);
    const fireTexLarge = createTexture(['rgba(255,200,0,1)', 'rgba(200,0,0,1)']);
    const waterTex = createTexture(['rgba(150,220,255,1)', 'rgba(0,80,200,0.9)']);

    let activeFires = [];
    let activeWaterBombs = [];

    // ==========================================
    // HUD SYSTEM
    // ==========================================
    const hud = document.createElement('div');
    hud.id = 'firefighting-hud';
    hud.style.cssText = `
        position: fixed;
        top: 20px;
        left: 20px;
        background: rgba(0,0,0,0.7);
        color: white;
        padding: 15px 20px;
        border-radius: 8px;
        font-family: 'Courier New', monospace;
        font-size: 14px;
        z-index: 9999;
        border: 2px solid #ff4500;
        box-shadow: 0 0 20px rgba(255,69,0,0.5);
        min-width: 250px;
        pointer-events: none;
    `;
    document.body.appendChild(hud);

    function updateHUD() {
        if (!gameState.hudVisible) {
            hud.style.display = 'none';
            return;
        }
        hud.style.display = 'block';

        // Water level color
        let waterColor = gameState.waterLevel > 50 ? '#00ff00' : 
                         gameState.waterLevel > 25 ? '#ffaa00' : '#ff0000';
        
        // Heat color
        let heatColor = gameState.engineHeat < 50 ? '#00aaff' : 
                        gameState.engineHeat < 80 ? '#ffaa00' : '#ff0000';

        hud.innerHTML = `
            <div style="color: #ff4500; font-weight: bold; font-size: 16px; margin-bottom: 10px; border-bottom: 1px solid #ff4500; padding-bottom: 5px;">
                🚒 FIREFIGHTING OPS
            </div>
            <div style="margin: 5px 0;">
                💧 <b>WATER:</b> 
                <span style="color: ${waterColor}; font-weight: bold;">${Math.round(gameState.waterLevel)}%</span>
                <div style="background: #333; height: 8px; border-radius: 4px; margin-top: 3px; overflow: hidden;">
                    <div style="background: ${waterColor}; height: 100%; width: ${gameState.waterLevel}%; transition: width 0.3s;"></div>
                </div>
            </div>
            <div style="margin: 5px 0;">
                🌡️ <b>ENGINE:</b> 
                <span style="color: ${heatColor}; font-weight: bold;">${Math.round(gameState.engineHeat)}°C</span>
                <div style="background: #333; height: 8px; border-radius: 4px; margin-top: 3px; overflow: hidden;">
                    <div style="background: ${heatColor}; height: 100%; width: ${gameState.engineHeat}%; transition: width 0.3s;"></div>
                </div>
            </div>
            <div style="margin: 5px 0;">
                🔥 <b>ACTIVE FIRES:</b> <span style="color: #ffaa00;">${activeFires.length}</span>
            </div>
            <div style="margin: 5px 0;">
                🏆 <b>SCORE:</b> <span style="color: #00ff00;">${gameState.score}</span>
            </div>
            <div style="margin: 5px 0;">
                ✅ <b>EXTINGUISHED:</b> <span style="color: #00ff00;">${gameState.firesExtinguished}</span>
            </div>
            ${gameState.isScooping ? '<div style="color: #00aaff; font-weight: bold; margin-top: 10px;">🌊 SCOOPING WATER...</div>' : ''}
            ${gameState.waterLevel < 25 ? '<div style="color: #ff0000; font-weight: bold; margin-top: 5px; animation: blink 0.5s infinite;">⚠️ LOW WATER!</div>' : ''}
            ${gameState.engineHeat > 80 ? '<div style="color: #ff0000; font-weight: bold; margin-top: 5px;">🔥 OVERHEATING!</div>' : ''}
        `;
    }

    // ==========================================
    // FIRE CLASS (with intensity & spreading)
    // ==========================================
    class GeoFSFire {
        constructor(lla, intensity = 50) {
            this.lla = lla;
            this.active = true;
            this.intensity = intensity; // 0-100
            this.maxIntensity = 100;
            this.age = 0;
            this.lastSpreadTime = 0;
            this.size = intensity > 70 ? 5.0 : 3.0;
            
            // Fire Billboard
            const tex = intensity > 70 ? fireTexLarge : fireTexSmall;
            this.billboard = new geofs.api.billboard(this.lla, tex, {
                scale: this.size,
                sizeInMeters: true,
                distanceDisplayCondition: new Cesium.DistanceDisplayCondition(0, 50000)
            });

            // Smoke Emitter (met wind effect)
            const windDir = weather ? weather.currentWindDirection : 0;
            const windRad = windDir * Math.PI / 180;
            const smokeDir = [Math.sin(windRad) * 5, Math.cos(windRad) * 5, 15];
            
            this.smoke = new geofs.fx.ParticleEmitter({
                location: this.lla,
                duration: 1e10,
                rate: intensity > 70 ? 0.6 : 0.3,
                life: 8000,
                startScale: 4,
                endScale: 8,
                startOpacity: 0.3,
                endOpacity: 0,
                texture: "darkSmoke",
                velocity: 15,
                direction: smokeDir
            });
        }

        update(dt) {
            if (!this.active) return;
            
            this.age += dt;
            
            // Fire spreading - every 30 seconds a change to expand
            if (this.age - this.lastSpreadTime > 30 && this.intensity > 60) {
                if (Math.random() < 0.3 && activeFires.length < 20) { // Max 20 fires
                    this.spread();
                    this.lastSpreadTime = this.age;
                }
            }
            
            // Slow growing
            if (this.intensity < this.maxIntensity) {
                this.intensity += dt * 0.5;
            }
        }

        spread() {
            // Spawn new fire within 50-150 meter
            const angle = Math.random() * Math.PI * 2;
            const distance = 50 + Math.random() * 100;
            const dx = Math.cos(angle) * distance;
            const dy = Math.sin(angle) * distance;
            
            const newLla = [...this.lla];
            const offset = xyz2lla([dx, dy, 0], this.lla);
            newLla[0] += offset[0];
            newLla[1] += offset[1];
            newLla[2] = geofs.api.getFastTerrainElevation(newLla);
            
            activeFires.push(new GeoFSFire(newLla, 30));
            console.log("%c🔥 Fire spread!", "color: orange;");
        }

        hit(damage) {
            this.intensity -= damage;
            if (this.intensity <= 0) {
                this.extinguish();
                return true;
            }
            return false;
        }

        extinguish() {
            if (!this.active) return;
            this.active = false;
            this.billboard.destroy();
            this.smoke.turnOff();
            
            // Steam explosion
            new geofs.fx.ParticleEmitter({
                location: this.lla,
                duration: 1500,
                rate: 8,
                life: 5000,
                startScale: 2,
                endScale: 6,
                startOpacity: 0.9,
                endOpacity: 0,
                texture: "whitesmoke",
                velocity: 20,
                direction: [0, 0, 1]
            });

            // Score calculation (big fire = more points)
            const points = Math.floor(this.intensity / 10) + 10;
            gameState.score += points;
            gameState.firesExtinguished++;
            
            console.log(`%c✅ Fire Extinguished! +${points} punten`, "color: lime; font-size: 16px; font-weight: bold;");
            setTimeout(() => { this.smoke.destroy(); }, 6000);
        }

        destroy() {
            if (this.billboard) this.billboard.destroy();
            if (this.smoke) this.smoke.destroy();
        }
    }

    // ==========================================
    // WATER BOMB CLASS
    // ==========================================
    class WaterBomb {
        constructor(lla) {
            this.lla = [...lla];
            this.active = true;
            this.vz = 0;
            this.billboard = new geofs.api.billboard(this.lla, waterTex, {
                scale: 0.15,
                sizeInMeters: true
            });
        }

        update(dt) {
            if (!this.active) return;
            
            this.vz -= 9.81 * dt;
            this.lla[2] += this.vz * dt;
            
            let groundAlt = geofs.api.getFastTerrainElevation([this.lla[0], this.lla[1], 0]);
            
            if (this.lla[2] <= groundAlt + 5) {
                this.hitGround();
            } else {
                this.billboard.setLocation(this.lla);
            }
        }

        hitGround() {
            this.active = false;
            this.billboard.destroy();
            
            new geofs.fx.ParticleEmitter({
                location: this.lla,
                duration: 1000,
                rate: 6,
                life: 2500,
                startScale: 0.1,
                endScale: 1,
                startOpacity: 1.0,
                endOpacity: 0,
                texture: "water",
                velocity: 5,
                direction: [0, 0, -1],
                falls: true
            });
        }

        destroy() {
            if (this.billboard) this.billboard.destroy();
        }
    }

    // ==========================================
    // SPAWN FUNCTIONS
    // ==========================================
    function spawnFireAhead() {
        let ac = geofs.aircraft.instance;
        if (!ac) return;
        
        let headingRad = ac.htr[0] * Math.PI / 180;
        let dist = 300;
        
        let dx = dist * Math.sin(headingRad);
        let dy = dist * Math.cos(headingRad);
        let localOffset = [dx, dy, 0];
        
        let llaOffset = xyz2lla(localOffset, ac.llaLocation);
        let targetLla = V3.add(ac.llaLocation, llaOffset);
        targetLla[2] = geofs.api.getFastTerrainElevation(targetLla);
        
        // Random intensity
        const intensity = 30 + Math.random() * 70;
        activeFires.push(new GeoFSFire(targetLla, intensity));
        console.log(`%c🔥 Fire started! (Intensity: ${Math.round(intensity)}%)`, "color: orange; font-weight: bold;");
    }

    function dropWaterBomb() {
        let ac = geofs.aircraft.instance;
        if (!ac) return;
        
        // Check water level
        if (gameState.waterLevel < gameState.waterPerDrop) {
            console.log("%c⚠️ Not enough water! Go scoopen by a lake", "color: red; font-weight: bold;");
            playWarning();
            return;
        }
        
        let dropLla = [...ac.llaLocation];
        dropLla[2] -= 10;
        
        // Drop meerdere bommen voor realistisch effect
        for (let i = 0; i < 5; i++) {
            const offset = [
                (Math.random() - 0.5) * 20,
                (Math.random() - 0.5) * 20,
                0
            ];
            const bombLla = V3.add(dropLla, xyz2lla(offset, dropLla));
            activeWaterBombs.push(new WaterBomb(bombLla));
        }
        
        gameState.waterLevel -= gameState.waterPerDrop;
        console.log(`%c💧 Water dropped! (${Math.round(gameState.waterLevel)}% over)`, "color: cyan;");
    }

    // ==========================================
    // SCOOTING (Water scooping)
    // ==========================================
    function checkScooping() {
        let ac = geofs.aircraft.instance;
        if (!ac) return;
        
        // Check if we fly low above water
        const altitude = ac.llaLocation[2];
        const groundAlt = geofs.api.getFastTerrainElevation(ac.llaLocation);
        const agl = altitude - groundAlt;
        
        // Detect water (via waterDetection API)
        const waterDepth = geofs.api.waterDetection ? 
            geofs.api.waterDetection.getWaterDepth(ac.llaLocation[0], ac.llaLocation[1]) : 0;
        
        const isOverWater = waterDepth > 0;
        const isLowAltitude = agl < 30 && agl > 5; // 5-30 meter hoogte
        
        if (isOverWater && isLowAltitude && gameState.waterLevel < gameState.maxWater) {
            if (!gameState.isScooping) {
                gameState.isScooping = true;
                console.log("%c🌊 SCOOPING WATER!", "color: #00aaff; font-weight: bold;");
                
                // Scooping particle effect
                new geofs.fx.ParticleEmitter({
                    location: ac.llaLocation,
                    duration: 2000,
                    rate: 3,
                    life: 1000,
                    startScale: 0.5,
                    endScale: 1,
                    startOpacity: 0.8,
                    endOpacity: 0,
                    texture: "water",
                    velocity: 10,
                    direction: [0, 0, 1],
                    falls: true
                });
            }
        } else {
            if (gameState.isScooping) {
                gameState.isScooping = false;
                console.log("%c🌊 Scooping stopped", "color: #00aaff;");
            }
        }
    }

    // ==========================================
    // ENGINE HEAT SYSTEM
    // ==========================================
    function updateEngineHeat(dt) {
        let ac = geofs.aircraft.instance;
        if (!ac) return;
        
        // Check distance tot closesed fire
        let minDist = Infinity;
        for (let fire of activeFires) {
            if (!fire.active) continue;
            const dist = geofs.utils.llaDistanceInMeters3D(ac.llaLocation, fire.lla);
            if (dist < minDist) minDist = dist;
        }
        
        // Heat opbouw als te dicht bij vuur
        if (minDist < 100) {
            const heatGain = (100 - minDist) / 10 * dt;
            gameState.engineHeat = Math.min(gameState.maxHeat, gameState.engineHeat + heatGain);
        } else {
            // Afkoelen
            gameState.engineHeat = Math.max(0, gameState.engineHeat - dt * 5);
        }
        
        // Warning by overheat
        if (gameState.engineHeat > 80) {
            const now = performance.now();
            if (now - gameState.lastWarningTime > 3000) {
                console.log("%c🔥 WAARSCHUWING: Motor oververhit! Ga weg van het vuur!", "color: red; font-weight: bold;");
                gameState.lastWarningTime = now;
            }
        }
    }

    // ==========================================
    // WARNING SOUNDS (via GeoFS audio)
    // ==========================================
    function playWarning() {
        try {
            if (audio && audio.impl && audio.impl.webAudio) {
                // Simpele beep via oscillator
                const ctx = audio.impl.webAudio.context;
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                osc.connect(gain);
                gain.connect(ctx.destination);
                osc.frequency.value = 800;
                gain.gain.setValueAtTime(0.3, ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.3);
                osc.start();
                osc.stop(ctx.currentTime + 0.3);
            }
        } catch(e) {}
    }

    // ==========================================
    // KEYBOARD CONTROLS
    // ==========================================
    document.addEventListener('keydown', function(e) {
        if (document.activeElement.matches('input, textarea')) return;
        
        let key = e.key.toLowerCase();
        if (key === 'b') spawnFireAhead();
        if (key === 'z') dropWaterBomb();
        if (key === 'v') {
            gameState.hudVisible = !gameState.hudVisible;
            console.log(`%c📊 HUD ${gameState.hudVisible ? 'AAN' : 'UIT'}`, "color: cyan;");
        }
        if (key === 'x') {
            activeFires.forEach(f => f.destroy());
            activeWaterBombs.forEach(w => w.destroy());
            activeFires = [];
            activeWaterBombs = [];
            gameState.score = 0;
            gameState.firesExtinguished = 0;
            console.log("%c🧹 Alles gereset!", "color: yellow; font-weight: bold;");
        }
    });

    // ==========================================
    // MAIN GAME LOOP
    // ==========================================
    let lastTime = performance.now();
    geofs.api.addFrameCallback(() => {
        let now = performance.now();
        let dt = (now - lastTime) / 1000;
        lastTime = now;
        if (dt > 0.1) dt = 0.1;

        // Update fires
        for (let fire of activeFires) {
            fire.update(dt);
        }

        // Update water bombs
        for (let bomb of activeWaterBombs) {
            bomb.update(dt);
        }

        // Scooping check
        checkScooping();
        
        // Apply scooping
        if (gameState.isScooping) {
            gameState.waterLevel = Math.min(gameState.maxWater, 
                gameState.waterLevel + gameState.scoopRate * dt * 10);
        }

        // Engine heat
        updateEngineHeat(dt);

        // Collision detection (water vs fire)
        for (let bomb of activeWaterBombs) {
            if (!bomb.active) continue;
            for (let fire of activeFires) {
                if (!fire.active) continue;
                
                let dist = geofs.utils.llaDistanceInMeters3D(bomb.lla, fire.lla);
                
                if (dist < 30) {
                    const damage = 40; // Damage per water bomb
                    fire.hit(damage);
                    bomb.hitGround();
                }
            }
        }

        // Cleanup
        activeWaterBombs = activeWaterBombs.filter(b => b.active);
        activeFires = activeFires.filter(f => f.active);

        // Update HUD
        updateHUD();

    }, "firefightingSimulator");

    // Cleanup on unload
    window.addEventListener('beforeunload', () => {
        if (hud && hud.parentNode) hud.parentNode.removeChild(hud);
    });

    console.log("%c✅ FIREFIGHTING SIMULATOR GEACTIVEERD!", "color: lime; font-size: 16px; font-weight: bold; background: black; padding: 5px;");
    console.log("%c💡 TIP: Vlieg laag over een meer/rivier om water te scoopen!", "color: yellow;");

})();
