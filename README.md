# 🖥️ Windows 10 no Docker — dockurr/windows

Sobe uma VM Windows 10 dentro de um container Docker usando KVM, com acesso via navegador (noVNC) e RDP.

---

## 📋 Pré-requisitos

- Docker e Docker Compose instalados
- KVM habilitado no host (`/dev/kvm` disponível)
- Módulo `tun` carregado (`modprobe tun`)
- Usuário com permissão para usar `/dev/kvm` (grupo `kvm`)

```bash
# Verificar se KVM está disponível
ls -la /dev/kvm

# Verificar se o módulo tun está carregado
lsmod | grep tun
```

---

## ⚙️ Configuração

As variáveis de ambiente estão definidas no `docker-compose.yaml`:

| Variável     | Valor   | Descrição                      |
|--------------|---------|--------------------------------|
| `VERSION`    | `10`    | Versão do Windows              |
| `DISK_SIZE`  | `50G`   | Tamanho do disco virtual       |
| `RAM_SIZE`   | `4G`    | Memória RAM alocada            |
| `CPU_CORES`  | `2`     | Número de vCPUs                |
| `USERNAME`   | `bill`  | Usuário da conta Windows       |
| `PASSWORD`   | `windows`| Senha da conta Windows         |

---

## 📁 Volumes

| Caminho no Host | Caminho no Container | Descrição                        |
|-----------------|----------------------|----------------------------------|
| `./windows`     | `/storage`           | Disco virtual da VM              |
| `./shared`      | `/storage/shared`    | Pasta compartilhada entre host e VM |

> Crie os diretórios antes de subir o container:
> ```bash
> mkdir -p windows shared
> ```

---

## 🌐 Portas

| Porta | Protocolo | Uso                             |
|-------|-----------|----------------------------------|
| `8006`| TCP       | Interface web (noVNC no browser) |
| `3389`| TCP/UDP   | RDP (Remote Desktop Protocol)    |

---

## 🚀 Como usar

### Subir o container

```bash
docker compose up -d
```

### Acompanhar o progresso da instalação

```bash
docker compose logs -f
```

> A primeira inicialização pode levar alguns minutos — o Windows será instalado automaticamente.

### Acessar via navegador (noVNC)

Abra no browser:
```
http://<IP-DO-HOST>:8006
```

### Acessar via RDP

Use qualquer cliente RDP (Windows Remote Desktop, Remmina, etc.):

```
Host:     <IP-DO-HOST>
Porta:    3389
Usuário:  bill
Senha:    windows
```

---

## 🛑 Gerenciamento

```bash
# Parar o container (aguarda até 2 minutos para shutdown limpo)
docker compose stop

# Remover o container
docker compose down

# Reiniciar
docker compose restart
```

> O `stop_grace_period: 2m` garante que o Windows tenha tempo de desligar corretamente antes de forçar a parada.

---

## 🔧 Rede

Por padrão o container usa uma rede bridge dedicada (`windows_net`) com `NET_ADMIN` e suporte a TUN/TAP para virtualização de rede completa dentro do container.

---

## 🌍 IP Fixo na LAN (macvlan)

Para que a VM tenha um IP próprio acessível por qualquer máquina da rede local, use **macvlan**.

### 1. Descobrir interface e subnet do host

```bash
ip route | grep default
# exemplo: default via 192.168.1.1 dev eth0

ip addr show eth0
```

### 2. Criar a rede macvlan

Ajuste os valores conforme sua rede local:

```bash
docker network create -d macvlan \
  --subnet=192.168.1.0/24 \
  --gateway=192.168.1.1 \
  --ip-range=192.168.1.200/28 \
  -o parent=eth0 vlan
```

> `--ip-range=192.168.1.200/28` reserva os IPs `.200` a `.215` para o Docker, evitando conflito com outros dispositivos.

### 3. Ajustar o docker-compose.yaml

```yaml
services:
  windows:
    image: dockurr/windows
    container_name: windows
    environment:
      VERSION: "10"
      DISK_SIZE: "50G"
      RAM_SIZE: "4G"
      CPU_CORES: "2"
      USERNAME: "bill"
      PASSWORD: "windows"
    devices:
      - /dev/kvm
      - /dev/net/tun
    cap_add:
      - NET_ADMIN
    volumes:
      - ./windows:/storage
      - ./shared:/storage/shared
    networks:
      vlan:
        ipv4_address: 192.168.1.200
    restart: always
    stop_grace_period: 2m

networks:
  vlan:
    external: true
```

> Com macvlan, **não é necessário mapear portas** — todas ficam expostas automaticamente pelo IP da VM.

### 4. Acesso

| Recurso         | Endereço                        |
|-----------------|---------------------------------|
| Interface web   | `http://192.168.1.200:8006`     |
| RDP             | `192.168.1.200:3389`            |

### ⚠️ Limitação do macvlan

O **host Docker não consegue acessar o container** via macvlan por design do driver. Para contornar isso, crie uma interface macvlan no próprio host:

```bash
ip link add macvlan0 link eth0 type macvlan mode bridge
ip addr add 192.168.1.201/32 dev macvlan0
ip link set macvlan0 up
ip route add 192.168.1.200/32 dev macvlan0
```

---

## ⚠️ Observações

- O container usa `restart: always` — sobe automaticamente após reboot do host.
- Altere a senha padrão (`windows`) antes de expor as portas externamente.
- Para uso em produção ou rede pública, considere restringir as portas `8006` e `3389` via firewall.
- A imagem base é [`dockurr/windows`](https://github.com/dockur/windows).
