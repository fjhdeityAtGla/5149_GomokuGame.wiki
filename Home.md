```mermaid
sequenceDiagram
    participant SimulateGames
    participant Gomoku
    participant MCTS

    SimulateGames->>Gomoku: 初始化游戏棋盘 (15x15)
    loop 每局游戏
        SimulateGames->>Gomoku: 检查胜负状态
        Gomoku-->>SimulateGames: 返回游戏状态 (-1 未结束)

        alt 黑棋操作
            SimulateGames->>Gomoku: 随机选择合法位置
            Gomoku-->>SimulateGames: 更新棋盘
            SimulateGames->>Gomoku: 显示棋盘
        end

        alt 白棋操作
            SimulateGames->>MCTS: 运行 Monte Carlo Tree Search
            MCTS->>Gomoku: 棋盘状态初始化
            loop MCTS 执行
                MCTS->>Gomoku: 获取合法动作
                MCTS->>MCTS: 扩展节点并选择动作
                MCTS->>Gomoku: 模拟动作
                MCTS->>MCTS: 计算奖励并回溯
            end
            MCTS-->>SimulateGames: 最优动作
            SimulateGames->>Gomoku: 执行白棋动作
            Gomoku-->>SimulateGames: 更新棋盘
            SimulateGames->>Gomoku: 显示棋盘
        end

        SimulateGames->>Gomoku: 检查胜负状态
        Gomoku-->>SimulateGames: 返回游戏结果
    end

    SimulateGames->>SimulateGames: 统计白棋、黑棋胜率
