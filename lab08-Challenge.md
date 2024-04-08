Create a Python script that includes the following:

    Assign to a variable a list of ten string elements.
    Print the fourth element of the list.
    Print the sixth through tenth element of the list.
    Change the value of the seventh element to “onion”.

name of file: lab08.py

#Assign to a variable a list of ten strings elements
#creating lista

lista = ["vermelho", "azul", "verde", "roxo", "amarelo", "laranja", "preto", "rosa", "castanho", "cinza"]


#Print the fourth element of the list, it starts at 0 to 9
print(lista[3])


#Print lista from sixth color to end 
print(lista[5:])


#change de value of seventh element to onion
lista[6] = "onion"

print(lista[6])

#Prints all list      
#print(lista)
