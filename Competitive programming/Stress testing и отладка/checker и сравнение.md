---
title: Checker и сравнение ответов
tags:
  - sp
  - topic
  - checker
parent: "[[Stress testing и отладка]]"
order: 17.3
status: in-progress
created: 2026-12-27
importance: ⭐⭐⭐
---
# Checker и сравнение ответов

> [!abstract] Суть
> **Стресс-стенд** повторяет цикл: генератор создаёт вход, запускаются проверяемое решение и эталон, затем сравниваются **вывод**, **код возврата** и **время**. Для единственного ответа достаточно побайтового сравнения (`diff` или `cmp`). Если правильных ответов много, ответ вещественный или формат особый, пишется **checker** — программа, проверяющая корректность ответа. Отдельные сборки с ASan, UBSan и `_GLIBCXX_DEBUG` ловят падения, утечки и UB.

## 🎯 Зачем это нужно

- Код возврата отличает WA от RE и TLE, а не пустой файл вывода.
- Seed и сохранённый вход позволяют воспроизвести ошибку.
- Задачи с неоднозначным ответом требуют проверки условия, а не сравнения строк.

## 📐 Схема стресс-теста

1. `SEED=$seed ./generator > input.txt` — получаем валидный вход.
2. `./solution < input.txt > output.txt` — ответ проверяемого решения.
3. `./brute < input.txt > expected.txt` — эталонный ответ.
4. Сравниваем выводы, код возврата и тайм-аут; при ошибке сохраняем `input.txt`, выводы и seed.

## 🚀 Bash-скрипт

```bash
#!/usr/bin/env bash
set -u

TESTS=1000
TL_SOLUTION=2
TL_BRUTE=5

g++ -std=c++17 -O2 -Wall -Wextra -Wshadow solution.cpp -o solution || exit 1
g++ -std=c++17 -O2 -Wall -Wextra -Wshadow brute.cpp -o brute || exit 1
g++ -std=c++17 -O2 -Wall -Wextra -Wshadow generator.cpp -o generator || exit 1

fail()
{
    cp input.txt counterexample_input.txt
    cp output.txt counterexample_output.txt 2> /dev/null
    cp expected.txt counterexample_expected.txt 2> /dev/null
    echo "$1"
    exit 1
}

for ((i = 1; i <= TESTS; i++))
do
    seed=$((100000 + i))
    SEED="$seed" timeout 5s ./generator > input.txt 2> generator.log
    rc_generator=$?
    if [ "$rc_generator" -ne 0 ]; then echo "Generator failed: seed $seed"; exit 1; fi

    timeout "${TL_SOLUTION}s" ./solution < input.txt > output.txt
    rc_solution=$?
    timeout "${TL_BRUTE}s" ./brute < input.txt > expected.txt
    rc_brute=$?

    if [ "$rc_solution" -eq 124 ]; then fail "TLE: solution, seed $seed"; fi
    if [ "$rc_solution" -ne 0 ]; then fail "RE: solution, seed $seed, code $rc_solution"; fi
    if [ "$rc_brute" -eq 124 ]; then fail "Brute is too slow: seed $seed"; fi
    if [ "$rc_brute" -ne 0 ]; then fail "RE: brute, seed $seed, code $rc_brute"; fi

    if ! diff -q output.txt expected.txt > /dev/null
    then
        diff -u expected.txt output.txt >&2
        fail "WA: seed $seed"
    fi
done
```

## ⏱️ Коды возврата и тайм-аут

| Код | Типичная причина |
|---|---|
| `0` | Успешное завершение |
| `124` | Сработал `timeout` (TLE) |
| `139` | SIGSEGV (128 + 11): выход за границы, мусорный указатель |
| `134` | SIGABRT (128 + 6): например, `assert` |
| `1` | Ошибка программы или отчёт санитайзера |
| `137` | Процесс убит сигналом (`timeout -k`) |

Проверяй код возврата **до** сравнения: файл упавшей программы может содержать частичный ответ. Если не успевает брутфорс, уменьшай размеры, а не считай это ошибкой решения. Для замера времени: `/usr/bin/time -f '%e s, %M KB' ./solution < input.txt > /dev/null`.

## 🧾 Сравнение и специальный checker

- **Единственный ответ** → `diff -q` или `cmp -s`. Сравнение точное: лишний пробел или отсутствие перевода строки обычно считается различием.
- **Несколько правильных ответов** → `diff` даст ложный WA. Checker проверяет условие: все ли элементы на месте, нет ли запрещённых рёбер, верна ли длина пути.
- **Вещественные числа** → фиксируй точность в условии и сравнивай с `eps` в checker; `diff` не подходит.
- **Варианты формата** → нормализует checker, а не `diff -w`, который может скрыть настоящую ошибку.

Пример функции для задачи «выведи любую топологическую сортировку»:

```cpp
bool check_toposort(int n, const vector<pair<int, int>> &edges, const vector<int> &order)
{
    if ((int)order.size() != n)
    {
        return false;
    }
    vector<int> pos(n + 1, -1);
    for (int i = 0; i < n; i++)
    {
        if (order[i] < 1 || order[i] > n || pos[order[i]] != -1)
        {
            return false;
        }
        pos[order[i]] = i;
    }
    for (auto [u, v] : edges)
    {
        if (pos[u] >= pos[v])
        {
            return false;
        }
    }
    return true;
}
```

Checker разбирает файл аккуратно: читает ровно `n` чисел, проверяет отсутствие лишних токенов и не падает на мусоре. Для числового ответа он либо получает эталон отдельно, либо сам проверяет достижение оптимума.

В стенде вместо `diff` запускай `./checker input.txt output.txt` и смотри код возврата; эталон тогда нужен только для сверки значения.

## 🧪 Санитайзеры

```bash
g++ -std=c++17 -g -O1 -fsanitize=address,undefined -fno-sanitize-recover=all -fno-omit-frame-pointer solution.cpp -o solution_san
ASAN_OPTIONS=detect_leaks=1 UBSAN_OPTIONS=print_stacktrace=1 ./solution_san < counterexample_input.txt
g++ -std=c++17 -g -O1 -D_GLIBCXX_DEBUG solution.cpp -o solution_dbg
```

- **AddressSanitizer** ловит выход за границы, use-after-free, двойное освобождение и порчу стека; LeakSanitizer — утечки.
- **UndefinedBehaviorSanitizer** ловит знаковое переполнение, некорректные сдвиги, деление на ноль. `-fno-sanitize-recover=all` делает сообщение аварийным завершением.
- **`_GLIBCXX_DEBUG`** включает проверки STL: границы `vector`, невалидные итераторы.
- Санитайзеры замедляют программу; для замера TLE нужна сборка `-O2`. Собирай с ними и решение, и брутфорс. LeakSanitizer доступен не на всех платформах.

## ⚠️ Типичные ошибки

- **Невалидный генератор.** Сравнение идёт на входах, которых не может быть по условию.
- **Ложный WA из-за формата.** Лишний пробел, неверный разделитель, отсутствие перевода строки.
- **`diff -w` для всего.** Скрывает настоящие различия в токенах.
- **Сравнение неоднозначных ответов.** «Любой путь» не должен сравниваться побайтово.
- **Игнорирование кодов возврата.** Частичный вывод упавшей программы принимается за неверный ответ.
- **`set -e` в стенде.** Скрипт замолкает на первом RE, не сохранив контекст.
- **Санитайзеры для замера TLE.** Замедление в разы даёт ложные выводы.

## 🛠️ Чек-лист перед решением

- [ ] Формат ответа определён: единственный ответ или допустимо множество.
- [ ] Для единственного ответа — точное сравнение; для остальных — checker.
- [ ] Скрипт проверяет компиляцию, код возврата, TLE и вывод.
- [ ] Seed логируется, упавший вход сохраняется.
- [ ] Checker не падает на невалидном выводе и проверяет лишние токены.

## 🎯 Задачи для практики

> [!example] Упражнения
> 1. **Стенд.** Собери скрипт для задачи о минимальной разности; найди WA у испорченного решения.
> 2. **RE и TLE.** Сделай решения с выходом за границы и бесконечным циклом; убедись, что скрипт различает `139` и `124`.
> 4. **Checker.** Напиши checker для топологической сортировки; проверь на корректном и некорректном ответах.
> 5. **ASan.** Найди решение, читающее `a[n]`; добейся отчёта AddressSanitizer и исправь ошибку.
> 7. **Сохранение.** Убедись, что при WA сохраняются вход, оба вывода и seed; воспроизведи ошибку.

## 🔗 Связанные темы

- [[генераторы]] — входы и seed.
- [[брутфорс]] — эталон для сравнения.
- [[поиск контрпримеров]] — что делать с найденным расхождением.
- [[отладка и ассерты]] — санитайзеры, assert и поиск UB.

---
*Обновлено: 2026-12-27*
