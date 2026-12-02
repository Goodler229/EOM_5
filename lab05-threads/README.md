# Лабораторна робота 5. Threads, Race Condition, Mutex, Deadlock

## Середовище

| Параметр | Значення |
|---|---|
| CPU | Apple M1 (8 cores, arm64) |
| OS | macOS (Darwin 27.2) |
| Compiler | Apple clang 21.0.0 (`gcc` є alias на clang) |
| Флаги | `gcc -Wall -Wextra -pthread program.c -o program` |

Усі програми компілюються без warnings. Для зручності є `Makefile`:

```bash
make          # зібрати все
make race.s   # assembly для race.c (-O0 -S)
make clean
```

Оскільки CPU — ARM64, machine instructions нижче — це ARM64 (`ldr`/`add`/`str`), а не x86 (`mov`/`add`/`mov`). Суть не змінюється.

### Файли

```
lab05-threads/
├── README.md
├── Makefile
├── first_thread.c
├── multiple_threads.c
├── shared_data.c
├── thread_stacks.c
├── race.c
├── mutex_counter.c
├── race_four.c
├── mutex_four.c
├── shared_heap.c
├── thread_result.c
├── deadlock.c          # оригінальна версія з deadlock
├── deadlock_fixed.c    # виправлена версія (однаковий порядок locks)
├── parallel_sum.c
└── sequential_sum.c    # для додаткового завдання (порівняння часу)
```

---

## Завдання 1. Перший thread

```
$ ./first_thread
Main: creating thread
Hello from worker thread!
Main: worker finished
```

**Відповіді:**

1. **Скільки processes?** Один. `pthread_create()` не створює process.
2. **Скільки threads після успішного `pthread_create()`?** Два: main thread + worker thread.
3. **Яка функція виконується новим thread?** `worker()` — третій аргумент `pthread_create()`.
4. **Для чого `pthread_join()`?** Main чекає завершення worker (і може отримати його return value). Без join `main` міг би повернутися раніше, і process завершився б разом із worker.
5. **Чи створює `pthread_create()` новий address space?** Ні. Новий thread працює в тому самому address space process; отримує лише власний stack і execution context (регістри, PC, SP).

---

## Завдання 2. Декілька threads

Порядок рядків `Thread N is running` для 8 запусків:

| Run | Порядок |
|---|---|
| 1 | 1, 3, 2, 4 |
| 2 | 1, 3, 2, 4 |
| 3 | 1, 2, 3, 4 |
| 4 | 1, 2, 3, 4 |
| 5 | 1, 2, 3, 4 |
| 6 | 1, 2, 3, 4 |
| 7 | 1, 2, 3, 4 |
| 8 | 1, 2, 3, 4 |

**Чи гарантує цикл `pthread_create()` порядок 1 → 2 → 3 → 4?** Ні.

`pthread_create()` лише робить thread готовим до виконання (runnable). Коли саме він отримає CPU і на якому ядрі — вирішує **scheduler** ОС. На 8-ядерному M1 threads можуть стартувати паралельно на різних ядрах, і той, хто першим дійде до `printf`, першим і надрукує. Часто порядок збігається з порядком створення (thread 1 створено раніше — у нього фора), але це випадковість, а не гарантія: у runs 1–2 thread 3 випередив thread 2.

---

## Завдання 3. Shared global variable

```
Thread 2: value=200, address=0x102cf8000
Thread 1: value=100, address=0x102cf8000
Main: value=100, address=0x102cf8000

Thread 1: value=100, address=0x1028ec000
Thread 2: value=200, address=0x1028ec000
Main: value=200, address=0x1028ec000
```

Адреси `value` (run 1):

```
Thread 1: 0x102cf8000
Thread 2: 0x102cf8000
Main:     0x102cf8000
```

(Між запусками адреса змінюється через ASLR, але в межах одного запуску вона однакова для всіх threads.)

**Відповіді:**

- **Чи однакова адреса?** Так.
- **Чому?** `value` — global variable, лежить у data-сегменті process. Сегмент один на весь process.
- **Чи мають threads одного process спільний address space?** Так. Це головна відмінність від `fork()` у Lab 4.
- **Чому фінальне значення залежить від порядку?** Обидва threads пишуть у ту саму комірку. Хто запише останнім — того значення і залишиться. У run 1 останнім був thread 1 → `100`; у run 2 — thread 2 → `200`.

Порівняння з Lab 4:

```
Processes (fork):               Threads:

Process A      Process B        Thread A ──┐
  value          value                     ├──→ одна shared value
(окремі копії, COW)             Thread B ──┘
```

Після `fork()` зміна `value` у child не видна parent. У threads зміна видна всім одразу, бо це та сама пам'ять.

---

## Завдання 4. Власний stack кожного thread

```
Thread 1: local=10, address=0x16f426fb0
Thread 2: local=20, address=0x16f4b2fb0
```

```
Thread 1 local: 0x16f426fb0
Thread 2 local: 0x16f4b2fb0
```

Різниця `0x16f4b2fb0 − 0x16f426fb0 = 0x8C000` (≈ 560 KiB): це два різні stack-регіони (на macOS стандартний stack secondary thread — 512 KiB + guard page).

**Чому global була shared, а local — ні?** Global лежить у data-сегменті (один на process). Local variable живе у stack frame функції, а кожен thread має **власний stack**. Тому кожен виклик `worker()` у своєму thread отримує свою копію `local` за іншою адресою.

```
Process
│
├── Code       ← shared
├── Data       ← shared (global value)
├── Heap       ← shared (malloc)
│
├── Thread 1
│     └── Stack 1   (local = 10)
│
└── Thread 2
      └── Stack 2   (local = 20)
```

Важливо: stack іншого thread не "захищений" — це та сама address space, і за вказівником його можна прочитати. Він просто *окремий*, а не *приватний*.

---

## Завдання 5. Race condition (`race.c`)

| Run | Expected | Actual |
|---|---|---|
| 1 | 2000000 | 1007776 |
| 2 | 2000000 | 1018427 |
| 3 | 2000000 | 1014294 |
| 4 | 2000000 | 1019699 |
| 5 | 2000000 | 1040118 |

Кожен запуск дає інше неправильне значення — приблизно половину очікуваного. Майже половина increments втрачається.

### Lost update

`counter++` — це три кроки: READ → ADD → WRITE.

```
counter = 100

Thread A                 Thread B
READ 100
                         READ 100
ADD → 101
                         ADD → 101
WRITE 101
                         WRITE 101     ← запис A перезаписано

Очікували 102, отримали 101.
```

Один increment "загубився" — це **lost update**. При 2 000 000 increments на двох ядрах, що працюють справді паралельно, таке трапляється сотні тисяч разів.

Навіть якщо програма колись випадково видасть `2000000` — це не доказ коректності: race condition є властивістю коду, а не конкретного запуску.

---

## Завдання 6. Machine instructions для `counter++`

`gcc -Wall -Wextra -pthread -O0 -S race.c -o race.s`, функція `_increment` (ARM64):

```asm
LBB0_2:                          ; тіло циклу
    adrp  x9, _counter@PAGE      ; адреса counter
    ldr   x8, [x9, _counter@PAGEOFF]   ; READ   x8 = counter
    add   x8, x8, #1                   ; MODIFY x8 = x8 + 1
    str   x8, [x9, _counter@PAGEOFF]   ; WRITE  counter = x8
```

Те саме в `objdump -d race`:

```
100000524:  ldr  x8, [x9]
100000528:  add  x8, x8, #0x1
10000052c:  str  x8, [x9]
```

**Висновок:** одна C-операція `counter++` перетворюється на **три окремі instructions** (load / add / store). Між `ldr` і `str` інший thread на іншому ядрі може виконати свій `ldr` і прочитати старе значення. Отже `counter++` **не атомарний**.

```
C statement      counter++;
     ↓
machine instr.   ldr → add → str
     ↓
CPU execution    дві копії цієї послідовності на двох ядрах перемежовуються
```

(Для порівняння: на x86 це було б `mov rax,[counter]; add rax,1; mov [counter],rax`. Навіть один `add [counter],1` на x86 без префікса `lock` теж не атомарний між ядрами.)

### Визначення

```
Shared state:       long counter (global)
Concurrent writers: thread1 і thread2 (обидва виконують increment())
Critical operation: counter++  (read-modify-write)
```

---

## Завдання 7–8. Critical section і mutex (`mutex_counter.c`)

Critical section — `counter++`. Обгортаємо її `pthread_mutex_lock()` / `pthread_mutex_unlock()`.

| Run | race.c | mutex_counter.c |
|---|---|---|
| 1 | 1007776 | 2000000 |
| 2 | 1018427 | 2000000 |
| 3 | 1014294 | 2000000 |
| 4 | 1019699 | 2000000 |
| 5 | 1040118 | 2000000 |

**Чому mutex виправив проблему?** Mutex гарантує **mutual exclusion**: у critical section одночасно перебуває максимум один thread. Якщо thread A тримає mutex, thread B у `pthread_mutex_lock()` блокується, доки A не викличе `unlock`. Тому послідовність READ-MODIFY-WRITE одного thread більше не може перемежовуватися з такою ж послідовністю іншого. Крім того, lock/unlock діють як memory barriers — B гарантовано бачить значення, яке записав A.

```
Thread A: LOCK → ldr/add/str → UNLOCK
Thread B: LOCK (чекає, поки A не зробить UNLOCK) → ldr/add/str → UNLOCK
```

---

## Завдання 9. Де саме повинен бути lock?

Варіант 2 (lock навколо всього циклу):

```c
pthread_mutex_lock(&mutex);
for (long i = 0; i < ITERATIONS; i++) counter++;
pthread_mutex_unlock(&mutex);
```

Результат теж буде правильний, але threads фактично виконуватимуться **послідовно**: A захоплює mutex і робить 1 000 000 increments, B увесь цей час чекає. Concurrency = 0.

```
Thread A ├──── holds mutex: 1,000,000 increments ────┤
Thread B ├──────────────── WAIT ─────────────────────┤├── 1,000,000 ──┤
```

(Іронічно, саме для цієї задачі варіант 2 буде швидшим, бо немає 2 млн lock/unlock — але він повністю серіалізує роботу. У реальних програмах, де поза critical section є корисна робота, великий lock вбиває паралелізм.)

**Висновок:** critical section повинна бути достатньою для correctness, але не більшою, ніж потрібно.

---

## Завдання 10. Вартість synchronization

`/usr/bin/time -p` (real, секунди):

| Program | Run 1 | Run 2 | Run 3 |
|---|---|---|---|
| race | 0.00 | 0.00 | 0.00 |
| mutex_counter | 0.03 | 0.03 | 0.03 |

Mutex-версія приблизно на порядок повільніша (race — менше 10 мс, нижче роздільної здатності `time`).

**Чому synchronized program повільніша?**

- кожен `lock`/`unlock` — це атомарні instructions і memory barriers (на ARM64 — `ldaxr`/`stlxr` або `cas`), значно дорожчі за звичайний `add`;
- **contention**: два threads постійно б'ються за один mutex; той, хто програв, крутиться (spin) або засинає в ядрі (`sys` time > 0 — це системні виклики для очікування);
- cache line з `counter` і mutex постійно "переїжджає" між ядрами (cache coherence traffic);
- фактично робота серіалізується.

```
Synchronization → correctness + overhead / contention
```

---

## Завдання 11. Більше threads (`race_four.c`, `mutex_four.c`)

4 threads × 500 000 = 2 000 000.

| Run | race (2 thr) | race_four (4 thr) | mutex (2 thr) | mutex_four (4 thr) |
|---|---|---|---|---|
| 1 | 1007776 | 518512 | 2000000 | 2000000 |
| 2 | 1018427 | 639927 | 2000000 | 2000000 |
| 3 | 1014294 | 519687 | 2000000 | 2000000 |
| 4 | 1019699 | 510775 | 2000000 | 2000000 |
| 5 | 1040118 | 534197 | 2000000 | 2000000 |

Час (real):

| Program | Run 1 | Run 2 | Run 3 |
|---|---|---|---|
| mutex_counter (2 thr) | 0.03 | 0.03 | 0.03 |
| mutex_four (4 thr) | 0.05 | 0.05 | 0.05 |

**Спостереження:**

- Без mutex 4 threads втрачають **ще більше** updates (≈ 25–30 % від очікуваного замість ≈ 50 %): більше одночасних writers → більше перемежувань.
- З mutex обидві версії коректні, але 4 threads **повільніші** за 2 (0.05 c проти 0.03 c), а `sys` time зріс з ~0.02 до ~0.09 c — більше contention на одному mutex.

**Чи означає "more threads" = "faster program"?** Ні. Якщо всі threads постійно конкурують за один shared ресурс (один mutex, одна cache line), то додаткові threads додають лише contention та overhead, а корисна робота все одно виконується по одному. Прискорення дають threads, які можуть працювати **незалежно** (див. `parallel_sum`).

---

## Завдання 12. Shared heap memory

```
Worker: value=110 address=0x103635160
Main: value=110 address=0x103635160
```

- **Де `data`?** Сама змінна-вказівник `data` лежить на stack main thread, але об'єкт `SharedData`, на який вона вказує, — у **heap** (`malloc`).
- **Чи бачить worker ту саму пам'ять?** Так — адреса однакова (`0x103635160`), і зміна `+10` видна в main.
- **Чому?** Heap — частина address space process, спільна для всіх threads. Ми передали worker лише *вказівник*, а не копію.
- **Якщо декілька threads одночасно роблять `data->value += 10`?** Це той самий read-modify-write, що й `counter++` → race condition і lost updates. Потрібен mutex (або atomic).

---

## Завдання 13. Thread return value

```
$ ./thread_result
Result = 144
```

**Чому не можна `int result = value * value; return &result;`?**

```
result → local variable → thread stack → lifetime ends when function returns
```

`result` живе у stack frame `calculate()`. Коли функція повертається (і thread завершується), stack frame знищується, а stack thread може бути звільнений. `pthread_join()` поверне *dangling pointer* — розіменування дає undefined behavior (сміття, crash). Тому результат треба розмістити в пам'яті, яка переживе thread: heap (`malloc` → `free` у main), або буфер, наданий caller через `arg`.

---

## Завдання 14–15. Deadlock

### Аналіз (без запуску)

```
Thread A                     Thread B

lock(mutex1)  ✔              lock(mutex2)  ✔
   sleep(1)                     sleep(1)
lock(mutex2)  ✘ waits        lock(mutex1)  ✘ waits
   │  mutex2 належить B         │  mutex1 належить A
   └────────── DEADLOCK ────────┘
```

Кожен thread тримає один lock і чекає на інший, який тримає інший thread. Жоден не може відпустити свій lock, бо не дійде до `unlock`. Ніхто ззовні їх не розбудить → чекання вічне.

### Запуск

```
$ ./deadlock
Thread 1: locking mutex1
Thread 2: locking mutex2
Thread 2: locking mutex1
Thread 1: locking mutex2
^C
```

Рядки `critical section` так і не з'явилися; програма зависла назавжди (зупинена через 4 с сигналом). `sleep(1)` майже гарантує, що обидва threads встигнуть захопити перший lock.

### Чому виник deadlock — схема

```
         owns              waits for
Thread 1 ────► mutex1      Thread 1 ────► mutex2
Thread 2 ────► mutex2      Thread 2 ────► mutex1

Circular wait:
Thread 1 → mutex2 → Thread 2 → mutex1 → Thread 1
```

Виконуються всі чотири умови Коффмана: mutual exclusion, hold and wait, no preemption, circular wait.

---

## Завдання 16. Виправлення deadlock (`deadlock_fixed.c`)

У `worker2()` змінено порядок: спочатку `mutex1`, потім `mutex2` (як у `worker1()`).

```
$ ./deadlock_fixed
Thread 1: locking mutex1
Thread 2: locking mutex1
Thread 1: locking mutex2
Thread 1: critical section
Thread 2: locking mutex2
Thread 2: critical section
Both threads finished, no deadlock
```

**Яку умову усунули?** **Circular wait.** Якщо всі threads беруть locks в одному глобальному порядку (`mutex1 → mutex2`), то thread, який тримає `mutex2`, обов'язково вже тримає `mutex1`, і ніхто не може чекати на `mutex1`, тримаючи `mutex2`. Цикл у графі очікування неможливий.

---

## Завдання 17. Race condition ≠ deadlock

| Характеристика | Race Condition | Deadlock |
|---|---|---|
| Threads продовжують execution? | Так | Ні (заблоковані) |
| Результат може бути неправильним? | Так | Результату немає взагалі |
| Програма може повністю перестати прогресувати? | Ні | Так |
| Пов'язано з timing/order? | Так (interleaving) | Так (порядок захоплення locks) |
| Mutex може допомогти? | Так — це основний засіб | Ні — mutex і є причиною; допомагає правильний порядок |
| Неправильне використання mutex може бути причиною? | Так (lock не там / забули lock) | Так |

```
No synchronization        → Race Condition
Incorrect synchronization → Deadlock
```

---

## Фінальне завдання. Parallel sum (`parallel_sum.c`)

```
$ ./parallel_sum
Thread 1: 1 ... 250000 -> 31250125000
Thread 2: 250001 ... 500000 -> 93750125000
Thread 3: 500001 ... 750000 -> 156250125000
Thread 4: 750001 ... 1000000 -> 218750125000

Parallel result: 500000500000
Expected result: 500000500000

Correct: YES
```

Перевірка: `N(N+1)/2 = 1000000 · 1000001 / 2 = 500000500000` ✔. Сума часткових результатів: `31250125000 + 93750125000 + 156250125000 + 218750125000 = 500000500000` ✔.

Структура: `Task tasks[4]` у main → кожен thread отримує `&tasks[i]` → рахує локальну `sum` → пише в `task->result` → main після `pthread_join()` складає результати. Останній thread бере `end = N`, тож програма коректна навіть коли `N` не ділиться на 4.

### Аналіз

1. **Які data shared?** Масив `Task tasks[4]` (на stack main, але доступний worker через вказівник). Також код і константа `N`.
2. **Які data thread-local?** `sum` і `i` усередині `calculate_sum()` — на stack кожного thread.
3. **Чому не потрібен mutex у циклі?** Кожен thread змінює лише свій локальний accumulator, а в shared пам'ять пише один раз — у *свій власний* `tasks[i].result`. Два threads ніколи не пишуть у ту саму комірку → немає data race.
4. **Коли main читає результати?** Лише після `pthread_join()` для всіх threads. `pthread_join()` гарантує, що thread завершився і всі його записи видимі main (happens-before).
5. **Чому цей design кращий за global counter + lock на кожній ітерації?** Замість 1 000 000 lock/unlock і постійного contention — нуль locks у гарячому циклі та 4 записи результатів. Мінімум shared mutable state → мінімум synchronization overhead, і threads справді працюють паралельно.

> Найкращий спосіб вирішити race condition іноді полягає не в додаванні більшої кількості locks, а в зменшенні shared mutable state.

### Додаткове завдання: sequential vs parallel

| Program | Run 1 | Run 2 | Run 3 |
|---|---|---|---|
| sequential_sum | 0.00 | 0.00 | 0.00 |
| parallel_sum (4 thr) | 0.00 | 0.00 | 0.00 |

Для `N = 1 000 000` обидві версії виконуються менше ніж за 10 мс — різниці не видно: сам цикл займає ~1 мс, а створення 4 threads і join коштують порівнянний час. Прискорення від threads тут немає.

**Коли parallelization має сенс?**

- обсяг роботи значно більший за overhead створення threads і синхронізації (великі `N`, важкі обчислення);
- задачу можна розбити на **незалежні** частини з мінімумом shared mutable state;
- є вільні фізичні ядра (кількість threads ≈ кількість ядер; більше — лише додає context switches);
- робота обмежена CPU, а не одним спільним ресурсом (один mutex, пам'ять, диск).

---

## Контрольні питання

1. **Що таке thread?** Окремий потік виконання всередині process: власні регістри, program counter, stack pointer і stack, але спільна з іншими threads пам'ять і ресурси process.
2. **Чим thread відрізняється від process?** Process має власний address space і ресурси (ізоляція). Threads одного process ділять address space. Створення thread і перемикання між threads дешевші; комунікація через спільну пам'ять — проста, але вимагає синхронізації.
3. **Що threads одного process поділяють?** Code, global/static data, heap, відкриті file descriptors, PID, signal handlers, current directory.
4. **Що кожен thread має власне?** Stack, регістри (включно з PC і SP), thread ID, signal mask, `errno`, thread-local storage.
5. **Чи має кожен thread власний stack?** Так (див. Завдання 4: різні адреси `local`).
6. **Чи мають threads спільний heap?** Так (див. Завдання 12: однакова адреса `data`).
7. **`pthread_create()`?** Створює новий thread у поточному process, який починає виконувати задану функцію з заданим аргументом.
8. **`pthread_join()`?** Чекає завершення конкретного thread, отримує його return value і звільняє його ресурси.
9. **Чи гарантується порядок виконання порядком `pthread_create()`?** Ні, порядок визначає scheduler (див. Завдання 2).
10. **Concurrency vs parallelism?** Concurrency — кілька задач перебувають у процесі виконання в один проміжок часу (можуть чергуватися навіть на одному ядрі). Parallelism — задачі буквально виконуються одночасно на різних ядрах. Parallelism — частковий випадок concurrency.
11. **Shared state?** Дані, до яких мають доступ кілька threads (global змінні, heap-об'єкти, передані вказівники).
12. **Race condition?** Ситуація, коли результат програми залежить від непередбачуваного порядку/timing виконання threads, що працюють зі shared state без належної синхронізації.
13. **Lost update?** Один thread перезаписує результат іншого, бо обидва прочитали те саме старе значення (Завдання 5).
14. **Чому `counter++` не atomic?** Компілюється в кілька instructions (load-add-store), між якими інший thread може втрутитися (Завдання 6). Мова C також формально визначає одночасний неатомарний доступ як data race = undefined behavior.
15. **Critical section?** Ділянка коду, яка працює зі shared state і не повинна виконуватися кількома threads одночасно.
16. **Mutual exclusion?** Властивість: у critical section одночасно перебуває не більше одного thread.
17. **Mutex?** Примітив синхронізації (lock) зі станами "вільний/захоплений", що забезпечує mutual exclusion. Відпустити його може лише власник.
18. **Що робить `pthread_mutex_lock()`?** Захоплює mutex; якщо він вільний — одразу, інакше блокує thread до звільнення.
19. **Якщо mutex належить іншому thread?** Викликаючий thread блокується (чекає) доки власник не викличе `unlock`.
20. **Навіщо `pthread_mutex_unlock()`?** Щоб звільнити mutex і дати іншим threads увійти в critical section. Без unlock інші threads чекатимуть вічно.
21. **Чому надто велика critical section погіршує concurrency?** Поки один thread тримає lock, інші простоюють; великий critical section серіалізує програму (Завдання 9).
22. **Lock contention?** Ситуація, коли кілька threads одночасно намагаються захопити той самий lock і змушені чекати. Висока contention = багато простою і overhead (Завдання 10–11).
23. **Чому більше threads ≠ більша performance?** Overhead створення та перемикання, contention за shared ресурси, обмежена кількість ядер, cache coherence traffic, послідовні частини програми (закон Амдала).
24. **Deadlock?** Стан, коли група threads назавжди заблокована, бо кожен чекає на ресурс, який тримає інший thread із цієї групи.
25. **Deadlock vs race condition?** Race — програма працює, але результат неправильний/недетермінований. Deadlock — програма перестає прогресувати взагалі. Race — наслідок відсутності синхронізації, deadlock — неправильної синхронізації.
26. **Circular wait?** Замкнений ланцюг очікування: T1 чекає ресурс T2, T2 — ресурс T1 (або довший цикл).
27. **Як однаковий порядок locks допомагає?** Якщо всі беруть locks у глобальному порядку, цикл у графі очікування неможливий → немає circular wait → немає deadlock (Завдання 16).
28. **Starvation?** Thread готовий працювати, але довго (або ніколи) не отримує ресурс/lock/CPU, бо його постійно випереджають інші. Програма в цілому прогресує, але конкретний thread — ні.
29. **Чому local accumulation краща?** Немає shared mutable state у гарячому циклі → не потрібні locks, немає contention і cache-line ping-pong; synchronization лише один раз (`pthread_join`).
30. **Чому 100 успішних запусків не доводять відсутність race?** Race проявляється лише за певних interleavings, які можуть бути рідкісними й залежати від навантаження, CPU, компілятора, оптимізацій. Тестування показує наявність помилок, а не їх відсутність. Коректність доводиться аналізом (або інструментами на кшталт ThreadSanitizer: `-fsanitize=thread`).

---

## Висновок

- Threads одного process ділять code, data і heap, але мають власні stacks — це підтверджено однаковими адресами global/heap змінних і різними адресами local змінних.
- Порядок виконання threads недетермінований і визначається scheduler.
- Неатомарна операція `counter++` (на ARM64 — `ldr`/`add`/`str`) без синхронізації дає race condition: замість 2 000 000 отримали ≈ 1 000 000 (2 threads) і ≈ 500 000–640 000 (4 threads).
- Mutex усуває race condition через mutual exclusion, але має ціну: mutex-версія приблизно на порядок повільніша, а більше threads на одному lock — ще повільніше.
- Неправильний порядок захоплення двох mutex призводить до deadlock (circular wait); однаковий порядок locks його усуває.
- Найефективніше рішення — зменшити shared mutable state: `parallel_sum` з локальними сумами працює коректно без жодного mutex у циклі.
