# DSA Semester Project: Tic Tac Toe in 8086 Assembly

**Course:** Data Structure and Algorithms Lab (INIS-2201)
**Submitted to:** Huzaifa Maqbool

| Name | Roll No |
|---|---|
| Muhammad Rehan | INFT251103046 |
| Hadia Tabbasum | INFT251103038 |
| Sania Shahzad | INFT251103005 |

## About
A two-player console game. Players X and O choose boxes 1 to 9. The program rejects invalid moves, detects a win or a draw and offers a new game.

## Data Structure and Logic
- Byte array `BOARD` of 9 elements, accessed by indexed addressing (`BOARD[BX]`)
- Win check over 8 lines (3 rows, 3 columns, 2 diagonals)

## Folders
- `Source-Code/main.asm` program code
- `Documentation/Project-Documentation.pdf` project report
- `Screenshots/` program screenshots

## How to Run
1. Open `Source-Code/main.asm` in EMU8086.
2. Click **Emulate**, then **Run**.
3. Press 1-9 to place a mark. After a game press `Y` to play again.
