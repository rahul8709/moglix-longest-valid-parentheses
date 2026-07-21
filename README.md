# Longest Valid Parentheses

## Language
C++

## Approach
This solution uses a stack to store indices.

1. Push -1 initially.
2. Push the index of every '('.
3. Pop when ')' appears.
4. If the stack becomes empty, push the current index.
5. Otherwise calculate the current valid length.

Time Complexity: O(n)

Space Complexity: O(n)
