# Deterministic vs. Randomized QuickSort Analysis

📊 **Empirical Study on Sorting Algorithms under Partially Sorted Inputs**

This repository contains the full experimental code used to analyze the performance of **Deterministic QuickSort** and **Randomized QuickSort** when applied to **partially sorted arrays**.  
The project was developed as part of a **Scientific Writing** course and accompanies a research paper addressing algorithmic behavior beyond worst-case theory.

---

## 📌 Abstract

Sorting algorithms are often analyzed assuming random input distributions.  
However, real-world data frequently exhibits partial order.  
This project investigates how **partial sortedness** and **pivot selection strategies** influence the performance of deterministic and randomized QuickSort variants.

We focus on:
- Arrays with **75% sortedness**
- Different positions of the sorted segment
- Empirical performance metrics including runtime, comparisons, and memory usage

---

## 🎯 Research Question

> **How does a partially sorted structure affect the performance of deterministic vs. randomized QuickSort algorithms?**

---

## 🧠 Algorithms Implemented

### 1. Deterministic QuickSort
- Uses a **fixed pivot selection strategy**
- Sensitive to input structure and pivot placement

### 2. Randomized QuickSort
- Pivot selected **uniformly at random**
- Expected to mitigate worst-case behavior

---

## 🧪 Experimental Setup

### Input Generation
- Arrays of fixed size
- **75% of elements are sorted**
- Sorted portion placed at:
  - `start`
  - `middle`
  - `end`

### Repetitions
- Each experiment is repeated up to **100 times**
- Results are averaged to reduce noise

---

## 📊 Metrics Collected

For each run, the following metrics are measured:

- ⏱ **Execution Time**
- 🔍 **Number of Comparisons**
- 💾 **Memory Usage**
  - Tracked using Python’s `tracemalloc` module

---

## 📈 Visualizations

The notebook produces:
- Line plots
- Box plots
- Comparative graphs between:
  - Deterministic vs. Randomized QuickSort
  - Different sortedness positions

Visualization libraries:
- `matplotlib`
- `plotly`

---

## 🛠️ Technologies Used

- **Python 3**
- **Libraries**
  - `numpy`
  - `pandas`
  - `random`
  - `time`
  - `tracemalloc`
  - `matplotlib`
  - `plotly`

---

## 📂 Repository Structure

```text
📦 Deterministic-vs-Randomized-QuickSort
 ┣ 📓 ScientificWritingPaperCode.ipynb   # Main experiment notebook
 ┣ 📄 README.md                          # Project documentation
