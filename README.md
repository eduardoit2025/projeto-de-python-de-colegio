# **Trabalho de colégio**
### Projeto de ***Python*** com ***SQLite*** (banco de dados)
Este trabalho foi feito em **Python** e também com **sql de banco de dados** para salvar o registro do aluno(a) é usado para passar nota dos alunos e a média dos alunos(a) si passaram de ano ou reprovarem

### está é uma pequena a mostra do meu trabalho

```
import sqlite3
import pandas as pd
import matplotlib.pyplot as plt

def banco_de_dados():

def tabela_de_colegios():

nomeCompleto = str(input('Seu nome completo: '))
turma = str(input('Qual é a sua turma: '))
nota1 = float(input('Digite 1º nota: '))
nota2 = float(input('Digite 2º nota: '))
nota3 = float(input('Digite 3º nota: '))
medias = (nota1 + nota2 + nota3) / 3
if medias >= 6:
  print('Você passo de ano')
else:
  print('Você reprovou de ano')
print(f"Sua média é {math.floor(medias)}")

banco_de_dados()
tabelaDeColegios()
```

Este código é básico de python usando os importes de pandas para dar uma planilha do aluno(a). 