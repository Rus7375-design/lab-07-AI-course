# JUSTIFICATION: which route, and why

## 1. What was held identical
I wrote three functions: `bellman_backup`, `epsilon_greedy` and `q_update`. The shop, main code, scoring rules and tests were already provided.
`check_bellman_backup` passed all three tests. `check_q_learning` also passed. These tests check small examples, but they do not show if the method can learn a good policy in a full run.

All methods used the same shop, gamma = 0.95, the same scoring rule and the same 10 seeds from 0 to 9. The score was calculated using `score_policy`, starting with 5 items in stock. This is shown in Part 1 and Part 3 of my notebook.
The number of days was different in Part 3. The sweep used 33,000 days, Q-learning used 100,000 days and value iteration used 0 days because it uses a model.
In Part 4c, I tried to use the same number of days for both methods. However, the sweep needs at least 2,200 days. Because of this, at budgets of 1,000 and 3,000 days, the sweep used more days than Q-learning.

## 2. Why each route behaves as it does
**Sweep.** The sweep only tests rules that order stock up to a fixed level S. When the fee is 0, the best policy has this form. It orders up to 4 when stock is 3 or less. The sweep found the best result with regret 0.0. This was with 10 seeds and 33,000 days.When the fee is 200, the best policy changes. It orders up to 6 when stock is 2 or less. The sweep cannot find this rule because it only tests fixed order levels. Its regret was 983.3 after both 30,000 and 100,000 days. More days do not help because the problem is the limited choice of rules.

**Value iteration.** Value iteration uses the Bellman backup to improve the value of each state. It repeats this process until it finds the best policy. In my test, it got regret 0.0 with a fee of 200. It used 24,882 backups and needed 0 days of experience. However, this method needs the model table P. It cannot work without it. The Bellman operator reduces the distance to the optimal values ​​by a factor of γ with each sweep (γ = 0.95), and therefore V converges to the optimum.

**Q-learning.** Q-learning learns from daily experience and does not need a model. It makes one update each day. More days usually help, but the results can change because of random updates, learning speed and epsilon.With a fee of 200, the average regret was 641.8 after 1,000 days and 46.2 after 30,000 days. After 100,000 days, it was 86.2. This result was not better than after 30,000 days, but the difference is small compared to the differences between seeds. Q-learning also needs many days to learn well, so it may not be a good choice when each day is expensive. Each update uses a single random sample for the day, which makes the result noisy; however, with a decreasing step size α, the estimates converge in the limit to the optimal Q values.

## 3. What was measured
Shop: lecture shop (fee 0) and fee K = 200 tenge. Ten seeds. Q-learning: alpha 0.5, half-life 50, ε = 0.2 (defaults), 100,000 days unless stated. Score: exact expected discounted return, γ = 0.95.

I chose K = 200 because in Part 4a the best order-up-to rule loses 983.3 tenge (optimum 6,065.5), which is clear, and the shop still makes a profit. K = 50 gave regret 54.3, which is too small to see. K = 400 gave a score of only 4,568.7.

Fee 200, 10 seeds, 100,000 days:
| Route | Mean regret | sd | Env steps |
|---|---|---|---|
| Sweep | 983.3 | 0.0 | 33,000 |
| Value iteration | 0.0 | 0.0 | 0 |
| Q-learning | 86.2 | 108.2 (max regret 373.9) | 100,000 |

Q-learning regret by budget (fee 200): 641.8 (1,000 days), 351.4 (3,000), 204.6 (10,000), 46.2 (30,000), 86.2 (100,000). The sweep: 1,004.2 up to 10,000 days, then 983.3.

I compare regret, not score, because with a fee scores can be low and a percentage of a small number is not clear. I use the same seeds so that the routes face the same randomness and only the route differs.

## 4. The choice, and what would reverse it
If the manager knows the transition table, I recommend value iteration. It finds the best result without needing any experience days. It takes only 0.01 seconds per run. The sweep loses 983.3 tenge when the fee is 200.
If the manager does not know the table and only has real shop experience, I recommend Q-learning. After 30,000 days, its average regret was 46.2, which is much better than the sweep.
However, real shop days take time. 100,000 days is about 274 years, and even 1,000 days is almost 3 years. With only 1,000 days, Q-learning has a regret of 641.8. This is still better than the sweep, which has 1,004.2, but it is not close to the best result.
The choice can change in some situations. If there is no delivery fee, the sweep is already the best option and is also simpler. If the manager has very few days, learning methods may not find a good policy. If the model is wrong, value iteration will find the best result only for the wrong shop.

## 5. What this comparison cannot settle
I tested only one shop, two delivery fees, 10 seeds and one setting of alpha, half-life and epsilon. The regret of Q-learning was 46.2 after 30,000 days and 86.2 after 100,000 days. The difference is smaller than the standard deviation, so I cannot say which result is better. At fee 200, Q-learning is clearly better than the sweep. But other learning settings may give different results. In the future, I would test more seeds and try different alpha and epsilon values. This means my recommendation of Q-learning after 30,000 days is not fully certain. However, I am more confident that the sweep loses when the fee is 200.

## 6. Statement on AI Usage

In completing this assignment, I utilized the AI ​​model Claude (by Anthropic). My use of AI for this laboratory work was as follows: first, for clarifying the workflow, Claude helped me understand the sequence of steps. Next, regarding the implementation of functions, Claude suggested code for `bellman_backup`, `epsilon_greedy`, and `q_update`. I transferred this code into the notebook, executed it, and corrected an error: I had forgotten to remove the `raise NotImplementedError` lines. I verified the correctness of the code using the `check_bellman_backup` and `check_q_learning` functions. Furthermore, for drafting the text, Claude prepared initial versions of the DECOMPOSITION.md and JUSTIFICATION.md files; I reviewed and edited these, ensuring they aligned with the results of my own work. Finally, for the analysis of tables, Claude assisted me in interpreting the tables from parts 3, 4a, and 4c.
