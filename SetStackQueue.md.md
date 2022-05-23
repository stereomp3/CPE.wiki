## Set

#### set特色

> 跟map很像，是他的簡化版

* set 內部資料結構為一顆紅黑樹
   * 內部是有排序的資料。
   * 對於搜尋和插入操作友善( O(logn) )。
* 集合，去除重複的元素，資料由小到大排序。
* 裡面的元素不可修改，但可以插入刪除


#### set用法
> `#include <set>`
1. 創建

   * `set <類型> 變量名;`
   * `set<int> myset{1, 2, 3, 4, 5};  // 集合初始化`
   * 使用矩陣初始化: 
      * `int arr[] = {1, 2, 3, 4, 5};`
      * `std::set<int> myset(arr, arr+5);`

2. 添加或或刪除

   * `myset.insert(var)`
   * `myset.erase(var); // 可傳入值或iterator`
   * `myset.clear();  // 清空set`

3. 獲取

   * `auto it = st.find(變數);  // 取得變量的迭代器` 
   * `變量名.count(變數);  // 變數是否存在set裡面`




## Stack


#### stack特色

* **stack 和 queue都沒有支援隨機存取，所以沒有begin()和end()，也不能使用iterator做迭代**
* 只能操作頭, 不能取得中間或底下的值(根據LIFO特性)
* 在while迴圈裡面再度創立會讓資料全部清空

#### stack用法
> `include <stack>`

1. 創建

   * `stack <int> mystack;`

2. 添加或或刪除

   * `mystack.push(var)`
   * `mystack.pop();  // 移除最上層元素`
   * `myStack1.swap(myStack2) // 兩個堆疊內容互換` : 這個可以用在清空stack，創立一個空stack，需要清空就交換

3. 獲取

   * `stack.top()  // 取得最上層元素` 


## Queue


#### queue特色

* 能快速的把頭的值拿掉
* 只能操作頭跟尾, 不能取得中間的值(根據FIFO特性)


#### queue用法
> `include <queue>`

1. 創建

   * `queue <int> myqueue;`

2. 添加或或刪除

   * `myqueue.push(var)`
   * `myqueue.pop();  // 移除最上層元素`
   * `myqueue1.swap(myqueue) // 兩個queue內容互換` : 這個可以用在清空queue，創立一個空queue，需要清空就交換

3. 獲取

   * `myqueue.front()()  // 取得最前面的元素(最下面)` 


## bfs
> [詳細說明](https://mycollegenotebook.medium.com/%E5%9C%96%E7%9A%84%E8%B5%B0%E8%A8%AA-bfs-dfs-2-a5dd4b7bd701)、[程式碼](https://blog.csdn.net/weixin_30339457/article/details/97516243?utm_medium=distribute.pc_relevant.none-task-blog-2~default~baidujs_title~default-0.queryctrv4&spm=1001.2101.3001.4242.1&utm_relevant_index=3)、[思想](https://www.w3help.cc/a/202107/353154.html)、[樹的搜尋01](https://shubo.io/iterative-binary-tree-traversal/)、[樹的搜尋02](https://www.geeksforgeeks.org/tree-traversals-inorder-preorder-and-postorder/)

> 重要處理步驟，求出最小路徑(bfs)

```c++
int step = 0;
while(!q.empty()){
    int s = q.size();  // 拿到目前size()，也就是下面有多少個節點要作搜尋
    step += 1;
    while(s--){
        // 使用for迴圈，+1-1走陣列，尋找目標
    }
    q.pop();
}

```
## dfs
> [詳細說明01](https://mycollegenotebook.medium.com/%E5%9C%96%E7%9A%84%E8%B5%B0%E8%A8%AA-bfs-dfs-1-8a635ea89013)[詳細說明02](https://alrightchiu.github.io/SecondRound/graph-breadth-first-searchbfsguang-du-you-xian-sou-xun.html)


## priority_queue

> 參考網站: 
>
> https://favtutor.com/blogs/dijkstras-algorithm-cpp
> 
> https://yuihuang.com/dijkstra-algorithm/

```c++
#include<iostream>
#include<climits>
using namespace std;

int miniDist(int distance[], bool Tset[]) // finding minimum distance
{
    int minimum=INT_MAX,ind;
              
    for(int k=0;k<6;k++) 
    {
        if(Tset[k]==false && distance[k]<=minimum)      
        {
            minimum=distance[k];
            ind=k;
        }
    }
    return ind;
}

void DijkstraAlgo(int graph[6][6],int src) // adjacency matrix 
{
    int distance[6]; // // array to calculate the minimum distance for each node                             
    bool Tset[6];// boolean array to mark visited and unvisited for each node
    
     
    for(int k = 0; k<6; k++)
    {
        distance[k] = INT_MAX;
        Tset[k] = false;    
    }
    
    distance[src] = 0;   // Source vertex distance is set 0               
    
    for(int k = 0; k<6; k++)                           
    {
        int m=miniDist(distance,Tset); 
        Tset[m]=true;
        for(int k = 0; k<6; k++)                  
        {
            // updating the distance of neighbouring vertex
            if(!Tset[k] && graph[m][k] && distance[m]!=INT_MAX && distance[m]+graph[m][k]<distance[k])
                distance[k]=distance[m]+graph[m][k];
        }
    }
    cout<<"Vertex\t\tDistance from source vertex"<<endl;
    for(int k = 0; k<6; k++)                      
    { 
        char str=65+k; 
        cout<<str<<"\t\t\t"<<distance[k]<<endl;
    }
}

int main()
{
    int graph[6][6]={
        {0, 1, 2, 0, 0, 0},
        {1, 0, 0, 5, 1, 0},
        {2, 0, 0, 2, 3, 0},
        {0, 5, 2, 0, 2, 2},
        {0, 1, 3, 2, 0, 1},
        {0, 0, 0, 2, 1, 0}};
    DijkstraAlgo(graph,0);
    return 0;                           
}
```

## 參考網址
> 參考網址: [set](https://yuihuang.com/cpp-stl-set/) 、 [std-set](https://shengyu7697.github.io/std-set/) 、 [stack](https://yuihuang.com/cpp-stl-stack/)、 [queue](https://yuihuang.com/cpp-stl-queue/) 、 [priority_queue](https://yuihuang.com/cpp-stl-priority-queue/)