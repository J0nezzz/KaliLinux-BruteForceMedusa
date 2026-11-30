# KaliLinux-BruteForceMedusa

# Os prints dos resultados estão todos na pasta '/images'

# Simulação de Ataque Brute Force com Medusa e Kali Linux

## 1. Objetivo

Compreender como funcionam ataques de força bruta (brute force) contra serviços de autenticação utilizando a ferramenta Medusa, além de entender os mecanismos de defesa que mitigam esse tipo de ataque.

## 2. Ambiente do laboratório

| Máquina | Sistema Operacional | IP | Função |

| Kali Linux | Kali Linux | 192.168.56.102 | Atacante |
| Metasploitable 2 / DVWA | Linux (Ubuntu 8.04 base) | 192.168.56.101 | Alvo |

As duas máquinas foram configuradas em rede **host-only** dentro do VirtualBox

## 3. Ferramentas e wordlists

- Medusa
- Metasploitable 2
- DVWA (Damn Vulnerable Web Application)

Wordlists criadas manualmente para o teste:


echo -e 'user\nmsfadmin\nadmin\nroot' > users.txt
echo -e '123456\nmsfadmin\nqwerty\npassword' > pass.txt


- `users.txt`: lista de usuários candidatos
- `pass.txt`: lista de senhas candidatas

## 4. Cenário 1 — Brute force em FTP (Metasploitable 2)

### Comando utilizado

medusa -h 192.168.56.101 -U users.txt -p pass.txt -M ftp -t 6

### Explicação das flags

| Flag | Significado |
|---|---|
| `-h` | Host alvo (IP do Metasploitable 2) |
| `-U` | Caminho para a wordlist de **usuários** |
| `-P` | Caminho para a wordlist de **senhas** |
| `-M` | Módulo de ataque , no caso, `ftp` |
| `-t` | Número de threads (tentativas em paralelo) |

### Resultado

Ataque bem-sucedido após algumas tentativas falhas, resultando na descoberta da credencial válida `msfadmin:msfadmin` para o serviço FTP.

### Análise

O serviço FTP do Metasploitable 2 aceitou múltiplas tentativas de autenticação sem qualquer bloqueio, atraso progressivo ou limite de tentativas, permitindo que a wordlist fosse testada integralmente em poucos segundos. Isso demonstra uma ausência de proteções básicas contra brute force nesse serviço.

## 5. Cenário 2 — Brute force em formulário web (DVWA)

### Comando utilizado

```bash
medusa -h 192.168.56.101 -U users.txt -p pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&login=^Login^' \
  -m 'FAIL=Login failed' -t
```

### Explicação das flags

| Flag | Significado |

| `-h` | Host alvo |
| `-U` / `-P` | Wordlists de usuário e senha |
| `-M http` | Módulo HTTP, usado para formulários web |
| `-m PAGE:` | Caminho da página de login a ser atacada |
| `-m FORM:` | Estrutura do formulário, com `^USER^` e `^PASS^` substituídos a cada tentativa |
| `-m 'FAIL=...'` | String que aparece na página quando o login falha — é assim que o Medusa identifica tentativas malsucedidas |
| `-t` | Threads (no comando original ficou sem valor — necessário especificar um número, ex. `-t 4`) |

### Resultado

Ataque bem-sucedido, com a mesma credencial (`admin`/senha correta da wordlist, conforme configuração padrão do DVWA) sendo identificada após a varredura da wordlist.

### Análise

O formulário de login do DVWA, por padrão (nível "Low"), não implementa nenhum mecanismo de defesa contra tentativas repetidas de login, como CAPTCHA, bloqueio temporário de conta ou limitação de taxa , tornando-o vulnerável a esse tipo de ataque automatizado.

## 6. Resumo dos resultados

| Cenário | Serviço | Alvo | Status | Credencial encontrada |

| 1 | FTP | 192.168.56.101 | Sucesso | 'msfadmin:msfadmin' |
| 2 | HTTP (DVWA login) | 192.168.56.101 | Sucesso | 'admin:password' |

## 7. Dificuldades e aprendizados

Sendo minha primeira vez utilizando o Kali Linux e o Linux em geral de forma mais aprofundada, tudo foi bastante novo, mas não tive grande dificuldade em me acostumar às linhas de comando. Alguns comandos e flags não haviam sido explicados em detalhe nos módulos anteriores do bootcamp, então fui atrás de entendê-los por conta própria para conseguir aplicá-los corretamente — como a diferença entre `-p`/`-P` e `-u`/`-U` no Medusa (senha/usuário único vs. wordlist).

Também enfrentei algumas tentativas falhas por configurações de rede entre as VMs (ajuste da rede host-only) e por erros de digitação nos comandos, o que reforçou a importância de revisar cada flag com atenção antes de executar.

## 8. Conclusão

O exercício demonstrou, de forma prática, como serviços sem proteção contra tentativas repetidas de autenticação — seja um serviço de rede como FTP, seja um formulário web — podem ser comprometidos rapidamente com ferramentas de brute force simples como o Medusa, mesmo com wordlists pequenas. Reforça a importância de medidas básicas de defesa em profundidade, que vão muito além de apenas "ter uma senha".

## 9. Referências

- [Medusa — GitHub (jmk-foofus/medusa)](https://github.com/jmk-foofus/medusa)
- [Metasploitable 2 Documentation](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [DVWA — Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
- Bootcamp Santander Cibersegurança: do Zero à Prática — DIO
