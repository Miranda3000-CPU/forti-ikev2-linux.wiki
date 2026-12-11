# macOS — importar e ativar

1. Inicie o Docker Desktop, [conecte o FortiGate no painel e baixe fortivpn.conf](https://github.com/Miranda3000-CPU/forti-ikev2-linux/wiki/Primeiros-passos).
2. Abra o [WireGuard para macOS](https://www.wireguard.com/install/). Na janela de túneis, escolha a opção para **importar túneis de arquivo** e selecione `fortivpn.conf`. Se o macOS solicitar autorização para adicionar uma configuração VPN, permita.
3. Selecione **fortivpn** e clique em **Ativar**. Nas próximas sessões você pode usar o mesmo perfil enquanto a configuração do container for a mesma.
4. Abra a URL original do serviço em qualquer navegador ou aplicativo. No painel, confira **Computador inteiro → Contato recente**.
5. Para recuperar a conexão comum, **desative fortivpn no WireGuard**. Depois, se desejar, desconecte o FortiGate no painel.

[Ajuda para DNS, certificados e conectividade](https://github.com/Miranda3000-CPU/forti-ikev2-linux/wiki/Diagnostico).
