# DECOMPOSITION: the task in named parts, before any code

The task is to find the best ordering rule for a shop using three methods. These methods are order-up-to sweep, value iteration and Q-learning. Then I compare them, change the delivery fee and choose the best method.

## 1. The subproblems

| # | Subproblem | What it does |
|---|-----------|--------------|
| P1 | Shop and scoring rule | Defines the shop and the rules for calculating results. |
| P2 | Order-up-to sweep | Tests different stock levels from 0 to 10 and chooses the best one. |
| P3 | Value iteration |Uses value iteration to find the best policy. |
| P4 | Q-learning | Uses Q-learning to learn the best actions from experience. |
| P5 | Comparison on the lecture shop | Compares all three methods using the same rules and 10 random seeds. |
| P6 | Change one condition | Changes the delivery fee and checks how the results change. |
| P7 | Budget of days | Compares Q-learning and the sweep with different numbers of days. |
| P8 | Record and justify | Saves the results in results.json and writes JUSTIFICATION.md. |

Completeness check: Every part of the README is included. Part 1 is P1 and P2. Part 2a is P3. Part 2b is P4. Part 3 is P5. Parts 4a and 4b are P6. Part 4c is P7. Part 5 is P8.

I kept P2, P3 and P4 separate because each method works differently. P2 uses a simulator, P3 uses a model and P4 learns from experience. P6 and P7 are also separate because one changes the delivery fee and the other changes the number of days.

## 2. Inputs, outputs and data flow

| Subproblem | Input | Output |
|-----------|-------|--------|
| P1 | ShopParams (capacity, price, unit cost, demand, order_fixed_cost); a policy `probs` of shape (states, actions); γ | score (float, tenge); also p_next (actions, states, states), reward (states, actions), mask (states, actions) |
| P2 | shop, γ, episodes (int), seed (int) | best level S, its policy, score, env_steps |
| P3 | p_next, reward, mask, γ | V (states,), policy (states, actions), score, backups, env_steps = 0 |
| P3 backup | p_next, reward, mask, v (states,), γ | q (states, actions) |
| P4 | shop, γ, number of days, seed, epsilon_greedy, q_update | Q table (states, actions), policy, score, env_steps, backups |
| P4 choice | q, state, ε, mask, rng | one legal order (int) |
| P4 update | q, state, action, reward, next_state, α, γ, mask | nothing (q changed in place) |
| P5 | shop, γ, days, seeds | table: mean score, regret, sd, min, max, env steps, backups, sec/run |
| P6 | list of fees; chosen fee K | table 4a; table of P5 at K |
| P7 | shop with fee K, budgets, seeds | table: regret of Q-learning and of the sweep for each budget |
| P8 | all tables above | results.json; JUSTIFICATION.md |

Data flow:
1. P1 gives the shop and the scoring rule to everything else.
2. P3 gets p_next, reward and mask from P1. Its policy is the optimum, so its score is the reference.
3. P2 and P4 get only the simulator from P1.
4. P5 scores the outputs of P2, P3 and P4 with the scoring rule of P1 and computes regret = optimum − score.
5. P6 changes the shop in P1 (fee K) and repeats steps 2-4.
6. P7 repeats P2 and P4 at fee K with equal days.
7. P8 collects the numbers from P5, P6 and P7.

Could someone implement one part from this text alone? Yes: the shapes and meaning of every input and output are written above. When something goes wrong:
- Value iteration does not settle: report it and do not use its policy as the optimum.
- A route returns an order that does not fit the shelf: the mask is applied (q = −inf for illegal orders), so illegal orders are never chosen.
- A check function fails (`check_bellman_backup`, `check_q_learning`): fix the function before running any comparison.

## 3. Constraints, assumptions and the reason for the split

Constraints:
- P2, P3 and P4 must be scored by the same rule (P1), with the same γ, on the same shop.
- Randomized routes (P2, P4) use the same ten seeds.
- P3 may use the model (P and R). P2 and P4 may not; they use only simulated days.
- Q-learning's update must always look ahead, because the shop has no end state (the 100-day cut is truncation, not termination).
- Every number in the write-up must come from my own notebook.

Assumptions:
- The shop is synthetic, and the simulator is the same as the model table. This matters for P3 and P6.
- γ = 0.95 and start stock 5 represent the manager's goal. This matters for P1 and P5.
- Ten seeds are enough to show the spread. This matters for P5 and P7.
- The default α, α half-life and ε of Q-learning are reasonable. This matters for P4 and P7.

Why this split: the routes are separated from each other, and the shop and the scoring are separated from the routes. Because of this, nothing but the route changes in the comparison.

Rejected alternative: three independent mini-projects, one per route, each with its own shop code and scoring. I rejected it because the routes could then be scored differently, and the comparison would not be fair. It would also repeat the same work three times.

The assumption that would hurt most: that the model table P is the true shop. If the real shop is different from the table, value iteration is optimal only for the wrong shop, and the comparison would favor it unfairly.
