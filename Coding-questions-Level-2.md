
**Cyclically rotate an array by one:**

package main

import "fmt"

/*
Given an array, rotate the array by one position in clock-wise direction.
Example 1:
Input:
N = 5
A[] = {1, 2, 3, 4, 5}
Output:
5 1 2 3 4
*/
```
func main() {
	A := []int{9, 8, 7, 6, 4, 2, 1, 3}

	A = append([]int{A[len(A)-1]}, A[0:len(A)-1]...)

	fmt.Println(A)
}
```

**Missing integer in an Array:**

package main

import "fmt"

/*
Given an array of size N-1 such that it only contains distinct integers in the range of 1 to N. Find the missing element.
Example 1:
Input:
N = 5
A[] = {1,2,3,5}
Output: 4
*/
```
func main() {
	A := []int{6, 1, 2, 8, 3, 4, 7, 10, 5}

	sum := 0
	n_sum := 0
	n := len(A)

	for i := 0; i <= len(A)-1; i++ {
		sum = sum + A[i]
	}
	n_sum = (n + 1) * (n + 2) / 2
	fmt.Println(n_sum - sum)

}
```
**Count of pairs with given sum:**

package main

import "fmt"

/*
Given an array of N integers, and an integer K, find the number of pairs of elements in the array whose sum is equal to K.
Example 1:
Input:
N = 4, K = 6
arr[] = {1, 5, 7, 1}
Output: 2
Explanation:
arr[0] + arr[1] = 1 + 5 = 6
and arr[1] + arr[3] = 5 + 1 = 6.
*/

```
func main() {
	arr := []int{1, 1, 1, 1}
	ans := []int{}
	K := 2

	for i := 0; i <= len(arr)-2; i++ {
		for j := i + 1; j <= len(arr)-1; j++ {
			if (arr[i] + arr[j]) == K {
				ans = append(ans, arr[i], arr[j])
			}

		}
	}
	fmt.Println(ans)
	fmt.Println("Count of pairs: ", len(ans)/2)
}
```

**Duplicates in an Array:**

package main

import "fmt"

/*
Given an array a[] of size N which contains elements from 0 to N-1, you need to find all the elements occurring more than once in the given array.
Example 1:
Input:
N = 5
a[] = {2,3,1,2,3}
Output: 2 3
Explanation: 2 and 3 occur more than once
in the given array.
*/
```
func main() {
	arr := []int{2, 3, 1, 2, 3}
	ans := []int{}
	m := map[int]int{}

	for i := 0; i < len(arr); i++ {
		if m[arr[i]] == arr[i] {
			ans = append(ans, arr[i])
		} else {
			m[arr[i]] = arr[i]
		}
	}
	fmt.Println("Duplicate elements: ", ans)
	fmt.Println("Unique elements: ", m)
}
```
**Common elements in 3 sorted Array:**

**First Repeating Element**

**Non-Repeating Element:**

package main

import "fmt"

/*
Find the first non-repeating element in a given array arr of N integers.
Note: Array consists of only positive and negative integers and not zero.
Example 1:
Input : arr[] = {-1, 2, -1, 3, 2}
Output : 3
Explanation:
-1 and 2 are repeating whereas 3 is
the only number occuring once.
Hence, the output is 3.
*/
```
func main() {
	arr := []int{-1, 2, -1, 3, 2}
	m := map[int]int{}

	for i := 0; i < len(arr); i++ {
		m[arr[i]] = m[arr[i]] + 1
	}
	for key, val := range m {
		if val == 1 {
			fmt.Println(key)
		}
	}
}
```
**Subarrays with equal 1s and 0s:**

package main

import "fmt"

/*
Given an array containing 0s and 1s. Find the number of subarrays having equal number of 0s and 1s.
Example 1:
Input:
n = 7
A[] = {1,0,0,1,0,1,1}
Output: 8
Explanation: The index range for the 8 
sub-arrays are: (0, 1), (2, 3), (0, 3), (3, 4), 
(4, 5) ,(2, 5), (0, 5), (1, 6)
*/
```
func main() {
	A := []int{1, 0, 0, 1, 0, 1, 1}
	m := map[int]int{}

	sum := 0
	count := 0

	for i := 0; i < len(A); i++ {
		if A[i] == 0 {
			A[i] = -1
		}
	}

	for i := 0; i < len(A); i++ {
		sum = sum + A[i]
		m[sum] = m[sum] + 1
		if sum == 0 {
			count = count + m[sum]
		} else {
			count = count + m[sum] - 1
		}
	}

	fmt.Println(count)
}
```
**Alternate positive and negative numbers:**

package main

import "fmt"

/*
Given an unsorted array Arr of N positive and negative numbers. Your task is to create an array of alternate positive and negative numbers without changing the relative order of positive and negative numbers.
Note: Array should start with positive number.
Example 1:
Input:
N = 9
Arr[] = {9, 4, -2, -1, 5, 0, -5, -3, 2}
Output:
9 -2 4 -1 5 -5 0 -3 2
*/

```
func main() {
	Arr := []int{-5, -2, 5, 2, 4, 7, 1, 8, 0, -8}
	i, temp := -1, 0

	for j := 0; j < len(Arr); j++ {

		if Arr[j] < 0 {
			i++
			temp = Arr[i]
			Arr[i] = Arr[j]
			Arr[j] = temp
		}
	}
	fmt.Println(Arr)
	pos, neg := i+1, 0

	for pos < len(Arr) && neg < pos && Arr[neg] < 0 {
		temp = Arr[neg]
		Arr[neg] = Arr[pos]
		Arr[pos] = temp
		pos++
		neg += 2
	}
	fmt.Println(Arr)

}
```

**Subarray with 0 sum:**

package main

import (
	"fmt"
)

/*
Given an array of positive and negative numbers. Find if there is a subarray (of size at-least one) with 0 sum.
Example 1:
Input:
5
4 2 -3 1 6
Output:
Yes
Explanation:
2, -3, 1 is the subarray
with sum 0.
*/
```
func main() {
	Arr := []int{4, 2, -54, 1, 9}
	m := map[int]int{}
	sum := 0
	flag := 0

	for i := 0; i < len(Arr); i++ {
		sum = sum + Arr[i]
		if sum == 0 || m[sum] == 0 || Arr[i] == 0 {
			flag = 1
			break
		} else {
			m[sum] = 1
			fmt.Println(m)
		}

	}
	if flag == 1 {
		fmt.Println("Yes")
	} else {
		fmt.Println("No")
	}

}
```






