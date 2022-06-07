Peak Element:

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
