**Mercari:**

/*
We are building a word processor and we would like to implement a "word-wrap" functionality.

Given a list of words followed by a maximum number of characters in a line, return a collection of strings where each string element represents a line that contains as many words as possible, with the words in each line being concatenated with a single '-' (representing a space, but easier to see for testing). The length of each string must not exceed the maximum character length per line.

Your function should take in the maximum characters per line and return a data structure representing all lines in the indicated max length.

Examples:

words1 = [ "The", "day", "began", "as", "still", "as", "the",
          "night", "abruptly", "lighted", "with", "brilliant",
          "flame" ]

wrapLines(words1, 13) "wrap words1 to line length 13" =>

  [ "The-day-began",
    "as-still-as",
    "the-night",
    "abruptly",
    "lighted-with",
    "brilliant",
    "flame" ]


```
package main

import (
	"container/list"
	"fmt"
)

func main() {
	var words = []string{"The", "day", "began", "as", "still", "as", "the", "night", "abruptly", "lighted", "with", "brilliant", "flame"}
	wrap_words(words, 10)
}

func wrap_words(words1 []string, length int) {
	var x list.List

	var currentWord, word string

	currentWord = words1[0]
	i := 0

	for i = 1; i < len(words1); i++ {
		word = words1[i]
		if len(currentWord)+len(word)+1 <= length {
			currentWord = currentWord + "-" + word
		} else {
			x.PushBack(currentWord)
			currentWord = word
		}
	}
	if i == len(words1)-1 {
		x.PushBack(currentWord)
	}

	for e := x.Front(); e != nil; e = e.Next() {
		fmt.Println(e.Value.(string))
	}
}
```

**F5 Networks:**

1. Implement stack in go lang.
2. Add lists
 List1 =[1,9,3,4]
 List2 =[  2,3,4]
output should come 2168
3. Implement go concurrency

Array = [1,2,3,4,5,6,7,8,9]

write a two functions to print even and odd.
use go concurrency to print array as it is.
Ans:
https://go.dev/play/p/_WkedVo1GDM
or 
https://go.dev/play/p/EobyGHa_39S

**Allstate:**

1. Reverse  words in string.
1. Two lists and find element not intersection.

**PayPal:**

1. Contexts in Golang
2. Defer and recover function
https://go.dev/play/p/Ez7UnCIka7E
3. Right view of Binary tree
4. Print even odd of array sequentially using go routines.
https://go.dev/play/p/OIovXkV3Sqr
5. Find kth largest element in an Array.

**Zebra:**

1. Domen set
2. Context in Kubernates
3. Second largest in Array.
4. GCP deployment

**Radyssys:**

First Round:
1. Write program to implement channels for Producer and consumer.
2. Check if linked list has cycle in it or not.
3. Deployment and Domain Set in Golang.
4. Networks in docker.


Second round:
1. Stock buy n sell
2. binary search
3. Producer consumer in go.
4. maps

EPAM Systems:

First Round:
1. Data Types in Go?
2. Go Data types which are not in other Languages
ans: Go, Slice, Chan, defer, recover, Select
3. Explain the for variants. Explain operators and explain Statements. 
3. Go routines and how you check 3rd element if you are sending 5 values to chan.
4. Differences between HTTP1.0 and HTTP1.1 and HTTP comes under which protocol?
5. Other protocols you have used other than HTTP.
6. What is Docker multiple images. Basic functionalities/Keywords in Docker.
7. What are the differences in ADD, COPY in docker.
8. What is aggregate in MongoDB, and lookup in MongoDB.
9. What are the data types used in Postgres. and What are the indexing  used in Postgres.
10. What is SDLC, Explain the stages you have worked in SDLC. Agile?
11. Differences between Monolithic and MicroServices architecture.

Second Round:
1. Guess the outputs.

A. map declarations 
```
 var m1[string]string, // Declares m1 as nil map. Need to use Make function to initialize otherwise runtime error as cant assign to nil map.
 m2:=make(map[string]string,0) //declares m2 as a non-nil map with an initial capacity of 0.
 m3:=map[string]string{} //declares m3 as a non-nil empty map, initialized and ready to use.
```
B. fix the go routine program where he had asked me to put the lock.

C. 
```
a:=make([]int,2,2)
   b:=a[:1]
   fmt.Println(a,b)
   b=append(a,b) // guess the output
   a[0]=1
   b=append(a,b) 
   fmt.Println(a,b) // guess the output
```
D. 
```
type MyErr struct{
   Msg string
   err Error
   code int
}

func main(){
var err error
var myer *MyErr
fmt.Println(err==nil) //guess the output
fmt.Println(myer==nil)//guess the output
err=myer
fmt.Println(err==nil)// guess the output
}
```
In order to use err=myer we should make use of the below function.
ans:
``` 
func (e *MyErr) Error() string {
	return e.Msg
}
```
To convert Err to MyErr variable use below code
```
if myerFromErr, ok := err.(*MyErr); ok {
}
```
how you print the error of type MyError

E. What will be the output of this fmt.Println(len("世界")) and explain why.

F. close(ch)
 fmt.Println(<-ch) // Guess the output.
Ans: You can recieve the channel still if its closed. If its int channel then it will print default value as 0.

2. What are the data types in Go.
3. Differences between byte and rune.
4. How to convert string to rune.
ans: rns:=[]rune(Str)
5. How you find the value in map.
ans:  if v,found:=m["A"];found{
}
6. How do you check whether channel is closed.
close(ch)
ans: if v,ok:=<-ch;!ok{
}
6. cast empty interface to int type
ans:
var i interface{}
var ii int
ii=i.(int)
7. What are the differences between mutex and RWmutex.
8. If application is responds correctly sometimes and after sometimes it just restarts. What might be the problem.
One of the answer is Memory leak and explain how you handle the memory leak.
9. Questions on go profiling.
10. How to get memory dump in Go/Linux.
11. How do you select the databases.
Ans: CAP theorem and ACID priniciples.
12. What are the isolation levels in DB.
13. Explain the advantage of Serializable Isolation level.
14. How to lock specific rows in Table.
Ans: Select ... for Update or Select ... for Share;
15. What are the tools we can use for performance issues.
16. How do you see execution plan for SQL.
Ans: Explain 
17. What are the communication protocols.
18. What is web socket.
19. What is GRPC and explain advantages of it.
20. What is agile. Its advantages and disadvantages.

3rd Round(Techno/Managerial Round):
1. Write a program to find longest substring in string.
Ex: abcabcdd output:3
pwwkew output:3
2. Differences between GRPC and REST and advantages.
3. Explain Authentication and Authorization of your project.
4. Explain the agile process your follow, Reviewers and how you deploy.
5. Explain how you design your requirements.
6. Explain the databases you used in your project.

Persistent Systems:
1. Can we run go routines Parallel. Ans: Yes.
2. Networks in Docker
3. Why docker containers are called light-weight containers.
3. Advantages of Go lang compared to other languages.
4. Guess the output
```
package main
import "fmt"

func main() {​​
    var quit chan bool
    go func() {​​
        for {​​
            select {​​
            case <-quit:
                fmt.Println("quit")
                return
            default:
                fmt.Println("default")
            }​​
        }​​
    }​​()
    quit <- true
}
```

output: Default and timeout.

5. Write a program to print the Capital and Lower case characters to print sequentially
https://go.dev/play/p/9BauDSW3S2v
6. How docker file is written and what are the differences between CMD and Entrypoint.
7. Differences between GRPC and REST
8. Networks in Docker?
9. How do you communicate between two micro services.
10. What is the retention period for keeping messages in kafka. Ans: 168 hours or 7 days.
11. Differences between HTTP1.0 and HTTP2.0
12. K8s Architecture

VMWare:
First Round:
1. Write a program to check if a number is divisible by 4 and 6
a. If it's divisible by 4 print fizz
b. If it's divisible by 6 print buzz
c. if it's divisible by 6 and 4 print fizzbuzz.
2. How go code compiles.
3. What happens when you run go run build and go run main.go
4. Is it mandatory to have file name as main.go
5. How you make sure the code in your system is available to everyone. Ans: Deploy.
6. Questions on Docker run and Docker build

Second Round:
1. How you have achieved the Authentication and Authorisation in your project.
2. Given rotated Array, Find the target. Ans: Use Binary Search
3. Given n:=2 or any value find the balanced paranthesis.
ex: n=1 (), n=2 ()()(()) etc 
4. For Kanban board design and explain API Contracts.
5. Design Data base tables for Kanban board.


F5 Networks:
Screening round with Manager.

1. Go routines and channels. Use Cases.
2. How do you monitor go routines memory, CPU.
3. External packages used in go.
4. Automation tools used in your application
5. CICD tools?
6. How you commit multiple commits in single branch: Ans: Squash.
7. How do you Pull other changes and push to master.
8. SSL Certificate.
9. How many layers in OSI Model, and explain.
10. Context in Go
11. What you do with Dockers, K8s

Mindera: Screening Round with Lead.

1. What is difference between Observability and Monitoring.
2. Explain load testing in your project.
3. Explain how you develop and integration testing.
4. Questions on how u did High level Design and Low level Design.

PureStorage: 
First Round:
1. Time Complexity for iterating through Sets for all functions(Insert,Remove,Iterate,lookUp).
2. Implementing List and deleting one item in large List. Ans: Replace with last item.
3. Make use of Array and Map. Make sure all functions have O(1).

ZopSmart:
1. Why Go preferred over other languages.
2. Write a program to calculate the areas of rectangle and circle. PrintArea() function should print the Area depending on the shape we have given.
3. Guess the output.
package main
import "fmt"
func appen(arr []int, val int) {
	arr = append(arr, val)
}
func main() {
	var arr []int
	appen(arr, 0)
	fmt.Println(arr[0])
}

Sedin Technologies:
1. Write a 5 Go routines to do following.
// g1 print 1 to 5 and call go routine 2
// g2 print 6 to 10 and call go routine 3
// g3 print 11 to 15 and call go routine 1
// g1 print 16 to 20 and call go routine 2
// g2 print 20 to 25.
2. Write a program to showcase use of Interfaces.
3. Go Advantages compared to other languages.

IBM:
1. What are the different class loaders in Java.
2. Swap the variables in an Array.
3. Write a go routine program to produce and consume using channels.
4. Sort the map based on values.
Muttu=100
Neetha=200
Arun=50
Output:
Arun=50
Muttu=100
Neetha=200
5. How you change the container image to new jar version if its running.
Ans: docker ps; docker stop; docker rm; 
6. How you take the logs of docker containers.
Docker logs <container-name> >> mylogs.logs
7. How you take the first 100 lines of logs and also how you tail the logs continuosly.
docker logs <container-name> --tail 100 and docker logs <container-name> --tail 0 -f
8. How do you parse boolean
ans:strconv.Formatbool(b)

Oracle:

1. 3 tables(Customer, transactions and Country). Write a SQL query to calculate total commission based on the commission according to
countrywise. Write using Join.
2. Guess the output where he had given some typescript code.
3. Write a program in go to remove duplicate characters in string
Ex: aabdd output: abd
https://go.dev/play/p/_x6BsY9pihu
4. Explain the logic how you implement LRU Cache in Go.

Altimetrik:
First Round:
1. Did you use GRPC in your project and write simple Proto files. and Advantages of GRPC.
2. What is the error code for bad data. Ans:400 bad request.
3. What is the difference between Git Fetch and Git pull.
4. Write a Program to reverse a string using runes and without using runes.
Without using Runes: https://go.dev/play/p/NFZdISW8Ip5
5. Write a go routines program to Produce and Consume.
6. How do you lock the variables in go Routines.
7. Differences between Postgress and SQL.
8. Explain about agile process in your project.

Second Round:
1. Why do you prefer GoLang compared to other languages.
2. Explain how do you deploy your application.
3. If you have 1 billion records in Database how do you fetch them fast in GoLang.
4. What if you want to put 1 billion records into front end. Ans: Pagination
5. How do you start reading the kafka topic messages from beginning if you are in the middle.
Ans: Kafka Consumer API: You can set the auto.offset.reset configuration to "earliest" before restarting your consumer. This will make the consumer start from the earliest offset for each partition.
6. Whats the command to check the logs of Microservices in K8s.


Hunger Station:

1st Round(Screening round with HR):
1. What are indexes and differences between clustered indexes and non clustered indexes.
2. SOLID Principles and Design patterns.

2nd Round(Techincal round with Manager):
1. Write a sql query to fetch the below output
Users:
Id.  name  recommended_by
1.   ABC.  null
2.   BCD.   1
3.   EFG.   2
4.   HIJ.  null

output:
Id.  name  recommended_by
1.   ABC.  null
2.   BCD.   1
3.   EFG.   2

2. Write a code to showcase PayOrder() and your code should have split payment methods example cash:50 Credit Card: 50 and Wallet:50
3. What is Thread and GoRoutine.
4. What is CircuitBreaker design pattern.
5. What is Eventual Consistency.
6. What is context.
7. What is SOLID Principles and Design patterns and explain few design patterns you have come across.
8. What parameters you consider to convert monolithic to microservices architecture.
9. What is cache-aside and cache-through

Ericsson:

First Round:
1. How do you deploy servers
2. How do you communicate between servers.
3. What are services in K8s.
4. If there are billion records then how you sume those records in Go.
Ans: Use 100 goroutines to fetch the records and find sum.
Devide the records into chunks and wrote logic for deviding them as chunks.
5. Write Producer and Consumer go routine program.

Second Round:
1. Write simple Docker file for Hello World.
2. Why Docker is used.
3. If there are two functions are accessing same topic in kafka and wants to read messages simultaneously then how would you do.
Ans: Consumers should be on same consumer group and also you can subscribe the topic at same time.
4. What kind of K8s YAML files you have used.
5. Can we create .exe file of Go in linux and run it on Windows.
Ans: Yes. By changing the GOOS in env variables.
6. Write Go routine program to produce values and receive it in Main(). Use channels.
https://go.dev/play/p/y6tnB0sHRMY
7. Write a Binary Search in Go.
https://go.dev/play/p/AyZqkqYvrvs
8. What is Stateful set and Daemonset.

Wallmart:

First Round:
1. What are the differences between GoRoutine and Threads
2. Advantages of Concurrency over MultiThreading.
3. Write a Go program to print even or odd using two go routines.
4. Find the eqiuilibrium in an Array 
Input: Arr[1, 4, 1, 2, 2] Output: 2 where 1 is the equilibrium, left array:1+4 and right Array: 1+2+2
Input: Arr[5, 1, 1, 2, 1] Output:1 where 1 is the equilibrium, left Array:5 and Right Array:1+1+2+1
Ans: https://go.dev/play/p/Ti6w-7h_DOa
5. What is REST.
6. Did you use SQL and NoSQL DBs

Second Round:
1. Write a go routine program to sum the rows using Go routines and print the result in same order as input.
Input:
Arr := [][]int{
		{0, 1, 2, 3},
		{4, 5, 6, 7},
		{8, 9, 10, 11},
		{12, 13, 14, 15},
	}
Output:{6,22,38,54}
2. Write a program to implement net/http handler interface.

Encora:
First Round:
1. Write a stack program in Go.
2. Why Go is used other than all languages.
3. Do you know Generics.
4. DBs you have used in your project.

Second Round:
1. Why might you use a race detector?
2. Why might you use an ellipsis?
3. Can we return the multiple value?
4. If you come across a function that is returning 10 values, how might you improve that?
5. Why might you use a _ (underscore) for an import?
6. Why might you use a string pointer vs a string in a json model?
7. What do you use a defer function again?
8. Is there anything you have to watch out for in defer?
9. When might you get a panic? How do you recover from them?
10. If you get a panic in production, how will you go about fixing or investigating that?
11. Have there been times where you have found a function hard to unit test, how did you resolve that?
12. When unit testing code that does an http requst, how do you test that?
- Is there any unit testing lory that you might use?
13. Why might you use mutex.loc and mutex.unlock?
14. When you try to write to a map with multiple thread and you did not have that mutex.loc and
mutex.unlock what would you do?
15. Have you used frameworks in go, such as gorm or chi, have you used them before? what do you like or
dislike about them?
16. Have you used build pipelines/continuous intergration before such as Jenkins or Github actions?
(We use a bit of a mix bit bucket &amp; github actions)
17. What has been the most exciting piece of work that you did and why?
18. What is your approach when you disagree with a solution by other engineers and what if it&#39;s your tech
lead that you disagree with?
19. What is your approach to staying productive and collaborative in the remote work environment?
20. When and how do you reach out for help?
21. How do you make sure you don&#39;t get stuck for too long?
22. When reviewing another developer&#39;s code, what do you look for

Wissen Technology:
1. How much space does it take
type MyStruct struct {
    myBool  bool
    myFloat float64
    myInt   int32
}
and
type MyStruct struct {
    myFloat float64
    myBool  bool
    myInt   int32
}
2. Write a code to generate a JWT Token.
3. Write a code to implement Stack.
4. How do you swap variables in Go.
5. What is buffered channel and unbuffered channel in Go.
6. How do you synchronise between Go routines.
7. What is function closure in Go.
8. Write a code to implement panic and recover in Go.

NetApp:
Screening Round:
1. Explain the tech stack you have used in Uber.
2. How do you deploy, test and tools you have used.
3. What is your role and responsibilities.
4. Tell few commands you have used in Kubernates.
5. How do you see errors of pods, which K8 command do you use?
6. What is persistent and non-persistent volumes in K8s.
7. Differences between container and Pod.
8. Difference between Array and Slice.
9. Difference between Map and List.
10. What is Gin
11. Basic HTTP methods you used in REST.
12. Give few examples of HTTP error codes.
13. Guess the outputs.

1. func main() {
	for index := 0; true; index++ {
		fmt.Println("Welcome")
		break
	}
}

2. https://go.dev/play/p/6Hir2xjD8jb

Netapp First Round:

1. Assignment
Thank you for considering a position with the Astra team at NetApp! We thoroughly enjoyed our recent phone conversation. Before we proceed with the next interview, we would like you to complete a small programming task to better evaluate your suitability for this position.

This task aims to assess your skills and can be completed within a reasonable timeframe. You are encouraged to use ChatGPT for assistance. Please note that the task may not directly reflect the work you would be doing on the team.

Your task is to create an API server that defines a Kubernetes application by namespace and performs backups of the application's resources, such as PVC, Pod, ReplicaSet, Deployment, ConfigMap, and other relevant resources for your test application. The restored application does not need to be fully functional.
To test your application, please use the ‘mariadb’ application:

helm repo add bitnami https://charts.bitnami.com/bitnami

helm install --create-namespace -n test-mariadb mariadb --set auth.rootPassword=secret,auth.database=db bitnami/mariadb

Your service should support the following three operations:

1. Define the Application: This endpoint should create an internal representation of an existing application (in this case, mariadb) by referencing the namespace that contains the application's resources. The response should return an ‘app_id’ to be used as input for backup creation.

   Example:  curl -X PUT -d '{"namespace":"mariadb", "name":"my mariadb application"}' http://localhost:8080/application/

   Note: For simplicity, an application is defined by a single namespace.

2. Make a Backup of the Application: This endpoint should create a backup of the application, including PVC, Pod, ReplicaSet, Deployment, ConfigMap, and other relevant resources if needed.

   Example: curl -X PUT -d '{"app":"<app id>"}' http://localhost:8080/backup/

3. Restore a Backup: This endpoint should restore a backup into a given namespace.

   Example: curl -X PUT -d '{"namespace":"mariadb", "backupId": "<backup_id>"}' http://localhost:8080/application/

Please create a Dockerfile for this service.

Tips (not required):

- You can use Docker Desktop or Minikube for Kubernetes.

- If it simplifies the solution, feel free to save the backup on the filesystem.

Please provide an archive containing the source code, Dockerfile, and build instructions for the described application. It's important to note that we don't expect a fully implemented solution. As mentioned earlier, you can use ChatGPT to draft and expand the solution based on your background and experience. You can outline missing pieces as mock implementations or add comments where preferred.

We are looking for a solution that demonstrates your ability to develop quality code with associated documentation. Feel free to add comments to the code, highlighting any missing or potential future improvements. We are excited to see what you can accomplish!

You have three (3) calendar days from now to submit your results.  After we receive the archive, we’ll schedule another phone interview with you to discuss your application.

Solution:
**https://github.com/mrutyunjayadharwad/K8sBackup.git**

Netapp Second Round:
1. Given a file find out the unique HTTP methods using linux command and also write Go Code.

Server.log
1992/10/01 200 GET /Accounts/
1992/10/01 200 GET /Accounts/gdfhsdbhsd
1992/10/01 200 GET /Accounts/12345
1992/10/01 200 DELETE /Accounts/465y565
1994/10/01 200 PUT /Accounts/465y565
1995/10/01 200 POST /Accounts/465y565
1997/10/01 200 DELETE /Accounts/465y565

Linux Command:
grep -oE '^[0-9]+/[0-9]+/[0-9]+ [0-9]+ (GET|PUT|DELETE|POST)' Server.log | cut -d' ' -f3 | wc -l  

Go Code:
https://go.dev/play/p/eznQrh-A_7-

2. Fix the below code
for(i=1;i<=20;i++){
    else if(i%3===0){
        console.log("Fizz");
    }else if(i%5===0){
        console.log("Buzz");
    }else if (i%5===0&&i%3===0){
    console.log("FizzBuzz");
    }else{
        console.log(i);
    }
}

Solution:
Need to check first if (i%5===0&&i%3===0)

3. Fix the code 

import (
	"fmt"
	"sync"
	"time"
)

func printer(wg *sync.WaitGroup, arg int) {
	defer wg.Done()
	time.Sleep(2 * time.Second)
	fmt.Println(arg)
}

func main() {
	wg := &sync.WaitGroup{}
	var i int
	for i = 0; i < 10; i++ {
		go func() { printer(wg, i) }()
		wg.Add(1)
	}
	wg.Wait()
}

Output is:
10
10
10
10
10
10
10
10
10
10

Expected should be:
9
8
7
6
5
4
3
2
1
0

Fix is:
func printer(wg *sync.WaitGroup, arg int) {
	defer wg.Done()
	time.Sleep(2 * time.Second)
	fmt.Println(arg)
}

func main() {
	wg := &sync.WaitGroup{}
	for i := 0; i < 10; i++ {
		wg.Add(1)
		go func(i int) {
			printer(wg, i)
		}(i)
	}
	wg.Wait()
}

4. complete the code. Write reverseRunes
func main() {
	runes := []rune("abcdefg")

	fmt.Println(string(reverseRunes(runes)))
}

Solution:
func reverseRunes(rns []rune) []rune {
	for i, j := 0, len(rns)-1; i < j; i, j = i+1, j-1 {
		rns[i], rns[j] = rns[j], rns[i]
	}
	return rns
}

5. Define two different structs A and B, that both have a function "Name() string". Create a function "printName" that can take either of these structs as input and print their name.

Solution: https://go.dev/play/p/aCVc027XAaz

Inflobox:
1. Write code to check valid parentheses.
2. Write code to find longest substring in string without duplicate characters.
3. Guess the output.
https://go.dev/play/p/IaWJI58pbWe
















