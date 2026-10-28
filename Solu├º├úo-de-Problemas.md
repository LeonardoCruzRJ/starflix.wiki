English version: [Troubleshooting](EN-Troubleshooting)

Esta página reúne os problemas mais comuns do StarFlix em ordem de investigação: primeiro confirmar que o servidor está de pé, depois achar o sintoma na área certa. Cada linha traz o sintoma, a causa provável e a correção, com link para a página que explica o assunto por inteiro.

## Antes de começar

- Acesso `sudo` ao servidor, para ver o log do serviço ([Monitoramento e Logs](Monitoramento-e-Logs))
- O serviço do instalador se chama `starflix` ([Instalação](Instalação))
- Conta de **administrador** para o Painel em **Configurações → Painel**

## Diagnóstico rápido

Siga na ordem; pare no primeiro passo que falhar.

1. Confira se o serviço está ativo:

```bash
sudo systemctl is-active starflix
```

Saída esperada:

```text
active
```

2. Confira se o servidor responde (troque `32000` pela porta salva em **Configurações → Servidor**):

```bash
curl -s http://127.0.0.1:32000/health
```

Saída esperada (o valor de `boot` muda a cada partida):

```text
{"boot":"a1b2c3d4e5f6","status":"ok"}
```

3. Leia as últimas linhas do log:

```bash
sudo journalctl -u starflix -n 50
```

4. Se o serviço não sobe, procure a causa no fim do log: `ValueError` indica valor inválido no `scripts/.env` ([Configuração](Configuração)); `Address already in use` indica porta ocupada ([Servidor e Rede](Servidor-e-Rede)).

## Verificação

O servidor está saudável quando `systemctl is-active` responde `active`, o `/health` devolve `status: ok` e a tela `/login` abre no navegador.

> [!TIP]
> Quando uma página do site mostra **Algo deu errado**, o servidor registrou o erro: procure `Erro não tratado em` no journal, logo antes do traceback.

## Problemas comuns

### Instalação e atualização

| Sintoma | Causa | Correção |
|-|-|-|
| `Erro: execute como root (sudo).` | O instalador rodou sem `sudo` | Rode com `sudo` ([Instalação](Instalação)) |
| `Erro: este instalador suporta Debian/Ubuntu (apt).` ou `Erro: systemd não encontrado.` | Outra distribuição, ou sistema sem systemd | Use a [Instalação Manual](Instalação-Manual) |
| `Erro: o serviço não respondeu.` | O serviço não subiu em 30 s | `journalctl -u starflix -n 50` e siga o diagnóstico acima |
| O instalador para em `git pull` | Arquivos do projeto alterados à mão | Veja [Atualização](Atualização#arquivos-alterados-localmente) |
| Interface quebrada depois de atualizar | Cache antigo do navegador | Recarregue com `Ctrl+Shift+R` |
| `error: externally-managed-environment` | O `pip` recusa instalar no Python do sistema | Use `--break-system-packages` ([Instalação Manual](Instalação-Manual)) |

### Acesso e login

| Sintoma | Causa | Correção |
|-|-|-|
| A tela de primeiro acesso (`/setup`) aparece em um servidor que já tinha usuários | O banco está vazio: `STARFLIX_DATA` aponta para outra pasta, ou a restauração não ocorreu | Pare o serviço e corrija a pasta ([Configuração](Configuração)) ou restaure o backup ([Backup e Restauração](Backup-e-Restauração)) |
| **Usuário ou senha inválidos.** | Dados digitados errados | Digite de novo; um administrador pode redefinir a senha ([Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)) |
| **Muitas tentativas. Aguarde alguns minutos.** | 5 erros seguidos bloqueiam o IP por 5 minutos | Aguarde. Atrás de proxy, o bloqueio vale para todos juntos ([Segurança](Segurança)) |
| **Sessão expirada. Entre novamente.** | A sessão venceu (30 dias) ou a chave de sessão mudou | Entre de novo ([Configuração](Configuração)) |
| **Acesso negado** | A conta não é de administrador, ou não tem acesso à biblioteca | Peça a um administrador ([Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)) |
| **Página não encontrada** em um item | O item foi removido, ou o perfil perdeu o acesso | Volte e atualize o Início |

### Bibliotecas e metadados

| Sintoma | Causa | Correção |
|-|-|-|
| Biblioteca vazia depois do exame | Pasta errada, sem permissão de leitura ou nomes fora do padrão | [Bibliotecas](Bibliotecas) e [Nomes de Arquivos](Nomes-de-Arquivos) |
| Itens só com o nome do arquivo, sem capa | Chave do TMDB ausente ou inválida | Cadastre em **Configurações → Agentes** ([Agentes de Metadados](Agentes-de-Metadados)) |
| Filme com capa ou título de outro | Nome ambíguo ou sem ano | Inclua o ano e use **Corrigir Correspondência…** |
| Episódio não aparece | Nome sem `SxxEyy` | Renomeie ([Nomes de Arquivos](Nomes-de-Arquivos)) |
| Itens sumiram depois de um exame | Arquivos apagados, movidos ou disco desmontado | Monte o disco e examine de novo |
| Metadados no idioma errado | O idioma dos metadados é do servidor, e vale a última troca | Veja [Idiomas](Idiomas) |

### Reprodução

| Sintoma | Causa | Correção |
|-|-|-|
| **ffmpeg não instalado** | O `ffmpeg` não está no `PATH` do serviço | `sudo apt install -y ffmpeg` e reinicie o serviço ([Requisitos](Requisitos)) |
| **Falha ao iniciar o transcode** | O `ffmpeg` recusou o comando (por exemplo, versão antiga) ou não gerou o primeiro trecho em 90 s | Veja a linha `[stream] falha ao iniciar …` no journal ([Reprodução](Reprodução)) |
| **Servidor ocupado: limite de transcodes simultâneos atingido** | `STARFLIX_MAX_TRANSCODES` cheio | Aumente o limite ou prefira direct play ([Desempenho e Ajustes](Desempenho-e-Ajustes)) |
| **Espaço em disco insuficiente para transcodificar** | Menos de `STARFLIX_MIN_FREE_GB` livres em `data/transcode` | Libere espaço ou reduza o limite |
| **Arquivo sem vídeo** | O arquivo só tem áudio, ou a análise não achou faixa de vídeo | Confira o arquivo e examine a biblioteca |
| O vídeo demora a começar em 4K HDR | Conversão pesada em CPU | Reduza a **Altura máxima na conversão** ou gere uma [versão otimizada](Versões-Otimizadas) |
| Cores lavadas em HDR | O `ffmpeg` não tem `tonemapx` nem `zscale`+`tonemap` | Veja [Reprodução](Reprodução#hdr-e-dolby-vision) |
| A legenda não aparece | Nome fora do padrão, ou faixa de imagem (PGS, VobSub) | Veja [Legendas](Legendas) |
| O botão **Pular abertura** não aparece | Sem marcador detectado, ou falta o `fpcalc` | Veja [Pular Abertura e Créditos](Pular-Abertura-e-Créditos) |

### Rede e apps Android

| Sintoma | Causa | Correção |
|-|-|-|
| A página não abre de outro computador | Firewall ou porta diferente | Libere a porta e confira com `ss -ltnp \| grep 32000` ([Servidor e Rede](Servidor-e-Rede)) |
| O app não acha o servidor | Outra rede, ou o roteador bloqueia mDNS | Conecte por QR, link ou endereço ([App Android](App-Android)) |
| **Este QR ou link já foi usado ou venceu** | QR e link valem uma vez e vencem | Gere outro em **Conectar Celular** ([Pareamento e Aparelhos](Pareamento-e-Aparelhos)) |
| **Código inválido ou vencido. Confira o código na tela da TV.** | O código da TV vale 10 minutos e uma vez | Digite o código atual |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` ao atualizar o app | APK assinado com outra chave | Use a `starflix.jks` original ([Atualizar o App](Atualizar-o-App)) |
| O APK não compila | SDK, licenças ou JDK ausentes | Veja [Gerar o APK](Gerar-o-APK) |

### Backup e migração

| Sintoma | Causa | Correção |
|-|-|-|
| **O arquivo não é um zip válido.** ou **O backup não contém o banco (starflix.db).** | Arquivo errado ou download incompleto | Use um backup gerado pelo Painel ([Backup e Restauração](Backup-e-Restauração)) |
| Capas em branco depois de restaurar | `data/posters/` não entra no backup | Veja [Backup e Restauração](Backup-e-Restauração#restaurar-sem-as-capas) |
| Os itens aparecem, mas não tocam, no servidor novo | O caminho dos vídeos mudou | Monte no mesmo caminho ([Migração para Outro Servidor](Migração-para-Outro-Servidor)) |

### Desempenho e disco

| Sintoma | Causa | Correção |
|-|-|-|
| Todas as reproduções engasgam juntas | Mais transcodes do que a CPU aguenta | [Desempenho e Ajustes](Desempenho-e-Ajustes) |
| `data/transcode` ou `data/trickplay` crescem sem parar | Limpeza desligada, ou muitas miniaturas | Veja [Desempenho e Ajustes](Desempenho-e-Ajustes) e [Miniaturas na Barra](Miniaturas-na-Barra) |
| O servidor fica lento durante o exame | Biblioteca grande em NAS | Aumente `STARFLIX_SCAN_INTERVAL` ou examine em horário calmo |

## Se nada resolver

Abra uma *issue* no [repositório](https://github.com/LeonardoCruzRJ/starflix/issues) com a versão do StarFlix, o trecho do log e o que você já tentou.

> [!WARNING]
> Antes de colar qualquer trecho, remova senhas, chaves de API e o conteúdo de `scripts/.env`.

## Próximos passos

- [FAQ](FAQ)
- [Monitoramento e Logs](Monitoramento-e-Logs)
- [Desempenho e Ajustes](Desempenho-e-Ajustes)
