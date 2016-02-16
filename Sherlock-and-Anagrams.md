[Challenge Link](https://www.hackerrank.com/challenges/sherlock-and-anagrams)

## Algorithm

```
dict["san"] = 3 means that substring "san" was spotted thrice before
```

1. Enumerate through all the substrings
2. sort the substring and find if it is present in a dict
   * NO -> Add to the dict and the make the `dict[key] = 1` 
   * YES -> Increase the `no_of_anagrams_count` by `dict[key]` and then increment `dict[key]`

### Why increase the no_of_anagrams_count by dict[key]

consider string `jjjj` , the anagram pairs are `[ [jj, jj, jj], [jj,jj], [jj] ] = 6 pairs`

so by the algorithm the following happens,

```
* when spotting str[0] -> no_of_anagrams_count = 0, dict["j"] = 1
* when spotting str[1] -> no_of_anagrams_count += dict["j"] (0+1 = 1), dict["j"] = 2
* when spotting str[2] -> no_of_anagrams_count += dict["j"] (1+2 = 3), dict["j"] = 3
* when spotting str[3] -> no_of_anagrams_count += dict["j"] (3+3 = 6), dict["j"] = 4

Hence  no_of_anagrams_count = 6
```

Simply if my substring is `"j"` and already two `"j"'s` were there, i can make 2 anagram pairs. So to add the no of anagram possibilities we have to add the `previously_"j"_spotted_count` to the `total_anagram_pairs_count`

### Find if anagram

* Sort the substring and store it as a key in dict
* If again spotted, we have a anagram