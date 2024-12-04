@author Junhui Fu
```mermaid
sequenceDiagram
    participant Main
    participant SimulateGames
    participant Gomoku
    participant MCTS

    Main->>SimulateGames: Call simulate_games()
    loop For each game
        SimulateGames->>Gomoku: Initialize the game board
        SimulateGames->>Gomoku: Check winner
        Gomoku-->>SimulateGames: Return game state (-1 if not finished)

        alt Black player's move (random)
            SimulateGames->>Gomoku: Get valid actions
            SimulateGames->>Gomoku: Play move
        end

        alt White player's move (MCTS)
            SimulateGames->>MCTS: Initialize AOAP_MCTS_Gomoku
            MCTS->>Gomoku: Synchronize board state
            MCTS->>MCTS: Run MCTS algorithm
            loop MCTS Process
                MCTS->>Gomoku: Get valid actions
                MCTS->>MCTS: Expand node
                MCTS->>Gomoku: Simulate moves (default policy)
                MCTS->>MCTS: Backpropagate rewards
            end
            MCTS-->>SimulateGames: Return best action
            SimulateGames->>Gomoku: Play move
        end

        SimulateGames->>Gomoku: Check winner
        Gomoku-->>SimulateGames: Return game result
    end
    SimulateGames->>Main: Return final statistics

