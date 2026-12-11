# Windows — importar e ativar

1. Inicie o Docker Desktop em modo containers Linux, [conecte o FortiGate no painel e baixe fortivpn.conf](https://github.com/Miranda3000-CPU/forti-ikev2-linux/wiki/Primeiros-passos).
2. Abra o [WireGuard para Windows](https://www.wireguard.com/install/). Escolha **Importar túneis de arquivo** e selecione `fortivpn.conf`. Quando solicitado pelo Windows, use uma conta com permissão para configurar a interface.
3. Selecione **fortivpn** na lista e clique em **Ativar**. O container continua responsável pelas credenciais do FortiGate.
4. No painel, confirme **Computador inteiro → Contato recente** e abra o endereço original do serviço. Para as próximas sessões, reconecte o FortiGate e ative o perfil já importado.
5. Para voltar à conexão comum, clique em **Desativar** no WireGuard antes de parar os containers.

Se um nome interno falhar num computador com Wi-Fi e Ethernet ativos, veja a [verificação do DNS e as instruções para administradores](https://github.com/Miranda3000-CPU/forti-ikev2-linux/blob/main/docs/SYSTEM.md).
