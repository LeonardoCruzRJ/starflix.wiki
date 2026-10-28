English version: [FAQ](EN-FAQ)

Respostas curtas para as dúvidas mais frequentes sobre o StarFlix, com link para a página que explica cada assunto por inteiro. Para erros e mensagens, veja [Solução de Problemas](Solução-de-Problemas).

## Antes de começar

- Saber a versão que você usa: ela aparece em `/api/server-info` e é a mesma do app ([Atualizar o App](Atualizar-o-App))

## Geral

### O que é o StarFlix?

Um servidor de vídeo próprio, local, para Linux, com visual estilo Plex. Ele organiza os vídeos de pastas do servidor em bibliotecas e os toca no navegador e nos apps Android ([Home](Home)).

### O StarFlix roda em Windows, macOS ou Docker?

Não há instalação documentada para eles. O servidor é para **Linux**: o [instalador](Instalação) exige Debian ou Ubuntu com systemd; em outras distribuições, use a [Instalação Manual](Instalação-Manual) ([Requisitos](Requisitos)).

### Existe app para iPhone ou iPad?

Não. Os apps são só **Android** (celular e Android TV/Google TV), com Android 7.0 ou mais novo. No iPhone, iPad e computador, use o site pelo navegador ([App Android](App-Android)).

### Que formatos de vídeo o StarFlix aceita?

`.mp4`, `.mkv`, `.avi`, `.mov`, `.webm`, `.m4v`, `.wmv`, `.ts`, `.flv`, `.mpg` e `.mpeg` ([Bibliotecas](Bibliotecas)).

### Preciso pagar ou criar conta em algum serviço?

O StarFlix não pede conta própria. Para capas, sinopses e legendas, ele usa agentes externos (TMDB, TheTVDB, OMDb, SubDL), cada um com a **sua chave de API**. Sem a chave do TMDB, nada é identificado e os itens aparecem só com o título do arquivo ([Agentes de Metadados](Agentes-de-Metadados)).

## Instalação e atualização

### Como atualizo o servidor?

Rode o instalador de novo: ele atualiza o código e preserva o seu `data/` ([Atualização](Atualização)).

### O StarFlix avisa quando sai versão nova?

Não. Acompanhe o repositório e use [Atualização](Atualização) para atualizar.

### Posso mudar a porta 32000?

Sim, em **Configurações → Servidor**, de 1024 a 65535 ([Servidor e Rede](Servidor-e-Rede)).

## Bibliotecas e nomes

### Por que meu filme apareceu com a capa de outro?

Quase sempre falta o ano no nome do arquivo ou há homônimo. Use `Título (Ano)` e **Corrigir Correspondência…** no item ([Nomes de Arquivos](Nomes-de-Arquivos)).

### O StarFlix apaga ou renomeia meus arquivos de vídeo?

Não. Ele só mexe nos próprios dados (`data/`), nas legendas baixadas e nas versões otimizadas ([Segurança](Segurança)).

## Reprodução

### Por que o vídeo demora a começar ou engasga?

Provavelmente o servidor está **transcodificando**. O transcode usa só CPU (o StarFlix não usa GPU). Prefira direct play, reduza a **Altura máxima na conversão** ou gere uma versão otimizada ([Reprodução](Reprodução), [Desempenho e Ajustes](Desempenho-e-Ajustes), [Versões Otimizadas](Versões-Otimizadas)).

### Por que o botão Pular abertura não aparece?

O item não tem marcador (a detecção automática precisa do `fpcalc`) ou a sua preferência está em **Nunca** ([Pular Abertura e Créditos](Pular-Abertura-e-Créditos)).

### De onde vêm as legendas?

De arquivos `.srt` ao lado do vídeo, das faixas embutidas (só de texto) e do SubDL, com a chave cadastrada ([Legendas](Legendas)).

## Usuários e acesso

### Qual a diferença entre conta, perfil e acesso?

**Conta** é o login e a senha; **perfil** é quem está assistindo (cada um com seu progresso e suas listas); **acesso** define quais bibliotecas a conta vê ([Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)).

### Esqueci a senha do administrador. E agora?

Outro administrador troca a senha em **Configurações → Usuários → Editar**. Se for o **único** administrador, não há comando oficial: veja o procedimento manual em [Esqueci a senha](Usuários-Perfis-e-Acesso#esqueci-a-senha).

## Acesso de fora de casa

### Posso acessar o StarFlix pela internet?

Pode, mas o StarFlix **não tem HTTPS embutido**. Use um proxy reverso com HTTPS e leia [Segurança](Segurança) antes de expor a porta ([Servidor e Rede](Servidor-e-Rede)).

## Backup

### O backup guarda tudo?

Não: o `.zip` guarda só o banco (`starflix.db`) e os avatares. Capas, legendas e versões otimizadas ficam fora ([Backup e Restauração](Backup-e-Restauração)).

## Verificação

Se a resposta não resolveu, siga o [diagnóstico rápido](Solução-de-Problemas#diagnóstico-rápido).

## Próximos passos

- [Solução de Problemas](Solução-de-Problemas)
- [Glossário](Glossário)
