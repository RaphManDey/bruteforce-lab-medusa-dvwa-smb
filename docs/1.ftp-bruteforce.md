# Teste de Força Bruta — FTP (Metasploitable2)

## Objetivo
Identificar credenciais válidas de acesso ao serviço FTP rodando no Metasploitable2, 
utilizando o Medusa.

## Reconhecimento

Primeiro, confirmei que a VM estava acessível na rede:
```
ping -c 3 <IP_METASPLOITABLE>
```

Em seguida, mapeei os serviços abertos:
```
sudo nmap -sV -sC -p 20,21,22,80,443 <IP_METASPLOITABLE>
```

**Resultado relevante:**
- Porta 21 (FTP) — **aberta**
- Porta 22 (SSH) — **aberta**
- Porta 80 (HTTP) — **aberta**
- Portas 20 e 443 — **fechadas**

## Wordlist utilizada

Criei duas wordlists simples (usuário e senha) com combinações de credenciais 
padrão conhecidas e tentativas exploratórias:

**user.txt** e **pass.txt**

## Comando executado

medusa -h <IP_METASPLOITABLE> -U user.txt -P pass.txt -M ftp -t 1

Optei por `-t 1` (uma thread) nessa primeira execução para validar o funcionamento 
da ferramenta e da wordlist antes de aumentar a paralelização.

## Resultado

O Medusa identificou a combinação válida: **`msfadmin:msfadmin`**

## Validação do acesso

Reutilizei o comando `ftp <IP_METASPLOITABLE>` manualmente e autentiquei com 
`msfadmin` / `msfadmin`, confirmando o acesso com sucesso.

## Mitigação recomendada

- Nunca manter credenciais padrão de fábrica em serviços FTP
- Desabilitar login anônimo e de usuários administrativos via FTP
- Limitar tentativas de autenticação (fail2ban ou equivalente)
- Preferir protocolos com criptografia (SFTP/FTPS) ao invés de FTP puro
- Monitorar logs de autenticação para identificar tentativas repetidas
