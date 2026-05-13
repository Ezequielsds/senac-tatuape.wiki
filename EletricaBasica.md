<html>
<body>
<!--StartFragment--><html><head></head><body><h1>O que é Arduino?</h1><p>Arduino é uma plataforma de prototipagem eletrônica open source, baseada em hardware e software fáceis de usar.<br>Com ela, é possível criar projetos interativos que envolvem sensores, atuadores e programação.</p><p>A placa Arduino possui um microcontrolador (ex: ATmega328), que pode ser programado via USB usando a linguagem C/C++ através da IDE Arduino.</p><hr><h1>Principais Áreas de Uso</h1><ul><li><p>Automação</p></li><li><p>Robótica</p></li><li><p>IoT (Internet das Coisas)</p></li><li><p>Sistemas embarcados</p></li><li><p>Educação</p></li></ul><hr><h1>Boas Práticas com Comentários</h1><h2>Faça</h2><ul><li><p>Explique o <strong>porquê</strong> do código, não apenas o como</p></li><li><p>Seja claro e objetivo</p></li><li><p>Mantenha os comentários atualizados</p></li></ul><h2>Evite</h2><ul><li><p>Excesso de comentários óbvios</p></li><li><p>Comentários confusos ou desatualizados</p></li></ul><p>Exemplo ruim:</p><pre><code class="language-cpp">x = 1; // x é igual a 1
</code></pre><hr><h1>Projeto: Pisca LED com Arduino</h1><h2>Descrição</h2><p>Programa que acende um LED no pino digital 13.<br>Ideal para iniciantes entenderem saídas digitais.</p><hr><h1>Comando <code inline="">pinMode</code></h1><pre><code class="language-cpp">pinMode(13, OUTPUT);
</code></pre><h2>Função</h2><p>Configura o pino 13 como saída.</p><h2>Uso</h2><p>Necessário para controlar LEDs, motores, relés etc.</p><hr><h1>Comando <code inline="">digitalWrite</code></h1><pre><code class="language-cpp">digitalWrite(13, HIGH);
</code></pre><h2>Função</h2><p>Envia nível alto (5V) ao pino 13, acendendo o LED.</p><h2>Parâmetros</h2><ul><li><p><code inline="">13</code> → número do pino</p></li><li><p><code inline="">HIGH</code> → nível lógico alto (5V ou 1 binário)</p></li></ul><hr><h1>Dicas Importantes</h1><ul><li><p>Sempre termine comandos com <code inline="">;</code></p></li><li><p><code inline="">setup()</code> roda uma vez no início</p></li><li><p><code inline="">loop()</code> roda continuamente</p></li></ul><p>Para desligar o LED:</p><pre><code class="language-cpp">digitalWrite(13, LOW);
</code></pre><ul><li><p><code inline="">LOW = 0V</code> → LED apagado</p></li><li><p>O correto é <code inline="">HIGH</code> e <code inline="">LOW</code> (não “HIGHT”)</p></li></ul><hr><h1>Código para LED Piscar</h1><pre><code class="language-cpp">void setup() {

  pinMode(13, OUTPUT); // configura pino 13 como saída
  
}

void loop() {

  digitalWrite(13, HIGH);
  // acende LED

  delay(1000);
  // espera 1 segundo (1000 ms)

  digitalWrite(13, LOW);
  // apaga LED

  delay(1000); // espera 1 segundo
  
}
</code></pre><hr><h1>Sobre o <code inline="">delay</code></h1><ul><li><p><code inline="">delay(1000)</code> = 1 segundo</p></li><li><p><code inline="">delay(500)</code> = 0,5 segundos</p></li><li><p><code inline="">delay(100)</code> = 0,1 segundos</p></li></ul><p>Quanto menor o valor, mais rápido o LED pisca.</p><hr><h1>Esquema do Circuito</h1><pre><code class="language-text">[Arduino UNO]

|--- (pino 13) ---|&gt;---[LED]---[Resistor 220Ω]---GND
</code></pre><hr><h1>Resumo</h1><ul><li><p><code inline="">pinMode</code> → define entrada/saída</p></li><li><p><code inline="">digitalWrite</code> → envia nível lógico</p></li><li><p><code inline="">delay</code> → pausa execução</p></li><li><p><code inline="">setup</code> → executa 1x</p></li><li><p><code inline="">loop</code> → executa repetidamente</p></li></ul><p>Tudo isso é feito na linguagem C/C++.</p><hr><h1>Guia Completo do Multímetro</h1><p>O multímetro é uma ferramenta eletrônica versátil, usada para medir grandezas elétricas em circuitos, como tensão (V), corrente (A) e resistência (Ω).<br>Ele é essencial para testes, manutenção e diagnósticos em elétrica e eletrônica.</p><hr><h1>Principais Entradas</h1><ul><li><p><code inline="">COM</code> → borne de referência/terra (fio preto)</p></li><li><p><code inline="">V/mA/Ω</code> → entrada para medir tensão, resistência e correntes baixas (fio vermelho)</p></li><li><p><code inline="">10A/20A</code> → entrada exclusiva para correntes mais altas</p></li></ul><hr><h1>Símbolos Mais Usados</h1>
Símbolo | Função
-- | --
V⎓ (DCV) | Tensão contínua
V∿ (ACV) | Tensão alternada
A⎓ (DCA) | Corrente contínua
A∿ (ACA) | Corrente alternada
Ω | Resistência elétrica
Bip | Teste de continuidade
Diodo | Teste de diodo

<hr><h1>Comentários no Código Arduino</h1><p>Os comentários não são executados pelo microcontrolador.<br>Eles servem para documentar e explicar o código.</p><h2>Comentário de Cabeçalho</h2><pre><code class="language-cpp">/**
 * Comentário de Cabeçalho
 * Explica objetivo, autor, data, licença, etc.
 */
</code></pre><h2>Comentário em Bloco</h2><pre><code class="language-cpp">/*
  Comentário em Bloco
  Usado para várias linhas.
*/
</code></pre><h2>Comentário em Linha</h2><pre><code class="language-cpp">// Comentário em Linha
</code></pre><hr><h1>Projeto: Piscar LED</h1><pre><code class="language-cpp">/**
 * Exemplo: Piscar LED
 * Autor: Bruss Loza
 * Objetivo: Demonstrar uso de saídas digitais
 */

void setup() {
  pinMode(13, OUTPUT); // define o pino 13 como saída
}

void loop() {
  digitalWrite(13, HIGH); // acende o LED
  delay(1000);            // espera 1 segundo
  digitalWrite(13, LOW);  // apaga o LED
  delay(1000);            // espera 1 segundo
}
</code></pre><hr><h1>Desafio do Semáforo</h1><h2>Teste dos LEDs - 01</h2><pre><code class="language-cpp">/*
  Semáforo
  @author Bruss Loza
*/

void setup()
{
  pinMode(11, OUTPUT);
  pinMode(12, OUTPUT);
  pinMode(13, OUTPUT);
  
  digitalWrite(11, HIGH);
  digitalWrite(12, HIGH);
  digitalWrite(13, HIGH);
}

void loop()
{

}
</code></pre><hr><h1>Semáforo Concluído</h1><pre><code class="language-cpp">/*
  Semáforo
  @author Bruss Loza
*/

void setup()
{
  pinMode(13, OUTPUT);//Vermelho
  pinMode(12, OUTPUT);//Amarelo
  pinMode(11, OUTPUT);//Verde
}

void loop()
{
  digitalWrite(11, HIGH);
  delay(2000);
  digitalWrite(11,LOW);
  
  digitalWrite(12, HIGH);
  delay(2000);
  digitalWrite(12, LOW);
  
  digitalWrite(13, HIGH);
  delay(2000);
  digitalWrite(13, LOW);
}
</code></pre><hr><h1>Desafio do Cruzamento de Semáforos</h1><h2>Teste dos LEDs - 02</h2><pre><code class="language-cpp">/*
  Semáforo
  @author Bruss Loza
*/

void setup()
{
  pinMode(13, OUTPUT);//Vermelho A
  pinMode(12, OUTPUT);//Amarelo A
  pinMode(11, OUTPUT);//Verde A
  
  pinMode(10, OUTPUT);//Vermelho B
  pinMode(9, OUTPUT);//Amarelo B
  pinMode(8, OUTPUT);//Verde B
  
  digitalWrite(10, HIGH);//Vermelho B
  digitalWrite(9, HIGH);//Amarelo B
  digitalWrite(8, HIGH);//Verde B
}

void loop()
{

}
</code></pre><hr><h1>Cruzamento de Semáforo Concluído</h1><pre><code class="language-cpp">/*
  Semáforo
  @author Bruss Loza
*/

void setup()
{
  pinMode(13, OUTPUT);//Vermelho A
  pinMode(12, OUTPUT);//Amarelo A
  pinMode(11, OUTPUT);//Verde A
  
  pinMode(10, OUTPUT);//Vermelho B
  pinMode(9, OUTPUT);//Amarelo B
  pinMode(8, OUTPUT);//Verde B
}

void loop()
{
  digitalWrite(11, HIGH);
  digitalWrite(10, HIGH);
  delay(2000);

  digitalWrite(11, LOW);
  digitalWrite(12, HIGH);
  delay(2000);

  digitalWrite(12, LOW);
  digitalWrite(13, HIGH);
  delay(3000);

  digitalWrite(10, LOW);
  digitalWrite(8, HIGH);
  delay(2000);

  digitalWrite(8, LOW);
  digitalWrite(9, HIGH);
  delay(2000);

  digitalWrite(13, LOW);
  digitalWrite(9, LOW);
}
</code></pre><hr><h1>Conclusão</h1><p>O Arduino é uma excelente plataforma para iniciantes e profissionais da eletrônica.<br>Com projetos simples como Pisca LED e Semáforo, já é possível aprender lógica de programação, controle de saídas digitais e conceitos básicos de sistemas embarcados.</p></body></html><!--EndFragment-->
</body>
</html>