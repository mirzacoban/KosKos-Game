# KosKos

A 2.5D action platformer where the character runs on its own and you handle everything else: jumping, dashing, swinging and parrying.

**Status:** prototype with five levels.

## Features

- **Movement:** double jump, dash and a charged speed boost, with coyote time and jump buffering
- **Sword:** a hit in the air gives the dash back, and a parry sends bullets back at the enemy
- **Gadgets:** a grappling hook, a jet bag, and magnetic boots for running on ceilings and walls
- **Level pieces:** ziplines you have to balance on, slings with slow-motion aiming, launch pads and travel bubbles
- **Enemies:** shooters and patrol drones that aim where the player is about to be
- **Progression:** medals, collectibles, a costume shop and saved progress
- **Options:** English and Turkish text, key rebinding

## What I worked on

I was one of two programmers. I wrote most of the player controller and its abilities, the enemies, the level pieces, the menus, and the save and settings systems.

I also built a **level editor inside Unity**, so a designer can make a level without writing code. They pick a piece, place it in the scene, set the medal times and test the level from the same window. See the [LevelEditor](Assets/Scripts/Editor/LevelEditor) folder.

The rewind and dialogue systems are my teammate's work.

## Where to look first

- [PlayerMotor.cs](Assets/Scripts/Player/PlayerMotor.cs): the only script that drives the player's Rigidbody
- [HookAbility.cs](Assets/Scripts/Player/Abilities/HookAbility.cs): the grappling hook, including the swing and the pull
- [EnemyShooter.cs](Assets/Scripts/Enemies/EnemyShooter.cs): the aim, fire and cooldown loop
- [LevelEditorWindow.cs](Assets/Scripts/Editor/LevelEditor/LevelEditorWindow.cs): the level editor window

## Built with

Unity 6 (6000.3.15f1), C#, Input System, URP, DOTween

## Team

- Mirza Çoban: development
- Yunus Yalçınkaya: development, game design
- Hasan Melih Özçelik: 3D art
- Efe Civan: 3D art
- Azra Azatoğlu: 2D art, narrative design
- Egecan Çınar: direction, game design, narrative design
