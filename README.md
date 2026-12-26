# Fighting Game (Unity)

> A 3D one-on-one fighting game inspired by Tekken, with character and stage selection.

Choose a fighter and a stage, then beat a randomly chosen AI opponent.

> A fan-made learning project. It is not affiliated with Bandai Namco, the owner of *Tekken*.

## Features

- Four attacks with cooldowns and hit effects
- Forward dodge
- AI opponent that attacks and dodges
- Character selection and three stages
- Health bars, result screen and pause menu

## Controls

| Action | Input |
| --- | --- |
| Move | WASD or arrow keys |
| Attacks | 1, 2, 3, 4 |
| Dodge forward | E |
| Pause | Esc |

## Files

- `Assets/Scripts/Fighting Controller/` - player fighter and camera
- `Assets/Scripts/Opponent/OpponentAI.cs` - opponent behaviour
- `Assets/Scripts/UI/PlayerSelection.cs`, `Assets/Scripts/UI/SelectStage.cs` - character and stage selection
- `Assets/Scripts/UI/OpponentManager.cs` - picks a random opponent
- `Assets/Scripts/UI/HealthBar.cs`, `Assets/Scripts/UI/ResultManager.cs`, `Assets/Scripts/UI/PauseMenu.cs`, `Assets/Scripts/UI/MainMenu.cs` - game UI
- `Assets/Scenes/` - MainMenu, SelectCharacter, SelectStage and three maps

## Getting started

```bash
git clone --depth 1 https://github.com/DURKESH-KUMAR/Tekken-8-Fighting-Game.git
cd Tekken-8-Fighting-Game
```

The repository is large (about 0.7 GB), so `--depth 1` skips the older history.

1. Install Unity **6000.3.18f1** through Unity Hub.
2. In Unity Hub choose **Add project from disk** and select the project folder.
3. Open `Assets/Scenes/MainMenu.unity` and press **Play**.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
