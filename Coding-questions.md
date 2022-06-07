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

func main() {
	n := []int{3, 4, 3}
	index := 0

	for i := 0; i <= len(n)-1; i++ {
		if n[i] < n[i+1] {
			index = i + 1
		}
	}
	fmt.Println(index)
}

**Kth smallest element: **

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



