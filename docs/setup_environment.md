# 🛠️ Guia de Configuração do Laboratório (Home Lab)

Para realizar testes de intrusão (Pentest) de forma segura e ética, precisamos criar um "Laboratório Isolado". Isso garante que seus ataques não vazem para a internet real e nem afetem os computadores da sua casa.

---

## 🏗️ 1. As Máquinas Virtuais (VMs)

Você precisará de dois protagonistas nesta história:

1.  **O Atacante (Kali Linux)** 🥷
    - Sistema operacional focado em ofensive security. Já vem com Medusa, Hydra, Nmap, etc.
    - [Download Oficial](https://www.kali.org/get-kali/#kali-virtual-machines)
2.  **A Vítima (Metasploitable 2)** 🎯
    - Uma máquina Linux criada intencionalmente cheia de furos segurança para treinarmos.
    - [Download no SourceForge](https://sourceforge.net/projects/metasploitable/)

---

## 🌐 2. Entendendo a Rede "Host-Only"

Ao usar o VirtualBox, temos vários modos de rede. O **Host-Only** é o ideal para laboratórios.

- **NAT (Padrão)**: A VM acessa a internet, mas as VMs não se "enxergam" facilmente entre si. Ruim para Pentest.
- **Bridge**: A VM ganha um IP da sua rede de casa (como se fosse outro PC no Wi-Fi). Perigoso, pois o alvo vulnerável fica exposto à sua rede real.
- **Host-Only (Recomendado) ✅**: Cria uma rede privada *apenas* entre o seu computador (Host) e as VMs.
    - É seguro.
    - Não tem internet (geralmente), o que evita que o Metasploitable seja hackeado por terceiros.
    - Permite comunicação rápida entre Kali e Alvo.

### ⚙️ Passo a Passo no VirtualBox

1.  **Criar a Rede**:
    - Vá em *File* > *Tools* > *Network Manager*.
    - Aba *Host-only Networks*. Clique em *Create*.
    - Geralmente cria uma rede chamada `vboxnet0` com IP `192.168.56.1/24`.

2.  **Configurar a VM Kali**:
    - Botão direito na VM > *Settings* > *Network*.
    - *Adapter 1*: Mude para **Host-only Adapter**.
    - *Name*: Selecione `vboxnet0`.

3.  **Configurar a VM Metasploitable**:
    - Repita o mesmo processo. Garanta que ambas estejam na **mesma** rede (`vboxnet0`).

---

## 🧪 3. Verificando a Conectividade

Antes de atacar, precisamos garantir que o "cabo de rede virtual" está conectado.

### No Metasploitable (Alvo)
1.  Logue com `msfadmin` / `msfadmin`.
2.  Digite: `ifconfig`.
3.  Procure o endereço IP na interface `eth0`. Deve ser algo como `192.168.56.X`.
    > 📝 **Anote este IP!** Ele é seu alvo.

### No Kali Linux (Atacante)
1.  Abra o terminal.
2.  Digite: `ping -c 4 192.168.56.X` (Use o IP que você anotou).
3.  Se você ver linhas como:
    `64 bytes from 192.168.56.X: icmp_seq=1 ttl=64...`
    
    🎉 **Sucesso!** As máquinas estão conectadas e prontas para a batalha.

---

## 🆘 Solução de Problemas (Troubleshooting)

- **"Não consigo pegar IP no Metasploitable"**:
    - Reinicie a VM.
    - Verifique se o DHCP Server está habilitado nas configurações de rede do VirtualBox (*Network Manager*).

- **"O comando Ping falha (Destination Host Unreachable)"**:
    - Verifique se ambas as VMs estão *exatamente* no mesmo adaptador Host-only.
    - Verifique se o Firewall do seu Windows/Linux (Host físico) não está bloqueando o VirtualBox (raro, mas acontece).
