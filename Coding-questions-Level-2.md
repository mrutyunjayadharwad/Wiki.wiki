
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

func main() {
	A := []int{9, 8, 7, 6, 4, 2, 1, 3}

	A = append([]int{A[len(A)-1]}, A[0:len(A)-1]...)

	fmt.Println(A)
}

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

