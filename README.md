# Larry-s-Array

This solution counts the number of inversions in the array, where an inversion occurs when a larger element appears before a smaller element. The key insight is that each 3-element rotation operation preserves the parity (even/odd nature) of the inversion count. Therefore, if the total inversion count is even, the array can be sorted using the allowed operations; if odd, it cannot.
