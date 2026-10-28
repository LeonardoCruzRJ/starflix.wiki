English version: [Getting Started](EN-Getting-Started)

Do navegador aberto até o primeiro filme tocando: criar o administrador, um perfil, a chave do TMDB e a primeira biblioteca.

## Antes de começar

- O StarFlix [instalado](Instalação) e respondendo
- Uma pasta no servidor com vídeos (`mp4`, `mkv`, `avi`, `mov`, `webm`, `m4v`, `wmv`, `ts`, `flv`, `mpg`, `mpeg`)
- (Recomendado) uma chave de API do [TMDB](https://www.themoviedb.org/settings/api), gratuita

## 1. Criar o administrador

1. Abra `http://IP-DO-SERVIDOR:32000` em um navegador da sua rede.
2. Como ainda não existe usuário, o StarFlix leva você sozinho para `/setup`.
3. Informe **usuário** e **senha** e confirme.
4. Você será levado à tela de login: entre com os dados que acabou de criar.

![Tela Criar administrador, com os campos Usuário e Senha](https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/imagens/primeiros-passos-1-setup.png)

![Tela de login do StarFlix](https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/imagens/primeiros-passos-2-login.png)

> [!IMPORTANT]
> A senha precisa ter **pelo menos 4 caracteres**, mas use uma senha forte: esta conta administra todo o servidor. A tela `/setup` só funciona enquanto **não existe nenhum usuário**; depois disso ela redireciona para o Início.

Depois de 5 tentativas de login erradas seguidas, o acesso a partir daquele endereço IP fica bloqueado por 5 minutos.

## 2. Criar um perfil

Depois do login o StarFlix pede um **perfil** (cada usuário pode ter vários; cada um guarda progresso, idioma, áudio e legenda próprios).

1. Em **Quem está assistindo?**, crie um perfil com nome (até 30 caracteres) e, se quiser, uma foto.
2. Selecione o perfil para entrar no Início.

![Tela Quem está assistindo?, ainda sem perfis](https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/imagens/primeiros-passos-3-perfis-vazio.png)

![Tela de novo perfil, com o nome preenchido e o botão Salvar](https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/imagens/primeiros-passos-4-novo-perfil.png)

![Tela Quem está assistindo? com um perfil criado](https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/imagens/primeiros-passos-5-perfis.png)

## 3. Cadastrar a chave do TMDB

Sem chave, o StarFlix lista seus vídeos, mas **sem capas, sinopses, elenco e notas**.

1. Gere uma chave em [themoviedb.org/settings/api](https://www.themoviedb.org/settings/api).
2. No StarFlix, abra **Configurações → Agentes**.
3. Cole a chave do TMDB e salve. Ela vale na hora, sem reiniciar.

![Configurações, Agentes: TMDB, TVDB, OMDB e SubDL, ainda não configurados](https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/imagens/primeiros-passos-7-agentes.png)

TheTVDB, OMDb e SubDL são opcionais; veja [Agentes de Metadados](Agentes-de-Metadados).

## 4. Criar a primeira biblioteca

1. Abra **Configurações → Bibliotecas**.

![Configurações, Bibliotecas, sem nenhuma biblioteca criada](https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/imagens/primeiros-passos-8-bibliotecas.png)
2. Clique em **Adicionar biblioteca**, escolha o **tipo** e informe a(s) pasta(s) de vídeos do servidor.

| Tipo | Use para |
|-|-|
| **Filmes** | Um arquivo por filme |
| **Séries** | Séries com episódios |
| **Outros Vídeos** | Vídeos pessoais, shows, cursos, qualquer coisa fora de filme/série |

Uma biblioteca pode ter **várias pastas**. As pastas são lidas **no servidor**, e o usuário do serviço (`root`, na instalação padrão) precisa conseguir ler todas.

3. Conclua com **Adicionar Biblioteca**. O StarFlix começa a varrer a pasta; um indicador de varredura aparece enquanto isso.

### Como nomear os arquivos

O scanner reconhece o título e o ano pelo nome do arquivo, e a temporada e o episódio pelo padrão `SxxExx`:

| Tipo | Exemplo |
|-|-|
| Filme | `Matrix (1999).mkv` |
| Série | `Nome da Série/Temporada 01/Nome da Série S01E03.mkv` |

Todas as regras estão em [Nomes de Arquivos](Nomes-de-Arquivos); antes disso, esses dois formatos já funcionam bem.

## 5. Assistir

1. Volte ao **Início**. Após a varredura e a busca de metadados, os títulos aparecem.
2. Abra um filme ou episódio e toque em **Reproduzir**.

O StarFlix escolhe sozinho entre *direct play*, *remux* e *transcode* ([Reprodução](Reprodução)).

## 6. Convidar outras pessoas

1. **Configurações → Usuários**: crie as contas.
2. **Configurações → Acesso à biblioteca**: escolha quais bibliotecas cada usuário vê.

## 7. Instalar os apps

O app para **celular** e **Android TV** é um só APK; ele encontra o servidor sozinho na rede. Veja [App Android](App-Android).

## Verificação

- [ ] Você entra no Início com o seu perfil
- [ ] **Configurações → Agentes** mostra a chave do TMDB salva
- [ ] A biblioteca aparece na barra lateral e lista os vídeos
- [ ] Um vídeo toca no navegador

## Problemas comuns

| Sintoma | Causa provável | O que fazer |
|-|-|-|
| A biblioteca fica vazia | Pasta errada, sem permissão de leitura ou nomes fora do padrão | Confira o caminho, a permissão e [Nomes de Arquivos](Nomes-de-Arquivos) |
| Títulos sem capa nem sinopse | Chave do TMDB ausente ou inválida | **Configurações → Agentes** |
| Filme associado ao título errado | O nome do arquivo é ambíguo | No menu **⋯** do item, use **Corrigir Correspondência…** |
| `Muitas tentativas`, login bloqueado | 5 senhas erradas seguidas | Aguarde 5 minutos |
| Vídeo não toca | Falta `ffmpeg`, ou codec que o navegador não suporta | [Solução de Problemas](Solução-de-Problemas) |

## Próximos passos

[Agentes de Metadados](Agentes-de-Metadados) · [Bibliotecas](Bibliotecas) · [Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso) · [App Android](App-Android)
