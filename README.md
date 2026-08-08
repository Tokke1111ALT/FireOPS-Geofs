# 🚒 FireOPS-GeoFS Addon

> **Aerial Firefighting Add-on for GeoFS Flight Simulator**  
> *Pre-Alpha / Work in Progress*

Transform your **[GeoFS](https://www.geo-fs.com/)** flight simulation experience into an active firefighting operation! FireOPS adds dynamic forest fires, water bombing capabilities, water scooping mechanics over bodies of water, engine heat management, and a custom Heads-Up Display (HUD) to track your missions.

---

## ✨ Features

* **🔥 Dynamic Fires & Spreading:** Spawn fires with realistic smoke particles influenced by ambient wind. Unattended high-intensity fires can naturally spread to adjacent areas.
* **💧 Water Dropping & Particle Effects:** Drop water payloads over targets with simulated gravity physics and particle splash effects upon ground contact.
* **🌊 Water Scooping:** Fly low over lakes, rivers, or oceans (between 5m and 30m AGL) to automatically refill your aircraft's water tank.
* **🌡️ Engine Heat Management:** Flying too close to intense fires increases engine temperature—get out before your aircraft overheats!
* **📊 Custom Retro HUD:** Real-time monitoring of water capacity, engine temperature, active fire count, score, and extinguished fire count.
* **🏆 Scoring System:** Earn points based on the intensity of the fires you extinguish.

---

## 🎮 Controls

| Key | Action | Description |
| :---: | :--- | :--- |
| **`B`** | **Spawn Fire** | Spawns a new fire 300 meters ahead of your current flight path. |
| **`Z`** | **Drop Water** | Releases a water payload (uses 10% water per drop). |
| **`C`** | **Scoop Water** | Fly low over water to automatically start scooping (5m–30m altitude). |
| **`V`** | **Toggle HUD** | Show or hide the firefighting operational overlay. |
| **`X`** | **Clear All** | Resets active fires, water bombs, and clears current score/stats. |

---

## 🚀 How to Install & Run

### Option 1: Browser Developer Console (Quick Test)

1. Open **[GeoFS](https://www.geo-fs.com/)** in your browser and load into your aircraft.
2. Open the Developer Tools console:
   * **Windows/Linux:** `F12` or `Ctrl + Shift + J`
   * **Mac:** `Cmd + Option + J`
3. Copy the full script content from [`fireops.js`](./fireops.js).
4. Paste it into the console and press **Enter**.
5. You should see the console confirmation:  
   `✅ FIREFIGHTING SIMULATOR GEACTIVEERD!`

### Option 2: Tampermonkey / Userscript

1. Install a browser extension like **Tampermonkey** or **Violentmonkey**.
2. Create a new user script targeting `https://www.geo-fs.com/geofs.php*`.
3. Paste the contents of the addon script inside the execution block.
4. Save and reload GeoFS.

---

## ⚙️ Gameplay Mechanics

1. **Fire Intensity & Growth:** Fires start with random intensity (30% to 100%). Over time, intense fires grow larger and can trigger additional spot fires nearby.
2. **Water Bombs:** Each drop releases multiple water bomblets. Direct hits reduce fire intensity by 40 points per bomb.
3. **Engine Overheating:** Maintaining a distance of less than 100 meters from an active burn zone accumulates engine heat. Cool off by increasing distance.

---
## Progress and Future Ideas

- [ ] Better visuals. (Fire visuals finished not yet published
- [ ] Missions
- [ ] Forest burns
- [ ] Bambibucket
- [ ] Fire retardant powder

---

## ⚠️ Known Issues & Roadmap

* **Status:** Pre-Alpha (Work in Progress).
* **Planned Features:**
  * Multi-aircraft payload balancing (e.g., Canadair CL-415 vs. Helitanker configurations).
  * Automated fire spawning across custom terrain regions.
  * Wind direction integration affecting water drop drift.

---

## 📝 Credits & Acknowledgments
* Tokke_1111
* Developed for use with **GeoFS Flight Simulator**.
* Created with assistive AI tooling. Qwen AI

## Quick Note
If u want to collaborate don't hesitate to send me a message, all the help is welcome.

This is made with help of AI, Just to but the base form out in the open for others to enjoy and improve. The README.md also made with AI so could be some mistakes here.
