# diome
Brutal Force - dio.me
# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Esse repositório reúne o que eu aprendi no módulo sobre ataques de força bruta, protocolos de autenticação e uso do Medusa no Kali Linux, dentro do desafio de projeto da DIO.

Importante deixar claro: tudo aqui foi feito (ou pensado para ser feito) em ambiente de laboratório, com VMs isoladas em rede host-only (Kali Linux atacando uma Metasploitable 2 / DVWA). Testar força bruta contra sistema de terceiro sem autorização é crime, então o objetivo aqui é só entender como esses ataques funcionam para saber como se defender deles.

## Protocolos de autenticação e brute force

A ideia por trás de um ataque de força bruta é simples: testar várias combinações de usuário e senha contra um serviço até acertar uma que funcione. O que muda de um ataque para outro é a estratégia usada para gerar essas combinações.

Os principais que vi foram:

- **Ataque de dicionário** — usa uma lista pronta de senhas (as famosas wordlists, tipo rockyou.txt) e vai testando uma por uma.
- **Força bruta pura (permutação)** — em vez de usar uma lista, gera todas as combinações possíveis de caracteres dentro de um tamanho e conjunto definidos. É o jeito mais garantido, mas também o mais lento — para senhas um pouco mais longas, pode levar um tempo inviável.
- **Ataque híbrido** — mistura as duas ideias acima para ser mais eficiente que a força bruta pura sem depender só do que já está na wordlist. Dentro dele tem duas variações:
  - *Mangling rules*: pega palavras do dicionário e aplica transformações comuns que as pessoas fazem nas próprias senhas, tipo trocar "a" por "4", colocar maiúscula na primeira letra, adicionar "123" ou "!" no final.
  - *Junção de listas*: combina palavras de wordlists diferentes entre si para criar novas candidatas.

Teve também a diferença entre duas técnicas que às vezes são confundidas:

- **Password spraying**: ao invés de testar várias senhas num único usuário (o que dispara bloqueio de conta rápido), testa uma senha só (ou poucas) contra vários usuários diferentes. Como cada conta recebe só uma tentativa, dá pra passar despercebido por políticas de bloqueio.
- **Credential stuffing**: usa pares de login e senha que já vazaram em outros sites, apostando que a pessoa reusou a mesma senha em vários lugares — o que, na prática, acontece bastante.

## Kali Linux

É a distribuição Linux (baseada em Debian) voltada pra pentest e auditoria de segurança, mantida pela Offensive Security. Já vem com um monte de ferramenta organizada por categoria — coleta de informação, análise de vulnerabilidade, ataques a senha, exploração, engenharia reversa e por aí vai. O Medusa fica dentro da categoria de ataques a senha.

## Medusa

O Medusa é a ferramenta que a gente usa pra fazer esse tipo de teste de força bruta de forma automatizada. Ele é parecido com o Hydra, funciona por módulos (cada módulo cobre um serviço diferente — FTP, SSH, SMB, HTTP, MySQL, etc.) e consegue rodar várias tentativas em paralelo usando threads, o que acelera bastante o processo.

Documentação oficial: http://foofus.net/jmk/medusa/medusa.html

A sintaxe básica dele é:

```
medusa -h <alvo> -u <usuário> -P <wordlist> -M <módulo>
```

Alguns parâmetros que usei:

- `-h` → IP ou host do alvo
- `-u` / `-U` → usuário único ou arquivo com lista de usuários
- `-p` / `-P` → senha única ou arquivo com lista de senhas
- `-M` → módulo (serviço) que vai ser atacado
- `-t` → quantidade de threads rodando em paralelo
- `-f` → para o ataque assim que achar uma credencial que funcione

## O que testei no laboratório

Montei duas VMs no VirtualBox em rede interna (host-only), uma com Kali Linux fazendo o papel de atacante e outra com Metasploitable 2 / DVWA como alvo vulnerável.

Força bruta em FTP:

```
medusa -h 192.168.56.102 -u msfadmin -P /usr/share/wordlists/rockyou.txt -M ftp -t 4
```

Password spraying em SMB: primeiro enumerei os usuários do serviço (dá pra usar `enum4linux` ou o script `smb-enum-users` do Nmap), e depois testei uma senha comum contra todos eles:

```
medusa -h 192.168.56.102 -U usuarios.txt -p 'Senha123!' -M smbnt -t 4
```

No caso do DVWA, o módulo `http` do Medusa permite mapear os campos do formulário de login e automatizar as tentativas direto na aplicação web, de um jeito parecido com o que o Hydra ou o Burp Intruder fazem.

## Como se proteger disso

Pelo que vi, as medidas que realmente ajudam contra esse tipo de ataque são:

- Bloquear a conta depois de um número de tentativas erradas
- Colocar CAPTCHA em formulário de login exposto
- Usar autenticação multifator
- Monitorar e gerar alerta quando tiver pico de tentativas de login
- Política de senha forte, e idealmente checar contra bases de senhas vazadas
- Rate limiting por IP e por usuário
- Não reusar a mesma senha em serviços diferentes (isso é o que o credential stuffing explora)

## Referências

- Medusa: http://www.foofus.net/jmk/medusa/medusa.html
- Nmap: https://nmap.org/book/
- Kali Linux: https://www.kali.org/
- DVWA: http://www.dvwa.co.uk/

## Conclusão

Esse módulo ajudou a entender na prática como um ataque de força bruta explora falha de autenticação e como as variações dele (dicionário, força bruta pura, híbrido, spraying, stuffing) mudam dependendo do que o atacante já sabe sobre o alvo. E principalmente: como ferramentas tipo Medusa são usadas por quem trabalha com segurança pra testar e fortalecer sistemas, sempre dentro de ambiente controlado e autorizado.
