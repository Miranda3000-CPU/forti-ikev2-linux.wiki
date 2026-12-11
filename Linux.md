# Linux — usar a interface gráfica

**Se já aparece “fortivpn” em Configurações → Rede**, o perfil já está cadastrado. Na janela de edição, a aba **WireGuard** mostra a chave privada mascarada, o MTU e o par local, normalmente `127.0.0.1:51820`. Se você fez alterações, clique em **Aplicar**; se apenas consultou o perfil, feche a janela. Na lista de conexões ou no menu de rede, **ligue o interruptor do perfil fortivpn**. Aplicar salva a configuração; a conexão começa ao ligar o perfil.

![Editor WireGuard do GNOME com o perfil fortivpn e o endereço do par local](https://raw.githubusercontent.com/wiki/Miranda3000-CPU/forti-ikev2-linux/imagens/wireguard-gnome.png)

**Em uma máquina nova:**

1. [Conecte o FortiGate e baixe fortivpn.conf](https://github.com/Miranda3000-CPU/forti-ikev2-linux/wiki/Primeiros-passos).
2. Em **Configurações → Rede**, procure a opção **Importar de arquivo** para VPN/WireGuard, se disponível nessa versão. Selecione o arquivo, salve e ligue **fortivpn**. Os nomes e a posição dos menus variam entre ambientes gráficos.
3. Use o perfil importado com **Adicionar rotas ao par** marcado. O endereço do **par** é o container local. O campo **Porta de escuta** é do cliente: deixe o valor automático do perfil importado. Não copie a porta do par para esse campo. Preserve os endereços, chaves, DNS, rotas e MTU do arquivo.
4. No painel, procure **Contato recente** e [teste um dashboard](https://github.com/Miranda3000-CPU/forti-ikev2-linux/wiki/Diagnostico). Para voltar à conexão comum, desligue **fortivpn** pelo mesmo interruptor.

Se a interface não oferecer a importação WireGuard, use as [ferramentas WireGuard para sua distribuição](https://www.wireguard.com/install/). Na pasta do arquivo, execute:

```sh
chmod 600 fortivpn.conf
sudo wg-quick up ./fortivpn.conf
```

Para desligar nessa modalidade, execute `sudo wg-quick down ./fortivpn.conf` na mesma pasta. O DNS do perfil requer `resolvconf` ou a compatibilidade correspondente do systemd-resolved. Use **um único** gerenciador para ligar o perfil; quem o ativou pelo menu pode continuar usando o menu. O comando `nmcli` é opcional.
