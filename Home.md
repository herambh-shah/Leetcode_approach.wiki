**### 3 sum | 4sum problem -**
1. sort array
2. Loop over all pointers only once, avoid using duplicate values except the last 2 pointer i.e if(nums[i]==nums[i-1]) continue;
3. for the last 2 pointers, maintain a value exists or not | that value is considered in our ans i.e seen[remaining] is true or not.
