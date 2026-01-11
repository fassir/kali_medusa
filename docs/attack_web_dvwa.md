# 🌐 Automação de Ataque Web (DVWA & Formulários HTTP)

Ataques web são fundamentalmente diferentes de ataques de infraestrutura (como FTP ou SMB). Aqui, lidamos com a camada de aplicação, códigos HTML e protocolos HTTP.

---

## 🧐 1. Entendendo o Cenário Web

### 🌍 O Protocolo HTTP/POST
Quando você faz login no Facebook ou Gmail, seu navegador envia uma requisição **HTTP POST**.
- Os dados (usuário e senha) vão no "corpo" da mensagem.
- O servidor processa e responde com uma página nova (Redirecionamento/Sucesso) ou a mesma página com um erro (Falha).

### 🤖 O Desafio da Automação
Para uma ferramenta como o Medusa saber se "logou" ou "não logou", ela precisa "ler" a página que volta.
- Em protocolos binários (FTP), o servidor diz "Erro 530". É fácil.
- Na Web, o servidor manda um HTML "Bonito". A ferramenta precisa procurar por textos específicos como "Password Incorrect" ou "Login Failed" para saber que errou.

---

## 🛠️ 2. Configurando o Ataque no DVWA

### 🎯 O Alvo: DVWA (Damn Vulnerable Web App)
O DVWA é uma aplicação feita propositalmente cheia de falhas.
- **URL do Alvo**: `http://192.168.56.101/dvwa/vulnerabilities/brute/`
- **Nível de Segurança**: O DVWA precisa estar em **Security Level: Low**.

### 🍪 O Ingrediente Secreto: Cookies de Sessão
Diferente do FTP, o ataque web precisa de uma "Sessão". O DVWA exige que você esteja logado para acessar a página de teste de força bruta.
1. Acesse o DVWA pelo Firefox no Kali (`admin` / `password`).
2. Aperte **F12** (Developer Tools) -> Aba **Storage** -> **Cookies**.
3. Copie o valor do `PHPSESSID` (Ex: `abcd123456...`). Você precisará dele!

### 💻 Comando Medusa (Web Form)
*Nota: O ataque web via Medusa é complexo e muitas vezes o Hydra é preferido, mas vamos focar no conceito.*

Para atacar um form web, precisamos dizer ao Medusa 3 coisas:
1. **Onde bater?** (URL)
2. **O que enviar?** (Dados do Form: `username` e `password`)
3. **Como saber que falhou?** (Mensagem de erro: "Username and/or password incorrect")

```bash
# Exemplo Conceitual (A sintaxe pode variar por versão)
medusa -h 192.168.56.101 \
  -u admin -P lists/passwords.txt \
  -M web-form \
  -m FORM:"/dvwa/vulnerabilities/brute/" \
  -m FORM-DATA:"username=^USER^&password=^PASS^&Login=Login" \
  -m DENY-SIGNAL:"incorrect" \
  -m HEADER:"Cookie: security=low; PHPSESSID=SEU_COOKIE_AQUI"
```

---

## 📊 3. Analisando a Lógica (Hydra vs Medusa)

Muitos profissionais preferem o **Hydra** para web, pois ele lida melhor com `http-get` e cookies. O racional é o mesmo:
1. Substituir `^USER^` e `^PASS^` pelas linhas das wordlists.
2. Enviar o Request.
3. Ler o HTML de resposta.
4. Se encontrar a palavra "incorrect", tenta a próxima senha.
5. Se **NÃO** encontrar "incorrect", bingo! Senha correta.

---

## 🛡️ 4. Como Mitigar e Prevenir (Defesa Web)

Proteger uma aplicação web é mais sutil do que bloquear uma porta.

### 🛑 1. Rate Limiting (Limitação de Requisições)
Configure seu servidor web (Nginx/Apache) ou aplicação para aceitar no máximo X requisições de login por minuto vindo do mesmo IP.
- Ferramentas de força bruta fazem centenas de requisições por segundo. Um limite de "10 por minuto" quebra o ataque.

### 🤖 2. CAPTCHA e Desafios
- Adicione um **reCAPTCHA** (Google) ou **hCaptcha** no formulário de login.
- Robôs simples (como Medusa/Hydra) não conseguem resolver quebra-cabeças visuais.

### 🎭 3. Mensagens de Erro Genéricas
- **Errado**: "Usuário não encontrado" (Ajuda o atacante a saber que o usuário não existe).
- **Errado**: "Senha incorreta" (Confirma que o usuário existe!).
- **Correto**: "Credenciais Inválidas". (Não revela onde está o erro).

### 🔥 4. WAF (Web Application Firewall)
- Um WAF (como Cloudflare ou AWS WAF) analisa o comportamento do tráfego. Se vir alguém tentando 500 senhas diferentes, ele bloqueia o IP preventivamente.

---

## 🎓 5. Reflexão para Estudo
Tente rodar o ataque com o nível de segurança do DVWA no **Medium** ou **High**.
- O que muda?
- Provavelmente eles implementaram um atraso (sleep) nas respostas ou proteção CSRF Token.
- Ferramentas básicas de força bruta falham miserablemente contra proteções modernas como Tokens Anti-CSRF, pois cada requisição precisa de um token único e válido que a ferramenta não sabe pegar automaticamente. Isso ilustra a limitações das ferramentas automáticas!
