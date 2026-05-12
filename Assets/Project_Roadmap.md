# 🛠️ DarkEden Spiritual Successor: Project Roadmap (2026)

## 📍 PHASE 1: Infrastructure & "Safety" (Tonight's Goal)
*Primary Goal: Establish a professional environment where no code is ever lost.*

- [ ] **GitHub & Unity Hub Integration**
    - [ ] Install/Update to **Unity Hub 3.17+** (Required for native GitHub support).
    - [ ] Authenticate GitHub account via Personal Access Token (PAT).
    - [ ] Create a new **Unity 6** project with "Source Control" enabled.
    - [ ] Verify `.gitignore` is present (to exclude the `/Library` folder).
    - [ ] Push initial "Empty Scene" to GitHub.
- [ ] **AI Assistant Onboarding**
    - [ ] Open Unity Editor -> Click **AI Button** in top toolbar.
    - [ ] Install **Unity AI Assistant** package.
    - [ ] Connect project to **Unity Cloud** (Requirement for Editor AI).

---

## 🏃 PHASE 2: The "Living Capsule" (Prototypes)
*Primary Goal: Move from cubes to something that feels like a character.*

- [ ] **Basic Locomotion**
    - [ ] Create a "Player" GameObject (Capsule/Placeholder).
    - [ ] **AI Task:** Prompt Unity AI Assistant: *"Write a 3rd-person character controller script with WASD movement and Spacebar jump."*
    - [ ] Attach `CharacterController` component and test movement.
- [ ] **The Mixamo Test**
    - [ ] Acquire a "Base Human" mesh (e.g., from **Quaternius CC0 packs**).
    - [ ] Upload to **Mixamo.com** for auto-rigging.
    - [ ] Download "Idle" and "Run" animations as **FBX for Unity**.
    - [ ] **Rig Setup:** Set Animation Type to **Humanoid** in the Unity Inspector.
    - [ ] Set up a basic `Animator Controller` to blend between Idle and Run.

---

## 🛡️ PHASE 3: The "Energy Shield" System (Armor Strategy)
*Primary Goal: Implement the "Easy Button" armor visual without modular mesh swapping.*

- [ ] **Visual Effects (VFX)**
    - [ ] Create a **Shader Graph** for a "Rim Lit" Energy Shield (Gritty 70s vibe).
    - [ ] Create a Sphere mesh that slightly overlaps the character body.
    - [ ] **AI Task:** Ask AI Studio: *"Create a script that changes the Color property of my Shield Material based on an integer 'ArmorLevel'."*
- [ ] **Logic & Stats**
    - [ ] Create a `PlayerStats.cs` script.
    - [ ] Implement "Energy Shield" logic (Shield absorbs 100% damage until it breaks).

---

## 🧛 PHASE 4: DarkEden Systems (Advanced)
*Primary Goal: Replicate the "Grind-Horror" and Asymmetric leveling mechanics.*

- [ ] **The "Mentor" Mechanic**
    - [ ] Define a `LevelScaling` script.
    - [ ] **Logic:** If Level Gap > 50, apply a "Dynamic Buff" to the lower-level player's defense.
- [ ] **Environment & Vibe**
    - [ ] Install **ProBuilder** for quick level geometry.
    - [ ] Set up **Post-Processing**: Add Heavy Film Grain, Bloom, and Vignette for that "Heavy Metal Comic" look.
- [ ] **Memory Management**
    - [ ] Initialize **Addressables System** (to load/unload large enemy assets or future armor sets on the fly).

---

## 📝 Documentation Stack
*Keep these files in the root folder of your GitHub repo for AI Context.*

* [ ] `World_Guide.md`: Tone, 1970s Horror references, Faction Lore.
* [ ] `Features.md`: Combat mechanics, Level scaling rules, Shield upgrade tiers.
* [ ] `Tasks.md`: Daily atomic goals (The "Right Now" list).