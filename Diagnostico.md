# Confirmar o acesso

1. No [painel local](http://127.0.0.1:8080/), confira se o FortiGate está conectado e recebeu um IP virtual. Em **Computador inteiro**, observe a hora do último contato. Um contato recente confirma que o cliente alcançou o container.
2. Abra um serviço autorizado **na URL original**. Por exemplo, se sua rede usa esses endereços, abra `http://10.64.11.2/` e `https://10.64.10.1:6464/` em abas separadas. Cada serviço mantém seu IP, porta e login. `localhost:8080` é o endereço do painel de controle.
3. Teste também um nome interno conhecido e um site público permitido pela organização. Uma página em cache não confirma que o túnel está ativo; faça uma nova requisição.

![Login do dashboard FortiGate aberto pelo endereço interno 10.64.10.1 na porta 6464](https://raw.githubusercontent.com/wiki/Miranda3000-CPU/forti-ikev2-linux/imagens/dashboard-fortigate.png)

| Sintoma | Próximo passo |
| --- | --- |
| O painel não abre | Inicie o Docker e execute `docker compose ps` na pasta do projeto. Os serviços `vpn` e `web` devem estar saudáveis. Confira `WEB_PORT` se a porta local foi personalizada. |
| O perfil não está disponível para download | Conecte o FortiGate e confira as mensagens de DNS e do túnel no painel. Cada máquina baixa o próprio perfil. |
| O painel aguarda o computador | Ative o perfil no cliente do sistema. Se os parâmetros da instalação mudaram, desative o perfil antigo e importe um novo arquivo do painel. |
| IP funciona e nome interno não | Verifique o DNS atribuído à interface WireGuard e as políticas de outros adaptadores. Consulte o [diagnóstico técnico por plataforma](https://github.com/Miranda3000-CPU/forti-ikev2-linux/blob/main/docs/SYSTEM.md). |
| HTTPS exibe aviso de certificado | A rede já pode estar acessível. O navegador habitual aplica suas regras de certificado. Use a autoridade certificadora indicada pela organização ou o perfil **Navegador VPN** para a opção de aceitar certificados internos. |
| A internet parou ao desligar o container | Desative **fortivpn no cliente do computador** para voltar à conexão comum. Em seguida, inicie o container e reconecte o FortiGate antes de reativar o perfil. |

Linux foi validado com conexão real. Os procedimentos de macOS e Windows descrevem a importação no cliente oficial; a execução nativa nessas plataformas ainda precisa de homologação.
