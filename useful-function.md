# vector

## demo01

input:
```c++
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> number = {10, 20, 30}; //建立容器

    for(auto n : number) {     // 利用 for range，可以循序地走訪 vector 中的元素，
        cout << n << endl;
    }
    /*for(int i = 0; i < number.size(); i++) {  // 也可以這樣寫，跟上面的效果一樣，number.size()可以取出陣列長度，跟python裡面len()用法很像
        cout << number[i] << endl;
    }*/

    return 0;
}

```
output:
```c++
10
20
30
```
<hr>

## demo02

input:
```c++
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> number;

    for(int i = 0; i < 10; i++) {
        number.push_back(i);
    }

    while(!number.empty()) {
        int n = number.back();
        number.pop_back();
        cout << n << endl;
    }

    return 0;
}
```
output:
```c++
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
```
<hr>

# string

```
```
8-35


# algorithm

* 陣列排序，尋找陣列、反轉陣列

```c++
#include <algorithm> // sort、 find
#include <iostream> 
#include <vector>
using namespace std; 

int main() { 
    vector<int> number = {30, 12, 55, 31, 98, 11, 41, 80, 66, 21};

    // 排序 
    sort(number.begin(), number.end());
    for(auto n : number) {
        cout << n << " ";
    }
    cout << endl;

    cout << "輸入搜尋值：";
    int search = 0;
    cin >> search;

    vector<int>::iterator it = find(number.begin(), number.end(), search);
    cout << (it != number.end() ? "找到" : "沒有")
         << "搜尋值" 
         << endl;

    // 反轉 
    reverse(number.begin(), number.end());
    for(auto n : number) {
        cout << n << " ";
    }
    cout << endl;

    return 0; 
}
```
output:
```c++
11 12 21 30 31 41 55 66 80 98
輸入搜尋值：22
沒有搜尋值
98 80 66 55 41 31 30 21 12 11
```



# map

```
```
# pointer

```
```
Un9、Un10



## 參考網站

[使用vector](https://openhome.cc/Gossip/CppGossip/vector1.html) <br>
[C++ 迭代器 iterator](https://crmne0707.pixnet.net/blog/post/318479072-c%2B%2B-%E8%BF%AD%E4%BB%A3%E5%99%A8-iterator) <br>
[ping不見路: STL vector效率小記](http://pingyeh.blogspot.com/2011/09/stl-vector.html) <br>
