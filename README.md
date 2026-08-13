# FallenFlower（涼花ちゃんの悩み）金钱修改完整流程

> 目标：为 Unity IL2CPP 游戏《涼花ちゃんの悩み》制作 Cheat Engine 脚本，实现手动设置金钱 + 指针链校准。
> 全部偏移与逻辑均经 IDA 反汇编和动态读写双重验证。

---

## 1. 游戏环境

| 项目 | 值 |
|---|---|
| 进程 | `FallenFlower.exe` |
| 游戏引擎 | Unity IL2CPP |
| 游戏模块 | `GameAssembly.dll`（含全部游戏逻辑） |
| 模块基址 | IDA 静态基址 `0x180000000`；运行时 ASLR 基址如 `0x7FFDE1B50000` |
| 辅助文件 | `dump\dump.cs`、`dump\il2cpp.h`（Il2Cpp 头文件）、`GameAssembly.dll.i64`（IDA 数据库） |

---

## 2. 关键数据结构与算法

### 2.1 金钱字段（PlayerStatus）

```
class PlayerStatus {
    ...
    [0x70] int32 money;   // 内存中的值 = 真实金钱 XOR 0x2B8F3B05
}
```

- **XOR 密钥**：`0x2B8F3B05`（十进制 730807045）
- 写入规则：`内存值 = 真实值 XOR 密钥`；读取时同样 XOR 还原。
- 证据（IDA 反汇编 `PlayerStatus$$set_Money` @ `0x18053BD70`）：

```asm
set_Money:
    xor edx, 2B8F3B05h     ; edx = 新值 XOR 密钥
    mov [rcx+70h], edx     ; this->money = edx
    retn
```

对应 `get_Money` @ `0x18053B770`：

```asm
get_Money:
    mov eax, [rcx+70h]     ; eax = this->money
    xor eax, 2B8F3B05h     ; 还原真实值
    retn
```

- set_Money 的 10 字节 AOB：`81 F2 05 3B 8F 2B 89 51 70 C3`

### 2.2 指针链（找到金钱地址）

```
GameAssembly.dll + 0x30CB6F8        → Player_TypeInfo (Il2CppClass*)
    [+0xB8]                         → static_fields
    [+0x00]                         → Player.Singleton（首个静态字段）
    [+0x58]                         → PlayerStatus*
    [+0x70]                         → money (int32)
```

CE 指针表达式：

```
[[[["GameAssembly.dll"+30CB6F8]+B8]+0]+58]+70
```

- `0x30CB6F8` 处（静态基址 `0x1830CB6F8`）被上百个函数（AlertHint、Bath、Bed、BGM 等）以 data 引用，是标准的 `Player_TypeInfo` 全局变量。
- 运行时实测解析结果示例：
  - `class=0x1CCB2DDDA80`
  - `static_fields=0x1CE42E35370`
  - `singleton=0x1CD91B25500`
  - `status=0x1CE42E9BE70`
  - `money addr=0x1CE42E9BEE0`

---

## 3. 方案设计

两套方案并存，互为兜底：

### 方案 A —— 指针链写入（F9）
1. 解析指针链得到 `moneyAddr`
2. 用户输入金额 `val`
3. 计算 `enc = val XOR 0x2B8F3B05`
4. `writeInteger(moneyAddr, enc)`，回读校验

### 方案 B —— Hook `set_Money`（最稳健）
- 在 `GameAssembly.dll+53BD70` 注入跳转，替换 10 字节原函数体。
- 钩子代码：
  - 把 `rcx`（this = PlayerStatus*）存入符号 `PlayerStatusPtr`（供方案 A 兜底）
  - 用固定值 `FixedMoneyValue` 覆盖每次 set_Money 调用 → 金钱恒定
- 用户勾选条目 3 启用，F11 设置固定金额。

```
[ENABLE]
alloc(FixedMoneyHook,128)
label(FixedMoneyValue)
label(PlayerStatusPtr)
registerSymbol(FixedMoneyValue)
registerSymbol(PlayerStatusPtr)

FixedMoneyHook:
  mov [PlayerStatusPtr],rcx
  mov edx,[FixedMoneyValue]
  xor edx,2B8F3B05
  mov [rcx+0x70],edx
  ret

FixedMoneyValue:
  dd 99999

PlayerStatusPtr:
  dq 0

GameAssembly.dll+53BD70:
  jmp FixedMoneyHook
  nop
  nop
  nop

[DISABLE]
GameAssembly.dll+53BD70:
  db 81 F2 05 3B 8F 2B 89 51 70 C3
unregisterSymbol(FixedMoneyValue)
unregisterSymbol(PlayerStatusPtr)
dealloc(FixedMoneyHook)
```

---

## 4. 踩坑记录（重要经验）

### 4.1 DropdownMenu 不能调用 Lua 函数
- **现象**：用 `<DropdownMenu><MenuItem>setMoney</MenuItem></DropdownMenu>`，用户选择后金钱不变。
- **原因**：CE 的 Dropdown 只是把条目的*值*设成该文本，**不会执行 Lua 函数**。
- **修复**：改用 `createHotkey(函数, 按键)` 绑定热键（F9/F10/F11）。

### 4.2 XML 中 `<` 字符破坏作弊表
- **现象**：加载报错 `(line 173 pos 22): Whitespace is not allowed here`。
- **原因**：Lua 脚本里的 `val < 0` 中的 `<` 被 XML 解析器当作标签开始。
- **修复**：改写为 `0 > val`（`>` 在 XML 文本中合法）。**Lua 脚本内禁止使用 `<`，可用 `>` 反向比较代替。**

### 4.3 AA 脚本地址必须用模块相对形式
- **错误**：`0x53BD70:` → CE 按*绝对地址*处理，会写错位置。
- **正确**：`GameAssembly.dll+53BD70:` → 自动解析 ASLR 基址。

### 4.4 AA 指令语法细节
- `mov [rcx+70h],edx` 无法编译 → 需写成 `mov [rcx+0x70],edx`。
- 未使用的 `label(...)` 声明会导致 "脚本中未定义标签" 错误，去掉即可。
- `auto_assemble_check` 只验证**语法**，不验证**地址语义**，务必人工核对。

### 4.5 CE MCP 桥接读取不稳定
- 桥接的 `readQword`/`readString` 在 CE 重启后可能长期返回 nil/0（连模块 PE 头都读不到），**不代表游戏或脚本有问题**。
- 通过自检（读模块头 `MZ`/`PE` 签名）区分"CE 读不了"与"指针真的为空"。

### 4.6 玩家类未实例化
- 在标题/菜单界面时 `Player_TypeInfo` 可能为 0 → 必须**进入实际游戏场景**后指针链才有效。

---

## 5. 最终 .CT 结构

| 条目 | 说明 | 热键 |
|---|---|---|
| 0 | 表头说明 | - |
| 1 | 设置金钱（先弹窗输入） | F9 |
| 2 | 校准 / 诊断（含读取自检） | F10 |
| 3 | Hook set_Money 固定金钱（勾选启用） | F11 |

Lua 关键函数：

- `readSelfTest(base)`：读 `MZ`/`PE` 签名，确认 CE 能否读进程。
- `resolveAll()`：解析指针链到 `moneyAddr`。
- `setMoney()`：F9。先输入金额，再指针链写入；失败自动回退到 `PlayerStatusPtr`。
- `calibrate()`：F10。逐步打印指针链每级地址 + 读取自检 + 方案 B 兜底源显示。
- `setFixedMoney()`：F11。设置方案 B 的固定金额（需先勾选条目 3）。

---

## 6. 验证结果

- 指针链偏移：IDA 反汇编 + 动态读取双重确认。
- 写入测试：写 888888 → 回读解码 888888 ✓；写 500000 → 回读 ✓；恢复 99999 → 回读 ✓。
- AA 钩子脚本：`auto_assemble_check` 通过。
- Lua 脚本：`loadfile` 编译通过。
- XML：整体解析通过。

---

## 7. 使用步骤

1. 启动游戏，进入**实际游戏场景**（有角色和金钱 HUD）。
2. CE 附加 `FallenFlower.exe`。
3. 加载 `FallenFlower_money.CT`，允许执行表内 Lua 脚本。
4. 按 **F9**，输入金额，回车。成功会打印 `OK: money=... written and verified`。
5. 若失败：按 **F10**，按输出定位问题（读不了→重新附加/管理员运行；TypeInfo null→进场景）。
6. 兜底方案：勾选条目 3，按 **F11** 设固定金额，此后游戏每次改金钱都会被强制为设定值。

---

## 8. 文件清单

| 文件 | 用途 |
|---|---|
| `dump\GameAssembly.dll.i64` | IDA 数据库（Player_TypeInfo@0x1830CB6F8、set_Money@0x18053BD70、get_Money@0x18053B770） |
| `dump\dump.cs` | 反编译的 C# 结构定义（字段偏移对照） |
| `dump\il2cpp.h` | Il2Cpp 运行时头文件（XOR_KEY=730807045 所在） |
| `FallenFlower_money.CT` | 最终 CE 作弊表（指针链 + Hook 双方案） |
