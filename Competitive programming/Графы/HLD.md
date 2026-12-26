---
title: HLD — heavy-light decomposition
tags:
  - sp
  - topic
  - hld
parent: "[[Графы]]"
order: 8.13
status: in-progress
created: 2026-12-26
importance: ⭐⭐
---
# HLD (heavy-light decomposition)

> [!abstract] Суть
> **HLD** — разбиение дерева на **тяжёлые пути** так, что любой путь в дереве разбивается на `O(log n)` отрезков. Каждый отрезок — contiguous в массиве (Euler tour по HLD), что позволяет использовать **segment tree** для запросов на пути и поддереве. **Запрос на путь:** `O(log² n)` (или `O(log n)` с некоторыми оптимизациями). **Запрос на поддерево:** `O(log n)` (один отрезок). Предподсчёт `O(n)`.

## 🎯 Зачем это нужно

- **Запросы на пути** в дереве: сумма, минимум, максимум, количество, обновление.
- **Запросы на поддереве** — через Euler tour HLD, `O(log n)`.
- **Обновления** на пути/поддереве.
- **LCA** через HLD (`O(log n)`).
- **Основа для:** пути с условиями, динамические деревья, задачи на «сумма на пути».

## 📐 Идея

**Тяжёлый ребёнок** вершины `u` — ребёнок с **максимальным размером поддерева**. Ребро `u → heavy[u]` — **тяжёлое**. Остальные — **лёгкие**.

**Свойство:** любой путь от корня до вершины содержит `O(log n)` лёгких рёбер (каждое лёгкое ребро уменьшает размер поддерева хотя бы вдвое). Значит, любой путь разбивается на `O(log n)` тяжёлых путей.

**HLD:** разбиваем дерево на тяжёлые пути. Каждый путь — последовательность вершин, где каждая (кроме последней) имеет тяжёлого ребёнка. В массиве `pos[u]` — позиция вершины в Euler tour HLD, `head[u]` — начало тяжёлого пути, содержащего `u`.

**Свойство:** вершины одного тяжёлого пути идут **подряд** в массиве `pos`. Значит, путь — это отрезок `[pos[head], pos[u]]`.

## 📐 Построение

```cpp
vector<vector<int>> adj;
vector<int> parent, depth, heavy, head, pos, sz;
int cur_pos = 0;

int dfs_size(int u, int p)
{
    parent[u] = p;
    sz[u] = 1;
    int max_sz = 0;
    for (int v : adj[u])
    {
        if (v == p)
            continue;
        depth[v] = depth[u] + 1;
        int s = dfs_size(v, u);
        sz[u] += s;
        if (s > max_sz)
        {
            max_sz = s;
            heavy[u] = v;
        }
    }
    return sz[u];
}

void decompose(int u, int h)
{
    head[u] = h;
    pos[u] = cur_pos++;
    if (heavy[u] != -1)
        decompose(heavy[u], h);
    for (int v : adj[u])
        if (v != parent[u] && v != heavy[u])
            decompose(v, v);
}

// запуск
dfs_size(0, -1);
decompose(0, 0);
```

**Сложность:** `O(n)`.

**`head[u]`** — начало тяжёлого пути, содержащего `u`.
**`pos[u]`** — позиция `u` в массиве (0..n-1).

## 📐 Запрос на путь

```cpp
// Например, сумма на пути u-v
long long query_path(int u, int v, SegmentTree &st)
{
    long long res = 0;
    while (head[u] != head[v])
    {
        if (depth[head[u]] < depth[head[v]])
            swap(u, v);
        res += st.query(pos[head[u]], pos[u]);
        u = parent[head[u]];
    }
    if (depth[u] > depth[v])
        swap(u, v);
    res += st.query(pos[u], pos[v]);
    return res;
}
```

**Идея:** пока `u` и `v` в разных тяжёлых путях, поднимаем ту, чей `head` глубже, и добавляем отрезок `[pos[head], pos[u]]`. Когда в одном пути — добавляем `[pos[u], pos[v]]` (с учётом глубины).

**Сложность:** `O(log² n)` — `O(log n)` итераций, каждая с `O(log n)` запросом в segment tree.

**Оптимизация:** `O(log n)` возможно с более сложными структурами (но редко нужно).

## 📐 Запрос на поддерево

**Свойство:** поддерево `u` — это **непрерывный отрезок** в `pos`, потому что `decompose` обходит поддерево `u` целиком. `pos[u]` — начало, `pos[u] + sz[u] - 1` — конец.

```cpp
long long query_subtree(int u, SegmentTree &st) { return st.query(pos[u], pos[u] + sz[u] - 1); }
```

**Сложность:** `O(log n)` — один запрос в segment tree.

## 📐 LCA через HLD

```cpp
int lca(int u, int v)
{
    while (head[u] != head[v])
    {
        if (depth[head[u]] < depth[head[v]])
            swap(u, v);
        u = parent[head[u]];
    }
    return depth[u] < depth[v] ? u : v;
}
```

**Сложность:** `O(log n)`.

**Идея:** поднимаем ту вершину, чей `head` глубже, пока не окажемся в одном тяжёлом пути. Тогда LCA — та, что мельче.

## 🔍 Пример: сумма на пути с обновлениями

```cpp
// Segment tree с суммой
SegmentTree st(n);
// ... инициализация по pos[u] ...

// обновить вершину u
void update(int u, long long val)
{
    st.update(pos[u], val);
}

// сумма на пути u-v
long long query_path(int u, int v)
{
    long long res = 0;
    while (head[u] != head[v])
    {
        if (depth[head[u]] < depth[head[v]])
            swap(u, v);
        res += st.query(pos[head[u]], pos[u]);
        u = parent[head[u]];
    }
    if (depth[u] > depth[v])
        swap(u, v);
    res += st.query(pos[u], pos[v]);
    return res;
}
```

**Сложность:** `O(log² n)` на запрос, `O(log n)` на обновление.

## 🔍 Пример: максимум на пути

```cpp
long long query_max_path(int u, int v)
{
    long long res = -INF;
    while (head[u] != head[v])
    {
        if (depth[head[u]] < depth[head[v]])
            swap(u, v);
        res = max(res, st.query_max(pos[head[u]], pos[u]));
        u = parent[head[u]];
    }
    if (depth[u] > depth[v])
        swap(u, v);
    res = max(res, st.query_max(pos[u], pos[v]));
    return res;
}
```

**Сложность:** `O(log² n)`.

## 🧮 Сводка сложностей

| Операция | Сложность |
|---|---|
| Предподсчёт | `O(n)` |
| LCA | `O(log n)` |
| Запрос на путь | `O(log² n)` |
| Запрос на поддерево | `O(log n)` |
| Обновление вершины | `O(log n)` |
| Обновление пути | `O(log² n)` |

## ⚠️ Типичные ошибки

- **`heavy[u] = -1`** — если нет детей. Инициализируй `-1`.
- **`decompose` не обходит тяжелого ребёнка первым** — тогда `pos` не будет contiguous для поддерева. Обходи `heavy` **первым**.
- **`head[u]` не инициализирован** — мусор.
- **`pos[u]` не инициализирован** — мусор.
- **`parent[root] = -1`** — проверяй при подъёме.
- **`while (head[u] != head[v])`** — цикл, пока в разных путях. Если `u == v` — `head` одинаковый, выходим.
- **`depth[head[u]] < depth[head[v]]`** — поднимаем ту, чей `head` глубже. Если наоборот — бесконечный цикл.
- **`query_path` для `u == v`** — `[pos[u], pos[u]]`, ок.
- **Segment tree по `pos`, а не по `u`** — индексы другие.
- **`query_subtree`: `pos[u] + sz[u] - 1`** — не `sz[u]`. Размер поддерева в вершинах, отрезок `[pos[u], pos[u] + sz[u] - 1]`.
- **Рекурсия на `n = 10⁵`** — stack overflow. Итеративно или увеличить стек.
- **Лес** — HLD для леса (виртуальный корень или несколько HLD).

## 🛠️ Чек-лист перед решением

- [ ] Дерево? (HLD для леса — виртуальный корень.)
- [ ] `heavy` инициализирован `-1`?
- [ ] `decompose` обходит `heavy` первым?
- [ ] `head`, `pos` инициализированы?
- [ ] `parent[root] = -1`?
- [ ] `while (head[u] != head[v])` — правильное условие?
- [ ] `depth[head[u]] < depth[head[v]]` — поднимаем ту, чей `head` глубже?
- [ ] Segment tree по `pos`?
- [ ] `query_subtree`: `pos[u] + sz[u] - 1`?
- [ ] Рекурсия `≤ 10⁵`?
- [ ] `int` или `long long` для значений?

## 🎯 Задачи для практики

> [!example] Упражнения
> 1. **База.** Дано дерево `n ≤ 10⁵`. Построй HLD. Выведи `head`, `pos` для каждой вершины.
> 2. **LCA.** Через HLD. Сравни с binary lifting. `O(log n)`.
> 3. **Сумма на пути.** Дано дерево с весами. Сумма на пути `u-v`. `O(log² n)`.
> 4. **Максимум на пути.** То же, но максимум. `O(log² n)`.
> 5. **Поддерево.** Сумма/максимум на поддереве `u`. `O(log n)`.
> 6. **Обновление.** Обновить вес вершины. `O(log n)`.
> 7. **Путь с обновлениями.** Сумма на пути + обновления. `O(log² n)` на запрос.
> 8. **Количество на пути.** Количество вершин с весом `> x` на пути. `O(log² n)` с segment tree с сортированными списками (или offline).
> 9. **LCA + HLD.** Проверь: `lca(u, v)` через HLD == через binary lifting.
> 10. **Сравнение.** Сумма на пути через HLD vs через LCA + префиксные суммы. HLD быстрее при обновлениях.

## 🔗 Связанные темы

- [[LCA и двоичный подъем]] — LCA через binary lifting.
- [[DFS]] — `pos`, `head`.
- [[Продвинутые структуры данных]] — segment tree, Fenwick.
- [[centroid decomposition]] — альтернатива для запросов на дереве.
- [[DFS]] — `tin`/`tout` для поддерева (альтернатива HLD).

---
*Обновлено: 2026-12-27*