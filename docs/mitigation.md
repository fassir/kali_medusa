# 🛡️ Guia Completo de Mitigação e Defesa Cibernética

Bem-vindo à seção mais importante. Saber atacar é fácil; saber defender é o que torna você um profissional de segurança completo.

Este documento resume as estratégias de defesa contra os vetores explorados (Força Bruta, Password Spraying, Serviços Vulneráveis).

---

## 🏗️ 1. Princípios de "Hardening" (Endurecimento)

O conceito de **Hardening** envolve reduzir a superfície de ataque do sistema. Menos portas abertas = menos janelas para o ladrão entrar.

### 🧹 Higiene de Serviços
- **Regra de Ouro**: Se você não usa, desligue.
- Verifique portas abertas com `netstat -antp` ou `nmap`.
- Você realmente precisa de um servidor FTP rodando? Se não, desinstale (`apt remove vsftpd`) ou pare o serviço (`systemctl stop vsftpd`).

### 🔄 Atualizações (Patch Management)
- Vulnerabilidades antigas (como as do Metasploitable 2) já foram corrigidas há anos.
- Manter o sistema atualizado (`apt update && apt upgrade`) é a defesa nº 1 contra exploits conhecidos.

---

## 🔐 2. Gestão de Identidade e Acesso (IAM)

A maioria dos ataques explorados neste projeto visou **credenciais**. Proteger a identidade é crucial.

### 💪 Políticas de Senha (Password Policy)
- **Comprimento**: Mínimo de 12 ou 14 caracteres. Tamanho vence complexidade matemática.
- **Complexidade**: Misturar Maiúsculas, Minúsculas, Números e Símbolos (!@#$).
- **Rotação**: *Polêmica!* Padrões modernos (NIST) recomendam **NÃO** forçar troca de senha periódica (ex: a cada 90 dias), pois isso leva usuários a criarem senhas fracas (`Senha1`, `Senha2`). Troque apenas se houver suspeita de vazamento.

### 📱 Múltiplos Fatores de Autenticação (MFA/2FA)
- A "bala de prata" da segurança moderna.
- **Algo que você sabe** (Senha).
- **Algo que você tem** (Token, Celular, YubiKey).
- **Algo que você é** (Biometria).
- Ativar MFA torna ataques de força bruta quase inúteis para acesso direto.

---

## 🚓 3. Monitoramento e Resposta (SIEM/SOC)

Como saber se você está sob ataque *agora*?

### 📜 Logs são seus olhos
- **Linux**: `/var/log/auth.log` (Login attempts, sudo usage).
- **Windows**: Event Viewer -> Security.
- **Web**: Access Logs e Error Logs do Apache/Nginx.

### 🤖 Ferramentas de Defesa Ativa
1.  **Fail2Ban (Linux)**:
    - Lê logs em tempo real.
    - Se encontrar "Failed password for..." X vezes, bane o IP no Firewall.
    - *Configuração*: Arquivo `/etc/fail2ban/jail.conf`.

2.  **IPS (Intrusion Prevention System)**:
    - Sistemas como **Snort** ou **Suricata** escutam a rede.
    - Se detectarem padrões de tráfego de ataques (assinaturas), bloqueiam a conexão antes que ela chegue ao servidor.

---

## 🧠 4. Quadro Resumo: Ataque vs Defesa

| Vetor de Ataque ⚔️ | O que explora? 🐛 | Melhor Defesa 🛡️ |
| :--- | :--- | :--- |
| **FTP Brute Force** | Senhas fracas e protocolo sem criptografia | Usar chaves SSH (Key-based Auth) e Fail2Ban. |
| **Web Brute Force** | Formulários de login sem proteção | Rate Limiting, CAPTCHA e WAF. |
| **Password Spraying** | Política de bloqueio e senhas comuns | Monitoramento de logs (Event 4625), MFA e banir senhas fáceis. |
| **Network Sniffing** | Protocolos texto claro (FTP, Telnet, HTTP) | Criptografia em tudo (SSH, HTTPS, SFTP, SMB Signing). |

---

## 📚 5. Conclusão Final

A segurança cibernética é um jogo de gato e rato.
- O atacante precisa acertar **uma** vez.
- O defensor precisa acertar **sempre**.

Ao documentar e entender esses ataques, você dá o primeiro passo para não ser apenas mais uma vítima estatística. **Use esse conhecimento com responsabilidade.**
