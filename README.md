# **Trabalho de colégio**
### Projeto de ***Python*** com ***SQLite*** (banco de dados)
Este trabalho foi feito em **Python** e também com **sql de banco de dados** para salvar o registro do aluno(a) é usado para passar nota dos alunos e a média dos alunos(a) si passaram de ano ou reprovarem

## Este é o link do Python
este é o link do código de Python para você dar uma olhada ou querer mexer nele dar alguma mudança ou outras coisas que você queira fazer si você quiser o código esta em baixo só copiar

**NOME DO LINK DO PYTHON:** https://colab.research.google.com/drive/12duBlGcX7L4bjhA4hl1xcr9St_cKemPH?usp=sharing

## está é uma pequena a mostra do meu trabalho
```
import sqlite3
import math
import matplotlib.pyplot as plt
import pandas as pd


def banco_de_dados():
  colegio = sqlite3.connect('colegio.db')

  cursor = colegio.cursor()

  with open("bancoDeDados.sql", "r", encoding='utf-8') as arquivo:
    codigo_sql = arquivo.read()

  cursor.executescript(codigo_sql)

  cursor.execute(
    "INSERT INTO alunos (nomeCompleto, turma) VALUES (?, ?, ?, ?, ?, ?)",
    (nomeCompleto, turma, nota1, nota2, nota3, medias)
  )

  cursor.execute("SELECT * FROM alunos")
  for aluno in cursor.fetchall():
    print(aluno)

  colegio.commit()

  colegio.close()

def tabela_de_colegios():
  tabela = pd.DataFrame({"NOME": [nomeCompleto], "TURMA": [turma], "NOTA": [[nota1, nota2, nota3]], "MÉDIA": [math.floor(medias)]})
  print(tabela)

  plt.bar(tabela["NOME"], tabela["MÉDIA"], color='lightblue')
  plt.title("Média do Aluno")
  plt.ylabel("Nota")
  plt.show()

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

## Este são os importes que eu usei no Python
1. o pandas eu usei para dar uma planilha de alunos e media deles
2. matplot criei um gráfico de alunos e a porcentagem deles
3. SQL - banco de dados para gerenciar um salvar os dados nele
4. math usei para dar um valor mais simples
