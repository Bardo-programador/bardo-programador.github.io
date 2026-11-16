---
title: Usando Adguard Home para privacidade e melhor navegação
date: 2026-11-05T16:20:18-03:00
slug: usando-adguard-home-para-privacidade-e-melhor-navegacao
description: Um tutorial de Adguard Home para privacidade com DoH e bloqueador de anúncios
tags:
  - tech
  - privacidade
  - tutorial
authors:
  - name: Bardo Programador
    link: https://github.com/Bardo-programador
---
No post de hoje vi mostrar um recurso de privacidade muito útil no dia-a-dia (para quem se preocupa com isso claro). Eu vou usar o Adguard Home como bloqueador de anúncios,  filtro de conteúdo, e servidor DoH, para fazer consultas privada, direto no computador.


# Libere a porta 53 (DNS) no sistema

Por padrão, muitas distribuições Linux usam o `systemd-resolved` ouvindo na porta 53 causando um erro quando for usar o Adguard Home. Para resolver isso:

1. Edite o arquivo `/etc/systemd/resolved.conf`
```bash
sudo nano /etc/systemd/resolved.conf
```

2. Adicione ou descomente as seguintes linhas dentro da seção `[Resolve]`:
```ini
[Resolve]
  DNS=127.0.0.1
  DNSStubListener=no
```

3. Atualize o link simbólico do `/etc/resolv.conf` e reinicie o serviço:
```bash
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
```

# Instalando o Adguard Home

Instale o serviço do Adguard Home usando Docker com Docker Compose. Salve o arquivo, localmente:

```yml
services:
  adguardhome:
    image: adguard/adguardhome:latest
    container_name: adguardhome
    restart: unless-stopped
    # Modo host para acesso direto à rede do host, melhor desempenho de DNS e suporte a DHCP
    network_mode: host
    volumes:
      - ~/docker-compose/adguard/work:/opt/adguardhome/work
      - ~/docker-compose/adguard/conf:/opt/adguardhome/conf
      - ~/docker-compose/adguard/certs :/opt/adguardhome/certs:ro
      - ~/docker-compose/adguard/certs/rootCA.pem:/etc/ssl/certs/mkcert-rootCA.pem:ro
    environment:
      - TZ=America/Sao_Paulo
    cap_add:
      - NET_ADMIN
      - NET_BIND_SERVICE
      - NET_RAW

    # NOTA: No modo "network_mode: host", a diretiva "ports" não é utilizada,
    # pois o container se liga diretamente às portas da máquina host:
    # - 53/tcp e 53/udp : DNS padrão
    # - 80/tcp          : Painel Web / HTTP
    # - 443/tcp e 443/udp: DoH (DNS-over-HTTPS) / HTTPS
    # - 853/tcp e 853/udp: DoT (DNS-over-TLS) / DoQ (DNS-over-QUIC)
    # - 3000/tcp        : Assistente inicial de configuração (Wizard)
```

E rode com:
```bash
docker compose up -d
```

  1. Abra o navegador em: `http://localhost:3000` (ou `http://127.0.0.1:3000`).
   2. Siga o assistente de configuração:
      - **Interface Web**: Selecione todas as interfaces (`0.0.0.0`) e porta `80`.
      - **Servidor DNS**: Selecione todas as interfaces (`0.0.0.0`) e porta `53`.
      - **Credenciais**: Defina o usuário e senha do administrador.
   3. Ao concluir, o painel ficará acessível em `http://localhost` (ou `http://127.0.0.1`).

# Configuração de certificados
Como a configuração é em um único dispositivo preferi não usar `Let's Encrypt`, mas sim o `mkcert`

```bash
mkcert -install

mkdir -p ~/docker-compose/adguard/certs 
cd ~/docker-compose/adguard/certs 
mkcert -cert-file adguard.crt -key-file adguard.key adguard.home localhost 127.0.0.1

cat adguard.crt "$(mkcert -CAROOT)/rootCA.pem" > fullchain.crt

```

Se não quiser instalar o mkcert use um container:

```bash
mkdir -p ~/docker-compose/adguard/certs 
cd ~/docker-compose/adguard/certs 
docker run --rm \
  -v "$(pwd)/certs:/certs" \
  -e CAROOT=/certs \
  alpine:latest sh -c "
    apk add --no-cache curl && \
    curl -sL https://github.com/FiloSottile/mkcert/releases/download/v1.4.4/mkcert-v1.4.4-linux-amd64 -o /usr/local/bin/mkcert && \
    chmod +x /usr/local/bin/mkcert && \
    mkcert -install && \
    mkcert -cert-file /certs/adguard.crt -key-file /certs/adguard.key adguard.home localhost 127.0.0.1 ::1 && \
    cat /certs/adguard.crt /certs/rootCA.pem > /certs/fullchain.crt
  "
```




# Configurando o domínio na máquina

Para que a máquina aceite e resolva o domínio e certificado:
1. No painel do AdGuard Home, vá em **Filtros > Reescrever DNS (DNS rewrites)**.
2. Clique em **Adicionar reescrita de DNS**:
	- **Nome do domínio**: `adguard.home`
	- **Endereço IP**: `127.0.0.1`

# Ativando o DoH

1. Vá em **Configurações > Configurações de criptografia**.
2. Marque **Habilitar criptografia**
3. **Nome do Servidor: `adguard.home`
4. Selecione **Definir caminhos para os arquivos do certificado**:
	- **Caminho do arquivo do certificado**: `/opt/adguardhome/certs/fullchain.crt`
	- **Caminho do arquivo de chave privada**: `/opt/adguardhome/certs/adguard.key`
5. Salve as configurações 

# Fazendo Navegadores Confiarem no Certificado

#### A. Navegadores via Flatpak (Brave, Chrome, Edge)
Navegadores em Flatpak rodam em sandbox isolada e possuem repositório próprio de certificados:
1. Abra `brave://settings/certificates` (ou `chrome://settings/certificates`).
2. Acesse a aba **Autoridades** (Authorities).
3. Clique em **Importar** (Import) e selecione o arquivo:
   `/home/{seu-usuario}/docker-compose/adguardhome/certs/rootCA.pem`
4. Marque a caixa: ☑️ **"Confiar neste certificado para identificar websites"**.
5. Clique em **OK** e reinicie a aba.

#### B. Firefox (Nativo ou Flatpak)
1. Abra `about:preferences#privacy`.
2. Role até **Certificados** e clique em **Ver Certificados...**
3. Na aba **Autoridades**, clique em **Importar...** e selecione o `rootCA.pem`.
4. Marque a caixa para confiar em websites e confirme.

#### C. Sistema Fedora (Nativo / CLI)
Para que ferramentas de terminal (`curl`, scripts) confiem na CA:
```bash
sudo cp ~/docker-compose/adguardhome/certs/rootCA.pem /etc/pki/ca-trust/source/anchors/mkcert-rootCA.pem
sudo update-ca-trust
```

Agora dá para  acessar **`https://adguard.home`** com conexão segura.

---

# 5. Configuração de DoH (DNS-over-HTTPS)

## A. Para consultas na internet (Upstream DoH)
O AdGuard Home recebe as consultas da máquina e as resolve de forma 100% criptografada na internet via DoH:

1. Acesse: **Configurações > Configurações de DNS**.
2. No campo **Servidores DNS Upstream**, utilize:
   ```text
   https://cloudflare-dns.com/dns-query
   https://dns.quad9.net/dns-query
   https://dns.adguard-dns.com/dns-query
   ```
   *(Ou se quiser bloqueio extra de malware e pornografia no upstream da Cloudflare: `https://family.cloudflare-dns.com/dns-query`)*.
3. Marque a opção **Consultas em paralelo (Parallel requests)**.
4. Habilite a opção **Habilitar DNSSEC**.
5. Clique em **Aplicar** e **Testar upstreams**.

### B. Usando o DoH local em aplicativos e navegadores
O endpoint seguro local para DoH é:
```text
https://adguard.home/dns-query
```
Você pode configurá-lo no navegador em **DNS Seguro** (*Use secure DNS > Custom*).

---

# Filtro DNS para Conteúdo Problemático

### A. Para controle parental e segurança de navegação
1. Vá em **Configurações > Configurações gerais**.
2. Ative:
   - **Usar o serviço de segurança de navegação AdGuard (SafeBrowsing)**: Bloqueia phishing, malwares e sites suspeitos.
   - **Usar o controle dos pais do AdGuard (Parental Control)**: Bloqueia sites adultos.
   - **Forçar busca segura (Enforce safe search)**: Ativa SafeSearch no Google, YouTube, Bing e DuckDuckGo.

### B. Listas de bloqueio recomendadas (Blocklists)
1. Vá em **Filtros > Listas de bloqueio DNS**.
2. Clique em **Adicionar lista de bloqueio > Adicionar uma lista personalizada**:
   - **Hagezi Multi PRO** (Anúncios, rastreadores e telemetria):
     `https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt`
   - **Hagezi Threat Intelligence Feeds** (Malware, phishing e golpes):
     `https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/tif.txt`
   - **OISD** (Excelente equilíbrio sem falsos positivos):
     `https://big.oisd.nl`

	Você pode também adicionar uma lista padrão que achar útil

### C. Bloqueio de Serviços Específicos
1. Vá em **Filtros > Serviços bloqueados**.
2. Bloqueie com apenas 1 clique redes sociais ou serviços que desejar restringir (ex: TikTok, Discord, Steam, etc.).

---

# Como Apontar o Computador para o AdGuard Home

Para que todo o tráfego do computador passe pelo AdGuard Home:
1. Na máquina, abra **Configurações > Rede** (ou Wi-Fi).
2. Clique na engrenagem da sua conexão ativa e vá na aba **IPv4**.
3. Em **DNS**, desative a opção "Automático" e insira:
   ```text
   127.0.0.1
   ```
4. Clique em **Aplicar** e reconecte na rede.

# Limitações 

Esse processo é útil para uma máquina só. Mas também é possível configurar um servidor para receber as requisições do roteador e aplicar todas essas configurações. Nesse caso seria possível até configurar outros serviços no computador que também usa essas configurações e criar um `Home Server` privado.