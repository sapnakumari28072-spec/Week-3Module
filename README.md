Module 3 - Sorting Algorithms

Name: Kumari Sapna
Course: B.Tech
Branch: AIML

Overview
This module covers three sorting algorithms - Merge Sort, Quick Sort, and Heap Sort - implemented in Java. Each topic has two programs: an Easy-level basic implementation and a Medium-level program applying the sort to a real-world style dataset.

Topics & Programs

1. Merge Sort
   Easy   - PlacementSort.java   : Sorts an array of placement package values using standard merge sort.
   Medium - OrderAnalytics.java  : Sorts order values, calculates the median, and counts orders above the median.

2. Quick Sort
   Easy   - ServerLatencySort.java : Sorts server latency values using quick sort with the middle element as pivot.
   Medium - TradeAnalytics.java    : Sorts trade values, finds the top 5, their average, and values above the overall average.

3. Heap Sort
   Easy   - LeaderboardSort.java : Sorts leaderboard scores using heap sort.
   Medium - HospitalMetrics.java : Sorts hospital response times and reports fastest, slowest, average, and percentage faster than average.

How to Compile & Run
---------------------
javac <FileName>.java
java <ClassName>

Example:
javac PlacementSort.java
java PlacementSort

Sample Input/Output

PlacementSort (Merge Sort - Easy)
Input:  6
        400 1200 800 650 300 1500
Output: 300 400 650 800 1200 1500

HospitalMetrics (Heap Sort - Medium)
Input:  8
        12 7 15 9 5 10 20 8
Output: 5 7 8 9 10 12 15 20
        Fastest: 5
        Slowest: 20
        Average: 10.75
        Cases Faster Than Average: 5
        Percentage: 62.50%

Notes
- All programs read input via console (BufferedReader / Scanner).
- Time Complexity:
    Merge Sort: O(n log n) in all cases.
    Quick Sort: O(n log n) average, O(n^2) worst case.
    Heap Sort: O(n log n) in all cases.
