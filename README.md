# Laboratório de Cibersegurança — Auditoria de Autenticação com Kali Linux e Medusa

**Autor:** Nicolas Lourenço  
**Formação:** Santander — Cibersegurança do Zero à Prática (DIO)  
**Data:** 19/12/2026 (com evidências recuperadas de 14/12/2026)

## 1. Objetivo

O objetivo deste projeto é compreender os riscos relacionados à autenticação em serviços FTP, aplicações web e SMB, utilizando ferramentas de segurança em um laboratório controlado. A proposta combina reconhecimento de serviços, estudo de força bruta e password spraying, análise de políticas de senhas, documentação de evidências e recomendações defensivas.

A atividade foi adaptada conforme a flexibilidade prevista no enunciado da DIO. Os resultados abaixo distinguem os testes efetivamente documentados dos cenários estudados.

## 2. Ambiente de laboratório

Utilizei duas máquinas virtuais no Oracle VirtualBox, conectadas à rede Host-only 192.168.56.0/24, destinada à comunicação local.

| Equipamento | Endereço IPv4 | Finalidade |
|---|---|---|
| Host Windows | 192.168.56.1 | Hospedagem das VMs |
| Kali Linux 2026.3 | 192.168.56.102 | Estação de auditoria |
| Metasploitable 2 | 192.168.56.101 | Ambiente propositalmente vulnerável |

```mermaid
flowchart TD
    A["Host Windows — VirtualBox"] --> B["Rede Host-only 192.168.56.0/24"]
    B --> C["Kali Linux — 192.168.56.102"]
    B --> D["Metasploitable 2 — 192.168.56.101"]
    D --> E["FTP 21/TCP"]
    D --> F["HTTP/DVWA 80/TCP"]
    D --> G["SMB 139 e 445/TCP"]
```

Ferramentas: Nmap 7.99, Medusa 2.3, Enum4linux e DVWA 1.0.7. O LocalSend foi utilizado para transferir capturas entre computadores do laboratório.

## 3. Validação da conectividade

No Kali Linux, consultei o endereço IP e realizei um teste ICMP com a VM Metasploitable:

```bash
ip -br addr
ping -c 4 192.168.56.101
```

No Metasploitable, utilizei `ifconfig`.

Resultado: quatro pacotes enviados e recebidos, 0% de perda e latência média de 1,143 ms.

![Conectividade do Kali](images/01.png)
![Endereçamento do Metasploitable](images/02.png)

## 4. Reconhecimento de serviços

```bash
nmap -sV -p 21,80,139,445 192.168.56.101
```

| Porta | Estado | Identificação do Nmap |
|---|---|---|
| 21/TCP | Aberta | FTP — vsftpd 2.3.4 |
| 80/TCP | Aberta | HTTP — Apache httpd 2.2.8 |
| 139/TCP | Aberta | NetBIOS/Samba 3.x–4.x |
| 445/TCP | Aberta | SMB/Samba 3.x–4.x |

Os resultados identificam serviços acessíveis, não demonstram por si só a existência de uma vulnerabilidade explorável.

![Reconhecimento](images/03.png)

## 5. Medusa e listas de laboratório

Validei a versão instalada e a disponibilidade dos módulos:

```bash
medusa -V
medusa -d
which enum4linux
```

A instalação apresentou os módulos FTP, HTTP, web-form e SMB. Recuperei arquivos de exercícios anteriores, mantendo os originais e organizando cópias em uma pasta de trabalho.

| Arquivo | Linhas contabilizadas |
|---|---:|
| pass.txt | 4 |
| users.txt | 4 |
| smb_user.txt | 3 |

A contagem foi realizada com `wc -l`. Esses arquivos foram mantidos localmente; não é necessário divulgar listas de senhas ou credenciais em um repositório público.

![Módulos do Medusa](images/06.png)
![Organização das evidências](images/07.png)
![Contagem de linhas](images/08.png)

## 6. Cenário FTP — estudo

O reconhecimento confirmou a disponibilidade de FTP na porta 21/TCP. O FTP tradicional não oferece criptografia nativa do canal, o que torna a proteção da comunicação e das credenciais especialmente relevante.

Ataques de força bruta consistem em testar múltiplas possibilidades de credenciais. A auditoria de autenticação em um laboratório permite compreender o papel de senhas fortes, limitação de tentativas e monitoramento.

**Situação:** serviço identificado e módulo Medusa disponível. Foram recuperadas listas de exercícios anteriores, porém o material reunido nesta sessão não confirma o resultado de um teste automatizado FTP nem a descoberta de credenciais. Portanto, não apresento um sucesso de ataque como resultado observado.

**Mitigações:** substituir FTP por SFTP quando viável, limitar a exposição por firewall, desativar acessos desnecessários e monitorar falhas de autenticação.

## 7. Cenário web — DVWA

Acessei o DVWA no endereço local http://192.168.56.101/dvwa/ e validei a autenticação utilizando as credenciais padrão apresentadas pela própria aplicação de treinamento.

![Login DVWA](images/04.png)
![Painel autenticado](images/13.png)
![Formulário Brute Force](images/14.png)

Analisei o código-fonte da funcionalidade Brute Force no nível High. Foram identificados:

- Recepção dos dados via GET, com risco de exposição em URLs e registros.
- Uso de MD5 para tratamento de senhas, inadequado para armazenamento moderno de credenciais.
- Mensagem genérica em caso de falha de autenticação.
- Atraso de três segundos após uma falha.
- Ausência de um mecanismo de bloqueio de contas no trecho analisado.
- Uso de funções antigas de acesso ao banco de dados.

![Código-fonte do DVWA](images/15.png)

**Situação:** acesso autenticado e análise de código comprovados. A automação de tentativas de autenticação no formulário não foi comprovada pelas evidências reunidas.

**Mitigações:** HTTPS, autenticação multifator, limitação de tentativas, monitoramento de eventos, consultas parametrizadas, Argon2id ou outro algoritmo apropriado para senhas, e remoção de credenciais padrão.

## 8. Cenário SMB — enumeração e estudo de password spraying

Revisei o relatório `enum4_output.txt`, gerado em 14/12/2026. O relatório mostrou a enumeração de usuários e grupos sem credenciais explícitas e informações sobre políticas de autenticação.

| Controle de autenticação | Valor identificado |
|---|---|
| Comprimento mínimo de senha | 5 caracteres |
| Histórico de senhas | Nenhum |
| Complexidade | Não habilitada no relatório |
| Limite de tentativas para bloqueio | Nenhum |
| Duração configurada do bloqueio | 30 minutos |
| Redefinição do contador | 30 minutos |

Apesar da duração de bloqueio configurada, não foi identificado um limite de tentativas que acionasse esse controle.

![Enumeração SMB](images/11.png)
![Política de senhas](images/12.png)

Password spraying diferencia-se da força bruta tradicional por empregar uma ou poucas senhas comuns em múltiplas contas. A exposição de nomes de usuários e políticas de autenticação destaca a importância de reduzir informações acessíveis sem autenticação.

**Situação:** enumeração e análise da política de senhas comprovadas. Não há evidência suficiente para afirmar que um teste automatizado de password spraying obteve sucesso.

**Mitigações:** restringir sessões anônimas, limitar acesso às portas SMB, atualizar o Samba, desabilitar SMBv1 quando possível, exigir senhas longas e exclusivas e monitorar falhas de autenticação distribuídas entre contas.

## 9. Gestão e integridade das evidências

O resultado do Nmap foi exportado:

```bash
nmap -sV -p 21,80,139,445 192.168.56.101 -oN ~/lab-dio/evidencias/nmap_scan.txt
```

![Relatório exportado](images/09.png)

Os hashes SHA-256 dos relatórios originais foram registrados:

```bash
cd ~/lab-dio/evidencias
sha256sum nmap_scan.txt enum4_output.txt > SHA256SUMS.txt
cat SHA256SUMS.txt
```

![Registro de hashes](images/16.png)

O registro dos hashes permite verificar alterações posteriores com `sha256sum -c SHA256SUMS.txt`. A execução dessa verificação não aparece no print disponibilizado. Caso os relatórios sejam editados ou anonimizados para publicação, os hashes devem ser recalculados para as versões publicadas, mantendo o registro original separadamente.

## 10. Recomendações gerais

| Risco | Medida preventiva |
|---|---|
| Senhas fracas ou padrão | Senhas longas e exclusivas; bloqueio de senhas comuns |
| Tentativas repetidas | Limitação de tentativas, MFA quando disponível e monitoramento |
| Serviços antigos | Atualização, substituição ou desativação |
| Enumeração anônima | Restrições de acesso e privilégio mínimo |
| Comunicação sem criptografia | HTTPS, SFTP e protocolos seguros |
| Exposição de rede | Segmentação e regras específicas de firewall |

## 11. Considerações éticas e conclusão

Os testes aqui documentados utilizam exclusivamente máquinas de treinamento autorizadas, na rede local do laboratório. O Metasploitable e o DVWA são ambientes intencionalmente vulneráveis e não devem ser disponibilizados na internet.

O projeto reforçou meus conhecimentos em reconhecimento de serviços, autenticação, análise de políticas de segurança, gestão de evidências e mitigação de vulnerabilidades. Como analista de redes N2, pude relacionar os conceitos de cibersegurança com uma abordagem sistemática de diagnóstico e proteção de ambientes, priorizando a documentação dos resultados efetivamente observados.

## Referências indicadas no desafio

- [DIO — GitHub Quick Start](https://github.com/digitalinnovationone/github-quickstart)
- [Kali Linux](https://www.kali.org/)
- [Medusa](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap](https://nmap.org/book/)
- [DVWA](https://github.com/digininja/DVWA)
- [GitHub — Markdown](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

