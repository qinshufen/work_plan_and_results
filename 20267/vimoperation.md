| 快捷键   | 模式              | 作用        |
| ----- | --------------- | --------- |
| `h`   | Normal / Visual | 向左        |
| `j`   | Normal / Visual | 向下        |
| `k`   | Normal / Visual | 向上        |
| `l`   | Normal / Visual | 向右        |
| `5j`  | Normal / Visual | 向下移动 5 行  |
| `10k` | Normal / Visual | 向上移动 10 行 |

| 快捷键  | 模式              | 作用            |
| ---- | --------------- | ------------- |
| `w`  | Normal / Visual | 下一个单词开头       |
| `b`  | Normal / Visual | 上一个单词开头       |
| `e`  | Normal / Visual | 当前或下一个单词结尾    |
| `ge` | Normal / Visual | 上一个单词结尾       |
| `W`  | Normal / Visual | 下一个以空白分隔的“大词” |
| `B`  | Normal / Visual | 上一个“大词”       |
| `E`  | Normal / Visual | “大词”的结尾       |


| 快捷键   | 模式              | 作用              |
| ----- | --------------- | --------------- |
| `0`   | Normal / Visual | 行首第一列           |
| `^`   | Normal / Visual | 当前行第一个非空字符      |
| `$`   | Normal / Visual | 当前行结尾           |
% 跳到匹配的配对符号
| `g_`  | Normal / Visual | 当前行最后一个非空字符     |
| `f字符` | Normal / Visual | 跳到本行下一个指定字符     |
| `F字符` | Normal / Visual | 向左寻找指定字符        |
| `t字符` | Normal / Visual | 跳到指定字符前面        |
| `T字符` | Normal / Visual | 向左跳到指定字符后面      |
| `;`   | Normal / Visual | 重复上一次 `f/F/t/T` |
| `,`   | Normal / Visual | 反方向重复           |

文件中搜索
/{pattern} 跳转到本文件下一个pattern出现的地方
？{pattern} 上一个pattern出现的地方
* 搜寻当前光标下的单词 出现的下一个地方
n 往后查找 重复
N 往前查找 重复

mm 当前位置标记mark
'm 跳转到标记的位置
'' 上次跳转前的位置
'. 上次修改的位置
'^ 上次插入的位置

c 删除内容并进入insert模式
dd 删除这一行
dgg 删除到第一行
ye 复制到单词结尾
d$ 删除到行尾
dt; 删除到分号为止
diw 删除当前词

. 重复上一次修改
u 撤销上一次操作
ctrl r  u的反向操作


space sk 快捷键映射
| 快捷键      | 模式              | 作用           |
| -------- | --------------- | ------------ |
| `gg`     | Normal / Visual | 文件第一行        |
| `G`      | Normal / Visual | 文件最后一行       |
| `50G`    | Normal / Visual | 跳到第 50 行     |
| `:50`    | Command-line    | 跳到第 50 行     |
| `{`      | Normal / Visual | 上一个段落或代码块附近  |
| `}`      | Normal / Visual | 下一个段落或代码块附近  |
| `%`      | Normal / Visual | 匹配括号、方括号或花括号 |
| `Ctrl+o` | Normal          | 返回上一个跳转位置    |
| `Ctrl+i` | Normal          | 前进到下一个跳转位置   |


| 快捷键      | 模式     | 作用         |
| -------- | ------ | ---------- |
| `Ctrl+d` | Normal | 向下滚动半页     |
| `Ctrl+u` | Normal | 向上滚动半页     |
| `Ctrl+f` | Normal | 向下滚动一整页    |
| `Ctrl+b` | Normal | 向上滚动一整页    |
| `zz`     | Normal | 将当前行放到屏幕中央 |
| `zt`     | Normal | 将当前行放到屏幕顶部 |
| `zb`     | Normal | 将当前行放到屏幕底部 |


| 快捷键   | 原位置    | 进入后的位置             |
| ----- | ------ | ------------------ |
| `i`   | 光标当前字符 | 在字符前插入             |
| `a`   | 光标当前字符 | 在字符后插入             |
| `I`   | 当前行    | 行首第一个非空字符前         |
| `A`   | 当前行    | 行尾                 |
| `o`   | 当前行    | 在下方新建一行            |
| `O`   | 当前行    | 在上方新建一行            |
| `gi`  | 任意位置   | 回到上一次退出 Insert 的位置 |
| `Esc` | Insert | 返回 Normal 模式       |


| 快捷键      | 当前模式   | 作用          |
| -------- | ------ | ----------- |
| `v`      | Normal | 按字符选择       |
| `V`      | Normal | 按整行选择       |
| `Ctrl+v` | Normal | 矩形块选择       |
| `o`      | Visual | 在选区两端之间切换光标 |
| `gv`     | Normal | 重新选中上一次选区   |
| `Esc`    | Visual | 取消选择        |

复制3行 
3V
y


i = inside，里面，不包含边界
a = around，整体，包含边界


| 文本对象 | 含义        |
| ---- | --------- |
| `iw` | 当前单词内部    |
| `aw` | 当前单词及周围空格 |
| `i"` | 双引号内部     |
| `a"` | 包含双引号     |
| `i'` | 单引号内部     |
| `i(` | 圆括号内部     |
| `a(` | 包括圆括号     |
| `i[` | 方括号内部     |
| `i{` | 花括号内部     |
| `ip` | 当前段落内部    |
| `ap` | 当前整个段落    |

| 快捷键         | 模式     | 作用              |
| ----------- | ------ | --------------- |
| `Shift+h`   | Normal | 上一个 Buffer      |
| `Shift+l`   | Normal | 下一个 Buffer      |
| `[b`        | Normal | 上一个 Buffer      |
| `]b`        | Normal | 下一个 Buffer      |
| `Space ,`   | Normal | 搜索并切换 Buffer    |
| `Space b d` | Normal | 关闭当前 Buffer     |
| `Space b o` | Normal | 关闭其他 Buffer     |
| `Space b b` | Normal | 切回上一个 Buffer    |
| `Space b D` | Normal | 关闭 Buffer 和所在窗口 |

