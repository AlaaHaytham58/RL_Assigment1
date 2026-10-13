Part 1: Warm-Up: Why Exploring Matters (15 pts)
Core Focus: Theoretical foundation of the exploration vs. exploitation trade-off.

What you do: Answer conceptual questions and probability calculations (e.g., the unfair coin experiment). It demonstrates mathematically why locking in too early based on limited data leads to permanent suboptimal decisions, and introduces cumulative regret as a benchmark for decision quality.




Part 2: Building a Bandit Agent (Greedy and $\epsilon$-Greedy) (28 pts)Core Focus: The core programmatic architecture for stationary multi-armed bandits.What you do: Write the foundational Python functions:argmax_random_ties: Selecting optimal arms while breaking ties randomly.epsilon_greedy_action: Balancing random exploration ($\epsilon$) with greedy exploitation ($1-\epsilon$).update_sample_average: Incrementally recalculating running mean estimates ($Q$-values) as $Q \leftarrow Q + \frac{1}{N}(R - Q)$.run_one_bandit: Running complete time-step simulations to plot performance curves.



Part 3: Optimistic Initial Values (10 pts)Core Focus: Driving exploration through initial belief bias rather than random noise.What you do: Initialize all arm estimates ($Q_0$) to artificially high values (e.g., $Q_0 = 5$) with $\epsilon = 0$. You implement update_constant_step using a fixed learning rate $\alpha$, and analyze the resulting "spike and dip" curve caused by systematic disappointment across untried arms.



Part 4: Upper Confidence Bound (UCB) (10 pts)Core Focus: "Optimism in the face of uncertainty" using statistical confidence intervals.What you do: Implement the UCB action-selection formula:$$A_t = \arg\max_a \left[ Q_t(a) + c \sqrt{\frac{\ln t}{N_t(a)}} \right]$$This adds an uncertainty bonus to rarely tested arms, prioritizing exploration based on actual information variance rather than pure random choice.


Part 5: When the World Changes (Non-Stationary Bandits) (10 pts)Core Focus: Evaluating agent adaptability when reward distributions drift or shift over time.What you do: Compare sample-average agents (which weigh all past history equally) against constant step-size ($\alpha$) agents. You demonstrate why sample-averaging fails in non-stationary settings and why constant step-size updates adapt faster by prioritizing recent rewards.


Part 6: Exploration with Delayed Effects (RiverSwim) (16 pts)Core Focus: Transitioning from single-state bandits to full Markov Decision Processes (MDPs).What you do: Implement Q-learning on the RiverSwim environment. You examine how exploration strategies scale when actions cause state transitions and rewards are delayed—requiring an agent to swim upstream through low immediate payoffs to reach a high delayed reward.Part 7: Reflection (6 pts)Core Focus: Theoretical synthesis and comparative analysis.What you do: Write concise reflection answers comparing all explored algorithms (Greedy, $\epsilon$-Greedy, Optimistic Initial Values, UCB, and Q-learning) across different environment dynamics (stationary, non-stationary, and multi-state).Part 8: Decaying $\epsilon$ (5 pts)Core Focus: Long-term optimization of the exploration-exploitation balance.What you do: Implement an exploration decay schedule where $\epsilon$ decreases over time (e.g., $\epsilon_t = \frac{\epsilon_0}{1 + k t}$). This allows heavy exploration early in training while systematically reducing wasteful random actions once arm estimates stabilize.

Part 7: Reflection (6 pts)Core Focus: Theoretical synthesis and comparative analysis.What you do: Write concise reflection answers comparing all explored algorithms (Greedy, $\epsilon$-Greedy, Optimistic Initial Values, UCB, and Q-learning) across different environment dynamics (stationary, non-stationary, and multi-state).Part 8: Decaying $\epsilon$ (5 pts)Core Focus: Long-term optimization of the exploration-exploitation balance.What you do: Implement an exploration decay schedule where $\epsilon$ decreases over time (e.g., $\epsilon_t = \frac{\epsilon_0}{1 + k t}$). This allows heavy exploration early in training while systematically reducing wasteful random actions once arm estimates stabilize.


Part 8: Decaying $\epsilon$ (5 pts)Core Focus: Long-term optimization of the exploration-exploitation balance.What you do: Implement an exploration decay schedule where $\epsilon$ decreases over time (e.g., $\epsilon_t = \frac{\epsilon_0}{1 + k t}$). This allows heavy exploration early in training while systematically reducing wasteful random actions once arm estimates stabilize.