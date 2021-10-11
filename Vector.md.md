# vector

![vector](https://github.com/stereomp3/note/blob/main/picture/c%2B%2B/vector01.png)

## vector特色
* 可以儲存任意類型的變數，包括使用者自定義的資料型態
* 支援隨機存取
* 尾端增刪元素很快
* 中間增刪元素比較費時

## demo01: 訪問容器成員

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

## demo02: 可變動陣列

input:
```c++
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> number;

    for(int i = 0; i < 10; i++) {
        number.push_back(i);  //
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
