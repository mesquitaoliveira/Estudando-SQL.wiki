# Introdução ao SQL

## O que é SQL, para que serve e como funciona;

**O que é SQL?**
SQL é a sigla para *Structured Query Language*, que significa Linguagem de Consulta Estruturada. É uma linguagem de programação usada para gerenciar e manipular bancos de dados relacionais.

**Para que serve?**
SQL é usado para inserir, buscar, atualizar e deletar dados em um banco de dados relacional. Também pode ser usado para criar e modificar a estrutura do banco de dados.

**Como funciona?**
SQL funciona através de comandos que são enviados ao banco de dados. Esses comandos são escritos em uma sintaxe específica e podem ser usados para realizar diversas tarefas, como criar tabelas, inserir dados e fazer consultas.


## Comandos básicos: SELECT, FROM, WHERE, ORDER BY;

**SELECT**
O comando `SELECT` é usado para buscar dados de uma ou mais colunas de uma tabela. Por exemplo, para buscar todos os dados da coluna "nome" da tabela "clientes", o comando seria:
```SQL
SELECT nome FROM clientes;
```

**FROM**
O comando `FROM` é usado para especificar a tabela de onde os dados serão buscados. No exemplo acima, a tabela especificada é "clientes".

**WHERE**
O comando `WHERE` é usado para filtrar os resultados de uma consulta. Por exemplo, para buscar apenas os clientes com idade maior que 18 anos, o comando seria:
```SQL
SELECT nome FROM clientes WHERE idade > 18;
```

**ORDER BY**
O comando `ORDER BY` é usado para ordenar os resultados de uma consulta. Por exemplo, para ordenar os clientes em ordem alfabética pelo nome, o comando seria:
```SQL
SELECT nome FROM clientes ORDER BY nome;
```

Esses são alguns dos comandos básicos do SQL.

### Exercícios práticos com consultas simples em uma tabela.

1. **Buscar todos os clientes:** Escreva uma consulta para buscar todos os dados da tabela "clientes".
```SQL
SELECT * FROM clientes;
```

2. **Buscar clientes por cidade:** Escreva uma consulta para buscar os nomes dos clientes que moram na cidade de "São Paulo".
```SQL
SELECT nome FROM clientes WHERE cidade = 'São Paulo';
```

3. **Ordenar clientes por idade:** Escreva uma consulta para buscar os nomes dos clientes ordenados por idade, do mais jovem para o mais velho.
```SQL
SELECT nome FROM clientes ORDER BY idade;
```

4. **Contar clientes por cidade:** Escreva uma consulta para contar o número de clientes em cada cidade.
```SQL
SELECT cidade, COUNT(*) FROM clientes GROUP BY cidade;
```

5. **Buscar clientes com desconto:** Escreva uma consulta para buscar os nomes dos clientes que têm um desconto maior que 10%.
```SQL
SELECT nome FROM clientes WHERE desconto > 10;
```

### Resolução Exercícios
Vamos supor que temos a seguinte tabela "clientes":

| **id** | **nome** | **cidade**       | **idade** | **desconto** |
|:------:|:--------:|:----------------:|:---------:|:------------:|
| 1      | Ana      | São Paulo        | 25        | 5            |
| 2      | Bruno    | Rio de Janeiro   | 32        | 15           | 
| 3      | Carla    | São Paulo        | 40        | 20           | 
| 4      | Diego    | Salvador         | 22        | 10           | 
| 5      | Elisa    | São Paulo        | 30        | 0            | 


Agora, vamos resolver cada um dos exercícios anteriores baseado nesta tabela:

1. **Buscar todos os clientes:** Escreva uma consulta para buscar todos os dados da tabela "clientes".
```SQL
SELECT * FROM clientes;
```
Resultado:
| **id** | **nome** | **cidade**       | **idade** | **desconto** |
|:------:|:--------:|:----------------:|:---------:|:------------:|
| 1      | Ana      | São Paulo        | 25        | 5            |
| 2      | Bruno    | Rio de Janeiro   | 32        | 15           | 
| 3      | Carla    | São Paulo        | 40        | 20           | 
| 4      | Diego    | Salvador         | 22        | 10           | 
| 5      | Elisa    | São Paulo        | 30        | 0            | 

2. **Buscar clientes por cidade:** Escreva uma consulta para buscar os nomes dos clientes que moram na cidade de "São Paulo".
```SQL
SELECT nome FROM clientes WHERE cidade = 'São Paulo';
```
Resultado:
| **nome** |
|:------:|
| Ana |
| Carla |
| Elisa |

3. **Ordenar clientes por idade:** Escreva uma consulta para buscar os nomes dos clientes ordenados por idade, do mais jovem para o mais velho.
```SQL
SELECT nome FROM clientes ORDER BY idade;
```
Resultado:
| **nome** |
|:------:|
| Diego |
| Ana |
| Elisa |
| Bruno |
| Carla |

4. **Contar clientes por cidade:** Escreva uma consulta para contar o número de clientes em cada cidade.
```SQL
SELECT cidade, COUNT(*) FROM clientes GROUP BY cidade;
```
Resultado:
| **cidade**        | **COUNT(*)** |
|:-----------------:|:------------:|
| Rio de Janeiro    |        1     |
| Salvador          |        1     |
| São Paulo         |        3     |

5. **Buscar clientes com desconto:** Escreva uma consulta para buscar os nomes dos clientes que têm um desconto maior que 10%.
```SQL
SELECT nome FROM clientes WHERE desconto >10;
```
Resultado:
| nome |
|:------:|
| Bruno|
| Carla|