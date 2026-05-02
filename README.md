# Calculadora-python
Minha primeira calculadora em python

import tkinter as tk

janela = tk.Tk()
janela.title('calculadora.')
janela.geometry('400x300')

tk.Button(janela, text='1').pack()
tk.Button(janela, text='2').pack()
tk.Button(janela, text='3').pack()
tk.Button(janela, text='4').pack()
tk.Button(janela, text='5').pack()
tk.Button(janela, text='6').pack()
tk.Button(janela, text='7').pack()
tk.Button(janela, text='8').pack()
tk.Button(janela, text='9').pack()
tk.Button(janela, text='0').pack()

tk.Label(janela, text='calculadora by jao').pack()
janela.mainloop()

import tkinter as tk

def clicar(valor):
    entrada.insert(tk.END, valor)

def calcular():
    try:
        # Substituí o 'x' visual pelo '*' do Python se necessário
        resultado = eval(entrada.get())
        entrada.delete(0, tk.END)
        entrada.insert(tk.END, str(resultado))
    except:
        entrada.delete(0, tk.END)
        entrada.insert(tk.END, "Erro")

def limpar():
    entrada.delete(0, tk.END)

janela = tk.Tk()
janela.title('Calculadora')
janela.geometry('300x440')

entrada = tk.Entry(janela, font=("Arial", 24), justify='right', borderwidth=5)
entrada.pack(fill='x', padx=10, pady=20)

frame_botoes = tk.Frame(janela)
frame_botoes.pack()

# Lista de botões na ordem da grade (texto, linha, coluna)
botoes = [
    ('7', 0, 0), ('8', 0, 1), ('9', 0, 2), ('/', 0, 3),
    ('4', 1, 0), ('5', 1, 1), ('6', 1, 2), ('*', 1, 3),
    ('1', 2, 0), ('2', 2, 1), ('3', 2, 2), ('-', 2, 3),
    ('C', 3, 0), ('0', 3, 1), ('=', 3, 2), ('+', 3, 3),
]

for (texto, linha, coluna) in botoes:
    comando = calcular if texto == '='     else limpar if texto == 'C' else lambda v=texto: clicar(v)
    tk.Button(frame_botoes, text=texto, width=5, height=2, font=("Arial", 12, "bold"),
              command=comando).grid(row=linha, column=coluna, padx=5, pady=5)

tk.Label(janela, text='calculadora by jao', fg="gray").pack(side='bottom', pady=10)

janela.mainloop()

python 3.14
