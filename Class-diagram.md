@author Junhui Fu
```mermaid

classDiagram
    class Gomoku {
        +int board_size
        +int[][] board
        +int current_player
        +get_valid_actions() List<(int, int)>
        +play_move(action: (int, int)) void
        +undo_move(action: (int, int)) void
        +check_winner() int
        +display() void
    }

    class AOAP_MCTS_Gomoku {
        +int n_rollouts
        +int n0
        +float epsilon
        +float prior_mean
        +float prior_variance
        +Dict tree
        +Dict children
        +expand_node(node: String) void
        +aoap_select(node: String) (int, int)
        +default_policy() int
        +backpropagate(search_path: List<String>, reward: int) void
        +tree_policy(node: String) (String, List<String>)
        +run() (int, int)
    }

    SimulateGames --> Gomoku : Uses
    SimulateGames --> AOAP_MCTS_Gomoku : Uses
    AOAP_MCTS_Gomoku --> Gomoku : "Manipulates Board"
