Day 3 [https://adventofcode.com/2022/day/3](https://adventofcode.com/2022/day/3)
## Part 1
The first part of the problem involves comparing two halves of a string and finding the common element. I made a few assumptions here which seemed to be implied from the problem description, each string will be of even length, there will be only one repeated element between the two halves and it does not matter how many times an element is repeated within the two halves, and the only characters will be upper and lower case letters (A-Z, a-z).

Based on this I took each string and converted it to a byte array which was split into two parts which are sorted. Next, iterate through one half and search for each element in the second half, stopping when we find a match.

This gives us an array of matching elements for each string so now we need to score the results. As the scoring ranks 'a-z' as 1-26 and 'A-Z' as 27-52 we need to see what range our element falls into. I use a RegEx to match [a-z] and if this fails match [A-Z] and convert to lowercase and set the offset value to 27. Convert back to int, take away the value of a lowercase 'a' and add the offset to give us our value. Finally, add all the values for each string for our result.
![image](https://user-images.githubusercontent.com/3481349/205430245-d134ca51-34ec-4584-8bda-dc8b24f7e19f.png)

## Part 2
Very similar to the first part but we need to compare three strings rather than two halves. All the changes from the first part are in the first loop.
![image](https://user-images.githubusercontent.com/3481349/205429070-6a063a51-f59a-485e-97f6-a833f990e7be.png)

