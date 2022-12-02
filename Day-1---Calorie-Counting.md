Day 1 [https://adventofcode.com/2022/day/1](https://adventofcode.com/2022/day/1)

## Part 1

My Part 1 solution takes a 1D array and iterates through it to find the block with the largest sum.

![image](https://user-images.githubusercontent.com/3481349/205248193-851cf653-69b7-45d0-866e-e13b3bd892d4.png)

## Part 2

Part 2 solution uses the same method of iterating through calculating the sum of each block but will pass out the final totals on encountering a zero (empty line in original input). Then sort the array descending and take the total of the first three. I had to add a zero value to the end of the initial array so it would pass out the final block and probably should have just used a sum array elements function rather than reusing the code from part 1 to give the output. Originally I had just inserted a zero value in the array at index 3 thinking my part1 code would just sum up to that point when it actually returned the largest block which was the sum of everything but the largest three elements. 🤦‍♂️ I shouldn't try to overcomplicate or reuse just for the sake of it.

![image](https://user-images.githubusercontent.com/3481349/205248153-df2f788e-b2f2-4e63-a0d6-74fbb83d4e96.png)
