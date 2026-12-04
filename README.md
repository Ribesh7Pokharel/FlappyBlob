# FlappyBlob

My first Unity game, made to learn **Unity** and **C#**: a Flappy Bird-style game where you keep the blob in the air and fly through the gaps between pipes to score.

## What's in it

- Press **Space** to flap ([`birdscript.cs`](Assets/birdscript.cs))
- Pipes that spawn and scroll across the screen ([`PipeSpawner.cs`](Assets/PipeSpawner.cs), [`MovePipeScript.cs`](Assets/MovePipeScript.cs))
- A point for every gap you pass, a saved high score, and game over (with restart) when you hit a pipe ([`LogicScript.cs`](Assets/LogicScript.cs), [`PipeMiddleScript.cs`](Assets/PipeMiddleScript.cs))

## Run it

- **Play the built game:** a Windows build is in [`FlappyBlob/`](FlappyBlob): run `Learning.exe`.
- **Open the project:** add this folder in Unity Hub and open it with Unity **2022.3.20f1**, then open `Assets/Scenes/SampleScene.unity` and press Play.
