English version: [Security](EN-Security)

Esta página mostra o que o StarFlix protege sozinho, o que **não** protege e o que fazer antes de abrir o servidor para fora da sua rede. O desenho do StarFlix parte de uma rede doméstica confiável; ao expô-lo à internet, parte da proteção passa a ser sua.

## Antes de começar

- Acesso `sudo` ao servidor e ao proxy reverso, se houver ([Servidor e Rede](Servidor-e-Rede))
- Saber qual é o seu caso: **só rede local**, **VPN** ou **internet aberta**

## O que o StarFlix faz

| Área | Como funciona |
|-|-|
| **Senhas** | Guardadas só como **hash com sal** (Werkzeug); nunca em texto puro |
| **Sessão** | Cookie `starflix_session`, `HttpOnly`, `SameSite=Lax`, válido por **30 dias**, assinado com a chave de `STARFLIX_SECRET` ou de `data/secret.key` (permissão `600`) |
| **Login** | **5 erros seguidos** bloqueiam o endereço IP por **5 minutos** (também na troca de senha) |
| **Aparelhos (TV e celular)** | Token próprio por aparelho; o banco guarda **só o hash** ([Pareamento e Aparelhos](Pareamento-e-Aparelhos)) |
| **Códigos de pareamento** | Código da TV de **6 caracteres**, válido **10 minutos**; QR do celular válido **60 segundos**; link do celular **24 horas**; todos de **uso único** |
| **Tentativas de pareamento** | No máximo **10 códigos errados por 10 minutos**, por IP |
| **Acesso às bibliotecas** | Toda capa, vídeo e página confere se a conta tem acesso à biblioteca ([Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)) |
| **Administração** | Telas de administrador respondem **403** para quem não é administrador |
| **Backups** | Gravados com permissão `600` ([Backup e Restauração](Backup-e-Restauração)) |
| **Seus vídeos** | O StarFlix não tem função que **apague** arquivos de vídeo; só mexe nos dados dele (`data/`), nas legendas baixadas e nas versões otimizadas |

## O que o StarFlix **não** faz

| Ponto | Consequência |
|-|-|
| **Não tem HTTPS embutido** | O tráfego, incluindo a senha, vai em texto puro. Para acesso de fora, coloque um proxy com HTTPS ([Servidor e Rede](Servidor-e-Rede#proxy-reverso-e-https)) |
| **O cookie não tem o atributo `Secure`** | Se o site também responder em HTTP, o navegador pode mandar o cookie sem criptografia. Feche a porta HTTP do proxy ou redirecione para HTTPS |
| **Senha mínima de 4 caracteres** | Sem regra de complexidade. Use senhas longas, principalmente em contas de administrador |
| **Bloqueio de login é por IP e fica só na memória** | Atrás de proxy, **todos** chegam com o IP do proxy: 5 erros de qualquer pessoa bloqueiam **todo mundo** por 5 minutos. Reiniciar o serviço zera a contagem |
| **Sem token CSRF** | A proteção contra pedidos forjados é o `SameSite=Lax` do cookie |
| **Nenhum aviso de versão nova** | O app não avisa de atualizações de segurança: acompanhe ([Atualização](Atualização)) |
| **Sem autenticação de dois fatores** | Só usuário e senha |

## Quem enxerga o quê, sem login

Poucas rotas respondem sem conta:

| Rota | O que mostra |
|-|-|
| `/login` e `/setup` | Tela de entrada; **`/setup` só funciona enquanto não existe nenhum usuário** |
| `/health` | `status: ok` e um identificador da partida do servidor |
| `/api/server-info` | **Nome** do servidor, **versão**, **porta**, endereço externo e endereços locais, e se o mDNS está ligado. Aceita pedidos de qualquer site (CORS aberto) e limita a **60 pedidos por minuto por IP** |
| Telas de pareamento (`/tv`, `/phone`, códigos) | Só o necessário para parear, com os limites acima |

> [!WARNING]
> Quem alcança a porta vê a **versão** do servidor em `/api/server-info`. Mantenha o StarFlix atualizado e evite deixar a porta direta aberta na internet.

## Ao instalar: crie o administrador logo

Em um servidor novo, o **primeiro acesso a `/setup` vira o administrador**. Se a porta já estiver exposta antes disso, outra pessoa pode chegar primeiro.

1. Instale com a porta **fechada para fora** (só a rede local)
2. Abra `/setup` e crie o administrador com uma senha forte
3. Só então publique o servidor, se for o caso

## Antes de expor para a internet

A ordem do mais seguro para o menos seguro:

| Opção | Quando usar | Observação |
|-|-|-|
| **VPN** (WireGuard, Tailscale ou similar) | Só você e a família | A porta do StarFlix nunca fica pública |
| **Túnel** (Cloudflare Tunnel e similares) | Sem abrir portas no roteador | O túnel faz o HTTPS; o IP que o StarFlix vê é o do túnel |
| **Proxy reverso com HTTPS** | Domínio próprio | Veja a lista abaixo |

Com proxy reverso:

1. **HTTPS** com certificado válido; redirecione HTTP para HTTPS
2. **Firewall**: bloqueie a porta do StarFlix para fora e deixe o proxy no mesmo servidor apontando para `127.0.0.1` ([Servidor e Rede](Servidor-e-Rede#proxy-reverso-e-https))
3. **Limite de tentativas no próprio proxy**, já que o bloqueio do StarFlix vale para todos juntos. Em nginx:

```nginx
limit_req_zone $binary_remote_addr zone=starflix_login:10m rate=5r/m;

location = /login {
    limit_req zone=starflix_login burst=5 nodelay;
    proxy_pass http://127.0.0.1:32000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
}
```

4. Informe o endereço externo em **Configurações → Servidor** para o QR dos apps apontar para o endereço certo
5. Use senhas longas e únicas, principalmente nas contas de administrador

> [!NOTE]
> O StarFlix usa `X-Forwarded-Proto` e `X-Forwarded-Host` para montar o endereço dos pareamentos. Ele **não** lê `X-Forwarded-For`: o IP do bloqueio de login é sempre o do proxy.

## Contas, sessões e aparelhos

| Situação | O que fazer |
|-|-|
| Trocar a **própria** senha | Marque **Saia dos dispositivos conectados após alterar a senha** para encerrar as outras sessões |
| Trocar a senha **de outra pessoa** (Configurações → Usuários) | **Não** encerra as sessões dela. Para derrubá-las, a pessoa troca a senha marcando a opção acima, ou o administrador apaga a conta |
| Suspeita de cookie roubado | Troque a senha com a opção de sair dos outros dispositivos |
| Todos precisam sair | Troque `STARFLIX_SECRET` (ou apague `data/secret.key`) e reinicie: todas as sessões caem ([Configuração](Configuração)) |
| TV ou celular perdido | Em `/tv` ou `/phone`, clique em **Revogar** ao lado do aparelho |
| Pessoa não deve mais entrar | Apague a conta: sessões e aparelhos dela deixam de valer |

> [!IMPORTANT]
> Trocar a senha **não** desconecta TVs e celulares pareados. O token do aparelho só deixa de valer quando é **revogado** ou quando o usuário é apagado ([Pareamento e Aparelhos](Pareamento-e-Aparelhos)).

## O poder de um administrador

Um administrador do StarFlix pode:

- Listar as **pastas do servidor inteiro** ao escolher a pasta de uma biblioteca (a lista mostra só nomes de pastas, não arquivos)
- Alterar chaves de API, porta, endereço e configurações do servidor
- Restaurar um backup e reiniciar o servidor
- Criar, alterar e apagar contas

Conceda **Administrador** só a quem precisa ([Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)).

## Chaves, backups e arquivos sensíveis

| Item | Onde | Cuidado |
|-|-|-|
| Chaves de API (TMDB, TheTVDB, OMDb, SubDL) | No banco `starflix.db` e, portanto, em **todo backup** | Guarde as cópias fora do alcance de terceiros |
| Segredo das sessões | `data/secret.key` (`600`) ou `STARFLIX_SECRET` | Quem o tiver forja sessões. Nunca o publique |
| `scripts/.env` | Pasta da instalação | Pode conter `STARFLIX_SECRET`: `sudo chmod 600 scripts/.env` |
| Backups baixados | Sua máquina | Contêm usuários, hashes de senha e chaves de API |
| Repositório ou capturas de tela | Onde você publicar | Não mostre o `.env`, o endereço externo nem os QR de pareamento |

## O serviço roda como root

A unidade `starflix.service` do instalador **não define `User=`**: o servidor, e com ele o `ffmpeg`, roda como **root**. Isso facilita o acesso a qualquer pasta de vídeo, mas aumenta o estrago de uma falha. Se você quiser reduzir o risco, rode como um usuário próprio:

1. Crie o usuário e entregue a ele a pasta da instalação e os dados:

```bash
sudo useradd --system --home /data/starflix --shell /usr/sbin/nologin starflix
```

```bash
sudo chown -R starflix:starflix /data/starflix
```

2. Garanta que esse usuário **leia** as pastas dos vídeos e **escreva** nelas, se quiser baixar legendas do SubDL (o `.srt` é gravado ao lado do vídeo)
3. Informe o usuário na unidade, sem mexer no arquivo original:

```bash
sudo systemctl edit starflix
```

```ini
[Service]
User=starflix
Group=starflix
```

4. Reinicie e confira o log:

```bash
sudo systemctl restart starflix
```

```bash
sudo journalctl -u starflix -n 50
```

> [!WARNING]
> Depois de trocar o usuário, teste um exame de biblioteca, uma reprodução e um backup. Falhas de permissão aparecem no log como erros de acesso a arquivo.

## Verificação

- [ ] A conta de administrador tem senha forte e `/setup` redireciona para `/`
- [ ] A porta do StarFlix não responde a partir da internet (só o proxy ou a VPN)
- [ ] O endereço externo abre em **HTTPS** e o HTTP redireciona
- [ ] `/login` no proxy limita tentativas (tentativas em excesso recebem 503)
- [ ] `ls -l /data/starflix/data/secret.key` mostra `-rw-------`
- [ ] Revogar uma TV de teste em `/tv` a devolve à tela de código

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| **Muitas tentativas. Aguarde alguns minutos.** para todo mundo | Bloqueio por IP atrás de proxy (todos usam o IP do proxy) | Aguarde 5 minutos ou reinicie o serviço; ponha limite de tentativas no proxy |
| **Muitas tentativas erradas** no pareamento | Mais de 10 códigos errados em 10 minutos no mesmo IP | Aguarde 10 minutos e confira o código na tela da TV |
| A pessoa continua logada depois de eu trocar a senha dela | A troca pela tela **Usuários** não encerra sessões | Ela troca a senha com a opção de sair dos outros dispositivos |
| O app aceita conectar por `http://` | O app Android permite HTTP, para funcionar em rede local | Use HTTPS no endereço externo e deixe o HTTP só para a LAN |
| Outra pessoa criou o administrador | `/setup` ficou exposto antes do primeiro acesso | Pare o serviço, restaure um backup anterior ao acesso indevido e crie o administrador com a porta fechada ([Backup e Restauração](Backup-e-Restauração)) |
| Erros de permissão depois de trocar o `User=` | O novo usuário não lê os vídeos ou não escreve em `data/` | Ajuste dono e permissões; veja o `journalctl` |

## Próximos passos

[Servidor e Rede](Servidor-e-Rede) · [Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso) · [Pareamento e Aparelhos](Pareamento-e-Aparelhos) · [Configuração](Configuração) · [Backup e Restauração](Backup-e-Restauração) · [Atualização](Atualização) · [Monitoramento e Logs](Monitoramento-e-Logs)
