# Auditoria de Segurança: Testes de Autenticação com Medusa

> **Projeto educacional — laboratório controlado.**  
> Auditoria realizada em ambiente virtual isolado, utilizando Arch Linux, Medusa, Nmap, Metasploitable 2 e DVWA.

## 1. Objetivo

Demonstrar como credenciais fracas, configurações inseguras e serviços vulneráveis podem comprometer a segurança de sistemas.

O projeto aborda reconhecimento de serviços, enumeração de usuários e compartilhamentos, testes de autenticação com Medusa e análise de uma aplicação web vulnerável.

## 2. Ambiente utilizado

| Componente | Configuração |
|---|---|
| Sistema de auditoria | Arch Linux |
| Ferramenta de força bruta | Medusa 2.3 |
| Reconhecimento | Nmap 7.993 |
| Virtualização | Oracle VirtualBox 7.2.24 |
| Máquina vulnerável | Metasploitable 2 |
| Aplicação web | DVWA 1.0.7 |
| Rede | Host-only |
| IP do alvo | 192.168.56.102 |

A rede Host-only foi utilizada para manter os testes restritos ao laboratório, sem expor os serviços vulneráveis à rede externa.

## 3. Preparação e reconhecimento

Foram instaladas e verificadas as ferramentas Nmap e Medusa no Arch Linux.

A conectividade com a máquina Metasploitable 2 foi validada por meio de testes de comunicação entre as máquinas virtuais.

O reconhecimento de portas e serviços foi realizado com:

```bash
nmap -sV -p- -T3 192.168.56.102
```

O resultado identificou diversos serviços disponíveis, incluindo FTP, SSH, HTTP, SMB, MySQL e outros.

Entre os serviços identificados, destacaram-se:

- FTP: vsftpd 2.3.4.
- HTTP: Apache 2.2.8.
- SMB: Samba 3.0.20.
- FTP adicional: ProFTPD 1.3.1.

## 4. Enumeração e teste FTP

Inicialmente, foi realizada uma verificação de acesso anônimo ao FTP:

```bash
nmap -sV --script ftp-anon -p 21,2121 192.168.56.102
```

O resultado confirmou que o serviço FTP na porta 21 permitia autenticação anônima.

Em seguida, o acesso foi validado manualmente utilizando o cliente FTP. O modo passivo permitiu concluir a listagem do diretório.

### Teste com Medusa

Foi utilizada uma wordlist de usuários e outra de senhas, contendo dados fictícios e a credencial padrão do laboratório.

```bash
medusa -h 192.168.56.102 -U wordlists/usuarios-lab.txt -P wordlists/senhas-lab.txt -M ftp -n 21 -t 2 -f
```

**Resultado:** autenticação bem-sucedida.

Credencial encontrada:

- Usuário: `msfadmin`
- Senha: `msfadmin`

O resultado demonstrou o risco associado à utilização de credenciais padrão e previsíveis.

## 5. Enumeração e teste SMB

Foi realizada a enumeração dos serviços SMB nas portas 139 e 445:

```bash
nmap -p 139,445 --script smb-os-discovery,smb-enum-shares,smb-enum-users 192.168.56.102
```

Foram identificados:

- Samba 3.0.20-Debian.
- Compartilhamento `tmp` com acesso anônimo de leitura e escrita.
- Compartilhamento `IPC$` com acesso anônimo de leitura e escrita.
- Outros compartilhamentos, incluindo `ADMIN$` e `print$`.

### Teste com Medusa

O módulo SMBNT foi utilizado para verificar as combinações das wordlists:

```bash
medusa -h 192.168.56.102 -U wordlists/usuarios-lab.txt -P wordlists/senhas-lab.txt -M smbnt -t 2 -f
```

**Resultado:** autenticação bem-sucedida.

Credencial encontrada:

- Usuário: `msfadmin`
- Senha: `msfadmin`

O Medusa também informou:

`SUCCESS (ADMIN$ - Access Allowed)`

Esse resultado confirmou que a credencial encontrada permitiu acesso ao compartilhamento administrativo `ADMIN$`.

## 6. Análise da aplicação web DVWA

Foi identificada uma instalação do DVWA no endereço:

`http://192.168.56.102/dvwa/`

A aplicação foi acessada com sucesso utilizando as credenciais padrão:

- Usuário: `admin`
- Senha: `password`

Informações observadas:

- Aplicação: DVWA 1.0.7.
- Servidor: Apache 2.2.8.
- PHP: 5.2.4.
- Nível de segurança: High.
- PHPIDS: Disabled.

O formulário de autenticação foi analisado e apresentou os campos `username` e `password`, com envio por POST para `login.php`.

O módulo HTTP disponível no Medusa foi consultado. Entretanto, suas opções não demonstraram suporte direto ao preenchimento dos campos específicos desse formulário.

Por esse motivo, não foi realizado um teste automatizado de força bruta contra o formulário DVWA. Essa limitação foi registrada para evitar apresentar como executado um teste que não foi realizado.

## 7. Wordlists utilizadas

Foram utilizadas duas listas de laboratório:

- `wordlists/usuarios-lab.txt`
- `wordlists/senhas-lab.txt`

As listas continham usuários e senhas fictícias, incluindo a credencial padrão `msfadmin`, utilizada para validar os testes no ambiente Metasploitable 2.

Os testes FTP e SMB utilizaram combinações das duas listas, caracterizando testes de força bruta baseados em dicionário.

## 8. Evidências

As capturas de tela dos procedimentos realizados estão armazenadas na pasta `images/`.

| Arquivo | Evidência |
|---|---|
| 01-ferramentas-instaladas.png | Ferramentas instaladas |
| 02-rede-host-only.png | Configuração da rede isolada |
| 03-metasploitable-ip.png | Endereço IP do alvo |
| 04-conectividade.png | Teste de conectividade |
| 05-reconhecimento-nmap.png | Reconhecimento de serviços |
| 06-enumeracao-ftp.png | Enumeração FTP |
| 07-ftp-anonimo.png | Acesso anônimo FTP |
| 08-medusa-ftp.png | Credencial encontrada no FTP |
| 09-enumeracao-smb.png | Enumeração SMB |
| 10-medusa-smb.png | Credencial e acesso administrativo SMB |
| 11-dvwa-acesso.png | Acesso autenticado ao DVWA |

## 9. Riscos identificados e recomendações

| Risco identificado | Recomendação |
|---|---|
| Credenciais padrão e previsíveis | Alterar credenciais padrão e utilizar senhas fortes e exclusivas |
| FTP com acesso anônimo | Desabilitar acesso anônimo quando não for necessário |
| FTP sem criptografia | Preferir SFTP ou FTPS |
| SMB com compartilhamentos acessíveis anonimamente | Restringir permissões e exigir autenticação |
| Acesso administrativo SMB | Aplicar menor privilégio e restringir compartilhamentos administrativos |
| Serviços antigos | Atualizar sistemas e remover serviços desnecessários |
| Tentativas repetidas de autenticação | Implementar limitação de tentativas e bloqueios temporários |
| Falta de monitoramento | Registrar e monitorar eventos de autenticação |
| Contas sem proteção adicional | Implementar MFA sempre que possível |

Também é recomendável segmentar a rede, aplicar regras de firewall e manter os serviços expostos apenas aos equipamentos que realmente necessitam deles.

## 10. Conclusão

A auditoria demonstrou, na prática, como credenciais padrão podem comprometer serviços de rede.

Os testes realizados com o Medusa identificaram autenticação válida tanto no FTP quanto no SMB, utilizando a combinação `msfadmin/msfadmin`. Na análise SMB, também foi confirmado acesso ao compartilhamento administrativo `ADMIN$`.

A enumeração identificou permissões anônimas em compartilhamentos SMB e acesso anônimo ao FTP. A análise do DVWA permitiu verificar uma aplicação web vulnerável e compreender as limitações do módulo HTTP do Medusa para formulários de autenticação.

O projeto reforça a importância de credenciais fortes, controle de acesso, atualização de serviços, monitoramento e segmentação de rede.

Todos os procedimentos foram realizados em ambiente virtual próprio e isolado, com finalidade exclusivamente educacional.

## 11. Referências

- Medusa: http://www.foofus.net/jmk/medusa/medusa.html
- DVWA: https://github.com/digininja/DVWA
- Nmap: https://nmap.org/book/man.html
- VirtualBox: https://www.virtualbox.org/manual/
- Arch Linux: https://archlinux.org/
