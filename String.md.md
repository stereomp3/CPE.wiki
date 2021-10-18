# string

![](https://github.com/stereomp3/note/blob/main/picture/c%2B%2B/string.jpg)

## string用法(跟[vector](../Vector.md)差不多)

1. 創建
   * string str1;                 // 內容為空字串
   * string str2("caterpillar");  // 內容為指定的字串常量
   * string str3 = "Justin";      // 內容為指定的字串常量
   * string str4(str3);           // 以 str3 實例建立字串

2. 添加
   * str.push_back() - 新增元素至 string 的尾端，必要時會進行記憶體配置。
   * insert(str.begin(), 'a') - 新增元素至第一個

3. 刪除
   * str.pop_back() - 刪除 string 最尾端的元素。
   * erase(str.begin()+str.size()-1) - 刪除倒數第一個元素
   * str.clear() - 清空所有元素。

4. 獲取
   * 從index裡面去獲取，如上圖
   * str.at(i) - 存取索引值為 i 的元素的值，
   * str.front() - 回傳 string 第一個元素的值。
   * str.back() - 回傳 string 最尾元素的值。
5.

6. 迭代
   * str.begin() - 回傳一個 iterator，它指向 vector 第一個元素。
   * str.end() - 回傳一個 iterator，它指向 vector 最尾端元素的下一個位置（請注意：它不是最末元素）。
   * str.rbegin() - 回傳一個反向 iterator，它指向 vector 最尾端元素的。
   * str.rend() - 回傳一個 iterator，它指向 vector 的第一個元素。 // r是使用在逆向迭代器
## string邏輯判斷

```

```
8-35