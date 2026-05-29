# C++ Review

## 栈（Stack）

特点：

- 空间较小
- 由系统自动管理
- 生命周期结束自动销毁
- 速度快

例如：

```cpp
int a = 10;
```

---

## 堆（Heap）

特点：

- 空间较大
- 需要手动申请
- 使用 new 分配内存
- 需要 delete 手动释放
- 相比栈更慢

例如：

```cpp
int* p = new int(10);

delete p;
```# cpp-review
