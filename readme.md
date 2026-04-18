# 🕹️ Dragon Boy - 2D Action Game Framework

A robust 2D Action/Platformer project built with the **Unity Engine**. This project serves as a comprehensive framework for character animations, state-driven gameplay, and enemy AI systems in a classic 2D side-scrolling environment.

[](https://unity.com/)
[](https://docs.microsoft.com/en-us/dotnet/csharp/)
[](https://github.com/)

-----

## 📌 Overview

**Dragon Boy** is designed with a heavy focus on the **Asset Pipeline** and **Animation State Machines**. It features a multi-tiered enemy system and a versatile player controller. This project is ideal for developers looking to understand complex 2D animation transitions and asset organization within Unity.

-----

## 🎮 Core Features

### 🧍‍♂️ Player Controller (The Hero)

A feature-rich character with a diverse move set:

  * **Movement**: Idle, Walk, and Jump.
  * **Combat**: Standard Attack, Jump Attack, and Block.
  * **Agility**: Dash mechanics for fast-paced combat.
  * **Special Skills**: Fireball (Projectiles), Explosion (AoE), and Hide (Stealth).

### 👾 Enemy System

Enemies are categorized by level and combat type:

  * **Melee (Zombie)**: Close-quarters combat AI.
  * **Range (Alien)**: Projectile-based distance combat.
  * **Level 3 & 4 Entities**: Advanced enemies with unique behavior patterns.

### 🎞️ Animation System

  * **Animator Controllers**: Custom State Machines for every entity.
  * **Rich States**: Includes `Idle`, `Walk`, `Attack`, `Hurt`, and `Die`.
  * **Smooth Transitions**: Optimized parameters for fluid movement-to-combat switching.

### 💰 Reward & UI System

  * **Loot System**: Animated currency (Bronze, Silver, and Gold coins).
  * **Custom Typography**: Integrated with unique fonts like `iCiel Altus` and `KOMT`.
  * **Visual FX**: High-quality sprites for skills and environmental feedback.

-----

## 📂 Project Structure

```text
DB-2201-10072018/
│
├── Assets/
│   ├── Animations/
│   │   ├── Level3/         # Melee & Range behaviors
│   │   ├── Level4/         # Advanced AI animations
│   │   └── Money/          # Reward/Collectibles animations
│   │
│   ├── Image/
│   │   ├── Character/      # Player sprite sheets (Attack, Walk, Jump, Skills)
│   │   ├── CharacterDragon/# Specialized assets
│   │   └── ...
│   │
│   ├── Fonts/              # UI Custom Fonts (Altus, KOMT)
│   └── ...
│
└── (Unity Project Settings & Meta Files)
```

-----

## ⚙️ Requirements

  * **Unity Editor**: Version 2018.x or newer recommended.
  * **OS**: Windows 10/11 or macOS.
  * **RAM**: 4GB Minimum (8GB Recommended).

-----

## 🚀 Getting Started

1.  **Clone/Extract**: Download the project files and extract the `.rar` archive.
2.  **Open Unity Hub**: Click the **"Open"** button.
3.  **Select Directory**: Navigate to the folder `DB-2201-10072018` and select it.
4.  **Import**: Allow Unity to import and serialize the assets (this may take a few minutes).
5.  **Play**: Open the main scene and press the **Play (▶️)** button in the editor.

-----

## 🧩 Tech Stack

  * **Engine**: Unity (C\# Scripting).
  * **Animation**: Sprite-based Frame Animation / Unity Animator.
  * **Graphics**: 2D Sprite Mapping and UI Canvas.

-----

## 🛠️ Roadmap & Future Improvements

  - [ ] **Combat Mechanics**: Implement a dynamic HP/Damage system.
  - [ ] **AI Enhancement**: Add advanced pathfinding for Level 4 enemies.
  - [ ] **Audio Integration**: Add SFX for combat and background music (BGM).
  - [ ] **Full HUD**: Develop a complete user interface (Health bars, Skill cooldowns, Menus).

-----

## 👨‍💻 Author

**Phat** *Developed for educational and research purposes in 2D Game Design.*

-----

*If you find this framework useful for your Unity learning journey, feel free to give it a ⭐\!*