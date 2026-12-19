# 🛡️ Blue Team Lab: Hardening, Detecção e Mitigação contra Força Bruta

![Status](https://img.shields.io/badge/Foco-Blue%20Team%20%2F%20Defesa-blue)
![Ambiente](https://img.shields.io/badge/Lab-VirtualBox%20%7C%20Linux-lightgrey)
![DIO](https://img.shields.io/badge/Desafio-DIO%20Ciberseguran%C3%A7a-green)

> **Projeto prático desenvolvido para o desafio da DIO**, com abordagem **Blue Team (defensiva)**: em vez de focar na exploração, este repositório documenta como **detectar, mitigar e endurecer (hardening)** serviços vulneráveis contra tentativas de força bruta e *password spraying* em um ambiente controlado de laboratório.

---

## 📌 1. Visão Geral e Objetivos

Em ambientes corporativos, serviços expostos com autenticação baseada apenas em usuário e senha (como **FTP**, **formulários Web** e **SMB**) são alvos frequentes de automações de tentativas de login.

Os objetivos deste repositório são:
- Documentar a montagem de um **laboratório isolado** no VirtualBox para estudos seguros.
- Demonstrar como **identificar padrões de ataque nos logs** do sistema (detecção).
- Aplicar **controles preventivos e corretivos (hardening)** para bloquear tentativas automatizadas e reduzir a superfície de ataque.
- Disponibilizar **configurações reais e scripts de auditoria defensiva** reutilizáveis.

---

## 🖥️ 2. Arquitetura do Laboratório

O ambiente foi estruturado de forma isolada no **Oracle VirtualBox**, garantindo que nenhum tráfego de teste vaze para a rede externa:

```text
+-------------------------------------------------------+
|          VirtualBox - Rede Isolada (NatNetwork)       |
|                                                       |
|   +--------------------+      +-------------------+   |
|   |   Kali Linux       | ---> | Metasploitable 2  |   |
|   |   (Estação Teste)  |      | (Alvo / Hardening)|   |
|   +--------------------+      +-------------------+   |
+-------------------------------------------------------+
```

- **Rede:** `NatNetwork` (ou *Host-Only*), permitindo comunicação apenas entre as VMs do laboratório.
- **Sistema Alvo:** Metasploitable 2 (Ubuntu Linux intencionalmente vulnerável, utilizado aqui para praticar o diagnóstico e a remediação).

---

## 🔍 3. Matriz de Riscos e Mitigações (Blue Team)

| Serviço / Cenário | Risco Principal | Indicadores em Logs (Detecção) | Controles de Mitigação (Blue Team) |
| :--- | :--- | :--- | :--- |
| **FTP (Porta 21)** | Credenciais em texto claro e tentativas automatizadas de login | Múltiplas entradas `FAIL LOGIN` no `/var/log/vsftpd.log` | Substituir por **SFTP (SSH)**, bloquear IP via **Fail2Ban**, desabilitar login anônimo |
| **Web / DVWA (Portas 80/443)** | Automação de login (*credential stuffing* / força bruta em formulários) | Picos de requisições `POST` com status `200`/`401`/`302` vindos do mesmo IP | Implementar **Rate Limiting**, **CAPTCHA**, bloqueio temporário de conta e **MFA** |
| **SMB (Portas 139/445)** | *Password spraying* e enumeração de usuários na rede interna | Eventos de falha de logon consecutivos nos logs do Samba (`/var/log/samba/`) | Desativar **SMBv1**, exigir **SMB Signing**, restringir acesso por firewall/VLAN e usar senhas fortes |

---

## 📊 4. Detecção: Como Identificar Tentativas nos Logs

Um analista Blue Team monitora continuamente os registros de autenticação para diferenciar erros comuns de usuários de uma automação:

- **Autenticação geral e SSH (`/var/log/auth.log`):**
  ```bash
  grep "Failed password" /var/log/auth.log | awk '{print $11}' | sort | uniq -c | sort -nr
  ```
- **Serviço FTP (`/var/log/vsftpd.log`):**
  ```bash
  grep "FAIL LOGIN" /var/log/vsftpd.log
  ```
- **Servidor Web Apache (`/var/log/apache2/access.log`):**
  ```bash
  grep "POST /login" /var/log/apache2/access.log | awk '{print $1}' | sort | uniq -c | sort -nr
  ```

> **Dica de Blue Team:** No cenário de *password spraying* (uma mesma senha testada contra vários usuários), o bloqueio por usuário pode causar negação de serviço (DoS) para usuários legítimos. Por isso, a combinação de **rate limiting por IP + monitoramento centralizado (SIEM)** é mais eficaz.

---

## 🛡️ 5. Hardening e Soluções Implementadas

Neste repositório você encontra configurações prontas para aplicar as defesas:

1. **Bloqueio Automático com Fail2Ban (`configs/jail.local`):**
   - Monitora logs de FTP, SSH, Apache e Samba.
   - Bane automaticamente IPs que excederem o limite de falhas consecutivas (`maxretry`).
2. **Firewall e Rate Limiting (`configs/ufw-hardening.sh`):**
   - Restringe portas expostas apenas ao necessário (`default deny incoming`).
   - Aplica limitação de taxa (`ufw limit`) para mitigar conexões em massa.
3. **Checklist de Endurecimento por Serviço (`docs/hardening-checklist.md`):**
   - Boas práticas para FTP → SFTP, proteção de formulários Web e endurecimento de SMB.
4. **Script de Auditoria Defensiva (`scripts/blue-team-audit.sh`):**
   - Script em Bash para inspecionar portas abertas, status do firewall/Fail2Ban e resumo de falhas de autenticação.

---

## 📂 6. Estrutura do Repositório

```text
.
├── README.md                    # Documentação principal do projeto
├── configs/
│   ├── jail.local               # Configuração defensiva do Fail2Ban (FTP, SSH, HTTP, SMB)
│   └── ufw-hardening.sh         # Regras de firewall UFW com rate limiting
├── docs/
│   └── hardening-checklist.md   # Guia detalhado de mitigação por serviço
├── scripts/
│   └── blue-team-audit.sh       # Script de verificação rápida de postura defensiva
└── images/                      # Capturas de tela do ambiente e evidências
```

---

## 🚀 7. Como Utilizar o Script de Auditoria

No servidor Linux alvo (ou ambiente de testes):

```bash
chmod +x scripts/blue-team-audit.sh
sudo ./scripts/blue-team-audit.sh
```

---

## 📝 8. Lições Aprendidas

- **Defesa em profundidade:** Não basta apenas usar senhas fortes; é essencial combinar **políticas de senha**, **limitação de tentativas (Fail2Ban/Rate Limit)**, **criptografia em trânsito (SFTP/HTTPS/SMB Signing)** e **visibilidade de logs**.
- **Superfície de ataque:** Desativar serviços legados ou desnecessários (como FTP puro e SMBv1) elimina classes inteiras de vulnerabilidades antes mesmo de qualquer tentativa de ataque.

---

Desenvolvido por **Vitor Roberto** (`vitorrobertofp-dev`) como parte da jornada de aprendizado em Cibersegurança na **DIO**.
