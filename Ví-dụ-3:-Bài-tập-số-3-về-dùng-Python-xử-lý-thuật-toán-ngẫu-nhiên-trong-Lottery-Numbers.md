_Ví dụ 3: Bài tập số 3 về dùng Python xử lý thuật toán ngẫu nhiên trong Lottery Numbers_

# Power 7 Ball 55 - Lottery Numbers:

**Power 7 Ball 55 - Lottery Numbers:**

```python

import random

#Initialise an empty list that will be used to store the 6 lucky numbers!
lotteryNumbers = []

for i in range (0,7):
  number = random.randint(1,55)
  #Check if this number has already been picked and ...
  while number in lotteryNumbers:
    # ... if it has, pick a new number instead 
    number = random.randint(1,55)
  
  #Now that we have a unique number, let's append it to our list.
  lotteryNumbers.append(number)

#Sort the list in ascending order
lotteryNumbers.sort()

userNumbers = []

for i in range(0,7):
    number = int(input("Please enter a number between 1 and 55:"))
    
    while (number in userNumbers or number<1 or number>55):
        print("Invalid number, please try again.")
        number = int(input("Please enter a number between 1 and 55:"))
    
    userNumbers.append(number)
        
#Display the list on screen:
print(">>> Today's lottery numbers are: ") 
print(lotteryNumbers)

print(">>> You selection: ") 
print(userNumbers)

counter = 0
for number in userNumbers:
    if number in lotteryNumbers:
        counter +=1
print("you guessed " + str(counter) + " number(s) correctly.")  
```


# Mega 6 Ball 45 - Lottery Numbers:

**Mega 6 Ball 45 - Lottery Numbers**

```python
import random

#Initialise an empty list that will be used to store the 6 lucky numbers!
lotteryNumbers = []

for i in range (0,6):
  number = random.randint(1,45)
  #Check if this number has already been picked and ...
  while number in lotteryNumbers:
    # ... if it has, pick a new number instead 
    number = random.randint(1,45)
  
  #Now that we have a unique number, let's append it to our list.
  lotteryNumbers.append(number)

#Sort the list in ascending order
lotteryNumbers.sort()

userNumbers = []

for i in range(0,6):
    number = int(input("Please enter a number between 1 and 45:"))
    
    while (number in userNumbers or number<1 or number>55):
        print("Invalid number, please try again.")
        number = int(input("Please enter a number between 1 and 45:"))
    
    userNumbers.append(number)
        
#Display the list on screen:
print(">>> Today's lottery numbers are: ") 
print(lotteryNumbers)

print(">>> You selection: ") 
print(userNumbers)

counter = 0
for number in userNumbers:
    if number in lotteryNumbers:
        counter +=1
print("you guessed " + str(counter) + " number(s) correctly.")  
```