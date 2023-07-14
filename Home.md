这里是从ha3 搞出的一些代码，主要是expression 部分
## 背景
havenask 的代码过于庞大， 而且有依赖了好多阿里自带的库，在阅读代码时，把一些模块代码单独拿出来，尝试复用和学习下。恰逢，正在搞bison和flex 就把相关的代码截取出来。

## 环境
docker 里面有依赖的dockerfile 可以自行编译 

## bazel 编译
```
bazel build aios/expression:expression
```
