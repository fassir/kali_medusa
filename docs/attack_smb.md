# 📂 Ataque SMB e Password Spraying (O Pesadelo do AD)

Este guia foca em um dos vetores de ataque mais comuns em redes corporativas internas: o serviço de compartilhamento de arquivos (SMB) e a técnica de Password Spraying.

---

## 🧐 1. Entendendo o Protocolo e o Problema

### 🗄️ O Serviço SMB (Server Message Block)
SMB é o protocolo que permite compartilhar pastas e impressoras em redes Windows (e Samba no Linux).
- É onipresente em redes corporativas.
- Frequentemente expõe informações sobre usuários (Enumeração).

### 🚿 O Conceito de "Password Spraying" (Pulverização)
Aqui está a grande sacada estratégica deste ataque.

#### Força Bruta Tradicional (Ataque Vertical) ❌
- Você pega **1 usuário** (`admin`).
- Tenta **1000 senhas** contra ele.
- **Resultado**: A conta é bloqueada após 5 erros! O administrador recebe um alerta. Ataque falhou.

#### Password Spraying (Ataque Horizontal) ✅
- Você pega **1000 usuários** (obtidos via enumeração).
- Tenta **1 senha** comum (ex: `Mudar@123` ou `Empresa2024`) contra todos eles.
- **Resultado**: NENHUMA conta é bloqueada, pois cada usuário errou a senha apenas uma vez.
- **Probabilidade**: Em uma empresa com 1000 funcionários, é estatisticamente quase certo que *alguém* esteja usando uma senha fraca padrão.

---

## 🛠️ 2. Executando o Spraying com Medusa

### 📋 Pré-requisitos
- **Alvo**: Metasploitable 2.
- **Lista de Usuários**: `lists/users.txt` (Em um pentest real, você geraria isso com ferramentas como `enum4linux`).

### 💻 O Comando
Vamos testar se algum usuário da nossa lista está usando a senha "admin" (muito comum em labs) ou "123456".

```bash
# Testando a senha 'admin' contra TODOS os usuários da lista
medusa -h 192.168.56.101 -U lists/users.txt -p admin -M smbnt -v 4
```

**Note a diferença**:
- Usamos `-p` (minúsculo) para uma única senha.
- Usamos `-U` (maiúsculo) para uma lista de usuários.

---

## 📊 3. Analisando os Resultados

O output será similar a:
```text
[-] ACCOUNT MISSING: [smbnt] Host: 192.168.56.101 User: root Password: admin [FAIL]
[-] ACCOUNT MISSING: [smbnt] Host: 192.168.56.101 User: user Password: admin [FAIL]
[+] ACCOUNT FOUND:   [smbnt] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

Se você encontrar um **SUCCESS**, você acabou de validar uma credencial válida sem bloquear nenhuma conta!

---

## 🛡️ 4. Como Mitigar e Prevenir (Defesa SMB/AD)

Proteger contra Password Spraying é difícil, pois o comportamento parece tráfego "legítimo" (um erro de senha isolado).

### 🔐 1. Políticas de Senha Inteligentes
- Impeça o uso de senhas baseadas no nome da empresa, estações do ano (`Verao2024`) ou sequências (`123456`).
- Use listas de **senhas banidas** no Active Directory.

### 👁️ 2. Detecção Avançada (SIEM)
- Monitoramento de logs é a chave.
- O evento do Windows **ID 4625** (Falha de Logon) é gerado a cada erro.
- Se o SIEM (Sistema de Monitoramento) detectar 50 falhas de logon em 1 minuto vindas do **mesmo IP**, mas para **50 usuários diferentes**, isso é um alerta claro de Password Spraying em andamento.

### 📱 3. MFA (Autenticação Multifator)
- Novamente, o MFA salva o dia. Mesmo que o atacante descubra que a senha do `joao.silva` é `Flamengo123`, ele não conseguirá logar sem aprovar o push no celular do João (ou inserir o token).

### 🛑 4. SMB Signing
- Embora não previna o brute force em si, a assinatura digital de pacotes SMB previne ataques onde o hacker intercepta a autenticação para acessar outros sistemas (NTLM Relay). Deve ser obrigatório em redes modernas.

---

## 🎓 5. Exercício Prático
Use o comando `enum4linux` (já vem no Kali) contra o alvo para tentar descobrir usuários reais antes de atacar:
```bash
enum4linux -U 192.168.56.101
```
Isso tornaria seu ataque muito mais preciso do que usar uma lista genérica!
