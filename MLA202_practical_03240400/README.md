This repository provides complete solutions for the MLA202 Practical Test, which consists of three main problems centered around reinforcement learning techniques. The practical test evaluates understanding and implementation of Q-Learning, Deep Q-Networks (DQN), and debugging/analysis of RL algorithms in different environments.

Overview of Problems

Problem 1: Q-Learning on GridWorld
The first problem focuses on implementing the Q-Learning algorithm to solve a 5×5 GridWorld environment that contains walls and obstacles. The task requires designing an agent that learns to navigate the grid efficiently to reach the goal state.

Techniques and Details:

Algorithm: Tabular Q-Learning (classic reinforcement learning method)

Action Selection: ε-greedy policy to balance exploration and exploitation.

Q-Table Update Rule:
Q(s,a)←Q(s,a)+α[r+γa′max​Q(s′,a′)−Q(s,a)]
Key Parameters: Learning rate (α), discount factor (γ), exploration rate (ε).

Outcome: The agent learns optimal actions through iterative Q-table updates, with training curves visualized in problem1_results.png.

Problem 2: CartPole Deep Q-Network (DQN)
The second problem involves implementing a Deep Q-Network to solve the classic CartPole control problem. Instead of using a tabular Q-function, this approach approximates Q-values using a neural network.

Techniques and Details:

Algorithm: Deep Q-Learning

Q-Value Prediction: Neural network predicts Q-values for all possible actions in a given state.

Stability Techniques:

Experience replay buffer for sampling uncorrelated transitions.

Target network to stabilize learning and reduce oscillations.

Action Selection: ε-greedy exploration policy.

Optimization: Adam optimizer with Mean Squared Error (MSE) loss for updating network weights.

Outcome: The trained agent learns to balance the pole, with the training performance plotted in problem2_results.png.

Problem 3: Debugging and Performance Comparison
The third problem focuses on analyzing and debugging Q-Learning implementations. It involves comparing a correct implementation with a faulty one to understand convergence behaviors and the effects of coding errors on learning performance.

Techniques and Details:

Compare the learning progress of correct vs. buggy Q-Learning implementations.

Examine metrics such as success rate, convergence speed, and cumulative rewards.

Visualize results using plots to highlight differences in performance (problem3_comparison.png).

Expected Outputs
The repository contains the following visual outputs to illustrate results for each problem:

problem1_results.png – Training curves and performance metrics for GridWorld Q-Learning.

problem2_results.png – Deep Q-Network training performance for CartPole.

problem3_comparison.png – Side-by-side comparison of correct vs. buggy Q-Learning implementations.

This practical test demonstrates the application of both tabular and deep reinforcement learning methods, along with analysis and debugging skills essential for understanding algorithm performance in different environments.