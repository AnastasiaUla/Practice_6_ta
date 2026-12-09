# 4. Перехваты экранов распознавания тестовых цепочек

Проверка МТ №1 (язык «длина кратна 3», Σ = {a, b}) на 8 цепочках: 5 допускаемых и 3 отвергаемых.

| № | Цепочка | \|w\| | \|w\| mod 3 | Ожидаемый результат | Конечное состояние | Шагов | Скриншот |
|---|---------|-----|-----------|---------------------|--------------------|-------|----------|
| 1 | `ε` | 0 | 0 | Accept | q3 | 1 | [01_empty_accept.png](./screens/01_empty_accept.png) |
| 2 | `aaa` | 3 | 0 | Accept | q3 | 4 | [02_aaa_accept.png](./screens/02_aaa_accept.png) |
| 3 | `bab` | 3 | 0 | Accept | q3 | 4 | [03_bab_accept.png](./screens/03_bab_accept.png) |
| 4 | `abbaab` | 6 | 0 | Accept | q3 | 7 | [04_abbaab_accept.png](./screens/04_abbaab_accept.png) |
| 5 | `bbabaabab` | 9 | 0 | Accept | q3 | 10 | [05_bbabaabab_accept.png](./screens/05_bbabaabab_accept.png) |
| 6 | `a` | 1 | 1 | Reject | q1 | 1 | [06_a_reject.png](./screens/06_a_reject.png) |
| 7 | `ab` | 2 | 2 | Reject | q2 | 2 | [07_ab_reject.png](./screens/07_ab_reject.png) |
| 8 | `abba` | 4 | 1 | Reject | q1 | 4 | [08_abba_reject.png](./screens/08_abba_reject.png) |

### 4.1. Цепочка `ε (пустая)` — допускается

Длина 0, 0 mod 3 = 0. Ожидается **Accept**, остановка в `q3`, шагов: 1.

![Тест 1](./screens/01_empty_accept.png)

### 4.2. Цепочка `aaa` — допускается

Длина 3, 3 mod 3 = 0. Ожидается **Accept**, остановка в `q3`, шагов: 4.

![Тест 2](./screens/02_aaa_accept.png)

### 4.3. Цепочка `bab` — допускается

Длина 3, 3 mod 3 = 0. Ожидается **Accept**, остановка в `q3`, шагов: 4.

![Тест 3](./screens/03_bab_accept.png)

### 4.4. Цепочка `abbaab` — допускается

Длина 6, 6 mod 3 = 0. Ожидается **Accept**, остановка в `q3`, шагов: 7.

![Тест 4](./screens/04_abbaab_accept.png)

### 4.5. Цепочка `bbabaabab` — допускается

Длина 9, 9 mod 3 = 0. Ожидается **Accept**, остановка в `q3`, шагов: 10.

![Тест 5](./screens/05_bbabaabab_accept.png)

### 4.6. Цепочка `a` — отвергается

Длина 1, 1 mod 3 = 1. Ожидается **Reject**, остановка в `q1`, шагов: 1.

![Тест 6](./screens/06_a_reject.png)

### 4.7. Цепочка `ab` — отвергается

Длина 2, 2 mod 3 = 2. Ожидается **Reject**, остановка в `q2`, шагов: 2.

![Тест 7](./screens/07_ab_reject.png)

### 4.8. Цепочка `abba` — отвергается

Длина 4, 4 mod 3 = 1. Ожидается **Reject**, остановка в `q1`, шагов: 4.

![Тест 8](./screens/08_abba_reject.png)

### 4.9. Пакетный запуск (Multiple Run)

![Multiple Run](./screens/09_multiple_run.png)

Файл модели: [variant3_tm1.jff](../3.%20Полученная%20МТ-распознаватель/variant3_tm1.jff)

### Вывод

Машина допускает ровно те цепочки, длина которых кратна 3 (включая пустую), и отвергает остальные.
