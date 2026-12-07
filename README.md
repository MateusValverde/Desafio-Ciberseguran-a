# Auditoria de Senhas com Medusa e Kali Linux

## Sobre o projeto

Neste projeto vou mostrar um pouco do que aprendi sobre segurança da informação, utilizando o Kali Linux e a ferramenta Medusa para estudar como funcionam os ataques de força bruta.

Para fazer os testes, estou utilizando máquinas virtuais no VirtualBox, com o Kali Linux e o Metasploitable 2. Também vamos trabalhar com o DVWA para entender melhor as falhas de segurança em aplicações web.

## O que quero aprender com esse projeto

- Entender como funcionam os ataques de força bruta.
- Aprender a utilizar o Medusa.
- Identificar portas e serviços utilizando o Nmap.
- Fazer testes de autenticação em ambientes vulneráveis.
- Entender os riscos de senhas fracas.
- Conhecer formas de evitar esse tipo de ataque.

## Ferramentas utilizadas

| Ferramenta | Para que serve |
|---|---|
| Kali Linux | Sistema que estou utilizando para os testes. |
| Metasploitable 2 | Máquina vulnerável utilizada no laboratório. |
| VirtualBox | Programa utilizado para rodar as máquinas virtuais. |
| Nmap | Ferramenta para identificar portas e serviços. |
| Medusa | Ferramenta utilizada para testar autenticações. |
| DVWA | Aplicação web utilizada para estudar vulnerabilidades. |

## Configuração do ambiente

Primeiro, configurei duas máquinas virtuais no VirtualBox:

- Kali Linux: utilizado para realizar os testes.
- Metasploitable 2: utilizado como máquina de teste.

As duas máquinas foram configuradas na mesma rede virtual para permitir a comunicação entre elas.

Para verificar se estavam se comunicando, utilizei o comando `ping`, que apresentou respostas com sucesso.

## Reconhecimento com Nmap

Depois de configurar o ambiente, comecei a identificar os serviços disponíveis no Metasploitable 2 utilizando o Nmap.

Comando utilizado:


nmap -sV 192.168.56.101


O comando serve para verificar as portas abertas e tentar identificar as versões dos serviços encontrados.

**Resultado:** Durante a análise, identifiquei que a porta 21 estava aberta no Metasploitable 2. Essa porta é utilizada pelo serviço FTP, responsável pela transferência de arquivos entre computadores.

### Teste específico da porta FTP

Para verificar o serviço FTP, utilizei:



nmap -p 21 -sV 192.168.56.101




## Teste de força bruta com Medusa (FTP)

Depois de identificar que a porta 21 estava aberta, utilizei o Medusa para testar senhas no serviço FTP do Metasploitable 2.

Comando utilizado:

```bash
medusa -h 192.168.56.101 -u msfadmin -P pass.txt -M ftp
```

O Medusa encontrou uma combinação válida de usuário e senha.

Para confirmar o resultado, realizei uma conexão FTP utilizando a credencial encontrada. O acesso foi aceito e retornou a mensagem `230 Login successful`.

**Resultado:** O teste demonstrou como senhas fracas podem facilitar o acesso não autorizado a serviços FTP.

## Testes de autenticação no DVWA

Depois dos testes com FTP, comecei a estudar a autenticação em aplicações web utilizando o DVWA.

Configurei o nível de segurança como Low e acessei a opção Brute Force.

Primeiro, realizei uma tentativa manual com uma senha incorreta. A aplicação retornou a mensagem:

`username and/or password incorrect`

Também utilizei a ferramenta Network do Firefox para observar a comunicação entre o navegador e o servidor. Durante a análise, identifiquei o uso do método GET.

**O que aprendi:** aplicações web precisam de mecanismos para limitar tentativas de login e proteger as informações de autenticação.

### Verificação de proteção contra tentativas repetidas

Realizei três tentativas manuais de login utilizando senhas incorretas diferentes.

Durante os testes, observei que a aplicação permitiu todas as tentativas, sem apresentar bloqueio ou tempo de espera.

**Resultado:** No nível de segurança Low, não identifiquei mecanismos efetivos para limitar tentativas de autenticação.

**Possíveis soluções:**
- Limitar a quantidade de tentativas de login.
- Aplicar bloqueios temporários.
- Implementar autenticação multifator (MFA).
- Monitorar tentativas suspeitas.

## Teste de compartilhamento SMB

Para analisar o serviço SMB, utilizei o Nmap para verificar as portas 139 e 445 do Metasploitable 2. Ambas estavam abertas.

Em seguida, utilizei o smbclient para listar os compartilhamentos disponíveis:

```bash
smbclient -L //192.168.56.101 -N
```

Durante a análise, identifiquei o compartilhamento `tmp` e realizei um teste de acesso sem informar usuário ou senha.

O resultado foi:

`Anonymous login successful`

Depois, utilizei o comando `ls` para visualizar os diretórios disponíveis no compartilhamento.

**Resultado:** Consegui acessar o compartilhamento sem autenticação, demonstrando um risco de segurança relacionado às permissões de acesso SMB.

## Conclusão


Com esse projeto, consegui colocar em prática alguns dos conhecimentos que adquiri sobre segurança da informação.

Durante os testes, utilizei o Nmap para identificar portas e serviços, o Medusa para testar autenticações FTP e o DVWA para estudar vulnerabilidades em aplicações web.

Também analisei o serviço SMB e consegui identificar um compartilhamento que permitia acesso anônimo.

Com isso, entendi melhor os riscos relacionados a senhas fracas, tentativas repetidas de login e permissões inadequadas de acesso.

Além de aprender a utilizar essas ferramentas, consegui compreender a importância de configurar corretamente os serviços para evitar acessos não autorizados.

Com esse projeto, quero colocar em prática o que aprendi nas aulas e entender melhor como funcionam os ataques relacionados a senhas.

Também quero aprender como identificar essas falhas e o que pode ser feito para evitar que pessoas não autorizadas consigam acessar sistemas.
