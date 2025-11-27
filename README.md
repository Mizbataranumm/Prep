# 📌 PDA Placement Prep — Roadmap + Coding + HR (Java)

A complete 2-day structured preparation guide for cracking the EdgeVerve PDA round including roadmap, coding problems, theory revision, aptitude topics, HR answers, and mock test.

---

## 🎯 Goal
Cover only **high-impact topics** required for PDA:
- Java Fundamentals
- Arrays + String Coding
- DBMS + SQL Basics
- Aptitude (Placement level)
- OOP Concepts
- HR + Project Explanation

This plan is optimized for **tight time + maximum scoring.**

---

## 🗓 DAY 1 — FOUNDATION + CODING (8–10 hours)

### ⏱ Hour 1 — Warm-up (Java Basics)
- Syntax
- Input using Scanner
- Loops & Conditionals
- Methods

🔗 HackerRank Java Track:  
https://www.hackerrank.com/domains/java

---

### ⏱ Hour 2 — OOP Concepts (Very Important)
Learn + be able to explain in **2 lines**:

| Concept | Short Interview Definition |
|---------|----------------------------|
| Encapsulation | Binding data & methods using classes and access modifiers. |
| Inheritance | Creating new classes from existing ones for code reuse. |
| Polymorphism | One name, many forms (overloading + overriding). |
| Abstraction | Hide implementation & show only required details (abstract class/interface). |

🔗 GFG: https://www.geeksforgeeks.org/java/object-oriented-programming-oops-concept-in-java/

---

### ⏱ Hour 3 — DBMS & SQL Basics
Know:
- Primary key, foreign key
- SELECT, INSERT, UPDATE, DELETE
- DELETE vs TRUNCATE vs DROP

🔗 SQL Tutorial: https://www.geeksforgeeks.org/sql-tutorial/

---

### ⏱ Hour 4 — Arrays (HIGH PRIORITY)
Must practice:
- Find max/min
- Second largest
- Reverse array
- Move zeros
- Remove duplicates
- Linear search

🔗 LeetCode Array List:  
https://leetcode.com/problem-list/array/

---

### ⏱ Hours 5–6 — Strings (HIGH PRIORITY)
Practice:
- Palindrome check
- Count frequency
- Reverse string
- Remove duplicates
- Check anagram

🔗 GFG String Problems:  
https://www.geeksforgeeks.org/java/java-string-programs/

---

### ⏱ Hour 7 — Mixed Coding Practice
Pick **2 medium problems** from LeetCode or GFG.

---

### ⏱ Hour 8 — Aptitude Crash
Focus ONLY:
- Percentages
- Profit & Loss
- Ratio/Proportion
- Time & Work
- Speed, Time, Distance

🔗 Playlist:  
https://www.youtube.com/playlist?list=PLMufDeLh5x2CuBcH_y1hmvmwIBgtGxVdv

---

### ⏱ Hour 9 — OS Basics
Answer short:
- Process vs Thread
- Stack vs Heap
- JVM Role

---

### ⏱ Hour 10 — HR + Project
Prepare:
- 45-sec intro
- Why PDA?
- Strengths + Weakness
- 1 Project explanation

---

---

## 🗓 DAY 2 — PRACTICE + MOCK + REVISE (6–8 hours)

### ⏱ Hour 1 — Warm-Up Coding
Solve 2 easy problems.

---

### ⏱ Hour 2 — Solve 2 Medium Coding Questions
Recommended:
- Rotate array
- Check anagram
- Move zeros
- Remove duplicates

---

### ⏱ Hour 3 — Revision
Skim:
- OOP definitions
- Java basics
- SQL queries
- DBMS keys
- OS terminology

---

### ⏱ Hour 4 — Mock Technical Interview
Say aloud:
- Self-intro
- Project
- Explain solution logic for a coding question

---

### ⏱ Hour 5 — HR Round Prep
Answer out loud:
- Why EdgeVerve?
- Why PDA?
- What motivates you?
- One failure + lesson

---

### ⏱ Hour 6 — Calm + Final Review
No new learning.  
Just **confidence mode.**

---

---

## 🧪 MOCK TEST

### 🔹 CODING (Attempt 2)

1. Move all zeros to end of array (maintain order).  
2. Count frequency of each character in string.  
3. Rotate array right by `k`.

---

### 🔹 APTITUDE (Try in 10 min)

1. Increase from 120 → 150. Percentage?  
2. A=12 days, B=8 days. Together?  
3. SP=960 after 20% loss, find CP.  
4. Train at 60km/h → 180km distance. Time?

---

### 🔹 CS BASICS (1-Line Answers)

5. == vs .equals()  
6. Primary key  
7. Abstraction  
8. JVM role  

---

### 🔹 HR

9. Explain one project using this format:

Problem:
Tech stack:
My role:
Challenge:
Result:


10. Why PDA?

---

---

## 💻 JAVA SOLUTIONS

### ⭐ Move Zeroes

```java
public class MoveZeros {
    public static void moveZerosToEnd(int[] arr) {
        int index = 0;
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] != 0) arr[index++] = arr[i];
        }
        while (index < arr.length) arr[index++] = 0;
    }
}
### ⭐ Frequency Count
import java.util.Map;
import java.util.LinkedHashMap;

public class CharFrequency {
    public static void main(String[] args) {
        String s = "programming";
        Map<Character, Integer> map = new LinkedHashMap<>();
        for (char c : s.toCharArray())
            map.put(c, map.getOrDefault(c, 0) + 1);
        System.out.println(map);
    }
}
### ⭐ Rotate array right
public static void rotate(int[] arr, int k) {
    k %= arr.length;
    reverse(arr, 0, arr.length-1);
    reverse(arr, 0, k-1);
    reverse(arr, k, arr.length-1);
}

🧠 HR ANSWER TEMPLATE
✔ Tell Me About Yourself

"I’m Mizba Taranum, currently pursuing B.Tech in CE.
I enjoy solving problems using Java, and I'm confident in DSA fundamentals, SQL, and DBMS.
I’ve worked on Carbon footprint tracker , edumentor Ai and leaf pest detection  where I <tech + result>.
I want a product-based role where I can build scalable systems — which is why PDA interests me."

✔ Why PDA?

"PDA combines coding, debugging, feature building, and product understanding — exactly the direction I want for my career."


