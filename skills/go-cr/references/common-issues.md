# Go 代码常见问题检查清单

系统化的 Go 代码问题检查列表，按类别组织。

## 1. 命名问题 (Naming Issues)

### ❌ 不清晰的命名

```go
// 差
func proc(d []byte) error { ... }
var tmp string
var data interface{}

// 好
func ProcessDocument(document []byte) error { ... }
var temporaryFilePath string
var userSettings map[string]interface{}
```

### ❌ 过度缩写

```go
// 差
func CalcUsrAct(u *Usr) int { ... }

// 好
func CalculateUserActivity(user *User) int { ... }
```

### ❌ 违反 Go 命名惯例

```go
// 差：导出函数应首字母大写
func getUserByID(id int) *User { ... }

// 差：不必要的下划线
func Get_User_Name() string { ... }

// 好
func GetUserByID(id int) *User { ... }
func GetUserName() string { ... }
```

### ❌ 包名问题

```go
// 差：包名带下划线
package user_service

// 差：包名过于通用
package util
package common
package helper

// 好
package userservice
package httputil
package stringutil
```

---

## 2. 错误处理 (Error Handling)

### ❌ 忽略错误

```go
// 差
file, _ := os.Open("config.json")
json.Unmarshal(data, &config)

// 好
file, err := os.Open("config.json")
if err != nil {
    return fmt.Errorf("failed to open config: %w", err)
}
```

### ❌ 错误处理不一致

```go
// 差：有时 panic，有时返回 error
func ReadConfig() (*Config, error) {
    data, err := os.ReadFile("config.json")
    if err != nil {
        panic(err)  // 不一致！
    }

    var cfg Config
    if err := json.Unmarshal(data, &cfg); err != nil {
        return nil, err  // 这里返回 error
    }
    return &cfg, nil
}

// 好：统一返回 error
func ReadConfig() (*Config, error) {
    data, err := os.ReadFile("config.json")
    if err != nil {
        return nil, fmt.Errorf("read file: %w", err)
    }

    var cfg Config
    if err := json.Unmarshal(data, &cfg); err != nil {
        return nil, fmt.Errorf("unmarshal config: %w", err)
    }
    return &cfg, nil
}
```

### ❌ 错误信息不清晰

```go
// 差
if err != nil {
    return errors.New("error")
}

// 好
if err != nil {
    return fmt.Errorf("failed to connect to database at %s: %w", dbURL, err)
}
```

### ❌ 不必要的 panic

```go
// 差：普通错误使用 panic
func ProcessFile(path string) {
    file, err := os.Open(path)
    if err != nil {
        panic(err)  // 不应该 panic
    }
}

// 好：返回 error
func ProcessFile(path string) error {
    file, err := os.Open(path)
    if err != nil {
        return fmt.Errorf("open file: %w", err)
    }
    defer file.Close()
    // ...
    return nil
}
```

---

## 3. 资源管理 (Resource Management)

### ❌ 未关闭资源

```go
// 差
func ReadFile(path string) ([]byte, error) {
    file, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    // 忘记 Close！
    return io.ReadAll(file)
}

// 好
func ReadFile(path string) ([]byte, error) {
    file, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    defer file.Close()
    return io.ReadAll(file)
}
```

### ❌ defer 在循环中

```go
// 差：defer 会累积，可能导致资源耗尽
func ProcessFiles(paths []string) error {
    for _, path := range paths {
        file, err := os.Open(path)
        if err != nil {
            return err
        }
        defer file.Close()  // 危险！所有文件会一直开着
        // process file...
    }
    return nil
}

// 好：立即关闭
func ProcessFiles(paths []string) error {
    for _, path := range paths {
        if err := processFile(path); err != nil {
            return err
        }
    }
    return nil
}

func processFile(path string) error {
    file, err := os.Open(path)
    if err != nil {
        return err
    }
    defer file.Close()
    // process file...
    return nil
}
```

### ❌ context 未传递

```go
// 差：没有 context，无法取消
func FetchUsers() ([]User, error) {
    resp, err := http.Get("https://api.example.com/users")
    // ...
}

// 好：支持取消和超时
func FetchUsers(ctx context.Context) ([]User, error) {
    req, err := http.NewRequestWithContext(ctx, "GET", "https://api.example.com/users", nil)
    if err != nil {
        return nil, err
    }
    resp, err := http.DefaultClient.Do(req)
    // ...
}
```

---

## 4. 并发问题 (Concurrency Issues)

### ❌ 数据竞态

```go
// 差：没有同步保护
type Counter struct {
    count int
}

func (c *Counter) Increment() {
    c.count++  // 数据竞态！
}

// 好：使用 mutex
type Counter struct {
    mu    sync.Mutex
    count int
}

func (c *Counter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.count++
}

// 更好：使用 atomic
type Counter struct {
    count atomic.Int64
}

func (c *Counter) Increment() {
    c.count.Add(1)
}
```

### ❌ goroutine 泄漏

```go
// 差：goroutine 永不退出
func StartWorker() {
    go func() {
        for {
            // 没有退出条件
            doWork()
            time.Sleep(time.Second)
        }
    }()
}

// 好：使用 context 控制生命周期
func StartWorker(ctx context.Context) {
    go func() {
        ticker := time.NewTicker(time.Second)
        defer ticker.Stop()

        for {
            select {
            case <-ctx.Done():
                return  // 正确退出
            case <-ticker.C:
                doWork()
            }
        }
    }()
}
```

### ❌ channel 未关闭导致泄漏

```go
// 差
func Produce() <-chan int {
    ch := make(chan int)
    go func() {
        for i := 0; i < 10; i++ {
            ch <- i
        }
        // 忘记 close(ch)，消费者会永久阻塞
    }()
    return ch
}

// 好
func Produce() <-chan int {
    ch := make(chan int)
    go func() {
        defer close(ch)  // 确保关闭
        for i := 0; i < 10; i++ {
            ch <- i
        }
    }()
    return ch
}
```

---

## 5. 性能问题 (Performance Issues)

### ❌ 循环中分配内存

```go
// 差：每次循环都分配
for i := 0; i < n; i++ {
    buffer := make([]byte, 1024)  // 重复分配
    // use buffer
}

// 好：复用 buffer
buffer := make([]byte, 1024)
for i := 0; i < n; i++ {
    // reuse buffer
}
```

### ❌ 字符串拼接低效

```go
// 差：大量字符串拼接
func BuildString(items []string) string {
    result := ""
    for _, item := range items {
        result += item  // 每次都创建新字符串
    }
    return result
}

// 好：使用 strings.Builder
func BuildString(items []string) string {
    var builder strings.Builder
    for _, item := range items {
        builder.WriteString(item)
    }
    return builder.String()
}
```

### ❌ 不必要的类型转换

```go
// 差
for i := 0; i < len(data); i++ {
    value := int(data[i])  // 不必要的转换
    // use value
}

// 好：直接使用
for _, value := range data {
    // use value directly
}
```

### ❌ 滥用反射

```go
// 差：运行时开销大
func GetField(obj interface{}, fieldName string) interface{} {
    v := reflect.ValueOf(obj)
    return v.FieldByName(fieldName).Interface()
}

// 好：使用接口
type FieldGetter interface {
    GetField(name string) interface{}
}
```

---

## 6. 代码结构问题 (Code Structure Issues)

### ❌ 函数过长

```go
// 差：200+ 行的函数
func ProcessOrder(order Order) error {
    // 验证订单
    // ... 50 lines

    // 计算价格
    // ... 50 lines

    // 保存到数据库
    // ... 50 lines

    // 发送通知
    // ... 50 lines
}

// 好：拆分为小函数
func ProcessOrder(order Order) error {
    if err := validateOrder(order); err != nil {
        return err
    }

    price := calculatePrice(order)

    if err := saveOrder(order, price); err != nil {
        return err
    }

    return sendNotification(order)
}
```

### ❌ 深度嵌套

```go
// 差：6 层嵌套
func Process(data []byte) error {
    if len(data) > 0 {
        if valid := validate(data); valid {
            if result, err := parse(data); err == nil {
                if processed := process(result); processed != nil {
                    if saved := save(processed); saved {
                        if notified := notify(); notified {
                            return nil
                        }
                    }
                }
            }
        }
    }
    return errors.New("failed")
}

// 好：早返回，减少嵌套
func Process(data []byte) error {
    if len(data) == 0 {
        return errors.New("empty data")
    }

    if !validate(data) {
        return errors.New("invalid data")
    }

    result, err := parse(data)
    if err != nil {
        return fmt.Errorf("parse: %w", err)
    }

    processed := process(result)
    if processed == nil {
        return errors.New("process failed")
    }

    if !save(processed) {
        return errors.New("save failed")
    }

    if !notify() {
        return errors.New("notify failed")
    }

    return nil
}
```

### ❌ 重复代码

```go
// 差：重复逻辑
func ProcessUserA(user UserA) error {
    if err := validate(user.Name); err != nil {
        return err
    }
    if err := validate(user.Email); err != nil {
        return err
    }
    return save(user)
}

func ProcessUserB(user UserB) error {
    if err := validate(user.Name); err != nil {
        return err
    }
    if err := validate(user.Email); err != nil {
        return err
    }
    return save(user)
}

// 好：提取公共逻辑
func validateUser(name, email string) error {
    if err := validate(name); err != nil {
        return fmt.Errorf("name: %w", err)
    }
    if err := validate(email); err != nil {
        return fmt.Errorf("email: %w", err)
    }
    return nil
}

func ProcessUserA(user UserA) error {
    if err := validateUser(user.Name, user.Email); err != nil {
        return err
    }
    return save(user)
}
```

---

## 7. 接口和抽象问题 (Interface Issues)

### ❌ 过大的接口

```go
// 差：胖接口
type Repository interface {
    Create(User) error
    Update(User) error
    Delete(int) error
    Get(int) (User, error)
    List() ([]User, error)
    Search(string) ([]User, error)
    Count() (int, error)
    Archive(int) error
}

// 好：接口隔离
type UserCreator interface {
    Create(User) error
}

type UserReader interface {
    Get(int) (User, error)
    List() ([]User, error)
}

type UserUpdater interface {
    Update(User) error
}
```

### ❌ 不必要的接口

```go
// 差：只有一个实现的接口
type UserService interface {
    GetUser(id int) (*User, error)
}

type userServiceImpl struct {
    db *sql.DB
}

func (s *userServiceImpl) GetUser(id int) (*User, error) {
    // 只有这一个实现
}

// 好：直接使用结构体，需要时再抽象
type UserService struct {
    db *sql.DB
}

func (s *UserService) GetUser(id int) (*User, error) {
    // ...
}
```

### ❌ 接口在错误的包

```go
// 差：在实现包定义接口
package storage

type UserRepository interface {
    Get(id int) (*User, error)
}

type mysqlRepo struct{}
func (r *mysqlRepo) Get(id int) (*User, error) { ... }

// 好：在使用方定义接口
package service

type UserRepository interface {
    Get(id int) (*User, error)
}

package storage
type MySQLRepo struct{}
func (r *MySQLRepo) Get(id int) (*User, error) { ... }
```

---

## 8. 测试问题 (Testing Issues)

### ❌ 缺少测试

```go
// 没有对应的 _test.go 文件
func CalculateDiscount(price float64, percentage int) float64 {
    return price * float64(percentage) / 100
}
```

### ❌ 硬编码依赖导致不可测试

```go
// 差：无法测试
func GetUser(id int) (*User, error) {
    db, _ := sql.Open("mysql", "root:pass@tcp(localhost:3306)/db")
    // query...
}

// 好：依赖注入
func GetUser(db *sql.DB, id int) (*User, error) {
    // 可以传入 mock DB
}
```

### ❌ 测试依赖外部资源

```go
// 差：测试依赖真实数据库
func TestGetUser(t *testing.T) {
    db, _ := sql.Open("mysql", "root:pass@...")
    user, err := GetUser(db, 1)
    // ...
}

// 好：使用 mock
type MockDB struct{}
func (m *MockDB) Query(...) { ... }

func TestGetUser(t *testing.T) {
    mockDB := &MockDB{}
    user, err := GetUser(mockDB, 1)
    // ...
}
```

---

## 9. Go 特有问题 (Go-Specific Issues)

### ❌ 不正确的 nil 检查

```go
// 差：interface 的 nil 检查
func GetUser() *User {
    var user *User = nil
    return user
}

func main() {
    user := GetUser()
    if user != nil {  // 这里实际上 user != nil!
        user.Name = "test"  // panic!
    }
}

// 好：返回具体类型
func GetUser() (*User, error) {
    return nil, errors.New("user not found")
}
```

### ❌ slice 的陷阱

```go
// 差：共享底层数组
func ProcessSlice(data []int) []int {
    result := data[:0]  // 共享底层数组
    // ...
    return result  // 可能影响原始 slice
}

// 好：创建新 slice
func ProcessSlice(data []int) []int {
    result := make([]int, 0, len(data))
    result = append(result, data...)
    // ...
    return result
}
```

### ❌ map 并发访问

```go
// 差：并发读写 map
var cache = make(map[string]string)

func Set(key, value string) {
    cache[key] = value  // 数据竞态！
}

// 好：使用 sync.Map
var cache sync.Map

func Set(key, value string) {
    cache.Store(key, value)
}
```

---

## 使用建议

1. **系统化检查**：按类别逐一检查，不要遗漏
2. **优先级排序**：先处理错误处理、资源管理、并发问题
3. **工具辅助**：使用 `go vet`, `golangci-lint` 自动检测
4. **持续改进**：定期回顾代码，应用新学到的最佳实践
