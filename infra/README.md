# Projeto 01 — Portfólio em Produção com Linux, Nginx e TLS

Este projeto documenta a migração do meu portfólio em **Next.js** de uma plataforma gerida (Vercel) para uma infraestrutura configurada manualmente em **Linux**, com foco na prática de redes, proxy reverso, segurança e gestão de processos.

## Arquitetura

![Arquitetura do Projeto 01](./arquitetura.png)

Fluxo de pedidos:
1. **DNS (`sslip.io`):** resolve o nome de domínio diretamente para o endereço IP da máquina virtual.
2. **Nginx (Portas 80 e 443):** atua como proxy reverso na borda, redireciona todo o tráfego HTTP (`80`) para HTTPS (`443`) com código `301` e realiza a terminação TLS.
3. **PM2 + Next.js (Porta 3000):** a aplicação corre isolada em `127.0.0.1:3000`, gerida em segundo plano pelo PM2 com reinício automático.
4. **Cloudflare Tunnel:** utilizado para exposição segura em HTTPS durante testes externos (dispositivos móveis e Safari).

## Tecnologias Utilizadas

- **Sistema Operativo e Virtualização:** Ubuntu 22.04 LTS + Multipass
- **Aplicação:** Next.js (App Router) + Node.js 20 LTS
- **Gestor de Processos:** PM2
- **Servidor Web / Proxy Reverso:** Nginx
- **Segurança / TLS:** OpenSSL (certificado autoassinado em laboratório; equivalente ao Let's Encrypt / Certbot em VPS pública)
- **DNS e Túnel:** sslip.io e Cloudflare Tunnel

## Estrutura de Infraestrutura

- `infra/portfolio.conf` — Ficheiro de configuração do Virtual Host no Nginx (redirecionamento HTTP → HTTPS, TLS e `proxy_pass` com cabeçalhos `X-Forwarded-*`).

> **Nota de segurança:** Chaves privadas (`.key`) e certificados não são versionados neste repositório.

## Como Reproduzir

### 1. Criar a VM e instalar dependências
```sh
multipass launch 22.04 --name vps-portfolio --cpus 2 --memory 2G --disk 10G
multipass shell vps-portfolio

sudo apt-get update && sudo apt-get install -y nginx curl git
curl -fsSL [https://deb.nodesource.com/setup_20.x](https://deb.nodesource.com/setup_20.x) | sudo -E bash -
sudo apt-get install -y nodejs
sudo npm install -g pm2
