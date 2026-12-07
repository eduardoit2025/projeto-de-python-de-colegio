# **Trabalho de colégio**
### Projeto de ***Python*** com ***SQLite*** (banco de dados)
Este trabalho foi feito em **Python** e também com **sql de banco de dados** para salvar o registro do aluno(a) é usado para passar nota dos alunos e a média dos alunos(a) si passaram de ano ou reprovarem

## Este é o link do Python
este é o link do código de Python para você dar uma olhada ou querer mexer nele dar alguma mudança ou outras coisas que você queira fazer si você quiser o código esta em baixo só copiar

**NOME DO LINK DO PYTHON:** https://colab.research.google.com/drive/1GC2hR6sz9-QF5ef_tGgRsgDRRYuRjiYB?usp=sharing

## está é uma pequena a mostra do meu trabalho
```
# ======= COLOCANDO UMA BIBLIOTECAS ========== #
import sqlite3
import math
import matplotlib.pyplot as plt
import pandas as pd

# ============= funcao de tabela ============== #
def tabela_de_colegios():
  tabela = pd.DataFrame({"NOME": [nomeCompleto], "TURMA": [turma], "NOTA": [[nota1, nota2, nota3]], "MÉDIA": [medias]})
  print(tabela)

  plt.bar(tabela["NOME"], tabela["MÉDIA"], color='lightblue')
  plt.title("Média do Aluno")
  plt.ylabel("Nota")
  plt.show()

# ================ registro =================== #
email = str(input('qual é seu gmail: '))
nomeCompleto = str(input('Seu nome completo: '))
turma = str(input('Qual é a sua turma: '))
trimestre_1 = float(input('Digite 1º trimestre: '))
trimestre_2 = float(input('Digite 2º trimestre: '))
trimestre_3 = float(input('Digite 3º trimestre: '))
medias = (trimestre_1 + trimestre_2 + trimestre_3) / 3
if medias >= 6:
  print('Você passo de ano')
else:
  print('Você reprovou de ano')
print(f"Sua média é {medias:.1f}\n")


# ================= Banco de dados ============= #
colegio = sqlite3.connect('colegio.db')

login = colegio.cursor()

with open("bancoDeDados.sql", "r", encoding='utf-8') as arquivo:
  codigo_sql = arquivo.read()

login.executescript(codigo_sql)

login.execute(
  "INSERT INTO aluno (email, nomeCompleto, turma) VALUES (?, ?, ?);",
  (email, nomeCompleto, turma)
)

login.execute(
  "INSERT INTO media (id_alunos, trimestre1, trimestre2, trimestre3, medias) VALUES (?, ?, ?, ?, ?);",
  (id_alunos, trimestre_1, trimestre_2, trimestre_3, medias)
)

login.execute("SELECT * FROM aluno;")
for aluno in login.fetchall():
  print(aluno)

colegio.commit()

colegio.close()

tabela_de_colegios()
```

## Este são os importes que eu usei no Python
1. o pandas eu usei para dar uma planilha de alunos e media deles
2. matplot criei um gráfico de alunos e a porcentagem deles
3. SQL - banco de dados para gerenciar um salvar os dados nele
4. math usei para dar um valor mais simples
