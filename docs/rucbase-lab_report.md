# 《数据库系统实验》课程设计报告


| 题目：|RUCBase 实验配置与存储管理（Lab 1：存储管理）|||
|---|---|---|---|
| 姓名 | 学号 | 班级 | 分工 |
| 欧阳明威 |24325223 |计算机(6)班| 独立完成子任务1.1 1.2 1.3 |

提交时间：2026年12月27日

**github链接**:
[github项目链接](https://github.com/OnlookerYi/rucbase-lab)
[实验报告md文件链接](https://github.com/OnlookerYi/rucbase-lab/blob/main/docs/rucbase-lab_report.md)
[读代码时的coding认识链接](https://github.com/OnlookerYi/rucbase-lab/blob/main/docs/learning.md)

## 一．开发环境与开发工具

- 操作系统：Windows + WSL2
- 开发语言：C++
- 构建工具：CMake，使用仓库提供的 debug preset
- 主要模块：`DiskManager`、`LRUReplacer`、`BufferPoolManager`

### 具体实验目的

1. 理解磁盘页面的定位、读写和文件描述符管理。
2. 理解页面固定（pin）、取消固定（unpin）以及 LRU 淘汰的关系。
3. 实现缓冲池帧与磁盘页面之间的调度，正确维护页表、空闲帧、脏标记和引用计数。
4. 通过单元测试检查基本功能、大容量访问、多文件和并发场景。

## 二．具体模块设计

### 任务一：缓冲池管理器

#### 任务 1.1：磁盘存储管理器

`DiskManager` 以文件描述符 `fd` 和页面号 `page_no` 定位数据。页面偏移按 `page_no * PAGE_SIZE` 计算；读写时检查系统调用返回的字节数，长度不符则报告内部错误。

关键代码摘录：
**write_page()**
```cpp
// 1.lseek()定位到文件头，通过(fd,page_no)可以定位指定页面及其在磁盘文件中的偏移量
// 2.调用write()函数
// 注意write返回值与num_bytes不等时 throw InternalError("DiskManager::write_page Error");
off_t file_offset = static_cast<off_t>(page_no) * PAGE_SIZE;
lseek(fd, file_offset, SEEK_SET);
ssize_t bytes_written = write(fd, offset, num_bytes);
if (bytes_written != num_bytes) {
    throw InternalError("DiskManager::write_page Error");
}
```

**read_page()**
`read_page()` 也按页偏移定位，只是调用 `read()`，并检查读取长度是否等于请求长度：

```cpp
// 1.lseek()定位到文件头，通过(fd,page_no)可以定位指定页面及其在磁盘文件中的偏移量
// 2.调用read()函数
// 注意read返回值与num_bytes不等时，throw InternalError("DiskManager::read_page Error");
off_t file_offset = static_cast<off_t>(page_no) * PAGE_SIZE;
lseek(fd, file_offset, SEEK_SET);
ssize_t bytes_read = read(fd, offset, num_bytes);
if (bytes_read != num_bytes) {
    throw InternalError("DiskManager::read_page Error");
}
```

**allocate_page():**
页面编号按文件分别维护，返回旧计数后自增：

```cpp
// 简单的自增分配策略，指定文件的页面编号加1
assert(fd >= 0 && fd < MAX_FD);
return fd2pageno_[fd]++;
```

**stat():**
路径存在性通过 `stat()` 及普通文件类型判断。
```cpp
// 用struct stat获取文件信息
struct stat st;
return stat(path.c_str(), &st) == 0 && S_ISREG(st.st_mode);
```

**create_file():**
创建时使用排他标志，确保不会意外覆盖已经存在的文件：
```cpp
if (path2fd_.count(path)) {
    throw FileExistsError(path);
}
int flags = O_CREAT | O_EXCL;  // O_EXCL 确保文件不存在时才创建，避免重复创建
int mode = 0644;
int fd = open(path.c_str(), flags, mode);
if (fd == -1) {
    if (errno == EEXIST) {
        throw FileExistsError(path);
    }
    throw UnixError();
}
close(fd);
```


**open_file():**
打开文件需要更新两个方向的映射；
```cpp
// 调用open()函数，使用O_RDWR模式
// 注意不能重复打开相同文件，并且需要更新文件打开列表
if (path2fd_.count(path)) {
    throw FileExistsError(path);
}
int fd = open(path.c_str(), O_RDWR);
if (fd == -1) {
    if (errno == ENOENT) {
        throw FileNotFoundError(path);
    }
    throw UnixError();
}
fd2pageno_[fd].store(0);
path2fd_[path] = fd;    // 建立路径到文件描述符的映射
fd2path_[fd] = path;    // 建立文件描述符到路劲的映射
return fd;
```

**close_file():**
关闭前检查文件确实处于打开状态，关闭后清除映射和页号计数：
```cpp
auto it = fd2path_.find(fd);
if (it == fd2path_.end()) {
    throw InternalError("DiskManager::close_file: file is not open");
}
close(fd);
fd2pageno_[fd].store(0);
path2fd_.erase(it->second); // 删除路径到文件描述符的映射
fd2path_.erase(it);         // 删除文件描述符到路径的映射
```


**destroy_file():**
删除前检查路径未处于打开状态，再调用 `unlink()`：
```cpp
auto it = path2fd_.find(path); //从映射map里面寻找，映射关系存在，就证明已经打开了
if (it != path2fd_.end()) {
    throw InternalError("DiskManager::destroy_file: file is still open");
}
if (unlink(path.c_str()) == -1) {
    if (errno == ENOENT) {
        throw FileNotFoundError(path); // 错误码判断文件是否存在
    }
    throw UnixError();
}
```

`write_page()`、`read_page()`、`allocate_page()`、`is_file()`、`create_file()`、`open_file()`、`close_file()`、`destroy_file()`。完整实现见 [disk_manager.cpp](https://github.com/OnlookerYi/rucbase-lab/blob/main/src/storage/disk_manager.cpp)。

#### 任务 1.2：缓冲池替换策略

替换器只跟踪当前未固定、可被淘汰的帧。实现使用双向链表保存淘汰顺序，并用哈希表记录帧号对应的链表迭代器，便于 `pin()` 时快速移除。链表首部是最早取消固定的帧，尾部是最近取消固定的帧。

构造函数记录候选集合的最大容量：

```cpp
LRUReplacer::LRUReplacer(size_t num_pages) { max_size_ = num_pages; }
```

**victim()**
`victim()` 在候选链表非空时取出首部帧，并同步删除哈希表记录：

```cpp
bool LRUReplacer::victim(frame_id_t* frame_id) {
    // std::scoped_lock 同时保护容量和链表状态。
    // 它能够避免死锁发生，其构造函数能够自动进行上锁操作，析构函数会对互斥量进行解锁操作，保证线程安全。
    std::scoped_lock lock{latch_};  //  如果编译报错可以替换成其他lock

    // Todo:
    //  利用lru_replacer中的LRUlist_,LRUHash_实现LRU策略
    //  选择合适的frame指定为淘汰页面,赋值给*frame_id

    if (LRUlist_.empty()) {
        return false;                       // 没有可淘汰页
    }

    *frame_id = LRUlist_.front();           // 取最近最久未使用的
    LRUhash_.erase(LRUlist_.front());       // 先从哈希表移除
    LRUlist_.pop_front();                   // 再从链表移除
    return true;
    
}
```

**pin(...):**
固定帧时从候选集合移除。哈希表提供链表迭代器，所以不需要遍历链表查找对应节点：
```cpp
// 固定指定id的frame
// 在数据结构中移除该frame
std::scoped_lock lock{latch_};
auto it = LRUhash_.find(frame_id);
if (it != LRUhash_.end()) {
    LRUlist_.erase(it->second);  // 从链表中移除
    LRUhash_.erase(it);          // 从哈希表中移除
}
```


**unpin(...):**
取消固定时进行去重，再把帧放到最近取消固定的一端(因为unpin就意味着刚使用完所以取消了固定, 也就意味着最新使用, 所以放淘汰列表尾部)；互斥锁覆盖链表和哈希表的整个更新过程：
```cpp
//  支持并发锁
//  选择一个frame取消固定
std::scoped_lock lock{latch_};
if (LRUhash_.count(frame_id)) {
    return;                             // 已经在候选集里，不要重复插入
}

if (LRUlist_.size() >= max_size_) {
    return;                             // 已达上限，交给 buffer pool 先 victim
}

LRUlist_.push_back(frame_id);                      // 放到最近使用端(尾部back)
LRUhash_[frame_id] = std::prev(LRUlist_.end());    // 记录它的位置
```

总而言之。`pin()` 若找到目标帧，就从链表和哈希表中移除；`unpin()` 若该帧尚未在候选集中，则放到链表尾部并登记其迭代器。`victim()`、`pin()` 和 `unpin()` 使用互斥锁保护共享状态，避免并发修改链表和哈希表。

涉及的实验接口：构造函数、`victim()`、`pin()`、`unpin()`。完整实现见链接 [lru_replacer.cpp](https://github.com/OnlookerYi/rucbase-lab/blob/main/src/replacer/lru_replacer.cpp)

#### 任务 1.3：缓冲池管理器

缓冲池由固定数量的 `Page` 帧组成。构造时建立帧数组，并把所有帧号放入空闲链表。页表以 `PageId` 为键记录页面所在帧；空闲帧耗尽后，才向 LRU 替换器申请候选帧。

构造函数创建帧数组和 LRU 替换器，并将 `[0, pool_size_)` 中的帧编号依次加入空闲链表：

```cpp
BufferPoolManager(size_t pool_size, DiskManager* disk_manager)
    : pool_size_(pool_size),
      pages_(std::make_unique<Page[]>(pool_size_)),
      disk_manager_(disk_manager),
      replacer_(std::make_unique<LRUReplacer>(pool_size_)) {
    for (size_t i = 0; i < pool_size_; ++i) {
        free_list_.emplace_back(static_cast<frame_id_t>(i));
    }
}
```


**find_victim_page(...):**
帧选择的关键逻辑为：
```cpp
if (!free_list_.empty()) {
    *frame_id = free_list_.front(); // 取空闲帧
    free_list_.pop_front();       // 从空闲帧列表中移除
    return true;
}
return replacer_->victim(frame_id);   // free_list 空 → 让 LRU 挑一个
```

**update_page():**
`update_page()` 先处理旧帧中的脏数据，再清理旧映射、重置帧并登记新映射：
```cpp
// 1. 脏页写回原来的位置
if (page->is_dirty_) {
    PageId old = page->get_page_id();
    disk_manager_->write_page(old.fd, old.page_no,
                                  page->get_data(), PAGE_SIZE);
    page->is_dirty_ = false;
}

// 2. 从页表清除旧映射（旧 page_id 可能不存在，比如首次分配）
page_table_.erase(page->get_page_id());

// 3. 重置元数据
page->reset_memory();          // 清零 data
page->id_    = new_page_id;    // 更新 page_id
page->pin_count_  = 0;         // 重置 pin_count
page->is_dirty_   = false;     // 重置 is_dirty

// 4. 建立新映射
page_table_[new_page_id] = new_frame_id;
```


**fetch_page(...):**
`fetch_page()` 命中页表时，若帧原本未固定，就先将它从替换器移除，再增加引用计数；未命中则寻找空闲帧或 LRU 候选帧：
```cpp
// 整个流程原子化
std::scoped_lock lock{latch_};
auto it = page_table_.find(page_id);
if (it != page_table_.end()) {
    Page* page = &pages_[it->second];
    if (page->pin_count_ == 0) {
        replacer_->pin(it->second);  // 从候选集移出
    }
    page->pin_count_++;  // 命中，直接固定
    return page;
}
frame_id_t frame_id;
if (!find_victim_page(&frame_id)) {
    return nullptr;  // 池满且全是 pinned 页
}
```

读取新页面前要写回候选帧中的脏页并移除旧页表项；随后从磁盘读入，并建立新页面状态：

```cpp
// 脏页写回（必须用旧page_id）
if (page->is_dirty_) {
    PageId old = page->get_page_id();
    disk_manager_->write_page(old.fd, old.page_no, page->get_data(), PAGE_SIZE);
    page->is_dirty_ = false;
}
// 页表迁移：删旧映射
if (page->pin_count_ == 0 && page->get_page_id().page_no != INVALID_PAGE_ID) {
    page_table_.erase(page->get_page_id());
    replacer_->pin(frame_id);  // 确保它不在候选集里
}
disk_manager_->read_page(page_id.fd, page_id.page_no, page->get_data(), PAGE_SIZE);
page->id_ = page_id;
page->pin_count_ = 1;
page->is_dirty_ = false;
page_table_[page_id] = frame_id;
```


**new_page():**
`new_page()` 同样先找帧；分配新页号后清空帧数据、固定新页并将新 `PageId` 返回给调用者。替换旧页面时同样要先写回脏内容：此函数会校验目标文件描述符并检查淘汰帧状态。
```cpp
int fd = page_id->fd;
if (fd < 0) {
    return nullptr;
}
Page* page = &pages_[frame_id];
if (page->pin_count_ > 0) {
    return nullptr;
}
// 淘汰旧页：脏页先写回原来的页面
if (page->is_dirty_) {
    PageId old = page->get_page_id();
    disk_manager_->write_page(old.fd, old.page_no, page->get_data(), PAGE_SIZE);
    page->is_dirty_ = false;
}
if (page->get_page_id().page_no != INVALID_PAGE_ID) {
    page_table_.erase(page->get_page_id());
}
```


**unpin_page():**
`unpin_page()` 对无效页面或已经归零的固定计数返回 `false`；页面变脏时只置位，计数归零才进入 LRU 候选集合：
```cpp
// 若目标页的pin_count<=0则返回false，否则取消一次固定
std::scoped_lock lock{latch_};
auto it = page_table_.find(page_id);
if (it == page_table_.end()) {
    return false;  // 页不在池中
}
Page* page = &pages_[it->second];
if (page->pin_count_ <= 0) {
    return false;  // 已经被 unpin 过了
}
page->pin_count_--;
if (is_dirty) {
    page->is_dirty_ = true;  // 只置位，不清零
}
if (page->pin_count_ == 0) {
    replacer_->unpin(it->second);  // 归零才进候选集
}
return true;
```


**delete_page():**
`delete_page()` 不删除仍被固定的页面；若页面脏则先落盘，之后清页表、清候选状态并把帧归还空闲链表：实际更新顺序还包括重置页数据、页号、引用数和脏标记。此处引用关键状态变化相关代码以说明删除流程：
```cpp
// 若目标页的pin_count不为0，则返回false
if (page->pin_count_ > 0) {
    return false;  // 还在被用，不能删
}
if (page->is_dirty_) {  // 删之前脏页仍要写回
    disk_manager_->write_page(page_id.fd, page_id.page_no, page->get_data(), PAGE_SIZE);
}
page_table_.erase(it);
replacer_->pin(it->second);  // 移出候选集
page->reset_memory();
page->id_ = PageId{};
page->pin_count_ = 0;
page->is_dirty_ = false;
free_list_.push_back(it->second);  // 帧归还
```


**flush_page():**
`flush_page()` 对未驻留页面返回 `false`；驻留页面无论是否脏、是否固定都得强制写回。`flush_all_pages(fd)` 就只刷新指定文件中的脏页。两者都在访问页表和帧状态时持有缓冲池锁：`flush_all_pages(fd)` 遍历页表时用 `fd` 过滤文件；对于匹配页面，只有脏页需要实际写入：
```cpp
std::scoped_lock lock{latch_};
for (auto& [pid, frame_id] : page_table_) {
    if (pid.fd != fd) {  // 只刷指定文件
        continue;
    }
    Page* page = &pages_[frame_id];
    if (!page->is_dirty_) {
        continue;
    }
    disk_manager_->write_page(pid.fd, pid.page_no, page->get_data(), PAGE_SIZE);
    page->is_dirty_ = false;
}
```

总体来说，`new_page()` 申请新的磁盘页号，将选中的帧绑定到新页面并固定；`fetch_page()` 先查页表，命中时增加 `pin_count_`，未命中时申请帧、处理旧页并从磁盘读入。替换脏页之前先写回旧页面，避免覆盖尚未落盘的数据。

`unpin_page()` 对有效且已固定的页面减少一次引用计数，并按参数设置脏标记；计数降到零时才把帧交给替换器。`delete_page()` 只删除未固定页面，清理页表和帧状态后将帧归还空闲链表。`flush_page()` 写回指定页面并清除脏标记；`flush_all_pages(fd)` 只处理该文件在缓冲池中的页面。整个缓冲池状态变更由互斥锁保护。

涉及的实验接口：构造函数、`find_victim_page()`、`update_page()`、`new_page()`、`fetch_page()`、`unpin_page()`、`delete_page()`、`flush_page()`、`flush_all_pages()`。完整实现代码见链接 [buffer_pool_manager.cpp](https://github.com/OnlookerYi/rucbase-lab/blob/main/src/storage/buffer_pool_manager.cpp)


## 三．功能测试

### 测试流程

1. 在rucbase-lab根目录下 cd ./build/debug
2. make xx_test && ./bin/xx_test
```cmd
cd build/debug
make lab1_disk_manager_test (lab1_lru_replacer_test, lab1_buffer_pool_manager_test) 
./bin/lab1_disk_manager_test (lab1_lru_replacer_test, lab1_buffer_pool_manager_test)
```

### 运行截图
**disk_manager**
![alt](../screenshots/lab1_disk_manager_test.png)
**lru_replacer**
![alt](../screenshots/lab1_lru_replacer_test.png)
**buffer_pool_manager**
![alt](../screenshots/lab1_buffer_pool_manager_test.png)

### 测试结果

| 对应任务 | 覆盖内容 | 本次结果 |
|---|---|---|
| 1.1 磁盘存储管理器 | 文件操作、页面操作 | 2 项测试通过 |
| 1.2 LRU 替换策略 | 简单测试、混合测试、并发测试 | 3 项测试通过 |
| 1.3 缓冲池管理器 | 简单测试、大规模测试、多文件测试、并发测试 | 4 项测试通过 |

以上是在运行的三个对应测试程序的结果。

## 四．总结

本实验把《数据库系统原理》中缓冲区管理、页面置换和并发互斥等知识落实到了代码中。磁盘管理器负责页面持久化；缓冲池用页表维护页面到帧的映射；LRU 只从未固定帧中选择牺牲帧。脏页标记和固定计数共同决定页面能否安全写回、淘汰或删除。

