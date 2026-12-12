
# Pirate Intelligent Agent | Deep Q-Learning

### CS 370: Current/Emerging Trends in Computer Science
**Southern New Hampshire University | Computer Science Portfolio**

## Project Overview

How can an intelligent agent learn to solve a problem without being explicitly programmed with the correct solution?

This project explores that question through a reinforcement learning application in which a pirate agent must navigate an 8 × 8 maze to locate hidden treasure.

Using Python, TensorFlow/Keras, and deep Q-learning, I implemented a training algorithm that allows the agent to learn navigation strategies through experience. Rather than following a hardcoded route, the agent evaluates actions based on predicted future rewards and progressively improves its decision-making.

The project emphasizes not only the implementation of artificial intelligence but also the importance of experimentation, debugging, performance evaluation, and understanding the limitations of learned behavior.

## Results and Performance

The final training experiment successfully met the project's completion criteria.

| Metric | Result |
|---|---|
| Algorithm | Deep Q-Network (DQN) |
| Environment | 8 × 8 maze |
| Maximum training epochs | 1,000 |
| Completion epoch | 392 |
| Successful training episodes | 250 |
| Final rolling training win rate | 100% |
| Best rolling training win rate | 100% |
| Epsilon decay | 0.98 |
| Experience replay capacity | 1,000 |
| Training batch size | 32 |
| Training duration | 29.08 minutes |
| Final completion check | Passed |

The agent achieved a 100% rolling training win rate and passed the provided `completion_check()` evaluation, successfully reaching the treasure from all eligible starting positions tested in the maze.

These results demonstrate successful learning within the provided environment. They do not establish that the model would perform equally well in unfamiliar maze configurations.

## Technologies and Concepts

**Languages and Frameworks**
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Jupyter Notebook

**Machine Learning**
- Deep Q-Learning (DQN)
- Reinforcement Learning
- Neural Networks
- Epsilon-Greedy Action Selection
- Experience Replay
- Target Networks
- Bellman-Based Q-Value Updates
- Hyperparameter Tuning
- Model Training and Evaluation

## Implementation

### Provided Code and My Contributions

The project began with a starter Jupyter Notebook and two supporting Python modules:

- `TreasureMaze.py` provided the maze environment, movement rules, state transitions, and reward structure.
- `GameExperience.py` provided functionality for managing agent experiences and supporting the learning process.
- The starter notebook established the environment, supporting functions, and portions of the neural network implementation.

My primary responsibility was completing and refining the Q-training algorithm that enabled the pirate to learn an effective navigation strategy.

My implementation work included:

- Developing the training loop that manages interactions between the agent and maze environment.
- Implementing epsilon-greedy exploration and exploitation.
- Configuring experience replay for learning from previously observed transitions.
- Incorporating a separate target network and periodic weight synchronization.
- Updating neural network parameters through gradient-based optimization.
- Experimenting with exploration decay rates and training duration.
- Evaluating learning performance using rolling win rates and the provided completion check.
- Documenting the training process, results, limitations, and potential improvements.

### How the Agent Learns

The agent's learning process follows a repeated cycle:

1. **Observe:** Receive a representation of the current maze state.
2. **Select an action:** Explore an available movement or exploit the neural network's highest predicted Q-value.
3. **Interact:** Execute the movement within the maze.
4. **Receive feedback:** Obtain a reward or penalty based on the resulting state.
5. **Store experience:** Record the state, action, reward, next state, and terminal status.
6. **Learn:** Sample stored experiences and update the neural network's Q-value predictions.
7. **Repeat:** Continue training while gradually reducing the exploration rate.

The neural network estimates action values for four possible movements: left, up, right, and down.

Experience replay helps reduce dependence on consecutive observations, while the separate target network provides more stable targets during training.

### Experimentation and Debugging

One of the most valuable aspects of this project was discovering that a functioning training algorithm does not automatically produce an effective intelligent agent.

During development, I experimented with epsilon decay rates of 0.997, 0.97, and 0.98. Each configuration influenced how quickly the agent transitioned from exploring unfamiliar movements to exploiting learned action values.

An earlier experiment limited to 200 epochs achieved a final rolling win rate of 37.5% and failed the completion check.

Rather than assuming the algorithm was successful because the pirate occasionally reached the treasure, I examined the training behavior, refined the implementation, and conducted a longer experiment.

The final configuration retained an epsilon decay rate of 0.98 and allowed up to 1,000 epochs. The agent satisfied its completion criteria at epoch 392, demonstrating substantially more consistent performance.

This experience reinforced the importance of evaluating actual outcomes rather than relying exclusively on whether code executes without errors.

---

## Computer Science Reflection

### What Do Computer Scientists Do, and Why Does It Matter?

Computer scientists use computational thinking, mathematical reasoning, and software engineering principles to investigate problems and develop solutions. Their responsibilities extend beyond programming to include algorithm design, system architecture, testing, security, performance optimization, and evaluating the broader impact of technology.

This project demonstrated how computer science can transform a complex problem into a system that learns from experience. Instead of explicitly programming every possible route through the maze, I implemented an algorithm capable of developing its own navigation strategy through repeated interaction and feedback.

The significance of this approach extends beyond game development. Reinforcement learning and neural networks have applications in robotics, automation, resource optimization, and intelligent decision-support systems.

Computer science matters because the decisions made during development influence how technology functions, how reliably it performs, and how effectively it serves the people who depend on it.

### How Do I Approach a Problem as a Computer Scientist?

My approach begins with understanding the problem, defining the desired outcome, and identifying the constraints that influence a potential solution.

I then break the problem into smaller components, examine available tools and algorithms, and develop an implementation that can be tested and refined.

The pirate intelligent agent challenged me to apply this process in an environment where successful execution did not necessarily mean successful learning.

When my initial training experiments produced inconsistent results, I investigated the exploration strategy, examined the training implementation, and adjusted the experimental configuration. I used recorded performance metrics to evaluate whether those changes produced meaningful improvements.

This project strengthened my understanding of iterative development and evidence-based problem-solving.

It also reinforced an important principle: **A successful implementation must be evaluated against the problem it was designed to solve, not simply whether the program runs.**

### What Are My Ethical Responsibilities to the End User and the Organization?

As a computer scientist, I have a responsibility to develop technology that is secure, reliable, transparent, and respectful of the people who use it.

This includes protecting sensitive information, recognizing potential biases, communicating limitations, and avoiding unsupported claims about a system's capabilities.

Artificial intelligence introduces additional challenges because models can develop behavior that is difficult to predict or explain. Developers must carefully consider how training conditions, reward structures, and evaluation methods influence system behavior.

My work on this project highlighted the distinction between strong training performance and broader reliability. Although the pirate agent successfully navigated the provided maze, its ability to perform in unfamiliar environments has not been established.

Presenting these results accurately is part of responsible software development.

I also believe ethical responsibility involves recognizing when automation is appropriate and when human oversight remains necessary. Technology should support people and improve their ability to make informed decisions rather than introduce unnecessary risks or remove meaningful human control.

These principles are especially important when developing applications that involve personal information, automated recommendations, or decisions that may affect users' daily lives.

---

## Future Improvements

Although the agent met the project's objectives, additional experimentation could strengthen its reliability and efficiency.

Potential improvements include:

- **Generalization testing:** Evaluate the trained agent across different maze layouts and obstacle configurations.
- **Action masking:** Investigate restricting exploitation to valid movements.
- **Hyperparameter optimization:** Compare alternative exploration schedules, replay buffer sizes, and target network update frequencies.
- **Training efficiency:** Measure the computational cost of different training configurations.
- **Performance analysis:** Compare results across multiple independent training runs to evaluate consistency.

These improvements would help determine whether the learned navigation strategy can transfer beyond the original environment.

## Repository Contents


## Repository Contents

| File | Description |
|---|---|
| `TreasureHuntGame_DeannaTalton.ipynb` | Completed Jupyter Notebook containing the deep Q-learning implementation, training experiments, and evaluation results |
| `TreasureHuntGame_DeannaTalton.html` | Exported HTML version of the notebook, including code, documentation, and successful training results |
| `README.md` | Project overview, technical documentation, performance metrics, and computer science reflection |

The project also uses the course-provided `TreasureMaze.py` and `GameExperience.py` modules, which support the maze environment and experience replay functionality.


## Key Takeaway

The most important lesson I gained from this project was that developing intelligent systems requires more than selecting an algorithm and executing a training process.

Effective machine learning development involves understanding how an algorithm learns, recognizing when its performance is inadequate, investigating possible causes, and validating whether improvements actually solve the intended problem.

By combining reinforcement learning, neural networks, experimentation, and evaluation, I gained practical experience developing and assessing an intelligent agent.

This project strengthened both my technical understanding of artificial intelligence and my approach to solving complex problems as a computer scientist.
