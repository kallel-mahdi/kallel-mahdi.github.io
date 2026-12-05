---
layout: paper
title: "PPO+"
subtitle: Enhancing Proximal Policy Optimization
venue: RLC 2026
permalink: /papers/ppoplus/
img: assets/img/papers/ppoplus/card.png # card image on the projects page
importance: 2
category: work
description: >-
  PPO+ trains PPO's critic on replayed experience while the actor stays on-policy. A better critic gives a better
  policy gradient, and three grounded design choices replace five common PPO heuristics.

authors:
  - { name: Mahdi Kallel, url: /, me: true, affil: [1] }
  - { name: Jose-Luis Holgado-Alvarez, affil: [1] }
  - { name: Samuele Tosatto, affil: [2] }
  - { name: Carlo D'Eramo, affil: [1] }
affiliations:
  - Center for Artificial Intelligence and Data Science, University of Würzburg
  - University of Innsbruck

links:
  - { label: Paper, icon: fa-solid fa-file-pdf, url: "https://rlj.cs.umass.edu/2026/papers/Paper8.pdf" }
  - { label: RLJ, icon: fa-solid fa-book-open, url: "https://rlj.cs.umass.edu/2026/papers/Paper8.html" }
  - { label: Code, icon: fa-brands fa-github, url: "https://github.com/kallel-mahdi/PPO-Plus" }

hook: >-
  PPO has a reputation for being simple. That reputation deserves an asterisk. What actually limits PPO?

hero:
  src: papers/ppoplus/surrogate.gif
  caption: >-
    PPO does not see the true return (black). It follows a local surrogate built from the estimated advantage. With a
    good critic the surrogate points toward higher return; with a poor one it can point the other way. Clipping limits
    how far the policy moves, but it cannot repair a bad direction.

tldr: >-
  PPO's critic is trained on only a few on-policy rollouts, and **a data-starved critic distorts the policy
  gradient**. PPO+ trains the critic on previous rollouts too, while the actor update stays on-policy. With bounded
  actions and a maximum-entropy objective, it removes five common PPO heuristics, outperforms PPO on harder MuJoCo
  tasks, and leads every baseline, SAC included, on the high-dimensional DOG tasks. **Off-policy data can make a
  better on-policy algorithm.**

method:
  title: How it works
  intro: >-
    On paper, PPO is one clipped objective. A reliable implementation is not: it normalizes observations, rewards and
    advantages, schedules the learning rate and clips the value loss, and removing these choices can stop learning
    altogether. Lowering GAE's $$\lambda$$, which leans more on the critic, gives a more specific clue. PPO+ starts from
    there and asks whether the critic can be improved.
  steps:
    - title: A bad critic points PPO the wrong way
      text: >-
        PPO maximizes a surrogate built from the estimated advantage $$\widehat{A}_t$$. The surrogate can only be as
        useful as the advantage estimate inside it. PPO fits its critic on a few on-policy rollouts and reuses them for
        several epochs, so the critic may have too little varied data for the value function it must estimate.
      eq: >-
        L^{\text{CLIP}}(\theta) = \mathbb{E}\Big[\min\big(r_t(\theta)\,\widehat{A}_t,\ \mathrm{clip}(r_t, 1-\epsilon, 1+\epsilon)\,\widehat{A}_t\big)\Big]
    - title: Learn Q from previous rollouts
      text: >-
        The agent has already collected many previous rollouts, but they come from older policies. The state-value
        operator averages over an action of the current policy, so a stored transition needs an off-policy correction.
        The action-value operator conditions on the stored action and samples only the next action from the current
        policy, so the same transition gives a direct TD update for $$Q$$.
      eq: >-
        (\mathcal{T}^\pi Q)(s, a) = \mathbb{E}_{(r, s') \sim p(\cdot \mid s, a)}\Big[r + \gamma\, \mathbb{E}_{a' \sim \pi(\cdot \mid s')}\big[Q(s', a')\big]\Big]
      image: papers/ppoplus/v_vs_q_3.svg
    - title: Store the action that was executed
      text: >-
        PPO samples from an unbounded Gaussian, while the environment executes its clipped version, so the critic pairs
        the stored action with outcomes produced by a different one. Out-of-bounds actions grow during training. A
        tanh-squashed policy makes the stored and executed actions the same.
      eq: u \sim \mathcal{N}(\mu_\theta(s), \sigma_\theta(s)), \qquad a = \tanh(u)
      image: papers/ppoplus/clipped_gaussian.svg
      caption: Densities of a Gaussian, its clipped version and a tanh-squashed Gaussian.
    - title: On-policy actor, off-policy critic
      text: >-
        Fresh transitions join a replay buffer, and two independent $$Q$$ critics with LayerNorm train on the whole
        pool. Averaging $$Q$$ under the current policy gives a state value, and GAE proceeds as before. The actor stays
        on-policy; replay stays inside critic training.
      eq: \widehat{V}^\pi(s) = \mathbb{E}_{a \sim \pi(\cdot \mid s)}\big[Q_\phi(s, a)\big]
      image: papers/ppoplus/loop_3.svg
    - title: Maximum entropy
      text: >-
        Instead of PPO's implicit exploration, PPO+ uses a SAC-style maximum-entropy critic target, with the
        temperature $$\alpha$$ tuned automatically. The entropy bonus enters the advantage, and the actor is updated with
        the standard PPO objective.
      eq: >-
        A(s, a) = Q(s, a) - \alpha \log \pi(a \mid s) - \mathbb{E}_{a' \sim \pi(\cdot \mid s)}\big[Q(s, a') - \alpha \log \pi(a' \mid s)\big]

questions:
  title: Results
  intro: >-
    We compare PPO+ with PPO, TRPO and SAC on MuJoCo and on the high-dimensional DOG tasks of the DeepMind Control
    Suite. PPO(ours) shares PPO+'s configuration without its design choices, and all baselines are tuned.
  items:
    - title: Where does PPO become fragile?
      thumb: papers/ppoplus/thumb_sensitivity.png
      figures:
        - src: papers/ppoplus/sensitivity_95.svg
          wide: true
          caption: >-
            PPO with one implementation choice removed at a time, and with lower values of GAE's $$\lambda$$.
      findings:
        - >-
          Removing reward normalization nearly stops learning, and removing observation normalization changes it
          substantially.
        - >-
          As $$\lambda$$ decreases and PPO leans more on its critic, performance falls; at $$\lambda = 0$$ PPO barely
          learns. This points directly toward the critic.

    - title: Does a better critic give PPO a better update?
      thumb: papers/ppoplus/thumb_ablation.png
      figures:
        - src: papers/ppoplus/combined_three_panel_plot.svg
          wide: true
          caption: >-
            Ablations of PPO+: (A) loss in return relative to PPO+ at 1M steps, (B) cosine similarity between the
            estimated and the empirical true policy gradient, and (C) relative bias of the Q-estimate.
      findings:
        - >-
          Training the critic on on-policy data only costs about 42% of the return, the largest loss, and drops the
          cosine similarity to the true gradient from 0.72 to 0.48.
        - >-
          Bounded actions and the entropy bonus matter too, at 13% and 15% of the return. The critic is the headline.

    - title: How does PPO+ compare on MuJoCo?
      thumb: papers/ppoplus/thumb_mujoco.png
      figures:
        - src: papers/ppoplus/benchmark_mj_95.svg
          wide: true
          caption: >-
            Policy return on MuJoCo-v5, over 10 seeds with 95% confidence intervals.
      findings:
        - >-
          PPO+ matches PPO on simple tasks like Hopper and Walker and clearly outperforms it on HalfCheetah, Ant and
          Humanoid, closing part of the gap to SAC.

    - title: And on high-dimensional control?
      thumb: papers/ppoplus/thumb_dog.png
      figures:
        - src: papers/ppoplus/benchmark_dog_95.svg
          wide: true
          caption: >-
            Policy return on the DOG tasks of the DeepMind Control Suite, over 10 seeds with 95% confidence intervals.
      findings:
        - >-
          On the DOG tasks PPO+ leads every baseline, SAC included, on all four tasks.

    - title: Does it depend less on GAE's λ?
      thumb: papers/ppoplus/thumb_gae.png
      figures:
        - src: papers/ppoplus/gae_lambda_ablations.png
          wide: true
          caption: >-
            PPO (top) and PPO+ (bottom) for several values of GAE's $$\lambda$$.
      findings:
        - >-
          PPO+ is less sensitive to $$\lambda$$. At $$\lambda = 0$$ it still learns on Hopper and Walker2d, where PPO
          largely fails.

remarks:
  title: Takeaways
  items:
    - >-
      A critic trained on too little varied data can distort the policy gradient. The surrogate can only be as
      useful as the advantage estimate inside it.
    - >-
      On-policy does not mean every part of the algorithm must discard old experience. Replay can improve the critic
      while the actor update stays on-policy.
    - >-
      Off-policy critic data, bounded actions and maximum entropy replace five common PPO heuristics: observation,
      reward and advantage normalization, the learning-rate schedule and the clipped critic target.

bibtex: |
  @article{kallel2026ppoplus,
    author  = {Mahdi Kallel and Jose-Luis Holgado-Alvarez and Samuele Tosatto and Carlo D'Eramo},
    title   = {{PPO+}: Enhancing Proximal Policy Optimization},
    journal = {Reinforcement Learning Journal},
    volume  = {7},
    year    = {2026},
    url     = {https://rlj.cs.umass.edu/2026/papers/Paper8.html},
  }
---
