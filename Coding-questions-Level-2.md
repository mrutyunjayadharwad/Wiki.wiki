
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
package main

import "fmt"

func main() {
	A := []int{1, 2, 3, 4, 5}

	//Clockwise
	A = append(A[1:len(A)], A[0])
	fmt.Println(A)

	//Anti-Clockwise
	A = []int{1, 2, 3, 4, 5}
	A = append([]int{A[len(A)-1]}, A[0:len(A)-1]...)
	fmt.Println(A)
}
```

Rotate array by given input D:
```
package main

import "fmt"

func main() {
	Arr := []int{1, 2, 3, 4, 5, 6, 7}
	d := 4
	Ans := make([]int, len(Arr)-1)
	Ans = append(Arr[d:len(Arr)], Arr[0:d]...)
	fmt.Println(Ans)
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
OR
https://go.dev/play/p/8fJK_rjpJTl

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
**Largest contiguous sub array:**

```
package main

import "fmt"

func main() {
	Arr := []int{-6, -2, 3, -4}
	max := Arr[0]
	cur := 0

	for i := 0; i < len(Arr); i++ {
		cur = cur + Arr[i]
		if cur > max {
			max = cur
		}
		if cur < 0 {
			cur = 0
		}
	}
	fmt.Println(max)
}
```

**Maximum product sub array:**

```
package main

import (
	"fmt"
	"os"
)

func main() {
	Arr := []int{-2, -40, 0, -2, -3}
	max := Arr[0]
	prd := 1

	for i := 0; i < len(Arr); i++ {
		if Arr[i] == 0 && i == 0 {
		} else if Arr[i] == 0 {
			fmt.Println(max)
			os.Exit(1)
		} else {
			prd = prd * Arr[i]
			if prd > max {
				max = prd
			}
		}
	}
	fmt.Println(max)
}
```

**Factorial of number:**

```
package main

import "fmt"

func main() {
	N := 25
	fac := 1

	for i := N; i >= 1; i-- {
		fac = fac * i
	}

	fmt.Println(fac)
}
```

**Longest subsequence in an Array:**

package main

import "fmt"

/*
Given an array of positive integers. Find the length of the longest sub-sequence such that elements in the subsequence are consecutive integers, the consecutive numbers can be in any order.
Example 1:
Input:
N = 7
a[] = {2,6,1,9,4,5,3}
Output:
6
Explanation:
The consecutive numbers here
are 1, 2, 3, 4, 5, 6. These 6
numbers form the longest consecutive
subsquence.
*/
```
func main() {
	Arr := []int{1, 9, 3, 10, 4, 20, 2}
	lis := make([]int, len(Arr))
	max := 0

	for i := 0; i < len(Arr); i++ {
		lis[i] = 1
	}

	for i := 1; i < len(Arr); i++ {
		for j := 0; j < len(Arr); j++ {
			if Arr[i] > Arr[j] && lis[i] < lis[j]+1 {
				lis[i] = lis[j] + 1
			}

		}

	}
	for i := 0; i < len(lis); i++ {
		if lis[i] > max {
			max = lis[i]
		}
	}
	fmt.Println(max)

}
```

**Maximum sum in configuration:**

Given an array(0-based indexing), you have to find the max sum of i*A[i] where A[i] is the element at index i in the array. The only operation allowed is to rotate(clock-wise or counter clock-wise) the array any number of times.

Example 1:

Input:
N = 4
A[] = {8,3,1,2}
Output: 29
Explanation: Above the configuration
possible by rotating elements are
3 1 2 8 here sum is 3*0+1*1+2*2+8*3 = 29
1 2 8 3 here sum is 1*0+2*1+8*2+3*3 = 27
2 8 3 1 here sum is 2*0+8*1+3*2+1*3 = 17
8 3 1 2 here sum is 8*0+3*1+1*2+2*3 = 11
Here the max sum is 29 

```
package main

import "fmt"

func main() {
	Arr := []int{8, 3, 2, 1}
	sum, w := 0, 0

	for i := 0; i < len(Arr); i++ {
		sum = sum + Arr[i]
		w = w + i*Arr[i]
	}
	fmt.Println("Sum=", sum, "Wegihted=", w)

	maxSum := w
	for rot := 0; rot < len(Arr); rot++ {
		w = w + Arr[rot]*(len(Arr)-1) - (sum - Arr[rot]) // w= w+3*2-(6-3)

		fmt.Println(w)
		if w > maxSum {
			maxSum = w
		}
	}
	fmt.Println("Maxsum=", maxSum)
}

or

package main

import "fmt"

func main() {
	Arr := []int{8, 3, 2, 1}
	sum, w := 0, 0

	for i := 0; i < len(Arr); i++ {
		sum = sum + Arr[i]
		w = w + i*Arr[i]
	}
	fmt.Println("Sum=", sum, "Wegihted=", w)

	maxSum := w
	for rot := 0; rot < len(Arr); rot++ {
		w = w + Arr[rot]*(len(Arr)-1) - (sum - Arr[rot]) // w= w+3*2-(6-3)

		fmt.Println(w)
		if w > maxSum {
			maxSum = w
		}
	}
	fmt.Println("Maxsum=", maxSum)
}
```

minimum jumps to reach end of an Array:

```
package main

import (
	"fmt"
	"math"
	"os"
)

func main() {
	Arr := []int{1, 3, 5, 8, 9, 2, 6, 7, 6, 8, 9}
	n := len(Arr)
	jumps := make([]int, n)
	var i, j int

	if Arr[0] == 0 || len(Arr)-1 == 0 {
		fmt.Println("No Input hence program exited")
		os.Exit(1)
	}

	jumps[0] = 0

	for i = 1; i < len(Arr); i++ {
		jumps[i] = math.MaxInt32
		for j = 0; j < i; j++ {
			if i <= j+Arr[j] && jumps[j] != math.MaxInt32 {
				jumps[i] = int(math.Min(float64(jumps[i]), float64(jumps[j]+1)))
				break
			}
		}
	}
	fmt.Println(jumps[len(jumps)-1])
}
```

**Find triplets in an array which sums upto given value:**

```
package main

import (
	"fmt"
	"os"
	"sort"
)

func main() {
	Arr := []int{1, 2, 4, 3, 6}
	X := 10
	low, high := 0, 0

	sort.Ints(Arr)

	for i := 0; i < len(Arr); i++ {
		y := X - Arr[i]
		low = i + 1
		high = len(Arr) - 1
		for low < high {
			if Arr[low]+Arr[high] == y {
				fmt.Println("Triplets found")
				fmt.Println(Arr[i], Arr[low], Arr[high])
				os.Exit(1)
			} else if Arr[low]+Arr[high] > y {
				high--
			} else if Arr[low]+Arr[high] < y {
				low++
			}
		}
	}
	fmt.Println("No triplets found")
}
```

**Smallest positive missing number:**

```
package main

import "fmt"

func main() {
	Arr := []int{0, -10, 1, 3, -20}
	m := map[int]int{}

	for i := 0; i < len(Arr); i++ {
		if Arr[i] > 0 {
			m[Arr[i]] = m[Arr[i]] + 1
		}
	}
	fmt.Println(m)
	for i := 1; i <= len(m)+1; i++ {
		if m[i] == 0 {
			fmt.Println("Smallest missing number= ", i)
		}
	}
}
```

**Array Subset of another array:**

package main

import "fmt"

/*
Given two arrays: a1[0..n-1] of size n and a2[0..m-1] of size m. Task is to check whether a2[] is a subset of a1[] or not. Both the arrays can be sorted or unsorted.
Example 1:
Input:
a1[] = {11, 1, 13, 21, 3, 7}
a2[] = {11, 3, 7, 1}
Output:
Yes
Explanation:
a2[] is a subset of a1[]
*/
```
func main() {
	a1 := []int{1, 2, 3, 4, 5, 6}
	a2 := []int{1, 2, 4}
	m := map[int]int{}
	count := len(a2)

	for i := 0; i < len(a1); i++ {
		m[a1[i]] = a1[i]
	}

	for i := 0; i < len(a2); i++ {
		if m[a2[i]] == a2[i] {
			count--
		}
	}
	if count == 0 {
		fmt.Println("Array is subset of each other")
	} else {
		fmt.Println("Array is not subset of each other")
	}
}
```

**Majority Element in an Array:**

package main

import "fmt"

/*
Given an array A of N elements. Find the majority element in the array. A majority element in an array A of size N is an element that appears more than N/2 times in the array.
Input:
N = 5
A[] = {3,1,3,3,2}
Output:
3
Explanation:
Since, 3 is present more
than N/2 times, so it is
the majority element.
*/
```
func main() {
	A := []int{3, 2, 1, 3, 3, 2, 2, 8}
	maxoc := len(A) / 2
	m := map[int]int{}
	max := 1

	for i := 0; i < len(A); i++ {
		m[A[i]] = m[A[i]] + 1
		if m[A[i]] > max && m[A[i]] >= maxoc {
			max = A[i]
		}
	}
	fmt.Println(m)
	if max == 1 {
		fmt.Println("No majority element")
	} else {
		fmt.Println("Majority element: ", max)
	}

}
```

**Wave Array:**

arrange the elements into a sequence such that arr[1] >= arr[2] <= arr[3] >= arr[4] <= arr[5].....

package main

import "fmt"

/*
Given a sorted array arr[] of distinct integers. Sort the array into a wave-like array and return it
In other words, arrange the elements into a sequence such that arr[1] >= arr[2] <= arr[3] >= arr[4] <= arr[5]...
Input:
n = 6
arr[] = {2,4,7,8,9,10}
Output: 4 2 8 7 10 9
Explanation: Array elements after
sorting it in wave form are
4 2 8 7 10 9.
*/
```
func main() {
	Arr := []int{1, 2, 3, 4, 5}
	i := 0

	for i+1 < len(Arr) {
		Arr[i], Arr[i+1] = Arr[i+1], Arr[i]
		i += 2
	}

	fmt.Println(Arr)
}
```
Leaders in Array:

```
package main

import "fmt"

func main() {
	Arr := []int{16, 17, 4, 3, 5, 2}

	max := Arr[len(Arr)-1]
	fmt.Println(max)
	for i := len(Arr) - 2; i > 0; i-- {
		if max < Arr[i] {
			max = Arr[i]
			fmt.Println(max)
		}

	}
}
```
Find second largest integer in an Array:

```
package main

import "fmt"

func main() {
	Arr := []int{3, 4, 66, 2, 8, 9, 43}

	first := Arr[0]
	second := 0

	for i := 1; i < len(Arr); i++ {
		if Arr[i] > first {
			second = first
			first = Arr[i]
		}else if second<Arr[i] {
			second=Arr[i]
		}
	}

	fmt.Println(second)

}
```



