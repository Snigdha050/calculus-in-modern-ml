# Derivatives Behind Decisions: Calculus Powering Modern ML

**Authors:** M. Snigdha, E. Sai Srikari | **Institution:** GNITS, Hyderabad  
**Presented at:** Math π-Rates Inter-College Expo 2025 (Aptus Gana Math Club, GNITS)


### Summary
* **Core Idea:** Differential calculus acts as the mathematical engine that allows machine learning models to measure prediction errors and learn from data.
* **Key Mechanism:** Models define an error (loss) function and use **partial derivatives** and **gradient descent** to iteratively adjust parameters so the error shrinks.
* **Neural Network Application:** **Backpropagation** applies the **chain rule** backward across network layers to calculate exactly how much each individual weight contributed to the final error.
* **Worked Proof:** Using a concrete single-neuron example with a sigmoid activation and squared-error loss ($\eta = 0.1$), the paper demonstrates step-by-step how a negative gradient ($\approx -0.0146$) updates a weight from $1.2$ to $1.201461$ to reduce error.
