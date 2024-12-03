@author Junhui Fu
```mermaid
sequenceDiagram
    participant SimulateGames
    participant Gomoku
    participant MCTS

    SimulateGames->>Gomoku: Initialize the game board (15x15)
    loop Each game
        SimulateGames->>Gomoku: Check game status
        Gomoku-->>SimulateGames: Return game status (-1: Not finished)

        alt Black player's move
            SimulateGames->>Gomoku: Randomly select a valid position
            Gomoku-->>SimulateGames: Update the board
            SimulateGames->>Gomoku: Display the board
        end

        alt White player's move
            SimulateGames->>MCTS: Run Monte Carlo Tree Search
            MCTS->>Gomoku: Initialize board state
            loop MCTS execution
                MCTS->>Gomoku: Get valid actions
                MCTS->>MCTS: Expand node and select action
                MCTS->>Gomoku: Simulate action
                MCTS->>MCTS: Calculate reward and backpropagate
            end
            MCTS-->>SimulateGames: Return best action
            SimulateGames->>Gomoku: Execute white player's move
            Gomoku-->>SimulateGames: Update the board
            SimulateGames->>Gomoku: Display the board
        end

        SimulateGames->>Gomoku: Check game status
        Gomoku-->>SimulateGames: Return game result
    end

    SimulateGames->>SimulateGames: Calculate win rates for white and black
