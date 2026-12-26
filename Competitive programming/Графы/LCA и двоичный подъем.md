---
title: LCA и двоичный подъем
tags:
  - sp
  - topic
  - lca
parent: "[[Графы]]"
order: 8.12
status: in-progress
created: 2026-12-26
importance: ⭐⭐⭐
---
# LCA и двоичный подъем

> [!abstract] Суть
> **LCA** (Lowest Common Ancestor) — наименьший общий предок двух вершин в дереве. **Binary lifting** (двоичный подъем) — техника предподсчёта: `up[i][j]` = `2^j`-й предок вершины `i`. Предподсчёт `O(n log n)`, запрос `O(log n)`. Альтернатива: **Euler tour + RMQ** (`O(n log n)` предподсчёт, `O(1)` запрос). LCA — основа для расстояний в дереве, путей, k-го предка, HLD, centroid decomposition.

## 🎯 Зачем это нужно

- **Расстояние между вершинами** в дереве: `dist(u, v) = depth[u] + depth[v] - 2·depth[lca(u, v)]`.
- **Путь в дереве** — через LCA.
- **k-й предок** — с binary lifting.
- **Проверка предка** — `u` предок `v` ⇔ `tin[u] < tin[v] && tout[v] < tout[u]` (Euler tour).
- **HLD** — использует LCA-идеи.
- **Centroid decomposition** — использует LCA для расстояний.
- **Задачи на дерево** — «на каком расстоянии», «на пути», «LCA».

## 📐 Binary lifting

**Идея:** `up[i][j]` = `2^j`-й предок вершины `i` (или `-1`, если нет). Тогда:
- `up[i][0]` = родитель `i`.
- `up[i][j] = up[up[i][j-1]][j-1]` — `2^j`-й предок = `2^(j-1)`-й предок от `2^(j-1)`-го предка.

**Предподсчёт:** DFS от корня, заполняем `up[i][0]` и `depth[i]`, затем для `j = 1..LOG` заполняем `up[i][j]`.

```cpp
const int LOG = 20; // для n ≤ 10⁶, 2^20 > 10⁶
vector<vector<int>> up(n, vector<int>(LOG));
vector<int> depth(n);

void dfs(int u, int p)
{
    up[u][0] = p;
    for (int j = 1; j < LOG; j++)
        up[u][j] = up[u][j - 1] == -1 ? -1 : up[up[u][j - 1]][j - 1];
    for (int v : adj[u])
        if (v != p)
        {
            depth[v] = depth[u] + 1;
            dfs(v, u);
        }
}
```

**Сложность:** `O(n log n)`.

**Альтернатива:** заполнять `up` в BFS/DFS итеративно.

## 📐 Запрос LCA

```cpp
int lca(int u, int v)
{
    // поднимаем u до глубины v
    if (depth[u] < depth[v])
        swap(u, v);
    int diff = depth[u] - depth[v];
    for (int j = 0; j < LOG; j++)
        if (diff & (1 << j))
            u = up[u][j];

    if (u == v)
        return u;

    // поднимаем оба до LCA
    for (int j = LOG - 1; j >= 0; j--)
        if (up[u][j] != up[v][j])
        {
            u = up[u][j];
            v = up[v][j];
        }
    return up[u][0];
}
```

**Сложность:** `O(log n)` — `log n` шагов.

**Идея:**
1. Выравниваем глубины: поднимаем `u` до глубины `v`.
2. Если `u == v` — `v` предок `u`, LCA = `v`.
3. Иначе поднимаем оба до тех пор, пока их предки не станут равны. Затем `up[u][0]` — LCA.

## 🔍 Пример: расстояние в дереве

```cpp
int dist(int u, int v)
{
    int w = lca(u, v);
    return depth[u] + depth[v] - 2 * depth[w];
}
```

**Сложность:** `O(log n)`.

## 🔍 Пример: k-й предок

```cpp
int kth_ancestor(int u, int k)
{
    for (int j = 0; j < LOG; j++)
        if (k & (1 << j))
            u = up[u][j];
    return u;
}
```

**Сложность:** `O(log n)`.

**Когда:** «найди предка на расстоянии `k`», «путь вверх на `k`».

## 🔍 Пример: проверка предка (через tin/tout)

```cpp
bool is_ancestor(int u, int v) { return tin[u] <= tin[v] && tout[v] <= tout[u]; }
```

**Сложность:** `O(1)`.

**Идея:** `u` — предок `v` ⇔ `v` в поддереве `u` ⇔ `tin[u] <= tin[v] < tout[u]`. (При `timer` увеличивается при входе и выходе.)

## 🔍 Пример: LCA через Euler tour + RMQ

**Идея:** Euler tour — обход дерева, где каждая вершина добавляется при входе и после каждого возврата из ребёнка. LCA(`u`, `v`) — вершина с минимальной глубиной на отрезке между первым вхождением `u` и первым вхождением `v`.

**Предподсчёт:** `O(n)` Euler tour + `O(n log n)` sparse table. **Запрос:** `O(1)`.

```cpp
vector<int> euler, first, depth;
void euler_tour(int u, int p)
{
    first[u] = euler.size();
    euler.push_back(u);
    for (int v : adj[u])
        if (v != p)
        {
            depth[v] = depth[u] + 1;
            euler_tour(v, u);
            euler.push_back(u);
        }
}
// sparse table по глубинам, RMQ на отрезке [first[u], first[v]]
```

**Сложность:** `O(n log n)` предподсчёт, `O(1)` запрос.

**Когда:** много запросов, нужен `O(1)`.

## 🔍 Пример: LCA с восстановлением пути

```cpp
vector<int> path(int u, int v)
{
    int w = lca(u, v);
    vector<int> res;
    for (int x = u; x != w; x = up[x][0])
        res.push_back(x);
    res.push_back(w);
    vector<int> tail;
    for (int x = v; x != w; x = up[x][0])
        tail.push_back(x);
    reverse(tail.begin(), tail.end());
    for (int x : tail)
        res.push_back(x);
    return res;
}
```

**Сложность:** `O(length · log n)` или `O(length)` (если идти по `up[x][0]`).

## 📊 Сводка сложностей

| Алгоритм | Предподсчёт | Запрос | Память |
|---|---|---|---|
| Binary lifting | `O(n log n)` | `O(log n)` | `O(n log n)` |
| Euler tour + RMQ | `O(n log n)` | `O(1)` | `O(n log n)` |
| Проверка предка | `O(n)` | `O(1)` | `O(n)` |
| Расстояние | `O(n log n)` | `O(log n)` | `O(n log n)` |
| k-й предок | `O(n log n)` | `O(log n)` | `O(n log n)` |

## ⚠️ Типичные ошибки

- **`LOG` мало** — `LOG = 20` для `n ≤ 10⁶` (2²⁰ = 1 048 576). Для `n = 10⁶` — `LOG = 20` ок. Для `n = 10⁷` — `LOG = 24`.
- **`up[root][0] = -1`** — корень без родителя. В `up[u][j]` проверяй `-1`.
- **`up[up[u][j-1]][j-1]` при `up[u][j-1] == -1`** — выход за границы. Проверяй.
- **`diff & (1 << j)` при `j ≥ 31`** — UB. `LOG ≤ 30` для `int`. Для `long long` — `LOG ≤ 62`.
- **`depth` не инициализирован** — мусор.
- **Корень — не 0** — `dfs(0, -1)` или `dfs(root, -1)`.
- **Лес, а не дерево** — LCA для леса не определён (нужен виртуальный корень).
- **`lca(u, u) = u`** — проверь.
- **`lca` для `u`, `v` в разных компонентах** — не определено. Проверяй.
- **Euler tour: `first[u]` не инициализирован** — мусор.
- **RMQ: sparse table по `depth[euler[i]]`** — не по `euler[i]`. Индексы — вершины, значения — глубины.
- **`int` для `depth`** — до `n ≤ 10⁶`, ок. Для `n ≤ 10⁹` — `long long`.

## 🛠️ Чек-лист перед решением

- [ ] Дерево? (LCA для леса не определён.)
- [ ] `LOG` достаточно? (`LOG = ceil(log2(n)) + 1`)
- [ ] `up[root][0] = -1`?
- [ ] `up[up[u][j-1]][j-1]` с проверкой `-1`?
- [ ] `depth` инициализирован?
- [ ] `dfs(root, -1)`?
- [ ] `lca(u, u) = u`?
- [ ] `lca` для разных компонент — проверка?
- [ ] Euler tour: `first[u]` инициализирован?
- [ ] RMQ по `depth[euler[i]]`?
- [ ] `int` или `long long` для `depth`?

## 🎯 Задачи для практики

> [!example] Упражнения
> 1. **База.** Дано дерево `n ≤ 10⁵`. Предподсчитай `up` и `depth`. Отвечай на `q ≤ 10⁵` запросов LCA. `O((n + q) log n)`.
> 2. **Расстояние.** Для каждой пары `(u, v)` — расстояние в дереве. `O(log n)` на запрос.
> 3. **k-й предок.** Для `q` запросов «k-й предок `u`» — `O(log n)`.
> 4. **Проверка предка.** Через `tin`/`tout`. `O(1)` на запрос.
> 5. **Euler tour + RMQ.** Реализуй LCA через Euler tour. Сравни с binary lifting на `n = 10⁵`, `q = 10⁵`.
> 6. **Путь.** Выведи путь между `u` и `v` в дереве. `O(length + log n)`.
> 7. **LCA на дереве с весами.** Расстояние с весами рёбер. `dist(u, v) = wdist[u] + wdist[v] - 2·wdist[lca]`.
> 8. **LCA и диаметр.** Найди диаметр дерева через LCA (максимальное расстояние). `O(n log n)`.
> 9. **LCA в лесу.** Виртуальный корень, соединённый со всеми корнями. LCA для разных компонент = виртуальный корень.
> 10. **LCA с восстановлением.** В задаче 6 выведи путь. Проверь, что длина = `dist(u, v)`.

## 🔗 Связанные темы

- [[DFS]] — Euler tour, `tin`/`tout`.
- [[BFS]] — depth в дереве.
- [[HLD]] — использует LCA-идеи.
- [[centroid decomposition]] — использует LCA для расстояний.
- [[Продвинутые структуры данных]] — sparse table для RMQ.

---
*Обновлено: 2026-12-27*