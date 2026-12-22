# Reinforcement-Learning-Based-Competitive-Pricing-Optimization

## Project Overview

This project focuses on optimizing delivery fees for two competing food delivery platforms using Reinforcement Learning. The main aim is to understand how different delivery fee strategies affect customer demand, revenue and profit.

Two food delivery platforms, **FreshFood** and **MealRush**, compete in the same market. Both platforms select delivery fees from a predefined set of prices. Based on the selected fees, customer demand is calculated and the profit of each platform is evaluated.

A Q-Learning algorithm is used to help both platforms learn pricing strategies through repeated interactions. The learning process helps analyze how each platform can improve its profit while competing with another platform.

## Project Objectives

1. To define two competing food delivery platforms and establish their business environment.
2. To identify possible delivery fee actions for both platforms.
3. To develop a customer demand model based on the delivery fees selected by both platforms.
4. To calculate customer demand, revenue and profit using a market simulation.
5. To implement a Reinforcement Learning algorithm using Q-Learning.
6. To compare the rewards, profits and pricing strategies of both platforms.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook
- VS Code

## Platforms Used

**Platform A – FreshFood**

A food delivery platform that selects delivery fees to attract customers and improve its profit.

**Platform B – MealRush**

A competing food delivery platform that also selects delivery fees to attract customers and maximize its profit.

## Methodology

### 1. Market Environment

Two food delivery platforms are created to compete in the same market. The market size is set to 1000 customers, and the delivery cost is considered while calculating profit.

### 2. Delivery Fee Selection

Both platforms can choose delivery fees from the following options:

- ₹10
- ₹15
- ₹20
- ₹25
- ₹30

### 3. Customer Demand Calculation

Customer demand is calculated based on the delivery fees selected by both platforms. Lower delivery fees can attract more customers, while higher fees may reduce customer demand.

### 4. Revenue and Profit Calculation

Revenue and profit are calculated for both platforms.

**Revenue = Delivery Fee × Customer Demand**

**Profit = (Delivery Fee − Delivery Cost) × Customer Demand**

### 5. Reinforcement Learning

Q-Learning is implemented to help both platforms learn their pricing strategies through repeated interactions.

The platforms select delivery fees, receive rewards based on their profits and update their Q-values to improve future decisions.

### 6. Performance Evaluation

The average rewards and profits of both platforms are compared. Graphs are used to understand the learning process and pricing behavior.

## Results and Analysis

The project evaluates both platforms based on:

- Average reward
- Average profit
- Average delivery fee
- Optimal delivery fee strategy

The results help identify which platform achieves higher average profit during the training process.

## Output and Visualization

The project generates the following outputs:

1. Training results of both platforms.
2. Average reward comparison.
3. Average profit comparison.
4. Optimal delivery fee for each platform.
5. Platform performance comparison using Pandas.
6. Graphical representation of the learning process.

## How to Run the Project

1. Install Python on your system.
2. Install the required libraries:

```bash
pip install numpy pandas matplotlib
```

3. Open VS Code.
4. Install the Jupyter Notebook extension.
5. Create a new Jupyter Notebook file.
6. Copy the project code into notebook cells.
7. Run all cells in order to view the results and graphs.

## Conclusion

This project demonstrates how Reinforcement Learning can be applied to competitive pricing optimization in the food delivery industry.

Using Q-Learning, two competing food delivery platforms learn to select delivery fees based on customer demand and profit. The simulation helps compare their pricing strategies and understand the relationship between delivery fees, customer demand and business profit.

Overall, this project provides a simple understanding of how Reinforcement Learning can support pricing decisions in a competitive business environment.

## Future Enhancements

- Include more competing food delivery platforms.
- Use a larger market with different customer preferences.
- Introduce dynamic delivery costs.
- Improve the pricing strategy using advanced Reinforcement Learning algorithms.
- Develop a real-time pricing simulation system.
