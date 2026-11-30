# Laboratório de Força Bruta com Medusa — Kali Linux + Metasploitable2 + DVWA

> ⚠️ **Aviso:** Este é um projeto educacional realizado em ambiente controlado e isolado 
> (rede host-only no VirtualBox), sem nenhum alvo real ou de produção. O objetivo é 
> compreender ataques de força bruta e medidas de prevenção, não promover uso indevido.

## Objetivo

Implementar, documentar e compartilhar testes práticos de ataques de força bruta 
utilizando o Kali Linux e a ferramenta Medusa (e Hydra como comparação), contra 
ambientes vulneráveis propositalmente inseguros (Metasploitable2 e DVWA), 
simulando cenários reais de auditoria de segurança.

## Ambiente utilizado

- **Kali Linux** — máquina atacante
- **Metasploitable2** — máquina alvo vulnerável (FTP, SMB)
- **DVWA** (Damn Vulnerable Web Application) — aplicação web vulnerável, nível de 
  segurança "low"
- **Rede:** host-only no VirtualBox, isolando o laboratório da rede externa

## Ferramentas

- **Medusa** — ferramenta principal de força bruta
- **Hydra** — usada como comparação no cenário DVWA
- **Nmap** — reconhecimento de portas e serviços
- **smbclient** — validação de acesso SMB

## Cenários testados

| Cenário | Serviço | Resultado |
|---|---|---|
| [FTP](docs/ftp-bruteforce.md) | FTP (porta 21) | Credencial válida encontrada: `msfadmin:msfadmin` |
| [DVWA](docs/dvwa-bruteforce.md) | Formulário web (Brute Force) | Testado com Medusa e Hydra, acesso validado |
| [SMB](docs/smb-bruteforce.md) | SMB (porta 139) | Credencial válida encontrada e acesso ao compartilhamento confirmado |

## Estrutura do repositório

```
├── docs/
│   ├── ftp-bruteforce.md
│   ├── dvwa-bruteforce.md
│   ├── smb-bruteforce.md
│   └── licoes-aprendidas.md
├── wordlists/
│   ├── user.txt
│   ├── pass.txt
│   ├── users.txt
│   └── pass2.txt
├── evidencias/
│   └── (prints de cada etapa)
└── README.md
```

## Resumo das mitigações recomendadas

- Trocar credenciais padrão em qualquer serviço antes de ir pra produção
- Implementar bloqueio de conta após N tentativas de login (rate limiting / fail2ban)
- Usar autenticação multifator (2FA) onde possível
- Em aplicações web, implementar token CSRF em todos os formulários sensíveis de login
- Em SMB, desabilitar sessões nulas/anônimas e versões antigas do protocolo (SMBv1)
- Monitorar logs de autenticação para detectar tentativas de força bruta

## Aprendizados

Veja o arquivo [licoes-aprendidas.md](docs/licoes-aprendidas.md) para reflexões 
detalhadas sobre o processo, dificuldades encontradas e comparações entre as 
ferramentas utilizadas.

## Autor

Projeto desenvolvido como parte de desafio prático de segurança ofensiva, 
com foco em auditoria de senhas e conscientização sobre boas práticas de proteção.
