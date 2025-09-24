# 🚗 Carrinho com Sensor de Fim de Curso

Este projeto apresenta um **carrinho de sensor** simples, que utiliza chaves de fim de curso para detectar obstáculos e mudar automaticamente sua trajetória.  

---

## 🔹 Componentes Utilizados
- **Chaves de fim de curso (sensores de contato):** detectam obstáculos quando a haste encosta em algum objeto.  
- **Duas rodas motrizes:** ligadas diretamente aos motores.  
- **Uma roda boba (livre/pivô):** serve de apoio para estabilidade.  
- **Dois motores DC (M1 e M2) com caixa de redução:** responsáveis pelo movimento do carrinho.  
- **Fonte de energia (pilhas):** alimenta os motores e sensores.  
- **Antena de sinalização:** pode ser usada como extensão para aumentar a sensibilidade do sensor de contato.  
- **Chassi:** estrutura que sustenta todos os componentes.  

---

## 🔹 Funcionamento do Sistema
- O carrinho é alimentado por pilhas que fornecem energia aos motores.  
- Cada motor está ligado a uma roda, permitindo o deslocamento para frente, para trás ou curvas.  
- O **interruptor deslizante** é usado para inverter a polaridade dos motores, controlando o sentido de rotação.  
- As **chaves de fim de curso** atuam como sensores:  
  - Se o carrinho encosta em um obstáculo, o sensor aciona e altera o movimento.  
  - Isso pode ser feito invertendo o sentido de um ou dos dois motores.  

---

## 🔹 Lógica de Funcionamento
1. O carrinho anda em linha reta.  
2. Se **apenas um sensor** aciona (direito ou esquerdo):  
   - O motor correspondente para ou inverte, fazendo o carrinho virar.  
3. Se **os dois sensores** acionam ao mesmo tempo (obstáculo frontal):  
   - Os motores invertem o movimento, o carrinho dá ré e procura outra direção.  

---

## 🔹 Resumo
O projeto demonstra um **robô móvel simples** que utiliza sensores de contato (chaves de fim de curso) para evitar obstáculos. É uma introdução prática aos princípios de robótica, eletrônica básica e controle de movimento.  

---
✍️ *Relatório desenvolvido para estudo e documentação no GitHub.*
