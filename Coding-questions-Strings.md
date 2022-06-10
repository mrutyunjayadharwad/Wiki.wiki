Reverse the words in strings.
```
package main

import (
	"fmt"
	"strings"
)

func main() {
	S := "i.like.this.program.very.much"

	strsplit := strings.Split(S, ".")
	fmt.Println(strsplit)
	fmt.Println(len(strsplit[1]))

	for i, j := 0, len(strsplit)-1; i < j; i, j = i+1, j-1 {
		strsplit[i], strsplit[j] = strsplit[j]+".", strsplit[i]+"."
	}
	fmt.Println(strsplit)

}

OR

func main() {
	str := "I.like.programming.very.much"
	rns := []rune(str)
	var i, j = len(rns) - 1, len(rns) - 1
	var ans string

	for j >= 0 {
		if rns[j] == '.' {
			ans = ans + string(rns[j+1:i+1]) + "."
			i = j - 1
		}
		j--
	}
	fmt.Print(ans + string(rns[0]))
}

```

Substring in a string:

```
package main

import (
	"fmt"
)

func main() {
	str1 := "GeeksForGeeks"
	str2 := "For"
	j, flag := 0, 1

	for i := 0; i < len(str1); i++ {
		if str1[i] == str2[j] {
			j++
		} else {
			j = 0
		}
		if j == len(str2) {
			fmt.Println("Substring found at position", i-j+1)
			flag = 0
			break
		}
	}

	if flag == 1 {
		fmt.Println("No substring")
	}

	/* Via function
	if strings.Contains(str1, str2) {
		fmt.Println("Substring found")
	} else {
		fmt.Println("No substring")
	}
	*/
}
```

Permutations of string:

```
package main

import "fmt"

func main() {

	str := "ABC"
	samplerune := []rune(str)
	generatePerm(samplerune, 0, len(samplerune)-1)
}

func generatePerm(samplerune []rune, left, right int) {
	if left == right {
		fmt.Print(string(samplerune), " ")
	} else {
		for i := left; i <= right; i++ {
			samplerune[left], samplerune[i] = samplerune[i], samplerune[left]
			generatePerm(samplerune, left+1, right)
			samplerune[left], samplerune[i] = samplerune[i], samplerune[left]
		}
	}
}
```
Validate IP Address:

```
package main

import (
	"fmt"
	"strconv"
	"strings"
)

func main() {
	str := "5555..555"
	fmt.Println(validate(str))
}

func validate(str string) bool {
	if len(str) > 15 {
		return false
	}
	spltstr := strings.Split(str, ".")

	if len(spltstr) > 4 {
		return false
	}

	rns := []rune(str)
	dot := 0
	for i := 0; i < len(rns); i++ {
		if rns[i] == '.' {
			dot++
		}
	}
	for i := 0; i < len(spltstr); i++ {
		i, _ := strconv.Atoi(spltstr[i])
		if i > 255 {
			return false
		}
	}
	if dot > 3 || dot < 3 {
		return false
	}
	return true
}
```
Intersection of Chars in two strings or longest subsequence present in both of them:

```
package main

import "fmt"

/*
Given two sequences, find the length of longest subsequence present in both of them. Both the strings are of uppercase.
		Example:
		Input:
		A = 6, B = 6
		str1 = ABCDGH
		str2 = AEDFHR
		Output: 3
		Explanation: LCS for input Sequences
		“ABCDGH” and “AEDFHR” is “ADH” of
		length 3.
*/

func main() {
	str1 := "ABCDGH"
	str2 := "AEDFHR"

	m := map[string]string{}

	for i := 0; i < len(str1); i++ {
		m[string(str1[i])] = string(str1[i])
	}
	fmt.Println(m)
	for i := 0; i < len(str2); i++ {
		if m[string(str2[i])] == string(str2[i]) {
			fmt.Print(m[string(str2[i])], " ")
		}
	}
}
```



