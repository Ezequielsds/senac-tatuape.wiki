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

- Red Hat Enterprise Linux (RHEL)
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
# Diretórios Importantes do Linux

## /etc

```bash
/etc
```
Diretório que guarda arquivos de configuração do sistema.

### Exemplo:

- rede
- usuários
- serviços

---

## /home

```bash
/home
```
Contém as pastas dos usuários do sistema.

### Exemplo:

```bash
/home/joao
/home/maria
```

---

## /root

```bash
/root
```
Diretório pessoal do usuário root.

---

## /lost+found

```bash
/lost+found
```

Diretório utilizado pelo sistema para recuperação de arquivos em caso de erros no disco.

Ele é usado por ferramentas de verificação do sistema de arquivos.

---

# Instalação do linuxlogo e configuração

## Instalar o pacote:

```bash
apt install linuxlogo
```

## Ir para o diretório de configuração:

```bash
cd /etc
```

## Listar arquivos:

```bash
ls
```

## Configurar o banner do sistema:

```bash
cat issue.linuxlogo > issue
```

Isso faz com que o logo do Linux apareça na tela de login do sistema.

---

# Windows no Ambiente Corporativo

No ambiente empresarial também existem versões específicas do Windows.

Uma delas é:

## Windows 11 Enterprise LTSC

### Características:

- suporte de longo prazo
- estabilidade
- menos atualizações frequentes
- foco em empresas e infraestruturas críticas

O suporte pode chegar a aproximadamente 10 anos, dependendo da versão.

Esse tipo de sistema é comum em:

- servidores corporativos
- equipamentos industriais
- sistemas críticos

---

# Conclusão

Aprender os comandos básicos do Linux é essencial para quem trabalha com:

- servidores
- redes
- infraestrutura de TI
- segurança da informação

O terminal Linux oferece controle total do sistema, permitindo administrar servidores de forma eficiente e profissional.

---

# Comandos e Serviços no Linux (Debian)

Este guia apresenta comandos importantes para administração de servidores Linux, especialmente no Debian.

Eles são usados para identificar o sistema, gerenciar serviços e acessar servidores remotamente.

---

# Informações do Sistema

## hostname

```bash
hostname
```

Mostra o nome do computador (host) na rede.

### Exemplo de saída:

```bash
server01
```

Analogia: O hostname é como o nome de uma pessoa em uma empresa, usado para identificar o computador dentro da rede.

---

## hostnamectl

```bash
hostnamectl
```

Mostra informações mais completas sobre o sistema, como:

- hostname do computador
- sistema operacional
- versão do kernel
- arquitetura do sistema

### Exemplo de saída simplificada:

```bash
Static hostname: servidor01
Operating System: Debian GNU/Linux
Kernel: Linux 6.x
Architecture: x86_64
```

Esse comando também permite alterar o nome do computador.

---

# Gerenciamento de Serviços no Linux

Nos sistemas Linux modernos, o gerenciamento de serviços é feito pelo systemd, usando o comando:

```bash
systemctl
```

Ele controla serviços que rodam em segundo plano, chamados de daemons.

### Exemplos de serviços:

- servidor SSH
- servidor web
- banco de dados
- servidor de arquivos

Analogia: Pense nesses serviços como funcionários trabalhando nos bastidores do sistema.

---

## Verificar Status de um Serviço

```bash
systemctl status nome-do-servico
```

### Exemplo:

```bash
systemctl status ssh
```

Mostra informações como:

- se o serviço está ativo
- se está parado
- logs recentes do serviço

---

## Parar um Serviço

```bash
systemctl stop nome-do-servico
```

### Exemplo:

```bash
systemctl stop ssh
```

Isso interrompe o funcionamento do serviço.

---

## Iniciar um Serviço

```bash
systemctl start nome-do-servico
```

### Exemplo:

```bash
systemctl start ssh
```

Inicia o serviço novamente.

---

## Reiniciar um Serviço

```bash
systemctl restart nome-do-servico
```

### Exemplo:

```bash
systemctl restart ssh
```

Isso desliga e inicia o serviço novamente, sendo útil após mudanças de configuração.

---

# SSH — Acesso Remoto Seguro

SSH (Secure Shell) é um protocolo que permite acessar um servidor remotamente de forma segura.

Ele utiliza criptografia para proteger a comunicação.

---

## Estrutura básica

```text
Cliente  ----->  Servidor SSH (Debian)
```

Ou seja:

- um computador cliente conecta
- a um servidor Linux
- através do protocolo SSH

---

# Cliente SSH

Para acessar um servidor SSH, é necessário um cliente SSH.

Um dos mais conhecidos no Windows é:

## PuTTY

Ele é amplamente utilizado porque é:

- leve
- simples
- gratuito

---

# Conectando ao servidor com PuTTY

## Passos básicos:

- Abrir o PuTTY
- Inserir o endereço IP do servidor Debian
- Usar a porta padrão do SSH

```bash
22
```

- Clicar em Open

---

# Login no servidor

Após conectar, aparecerá o terminal solicitando login.

### Exemplo:

```bash
login as: usuario
```

Digite o nome do usuário criado no sistema.

Depois digite a senha.

---

# Acesso administrativo

Em muitos servidores, o login direto como root pode estar desativado por segurança.

Nesse caso, você entra com um usuário comum e depois usa:

```bash
su
```

ou

```bash
su -
```

Depois disso, será solicitada a senha do root.

Se estiver correta, o usuário ganha permissões administrativas.

---

# Por que o SSH é importante?

O SSH é essencial para administrar servidores porque permite:

- controlar servidores remotamente
- executar comandos
- instalar programas
- corrigir problemas
- transferir arquivos

Tudo isso sem precisar estar fisicamente perto do servidor.

---

# Informação Adicional Importante

O serviço SSH precisa estar instalado e ativo no servidor.

## Para verificar:

```bash
systemctl status ssh
```

## Se não estiver instalado:

```bash
apt install openssh-server
```

## Depois iniciar:

```bash
systemctl start ssh
```

---

# Conclusão

Comandos como:

- hostname
- hostnamectl
- systemctl

são fundamentais para administrar servidores Linux.

Já o SSH permite que administradores controlem servidores de qualquer lugar da rede ou da internet, tornando a gestão de sistemas muito mais prática e eficiente.
# Instalação Debian — Servidor Web

## Instalação do Debian (Modo Servidor Web)

Durante a instalação do Debian:

## Nome de domínio

Quando aparecer a opção:

```bash
Nome de domínio
```

Digite:

```bash
domain.com.br
```

Você pode alterar isso depois, se quiser.

---

## Outras opções

- Ler mídia adicional: NÃO
- Proxy: deixe em branco
- Perguntas (Sim/Não): pode seguir com Sim, como na instalação padrão

---

## Seleção de Software

Selecione apenas:

- Servidor Web
- Servidor SSH
- Utilitários de sistema padrão

Desmarque o restante para manter o sistema leve.

---

# Definir IP Fixo no Debian

## Exemplo usado

```bash
IP: 10.26.44.222/24
Gateway: 10.26.44.1
```

---

## Passo 1 — Acessar diretório de rede

```bash
cd /etc/network
```

---

## Passo 2 — Criar backup do arquivo

```bash
cp interfaces interfaces.bkp
```

### Analogia

É como fazer uma cópia de segurança antes de editar um documento importante.

---

## Passo 3 — Editar o arquivo de rede

```bash
nano interfaces
```

### Alterações no arquivo

Procure por algo como:

```bash
iface enp0s3 inet dhcp
```

E altere para:

```bash
iface enp0s3 inet static
    address 10.26.44.222
    netmask 255.255.255.0
    gateway 10.26.44.1
```

Agora comente a linha automática ipv6 usando `#`.

---

## Salvar alterações

```bash
Ctrl + O
Enter
Ctrl + X
```

---

# Configurar DNS

## Instalar serviço DNS local

```bash
apt install systemd-resolved
```

## Verificar status

```bash
systemctl status systemd-resolved
```

Se travar:

```bash
Pressione Q ou Ctrl + C
```

---

## Configurar DNS

```bash
cd /etc/systemd
cp resolved.conf resolved.conf.bkp
nano resolved.conf
```

Dentro do arquivo:

```bash
[Resolve]
DNS=8.8.8.8 8.8.4.4
```

---

## Salvar

```bash
Ctrl + O
Enter
Ctrl + X
```

---

## Reiniciar serviço DNS

```bash
systemctl restart systemd-resolved
```

---

# Reiniciar Rede

Você pode:

```bash
systemctl restart networking
```

ou:

```bash
reboot
```

---

# Testes de Funcionamento

## Verificar IP

```bash
ip a
```

Se aparecer:

```bash
10.26.44.222
```

Está correto.

---

## Testar DNS

```bash
ping google.com
```

Se responder → DNS funcionando.

---

## Teste na rede (Windows)

No CMD:

```bash
ping 10.26.44.222
```

Se responder → comunicação funcionando.

---

# Testar Servidor Web

Abra o navegador e digite:

```bash
http://10.26.44.222
```

Se aparecer uma página → servidor funcionando.

---

# Gerenciar Servidor Web (Apache)

## Parar servidor

```bash
systemctl stop apache2
```

## Iniciar servidor

```bash
systemctl start apache2
```

---

# Criar Página Web

## Ir para pasta do site

```bash
cd /var/www/html
```

## Remover página padrão

```bash
rm index.html
```

## Criar nova página

```bash
nano index.html
```

---

## Exemplo de código HTML

```html
<!DOCTYPE html>
<html>
<head>
<title>Hello World</title>
</head>
<body>
<h1>Hello World</h1>
<p>SEUNOME</p>
</body>
</html>
```

---

## Salvar

```bash
Ctrl + O
Enter
Ctrl + X
```

---

# Resultado Final

Agora, ao acessar:

```bash
http://10.26.44.222
```

Você verá sua página personalizada.

---

# Resumo

Foi configurado:

- Servidor Debian
- IP fixo
- DNS
- Servidor Web (Apache)
- Página HTML

---

# Conclusão

Com esses passos, foi criado um servidor web completo.

## Analogia final

Você basicamente:

- Montou um computador (servidor)
- Deu um endereço fixo (IP)
- Configurou a internet (DNS)
- E abriu um site (Apache + HTML)

---

# WordPress + LAMP

## O que é WordPress?

O WordPress é uma plataforma usada para criar:

- Sites
- Blogs
- Lojas virtuais (E-commerce)

Aproximadamente 43% dos sites da internet usam WordPress.

---

## Analogia

O WordPress é como um “construtor de sites pronto”, onde você monta tudo sem precisar programar do zero.

---

# O que é LAMP?

LAMP é um conjunto de tecnologias usadas para rodar sites:

- L → Linux (Sistema Operacional)
- A → Apache (Servidor Web)
- M → MariaDB / MySQL (Banco de Dados)
- P → PHP (Linguagem do Servidor)

---

## Analogia

É como montar uma casa:

- Linux → terreno
- Apache → estrutura
- Banco de dados → armazenamento
- PHP → funcionamento da casa

---

# Etapas para montar o WordPress

## 1. Preparação inicial

Antes de tudo, você deve:

- Instalar o Debian (Servidor Web)
- Definir um IP fixo

Verificar se o Apache está ativo:

```bash
systemctl status apache2
```

---

# 2. Instalar o Banco de Dados (MariaDB)

## Instalação

```bash
apt install mariadb-server
```

## Verificar se está ativo

```bash
systemctl status mariadb
```

---

## Segurança do banco

```bash
mariadb-secure-installation
```

Durante o processo:

- Defina senha do root
- Responda Y para as opções de segurança

---

# 3. Criar Banco de Dados do WordPress

## Entrar no banco

```bash
mariadb
```

## Criar banco

```sql
CREATE DATABASE wordpress;
```

## Criar usuário

```sql
CREATE USER 'admin'@'localhost' IDENTIFIED BY '123@senac';
```

## Dar permissões

```sql
GRANT ALL PRIVILEGES ON wordpress.* TO 'admin'@'localhost';
FLUSH PRIVILEGES;
```

## Verificar

```sql
select User,Db,Host from mysql.db;
```

## Sair

```bash
quit
```

---

# 4. Instalar PHP + phpMyAdmin

```bash
apt install php phpmyadmin
```

Durante a instalação:

- Selecione apache2
- Configure senha do banco

---

## Reiniciar Apache

```bash
systemctl restart apache2
```

## Verificar versão do PHP

```bash
php -v
```

---

# Acessar phpMyAdmin

No navegador:

```bash
http://IP_DO_SERVIDOR/phpmyadmin
```

Login:

- Usuário: admin
- Senha: a que você criou

---

# 5. Ajustar Memória do PHP

## Valores recomendados

- Padrão → 128M
- Uso comum → 256M
- E-commerce → 512M

---

## Acessar configuração

```bash
cd /etc/php/8.x/apache2/
```

(Substitua 8.x pela sua versão)

---

## Backup

```bash
cp php.ini php.ini.bkp
```

## Editar

```bash
nano php.ini
```

Procure:

```bash
memory_limit = 128M
```

Altere para:

```bash
memory_limit = 512M
```

---
## Salvar

```bash
Ctrl + O
Enter
Ctrl + X
```

---
## Reiniciar Apache

```bash
systemctl restart apache2
```

---

# 6. Instalar WordPress

## Ir para diretório do site

```bash
cd /var/www/html
```

## Remover página padrão

```bash
rm index.html
```

## Baixar WordPress

```bash
cd ..
wget https://wordpress.org/latest.tar.gz
```

## Extrair arquivos

```bash
tar -xzvf latest.tar.gz
```

## Copiar arquivos

```bash
rsync -avP wordpress/ /var/www/html/
```

## Permissões

```bash
chown -R www-data:www-data /var/www/html
```

---

# 7. Finalizar pelo Navegador

Acesse:

```bash
http://IP_DO_SERVIDOR
```
Configuração inicial:

- Escolher indioma
- Clique em "Vamos lá"

---

Configure:

- Nome do banco → wordpress
- Usuário → admin
- Senha → definida anteriormente

---
Criar site

- Titulo do site
- Usuário admin
- Senha
- E-mail

Se tudo estiver certo → aparecerá Sucesso!

---
## 8. Personalização

No painel do WordPress:

- Vá em Aparência → Temas
- Instale um tema (ex: Astra)
-  Personalize como quiser

---
# Apache Tomcat

## O que é o Tomcat?

O Apache Tomcat é um servidor que executa aplicações Java na web.

Muito usado para:

- Sistemas web em Java
- APIs
- Aplicações corporativas

---
Analogia

Se o Apache (web server) entrega páginas HTML, o Tomcat é como um motor inteligente, que executa código Java e gera páginas dinâmicas.

---
# Etapas Gerais

1. Instalar Debian
2. Configurar rede
3. Instalar Java
4. Instalar Tomcat
5. Configurar acesso

---
## Instalar Debian

Durante a instalação:

- Escolha Graphic Install
- Domínio → pode deixar em branco (configura depois)
- Defina senha do root

---
Particionamento

- Escolher:
Assistido - usar disco inteiro com LVM

- Depois:

/home, /var e /tmp separados

---
Seleção de software

Marcar apenas:

- Servidor SSH
- Utilitários padrão

Finalização

- Finalize a instalação
- Faça login como:

```bash
root
```

---
# Configurar Rede
Configurar IP fixo e DNS


Depois de configurar:

Testes

```bash
ping google.com
```
- Testa internet (DNS funcionando)

```bash
ip a
```
- Verifica o IP configurado
---
Teste também de outro computador:

```bash
ping IP_DO_SERVIDOR
```
---
# Instalar Java

```bash
apt install default-jdk
```

## Verificar

```bash
java -version
javac -version
```

---

# Instalar Apache Tomcat

```bash
apt install tomcat11 tomcat11-admin tomcat11-examples tomcat11-docs
```

## Verificar serviço

```bash
systemctl status tomcat11
```

---

# Acessar no navegador
Digite:

```bash
http://IP_DO_SERVIDOR:8080
```

Exemplo:

```bash
http://10.26.44.222:8080
```
- Se aparecer a página,o Tomcat está funcionando.
---

# Criar usuário administrador
- Aqui tem o Acessar diretorio
- Fazer Backup
- Editar Arquivo

```bash
cd /etc/tomcat11
cp tomcat-users.xml tomcat-users.xml.bkp
nano tomcat-users.xml
```

Adicionar usuário:
Delete o <-- inicio e coloque ele da seguinte maneira:

```xml
<--
<user username="admin" password="SUA_SENHA" roles="manager-gui,admin-gui"/>
```

---
### Salvar

`Ctrl + O`

`Enter`

`Ctrl + X` 

# Reiniciar serviço

```bash
systemctl restart tomcat11
```

---
Acessar painel adiministrativo
# Acessar painel administrativo

1. Abra no navegador:

```bash
http://IP_DO_SERVIDOR:8080
```

2. Clique em:

`Manager App`

3. Faça login com:
- Usuário: admin
- Senha: Definida anteriormente
---
# Instalar MySQL (Oracle)
O **MySQL** é um banco de dados usado para armazenar informações da aplicação.

---

> **Analogia** Se o Tomcat é o “motor” da aplicação, o banco de dados é o arquivo onde tudo é guardado (usuários, dados, registros, etc).

---
---
# Instalar dependência (chaves)

```bash
apt install gnupg
```
- Serve para validar pacotes com segurança (assinatura digital).

---
# Baixar repositório oficial MySQL
1. Acesse:

https://mysql.com/

2. Vá em:

`Downloads` → `MySQL Community Edition` → `MySQL APT Repository`

3. Copie o link do downlosd
---
# Baixar no Debian

```bash
wget LINK_COPIADO
```
---
Exemplo:
```bash
wget https://dev.mysql.com/get/mysql-apt-config_0.8.xx.deb
```
---
# Instalar pacote

```bash
dpkg -i mysql-apt-config*.deb
```
- Use TAB e ENTER para confimar as opições padrão
---
# Atualizar repositórios

```bash
apt update
```

---

# Instalar MySQL

```bash
apt install mysql-server
```
- Durante a instalação:
Defina a senha do usuário root do banco
---

# Verificar instalação
```bash
mysql -V
```
---
# Usando MySQL (Exmplo Prático)
- Acessar o banco

```bash
mysql -u root -p
```
Digite a senha configurada.

---
- Limpar tela

`Ctrl + L`

---
# Ver bancos existentes

```sql
SHOW DATABASES;
```

# Criar banco de dados

```sql
CREATE DATABASE agenda;
```
- De exemplo foi criado com o nome "agenda"
---
## Usar banco

```sql
USE agenda;
```
## Ver tabela

```sql
SHOW TABLES;
```

---

# Criar tabela

```sql
CREATE TABLE contatos (
  idcon INT PRIMARY KEY AUTO_INCREMENT,
  nome VARCHAR(30) NOT NULL,
  fone VARCHAR(15) NOT NULL,
  email VARCHAR(30)
);
```
## Descrever tabela

```sql
DESCRIBE contatos;
```
---
Sair do MySQL

`Ctrl + D`

---
# Deploy de Aplicação Java (.WAR)
O que é um arquivo WAR?

- É um pacote de aplicação Java
- Contém tudo que o sistema precisa para rodar
---
> ### Analogia
>
> Um arquivo `.war` é como um arquivo compactado (`.zip`) com um sistema pronto dentro.

---

# Implantar aplicação no Tomcat

Abra o navegador:

## Acessar painel

```bash
http://IP_DO_SERVIDOR:8080
```

Clique em:

```bash
Manager App
```
Faça login com usúario admin

---

# Fazer upload do WAR

Na seção:

```bash
WAR file to deploy
```

Selecione o arquivo `.war` e clique em:

```bash
Deploy
```

---

# Integração Tomcat + MySQL

Tomcat → executa aplicação

MySQL → armazena dados

Eles trabalham juntos o tempo todo.

---

# Continuação Tomcat + MySQL

## Criar usuário administrador

```sql
CREATE USER 'dba'@'%' IDENTIFIED BY '123@senac';
```

## Dar permissões

```sql
GRANT ALL PRIVILEGES ON *.* TO 'dba'@'%';
FLUSH PRIVILEGES;
```

---

# MySQL Workbench

## Criar conexão

Preencha:

- Nome da conexão
- Host → IP do servidor
- Usuário → dba

---

# Exemplos de comandos

```sql
SHOW DATABASES;
USE agenda;
SELECT * FROM contatos;
```

---

# Backup de Banco de Dados

## Exportar

Administration → Data Export

Escolha:

```bash
Dump Structure and Data
```

Clique em:

```bash
Start Export
```

---

# Restaurar Backup

## Criar banco

```sql
CREATE DATABASE agenda;
```

Depois:

Administration → Data Import/Restore

Clique em:

```bash
Start Import
```

---

# Segurança

Em produção, prefira limitar IP:

```sql
'dba'@'192.168.0.%'
```

---

# Conclusão Final

Agora você possui:

- Debian
- Apache
- PHP
- MariaDB/MySQL
- WordPress
- Tomcat
- Deploy Java (.WAR)
- Backup e Restore

---

# Resumo Geral

- Linux → sistema operacional
- Apache → servidor web
- PHP → processamento
- MariaDB/MySQL → banco de dados
- WordPress → CMS
- Tomcat → aplicações Java
- WAR → aplicação pronta

Isso é a base da maioria dos servidores profissionais usados atualmente.