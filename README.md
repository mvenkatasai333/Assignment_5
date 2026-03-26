Quicksort Algorithm: Implementation, Analysis, and Randomization
Overview
This project implements and analyzes the Quicksort algorithm, including both deterministic and randomized versions. The goal is to understand how pivot selection impacts performance and to compare theoretical and empirical results across different input types.
Project Structure
quicksort.py - Deterministic Quicksort implementation
randomized_quicksort.py - Randomized Quicksort implementation
report.docx - Assignment report
Requirements
Python 3.x
No external libraries required
How to Run
Run deterministic quicksort:
python Quicksort.py

Run randomized quicksort:
python randomized_quicksort.py

Algorithm Description
Deterministic Quicksort uses a fixed pivot and is efficient for random data but can degrade to O(n^2) on sorted inputs.

Randomized Quicksort selects a random pivot, reducing the likelihood of worst-case scenarios and achieving expected O(n log n) performance.
Performance Analysis
Both algorithms perform similarly on random data. Deterministic Quicksort slows down on sorted inputs, while randomized Quicksort maintains consistent performance across all input types.
Time Complexity
Best Case: O(n log n)
Average Case: O(n log n)
Worst Case: O(n^2)
Space Complexity
Average Case: O(log n)
Worst Case: O(n)
Conclusion
This project demonstrates that while deterministic Quicksort is efficient in many cases, the randomized version provides more stable performance across different input distributions, making it more suitable for real-world applications.
