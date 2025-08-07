# 📊 Majority Element II – C++ Solution

This repository contains a simple and intuitive C++ implementation to solve the **Majority Element II** problem using a frequency map.

## 🧩 Problem Statement

Given an integer array `nums`, return *all the elements that appear more than ⌊ n/3 ⌋ times*.
You may return the answer in **any order**.

* **Constraints**:

  * 1 ≤ nums.length ≤ 5 × 10⁴
  * -10⁹ ≤ nums\[i] ≤ 10⁹

---

## 🚀 Approach

* Use a `map<int, int>` to store the frequency of each element.
* Traverse the map and check for elements whose count is greater than `n / 3`.
* Store these elements in the result vector and return it.

This approach runs in **O(n log n)** time due to the use of a `map`.

---

## 🧠 Code

```cpp
class Solution {
public:
    vector<int> majorityElement(vector<int>& nums) {
        vector<int> ans;
        map<int,int> mpp;

        for(int it : nums){
            mpp[it]++;
        }

        int n = nums.size();

        for(auto it : mpp){
            if(it.second > n / 3){
                ans.push_back(it.first);
            }
        }

        return ans;
    }
};
```

---

## 📈 Time and Space Complexity

| Complexity | Value      |
| ---------- | ---------- |
| Time       | O(n log n) |
| Space      | O(n)       |

---

## ✅ Example

```cpp
Input: nums = [3,2,3]
Output: [3]

Input: nums = [1,1,1,3,3,2,2,2]
Output: [1,2]
```


