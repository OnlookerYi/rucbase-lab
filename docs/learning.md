#### 1. atomic 与 mutex
```c++
    std::atomic<page_id_t> fd2pageno_[MAX_FD]{}; 
```
- 用atomic 保证原子操作， 因为有多个进程可能修改 fd2pageno_[some_index]的值

#### 2. off_t -> 宏定义宏联动
```c++
#if defined _FILE_OFFSET_BITS && _FILE_OFFSET_BITS == 64
# define __USE_FILE_OFFSET64	1
#endif
```
```c++
#ifndef __off_t_defined
# ifndef __USE_FILE_OFFSET64
typedef __off_t off_t;
# else
typedef __off64_t off_t;
# endif
```
- 通过一个定义_FILE_OFFSET_BITS来操控整个数据结构，进行模式切换。
- 定义实现隐藏，保留语义，防止定义发生在函数内部，或者散落在各处， 只需要语义保持一致，这样函数的语义也清晰，和数据的内部实现隔离。
- 构建了一整套语义体系，不然C++里面的unsigned int, char 这些语义区分弱
- 实现定义隐藏，语义差异提升，ABI集中实现定义。这个时候代码本身的定义就有“说明文档”的语义了。
- 新旧系统兼容性问题


#### path2fd fd2path 文件路径 和 句柄 映射
- 用`映射存在`表征`文件开关`


#### LRUReplacer pin unpin victim
- pin -> 使用中`固定`, 从`LRUlist候选队列`里`删除`
- unpin -> 刚使用完`释放`, 符合`最近使用过`, 直接放`LRUlist队尾`
- victim -> 候选队列里面的`队头`, 符合`最近最久未使用`

#### std::scoped_lock 与  RAII 思想
- 资源管理和对象的生命周期绑定，Resource Acquisition is Initialization.
- 类实例内的一把锁，各个scoped_lock利用一把锁的引用，来管理资源调度，避免并发问题，同时内部又实现了死锁避免算法
