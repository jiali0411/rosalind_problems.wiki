### Sample
Input:
```txt
5 - n
5 1 4 2 3 - a sequence of numbers
```
Output: 
```txt
1 2 3 - longest increasing subsequence
5 4 2 - longest decreasing subsequence
```
### How I solve this problem
1. my own way - very slow
Loop over the numbers in the sequence:     
for each number in the sequence, find the increasing subsequences and then find the longest. 
```shell
[[5]]
[[5], [1]]
[[5], [1], [4], [1, 4]]
[[5], [1], [4], [1, 4], [2], [1, 2]]
[[5], [1], [4], [1, 4], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]
```
```python
def longest_increase_sub(n,d):
    subs = []
    for i in range(n):
        if subs == []:
            subs.append([int(d[i])])
        else:
            subs.append([int(d[i])])
            for j in range(len(subs)):
                if subs[j][-1] < int(d[i]):
                    subs.append(subs[j] + [int(d[i])])
        print(subs)
```
2. google longest increasing subsequence python      
Find this method: https://rosettacode.org/wiki/Longest_increasing_subsequence#Python:_Method_from_video      
It has a line of very short and confusing code:
```python
l.append(max([l[j] for j in range(i) if l[j][-1] < d[i]] or [[]], key=len) 
                  + [d[i]])
```
What dose it do? 
```shell
[[5]]
[[5], [1]]
[[5], [1], [1, 4]]
[[5], [1], [1, 4], [1, 2]]
[[5], [1], [1, 4], [1, 2], [1, 2, 3]]
```
3. rewrite the codes 
- create a function to read file
- create the longest increasing subsequence function
- modify the function for longest decreasing subsequence
- print the results in the correct format

Another sample dataset: 
```txt
9
8 2 1 6 5 7 4 3 9
```