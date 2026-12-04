# Fuel Rush

An endless driving game in Unity and C#. Steer around traffic and barriers, collect fuel cans and try to beat your best distance before the tank runs dry.

[Play Fuel Rush: Endless Drive in your browser](https://play.unity.com/en/games/e6a2cc75-a9f7-4a47-91e0-637948b8457e/fuel-rush-endless-drive) · [Watch the gameplay demo](https://www.youtube.com/watch?v=ixDtFMfvOJI)

## How to play

Start a run from the main menu. Use the left and right arrow keys or A/D to steer. Avoid obstacles and collect fuel cans. The car slows and stutters when fuel is low. Running out of fuel ends the run.

## What I implemented

- [Endless road](Assets/Scripts/RoadMovement.cs) recycles road segments while the car advances through the level.
- [Spawning](Assets/Scripts/SpawnManager.cs) uses lanes and [object pools](Assets/Scripts/ObjectPool.cs) to reuse traffic, obstacles and pickups.
- [Fuel and difficulty](Assets/Scripts/GameManager.cs) track distance, adjust speed and apply a low-fuel penalty. [PlayerController](Assets/Scripts/PlayerController.cs) handles steering, collisions and refuelling.
- [SaveData](Assets/Scripts/SaveData.cs) preserves the distance record between sessions.

## Learning context

I built this as a personal project while studying Unity Learn’s Junior Programmer pathway. The repository includes Unity course assets alongside the driving, fuel, spawning and UI systems developed for this game.

## Open in Unity

Add the cloned repository root to Unity Hub using **Unity 6000.2.8f1**. Let Unity resolve the [packages](Packages/manifest.json), including URP 17.2.0 and Input System 1.14.2. Open [MainMenu](Assets/Scenes/MainMenu.unity) and enter Play Mode. The browser build uses Unity WebGL.

## Credits

The project includes Unity course content and third-party assets. The bundled [Roboto license](Assets/Course%20Library/Fonts/Roboto/LICENSE.txt) documents its terms.

[View a gameplay screenshot](https://github.com/ronaldoLS/rs-studio/blob/main/public/images/unity-vr/Fuel_Rush/img1_fuel_rush.jpg).
