# KMP_string_algorithm

This project implements the **Knuth-Morris-Pratt (KMP) string search algorithm** in Java.  
It demonstrates pattern matching on texts of varying lengths: short, medium, and long.

---
## 1. Implementation Summary

Main features:

- `buildLPS(String pat)` – constructs the Longest Prefix-Suffix (LPS) array for the pattern.  
- `search(String txt, String pat)` – returns all starting indices of the pattern in the text.  
- `runTest(String text, String pattern)` – prints matches, positions, and runtime.  
- `main()` – runs three predefined tests: short, medium, and long texts.

---

## 2. Test Cases and Results

**1. Short text**

- Text: `"abababababa"`  
- Pattern: `"aba"`  
- Text length: 11  
- Pattern length: 3  
- Matches count: 5  
- Match positions: `[0, 2, 4, 6, 8]`  
- Runtime: 321,662 ns  

**2. Medium text**

- Text: `"thequickbrownfoxjumpsoverthelazydogthequickbrownfoxjumpsoverthelazydog"`  
- Pattern: `"thequick"`  
- Text length: 70  
- Pattern length: 8  
- Matches count: 2  
- Match positions: `[0, 35]`  
- Runtime: 16,132 ns  

**3. Long text**

- Text: Random string of length 200,000 with `"qwerty"` injected at positions 5000 and 100,000  
- Pattern: `"qwerty"`  
- Matches count: 2  
- Match positions: `[5000, 100000]`  
- Runtime: 20,161,613 ns  

---

## 3. Empirical Validation

| Test | Text Length | Pattern Length | Expected Matches | Observed Matches | Observation |
|------|------------|----------------|-----------------|-----------------|-------------|
| Short | 11 | 3 | 5 | 5 | Overlapping matches detected correctly. |
| Medium | 70 | 8 | 2 | 2 | Matches found at start of repeated segments. |
| Long | 200,000 | 6 | 2 | 2 | KMP correctly found injected patterns in large random text. |

**Observation:**  
Results match theoretical expectations. The algorithm handles overlapping patterns and large texts efficiently.

---

## 4. Complexity Analysis

- **Time Complexity:** O(n + m)  
  - n = text length  
  - m = pattern length  
  - Building LPS: O(m)  
  - Searching text: O(n)  

- **Space Complexity:** O(m + k)  
  - m = length of LPS array  
  - k = number of matches  

---

## 5. Conclusion

- KMP efficiently finds all occurrences of a pattern in texts of different lengths.  
- Empirical results align with theoretical predictions.  
- Algorithm runtime grows linearly with text length, and overlapping patterns are correctly detected.
