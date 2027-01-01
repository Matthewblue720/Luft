# Luft

![Luft](luft.jpg)

Luft draws the best moves as arrows on any chess board on your screen: in a browser, a video, a game or a program. It's free, it's one file, and it runs on your own computer.

**[Download Luft.exe](https://github.com/Matthewblue720/Luft/releases/latest/download/Luft.exe)** for Windows 10 and 11 (64-bit)

![Luft's menu](menu.png)

## Getting started

1. Open `Luft.exe`.
2. Windows may say it protected your PC, because Luft is new and not signed. Click **More info**, then **Run anyway**.
3. Click **Install**. Luft opens by itself, and from then on you find it like any other app: press the Windows key and type Luft. You can delete the file you downloaded.
4. Press **Start** and open a chess board.

## What it does

- Arrows for the best moves, a hint that only marks the piece to move, an evaluation bar and the best lines
- A grade for every move, right on the board: the best one, a mistake or a blunder
- Follows the whole game: a graph, every move with its grade, and how accurately both sides played. One click takes the game to a full review, and Luft can save every game it follows.
- Short reasons for the best move, the names of openings, and a voice that says the move out loud if you like
- Traps: a good move that a bot of this level will probably answer wrong. Tell Luft the bot's level, or let it work that out.
- Shows what the other side threatens, and doesn't go in circles with a bot that repeats its moves
- You choose how long it thinks, from half a second to a minute, and how strong its moves are, from 1400 to full strength
- You choose the colour, thickness and strength of the arrows, the colour of Luft, the size and place of the strip, and the keys that show and hide the strip and the arrows
- Shows moves for White, for Black, for both, or always for the side at the bottom of the board
- Reads pieces in all kinds of styles and colours, also with hats or decorations. If it doesn't know yours, show it the starting position once and it learns them.
- Its own chess board, to play bots, review games and train
- You choose if screenshots and screen sharing show the arrows
- Tells you when there's a new version and updates itself if you say yes, or without asking if you prefer that

![The page about the game you're playing](game.png)

![Choosing what the arrows look like](arrows.png)

## What it's for

Bots, lessons, videos and your own games. **Don't use it in games against other people.** That's cheating, chess sites ban accounts for it, and it isn't fair to the person on the other side.

## Good to know

- No account and no ads, and Luft sends nothing about you anywhere. It only asks this page for a newer version when it starts, and you can turn that off in the menu under Updates.
- To remove Luft, open **Installed apps** in Windows' settings (**Apps & features** on Windows 10) and choose **Uninstall** next to Luft. Your saved games and settings stay in `%LOCALAPPDATA%\Luft` unless you tick the box to delete them too.
- It needs Microsoft's WebView2, which comes with Windows 11 and most copies of Windows 10.
- Luft is free to use, but its code isn't public. Please share this page rather than the file, so everyone gets the newest version.

## Credits

The chess engine is [Stockfish](https://github.com/official-stockfish/Stockfish/tree/69c51ed57190ebea7076a33e1caa447cf8fcb9bf), the official build of 31 December 2026 (GPL-3.0). Luft carries the official download unchanged, source code included, and runs it as a program of its own. The opening names and game counts are in [openings.tsv](openings.tsv) (CC BY-SA 4.0). Everything else is in [Credits.txt](Credits.txt), and in Luft's menu under Credits.
