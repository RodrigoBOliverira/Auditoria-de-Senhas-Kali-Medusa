
# Auditoria de Senhas com Kali Linux e Medusa

## Sobre o projeto

Este projeto apresenta uma atividade prática de auditoria de segurança, utilizando ferramentas de análise de vulnerabilidades e testes controlados de autenticação em um ambiente virtual isolado.

O objetivo é compreender os riscos relacionados a senhas fracas, credenciais padrão e configurações inadequadas de serviços de rede.

## Objetivos

- Conhecer a ferramenta Medusa.
- Realizar uma auditoria controlada de autenticação FTP.
- Identificar serviços de rede com Nmap.
- Analisar compartilhamentos SMB.
- Conhecer o funcionamento do DVWA.
- Compreender os riscos de credenciais padrão e acessos anônimos.
- Identificar medidas de proteção.

## Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Sistema operacional de auditoria |
| Medusa | Auditoria de autenticação |
| Nmap | Identificação de portas e serviços |
| Metasploitable 2 | Máquina virtual vulnerável |
| DVWA | Aplicação web vulnerável |
| Oracle VirtualBox | Virtualização do laboratório |

## Ambiente de laboratório

O ambiente foi configurado no Oracle VirtualBox, utilizando uma rede Host-Only para manter a comunicação restrita ao laboratório.

| Máquina | Endereço IP |
|---|---|
| Kali Linux | 192.168.56.102 |
| Metasploitable 2 | 192.168.56.101 |

## 1. Reconhecimento com Nmap

Foi realizada uma análise das portas e serviços disponíveis no Metasploitable 2.

Comando utilizado:

```bash
nmap -p 21,139,445 -sV 192.168.56.101
```

Serviços identificados:

- FTP: porta 21.
- SMB/NetBIOS: portas 139 e 445.

Também foi identificado o servidor Apache na porta 80.

## 2. Auditoria FTP com Medusa

Foi utilizada a ferramenta Medusa para verificar a segurança da autenticação FTP.

Usuário utilizado: `msfadmin`

Lista de senhas de laboratório:

- senha-incorreta
- 123456
- msfadmin

Resultado:

**ACCOUNT FOUND**

A ferramenta identificou uma combinação válida de usuário e senha:

- Serviço: FTP
- IP: 192.168.56.101
- Usuário: msfadmin
- Senha: msfadmin

O resultado demonstra o risco associado à utilização de credenciais padrão.

## 3. Enumeração SMB

Foi realizada uma análise dos serviços SMB utilizando o Nmap e o cliente SMB.

Comando utilizado:

```bash
smbclient -L //192.168.56.101 -N
```

Foi identificado que o servidor permitia enumeração anônima dos compartilhamentos.

Compartilhamentos encontrados:

- print$
- tmp
- opt
- IPC$
- admin$

Também foi possível acessar o compartilhamento `tmp` sem autenticação e listar seu conteúdo.

Esse comportamento representa um risco de exposição de informações e indica a necessidade de revisar as permissões de compartilhamento.

## 4. Testes no DVWA

Foi acessada a aplicação Damn Vulnerable Web Application (DVWA), hospedada no Metasploitable 2.

**Endereço:** http://192.168.56.101/dvwa

Foi utilizado o módulo Brute Force para estudar o comportamento da autenticação.

Foram realizadas verificações manuais nos níveis:

- Low
- High

**Credenciais válidas utilizadas no laboratório:**

- Usuário: admin
- Senha: password

**Registro da configuração:**

| Configuração | Resultado |
|---|---|
| Aplicação | DVWA |
| Servidor | Metasploitable 2 |
| Endereço IP | 192.168.56.101 |
| Acesso web | HTTP – porta 80 |
| Níveis testados | Low e High |
| Login | Acesso realizado |

**Resultado:** autenticação bem-sucedida nos dois níveis.

**Análise:** os testes demonstram que a alteração do nível de segurança não impede o login legítimo. Entretanto, não permitem avaliar a resistência contra tentativas automatizadas de força bruta.

**Observação:** os testes realizados foram autenticações manuais. Não foi concluído um teste automatizado de força bruta no DVWA.

## 5. Principais descobertas

Durante a atividade foram observados:

1. Uso de credenciais padrão no serviço FTP.
2. Possibilidade de enumeração anônima SMB.
3. Acesso anônimo ao compartilhamento `tmp`.
4. Aplicação web DVWA acessível na rede do laboratório.
5. Necessidade de compreender e avaliar os diferentes níveis de segurança de uma aplicação.

## 6. Medidas de proteção recomendadas

- Substituir senhas padrão por senhas fortes e exclusivas.
- Desabilitar contas e acessos desnecessários.
- Restringir o acesso anônimo aos compartilhamentos SMB.
- Aplicar permissões adequadas aos diretórios compartilhados.
- Utilizar protocolos seguros de transferência de arquivos.
- Implementar autenticação multifator quando disponível.
- Monitorar logs de autenticação.
- Implementar limitação de tentativas de login.
- Manter sistemas e serviços atualizados.

## 7. Conclusão

A atividade permitiu compreender, na prática, como ferramentas de auditoria podem identificar problemas de segurança relacionados à autenticação e aos serviços de rede.

O uso do Kali Linux, Medusa, Nmap, Metasploitable 2 e DVWA proporcionou uma experiência prática de reconhecimento, análise e documentação de vulnerabilidades.

Todos os testes foram realizados em um ambiente virtual controlado e isolado.

## Autor

Projeto desenvolvido como atividade prática de estudos em Segurança da Informação.

## Evidências

As capturas de tela dos testes realizados estão disponíveis na pasta [evidencias](evidencias/).

- 01 - Reconhecimento com Nmap.
- 02 - Auditoria FTP com Medusa.
- 03 - Enumeração SMB.
- 04 - Acesso ao compartilhamento SMB.
- 05 - Testes no DVWA.
