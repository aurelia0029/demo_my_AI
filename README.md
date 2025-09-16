# Othello AI Player

A C++ implementation of an Othello (Reversi) game AI using Alpha-Beta pruning algorithm.

## Overview

This project implements an intelligent Othello player that uses the Alpha-Beta pruning algorithm to find optimal moves. The AI analyzes game positions up to 10 levels deep and provides the best possible move for the current player.

## Files

- `player_my.cpp` - Main AI implementation
- `player_my2.cpp` - Alternative version
- `player_my3.cpp` - Third version
- `player_my` - Compiled executable (version 1)
- `player_my2` - Compiled executable (version 2)

## Algorithm Features

- **Alpha-Beta Pruning**: Minimax algorithm with alpha-beta pruning for efficient search
- **Search Depth**: 10-level deep search
- **Real-time Output**: Outputs current best move every 100ms during computation
- **Board Evaluation**: Evaluates positions based on disc count difference

## Input Format

The program reads from `input.txt` with the following format:

```
1
0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0
0 0 0 1 0 0 0 0
0 0 1 2 1 0 0 0
0 0 0 1 2 0 0 0
0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0
4
2 3
3 2
4 5
5 4
```

- Line 1: Current player (1=BLACK, 2=WHITE)
- Lines 2-9: 8x8 board state (0=EMPTY, 1=BLACK, 2=WHITE)
- Line 10: Number of valid moves available
- Following lines: Valid move coordinates (row col)

## Output Format

The program outputs to `output.txt`:
```
2 3
```
- Single line: Best move coordinates (row col)

## Compilation and Usage

### Compile:
```bash
g++ -o player_my player_my.cpp
```

### Run:
```bash
./player_my input.txt output.txt
```

## Game Rules

Othello is played on an 8x8 board with black and white discs:
- Players take turns placing discs
- Valid moves must flank opponent's discs
- Flanked discs are flipped to the current player's color
- Game ends when no valid moves remain
- Winner is determined by disc count

## AI Strategy

The AI uses:
1. **Minimax Algorithm**: Explores all possible future moves
2. **Alpha-Beta Pruning**: Eliminates unnecessary branches for efficiency
3. **Position Evaluation**: Calculates advantage based on disc difference
4. **Time Management**: Ensures output within time constraints

## Performance

- **Search Depth**: 10 levels
- **Time Limit**: Outputs every 100ms during computation
- **Memory Efficient**: Restores board state for each evaluation

## Example Game Position

The included example shows a mid-game position where BLACK has 4 valid moves available. The AI analyzes all possibilities and selects the optimal move at position (2,3).