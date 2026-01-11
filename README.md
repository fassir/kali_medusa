# 🐉 Kali Linux & Medusa Security Audit Project

Bem-vindo ao repositório do projeto prático de **Auditoria de Segurança Ofensiva**.

Este projeto documenta o uso da ferramenta **Medusa** em um ambiente controlado (**Kali Linux** vs **Metasploitable 2**) para entender, explorar e mitigar vulnerabilidades clássicas de autenticação.

---

## 🎯 Objetivos de Aprendizado
Este não é apenas um repositório de scripts, é um guia de estudo. Ao finalizar este projeto, você terá aprendido:

1.  📦 **Virtualização**: Configurar laboratórios seguros com redes isoladas (Host-Only).
2.  ⚔️ **Segurança Ofensiva**: Entender a mecânica de ataques de Força Bruta em diferentes protocolos (FTP, HTTP, SMB).
3.  🛡️ **Defesa Cibernética**: Aprender como proteger servidores reais contra essas ameaças (Hardening, MFA, Monitoramento).

---

## 📚 Documentação do Projeto (Aulas Práticas)

Navegue pelos módulos abaixo para estudar cada tópico detalhadamente:

### 🛠️ Configuração
- [**Guia de Configuração do Ambiente**](docs/setup_environment.md) 🏗️
    - *Aprenda a montar seu laboratório VirtualBox com segurança.*

### ⚔️ Cenários de Ataque (Exploração)
- [**Módulo 1: Ataque FTP (Services)**](docs/attack_ftp.md) 🔓
    - *Entenda falhas de protocolos texto claro e use o Medusa para descobrir senhas.*
- [**Módulo 2: Ataque Web (DVWA)**](docs/attack_web_dvwa.md) 🌐
    - *Explore a complexidade de ataques HTTP, Cookies e Sessões.*
- [**Módulo 3: Ataque SMB (Active Directory)**](docs/attack_smb.md) 🏢
    - *Aprenda a diferença vital entre Força Bruta e Password Spraying.*

### 🛡️ Defesa (Blue Team)
- [**Guia de Mitigação e Prevenção**](docs/mitigation.md) 👮
    - *Como configuraria Fail2Ban, MFA e Políticas de Senha para parar seus próprios ataques.*

---

## 🚀 Ferramentas Incluídas

O repositório inclui recursos prontos para uso:

- 📂 `lists/`: **Wordlists Otimizadas**
  - Use `users.txt` e `passwords.txt` para testes rápidos sem esperar horas por listas gigantes (como `rockyou.txt`).
  
- 🤖 `scripts/`: **Automação**
  - `medusa_helper.py`: Um script em Python que cria um menu interativo, facilitando o uso do Medusa sem precisar decorar todas as flags complexas.
  
  **Como rodar o script:**
  ```bash
  python3 scripts/medusa_helper.py
  ```

---

## ⚠️ Aviso de Responsabilidade (Disclaimer)

> **"Com grandes poderes vêm grandes responsabilidades."**

Este material foi criado exclusivamente para fins **educacionais**. 
- Os ataques descritos devem ser realizados **APENAS** em ambientes de laboratório (como o Metasploitable) ou em sistemas onde você possui **autorização formal e escrita** para realizar testes (Pentest).
- O uso dessas técnicas em servidores alheios sem permissão é crime (Lei Carolina Dieckmann no Brasil / CFAA nos EUA).

---
*Bons estudos e Happy Hacking!* 💻🏴‍☠️
