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

</body></html><!--EndFragment-->
</body>
</html>