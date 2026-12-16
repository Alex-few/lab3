# Лабораторная работа №3
# Вариант 5 — лифт
# Алгоритм Маркова

import time


# СОСТОЯНИЯ ЛИФТА
F = "F"                 # Лифт стоит на этаже
W = "W"                 # Лифт едет вверх
S = "S"                 # Лифт едет вниз
E = "E"                 # Двери открыты


# ВХОДНЫЕ СОБЫТИЯ
R_UP = "R_UP"           # Вызов на этаж выше
R_DOWN = "R_DOWN"       # Вызов на этаж ниже
A = "A"                 # Лифт приехал
T = "T"                 # Сработал таймер


# ТАБЛИЦА ПЕРЕХОДОВ
transitions = {
    (F, R_UP): W,
    (F, R_DOWN): S,
    (W, A): E,
    (S, A): E,
    (E, T): F
}


# ВЫХОДЫ АВТОМАТА МУРА
moore_outputs = {
    F: "Лифт стоит, двери закрыты",
    W: "Лифт едет вверх",
    S: "Лифт едет вниз",
    E: "Двери открыты"
}


# ВЫХОДЫ АВТОМАТА МИЛИ
mealy_outputs = {
    (F, R_UP): "Начать движение вверх",
    (F, R_DOWN): "Начать движение вниз",
    (W, A): "Открыть двери",
    (S, A): "Открыть двери",
    (E, T): "Закрыть двери"
}


# 1. ПРОВЕРКА АВТОМАТА МУРА

class MooreMachine:

    def __init__(self):
        self.state = F                 # Начальное состояние

    def transition(self, event):
        key = (self.state, event)      # Состояние и событие

        if key in transitions:
            self.state = transitions[key]  # Меняем состояние
            return True

        return False

    def get_output(self):
        return moore_outputs[self.state]  # Выход зависит от состояния


# 2. ПРОВЕРКА АВТОМАТА МИЛИ

class MealyMachine:

    def __init__(self):
        self.state = F                 # Начальное состояние

    def process(self, event):
        key = (self.state, event)      # Состояние и событие

        if key in transitions:
            self.state = transitions[key]  # Меняем состояние
            return mealy_outputs[key]      # Возвращаем действие

        return "Переход не задан"


# Последовательность событий для проверки двух направлений
test_events = [R_UP, A, T, R_DOWN, A, T]


# ПРОВЕРКА АВТОМАТА МУРА

print("1. ПРОВЕРКА АВТОМАТА МУРА")

moore = MooreMachine()

for event in test_events:
    moore.transition(event)
    print(event, "->", moore.state, "->", moore.get_output())


# ПРОВЕРКА АВТОМАТА МИЛИ

print("\n2. ПРОВЕРКА АВТОМАТА МИЛИ")

mealy = MealyMachine()

for event in test_events:
    output = mealy.process(event)
    print(event, "->", mealy.state, "->", output)


# 3. СРАВНЕНИЕ АВТОМАТОВ ПО ВРЕМЕНИ
number_of_repeats = 10000       # Количество повторений
benchmark_events = test_events * number_of_repeats
measurements = 5                # Количество замеров

moore_total_time = 0

for i in range(measurements):
    moore = MooreMachine()      # Сбрасываем состояние
    start_time = time.perf_counter()

    for event in benchmark_events:
        moore.transition(event)
        moore.get_output()

    moore_total_time += time.perf_counter() - start_time

moore_time = moore_total_time / measurements


mealy_total_time = 0

for i in range(measurements):
    mealy = MealyMachine() # Сбрасываем состояние
    start_time = time.perf_counter()

    for event in benchmark_events:
        mealy.process(event)

    mealy_total_time += time.perf_counter() - start_time

mealy_time = mealy_total_time / measurements


print("\n3. СРАВНЕНИЕ АВТОМАТОВ ПО ВРЕМЕНИ")
print("Количество событий:", len(benchmark_events))
print("Среднее время Мура:", round(moore_time, 6), "секунд")
print("Среднее время Мили:", round(mealy_time, 6), "секунд")

if moore_time < mealy_time:
    print("Быстрее в этом измерении сработал автомат Мура")
elif mealy_time < moore_time:
    print("Быстрее в этом измерении сработал автомат Мили")
else:
    print("Время работы автоматов одинаковое")


# 4. АЛГОРИТМ МАРКОВА

markov_rules = [
    ("F R_UP", "W"),
    ("F R_DOWN", "S"),
    ("W A", "E"),
    ("S A", "E"),
    ("E T", ".F") # Точка — заключительное правило
]


def markov_algorithm(word):

    while True:
        rule_found = False

        for left, right in markov_rules:

            if left in word:
                final_rule = right.startswith(".")

                if final_rule:
                    right = right[1:]  # Убираем точку

                word = word.replace(left, right, 1)
                rule_found = True

                if final_rule:
                    return word

                break

        if not rule_found:
            return word


# Проверяем Маркова без вывода в терминал
markov_result_up = markov_algorithm("F R_UP A T")
markov_result_down = markov_algorithm("F R_DOWN A T")
