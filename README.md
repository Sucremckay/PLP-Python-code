#My Python code

#Week 1 Assignment 
‎#Source code:
‎a = int(input("Enter first number: ")) 
‎
‎b = int(input("Enter second number: ")) 
‎
‎print("1. Addition 2.Subtract 3.Multiplication 4.Division") 
‎
‎choice = int(input("Enter your choice: ")) 
‎
‎if(choice == 1): 
‎
‎print("Addition of {} and {} = {}".format(a, b, a+b)) 
‎
‎elif(choice == 2): 
‎
‎print("Subtraction of {} and {} = {}".format(a, b, a-b)) 
‎
‎elif(choice == 3): 
‎
‎print("Multiplication of {} and {} = {}".format(a, b, a*b)) 
‎
‎elif(choice == 4): 
‎
‎print("Division of {} and {} = {}".format(a, b, a/b)) 
‎
‎else: 
‎
‎print("Wrong Choice") 