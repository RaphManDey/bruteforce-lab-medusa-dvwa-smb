# Teste de Força Bruta — SMB (Metasploitable2)

## Objetivo
Identificar credenciais válidas de acesso ao serviço SMB e validar o acesso a 
compartilhamentos de rede.

## Reconhecimento

Confirmei a porta SMB aberta:
```
nmap -p 139 <IP_METASPLOITABLE>
```

## Identificação do módulo correto

Antes de montar o ataque, consultei a lista de módulos disponíveis no Medusa 
para confirmar qual se aplicava ao SMB:
```
medusa -d
```

Identifiquei o módulo `smbnt` como o correto para esse serviço.

## Wordlist utilizada

Reaproveitei as wordlists já criadas no teste do DVWA (`users.txt` e `pass2.txt`):

## Comando executado

medusa -h <IP_METASPLOITABLE> -U users.txt -P pass2.txt -M smbnt

## Resultado

O Medusa identificou a combinação válida: **`msfadmin:msfadmin`**

## Validação do acesso

Tentei inicialmente listar os compartilhamentos com:

smbclient -L <IP_METASPLOITABLE> -n msfadmin

Porém a flag `-n` define apenas o **nome NetBIOS** do cliente, e não realiza 
autenticação — então essa tentativa não validou o acesso como o usuário `msfadmin`.

A forma correta, utilizando a flag `-U` para autenticação, confirmou o acesso:

smbclient //<IP_METASPLOITABLE>/msfadmin -U msfadmin%msfadmin

O acesso ao compartilhamento foi validado com sucesso.

## Mitigação recomendada

- Desabilitar sessões nulas/anônimas em SMB
- Desabilitar versões antigas e vulneráveis do protocolo (SMBv1)
- Exigir autenticação forte e políticas de senha robustas
- Restringir acesso às portas 139/445 apenas para a rede interna, via firewall
- Monitorar e alertar sobre tentativas repetidas de autenticação SMB
