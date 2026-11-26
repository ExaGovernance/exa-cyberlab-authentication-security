# EXA CyberLab — Auditoria de segurança de autenticação

Projeto prático de cibersegurança para o desafio DIO.me sobre Kali Linux, Medusa e segurança de autenticação.

**Data dos experimentos:** 26/11/2026  
**Escopo:** ambiente próprio, virtualizado e isolado, com contas de laboratório.  
**Status:** experimentos da versão adaptada concluídos; publicação e submissão pendentes.

## 1. Objetivo e escopo

Demonstrar a utilização de ferramentas de segurança para reconhecer serviços, validar autenticações aceitas e rejeitadas, correlacionar evidências e recomendar medidas de prevenção contra ataques de adivinhação de senhas.

O enunciado da DIO permite adaptação dos cenários. Este projeto realizou testes individuais de credenciais conhecidas em FTP (Medusa), DVWA (navegador) e SMB (smbclient). Uma wordlist reduzida de cinco valores fictícios foi preparada, mas não há evidência de sua execução automatizada. Não foram executados força bruta automatizada, password spraying, enumeração de contas SMB ou credential stuffing. A listagem de compartilhamentos SMB não equivale à enumeração de usuários.

## 2. Ambiente de laboratório

| Componente | Configuração |
|---|---|
| Host | CachyOS Linux, QEMU/KVM, libvirt e Virt-Manager |
| Estação de análise | Kali Linux — 192.168.100.10 |
| Alvo autorizado | Metasploitable 2 — 192.168.100.20 |
| Rede | EXA-CYBERLAB — 192.168.100.0/24, bridge virbr-exa |
| Segmentação | Rede virtual sem encaminhamento externo configurado, sem gateway IPv4 padrão nas VMs |
| Proteção | nftables e UFW; serviço EXA Guard carregado após reinicialização |
| Recuperação | Snapshots externos QCOW2 clean-baseline-v1 e cópias de XML/NVRAM |

```mermaid
flowchart TD
    H[Host CachyOS / QEMU-KVM] --- B[Bridge isolada virbr-exa]
    B --- K[Kali Linux .10]
    B --- M[Metasploitable 2 .20]
    H --- F[EXA Guard: nftables e UFW]
```

A comunicação entre as VMs foi validada em ambos os sentidos, sem perda de pacotes ICMP. As tentativas de ping ao host não receberam resposta; os testes externos anteriores não encontraram rotas utilizáveis. Esses testes não demonstram isolamento absoluto. A restauração dos snapshots não foi testada e não há backup em armazenamento físico independente confirmado.

### Ferramentas

- Nmap 7.991: reconhecimento de serviços.
- Medusa 2.3, módulo FTP 2.1: testes individuais de autenticação.
- Firefox: testes manuais do módulo Brute Force no DVWA.
- smbclient: testes de autenticação e listagem de compartilhamentos.
- SSH e logs do servidor: coleta de evidências.

Wireshark 4.6.9, Burp Suite e Enum4linux estavam instalados, mas não foram utilizados para produzir os resultados deste projeto.

## 3. Reconhecimento de serviços

A varredura Nmap foi limitada ao endereço autorizado e às quatro portas relacionadas ao desafio. O host respondeu e as quatro portas estavam abertas.

| Porta TCP | Serviço | Identificação |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 80 | HTTP | Apache httpd 2.2.8 (Ubuntu), DAV/2 |
| 139 | NetBIOS/SMB | Samba 3.x–4.x |
| 445 | SMB | Samba 3.x–4.x |

Tempo de varredura: 11,31 segundos; latência indicada: 0,00045 s. Versões detectadas não comprovam, isoladamente, uma vulnerabilidade explorável.

![Reconhecimento Nmap](images/01-nmap.png)

[Evidência textual do reconhecimento](evidences/nmap/01-service-discovery.txt).

## 4. Cenário FTP — Medusa

Foi criada a conta local `labftp`, sem concessão de privilégios administrativos no exercício. A configuração do vsftpd apresentava `anonymous_enable=YES`, `local_enable=YES`, `write_enable=YES` e `xferlog_enable=YES`.

Foram realizados um controle positivo inicial e dois testes individuais subsequentes (uma senha incorreta e uma correta). O Medusa reportou `ACCOUNT FOUND` e `SUCCESS` para a credencial válida. Os logs do servidor registraram:

| Hora local do servidor | Evento | Origem |
|---|---|---|
| 10:22:04 | OK LOGIN | 192.168.100.10 |
| 10:26:24 | FAIL LOGIN | 192.168.100.10 |
| 10:26:48 | OK LOGIN | 192.168.100.10 |

A autenticação aceitou a senha fictícia previamente definida e rejeitou a incorreta. O experimento não avaliou limites de tentativas, bloqueio de contas ou resistência a ataques em escala.

Evidências: [saída Medusa](evidences/medusa/01-ftp-validation.txt) · [logs do servidor](evidences/medusa/01-ftp-server-logs.txt).

## 5. Cenário Web — DVWA

Foram realizados dois testes manuais na página **Vulnerability: Brute Force**, com nível de segurança **High**. A senha incorreta foi rejeitada e a credencial padrão de laboratório foi aceita.

**Teste negativo:** mensagem `Username and/or password incorrect.`

![DVWA — rejeição](images/02-dvwa-failure.png)

**Teste positivo:** mensagem `Welcome to the password protected area admin`.

![DVWA — sucesso](images/03-dvwa-success.png)

O Apache registrou as requisições GET com parâmetros de autenticação na URL. As duas requisições retornaram HTTP 200; portanto, o código de status isolado não distingue sucesso de falha. O resultado foi confirmado pelas capturas de tela. Os valores de senha foram removidos da evidência textual, inclusive do Referer.

[Evidência HTTP sanitizada](evidences/dvwa/01-web-authentication.txt).

## 6. Cenário SMB — smbclient

Foi criada a conta Linux `labsmb` e cadastrada uma senha fictícia no Samba. Foram feitos dois testes individuais de autenticação com o cliente SMB, restritos ao servidor autorizado.

| Teste | Resultado |
|---|---|
| Credencial incorreta | `NT_STATUS_LOGON_FAILURE` |
| Credencial correta | Listagem de compartilhamentos, incluindo `labsmb` |

O servidor se identificou como Samba 3.0.20-Debian. A saída indicou reconexão com SMB1 para listagem do grupo de trabalho. A exceção de compatibilidade com o protocolo antigo foi limitada ao cliente usado no experimento, sem alteração da configuração global. A listagem demonstra o acesso obtido nas condições testadas, mas não comprova permissão de leitura/escrita em todos os compartilhamentos.

Evidências: [falha](evidences/smb/01-auth-failure.txt) · [sucesso](evidences/smb/02-auth-success.txt).

## 7. Resultados e recomendações

| Achado | Evidência / condição | Recomendação |
|---|---|---|
| FTP-01 — Credencial fraca | Conta experimental aceita pelo Medusa | Senhas únicas e fortes, revisão de contas e limitação de tentativas |
| FTP-02 — Acesso anônimo configurado | anonymous_enable=YES | Desabilitar quando não houver necessidade de negócio; revisar permissões |
| FTP-03 — FTP convencional | Serviço FTP e teste no modo normal; não houve captura de pacotes | Migrar para SFTP ou FTPS corretamente configurado |
| WEB-01 — HTTP sem TLS | URL HTTP e aviso do navegador | HTTPS e proteção de sessão |
| WEB-02 — Senhas na URL e logs | Requisições GET e Referer registrados | POST sobre HTTPS; impedir registro de credenciais; tratar e restringir logs |
| WEB-03 — Credencial padrão aceita | Teste positivo no DVWA High | Remover credenciais padrão; MFA quando aplicável; limitação de tentativas |
| SMB-01 — Software e protocolo legados | Samba 3.0.20-Debian e SMB1 na listagem | Atualizar servidor, desabilitar SMBv1, restringir acesso e revisar compartilhamentos |
| LOG-01 — Correlação temporal | Relógios locais com diferença de cerca de duas horas; Apache usa -0500 | Padronizar timestamps em UTC ou registrar offsets e sincronizar relógios |

As contramedidas são recomendações, não mudanças executadas ou validadas neste projeto. Não foi atribuída pontuação CVSS nem comprovada exploração de CVEs.

## 8. Conceitos de ataques à autenticação

- **Força bruta:** experimentação de combinações de senhas para adivinhar uma credencial.
- **Ataque de dicionário:** utiliza uma lista de senhas candidatas.
- **Password spraying:** testa uma mesma senha em diferentes contas.
- **Credential stuffing:** reutiliza pares de credenciais obtidos de outras fontes, frequentemente vazamentos.

A proteção envolve políticas de credenciais, MFA quando aplicável, limitação de tentativas, monitoramento de eventos, atualização de sistemas e controle de exposição. Neste laboratório, os conceitos foram estudados e os testes individuais permitiram observar respostas positivas e negativas, sem automação desses ataques.

## 9. Referenciais de estudo

- MITRE ATT&CK — [T1110: Brute Force](https://attack.mitre.org/techniques/T1110/).
- OWASP — [Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html).
- CIS Controls — controles 4 (configuração segura), 5 (gestão de contas), 6 (controle de acesso), 8 (logs de auditoria) e 11 (recuperação de dados).
- [Manual do Nmap](https://nmap.org/book/man.html) e [Medusa no Kali Linux](https://www.kali.org/tools/medusa/).

Referenciais indicados para aprofundamento, sem alegação de certificação ou conformidade formal.

## 10. Evidências, limitações e ética

Os arquivos TXT deste repositório são transcrições ou excertos das saídas compartilhadas durante o laboratório, não exportações binárias originais. Foram removidos valores de senha e informações desnecessárias à publicação. As capturas são imagens reais do exercício; a captura do Nmap foi recortada para minimizar exposição de dados pessoais. Os originais permanecem no laboratório ou no histórico da atividade.

A pasta `wordlists/` documenta a preparação de uma lista sintética, com valores omitidos na versão pública. Não há credenciais reais, tokens ou dumps de dados de terceiros. Os IPs privados são exclusivos do escopo didático descrito.

Este trabalho é destinado exclusivamente à educação e à auditoria autorizada. Os testes não devem ser reproduzidos em sistemas de terceiros sem permissão expressa.

## 11. Conclusão

O projeto demonstrou reconhecimento de serviços, autenticação controlada em três protocolos/interfaces, coleta de evidências e análise de contramedidas. O principal aprendizado foi distinguir exposição de serviços, fragilidades de configuração, evidências de autenticação e riscos potenciais, evitando atribuir resultados a testes que não foram executados.
