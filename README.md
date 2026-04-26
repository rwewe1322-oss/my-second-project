final = '=== История ==='
result = 0
prom = ''
while True:
    ch1 = int(input('Число 1: '))
    oper = input('Операция (+ - * /) ')
    ch2 = int(input('Число 2: '))
    if oper != '+' and oper != '-' and oper != '*' and oper != '/':
        print('Не корректная операция! Попробуй еще ')
        continue
    elif ch2 == 0:
        prom = (f'{ch1} {oper} {ch2} = ОШИБКА: деление на 0')
        final += (f'\n{ch1} {oper} {ch2} = ОШИБКА: деление на 0')
        print(prom)
        prod = input('Продолжить yes/no ')
        if prod == 'yes':
            continue
        elif prod == 'no':
            print(final)
            break
    elif oper == '+':
        result = ch1 + ch2
    elif oper == '-':
        result = ch1 - ch2
    elif oper == '*':
        result = ch1 * ch2
    elif oper == '/':
        result = ch1 / ch2
    print('Результат: ', result)
    print()
    prod = input('Продолжить yes/no ')
    if prod == 'yes':
        final += (f'\n{ch1} {oper} {ch2} = {result}')
        continue
    elif prod == 'no':
        final += (f'\n{ch1} {oper} {ch2} = {result}')
        print(final)
        break
