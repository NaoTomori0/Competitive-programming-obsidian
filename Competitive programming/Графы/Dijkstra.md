---
title: Dijkstra — алгоритм Дейкстры
tags:
  - sp
  - topic
  - dijkstra
parent: "[[Графы]]"
order: 8.5
status: in-progress
created: 2026-12-26
importance: ⭐⭐⭐
---
# Dijkstra (алгоритм Дейкстры)

> [!abstract] Суть
> **Dijkstra** находит **кратчайшие пути от одной вершины** до всех остальных в графе с **неотрицательными** весами. Идея: жадно выбираем непосещённую вершину с минимальным расстоянием, релаксируем её соседей. С **кучей** (`priority_queue`) сложность `O(m log n)`, без кучи — `O(n²)`. **Не работает с отрицательными весами** — для них нужен Bellman-Ford.

## 🎯 Зачем это нужно

- Кратчайшие пути в графе с неотрицательными весами — самая частая задача.
- Дороги, сети, расстояния, минимальная стоимость.
- Основа для: 0-1 BFS (частный случай), A* (эвристика), Johnson (все пары с отрицательными).
- Восстановление пути.
- Multi-source Dijkstra (несколько стартов).

## 📐 Алгоритм (с кучей)

```cpp
vector<long long> dijkstra(int n, vector<vector<pair<int, int>>> &adj, int s)
{
    const long long INF = 1e18;
    vector<long long> dist(n, INF);
    priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<>> pq;
    dist[s] = 0;
    pq.push({0, s});

    while (!pq.empty())
    {
        auto [d, u] = pq.top();
        pq.pop();
        if (d > dist[u])
            continue; // устаревшая запись
        for (auto [v, w] : adj[u])
        {
            if (dist[u] + w < dist[v])
            {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }
    return dist;
}
```

**Идея:** `priority_queue` (min-heap) хранит пары `(расстояние, вершина)`. Каждый раз извлекаем вершину с минимальным расстоянием, релаксируем её соседей. Если для вершины есть устаревшая запись в куче (`d > dist[u]`) — пропускаем.

**Сложность:** `O(m log n)` — `m` релаксаций, каждая с `push`/`pop` в кучу `O(log n)`.

**Память:** `O(n + m)`.

> [!warning] `priority_queue` по умолчанию — max-heap
> Для Dijkstra нужен **min-heap**: `priority_queue<pair<ll,int>, vector<...>, greater<>>`. Без `greater<>` — неверный ответ.

## 📐 Алгоритм (без кучи, O(n²))

Для плотных графов (`m ~ n²`) или `n ≤ 500`:

```cpp
vector<long long> dijkstra_n2(int n, vector<vector<int>> &adj, int s)
{
    const long long INF = 1e18;
    vector<long long> dist(n, INF);
    vector<bool> used(n, false);
    dist[s] = 0;
    for (int iter = 0; iter < n; iter++)
    {
        int u = -1;
        for (int i = 0; i < n; i++)
            if (!used[i] && (u == -1 || dist[i] < dist[u]))
                u = i;
        if (u == -1 || dist[u] == INF)
            break;
        used[u] = true;
        for (int v = 0; v < n; v++)
            if (adj[u][v] != INF && dist[u] + adj[u][v] < dist[v])
                dist[v] = dist[u] + adj[u][v];
    }
    return dist;
}
```

**Сложность:** `O(n²)` — `n` итераций, каждая `O(n)` на поиск минимума + `O(n)` на релаксацию.

**Когда:** плотный граф (`m ~ n²`), `n ≤ 500`. `O(n²)` быстрее `O(m log n)` при `m ~ n²`.

## 🔍 Восстановление пути

```cpp
vector<int> dijkstra_path(int n, vector<vector<pair<int, int>>> &adj, int s, int t)
{
    const long long INF = 1e18;
    vector<long long> dist(n, INF);
    vector<int> parent(n, -1);
    priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<>> pq;
    dist[s] = 0;
    pq.push({0, s});
    while (!pq.empty())
    {
        auto [d, u] = pq.top();
        pq.pop();
        if (d > dist[u])
            continue;
        for (auto [v, w] : adj[u])
        {
            if (dist[u] + w < dist[v])
            {
                dist[v] = dist[u] + w;
                parent[v] = u;
                pq.push({dist[v], v});
            }
        }
    }
    if (dist[t] == INF)
        return {};
    vector<int> path;
    for (int v = t; v != -1; v = parent[v])
        path.push_back(v);
    reverse(path.begin(), path.end());
    return path;
}
```

**Сложность:** `O(m log n)` + `O(length)`.

## 🔍 Multi-source Dijkstra

**Задача:** несколько стартовых вершин с расстоянием 0. Найти расстояние до ближайшего старта.

```cpp
vector<long long> multi_dijkstra(int n, vector<vector<pair<int, int>>> &adj, vector<int> sources)
{
    const long long INF = 1e18;
    vector<long long> dist(n, INF);
    priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<>> pq;
    for (int s : sources)
    {
        dist[s] = 0;
        pq.push({0, s});
    }
    while (!pq.empty())
    {
        auto [d, u] = pq.top();
        pq.pop();
        if (d > dist[u])
            continue;
        for (auto [v, w] : adj[u])
            if (dist[u] + w < dist[v])
            {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
    }
    return dist;
}
```

**Сложность:** `O(m log n)`.

## 🧮 Сводка сложностей

| Алгоритм | Сложность | Память | Когда |
|---|---|---|---|
| Dijkstra с кучей | `O(m log n)` | `O(n + m)` | Разреженный граф, `n, m ≤ 10⁵` |
| Dijkstra без кучи | `O(n²)` | `O(n + m)` | Плотный граф, `n ≤ 500` |
| Восстановление пути | `+ O(length)` | `O(n)` | — |
| Multi-source | `O(m log n)` | `O(n + m)` | Несколько стартов |

## ⚠️ Типичные ошибки

- **Отрицательные веса** — Dijkstra не работает. Bellman-Ford.
- **`priority_queue` без `greater<>`** — max-heap вместо min-heap, неверный ответ.
- **`INF = 1e9`** — мало, если путь длиннее. `1e18` для `long long`.
- **`dist[u] + w` переполнение** — если `dist[u] = 1e18` и `w = 1e9`, сумма `1e18 + 1e9` в `long long` влезает, но если `INF = LLONG_MAX`, будет переполнение. Используй `INF = 1e18` и проверяй `dist[u] != INF`.
- **Устаревшие записи в куче** — не проверять `d > dist[u]` → лишние релаксации, может TLE (но не ошибка).
- **`int` для `dist`** — если путь может превысить `2·10⁹`, `long long`.
- **Мультирёбра** — в списке смежности будут дубликаты, Dijkstra всё равно выберет минимальное.
- **Петли (self-loop)** — `u == v`, `dist[u] + w < dist[u]` ложно для `w > 0`, ок.
- **`n = 0`** — пустой граф, ответ пустой.
- **`s` вне `[0, n)`** — выход за границы.
- **Dijkstra на ориентированном графе** — работает, если рёбра в списке смежности направленные.

## 🛠️ Чек-лист перед решением

- [ ] Все веса неотрицательные?
- [ ] `priority_queue` с `greater<>`?
- [ ] `INF` достаточного размера? (`1e18` для `long long`)
- [ ] `dist` типа `long long`?
- [ ] `dist[u] + w < dist[v]` — без переполнения?
- [ ] Устаревшие записи: `if (d > dist[u]) continue;`?
- [ ] Нужно восстановление? → `parent`.
- [ ] `m log n` укладывается в лимит?
- [ ] Плотный граф? → `O(n²)` без кучи.

## 🎯 Задачи для практики

> [!example] Упражнения
> 1. **База.** Дан граф `n ≤ 10⁵`, `m ≤ 10⁵`, веса неотрицательные. Найди кратчайшие расстояния от вершины 0. `O(m log n)`.
> 2. **Восстановление.** В задаче 1 выведи путь от 0 до `n-1`.
> 3. **Плотный граф.** `n = 300`, `m = 40000`. Сравни `O(m log n)` и `O(n²)`. Какой быстрее?
> 4. **Multi-source.** Сетка с несколькими источниками. Расстояние до ближайшего. `O(n·m log(n·m))` или 0-1 BFS, если веса 0/1.
> 5. **0-1 BFS.** Граф с весами 0/1. Реши через 0-1 BFS (`O(n + m)`) и через Dijkstra (`O(m log n)`). Сравни.
> 6. **Dijkstra на сетке.** Сетка `n × m` с весами. Кратчайший путь из `(0, 0)` в `(n-1, m-1)`. `O(n·m log(n·m))`.
> 7. **Отрицательные веса.** Граф с отрицательными весами. Dijkstra даёт неверный ответ. Проверь на маленьком примере.
> 8. **Кратчайший путь с ограничением.** Найди кратчайший путь, в котором не более `k` рёбер. Состояние `(v, k)`. `O(k·m log(k·n))`.
> 9. **Два пути.** Найди два непересекающихся пути минимальной суммарной длины. Продвинуто.
> 10. **Dijkstra с восстановлением.** В задаче 6 выведи путь. Проверь, что сумма весов равна `dist`.

## 🔗 Связанные темы

- [[BFS]] — кратчайшие пути в невзвешенном.
- [[Bellman-Ford]] — отрицательные веса.
- [[Floyd Warshall]] — все пары.
- [[BFS]] — частный случай Dijkstra (в BFS).
- [[Асимптотический анализ и оценка сложности]] — `O(m log n)` vs `O(n²)`.

---
*Обновлено: 2026-12-27*