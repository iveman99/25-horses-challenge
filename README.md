# 🐎 The 25 Horses Challenge  
### Identifying the Top 5 Horses Using Minimum Races

---

## 🧩 Problem Overview

You are given **25 horses** and **5 racetracks**, meaning that at most **5 horses can race at a time**.

The goal is to identify the **5 fastest horses in exact order** using:
- No stopwatch or timing device
- Only relative race outcomes
- Horses that run consistently across races

The solution must guarantee correctness in the **worst case**.

---

## 🎯 Objective

- Determine the **minimum number of races** required  
- Provide a **clear, self-explanatory storyboard** showing:
  - Which horses race
  - Which are eliminated
  - How decisions are made step by step

---

## ✅ Final Answer

- **Minimum number of races required: 9**

This is the lowest number that guarantees identification of the top 5 horses
in exact order under all valid arrangements.

---

## 🧠 Strategy Summary

1. **Initial Grouping (Races 1–5)**  
   - Divide horses into 5 groups of 5  
   - Race each group to determine internal rankings  

2. **Winners Race (Race 6)**  
   - Race the fastest horse from each group  
   - Establish relative strength of groups  

3. **Worst-Case Elimination**  
   - Eliminate horses that already have **at least 5 provably faster horses**
   - Reduce the candidate set to only those that could still be in the top 5  

4. **Candidate Resolution (Races 7–8)**  
   - Race remaining strong contenders to resolve uncertainty  

5. **Final Consolidation (Race 9)**  
   - Final race determines the exact top 5 ordering  

---

## 🔍 Why This Works

A horse cannot be in the top 5 if there are already **five horses that are
guaranteed to be faster** than it.

By systematically eliminating such horses after each race, the strategy
minimizes the total number of races while preserving correctness.

This approach ensures:
- No unnecessary races
- No incorrect eliminations
- Guaranteed identification of the top 5 horses

---

## 📄 Deliverable

- `The 25 Horses Challenge.pdf`  
  A pictorial storyboard clearly illustrating each race, elimination step,
  and decision point.

---

## 🛠️ Key Concepts Used

- Worst-case analysis
- Elimination-based reasoning
- Relative comparison logic
- Optimal decision sequencing

---

## 📝 Notes

- No timing devices or probabilistic assumptions used
- Solution is fully explainable and interview-defensible
- Emphasis is on clarity, rigor, and minimalism

---

## 👨‍💻 Author

**Veman S Chippa**  
_Data Analyst / Data Engineer_

🌐 Portfolio: https://iveman.vercel.app/  
💼 LinkedIn: https://www.linkedin.com/in/veman-chippa  
