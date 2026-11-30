# Lições Aprendidas

## Sobre as ferramentas

- O **Medusa** exige configuração explícita de módulos para serviços mais 
  complexos (como formulários web), o que o torna mais verboso, mas também mais 
  flexível para cenários específicos.
- O **Hydra** apresentou uma sintaxe mais compacta para o ataque ao formulário 
  web do DVWA, condensando toda a configuração em uma única linha.

## Sobre os ambientes testados

- **FTP**: o ataque funcionou de forma direta, sem nenhuma proteção adicional 
  (sem limite de tentativas, sem bloqueio de conta).
- **DVWA (login.php)**: o ataque falhou devido à proteção de token CSRF, que 
  invalida tentativas automatizadas simples. Isso mostrou a importância dessa 
  proteção mesmo em aplicações com outras vulnerabilidades.
- **DVWA (Brute Force)**: sem a proteção de token, o ataque funcionou normalmente, 
  confirmando que a falta dessa camada de segurança é o que viabiliza esse tipo 
  de automação.
- **SMB**: a enumeração e o uso do módulo correto (`smbnt`) foram essenciais. 
  Também foi um aprendizado prático perceber a diferença entre a flag `-n` 
  (identificação do cliente) e `-U` (autenticação) no `smbclient`.

## Reflexão geral

Os três cenários reforçam que a causa raiz dos ataques de força bruta bem-sucedidos 
não é a ferramenta em si, mas a **ausência de controles básicos**: credenciais 
padrão, falta de limite de tentativas e ausência de proteções como CSRF ou MFA. 
Isso demonstra na prática por que medidas simples de mitigação têm grande impacto 
na segurança real de um sistema.
