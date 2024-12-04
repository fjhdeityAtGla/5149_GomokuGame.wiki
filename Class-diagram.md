@author Junhui Fu
```mermaid

classDiagram
    class Gomoku {
        +int board_size
        +int[][] board
        +int current_player
        +get_valid_actions() List<(int, int)>
        +play_move(action: (int, int)) void
        +check_winner() int
        +display() void
    }

    class AOAP_MCTS_Gomoku {
        +int n_rollouts
        +float epsilon
        +float prior_mean
        +float prior_variance
        +defaultdict tree
        +defaultdict children
        +expand_node(node: String) void
        +aoap_select(node: String) (int, int)
        +default_policy() int
        +backpropagate(search_path: List<String>, reward: int) void
        +tree_policy(node: String) (String, List<String>)
        +run() (int, int)
    }

    class SimulateGames {
        +simulate_games(n_games: int) void
    }

    SimulateGames --> Gomoku : Uses
    SimulateGames --> AOAP_MCTS_Gomoku : Uses
    AOAP_MCTS_Gomoku --> Gomoku : "Manages board"

