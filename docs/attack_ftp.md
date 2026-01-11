# 🔓 Ataque de Força Bruta em FTP (File Transfer Protocol)

Bem-vindo ao guia detalhado de exploração do serviço FTP. Este documento não é apenas um guia de "copiar e colar", mas uma aula prática sobre como funciona a autenticação e como ela pode ser comprometida.

---

## 🧐 1. Entendendo o Alvo e a Vulnerabilidade

### 📡 O Protocolo FTP
O **FTP (File Transfer Protocol)** é um dos protocolos mais antigos da internet (RFC 959), criado para transferir arquivos entre computadores.
- **Porta Padrão**: 21 (Comando/Controle).
- **Problema de Segurança**: O FTP padrão envia **toda** a comunicação, incluindo usuário e senha, em **texto claro (cleartext)**.
- **Modelo de Autenticação**:
    1. Cliente conecta na porta 21.
    2. Servidor responde com um *Banner* (ex: `220 vsFPS 2.3.4`).
    3. Cliente envia `USER msfadmin`.
    4. Servidor pede senha (`331 Please specify the password`).
    5. Cliente envia `PASS msfadmin`.
    6. Servidor valida e libera (`230 Login successful`) ou nega (`530 Login incorrect`).

### ⚔️ O Ataque de Força Bruta
Como o servidor responde com mensagens de erro ou sucesso muito claras (`230` vs `530`), ferramentas automatizadas podem testar milhares de combinações de usuário/senha rapidamente até encontrar a correta.

---

## 🛠️ 2. Executando o Ataque

### 🧰 A Ferramenta: Medusa
O **Medusa** é uma ferramenta de força bruta paralela, modular e rápida. Diferente do Hydra, ele foca em estabilidade e threads paralelas por login.

### 📋 Pré-requisitos
- **Alvo**: IP da VM Metasploitable 2 (Ex: `192.168.56.101`).
- **Wordlists**:
    - Usuários: `lists/users.txt`
    - Senhas: `lists/passwords.txt`

### 💻 O Comando Mágico
Execute o comando abaixo no seu terminal Kali:

```bash
medusa -h 192.168.56.101 -U lists/users.txt -P lists/passwords.txt -M ftp -v 4
```

### 🧩 Decompondo o Comando
| Flag | Significado | Explitativo |
| :--- | :--- | :--- |
| `-h` | **Host** | O IP do alvo (Metasploitable). |
| `-U` | **User List** | Caminho para o arquivo com a lista de usuários a testar. |
| `-P` | **Password List** | Caminho para o arquivo com a lista de senhas. |
| `-M` | **Module** | O módulo específico de serviço (neste caso, `ftp`). |
| `-v 4` | **Verbose** | Nível de detalhe 4. Mostra o que está acontecendo em tempo real (essencial para aprendizado). |

---

## 📊 3. Analisando os Resultados

Ao rodar o comando, você verá várias tentativas falhas. Fique atento a esta linha verde/brilhante:

```text
ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

### 🧪 Teste de Conexão (Laboratório)
Agora que você "hackeou" a senha, valide o acesso manualmente:

1. Abra o terminal.
2. Digite: `ftp 192.168.56.101`
3. Insira o usuário `msfadmin` e a senha `msfadmin`.
4. Se logar com sucesso, você terá acesso aos arquivos do servidor!

---

## 🛡️ 4. Como Mitigar e Prevenir (Defesa)

Como administrador de sistemas, como você impede que isso aconteça na sua empresa?

### 🚫 1. Abandone o FTP (Use SFTP/SCP)
A solução definitiva. O **SFTP** (SSH File Transfer Protocol) roda sobre o protocolo SSH criptografado.
- Mesmo que um atacante intercepte o tráfego, ele verá apenas "lixo" criptografado, não as senhas.

### ⏱️ 2. Implemente Fail2Ban
O **Fail2Ban** é um software que lê os logs do servidor.
- **Como funciona**: Se ele detecta que o IP `200.200.200.200` errou a senha 5 vezes em 1 minuto, ele cria uma regra no Firewall (iptables) bloqueando esse IP automaticamente.
- Isso torna a força bruta inviável, pois o atacante é bloqueado logo no início.

### 🔒 3. Senhas Fortes e Chaves
- Obrigue o uso de senhas complexas que não estejam em wordlists comuns (`123456`, `password`, `admin`).
- Para SFTP, prefira autenticação por **Chave Privada/Pública** e desabilite o login por senha.

---

## 🎓 5. Dica de Estudo (Extra)
Quer ver a vulnerabilidade com seus próprios olhos?
1. Abra o **Wireshark** no Kali.
2. Comece a capturar na interface de rede correta (`eth0` ou `vboxnet0`).
3. Faça um login FTP manual no terminal.
4. Pare a captura e filtre por `ftp`.
5. Procure os pacotes de `Request: USER` e `Request: PASS`. Você verá sua senha ali, em texto puro! 😱
