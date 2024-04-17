# 3 sum | 4sum problem -**
1. sort array
2. Loop over all pointers only once, avoid using duplicate values except the last 2 pointer i.e if(nums[i]==nums[i-1]) continue;
3. for the last 2 pointers, maintain a value exists or not | that value is considered in our ans i.e seen[remaining] is true or not.

# Maximum Rectangle area -
Use stack to find the maximum rectangle area in row i | Time - O(n*m)
Maximum rectangle area - find smallest number in left and right| can be optimized using stack

# Sentence Screen Fitting 
1. Loop over rows
2. while (Check len+sentence[i] < cols) | update ans if end of array reached
3. ALso use dp to store if any rows already start with a particular Index i.e dp[starting] = {number of sentences crossed, next index};

