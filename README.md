# Reinforcement Learning-Based Competitive Pricing Optimization

## Project Overview

This project focuses on optimizing delivery fee strategies for two competing food delivery platforms using Reinforcement Learning.

Two hypothetical food delivery platforms, FoodExpress and QuickDelivery, compete in the same market to attract customers by adjusting their delivery fees. A market simulation environment is developed to model customer demand, revenue, operating costs, and profits based on the pricing decisions of both platforms.

The Q-Learning algorithm is implemented to enable both platforms to learn and improve their pricing strategies through repeated interactions with the market environment.

## Objectives

- Define two competing food delivery platforms and establish their business environment.
- Identify possible delivery fee actions for both platforms.
- Develop a customer demand model based on the delivery fees selected by both platforms.
- Build a market simulator to calculate customer demand, revenue, and profit.
- Implement Q-Learning to optimize the pricing strategies of both platforms.
- Evaluate learning performance and compare rewards and profits.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Random
- Jupyter Notebook

## Project Architecture

The project follows a Reinforcement Learning-based competitive pricing framework.

1. Two food delivery platforms act as independent learning agents.
2. Each platform selects a delivery fee from the available actions.
3. The customer demand model calculates customer preferences.
4. The market simulator calculates orders, revenue, operating costs, and profits.
5. Each platform receives its profit as a reward.
6. The Q-Learning algorithm updates the pricing strategies.
7. The process repeats over multiple training episodes.

## Business Environment

Two hypothetical food delivery platforms are considered:

| Parameter | FoodExpress | QuickDelivery |
|---|---|---|
| Platform Type | Food Delivery | Food Delivery |
| Initial Delivery Fee | ₹30 | ₹30 |
| Operating Cost per Order | ₹15 | ₹15 |
| Market Customers | 1000 | 1000 |

Both platforms operate in the same market and compete for customer orders.

## Delivery Fee Actions

Both platforms can select delivery fees from the following action space:

| Action | Delivery Fee |
|---|---|
| 0 | ₹10 |
| 1 | ₹20 |
| 2 | ₹30 |
| 3 | ₹40 |
| 4 | ₹50 |

Each platform independently selects one of the five available delivery fee actions.

## Customer Demand Model

The Softmax Choice Model is used to estimate customer preferences based on delivery fees.

The probability of a customer choosing FoodExpress is calculated as:

P(A) = exp(-βFA) / [exp(-βFA) + exp(-βFB)]

The probability of choosing QuickDelivery is:

P(B) = 1 - P(A)

Where:

- FA represents the delivery fee of FoodExpress.
- FB represents the delivery fee of QuickDelivery.
- β represents customer price sensitivity.
- P(A) and P(B) represent customer choice probabilities.

Expected customer demand is calculated using the total market customer base and the respective choice probabilities.

## Market Simulation

The market simulator calculates the following parameters:

- Customer demand
- Number of expected orders
- Revenue
- Operating costs
- Profit

The revenue formula is:

Revenue = Number of Orders × Delivery Fee

The profit formula is:

Profit = Revenue - Operating Cost

The simulator evaluates both platforms based on their selected delivery fees.

## Reinforcement Learning Algorithm

The Q-Learning algorithm is used to train both competing platforms.

Each platform maintains an independent Q-Table to learn its pricing decisions based on the opponent's previous pricing action.

### Reinforcement Learning Components

| Component | Description |
|---|---|
| Agent | FoodExpress and QuickDelivery |
| Environment | Food delivery market simulator |
| State | Opponent's previous delivery fee action |
| Action | Selecting a delivery fee |
| Reward | Profit earned |
| Algorithm | Q-Learning |
| Strategy | Epsilon-Greedy |

### Learning Parameters

| Parameter | Value |
|---|---:|
| Learning Rate | 0.1 |
| Discount Factor | 0.9 |
| Initial Epsilon | 1.0 |
| Minimum Epsilon | 0.01 |
| Epsilon Decay | 0.995 |
| Training Episodes | 5000 |

The agents learn through repeated interactions by exploring different pricing actions and updating their Q-values based on the rewards received.

## Performance Evaluation

The trained agents are evaluated using the following metrics:

- Average reward
- Total training profit
- Average testing profit
- Average delivery fee
- Learning performance
- Pricing strategy comparison

Matplotlib is used to visualize the learning and evaluation results.

### Visualizations

The project includes the following performance graphs:

1. Customer Demand Comparison
2. Training Reward Comparison
3. Moving Average Reward
4. Final Profit Comparison
5. Learned Delivery Pricing Strategies

## Project Structure

```text
Reinforcement_Learning_Competitive_Pricing_Optimization/
│
├── Reinforcement_Learning_Competitive_Pricing_Optimization.ipynb
│
└── README.md
```

## How to Run the Project

1. Clone this repository.

```bash
git clone <repository-url>
```

2. Navigate to the project directory.

```bash
cd Reinforcement_Learning_Competitive_Pricing_Optimization
```

3. Install the required libraries.

```bash
pip install numpy pandas matplotlib
```

4. Open Jupyter Notebook.

```bash
jupyter notebook
```

5. Open the project notebook and execute the cells sequentially.

## Dataset

This project does not require an external dataset.

A hypothetical customer market and pricing environment are created using predefined assumptions and mathematical demand calculations. The generated simulation data is used to train and evaluate the Reinforcement Learning agents.

Therefore, the results represent simulated market behaviour rather than actual food delivery market performance.

## Conclusion

The project demonstrates how Reinforcement Learning can be applied to competitive pricing optimization in the food delivery industry.

By combining a customer demand model, market simulation, and Q-Learning algorithm, two competing platforms learn delivery fee strategies through repeated interactions.

The evaluation process compares the rewards, profits, and pricing decisions of both platforms, demonstrating the potential of Reinforcement Learning for decision-making in competitive business environments.

## Author

Developed as part of an academic Machine Learning assignment.

**Project Domain:** Machine Learning – Reinforcement Learning

**Algorithm:** Q-Learning
