# 1. Student Class
class Student:
    def __init__(self, name, age, course):
        self.name = name
        self.age = age
        self.course = course

# Object creation
s1 = Student("Deepika", 20, "Data Science")

# Print details
print("Name:", s1.name)
print("Age:", s1.age)
print("Course:", s1.course)


# 2. Car Class
class Car:
    def __init__(self, brand, model, price):
        self.brand = brand
        self.model = model
        self.price = price

# Object creation
car1 = Car("Toyota", "Fortuner", 3500000)
car2 = Car("Hyundai", "Creta", 1800000)

# Print details
print("Car 1:", car1.brand, car1.model, car1.price)
print("Car 2:", car2.brand, car2.model, car2.price)



# 3. Employee Class Using Constructor (Continued)
class Employee:
    def __init__(self, employee_id, name, salary):
        self.employee_id = employee_id
        self.name = name
        self.salary = salary

emp1 = Employee(101, "Rahul", 50000)

print("Employee ID:", emp1.employee_id)
print("Name:", emp1.name)
print("Salary:", emp1.salary)


# 4. Rectangle Class
class Rectangle:
    def __init__(self, length, width):
        self.length = length
        self.width = width

    def area(self):
        area = self.length * self.width
        print("Area of Rectangle =", area)

r1 = Rectangle(10, 5)
r1.area()


# 5. Circle Class
class Circle:
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        area = 3.14 * self.radius * self.radius
        print("Area of Circle =", area)

c1 = Circle(7)
c1.area()


# 6. BankAccount Class
class BankAccount:
    def __init__(self, account_holder, balance):
        self.account_holder = account_holder
        self.balance = balance

    def deposit(self, amount):
        self.balance = self.balance + amount
        print("Balance after deposit =", self.balance)

    def withdraw(self, amount):
        self.balance = self.balance - amount
        print("Balance after withdraw =", self.balance)

acc1 = BankAccount("Deepika", 10000)

acc1.deposit(5000)
acc1.withdraw(2000)


# 7. Animal And Dog
class Animal:
    def sound(self):
        print("Animal makes sound")

class Dog(Animal):
    def sound(self):
        print("Bark")

d1 = Dog()
d1.sound()


# 8. Person And Student
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

class Student(Person):
    def __init__(self, name, age, roll_number):
        super().__init__(name, age)
        self.roll_number = roll_number

s1 = Student("Deepika", 20, 45)

print("Name:", s1.name)
print("Age:", s1.age)
print("Roll Number:", s1.roll_number


# 9. Calculator Class
class Calculator:
    def add(self, a, b):
        print("Addition =", a + b)

    def subtract(self, a, b):
        print("Subtraction =", a - b)

    def multiply(self, a, b):
        print("Multiplication =", a * b)

    def divide(self, a, b):
        print("Division =", a / b)

c1 = Calculator()

c1.add(10, 5)
c1.subtract(10, 5)
c1.multiply(10, 5)
c1.divide(10, 5)# 10. Class LibraryBook:


# 10. LibraryBook Class
class LibraryBook
    def __init__(self, book_name, author, price):
        self.book_name = book_name
        self.author = author
        self.price = price

    def display_book_info(self):
        print("Book Name :", self.book_name)
        print("Author    :", self.author)
        print("Price     :", self.price)
        print("-----------------------")

# Creating 3 objects
book1 = LibraryBook("Python Basics", "Raj Kumar", 450)
book2 = LibraryBook("Data Science", "Amit Sharma", 650)
book3 = LibraryBook("Machine Learning", "Neha Verma", 800)

# Displaying details
book1.display_book_info()
book2.display_book_info()
book3.display_book_info()





