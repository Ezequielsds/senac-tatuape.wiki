# Fontes de Alimentação e Eletricidade Básica

## Fontes de Alimentação (PSU)

As fontes de energia dos computadores possuem fios (cabos) de diferentes cores.  
Mesmo quando todos os fios são pretos, a função elétrica continua a mesma.

### Padrão de cores dos fios

| Cor do fio | Tensão | Função |
|---|---|---|
| Amarelo | 12V | Alimenta processador e placa de vídeo |
| Vermelho | 5V | Energia para HDs e módulos de memória |
| Laranja | 3.3V | Utilizado em HDs, SSDs, memórias e placas de vídeo |

<img width="725" height="722" alt="ar" src="https://github.com/user-attachments/assets/20dfb85e-37d2-4e43-a170-756207ba8c83" />

---

# Fundamentos de Eletricidade e Eletrônica

## Corrente Alternada (CA / AC)

- Tensão comum: **127V** e **220V**
- Exemplo: carregador de celular

### Exemplo de carregador

- Entrada (Input): `100–240V`
- Saída (Output): `5V / 3A`

---

## Corrente Contínua (CC / DC)

Tensões mais comuns:

- 3.3V
- 5V
- 12V

> A tensão de 12V é uma das mais importantes em eletrônica.

---

# Pico e Queda de Tensão

## Pico de tensão
Pode queimar componentes instantaneamente.

## Queda de tensão
Pode degradar equipamentos ao longo do tempo.

---

# Frequência Elétrica

- Unidade: **Hz (Hertz)**
- Padrões:
  - 50Hz
  - 60Hz

A frequência existe apenas na corrente alternada (CA).

---

# Corrente Elétrica e Risco Humano

O ser humano sofre danos pela corrente elétrica (A).

- Corrente máxima suportada: **0,03A (30mA)**
- Tensões elevadas também podem ser fatais.

---

# 1º Triângulo da Lei de Ohm
<img width="772" height="670" alt="1º Triângulo da Lei de Ohm" src="https://github.com/user-attachments/assets/60c4b0d1-a334-48f3-aeba-2e00a8f91bd2" />

## Fórmula

```txt
U = R × I
```

### Significado

| Símbolo | Significado |
|---|---|
| U | Tensão (Volts) |
| I | Corrente (Ampères) |
| R | Resistência (Ohms) |

---

## Exemplo

Dados:

```txt
U = 5V
I = 3A
```

Cálculo:

```txt
R = U ÷ I
R = 5 ÷ 3
R = 1,66Ω
```

> A corrente nunca deve ser maior que a tensão.  
> Caso isso aconteça, existe risco de curto-circuito.

---

# 2º Triângulo da Lei de Ohm: Potência Elétrica
<img width="688" height="660" alt="2 Triângulo da Lei de Ohm Potência" src="https://github.com/user-attachments/assets/1ec2ce70-2224-4b4e-a8f9-8422f34eb537" />

## Fórmula

```txt
P = U × I
```

| Símbolo | Significado |
|---|---|
| P | Potência (Watts) |
| U | Tensão (Volts) |
| I | Corrente (Ampères) |

---

## Exemplo 1 — Lâmpada

Dados:

```txt
P = 60W
U = 127V
```

Corrente:

```txt
I = P ÷ U
I = 60 ÷ 127
I = 0,47A
```

Resistência:

```txt
R = U ÷ I
R = 127 ÷ 0,47
R = 270,21Ω
```

---

## Exemplo 2 — Chuveiro

Dados:

```txt
P = 5500W
U = 220V
```

Corrente:

```txt
I = 5500 ÷ 220
I = 25A
```

Resistência:

```txt
R = 220 ÷ 25
R = 8,8Ω
```

---

# Fonte de Alimentação (PSU)

## Exemplo — Fonte 400W (80 Plus)

Dados:

```txt
Potência = 400W
Entrada = 220V
```

Corrente:

```txt
I = 400 ÷ 220
I = 1,81A
```

Resistência:

```txt
R = 220 ÷ 1,81
R = 121,54Ω
```

---

# Cálculo de Resistor para LED

## Fórmula

```txt
Rled = (Vali - Vled) ÷ Iled
```

## Variáveis

| Variável | Significado |
|---|---|
| Vali | Tensão de alimentação |
| Vled | Tensão do LED |
| Iled | Corrente do LED |

### Exemplo padrão

```txt
LED branco = 3V
Corrente = 0,02A (20mA)
```

---

## Exemplos

### Alimentação 5V

```txt
R = (5 - 3) ÷ 0,02
R = 100Ω
```

### Alimentação 12V

```txt
R = (12 - 3) ÷ 0,02
R = 450Ω
```

### Alimentação 127V

```txt
R = (127 - 3) ÷ 0,02
R = 6200Ω
```

### Alimentação 220V

```txt
R = (220 - 3) ÷ 0,02
R = 10850Ω
```

---

# Infraestrutura de Cabeamento de Rede

# Velocidade da Internet

A velocidade da internet é medida em **Megabits por segundo (Mb/s)**.

Para converter para **Megabytes por segundo (MB/s)**:

```txt
MB/s = Mb/s ÷ 8
```

## Exemplo

```txt
600 Mb/s ÷ 8 = 75 MB/s
```

### Resumo

```txt
1 MB/s = 8 Mb/s
```

---

# Download e Upload

## Download
Recebimento de dados.

## Upload
Envio de dados.

### Observações

- Jogos online precisam de download e upload equilibrados.
- Lives e transmissões exigem upload alto.

---

# Fibra Óptica

A fibra óptica oferece:

- Maior velocidade
- Melhor estabilidade
- Menor perda de sinal

### Responsabilidades

| Problema | Responsável |
|---|---|
| Fibra externa | Operadora |
| Rede interna (LAN) | Usuário |

---

# Velocidades Comuns

| Região | Velocidade comum |
|---|---|
| São Paulo | Acima de 500 Mb/s |
| Outras regiões | 100 Mb/s já é considerado bom |

---

# Cabos de Rede (CAT)

“CAT” significa **Categoria**.

Cada categoria define:

- Velocidade máxima
- Qualidade de transmissão

---

# CAT5e

## Características

- Distância máxima: 100 metros
- Velocidade: até 1 Gb/s
- Mais fino e flexível
- 4 pares de fios (8 fios)

### Vantagens

- Fácil passagem em conduítes
- Baixo custo

---

# CAT6

## Características

- Distância máxima: 100 metros
- Velocidade: até 10 Gb/s
- Mais grosso
- Possui separador plástico interno

### Observação

Para distâncias acima de 100 metros é necessário utilizar repetidor de sinal.

---

# Normas de Cabeamento

# T568A

- Mais comum em instalações residenciais
- Muito usada em cabos CAT5e

---

# T568B

- Mais usada em instalações comerciais
- Recomendada para CAT6 e superiores

---

# Regra Importante

Mantenha o mesmo padrão em todo o projeto.

- Começou em T568A → continue T568A
- Começou em T568B → continue T568B

> Misturar padrões pode causar falhas na rede.

---

# Cabo Crossover

Usado para conectar dispositivos iguais diretamente:

- PC ↔ PC
- Switch ↔ Switch

## Configuração

| Ponta 1 | Ponta 2 |
|---|---|
| T568A | T568B |

Isso cruza TX e RX permitindo comunicação direta.

---

## Pinagem do Crossover

| Função | Pinos | 568A | 568B |
|---|---|---|---|
| TX | 1 e 2 | Branco/Verde – Verde | Branco/Laranja – Laranja |
| RX | 3 e 6 | Branco/Laranja – Laranja | Branco/Verde – Verde |

---

# Cabo Rollover

Usado para conexão de console em:

- Switches
- Roteadores
- Equipamentos de rede

## Funcionamento

Os fios são invertidos completamente:

```txt
1 ↔ 8
2 ↔ 7
3 ↔ 6
...
```

---

# Diferença entre os Cabos

| Tipo | Estrutura | Uso |
|---|---|---|
| Direto | Igual nas duas pontas | PC → Switch |
| Crossover | Parcialmente cruzado | PC ↔ PC |
| Rollover | Totalmente invertido | Console |

---

# Conectores RJ45

Use o conector correto para cada cabo:

| Cabo | Conector |
|---|---|
| CAT5e | RJ45 CAT5e |
| CAT6 | RJ45 CAT6 |

---

# Função dos Pinos RJ45

| Pino | Função |
|---|---|
| 1 e 2 | TX (Transmissão) |
| 3 e 6 | RX (Recepção) |
| 4 e 5 | Telefonia / GND |
| 7 e 8 | GND |

---

# Resumo Final

- 1 MB/s = 8 Mb/s
- Fibra óptica oferece melhor desempenho
- Upload é importante para jogos e lives
- CAT6 é superior ao CAT5e
- Use conectores corretos
- Mantenha um único padrão de cabeamento
- Use crossover apenas para testes ou conexões diretas
- Rollover é usado para acesso via console em equipamentos de rede