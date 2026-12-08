---
layout: post
title: 'SwissTable: A Cache-Friendly Design'
date: 2026-12-08 14:28 +0800
---

本文会介绍 swiss table 或者说 flat hash table 这个非常常用的数据结构。
并对比 std::unordered_map 说明它为什么快。

## Probing vs Chaining

任何哈希表，都会先让 H(key) 对 size n 取模，以初步确定元素 {key, value} pair 要插入的位置。
但 H(key) mod n 会存在冲突是不可避免的。处理冲突有两种常见的方法。

**拉链法** 
认为哈希表是 n 个链表。那么被取模到同一位置的 kv pair 只需要持续往链表里插入就行。

![[unordered_map-chaining.png]]

**探测法** 
则会持续尝试将 kv pair 插入下一个 slot, 直到找到空闲的 slot 为止。
*我们可以提前确定表有空间，所以不需要考虑找不到的情况*

拉链法在查找一个不存在的 key 时会更简单。
因为它只需要遍历 H(key) mod n 的桶，就可以判断 key 不存在。
而探测法则需要一直遍历到存在空闲 slot *或者遍历完数组*。
探测法还会放大冲突，对于原本不存在冲突但取模后相近的 key, 可能由于其他 key 的冲突而产生冲突。

这听起来拉链法会全面优于探测。但我们前面的讨论都只涉及抽象的算法。
考虑到真实的计算机，尤其是 cache，探测会在一些地方有优势。

假设冷启动查询某个有冲突的 key。
对于拉链法，在链表上的每一跳都存在数据依赖，会发生串行的 cache miss，需要串行读 DRAM。
而探测法的下一个位置不依赖读到的数据，可以直接计算。CPU 可以按照分支预测提前执行下一次 load，能够并行读取 DRAM。
并且，由于数据是连续的，探测法读取 DRAM 的总次数也会更少。

![[chaining-vs-probing-dram-timeline.svg]]

## Dense Hash Map

dense_hash_set 是一种使用探测法的哈希表实现。
它会把 kv 直接放入一个连续数组的 slot 中。
对于空的或者删除的 slot，会使用特殊的 key 作为哨兵。

![[dense-hash-map-layout.svg]]

类似探测法实现的哈希表必须特殊标记删除。
因为只有探测到空 slot 才能说明没有冲突。

dense_hash_set 具有我上一节所说的优点。
首先它的内存是连续的，具有比 unordered_map 好非常多的局部性，发生 cache miss 的概率低很多。
其次它具有更少的数据依赖，对 DRAM 的 load 可以并行发生。

<https://goog-sparsehash.sourceforge.net/doc/implementation.html>

## 提取元数据数组

假如一个 dense_hash_set 中有很多冲突。
那么在插入或删除的操作时，我们会读取很多 slot，但是只会用到它们的 key。

一个很合理的优化是把 AoS 改为 SoA。
我们将用于探测的部份和实际的值拆分为两个数组。

由于 key 的类型不确定，
SwissTable 是将 H(key) 中的 7 位以及表示占用/删除/空闲的状态位合并为一个 byte 的 Ctrl metadata。

![[swisstable-ctrl-byte.svg]]

这样一来，我们可以先在非常紧凑的 ctrl 数组中进行探测，直到发现 H2 相同再比较 key。
虽然只用了 7 位哈希，但足够大幅度减少对于 kv 的读取。

> [!NOTE] 但这样引入了数据依赖
> 拆为 SoA 后， 需要比较完 ctrl 才能知道需要读取的 kv 的地址。
> 可行的做法是逐组比较，在读取一组 ctrl 的同时通过预取指令提前 load 对应一组的所有 kv。

另一个优化是使用 SSE 指令。它可以允许我们比较 128 位的向量。
SwissTable 将 16 个 kv 作为一组，一组有 16 x 8 bits 的 ctrl 数组和 16 个 kv。
*内存中还是两个大数组。*
SwissTable 可以同时比较这 16 个 key 的 h2, 然后再继续在命中的位置上进一步判断。

## 三角数探测

探测法的主要缺点是会因为拥挤而导致冲突。
三角数探测可以让探测的位置更分散。

对于线性探测：

$$
\text{probe} (\text{hash}, k) = (hash + k) \bmod n
$$

三角数探测：

$$
\text{probe} (\text{hash}, k) = \left( hash + \dfrac{k \times (k+1)}{2} \right) \bmod n
$$

*k 为探测次数*

> [!NOTE] 通常使用三角数探测而不是二次探测的原因
> 二次探测是指直接加 k^2 再取模。
>
> 如果哈希表大小是 2 的幂次，
> 那么三角探测可以不重不漏的探测完整个哈希表。
> 而二次探测做不到。

对于 SwissTable 来说，会以组为单位进行三角数探测。

## 参考

- [CppCon 2017: Matt Kulukundis “Designing a Fast, Efficient, Cache-friendly Hash Table, Step by Step”](https://www.youtube.com/watch?v=ncHmEUmJZf4)
