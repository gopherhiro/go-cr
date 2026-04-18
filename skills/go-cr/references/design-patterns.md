# Go 设计模式与反模式

Go 推荐和不推荐的设计模式，以及常见反模式。

## Go 推荐的设计模式

### 1. Functional Options Pattern (函数选项模式)

**用途**: 灵活配置结构体，避免构造函数参数爆炸。

```go
// 定义 Option 类型
type ServerOption func(*Server)

// 提供各种配置选项
func WithPort(port int) ServerOption {
    return func(s *Server) {
        s.port = port
    }
}

func WithTimeout(timeout time.Duration) ServerOption {
    return func(s *Server) {
        s.timeout = timeout
    }
}

func WithLogger(logger *log.Logger) ServerOption {
    return func(s *Server) {
        s.logger = logger
    }
}

// 构造函数接受可变选项
type Server struct {
    port    int
    timeout time.Duration
    logger  *log.Logger
}

func NewServer(opts ...ServerOption) *Server {
    // 默认配置
    s := &Server{
        port:    8080,
        timeout: 30 * time.Second,
        logger:  log.Default(),
    }

    // 应用选项
    for _, opt := range opts {
        opt(s)
    }

    return s
}

// 使用
server := NewServer(
    WithPort(9090),
    WithTimeout(60*time.Second),
)
```

**优点**:
- 灵活，易于扩展
- 保持向后兼容
- 参数具有默认值
- 可读性强

---

### 2. Interface Segregation (接口隔离)

**用途**: 定义小而专注的接口，而非大而全的接口。

```go
// 差：胖接口
type Database interface {
    Connect() error
    Disconnect() error
    Query(sql string) ([]Row, error)
    Insert(table string, data map[string]interface{}) error
    Update(table string, data map[string]interface{}) error
    Delete(table string, id int) error
    BeginTx() (Transaction, error)
    Backup(path string) error
    Restore(path string) error
}

// 好：接口隔离
type Querier interface {
    Query(sql string) ([]Row, error)
}

type Inserter interface {
    Insert(table string, data map[string]interface{}) error
}

type Updater interface {
    Update(table string, data map[string]interface{}) error
}

type Transactional interface {
    BeginTx() (Transaction, error)
}

// 组合使用
type ReadWriteDB interface {
    Querier
    Inserter
    Updater
}
```

**优点**:
- 客户端只需要关心需要的方法
- 提高可测试性（更容易 mock）
- 减少依赖

---

### 3. Builder Pattern (构建器模式)

**用途**: 逐步构建复杂对象。

```go
type Query struct {
    table   string
    columns []string
    where   map[string]interface{}
    limit   int
    offset  int
}

type QueryBuilder struct {
    query Query
}

func NewQueryBuilder(table string) *QueryBuilder {
    return &QueryBuilder{
        query: Query{
            table:   table,
            columns: []string{"*"},
            where:   make(map[string]interface{}),
        },
    }
}

func (b *QueryBuilder) Select(columns ...string) *QueryBuilder {
    b.query.columns = columns
    return b
}

func (b *QueryBuilder) Where(field string, value interface{}) *QueryBuilder {
    b.query.where[field] = value
    return b
}

func (b *QueryBuilder) Limit(limit int) *QueryBuilder {
    b.query.limit = limit
    return b
}

func (b *QueryBuilder) Build() Query {
    return b.query
}

// 使用
query := NewQueryBuilder("users").
    Select("id", "name", "email").
    Where("age", 18).
    Limit(10).
    Build()
```

**优点**:
- 链式调用，可读性强
- 步骤清晰
- 易于扩展

---

### 4. Strategy Pattern (策略模式)

**用途**: 定义一系列算法，使它们可以互换。

```go
// 定义策略接口
type CompressionStrategy interface {
    Compress(data []byte) ([]byte, error)
}

// 具体策略
type GzipCompression struct{}

func (g *GzipCompression) Compress(data []byte) ([]byte, error) {
    // gzip 压缩实现
    return compressedData, nil
}

type ZstdCompression struct{}

func (z *ZstdCompression) Compress(data []byte) ([]byte, error) {
    // zstd 压缩实现
    return compressedData, nil
}

// 上下文
type FileCompressor struct {
    strategy CompressionStrategy
}

func NewFileCompressor(strategy CompressionStrategy) *FileCompressor {
    return &FileCompressor{strategy: strategy}
}

func (f *FileCompressor) CompressFile(path string) error {
    data, err := os.ReadFile(path)
    if err != nil {
        return err
    }

    compressed, err := f.strategy.Compress(data)
    if err != nil {
        return err
    }

    return os.WriteFile(path+".compressed", compressed, 0644)
}

// 使用
compressor := NewFileCompressor(&GzipCompression{})
compressor.CompressFile("data.txt")

// 切换策略
compressor = NewFileCompressor(&ZstdCompression{})
compressor.CompressFile("data.txt")
```

**优点**:
- 算法可替换
- 符合开闭原则
- 避免条件语句

---

### 5. Decorator Pattern (装饰器模式)

**用途**: 动态地给对象添加职责。

```go
// 基础接口
type Handler interface {
    Handle(req *Request) (*Response, error)
}

// 基础实现
type BasicHandler struct{}

func (h *BasicHandler) Handle(req *Request) (*Response, error) {
    return &Response{Data: "handled"}, nil
}

// 日志装饰器
type LoggingHandler struct {
    next   Handler
    logger *log.Logger
}

func NewLoggingHandler(next Handler, logger *log.Logger) *LoggingHandler {
    return &LoggingHandler{next: next, logger: logger}
}

func (h *LoggingHandler) Handle(req *Request) (*Response, error) {
    h.logger.Printf("Handling request: %v", req)
    resp, err := h.next.Handle(req)
    if err != nil {
        h.logger.Printf("Error: %v", err)
    } else {
        h.logger.Printf("Response: %v", resp)
    }
    return resp, err
}

// 认证装饰器
type AuthHandler struct {
    next Handler
}

func NewAuthHandler(next Handler) *AuthHandler {
    return &AuthHandler{next: next}
}

func (h *AuthHandler) Handle(req *Request) (*Response, error) {
    if !req.IsAuthenticated() {
        return nil, errors.New("unauthorized")
    }
    return h.next.Handle(req)
}

// 使用：层层装饰
handler := &BasicHandler{}
handler = NewAuthHandler(handler)
handler = NewLoggingHandler(handler, logger)

response, err := handler.Handle(request)
```

**优点**:
- 动态添加功能
- 符合单一职责
- 避免类爆炸

---

### 6. Factory Pattern (工厂模式)

**用途**: 根据条件创建不同类型的对象。

```go
type Storage interface {
    Save(key string, value []byte) error
    Load(key string) ([]byte, error)
}

type MemoryStorage struct {
    data map[string][]byte
}

func (m *MemoryStorage) Save(key string, value []byte) error {
    m.data[key] = value
    return nil
}

func (m *MemoryStorage) Load(key string) ([]byte, error) {
    return m.data[key], nil
}

type FileStorage struct {
    basePath string
}

func (f *FileStorage) Save(key string, value []byte) error {
    return os.WriteFile(filepath.Join(f.basePath, key), value, 0644)
}

func (f *FileStorage) Load(key string) ([]byte, error) {
    return os.ReadFile(filepath.Join(f.basePath, key))
}

// 工厂函数
func NewStorage(storageType string, config map[string]string) (Storage, error) {
    switch storageType {
    case "memory":
        return &MemoryStorage{data: make(map[string][]byte)}, nil
    case "file":
        basePath := config["basePath"]
        if basePath == "" {
            return nil, errors.New("basePath required for file storage")
        }
        return &FileStorage{basePath: basePath}, nil
    default:
        return nil, fmt.Errorf("unknown storage type: %s", storageType)
    }
}

// 使用
storage, err := NewStorage("file", map[string]string{"basePath": "/tmp"})
```

**优点**:
- 封装创建逻辑
- 易于扩展新类型
- 统一创建接口

---

### 7. Singleton Pattern (单例模式)

**用途**: 确保一个类只有一个实例。

**Go 推荐方式：使用 sync.Once**

```go
type Config struct {
    APIKey string
    URL    string
}

var (
    instance *Config
    once     sync.Once
)

func GetConfig() *Config {
    once.Do(func() {
        // 只会执行一次
        instance = &Config{
            APIKey: os.Getenv("API_KEY"),
            URL:    os.Getenv("API_URL"),
        }
    })
    return instance
}

// 使用
config := GetConfig()
```

**注意**: Go 中更推荐通过依赖注入传递单例，而非全局单例。

---

## Go 反模式 (Anti-patterns)

### 1. 过度使用接口

**问题**: 为每个结构体都定义接口。

```go
// 反模式：不必要的接口
type UserService interface {
    GetUser(id int) (*User, error)
}

type userServiceImpl struct {
    db *sql.DB
}

func (s *userServiceImpl) GetUser(id int) (*User, error) {
    // 只有一个实现
}

// 推荐：需要时再抽象
type UserService struct {
    db *sql.DB
}

func (s *UserService) GetUser(id int) (*User, error) {
    // 直接实现
}

// 如果需要 mock，在测试中定义接口
type UserGetter interface {
    GetUser(id int) (*User, error)
}
```

**原则**: "Accept interfaces, return concrete types"

---

### 2. 不必要的 getter/setter

**问题**: 盲目遵循 Java 风格。

```go
// 反模式
type User struct {
    name string
    age  int
}

func (u *User) GetName() string {
    return u.name
}

func (u *User) SetName(name string) {
    u.name = name
}

// 推荐：直接导出字段
type User struct {
    Name string
    Age  int
}

// 或者在需要验证时使用方法
func (u *User) SetAge(age int) error {
    if age < 0 {
        return errors.New("age must be positive")
    }
    u.Age = age
    return nil
}
```

---

### 3. 空接口滥用 (interface{})

**问题**: 使用 `interface{}` 失去类型安全。

```go
// 反模式
func Process(data interface{}) interface{} {
    // 需要类型断言
    switch v := data.(type) {
    case string:
        return processString(v)
    case int:
        return processInt(v)
    default:
        return nil
    }
}

// 推荐：使用泛型 (Go 1.18+)
func Process[T any](data T) T {
    // 类型安全
    return data
}

// 或者定义接口
type Processor interface {
    Process() Result
}
```

---

### 4. 错误的包结构

**问题**: 按类型而非功能组织代码。

```go
// 反模式：按类型组织
project/
├── models/
│   ├── user.go
│   ├── order.go
│   └── product.go
├── controllers/
│   ├── user_controller.go
│   ├── order_controller.go
│   └── product_controller.go
└── services/
    ├── user_service.go
    ├── order_service.go
    └── product_service.go

// 推荐：按功能/领域组织
project/
├── user/
│   ├── user.go
│   ├── service.go
│   └── handler.go
├── order/
│   ├── order.go
│   ├── service.go
│   └── handler.go
└── product/
    ├── product.go
    ├── service.go
    └── handler.go
```

---

### 5. Init 函数滥用

**问题**: 在 `init()` 中做太多事情。

```go
// 反模式
func init() {
    // 连接数据库
    db, _ = sql.Open("mysql", "...")

    // 加载配置
    config, _ = loadConfig()

    // 启动后台任务
    go backgroundWorker()
}

// 推荐：显式初始化
func NewApp(configPath string) (*App, error) {
    config, err := loadConfig(configPath)
    if err != nil {
        return nil, err
    }

    db, err := sql.Open("mysql", config.DBURL)
    if err != nil {
        return nil, err
    }

    app := &App{config: config, db: db}
    app.startBackgroundWorker()
    return app, nil
}
```

**原则**: `init()` 应该只做简单的初始化，避免副作用。

---

### 6. Context 误用

**问题**: 用 context 传递非请求范围的值。

```go
// 反模式：用 context 传递配置
ctx := context.WithValue(context.Background(), "db", db)
ctx = context.WithValue(ctx, "logger", logger)

func Handler(ctx context.Context) {
    db := ctx.Value("db").(*sql.DB)  // 类型不安全
    logger := ctx.Value("logger").(*log.Logger)
}

// 推荐：显式传递依赖
type Handler struct {
    db     *sql.DB
    logger *log.Logger
}

func (h *Handler) Handle(ctx context.Context, req *Request) {
    // ctx 用于取消和超时
    // 依赖通过结构体字段传递
}
```

**原则**: Context 用于请求范围的值（如 request ID），不是依赖注入工具。

---

### 7. 过早优化

**问题**: 过度追求性能而牺牲可读性。

```go
// 反模式：过度优化
func Sum(nums []int) int {
    // 手动循环展开
    sum := 0
    i := 0
    for i+4 <= len(nums) {
        sum += nums[i] + nums[i+1] + nums[i+2] + nums[i+3]
        i += 4
    }
    for ; i < len(nums); i++ {
        sum += nums[i]
    }
    return sum
}

// 推荐：清晰简洁
func Sum(nums []int) int {
    sum := 0
    for _, num := range nums {
        sum += num
    }
    return sum
}
```

**原则**: 先让代码正确，再让代码快。用 pprof 找到瓶颈再优化。

---

## 使用建议

### 何时使用设计模式

1. **需要灵活性时**: 使用 Strategy、Decorator
2. **构建复杂对象**: Builder、Functional Options
3. **隔离变化**: Factory、Strategy
4. **扩展功能**: Decorator、Middleware

### 何时避免设计模式

1. **增加不必要复杂度**: YAGNI 原则
2. **只有一个实现**: 不要过早抽象
3. **简单问题**: 不要用大炮打蚊子

### Go 的哲学

- **简单优于复杂**: Simple is better than complex
- **明确优于隐式**: Explicit is better than implicit
- **组合优于继承**: Favor composition over inheritance
- **接口小而精**: Small interfaces are better

## 参考资源

- Go Proverbs: https://go-proverbs.github.io/
- Effective Go: https://golang.org/doc/effective_go
- Go Code Review Comments: https://github.com/golang/go/wiki/CodeReviewComments
