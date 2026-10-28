English version: [Backup and Restore](EN-Backup-and-Restore)

O StarFlix guarda uma cópia do **banco de dados** e das **fotos de perfil** em um `.zip`, automaticamente a cada 7 dias, e restaura qualquer uma delas pelo site ou pela linha de comando. Esta página explica o que entra e o que fica de fora, como configurar, como restaurar e como se proteger de uma restauração que dá errado.

## Antes de começar

- Conta de **administrador** para tudo o que está no site (**Configurações → Painel**)
- Espaço livre em `data/backups` para os `.zip` (o tamanho depende só do banco e das fotos, não dos vídeos)
- Para restaurar pela linha de comando, acesso `sudo` ao servidor ([Instalação](Instalação))

## O que entra no backup

| Entra | Onde fica no servidor | O que contém |
|-|-|-|
| `starflix.db` | `data/starflix.db` | Usuários, perfis, bibliotecas, itens, progresso, Minha Lista, avaliações, coleções e listas, **chaves de API**, configurações do site e **pareamentos** de TV e celular |
| `avatars/` | `data/avatars/` | Fotos de perfil |

## O que **não** entra

| Fica de fora | Onde fica | Consequência depois de restaurar |
|-|-|-|
| Vídeos | As pastas das bibliotecas | Nunca fazem parte do backup. Faça cópia deles à parte |
| Capas, fundos, logos, fotos do elenco e imagens enviadas por você | `data/posters/` | Aparecem em branco, com o título, até serem baixadas de novo ([abaixo](#restaurar-sem-as-capas)) |
| Logo e animação de abertura personalizados | `data/branding/` | Voltam ao padrão até você enviar de novo ([Personalização](Personalização)) |
| Versões otimizadas | `data/optimized/` | São geradas de novo ([Versões Otimizadas](Versões-Otimizadas)) |
| Miniaturas da barra de progresso | `data/trickplay/` | Voltam com **Gerar miniaturas** ([Miniaturas na Barra](Miniaturas-na-Barra)) |
| Sessões de transcode e legendas convertidas (`.vtt`) em cache | `data/transcode/`, `data/subs/` | São refeitas ao assistir |
| Chave dos cookies de login | `data/secret.key` | Em um servidor novo, todos entram de novo (as TVs e os celulares pareados continuam, pois o pareamento está no banco) |
| Variáveis de ambiente | `scripts/.env` | Copie o arquivo à parte ([Configuração](Configuração)) |

> [!WARNING]
> O backup contém as **chaves de API** (TMDB, TheTVDB, OMDb, SubDL). O StarFlix grava o `.zip` com permissão `600` (só o dono lê). Guarde as cópias que baixar em lugar seguro e não as publique ([Segurança](Segurança)).

## Backup automático

O servidor confere **de hora em hora** (e ao iniciar) se passaram dias demais desde o último backup:

| Situação | O que acontece |
|-|-|
| Passaram **7 dias** (padrão) desde o último | Faz um backup |
| O servidor ficou desligado e o prazo venceu | Faz um backup logo depois de iniciar |
| Nunca houve backup | Faz um na próxima verificação (em até 1 hora) |
| Há um exame de biblioteca em andamento | **Adia** e tenta de novo na verificação seguinte |
| O backup falha | O motivo vai para o log e a verificação seguinte tenta de novo |

- O backup é feito **sem parar o servidor**: o StarFlix tira uma cópia consistente do banco e confere a integridade dela antes de empacotar. Se a conferência falhar, o backup é descartado
- O arquivo se chama `starflix-AAAAMMDD-HHMMSS.zip`, em `data/backups/`
- Ao passar da quantidade a guardar, os **mais antigos** são apagados

> [!NOTE]
> A verificação de hora em hora faz parte do mesmo laço periódico do servidor. Com `STARFLIX_TRANSCODE_CLEAN_INTERVAL=0`, esse laço para e o backup automático **também** ([Configuração](Configuração)).

## Configurar e fazer backup no site

Em **Configurações → Painel**, no cartão **Backup**:

| Controle | Efeito |
|-|-|
| **Fazer backup agora** | Faz um backup em segundo plano. Com um em andamento: **Já há um backup em andamento.** |
| **A cada** *N* **dias (0 desabilita)** | Intervalo do backup automático. De **0** a **365**; **0** desliga |
| **Guardar** *N* | Quantos backups manter. De **1** a **30**; padrão **4** |
| **Salvar** | Grava as duas opções. **Salvo.** confirma |

O texto do cartão mostra **Último:** (data e tamanho) e **Próximo:** (data prevista, **desligado** ou **na próxima verificação (até 1 h)**). Cada backup da lista tem **Restaurar**, **Baixar** e **Apagar**.

> [!IMPORTANT]
> Ao **diminuir** o valor de **Guardar** e salvar, os backups que passam do limite são **apagados na hora**. Baixe os que quiser antes.

Valores fora das faixas mostram **Dias: 0 a 365 (0 desliga). Guardar: 1 a 30.**

### Copiar para fora do servidor

Um backup que fica só no próprio servidor se perde junto com ele. Baixe pelo botão **Baixar** ou copie pelo terminal:

```bash
scp usuario@servidor:/data/starflix/data/backups/starflix-AAAAMMDD-HHMMSS.zip .
```

## Restaurar pelo site

1. Em **Configurações → Painel**, clique em **Restaurar** ao lado do backup
2. Leia o aviso e confirme em **Restaurar**: o servidor vai reiniciar e o banco e as fotos de perfil atuais serão substituídos
3. Aparece **Aguarde, restaurando backup…**; o StarFlix confere o backup, restaura e volta sozinho
4. Quando o servidor volta, a página recarrega

- O botão **Restaurar** fica desativado enquanto há um backup em andamento
- Se o servidor demorar mais de **3 minutos**, aparece **O servidor está demorando para voltar. Aguarde um pouco e recarregue a página.** com o botão **Recarregar**
- Se a restauração falhar, a tela mostra o motivo no cartão de backup (veja [Problemas comuns](#problemas-comuns))

> [!NOTE]
> Restaurar pelo site só funciona quando o servidor foi iniciado por `run.py`, que é o caso do serviço systemd do instalador. Em outro modo de execução aparece **Restaurar pelo site só funciona com o servidor iniciado por run.py (serviço). Use a linha de comando.**

## Restaurar pela linha de comando

Use quando o site não abre, em um servidor novo ou para um `.zip` que está fora de `data/backups/`.

1. Pare o serviço:

```bash
sudo systemctl stop starflix
```

2. Entre na pasta da instalação:

```bash
cd /data/starflix
```

3. Restaure (troque pelo caminho do seu `.zip`):

```bash
sudo python3 scripts/restore_backup.py data/backups/starflix-AAAAMMDD-HHMMSS.zip
```

4. Inicie o serviço:

```bash
sudo systemctl start starflix
```

Saída esperada do passo 3:

```
Restaurado: banco e 3 foto(s) de perfil.
Backup de segurança do estado anterior: /data/starflix/data/backups/starflix-AAAAMMDD-HHMMSS.zip
O banco anterior ficou em /data/starflix/data/starflix.db.antes-restore
Agora suba o servidor: sudo systemctl start starflix
```

- O script recusa rodar com o servidor ligado: **o servidor parece estar ligado (porta … responde). Pare com: sudo systemctl stop starflix**. O argumento `--force` ignora essa checagem; use só com certeza de que o servidor está parado
- Se você mudou `STARFLIX_DATA`, exporte a variável antes (o comando de terminal **não** lê o `scripts/.env`): `export STARFLIX_DATA=/outra/pasta` ([Configuração](Configuração))

## O que o StarFlix faz para proteger você

Antes de trocar qualquer arquivo, a restauração:

1. **Confere** o `.zip`: precisa ser um zip válido e íntegro, com `starflix.db` e, no máximo, arquivos dentro de `avatars/`; o banco passa por `integrity_check` e precisa ter a tabela de usuários
2. **Faz um backup de segurança do estado atual**: um `.zip` novo em `data/backups/` (aparece na lista do Painel) e uma cópia do banco em `data/starflix.db.antes-restore`
3. **Prepara tudo ao lado**, sem tocar nos arquivos atuais, e só então troca o banco e as fotos
4. **Confere o resultado**. Se **qualquer** passo depois do backup falhar, volta ao estado anterior sozinho

| Fica no servidor depois | O que é |
|-|-|
| `data/starflix.db.antes-restore` | O banco de antes da restauração |
| `data/avatars.antes-restore/` | As fotos de antes da restauração |
| Um `.zip` novo em `data/backups/` | O backup de segurança do estado de antes |

> [!IMPORTANT]
> O backup de segurança é um backup comum e **entra na rotação**: com o tempo, os backups automáticos novos o empurram para fora do limite de **Guardar**. Se quiser mantê-lo, baixe-o. Os arquivos `.antes-restore` são **substituídos** na próxima restauração.

O que foi feito **depois** do momento do backup (progresso de reprodução, itens adicionados, ajustes) some do banco restaurado; só o backup de segurança guarda esse estado.

## Restaurar sem as capas

O backup não leva `data/posters/`. Para recuperar tudo, escolha um destes caminhos:

- **Copie também a pasta**, antes de restaurar, para o servidor novo:

```bash
sudo cp -a /data/starflix/data/posters /novo/starflix/data/
```

- **Ou baixe de novo:** no menu ⋮ da biblioteca, **Atualizar todas as Informações** refaz a correspondência dos itens e baixa as imagens outra vez ([Bibliotecas](Bibliotecas)). Imagens que você enviou à mão (coleções, listas, itens editados) precisam ser enviadas de novo

## Restaurar de uma versão para outra

- Um backup de uma versão **mais antiga** pode ser restaurado em uma instalação mais nova: o servidor ajusta o banco ao iniciar
- Um backup de uma versão **mais nova** em um código **mais antigo** não é suportado. Atualize o código antes ([Atualização](Atualização))

## Verificação

- [ ] No cartão **Backup**, o texto mostra **Último:** com data e tamanho
- [ ] Existe `data/backups/starflix-AAAAMMDD-HHMMSS.zip`
- [ ] Baixar o `.zip` e abri-lo mostra `starflix.db` e a pasta `avatars/`
- [ ] Depois de restaurar, o login funciona e a biblioteca mostra os itens
- [ ] A lista de backups mostra o backup de segurança criado antes da restauração

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| **Fazer backup agora** não faz nada | Já há um backup em andamento, ou a falha foi gravada no log | Espere terminar; veja `sudo journalctl -u starflix` e procure `falha ao fazer o backup` |
| Não há backup novo depois de 7 dias | Intervalo em **0**, laço periódico desligado (`STARFLIX_TRANSCODE_CLEAN_INTERVAL=0`) ou exame de biblioteca sempre em andamento | Confira **A cada** no Painel e o `.env` |
| Os backups antigos sumiram | **Guardar** foi reduzido, ou os automáticos novos empurraram os antigos | Aumente **Guardar** e baixe os que importam |
| **O arquivo não é um zip válido.** | Arquivo errado ou download incompleto | Baixe de novo |
| **O backup não contém o banco (starflix.db).** | O zip não veio do StarFlix | Use um backup do Painel |
| **Entrada inesperada no backup: …** | O zip tem arquivo fora de `starflix.db` e `avatars/` (alguém mexeu nele) | Use o zip original, sem acrescentar nada |
| **O backup está corrompido.** | Cópia danificada | Use outro backup |
| **O banco do backup não passou na verificação de integridade.** / **O banco do backup não pôde ser lido.** | Banco do backup danificado | Use outro backup |
| **Não foi possível fazer o backup de segurança antes de restaurar. Nada foi alterado.** | Disco cheio ou sem permissão em `data/backups` | Libere espaço ou corrija a permissão e tente de novo |
| **A restauração falhou e o estado anterior foi recuperado automaticamente.** | Erro no meio da troca | Nada se perdeu; veja o log do servidor, corrija a causa e tente de novo |
| **A restauração falhou e não foi possível voltar ao estado anterior automaticamente. Restaure manualmente o backup de segurança …** | A reversão também falhou | Restaure o `.zip` de segurança indicado pela linha de comando |
| **Restaurar pelo site só funciona com o servidor iniciado por run.py (serviço).** | O servidor não roda como serviço do instalador | Restaure pela linha de comando |
| O servidor demora a voltar depois de **Restaurar** | Banco grande, ou o serviço não reiniciou | Aguarde, recarregue e, se preciso, `sudo systemctl status starflix` |
| Todas as capas ficaram em branco | `data/posters/` não entrou no backup | Veja [Restaurar sem as capas](#restaurar-sem-as-capas) |
| Os itens aparecem como **sumidos** depois de restaurar em outro servidor | As pastas das bibliotecas estão em outro caminho | Monte os vídeos no **mesmo caminho** ou edite a pasta da biblioteca ([Bibliotecas](Bibliotecas)) |

## Próximos passos

[Atualização](Atualização) · [Migração para Outro Servidor](Migração-para-Outro-Servidor) · [Segurança](Segurança) · [Configuração](Configuração) · [Bibliotecas](Bibliotecas) · [Versões Otimizadas](Versões-Otimizadas) · [Solução de Problemas](Solução-de-Problemas)
