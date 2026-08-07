# Walmart Smart Shop – SPARKATHON 2025

## 🔍 Overview

Walmart Smart Shop is an AI-powered retail intelligence platform built for SPARKATHON 2025.  
It helps Walmart and its sellers make smarter pricing decisions, reduce inventory waste, and increase profit margins — all through intelligent dashboards powered by real-time machine learning models.

---

## 🎯 Objective

To solve the challenge of:
- Overstocked perishable goods leading to expiry-related losses
- Rapid depreciation in electronics resulting in missed pricing opportunities
- Sellers lacking tools to dynamically adjust prices based on city-level demand, expiry windows, and market trends

---

## 💡 Solution Summary

Our platform provides two major modules:

### 🥬 1. Grocery Dashboard
Focused on perishable goods like dairy, bakery, produce

- Predicts the optimal selling price based on:
  - Expiry date proximity
  - Demand in a specific city
  - Stock quantity and MRP
  - Seasonal/festival-based trends

- ML model suggests dynamic pricing to clear inventory before expiry, while preserving maximum possible margin.

---

### 💻 2. Electronics Dashboard
Focused on tech products like smartphones, tablets, and laptops

- Suggests current best price based on:
  - Product age and release cycle
  - Brand trends and warranty period
  - Current and historical price movement
  - City-wise demand and competitor pricing

- Also forecasts future depreciation, helping sellers decide when to sell to avoid losses.

---

## 🧠 Machine Learning Models Used

### 🧪 Grocery Price Predictor
- Regression model using expiry days left, city demand, and MRP
- Event-based modifiers to simulate festival and seasonal surges
- Accuracy: ~95% on validation set

### 🔧 Electronics Price and Depreciation Model
- Time-series and regression hybrid model
- Inputs: release year, warranty, market trend, category competition
- Predicts both current best price and value 3–6 months ahead
- Accuracy: ~98% on price trend matching

---

## 📊 Features

- Real-time dashboards for both grocery and electronics  
- Location-aware pricing for city-level relevance  
- Alerts for expiry, overstock, or price-drop events  
- ML recommendations for maximizing revenue  
- Profit margin tracking per product  

---

## ✅ Benefits for Walmart and Sellers

| For Walmart                  | For Sellers                    |
|-----------------------------|-------------------------------|
| Reduces expiry-based loss    | Sets best price for max profit |
| Moves stale stock faster     | Predicts future value drop     |
| City-based demand insights   | AI does pricing work for them  |
| Automated price decisions    | Smarter decision-making        |

---
