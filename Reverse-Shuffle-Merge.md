# Reverse Shuffle Merge

[Challenge link](https://www.hackerrank.com/challenges/reverse-shuffle-merge)

## Solution (Greedy solution)

Suppose the input string is S and the required answer is A, then the basic idea is as follows :

1. Store the count of each character (a to z) in S.
1. Update the count of characters required for A by dividing by 2.
1. Select each character for A by parsing S from right to left.
1. If the character is the smallest character to be found with what is remaining to filled, select it
  * I used a min-heap to find this
1. If the character has to be selected, select it. 
  * Determine that by the count of that character required for A
  * If we further go to the left in the string and there is a character which has to be selected and if it is lexically greater than the current character, select the current character.
1. One "can" afford to "not select" a character, if its required-count for A will be fulfilled even after leaving it. (Tricky part)
  * If we go to the left and we find a lexically lesser character, then neglect the current character (if 5b is not applicable)
1. Ignore characters not required for A anymore.