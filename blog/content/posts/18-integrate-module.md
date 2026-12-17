---
title: 18-接入配置模块
date: '2026-12-12T00:00:00+08:00'
categories:
- 笔记
tags:
- GO
- project
---

# 第四次作业: 缓存实现

## 锁

读锁, 共享锁, 并发度高, 比读锁性能高

```go
type Lockstruct struct{
// 用值类型, 下面的接收器函数就要传指针, 不用显示初始化
  lock sync.Mutex
}

type Lockstruct struct{
// 用指针类型就需要显示初始化
  lock *sync.Mutex
}
// 否则会空指针
func NewLockstruct() *Lockstruct{
  return &Lockstruct{
    lock: new(sync.Mutex),
  }
}


// 用指针类型, 否则会拷贝一份, 造成锁失效
func (l *Lockstruct) LockDemo(){
  l.lock()
  // 防止panic 不释放锁
  defer a.unlock()
  }
```

# 配置

## 配置来源

- 启动参数, 命令行参数
- 环境变量
- 配置文件, `yaml`, `json`, `toml`, `ini`
- 配置中心, `nacos`, `apollo`, `etcd`, `consul`

不同配置有不同的优先级, 例如: 启动参数 > 环境变量 > 配置文件 > 配置中心

*两次加载*:: 第一次加载基本配置(日志, 配置中心), 第二次完全加载(初始化日志模块...)

## `viper` 读取本地配置

```go
func initConfig() {
  viper.SetConfigName("dev") // 配置文件名
  viper.SetConfigType("yaml") // 配置文件类型
  viper.AddConfigPath("./config") // 配置文件路径
  err := viper.ReadInConfig() // 读取配置文件
  if err != nil {
    panic(fmt.Errorf("Fatal error config file: %s \n", err))
  }
}
```

### `viper` 在不同环境加载不同的配置文件

利用 viper 读取启动参数, 例如: `--env=dev`, `--env=prod`, 然后根据不同的环境加载不同的配置文件

## 远程控制中心

### 用 `viper` 接入 `etcd`

```go
// 需要导入远程包
_ "github.com/spf13/viper/remote"

func initViperRemote(){
	err := viper.AddRemoteProvider("etcd3",
		"https://127.0.0.1:12379", "/webook")
	if err != nil {
		panic(err)
	}
	viper.SetConfigType("yaml")
	err = viper.ReadConfig()
	if err != nil {
		panic(err)
	}
}
```

## 监听配置变更

注意: `viper` 也支持监听配置变更

- `viper.WatchConfig()` 监听配置文件变更, 在所有 `SetConfigFile` 或 `AddConfigPath` 的路径下监听配置文件变更
- `viper.WatchRemoteConfig()` 监听远程配置变更, 需要导入远程包 `github.com/spf13/viper/remote`

```go
func initViper() {
	cffile := pflag.String("config", "config/dev.yaml",
		"config file path")
	pflag.Parse()
	viper.SetConfigFile(*cffile)


	viper.WatchConfig()
	viper.OnConfigChange(func(in fsnotify.Event){
		fmt.Println(in.Name, in.Op)
	})

	err := viper.ReadInConfig()
	if err != nil {
		panic(fmt.Errorf("fatal error config file: %w", err))
	}
}
```

# 配置建议

## 使用统一的抽象的 API 而不是具体的实现

不建议直接使用 `viper`, `nacos`, `etcd`, `consul` 等具体实现, 而是使用统一的抽象的 API, 例如: `github.com/spf13/cast`, `github.com/mitchellh/mapstructure`, `github.com/knadh/koanf` 等
err := viper.ReadInConfig()

## 将和配置有关的操作, 限定在初始化过程中

当切换 `viper` 等框架的时候, 只需要修改初始化的代码, 而不需要修改业务代码

# 指南

## 帮公司引入远程配置中心

提供远程配置中心

- 提供统一的配置 API, 像 `viper` 的 API
- 研发一个 Web 界面
  - 集成权限控制
    - 某部们, 某小组只能读取某个路径下的配置
    - 关键配置, 只有特定人才可以查看或者修改
  - 集成版本控制, 可以快速回滚
  - 集成环境控制, 快速在不同环境之间同步配置
  - 集成变更流程和审批流程
  - 灰度发布
