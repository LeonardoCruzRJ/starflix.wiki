English version: [Server and Network](EN-Server-and-Network)

Defina como os navegadores e os apps Android encontram o StarFlix: porta, nome, endereço externo, descoberta automática (mDNS), proxy reverso com HTTPS e firewall. Tudo isso é feito em **Configurações → Servidor**, exceto proxy e firewall, que ficam fora do StarFlix.

## Antes de começar

- Entrar como **administrador** (a tela **Servidor** só abre para administradores)
- Saber se o acesso será só dentro de casa ou também pela internet

## Como o StarFlix escuta na rede

| Item | Valor |
|-|-|
| Protocolo | **HTTP** puro (não há HTTPS embutido; veja [Proxy reverso e HTTPS](#proxy-reverso-e-https)) |
| Interfaces | Todas (`0.0.0.0`), IPv4 |
| Porta | `32000` por padrão, alterável na tela **Servidor** |
| Descoberta | Anúncio mDNS `_starflix._tcp.local.` (opcional, ligado por padrão) |

Site, API, transmissão de vídeo e apps usam a **mesma porta**.

## Configurações → Servidor

| Campo | O que faz |
|-|-|
| **Nome do servidor** | Aparece nos apps e no anúncio mDNS. Até 60 caracteres; vazio volta para `StarFlix` |
| **Endereço externo** | Endereço pelo qual os apps **fora de casa** chegam ao servidor. Também vai nos QR codes e links de pareamento |
| **Porta** | Porta do servidor (1024 a 65535) |
| **Anunciar o servidor na rede local (mDNS)** | Permite que os apps achem o servidor sozinhos na rede local |
| **Endereços na rede local** | Lista detectada pelo servidor (`http://IP:PORTA`), só para consulta |
| **Identificador do servidor** | Código fixo gerado na primeira leitura; os apps o usam para reconhecer este servidor em qualquer endereço |

### Endereço externo

Digite o domínio ou IP; o StarFlix normaliza o texto ao salvar. Regras:

- Aceita `http` ou `https`, domínio ou IP, e `:porta` opcional. **Sem caminho** (nada depois do endereço), sem usuário e sem senha
- Sem esquema, o StarFlix escolhe: `http` para IP, `localhost`, `.local`, `.lan` ou quando há porta; `https` para domínio sem porta
- A barra final e a porta padrão (80 em `http`, 443 em `https`) são removidas

| Digitado | Salvo |
|-|-|
| `filmes.exemplo.com` | `https://filmes.exemplo.com` |
| `200.10.20.30:32000` | `http://200.10.20.30:32000` |
| `https://filmes.exemplo.com:443/` | `https://filmes.exemplo.com` |

O botão **Testar** consulta `/api/server-info` no endereço informado e diz se alcançou **este** servidor, **outro** StarFlix, algo que não é StarFlix, ou nada. O teste parte do **seu navegador**: se a página do StarFlix estiver em `https`, o navegador não testa um endereço `http`.

> [!IMPORTANT]
> Sem endereço externo, os apps fora de casa não encontram o servidor. Com um endereço de rede local (por exemplo `192.168.0.10`), a tela avisa que apps fora de casa não o alcançarão. Use um domínio ou IP público.

Quando o endereço externo está em branco, QR codes e links do celular usam o endereço que o navegador usou para abrir a tela.

### Porta

1. Em **Configurações → Servidor**, informe a nova porta e salve.
2. O StarFlix confere se a porta está livre. Em uso, a tela recusa e informa.
3. Com a porta aceita, o servidor **reinicia sozinho** em cerca de 2 segundos, sem passar pelo systemd, e abre na porta nova.

> [!WARNING]
> Depois de trocar a porta, atualize o **firewall**, o **redirecionamento do roteador**, o proxy reverso e o endereço externo. A aba do navegador também precisa ser aberta de novo no endereço novo.

A porta fica salva no banco de dados, **não** em variável de ambiente (veja [Configuração](Configuração)).

### Descoberta automática (mDNS)

Com o interruptor ligado, o StarFlix anuncia `_starflix._tcp.local.` na rede local, com identificador, nome e versão. Os apps Android usam esse anúncio para achar o servidor sem digitar nada.

| Detalhe | Comportamento |
|-|-|
| Endereços anunciados | IPv4 da máquina, sem `127.x`, link-local e interfaces `docker*`, `br-*`, `veth*`, `virbr*` |
| Reavaliação | A cada 5 minutos (IP novo por DHCP, interruptor alterado) e na hora ao salvar a tela |
| Dependência | Biblioteca Python `zeroconf` (já em `requirements.txt`) |
| Falhas | Silenciosas: o servidor sobe normalmente, e o motivo vai para o log |

mDNS usa multicast (UDP 5353) e **não atravessa** roteadores nem redes diferentes. Se não funcionar, os apps ainda conectam pelo endereço externo, por QR code, por link ou digitando o endereço ([App Android](App-Android)).

## Proxy reverso e HTTPS

O StarFlix não gera certificados nem fala HTTPS. Para HTTPS e um domínio, coloque um proxy reverso (Caddy, nginx etc.) na frente e aponte-o para a porta do StarFlix.

Caddy, com certificado automático:

```text
filmes.exemplo.com {
    reverse_proxy 127.0.0.1:32000
}
```

nginx (exemplo; o trecho de certificado fica por sua conta):

```text
location / {
    proxy_pass http://127.0.0.1:32000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
    proxy_buffering off;
    proxy_read_timeout 300s;
}
```

O proxy precisa repassar `Host`, `X-Forwarded-Proto` e `X-Forwarded-Host`: o pareamento de TV usa esses cabeçalhos para montar o endereço público. Depois, em **Configurações → Servidor**, informe o endereço externo (`https://filmes.exemplo.com`).

> [!IMPORTANT]
> **Atrás de proxy, todos os acessos chegam com o IP do proxy.** O StarFlix não lê `X-Forwarded-For`, e os limites por IP passam a valer para **todos juntos**: o bloqueio de login (5 erros seguidos bloqueiam por 5 minutos), os limites de pedidos de código de TV e de `/api/server-info` (60 por minuto). Uma pessoa errando a senha pode bloquear o login de todos por 5 minutos. Veja [Segurança](Segurança).

> [!TIP]
> O StarFlix escuta em todas as interfaces mesmo com proxy. Para que só o proxy chegue a ele, bloqueie a porta para fora no firewall e mantenha o proxy no mesmo servidor, apontando para `127.0.0.1`.

## Firewall

Com `ufw`, libere a porta do StarFlix (ou só a do proxy, se usar proxy):

```bash
sudo ufw allow 32000/tcp
```

Para o mDNS funcionar, a rede precisa permitir multicast e o servidor deve aceitar UDP 5353 de entrada:

```bash
sudo ufw allow 5353/udp
```

Para acesso pela internet, redirecione no roteador a porta pública para a porta do servidor (ou para 443, no caso do proxy).

## Verificação

Porta em escuta:

```bash
ss -ltnp | grep 32000
```

O que o servidor informa aos apps (endereço externo, endereços locais, versão):

```bash
curl -s http://127.0.0.1:32000/api/server-info
```

```json
{"app":"starflix","id":"…","mdns":true,"name":"StarFlix","port":32000,"urls":{"external":"https://filmes.exemplo.com","local":["http://192.168.0.10:32000"]},"version":"1.0.697"}
```

Anúncio mDNS, a partir de outro computador da rede (requer o pacote `avahi-utils`):

```bash
avahi-browse -rt _starflix._tcp
```

O log registra o anúncio ou o motivo da falha:

```bash
journalctl -u starflix | grep mDNS
```

## Problemas comuns

| Sintoma | Causa | O que fazer |
|-|-|-|
| Página não abre de outro computador | Firewall ou porta diferente | Libere a porta e confira `ss -ltnp \| grep 32000` |
| Ao salvar a porta: "porta em uso" | Outro programa usa a porta | Escolha outra ou pare o outro programa |
| Depois de trocar a porta, o site não abre | O navegador ainda aponta para a porta antiga | Abra `http://IP:NOVA-PORTA` |
| App não acha o servidor sozinho | mDNS desligado, sem multicast, outra sub-rede ou `zeroconf` ausente | Ligue o interruptor, confira `journalctl -u starflix \| grep mDNS` e use endereço, QR ou link |
| Apps fora de casa não conectam | Sem endereço externo, ou endereço de rede local | Informe um domínio ou IP público em **Servidor** e libere a porta no roteador |
| **Testar** diz "não foi possível alcançar" | Endereço errado, porta fechada ou DNS sem apontar | Teste com `curl -s ENDERECO/api/server-info` de fora da rede |
| **Testar** diz que não testa `http` a partir de `https` | Bloqueio do navegador | Abra o StarFlix por `http` para testar, ou teste com `curl` |
| TV ou celular pareia com endereço errado atrás de proxy | Proxy não repassa `Host`/`X-Forwarded-*` | Ajuste os cabeçalhos no proxy |
| Login bloqueado para todos atrás de proxy | Limite por IP vendo só o IP do proxy | Aguarde 5 minutos; veja [Segurança](Segurança) |
| Aviso "este endereço é de rede local" | Endereço externo privado (`192.168.x.x`, `.local`, `.lan`) | Use o endereço de acesso pela internet |

## Próximos passos

[Bibliotecas](Bibliotecas) · [App Android](App-Android) · [Segurança](Segurança)
