**Peak Element:**

package main

import "fmt"

/*
An element is called a peak element if its value is not smaller than the value of its adjacent elements(if they exists).
Given an array arr[] of size N, find the index of any one of its peak elements.
Note: The generated output will always be 1 if the index that you return is correct. Otherwise output will be 0.
Example 1:
Input:
N = 3
arr[] = {1,2,3}
Output: 2
Explanation: index 2 is 3.
It is the peak element as it is
greater than its neighbour 2.
*/
`
package main

import "fmt"

func main() {
	A := []int{1, 2, 3, 7, 5, 10, 3}
	m := map[int]int{}

	for i := 1; i < len(A)-1; i++ {
		if A[i] >= A[i-1] && A[i] >= A[i+1] {
			m[A[i]] = i
		}
	}
	fmt.Println(m)
}
`

**Kth smallest element:**

package main

import (
	"fmt"
	"sort"
)

/*
Given an array arr[] and an integer K where K is smaller than size of array, the task is to find the Kth smallest element in the given array. It is given that all array elements are distinct.
Example 1:
Input:
N = 6
arr[] = 7 10 4 3 20 15
K = 3
Output : 7
Explanation :
3rd smallest element in the given
array is 7.
*/

func main() {
	n := []int{7, 10, 4, 3, 20, 15}
	k := 3
	//sort.Sort(sort.Reverse(sort.IntSlice(n)))    //Largest Kth element
	sort.Ints(n) //Smallest Kth element
	fmt.Println(n[k-1])
}

**Frequency in an Array:**

package main

import "fmt"

/*
Given a vector of N positive integers and an integer X. The task is to find the frequency of X in vector.
Example 1:
Input:
N = 5
vector = {1, 1, 1, 1, 1}
X = 1
Output:
5
Explanation: Frequency of 1 is 5.
*/

func main() {
	n := []int{1, 1, 1, 3, 4}
	k := 1
	freq := 0

	for i := 0; i <= len(n)-1; i++ {
		if n[i] == k {
			freq++
		}
	}
	fmt.Println(freq)
}

**Subarray with given sum:**

package main

import (
	"fmt"
	"os"
)

/*
Given an unsorted array A of size N that contains only non-negative integers, find a continuous sub-array which adds to a given number S.
In case of multiple subarrays, return the subarray which comes first on moving from left to right. 
Example 1:
Input:
N = 5, S = 12
A[] = {1,2,3,7,5}
Output: 2 4
Explanation: The sum of elements 
from 2nd position to 4th position 
is 12.
*/
```
func subarraySum(nums []int, k int) int {
    cnt, sum := 0, 0
    Map := make(map[int]int)
    Map[0] = 1
    for _, n := range(nums) {
        sum += n
        cnt += Map[sum-k]
        Map[sum] ++
    }
    return cnt
}
**or**

func main() {
	S := 12
	sum := 0
	A := []int{1, 2, 6, 7, 5}

	for i := 0; i <= len(A)-1; i++ {
		sum = A[i]
		for j := i + 1; j <= len(A)-1; j++ {
			sum = sum + A[j]
			if sum == S {
				fmt.Println(i+1, j+1)
				os.Exit(1)
			}
		}
	}
}
```
**Move all negative elements to end:**

package main

import (
	"fmt"
)

/*
Given an unsorted array arr[] of size N having both negative and positive integers. The task is place all negative element at the end of array without changing the order of positive element and negative element.
Example 1:
Input :
N = 8
arr[] = {1, -1, 3, 2, -7, -5, 11, 6 }
Output :
1  3  2  11  6  -1  -7  -5
*/

func main() {
	arr := []int{1, -1, 3, 2, -7, -5, 11, 6}
	pos, neg := []int{}, []int{}

	//sort.Sort(sort.Reverse(sort.IntSlice(arr))) //built-in fun

	for i := 0; i <= len(arr)-1; i++ {
		if arr[i] >= 0 {
			pos = append(pos, arr[i])
		} else {
			neg = append(neg, arr[i])
		}
	}
	fmt.Println(append(pos, neg...))

}



package main

import (
	"fmt"
	"sort"
)

**Union of two arrays:**

/*
Union of two arrays
Given two arrays a[] and b[] of size n and m respectively. The task is to find union between these two arrays.
Union of the two arrays can be defined as the set containing distinct elements from both the arrays. If there are repetitions, then only one occurrence of element should be printed in the union.
Example 1:
Input:
5 3
1 2 3 4 5
1 2 3
Output:
5
Explanation:
1, 2, 3, 4 and 5 are the
elements which comes in the union set
of both arrays. So count is 5.
*/

func main() {
	a := []int{1, 6, 3, 4, 5}
	b := []int{1, 2, 3}
	m := map[int]int{}

	c := append(a, b...)
	sort.Ints(c)

	for i := 0; i <= len(c)-1; i++ {
		m[c[i]] = c[i]
	}

	fmt.Println("Total union elements: ", len(m))
	for _, val := range m {
		fmt.Println(val)
	}

}

**Intersection of two Arrays:**

package main

import "fmt"

func main() {
	a := []int{1, 6, 3, 4, 5, 1, 2}
	b := []int{1, 2, 3, 4, 6, 7, 89, 9, 10, 2}
	m := map[int]int{}

	lena := len(a) - 1
	lenb := len(b) - 1

	for i := 0; i <= lena; i++ {
		for j := 0; j <= lenb; j++ {
			if a[i] == b[j] {
				m[a[i]] = a[i]
			}
		}
	}
	fmt.Println("Interesection count: ", len(m))
	fmt.Println(m)

}

OR
```
package main

import "fmt"

func main() {
	a := []int{1, 6, 3, 4, 5, 1, 2}
	b := []int{1, 2, 3, 4, 6, 7, 8, 9, 6, 5}

	ans := Intersection(a, b)

	fmt.Println(ans)
}

func Intersection(a, b []int) []int {
	ans := []int{}
	m := map[int]bool{}

	for _, val := range a {
		m[val] = true
	}
	for _, val := range b {
		if m[val] {
			ans = append(ans, val)
			m[val] = false
		}
	}
	return ans
}
```

**Reverse a string:**

package main

import "fmt"

/*
You are given a string s. You need to reverse the string.
Example 1:
Input:
s = Geeks
Output: skeeG
Example 2:
Input:
s = for
Output: rof
*/

func main() {
	s := "for"
	out := []rune(s)
	rvrs := ""

	for i := len(out)-1; i >= 0; i-- {
		rvrs = rvrs + string(out[i])
	}
	fmt.Println(rvrs)
}








