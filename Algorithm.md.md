# algorithm

## demo01: 陣列排序、尋找陣列、反轉陣列

input:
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

    // 尋找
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

<hr>

## demo02: 尋找首個偶數

input:
```c++
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> number = {11, 12, 21, 30, 31, 41, 55, 66, 80, 98};

    auto p = find_if(number.begin(), number.end(), [] (int n) { return n % 2 == 0; });  // return 判斷條件，符合就回傳

    if(p != number.end()) {  // 如果p在陣列裡，就打印
        cout << *p << endl;
    }
    else {
        cout << "no odd" << endl;
    }

    return 0;
}

```

output:
```c++
12
```

> 如果想要尋找多個偶數，可以用vector的迭代功能和erase，打印所有偶數(但erase會刪除到原先的矩陣)
```c++
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> number = {11, 12, 21, 30, 31, 41, 55, 66, 80, 98};

    for(vector<int>::iterator it = number.begin(); it != number.end(); it++){
        auto p = find_if(number.begin(), number.end(), [] (int n) { return n % 2 == 0; });
        if(p != number.end()) {
            cout << *p << endl;
            number.erase(p);
        }
        else {
            cout << "no odd" << endl;
        }
    }
    return 0;
}
```

<hr>
