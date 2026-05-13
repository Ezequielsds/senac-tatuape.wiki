# Servidores no Mundo Corporativo

No ambiente corporativo, servidores são computadores especializados que fornecem serviços para outros dispositivos da rede (clientes).

Esses serviços podem incluir:

- Armazenamento de arquivos
- Hospedagem de sites
- Banco de dados
- Autenticação de usuários
- Aplicações empresariais
- E-mail corporativo

## Analogia

Um servidor funciona como uma central de serviços.

Assim como um restaurante atende vários clientes ao mesmo tempo, o servidor atende vários computadores na rede.

---

# Servidores de Rede

Um servidor de rede é responsável por disponibilizar recursos para outros dispositivos conectados.

## Exemplos comuns

- Servidor de arquivos → armazena documentos da empresa
- Servidor web → hospeda sites e aplicações
- Servidor de e-mail → gerencia correios eletrônicos
- Servidor de banco de dados → guarda informações de sistemas

## Exemplo prático

Quando um funcionário abre um arquivo compartilhado da empresa, ele está acessando um servidor de arquivos.

---

# Data Center

Um data center é um local projetado para armazenar e operar grandes quantidades de servidores.

Ele possui infraestrutura especializada como:

- Sistemas de refrigeração
- Energia redundante
- Conexões de internet de alta velocidade
- Segurança física
- Monitoramento constante

## Analogia

Um data center funciona como uma grande biblioteca digital, onde milhares de servidores armazenam e processam informações ao mesmo tempo.

---

# Linux Server

Grande parte dos servidores no mundo utiliza Linux.

Isso acontece porque ele é:

- Estável
- Seguro
- Flexível
- Muito usado no mercado corporativo

## O que é Linux?

O Linux é baseado em um kernel.

### Kernel

O kernel é o núcleo do sistema operacional.

Ele é responsável por:

- Controlar o hardware
- Gerenciar memória
- Gerenciar processos
- Controlar dispositivos

## Analogia

Se o sistema operacional fosse um carro, o kernel seria o motor que faz tudo funcionar.

O Linux possui código aberto (open source), ou seja, qualquer pessoa pode estudar, modificar e distribuir o sistema.

---

# Sobre as distribuições Linux

Uma distribuição Linux é um sistema operacional completo construído em cima do kernel Linux.

Ela inclui:

- Interface gráfica (em alguns casos)
- Programas básicos
- Ferramentas de administração
- Gerenciadores de pacotes

Cada distribuição possui características próprias.

---

# Distribuições Linux populares para servidores

## Red Hat Enterprise Linux (RHEL)

- Distribuição corporativa
- Suporte profissional
- Muito usada em grandes empresas

É uma distribuição paga, mas muito confiável.

---

## Ubuntu Server

Possui duas versões principais:

- Ubuntu Server gratuito
- Ubuntu Pro (com suporte pago)

### Características

- Fácil de usar
- Muito popular
- Grande comunidade

---

## Debian

Uma das distribuições mais antigas e estáveis.

### Características

- Totalmente livre
- Muito estável
- Atualizações cuidadosas

O Debian prioriza estabilidade em vez de novidades, por isso as versões podem demorar alguns anos para serem atualizadas.

### Curiosidade

O Ubuntu foi originalmente baseado no Debian.

---

# Android

O Android, sistema usado em celulares, também utiliza o kernel Linux.

Isso significa que ele compartilha a mesma base tecnológica, embora tenha sido adaptado para dispositivos móveis.

---

# Linux no Mercado Corporativo

Linux é extremamente forte no mercado corporativo porque:

- Consome poucos recursos
- É muito estável
- Possui grande segurança
- Pode ser altamente personalizado

Por isso ele domina áreas como:

- servidores web
- computação em nuvem
- supercomputadores
- infraestrutura de internet

---

# Instalação do Debian 13.3.0 para Servidor

## Passo 1 — Iniciar a instalação

Selecione:

```bash
Graphical Install
```

Isso inicia o instalador com interface gráfica.

---

## Passo 2 — Configurações iniciais

Durante a instalação você irá configurar:

- idioma
- região
- teclado
- rede

Na parte de nome de domínio, você pode deixar em branco e configurar depois, se necessário.

---

## Passo 3 — Senha do administrador

Durante a instalação será definida a senha do usuário root.

O root é o administrador do sistema e possui acesso total ao servidor.

É importante guardar essa senha com segurança.

---

## Passo 4 — Particionamento de disco

Selecione:

```bash
Assistido - usar disco inteiro e configurar LVM
```

### O que é LVM?

LVM (Logical Volume Manager) permite gerenciar discos de forma mais flexível.

## Analogia

É como dividir um grande armário em várias gavetas que podem ser aumentadas ou diminuídas quando necessário.

---

## Passo 5 — Esquema de Partições

Selecione:

```bash
Partições /home, /var e /tmp separadas
```

Isso melhora a organização e segurança do sistema.

### Função de cada diretório

- `/home` → arquivos dos usuários
- `/var` → logs e dados variáveis do sistema
- `/tmp` → arquivos temporários

---

## Passo 6 — Gerenciador de Pacotes

Quando aparecer:

```bash
Ler mídia de instalação adicional
```

Selecione:

```bash
Não
```

### Repositório Debian

Selecione um espelho (mirror) do Debian para baixar atualizações.

Normalmente a primeira opção funciona bem.

### Proxy HTTP

Se aparecer a configuração de proxy HTTP, deixe em branco caso não utilize proxy na rede.

---

## Participação no concurso de utilização de pacotes

Pergunta:

```bash
Participar do concurso de utilização de pacotes?
```

Você pode selecionar Não se não quiser enviar estatísticas de uso.

---

# Seleção de Software

Selecione apenas:

- Servidor SSH
- Utilitários de sistema padrão

Desmarque as outras opções se a intenção for manter o servidor mais leve.

---

# O que é SSH?

SSH (Secure Shell) permite acessar o servidor remotamente.

## Exemplo

Um administrador pode controlar o servidor de outro computador pela rede.

## Analogia

É como ter um controle remoto seguro para administrar o servidor.

---

# Finalizando a instalação

Durante a instalação aparecerão algumas telas pedindo confirmação.

Normalmente basta selecionar Sim para continuar.

Após isso, o sistema terminará a instalação e reiniciará.

---

# Login no sistema

Após iniciar o sistema:

```bash
login: root
```

Digite o usuário:

```bash
root
```

Depois digite a senha definida na instalação.

---

# Desligar o servidor

Para desligar o sistema de forma segura:

```bash
shutdown -h now
```

Isso encerra todos os processos antes de desligar a máquina.

---

# Observação Importante

Servidores geralmente não são desligados com frequência, pois muitos sistemas dependem deles funcionando continuamente.

Por isso, data centers utilizam:

- energia redundante
- geradores
- nobreaks (UPS)

para manter os servidores sempre ativos.

---

# Conclusão

Servidores são fundamentais para a infraestrutura de tecnologia das empresas.

Eles permitem:

- armazenar dados
- executar sistemas corporativos
- manter serviços online
- conectar milhares de usuários

E o Linux, especialmente distribuições como Debian, Ubuntu e Red Hat, é uma das principais bases dessa infraestrutura no mundo moderno.

---

# Tipos de Usuário no Linux (Debian)

## Usuário comum

Representado pelo símbolo:

```bash
$
```

Esse usuário possui permissões limitadas.

Ele pode:

- acessar arquivos pessoais
- executar programas
- navegar pelos diretórios permitidos

Mas não pode alterar configurações importantes do sistema.

---

## Usuário administrador (Root)

Representado pelo símbolo:

```bash
#
```

O root é o administrador do sistema.

Ele pode:

- instalar programas
- alterar configurações do sistema
- gerenciar usuários
- modificar qualquer arquivo

Por segurança, o uso do root deve ser controlado, pois qualquer comando executado pode alterar o sistema inteiro.

---

# Diretório Padrão do Usuário

O símbolo:

```bash
~
```

representa o diretório pessoal do usuário.

## Exemplo

```bash
/home/usuario
```

## Analogia

É como a pasta pessoal do usuário dentro de um computador compartilhado.

---

# Sair da Sessão (Logout)

Para sair da sessão atual:

```bash
exit
```

---

# Atalhos Úteis do Terminal

## Autocompletar comandos

Pressione:

```bash
TAB
```

O terminal tenta completar automaticamente o comando ou nome do arquivo.

### Exemplo

```bash
cd Doc + TAB
```

Pode completar para:

```bash
cd Documentos
```

---

## Histórico de comandos

Use as setas do teclado:

- seta para cima → mostra comandos anteriores
- seta para baixo → navega para comandos mais recentes

---

# Informações de Rede

Quando você executa:

```bash
ip a
```

Algumas informações importantes aparecem.

---

## link/ether

Mostra o MAC Address da interface de rede.

O MAC Address é um identificador físico único da placa de rede.

### Analogia

É como o CPF da placa de rede.

---

## inet

Mostra o endereço IP atribuído à interface.

O IP permite que o computador se comunique com outros dispositivos da rede.

---

# Comandos Básicos do Linux

## pwd

```bash
pwd
```

Mostra em qual diretório você está atualmente.

### Exemplo de saída

```bash
/home/usuario
```

---

## ls

```bash
ls
```

Lista:

- arquivos
- diretórios

presentes na pasta atual.

---

## cd

O comando cd significa change directory (mudar diretório).

### Ir para a raiz do sistema

```bash
cd /
```

A raiz (`/`) é o diretório principal do Linux.

### Entrar no diretório home

```bash
cd /home
```

### Voltar um nível

```bash
cd ..
```

### Voltar para o diretório pessoal

```bash
cd
```

ou

```bash
cd ~
```

---

## clear

```bash
clear
```

Limpa a tela do terminal.

---

## history

```bash
history
```

Mostra o histórico de comandos executados no terminal.

Isso é útil para:

- repetir comandos
- revisar atividades
- automatizar tarefas

---

## cat

```bash
cat arquivo
```

Mostra o conteúdo de um arquivo diretamente no terminal.

### Exemplo

```bash
cat arquivo.txt
```

---

## ip a

```bash
ip a
```

Mostra:

- endereço IP
- interfaces de rede
- MAC Address

---

# Comandos de Sistema

## Desligar o servidor

```bash
shutdown -h now
```

Encerra o sistema de forma segura.

---

## Reiniciar o servidor

```bash
reboot
```

Reinicia o sistema.

---

# Gerenciamento de Pacotes (APT)

O Debian utiliza o APT para gerenciar programas.

## Atualizar lista de pacotes

```bash
apt update
```

Atualiza a lista de softwares disponíveis nos repositórios.

---

## Instalar um pacote

```bash
apt install nome-do-pacote
```

### Exemplo

```bash
apt install linuxlogo
```

---

## Pacote linuxlogo

O pacote linuxlogo exibe:

- o logo do Linux
- informações do sistema

### Exemplo de execução

```bash
linuxlogo
```