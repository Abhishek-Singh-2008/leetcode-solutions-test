# Palindrome Number

**Difficulty:** 🟢 **Easy**  
**LeetCode Link:** [Palindrome Number](https://leetcode.com/problems/palindrome-number/)

---

## Solutions

### 🐍 Python3 — Approach 2 (`solution_2.py`)

- **Synchronized:** December 2, 2026
- **Language:** `Python3`
- **Source File:** [`solution_2.py`](solution_2.py)

#### 💡 Approach & Intuition

> The algorithm groups anagrams together by using the sorted characters of each string as a canonical key in a hash map.

#### ⏱️ Complexity Analysis

- **Time Complexity:** `O(N * K log K)` — *For N strings of maximum length K, each string is sorted in O(K log K) time and inserted into the hash map.*
- **Space Complexity:** `O(N * K)` — *The hash map stores all N strings of maximum length K to group them by their sorted keys.*

---

### 🐍 Python3 (`solution.py`)

- **Language:** `Python3`
- **Source File:** [`solution.py`](solution.py)

#### 💡 Approach & Intuition

> Convert the integer to a string and check if the string is equal to its reverse.

#### ⏱️ Complexity Analysis

- **Time Complexity:** `O(N)` — Converting the integer to a string and reversing/comparing it takes time proportional to the number of digits N in the integer.
- **Space Complexity:** `O(N)` — Storing the string representation of the integer requires space proportional to the number of digits N.
