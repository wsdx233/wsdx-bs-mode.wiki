# 炸队指令MOD文档

## 说明
本文档适用于V 1.2.1 FIX的指令MOD
By Wsdx233

[指令MOD Gitee开源链接](https://gitee.com/wsdx233/bombsquad-chat-command/)

## 游戏内操作

`cfp()`: 当前游戏第一个玩家。

### 示例
``` python
# 获取当前游戏的第一个玩家对象
player = D.cfp()

# 打印玩家的名称
print(player.get_name())

# 获取玩家的得分
score = player.get_score()
print("得分:", score)

# 设置玩家的颜色
player.set_color((0, 1, 0))  # 使用 RGB 值设置颜色

# 发送消息给玩家
D.s("欢迎加入游戏！", target_player=player)
```

`_cfp()`: 当前游戏第一个玩家(备用方法,在多人游戏中不会被修改为`发送消息者`的版本，和兼容老版本逻辑的操作)。

`pn()`: 玩家节点(Node)对象。

`pa()`: 玩家演员(Actor)对象。

`cfb()`: 当前游戏第一个机器人。

`cb()`: 当前游戏机器人(是一个List)。

`g()`: 获取当前游戏的全局节点。

## 获取
`a()`：获取当前活动（Activity），返回一个 `ba.Activity` 对象。

`fs()`：获取当前前台 Session，返回一个 `ba.Session` 对象。

`cls(pack, name)`：从指定的包 `pack` 中导入类 `name` 并返回该类的对象。

`itd(package, name)`: 导入类到Debugger类。之后可以通过`D.p[ClassName]`如`D.pSpazBot`来访问这个类。


## 输出
`s(*s, **kwargs)`：在屏幕上弹出一条消息。参数 `s` 为消息内容，支持多参数和格式化字符串，`kwargs` 中 `transient` 的值默认为 True，表示该消息会自动消失。

`p(s)`：在聊天框打印输出信息 `s`，支持字符串和列表类型。

`lp(s)`：在聊天框打印多行信息 `s`。

`alp(s, n=80)`：打印自动换行信息 `s`，换行宽度为 `n`。

`cdt(obj, to)`: 输出转换Dir结果到文件。这是调试某个类内容的最佳方式，可以让你得到类的简单文档。

`log(path, str)`: 输出日志到指定文件(可以看作是给某文件追加内容)。

## 执行
`f(i, f, l)`：循环执行 `f` 函数，执行次数为 `i`，如果 `l` 为 True，则在执行 `f` 时传入参数 `id`。

`ce(c)`：在上下文环境中执行字符串 `c`，返回执行结果。

`lf(n, c)`：将字符串 `c` 中的代码作为一个函数定义，并将其赋值给属性名为 `n` 的方法。

`fe(i, s)`：循环执行字符串 `s`，执行次数为 `i`。

`si(s)`：发送联网消息 `s`。

`te(code)`: 尝试运行代码(with Try-Except)。

`fr(a)`: 返回参数a。

`tm(p)`: 运行mod（带报错）。

## 修改

`mm(pack, name, old, code)`：修改原方法 `old`，使其执行 `code` 后再执行原方法。该方法会导入 `pack` 包中的所有对象，并修改 `name` 中的方法。

`ac(name, handler, info=None)`：新增一个命令，`name` 为命令名(可以是List以此添加多个命令名对应同一个功能如`["帮助","help"]`)，`handler` 为命令处理函数，`info` 为命令的说明信息。

#### 示例
``` python
#在聊天框输入运行时请添加前缀
ac("test",lambda d: d.s("Test"))
#之后输入 /test 查看效果
```

### 衍生修改函数

`mmb(pack, name, old, code)`：与 `mm()` 类似，但是先执行原方法，再执行 `code`。

`mmaa(pack, name, old, code)`：与 `mm()` 类似，但是可以接受任意参数。

`smaa(pack, name, old, code)`：与 `mmaa()` 类似，但是不执行原方法。

`bmaa(pack, name, old, code)`：与 `mmaa()` 类似，但是在原方法后执行 `code`。
D类是一个调试工具类，包含了多个方法：

`sma(pack, name, old, arg, code)`: 带参数设置方法。

`sm(pack, name, old, code)`: 设置方法。

`sa(pack, name, attr, new)`: 设置属性。

`mod(obj, name, _by)`: 修改方法。

#### 推荐使用`MOD`方法进行函数修改

以下是使用`mod`方法的示例：

```python
import ba

# 创建一个自定义的玩家类
class MyPlayer(ba.Player):
    def on_hit(self):
        print("玩家被击中了！")

# 创建一个玩家对象
player = MyPlayer()

# 使用mod方法修改玩家对象的on_hit方法
def new_on_hit(self):
    print("修改后的on_hit方法！")
    # 调用原始的on_hit方法
    self._MyPlayer__on_hit()

# 将修改后的方法设置为玩家对象的新方法
ba.D.mod(player, "on_hit", new_on_hit)

# 调用玩家对象的on_hit方法
player.on_hit()
```

输出：
```
修改后的on_hit方法！
玩家被击中了！
```

在上面的示例中，我们创建了一个自定义的玩家类`MyPlayer`，并定义了其中的`on_hit`方法。然后，使用`mod`方法将玩家对象`player`的`on_hit`方法修改为`new_on_hit`方法。`new_on_hit`方法在执行自定义的操作后，调用了原始的`on_hit`方法。最后，我们调用了玩家对象的`on_hit`方法，输出了修改后的结果。

通过使用`mod`方法，可以在不修改原始类定义的情况下，对方法进行修改和扩展，实现自定义的功能。



`me(msg, by)`: 修改Message。

`mr(msg)`: 恢复Message。

#### ME和MR的使用

以下是`me`和`mr`方法的使用示例：

```python
# 示例1：修改Message类的初始化方法
class MyMessage(ba.Message):
    def __init__(self, text):
        super().__init__(text)
        self.custom_property = None

# 创建一个Message对象并修改其初始化方法
msg = ba.Message("Hello")
D.me(msg, lambda self, *args, **kwargs: print("Modified initialization method"))

# 示例2：恢复Message类的初始化方法
D.mr(msg)  # 恢复原始的初始化方法

# 示例3：在Message子类中使用me和mr
class MyMessage(ba.Message):
    def __init__(self, text):
        super().__init__(text)
        self.custom_property = None

msg = MyMessage("Hello")

# 修改初始化方法
D.me(msg, lambda self, *args, **kwargs: print("Modified initialization method"))

# 恢复原始的初始化方法
D.mr(msg)
```

通过调用`me`方法，您可以修改对象的方法，并传入自定义的方法作为参数。这将改变对象的行为。而`mr`方法用于恢复对象的原始方法，使其回到初始状态。在示例中，我们展示了如何在`Message`类及其子类中使用这两个方法。

## 杂项
`mls(s, n=20)`: 转为多行字符串。

## 内部操作函数
`_open_show_error()`: 打开显示错误。

`_close_show_error()`: 关闭显示错误。

`cc()`: 发送指令。

`u()`: 刷新检查未处理事件。

`reload(mname)`: 重新加载某个模组。

`save()`: 保存指令列表。

`load()`: 加载指令列表。
