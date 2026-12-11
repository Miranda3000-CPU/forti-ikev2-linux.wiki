# Conectar e baixar o perfil

Em cada computador você precisa do Docker com Compose, do projeto e das credenciais fornecidas pelo administrador do FortiGate. No Windows e macOS, inicie o Docker Desktop com containers Linux. No Linux, use Docker Engine com Compose ou um runtime Linux compatível com XFRM e TUN.

1. Baixe o código do [repositório principal](https://github.com/Miranda3000-CPU/forti-ikev2-linux). Na pasta que contém `docker-compose.yml`, execute `docker compose up -d --build`. As portas padrão funcionam sem criar um arquivo `.env`.
2. Abra o [painel local](http://127.0.0.1:8080/). Ele abre diretamente, sem senha de administração. Use **Tutorial** para acompanhar os controles destacados.

   ![Ilustração do painel e do destaque de um controle durante o tutorial](https://raw.githubusercontent.com/wiki/Miranda3000-CPU/forti-ikev2-linux/imagens/guia-painel.svg)

3. Informe gateway, usuário, senha e PSK fornecidos pela organização. Clique em **Conectar FortiGate** e aguarde o painel indicar a conexão e o IP virtual.
4. Abra **Computador inteiro → Configurar computador → Baixar perfil WireGuard (.conf)**. Guarde o arquivo `fortivpn.conf` no próprio computador. Ele contém uma chave privada exclusiva dessa instalação.
5. Importe e ligue o perfil usando o guia de [Linux](https://github.com/Miranda3000-CPU/forti-ikev2-linux/wiki/Linux), [macOS](https://github.com/Miranda3000-CPU/forti-ikev2-linux/wiki/macOS) ou [Windows](https://github.com/Miranda3000-CPU/forti-ikev2-linux/wiki/Windows).

O perfil envia ao container o tráfego de internet IPv4 e as consultas DNS. A política do FortiGate determina os serviços acessíveis. O transporte até o FortiGate e o loopback precisam continuar acessíveis. O túnel FortiGate atual trabalha com IPv4; o gateway descarta o IPv6 que recebe pela interface WireGuard.

**Somente navegador:** se quiser usar apenas um perfil de Chrome/Chromium, escolha **Configurar navegador VPN**, extraia o ZIP e abra o lançador do seu sistema. Nesse modo, consulte a credencial do proxy no painel quando o navegador a solicitar. O perfil dedicado aceita certificados HTTPS internos em todos os sites visitados nele.
