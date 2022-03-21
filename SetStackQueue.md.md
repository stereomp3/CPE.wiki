## Set

#### set特色

> 跟map很像，是他的簡化版

* set 內部資料結構為一顆紅黑樹
   * 內部是有排序的資料。
   * 對於搜尋和插入操作友善( O(logn) )。
* 集合，去除重複的元素，資料由小到大排序。
* 裡面的元素不可修改，但可以插入刪除


#### set用法

1. 創建

   * `set <類型> 變量名;`
   * `set<int> myset{1, 2, 3, 4, 5};  // 集合初始化`
   * 使用矩陣初始化: 
      * `int arr[] = {1, 2, 3, 4, 5};`
      * `std::set<int> myset(arr, arr+5);`

2. 添加或或刪除

   * `變量名.insert(變數)`
   * `變量名.erase(變數); // 可傳入值或iterator`
   * `變量名.clear();  // 清空set`

3. 獲取

   * `auto it = st.find(變數);  // 取得變量的迭代器` 
   * `變量名.count(變數);  // 變數是否存在set裡面`


## Stack


## Queue



> 參考網址: [set](https://yuihuang.com/cpp-stl-set/) 、 [td-set](https://shengyu7697.github.io/std-set/) 、 [stack](https://yuihuang.com/cpp-stl-stack/)、 [queue](https://yuihuang.com/cpp-stl-queue/) 、 [priority_queue](priority_queue: https://yuihuang.com/cpp-stl-priority-queue/)