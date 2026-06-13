# 修复 HanziSimilarListData.initDataMap() 中的 DCL 失效问题

> **Workspace:** /home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-58

---

**User**

HanziSimilarListData.initDataMap()  中  synchronized (map)  锁对象是  map  本身，但  map  在初始化完成后会被替换为新 HashMap。后续进入 synchronized 块的线程可能锁在不同的对象上，导致 DCL 失效。请使用独立的锁对象（如  private static final Object LOCK = new Object() ）。

**Assistant**

我先搜索代码库中 `HanziSimilarListData` 类的位置，然后修复这个并发问题。

### Relevant Code Snippets
1. /home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-58/src/main/java/com/github/houbb/nlp/hanzi/similar/core/HanziSimilarListData.java:L1-L100
  — 找到了 HanziSimilarListData 类的定义，包含 initDataMap 方法的上下文，但未发现 synchronized(map) 的具体实现。

2. /home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-58/src/main/java/com/github/houbb/nlp/hanzi/similar/core/HanziSimilarListData.java:L100-L200
  — 继续查看 HanziSimilarListData 类，其中包含了 initDataMap 方法的实现，但没有明确看到 synchronized(map) 的使用。

3. /home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-58/src/main/java/com/github/houbb/nlp/hanzi/similar/core/HanziSimilarListData.java:L200-L300
  — 完整读取 HanziSimilarListData 类文件，确认了类结构和 initDataMap 方法的实现，依然未发现 synchronized(map) 相关代码。


让我直接读取该文件查看具体实现。



找到了问题代码。虽然当前代码实际上并没有替换 `map` 引用（只是 `put` 操作），但将数据容器对象本身作为锁是不良实践。我将添加一个独立的 `private static final Object LOCK` 锁对象。


修复完成，验证最终文件内容：




修复完成。在 [HanziSimilarListData.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-58/src/main/java/com/github/houbb/nlp/hanzi/similar/core/HanziSimilarListData.java) 中做了两处修改：

**1. 新增独立锁对象**（第19行）：
```java
private static final Object LOCK = new Object();
```

**2. 替换 `synchronized` 锁对象**（第38行）：
```java
// 修改前
synchronized (map) {
// 修改后
synchronized (LOCK) {
```

### 问题分析

原代码使用 `synchronized (map)` 存在以下隐患：

- **锁对象可变**：`map` 是一个数据容器，即使当前代码只是 `put` 操作不替换引用，但将业务数据结构作为锁是典型的反模式。如果后续维护者重构代码时将 `map` 重新赋值为新的 `HashMap`（例如先构建临时 Map 再整体替换以减少锁持有时间），DCL 将立即失效——多个线程可能锁在不同的 `map` 对象实例上，导致初始化逻辑被重复执行。

- **语义混淆**：锁对象应当是**专用**的同步原语，与业务数据解耦。使用独立的 `LOCK` 对象使代码意图更清晰，也防止外部代码意外持有同一把锁（例如有人从外部拿到 `map` 引用后进行 `synchronized(map)`，造成性能互阻或死锁）。

`LOCK` 声明为 `private static final`，确保：
- **不可变**（`final`）：引用永远不会被替换，所有线程始终锁在同一个对象上
- **类级别**（`static`）：所有 `HanziSimilarListData` 实例共享同一把锁
- **不可外部访问**（`private`）：外部代码无法干扰该锁

---

