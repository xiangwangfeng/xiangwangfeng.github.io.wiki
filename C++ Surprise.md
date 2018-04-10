# C++ Surprise

## emmmm

C++ 活到老学到老，总能发现新惊喜。


## Argument-dependent lookup

在做云信定义了如下方法

```C++

namespace nimlib
{
	IYixinCore_Create();
	ISerivce * GetServiceFromCore(int service_id);
}

```

在实际使用过程中会发现

```C++

int main()
{
	IService *service = GetServiceFromCore(); // compile success
	IYixinCore_Create();	//compile error
	return 0;
}

```

理由是在这过程中使用了基于实参的名字查找机制，即所谓的 `Argument-dependent lookup`。即为了某些场景的便利所提供的忽略 `namespace` 的名字查找方式，常见场景是运算符重载这种特殊函数。

具体可以参考 [1](https://abseil.io/tips/49) 和 [2](https://en.wikipedia.org/wiki/Argument-dependent_name_lookup)