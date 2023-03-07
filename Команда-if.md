## Простой if
```python
age = 19
if age >= 18:
   print("You are old enough to vote!")
```
## Команда if-else
```python
age = 17
if age >= 18:
   print("You are old enough to vote!")
   print("Have you registered to vote yet?")
else:
   print("Sorry, you are too young to vote.")
   print("Please register to vote as soon as you turn 18!")
```
## Цепочка if-elif-else
```python
age = 12
if age < 4:
   print("Your admission cost is $0.")
elif age < 18:
   print("Your admission cost is $5.")
else:
   print("Your admission cost is $10.")
```

## Серия блоков elif
```python
age = 12
if age < 4:
   price = 0
elif age < 18:
   price = 5
elif age < 65:
   price = 10
else:
  price = 5

print("Your admission cost is $" + str(price) + ".")
```

## Отсутствие блока else
```python
age = 12
if age < 4:
   price = 0
elif age < 18:
   price = 5
elif age < 65:
   price = 10
elif age >= 65:
   price = 5
print("Your admission cost is $" + str(price) + ".")
```


