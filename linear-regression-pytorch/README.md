# Linear Regression in PyTorch

Predicts California house prices twice: first with raw tensors and manual gradient updates, then with `nn.Linear`, a `DataLoader` and an optimizer.

**Status:** Trained for 100 epochs. The loss is still noisy because the targets are not scaled, and there is no test-set score.
