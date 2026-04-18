# Go 性能优化指南

Go 代码性能优化的最佳实践和常见陷阱。

## 1. 内存分配优化

### 预分配 Slice 容量

**问题**: 动态增长导致多次分配和拷贝。

```go
// 差：多次分配
func CollectData(n int) []int {
    var result []int
    for i := 0; i < n; i++ {
        result = append(result, i)  // 可能触发多次扩容
    }
    return result
}

// 好：预分配容量
func CollectData(n int) []int {
    result := make([]int, 0, n)  // 预分配容量
    for i := 0; i < n; i++ {
        result = append(result, i)  // 不会扩容
    }
    return result
}

// 更好：直接指定长度
func CollectData(n int) []int {
    result := make([]int, n)
    for i := 0; i < n; i++ {
        result[i] = i
    }
    return result
}
```

**性能影响**: 减少内存分配和拷贝，提升性能 2-3 倍。

---

### 避免循环中的分配

```go
// 差：每次迭代都分配
func ProcessItems(items []string) {
    for _, item := range items {
        buffer := make([]byte, 1024)  // 每次都分配
        // 使用 buffer 处理 item
    }
}

// 好：复用 buffer
func ProcessItems(items []string) {
    buffer := make([]byte, 1024)  // 只分配一次
    for _, item := range items {
        // 复用 buffer
        buffer = buffer[:0]  // 重置长度
        // 使用 buffer 处理 item
    }
}

// 使用 sync.Pool 复用对象
var bufferPool = sync.Pool{
    New: func() interface{} {
        return make([]byte, 1024)
    },
}

func ProcessItems(items []string) {
    for _, item := range items {
        buffer := bufferPool.Get().([]byte)
        // 使用 buffer
        bufferPool.Put(buffer[:0])  // 归还到池
    }
}
```

---

### 字符串拼接优化

```go
// 差：大量 + 操作
func BuildString(parts []string) string {
    result := ""
    for _, part := range parts {
        result += part  // 每次都创建新字符串
    }
    return result
}

// 好：使用 strings.Builder
func BuildString(parts []string) string {
    var builder strings.Builder
    builder.Grow(estimatedSize)  // 预分配容量
    for _, part := range parts {
        builder.WriteString(part)
    }
    return builder.String()
}

// 最好：使用 strings.Join（如果只是简单拼接）
func BuildString(parts []string) string {
    return strings.Join(parts, "")
}
```

**性能对比**:
- `+` 操作: O(n²) 时间复杂度
- `strings.Builder`: O(n) 时间复杂度
- `strings.Join`: O(n) 时间复杂度，最优

---

### Map 预分配

```go
// 差：动态扩容
func BuildMap(keys []string, values []int) map[string]int {
    m := make(map[string]int)
    for i, key := range keys {
        m[key] = values[i]  // 可能触发扩容
    }
    return m
}

// 好：预分配容量
func BuildMap(keys []string, values []int) map[string]int {
    m := make(map[string]int, len(keys))  // 预分配
    for i, key := range keys {
        m[key] = values[i]
    }
    return m
}
```

---

## 2. 并发优化

### 避免 Goroutine 泄漏

```go
// 差：goroutine 泄漏
func FetchData(urls []string) []Data {
    results := make([]Data, len(urls))
    for i, url := range urls {
        go func(index int, url string) {
            results[index] = fetch(url)  // 主 goroutine 可能先退出
        }(i, url)
    }
    return results  // 立即返回，goroutines 还在运行
}

// 好：等待所有 goroutine 完成
func FetchData(urls []string) []Data {
    results := make([]Data, len(urls))
    var wg sync.WaitGroup

    for i, url := range urls {
        wg.Add(1)
        go func(index int, url string) {
            defer wg.Done()
            results[index] = fetch(url)
        }(i, url)
    }

    wg.Wait()
    return results
}

// 更好：使用 channel 控制并发数
func FetchData(urls []string, maxConcurrency int) []Data {
    results := make([]Data, len(urls))
    semaphore := make(chan struct{}, maxConcurrency)
    var wg sync.WaitGroup

    for i, url := range urls {
        wg.Add(1)
        go func(index int, url string) {
            defer wg.Done()
            semaphore <- struct{}{}        // 获取令牌
            defer func() { <-semaphore }()  // 释放令牌
            results[index] = fetch(url)
        }(i, url)
    }

    wg.Wait()
    return results
}
```

---

### 选择合适的同步原语

```go
// sync.Mutex：适用于复杂操作
type Counter struct {
    mu    sync.Mutex
    count int
}

func (c *Counter) Increment() {
    c.mu.Lock()
    c.count++
    c.mu.Unlock()
}

// atomic：适用于简单原子操作（性能更好）
type Counter struct {
    count atomic.Int64
}

func (c *Counter) Increment() {
    c.count.Add(1)
}

// sync.RWMutex：读多写少场景
type Cache struct {
    mu    sync.RWMutex
    data  map[string]string
}

func (c *Cache) Get(key string) (string, bool) {
    c.mu.RLock()
    defer c.mu.RUnlock()
    val, ok := c.data[key]
    return val, ok
}

func (c *Cache) Set(key, value string) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.data[key] = value
}

// sync.Map：高并发读写场景
var cache sync.Map

func Get(key string) (string, bool) {
    val, ok := cache.Load(key)
    if !ok {
        return "", false
    }
    return val.(string), true
}
```

**性能对比**:
- `atomic` > `sync.Mutex` > `sync.RWMutex` > `sync.Map`（在简单操作下）
- 读多写少：`sync.RWMutex` 性能最优
- 高并发且键空间大：`sync.Map` 性能最优

---

### Channel 优化

```go
// 差：无缓冲 channel 导致阻塞
func Producer() <-chan int {
    ch := make(chan int)  // 无缓冲
    go func() {
        for i := 0; i < 1000; i++ {
            ch <- i  // 可能频繁阻塞
        }
        close(ch)
    }()
    return ch
}

// 好：使用缓冲 channel
func Producer() <-chan int {
    ch := make(chan int, 100)  // 缓冲区
    go func() {
        for i := 0; i < 1000; i++ {
            ch <- i  // 减少阻塞
        }
        close(ch)
    }()
    return ch
}

// 批量处理减少 channel 通信
func ProcessBatch(input <-chan int) {
    batch := make([]int, 0, 100)
    for val := range input {
        batch = append(batch, val)
        if len(batch) >= 100 {
            processBatch(batch)
            batch = batch[:0]
        }
    }
    if len(batch) > 0 {
        processBatch(batch)
    }
}
```

---

## 3. 算法和数据结构

### 选择合适的数据结构

```go
// 场景 1: 频繁查找
// 差：使用 slice 查找 O(n)
func Contains(items []string, target string) bool {
    for _, item := range items {
        if item == target {
            return true
        }
    }
    return false
}

// 好：使用 map 查找 O(1)
type Set map[string]struct{}

func (s Set) Contains(target string) bool {
    _, ok := s[target]
    return ok
}

// 场景 2: 大量插入删除中间元素
// 差：使用 slice，插入/删除 O(n)
func Remove(items []int, index int) []int {
    return append(items[:index], items[index+1:]...)
}

// 好：使用链表，插入/删除 O(1)
type Node struct {
    Value int
    Next  *Node
}
```

---

### 避免不必要的排序

```go
// 差：每次查询都排序
func GetTopN(data []int, n int) []int {
    sorted := make([]int, len(data))
    copy(sorted, data)
    sort.Ints(sorted)  // O(n log n)
    return sorted[len(sorted)-n:]
}

// 好：使用堆，只需要 O(n log k)
func GetTopN(data []int, n int) []int {
    h := &IntHeap{}
    heap.Init(h)

    for _, val := range data {
        heap.Push(h, val)
        if h.Len() > n {
            heap.Pop(h)
        }
    }

    return *h
}
```

---

## 4. I/O 优化

### 使用缓冲 I/O

```go
// 差：无缓冲 I/O
func ReadFile(path string) ([]string, error) {
    file, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    defer file.Close()

    var lines []string
    scanner := bufio.NewScanner(file)  // 默认缓冲区较小
    for scanner.Scan() {
        lines = append(lines, scanner.Text())
    }
    return lines, scanner.Err()
}

// 好：增大缓冲区
func ReadFile(path string) ([]string, error) {
    file, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    defer file.Close()

    var lines []string
    scanner := bufio.NewScanner(file)
    buffer := make([]byte, 1024*1024)  // 1MB 缓冲区
    scanner.Buffer(buffer, 1024*1024)

    for scanner.Scan() {
        lines = append(lines, scanner.Text())
    }
    return lines, scanner.Err()
}
```

---

### 批量操作数据库

```go
// 差：逐条插入
func InsertUsers(db *sql.DB, users []User) error {
    for _, user := range users {
        _, err := db.Exec(
            "INSERT INTO users (name, email) VALUES (?, ?)",
            user.Name, user.Email,
        )
        if err != nil {
            return err
        }
    }
    return nil
}

// 好：批量插入
func InsertUsers(db *sql.DB, users []User) error {
    tx, err := db.Begin()
    if err != nil {
        return err
    }
    defer tx.Rollback()

    stmt, err := tx.Prepare("INSERT INTO users (name, email) VALUES (?, ?)")
    if err != nil {
        return err
    }
    defer stmt.Close()

    for _, user := range users {
        if _, err := stmt.Exec(user.Name, user.Email); err != nil {
            return err
        }
    }

    return tx.Commit()
}

// 更好：使用批量插入语法
func InsertUsers(db *sql.DB, users []User) error {
    valueStrings := make([]string, 0, len(users))
    valueArgs := make([]interface{}, 0, len(users)*2)

    for _, user := range users {
        valueStrings = append(valueStrings, "(?, ?)")
        valueArgs = append(valueArgs, user.Name, user.Email)
    }

    stmt := fmt.Sprintf(
        "INSERT INTO users (name, email) VALUES %s",
        strings.Join(valueStrings, ","),
    )

    _, err := db.Exec(stmt, valueArgs...)
    return err
}
```

---

## 5. 编译器优化

### 内联函数

```go
// 小函数会被内联，消除函数调用开销
func max(a, b int) int {  // 会被内联
    if a > b {
        return a
    }
    return b
}

// 可以使用编译器指令控制
//go:noinline
func expensive() {
    // 不会被内联
}
```

---

### 逃逸分析

```go
// 差：分配在堆上（逃逸）
func CreateUser() *User {
    user := &User{Name: "Alice"}
    return user  // 逃逸到堆
}

// 好：分配在栈上
func CreateUser() User {
    return User{Name: "Alice"}  // 栈分配
}

// 使用 go build -gcflags="-m" 查看逃逸分析
```

---

## 6. 性能分析工具

### 使用 pprof

```go
import _ "net/http/pprof"

func main() {
    go func() {
        log.Println(http.ListenAndServe("localhost:6060", nil))
    }()

    // 应用代码
}
```

**访问**:
- CPU profile: http://localhost:6060/debug/pprof/profile
- Heap profile: http://localhost:6060/debug/pprof/heap
- Goroutine profile: http://localhost:6060/debug/pprof/goroutine

**分析**:
```bash
# CPU profiling
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# Memory profiling
go tool pprof http://localhost:6060/debug/pprof/heap

# 生成火焰图
go tool pprof -http=:8080 profile.pb.gz
```

---

### Benchmark 测试

```go
func BenchmarkStringConcat(b *testing.B) {
    parts := []string{"hello", " ", "world"}

    b.Run("Plus", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            result := ""
            for _, part := range parts {
                result += part
            }
            _ = result
        }
    })

    b.Run("Builder", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            var builder strings.Builder
            for _, part := range parts {
                builder.WriteString(part)
            }
            _ = builder.String()
        }
    })

    b.Run("Join", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            _ = strings.Join(parts, "")
        }
    })
}
```

**运行**:
```bash
go test -bench=. -benchmem -cpuprofile=cpu.prof -memprofile=mem.prof
```

---

## 7. 常见性能陷阱

### 避免过度复制

```go
// 差：复制大结构体
type LargeStruct struct {
    Data [1000]int
}

func ProcessData(data LargeStruct) {  // 值传递，复制 8KB
    // ...
}

// 好：使用指针
func ProcessData(data *LargeStruct) {  // 指针传递，只复制 8 字节
    // ...
}
```

---

### 避免反射

```go
// 差：使用反射
func GetField(obj interface{}, fieldName string) interface{} {
    v := reflect.ValueOf(obj)
    return v.FieldByName(fieldName).Interface()
}

// 好：使用接口
type FieldGetter interface {
    GetField(name string) interface{}
}

func GetField(obj FieldGetter, fieldName string) interface{} {
    return obj.GetField(fieldName)
}
```

**性能影响**: 反射比直接访问慢 10-100 倍。

---

### 避免过多的小对象分配

```go
// 差：频繁分配小对象
func Process() {
    for i := 0; i < 1000000; i++ {
        item := &Item{Value: i}  // 百万次分配
        // 使用 item
    }
}

// 好：批量分配
func Process() {
    items := make([]Item, 1000000)  // 一次分配
    for i := range items {
        items[i] = Item{Value: i}
        // 使用 items[i]
    }
}
```

---

## 性能优化原则

1. **过早优化是万恶之源**: 先保证正确性，再优化性能
2. **测量再优化**: 使用 pprof 找到真正的瓶颈
3. **选择正确的算法**: 算法优化效果 > 代码优化
4. **权衡可读性**: 不要为了微小的性能提升牺牲可读性
5. **实际场景测试**: Benchmark 要贴近实际使用场景

## 性能检查清单

- [ ] 是否预分配了 slice/map 容量？
- [ ] 是否避免了循环中的内存分配？
- [ ] 字符串拼接是否使用了 strings.Builder？
- [ ] 是否存在 goroutine 泄漏？
- [ ] 并发场景是否使用了合适的同步原语？
- [ ] I/O 操作是否使用了缓冲？
- [ ] 是否避免了不必要的反射？
- [ ] 数据结构选择是否合理？
- [ ] 是否使用了 pprof 进行性能分析？
