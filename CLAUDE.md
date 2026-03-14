# Predictive Coding — Three Tier MNIST

## Project Context
Hierarchical predictive coding toy model on MNIST.
Demonstrates belief state inference, local Hebbian
learning rules, and free energy minimization as
an alternative to backpropagation.

## Environment
conda activate capstone
Python 3.10, PyTorch, Jupyter

## Architecture
Three-layer hierarchy:
- Layer l+1: high abstraction (prior)
- Layer l:   belief state (posterior)
- Layer l-1: sensory (observation)

## Key Math
Prediction:  pred_l = W_l · f(μ_{l+1})
Error:       ε_l = μ_l − pred_l
Inference:   μ_l ← μ_l − α · ∂F/∂μ_l
Learning:    W_l ← W_l + η · ε_l · f(μ_{l+1})ᵀ

## Deliverables
- Working MNIST implementation
- Free energy descent curve
- Accuracy ~94-96%
- 5-8 page paper
- 12 min presentation (Thursday)

## Commands
conda activate capstone
jupyter notebook

## Deadline
Thursday — algorithms final
