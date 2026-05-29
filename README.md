# C++ Option Pricing Library

## Overview

This project is a C++ implementation of several fundamental derivative pricing models commonly used in quantitative finance.

The objective was to design a modular and object-oriented pricing framework capable of valuing different types of options using analytical, tree-based and simulation-based methods.

The project was developed as part of the *C++ for Finance* course during my Financial Engineering curriculum at ESILV.

---

## Implemented Models

### Black-Scholes Model

Analytical pricing of European options under the Black-Scholes framework.

Implemented features:

* European Call Option
* European Put Option
* Digital Call Option
* Digital Put Option
* Option pricing
* Delta computation

---

### Cox-Ross-Rubinstein (CRR) Binomial Tree

Discrete-time option pricing framework based on risk-neutral valuation.

Implemented features:

* Generic binary tree structure
* European option pricing
* Digital option pricing
* Closed-form CRR valuation
* Risk-neutral probability computation
* Early exercise policy

---

### Monte Carlo Simulation

Path-based pricing engine for European and path-dependent derivatives.

Implemented features:

* Black-Scholes path generation
* Monte Carlo pricing engine
* Confidence interval estimation
* Random number generation using Mersenne Twister
* Incremental estimator updates

---

## Supported Products

### European Options

* Call Options
* Put Options

### Digital Options

* Digital Calls
* Digital Puts

### Asian Options

* Asian Calls
* Asian Puts

### American Options

* American Calls
* American Puts

---

## Key Concepts

This project covers several core topics in quantitative finance:

* Risk-neutral pricing
* Black-Scholes theory
* Binomial trees
* Monte Carlo methods
* Path-dependent derivatives
* American option exercise policies
* Confidence intervals
* Object-oriented software design

---

## Technologies

* C++
* STL
* Templates
* Object-Oriented Programming
* Monte Carlo Simulation
* Numerical Methods
* Quantitative Finance

---

## Learning Outcomes

Through this project, I gained practical experience in:

* Designing reusable financial pricing libraries
* Implementing quantitative models in C++
* Building pricing engines for multiple derivative products
* Applying numerical methods to option valuation
* Structuring large projects using object-oriented programming principles

---

## Author

Henri Davroux

Financial Engineering Student – ESILV
