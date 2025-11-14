# simple-python-calculator
A simple command-line calculator built with Python. Supports basic arithmetic operations such as addition, subtraction, multiplication, and division. Includes basic error handling for invalid inputs and division by zero.


def kalkulator():
    print("Kalkulator Sederhana")
    print("Operasi: +, -, *, /")
    
    try:
        num1 = float(input("Masukkan angka pertama: "))
        op = input("Masukkan operasi: ")
        num2 = float(input("Masukkan angka kedua: "))
        
        if op == '+':
            hasil = num1 + num2
        elif op == '-':
            hasil = num1 - num2
        elif op == '*':
            hasil = num1 * num2
        elif op == '/':
            if num2 != 0:
                hasil = num1 / num2
            else:
                print("Error: Pembagian dengan nol!")
                return
        else:
            print("Operasi tidak valid!")
            return
        
        print(f"Hasil: {hasil}")
    except ValueError:
        print("Input harus berupa angka!")

# Jalankan kalkulator
kalkulator()
