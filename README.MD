
# 🌀 Funções em Python

Uma **função** é um **bloco de código que realiza uma tarefa específica**.  
Ela permite **organizar, reutilizar e simplificar** o código.  

---

## 📦 Conceitos Básicos

✅ **Função**  
É como uma “máquina” ou **receita de bolo**: você coloca algo dentro, ela processa e devolve um resultado ou realiza uma ação.  

- **Parâmetros**: o que você coloca na função (ingredientes da receita).  
- **Retorno (return)**: o que a função devolve (o bolo pronto).  
- **Execução**: o momento em que você “liga a máquina” ou segue a receita.

---

### 🔧 Sintaxe Básica

```python
def nome_da_funcao(param1, param2):
    # bloco de código
    resultado = param1 + param2
    return resultado
```

- `def` → define a função  
- `nome_da_funcao` → nome que você dá para a função  
- `(param1, param2)` → dados que a função precisa (opcional)  
- `return` → devolve o resultado (opcional)  

---

## 🧸 Analogia

Imagine que você tem **uma máquina de suco**:  

```python
def fazer_suco(fruta):
    return fruta + " suco"
```

- `fazer_suco` = nome da máquina  
- `fruta` = o que você coloca dentro  
- `return` = o suco que sai  

```python
suco_de_maca = fazer_suco("maçã")
print(suco_de_maca)
```

Saída:

```
maçã suco
```

---

## ➕ Funções sem retorno

Algumas funções só executam uma ação, sem devolver nada:

```python
def dizer_ola():
    print("Olá, pessoal!")
```

```python
dizer_ola()
```

Saída:

```
Olá, pessoal!
```

---

## 🧩 Funções com múltiplos parâmetros

Você pode criar funções que recebem **mais de um dado**:

```python
def somar(a, b):
    return a + b

resultado = somar(10, 5)
print(resultado)
```

Saída:

```
15
```

---

## ✅ Vantagens de usar funções

- Evita repetir código: você escreve **uma vez** e usa várias vezes.  
- Organiza o código, deixando mais **limpo e fácil de entender**.  
- Permite dividir programas grandes em **pequenas tarefas**, facilitando manutenção.  

---

💡 **Resumo:**  
Função = “máquina” ou “receita” que faz algo.  
- Pode receber dados → **parâmetros**  
- Pode devolver resultado → **return**  
- Pode apenas executar ação, sem devolver nada  
