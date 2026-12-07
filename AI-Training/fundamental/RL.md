# 1. RL Revise

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/bf092a2b-2993-4ea0-b293-0b5e95e419cd" />

- **Agent**: hệ thống đưa ra quyết định và thực hiện hành động.
- **Environment**: môi trường mà Agent tương tác.
- **State (S)**: trạng thái hiện tại của môi trường.
- **Action (A)**: hành động Agent có thể thực hiện.
- **Reward (R)**: tín hiệu phản hồi thể hiện mức độ tốt hoặc xấu của kết quả.

### Policy: The Decision-Making Strategy
$$
\pi(a|s)=P(A_t=a|S_t=s)
$$

### Reward: Signal-Driven
$$
G_t = \sum_{k=0}^{T-t-1} \gamma^k r_{t+k+1}
$$

### Episode and Trajectory
- Một Episode là một lần tương tác từ điểm bắt đầu đến khi đạt trạng thái kết thúc (Không phải bài toán  RL nào cũng có trạng thái kết thúc).
- Một Trajectory là chuỗi trải nghiệm (Trajectory là dữ liệu quan trọng để Agent học hỏi từ kinh nghiệm).

### Modeling
- Using Markov Decision Process (MDP)
  - Markov Property:
  - State Value Function
  - Action Value Function
  - Bellman Equation

### Approaches
- Base on methods:
  - Value-Based Methods.
  - Policy-Based Methods.
  - Actor-Critic Methods.
- Base on environment
  - Model-Based
  - Model-Free   

# 2. RL in LLM

# 3. KGs are Implicit Reward Models: Path-Derived Signals Enable Compositional Reasoning
