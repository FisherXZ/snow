---
title: Reinforcement Learning
course: neu
tags: [learning, dopamine, reward-prediction-error, basal-ganglia]
sources: [04_15 reinforcement learning.pdf]
confidence: low
last_updated: 2026-04-06
---

## Definition
Reinforcement learning is the process by which animals learn to associate actions with outcomes, driven by reward prediction errors (RPEs) signaled by midbrain dopamine neurons that fire when outcomes are better or worse than expected.

## Core Explanation
**Reward prediction error (RPE):**
- RPE = actual reward - expected reward
- **Positive RPE** (better than expected): dopamine neurons fire a burst -> strengthen the preceding action
- **Negative RPE** (worse than expected): dopamine neurons pause -> weaken the preceding action
- **Zero RPE** (as expected): no change in dopamine firing -> no learning

**Schultz experiment (1997):**
- Recorded dopamine neurons in monkeys during classical conditioning
- Before learning: dopamine fires at unexpected reward delivery
- After learning: dopamine fires at the conditioned stimulus (predicting reward), NOT at reward delivery
- If expected reward is omitted: dopamine neurons pause at the time reward was expected (negative RPE)
- This matches the temporal difference (TD) learning algorithm from computer science

**Temporal difference learning:**
- Update predictions step by step based on the difference between successive predictions
- V(t) <- V(t) + alpha * [reward + gamma * V(t+1) - V(t)]
- Dopamine neurons implement this computation biologically

**Basal ganglia implementation:**
- Dopamine RPE signals from VTA/SNc modulate synaptic plasticity in the striatum
- Positive RPE + D1 receptors -> strengthen direct pathway (go) synapses
- Negative RPE + D2 receptors -> strengthen indirect pathway (stop) synapses
- This enables learning which actions lead to reward

## Key Facts / Equations
- RPE = actual reward - expected reward
- Positive RPE -> dopamine burst -> strengthen action
- Negative RPE -> dopamine pause -> weaken action
- Schultz: dopamine shifts from reward to predictive cue during learning
- TD learning: V(t) <- V(t) + alpha * [R + gamma * V(t+1) - V(t)]
- Dopamine modulates striatal plasticity via D1 (direct) and D2 (indirect) pathways

## Connections
- [[motivation]] — dopamine reward system
- [[movement_disorders]] — dopamine loss impairs RL in Parkinson's
- [[drugs_addiction]] — drugs produce artificially large RPEs
- [[decision_making]] — RL informs decision-making via value learning

## Exam Relevance
Lecture 27 (Reinforcement Learning). Key testable: RPE concept, Schultz experiment (dopamine shifts from reward to cue), TD learning algorithm, basal ganglia implementation, D1/D2 modulation.

## Common Mistakes
*(to be filled in during study sessions)*
