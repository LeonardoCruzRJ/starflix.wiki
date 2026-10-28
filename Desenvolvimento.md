English version: [Development](EN-Development)

Como preparar o ambiente, rodar o StarFlix V697 (1.0.697) em modo de desenvolvimento, executar os testes e subir a versão a cada entrega.

## Antes de começar

- Linux com Python 3.10+, `ffmpeg` e `ffprobe` ([Requisitos](Requisitos))
- O código do projeto ([Instalação Manual](Instalação-Manual)) e o mapa de pastas ([Estrutura do Projeto](Estrutura-do-Projeto))
- Para o app Android: JDK 17 e Android SDK ([Gerar o APK](Gerar-o-APK))

> [!WARNING]
> Se o StarFlix já roda como serviço na mesma máquina, não aponte o ambiente de desenvolvimento para a mesma pasta `data/`: o banco, as chaves de API e os backups são os de produção.

## 1. Instalar as dependências

```bash
pip3 install --break-system-packages -r requirements.txt
```

Se o seu `pip` não reconhecer `--break-system-packages` (versões antigas, como a do Ubuntu 22.04), rode o comando sem a opção.

As dependências são Flask (3.x), `requests`, `waitress`, `zeroconf` e `segno`.

## 2. Rodar com dados separados

Aponte `STARFLIX_DATA` para uma pasta de teste. O servidor cria as subpastas que faltam.

```bash
STARFLIX_DATA=/tmp/starflix-dev python3 run.py
```

O `run.py` inicia o servidor com `waitress` em `0.0.0.0`, na porta salva em Configurações → Servidor (padrão **32000**). Não existe variável de ambiente para a porta; se o serviço real já ocupa a 32000, troque a porta pela própria tela de Configurações → Servidor do ambiente de teste ([Servidor e Rede](Servidor-e-Rede)).

Variáveis úteis no desenvolvimento (lista completa em [Configuração](Configuração)):

| Variável | Para que serve no desenvolvimento |
|-|-|
| `STARFLIX_DATA` | Pasta de dados separada da produção |
| `STARFLIX_SCAN_INTERVAL` | `0` desliga a varredura automática |
| `STARFLIX_SECRET` | Fixa a chave das sessões (senão vale `data/secret.key`) |
| `STARFLIX_THREADS` | Número de threads do `waitress` (padrão 64) |

Na primeira abertura, crie o administrador em `/setup` ([Primeiros Passos](Primeiros-Passos)).

> [!NOTE]
> O servidor serve `web/static/` com um parâmetro `?v=` baseado na data do arquivo. Depois de mexer em CSS ou JavaScript, recarregar a página basta; mudanças em Python exigem reiniciar o `run.py`.

## 3. Executar os testes

### Teste de fumaça

```bash
python3 scripts/smoke_test.py
```

O script percorre o fluxo completo (setup, login, perfil, biblioteca, varredura, busca, progresso) e as funções adicionadas depois, com mais de 700 verificações. Ele:

- usa uma pasta temporária como `STARFLIX_DATA` e **não toca em `data/`**;
- zera as chaves TMDB e TVDB, então não depende de internet;
- usa o cliente de teste do Flask e gera vídeos curtos com o `ffmpeg`; sem `ffmpeg`, cria arquivos falsos e a leitura de mídia fica com erro;
- imprime `OK` ou `FALHA` por verificação e, no fim, `PASSOU` ou `FALHOU` com a lista dos nomes que falharam.

O código de saída é `0` quando tudo passa e `1` quando algo falha.

### Conferência de idiomas

```bash
python3 scripts/i18n_check.py
```

Confere chaves, variáveis, plurais, chaves sem uso e textos fixos em português no código. Use `--only PARTE` para rodar uma parte e `-v` para mais detalhes. Saída `1` indica que achou algo ([Traduzir o StarFlix](Traduzir-o-StarFlix)).

```bash
python3 scripts/i18n_build.py --check
```

Sai com `1` se os `strings.xml` do Android gerados diferirem dos catálogos. Sem o `--check`, o script regrava os arquivos.

> [!NOTE]
> Não há teste automático para o app Android. Compile com `scripts/build_apk.sh` e valide no aparelho ([Gerar o APK](Gerar-o-APK)).

## 4. Seguir as convenções do código

| Convenção | Regra |
|-|-|
| **Textos da interface** | Nunca em português fixo no código: vão para `i18n/pt-BR.json` e para os demais idiomas. O `i18n_check.py` aponta os literais |
| **Comentários numerados** | Comentários como `59.7:` ou `60.1:` apontam para a etapa do TODO em `create.md` que criou aquele trecho |
| **Módulos do servidor** | Cada arquivo de `server/` é um *blueprint* do Flask registrado em `run.py` ([Arquitetura](Arquitetura)) |
| **Rotas públicas** | Toda rota é protegida por padrão; as exceções ficam na lista `PUBLIC` do `run.py` |
| **Banco** | Tabelas em `server/schema.sql` e migrações em `server/db.py` ([Banco de Dados](Banco-de-Dados)) |
| **Arquivos gerados** | Não edite à mão os `strings.xml` do Android: rode `i18n_build.py` |

## 5. Subir a versão

A numeração é única e sobe uma unidade a cada entrega. Servidor e app compartilham o mesmo número ([Atualizar o App](Atualizar-o-App)).

| Onde | O que mudar |
|-|-|
| `config.py` | `VERSION`, por exemplo `"1.0.698"`; aparece em `/api/server-info` ([API](API)) |
| `android/app/build.gradle.kts` | `versionName` (igual ao `VERSION`) e `versionCode` (698) |
| `README.md` | Selo de versão no topo |
| `create.md` | Marcar a etapa concluída antes de empacotar |

> [!IMPORTANT]
> Nunca reentregue com o mesmo número. O launcher da TV só troca o ícone em cache quando `versionCode` ou os recursos mudam.

A entrega é um zip `StarFlix_V{n}.zip`, com a pasta raiz `StarFlix_V{n}/` e o `create.md` na raiz.

## 6. Fazer o commit

Quando houver commit, o `commit.txt` na raiz guarda a mensagem: primeira linha com título curto, depois a lista do que mudou por arquivo ou assunto. Ele está no `.gitignore` e não vai para o Git.

```bash
git commit -F commit.txt
```

O histórico usa prefixos no estilo *Conventional Commits*, como `feat(servidor):`, `fix(web):`, `docs:`, `test:` e `chore(release):`.

## Verificação

1. `python3 scripts/smoke_test.py` termina com `PASSOU`
2. `python3 scripts/i18n_check.py` e `python3 scripts/i18n_build.py --check` saem com `0`
3. `VERSION`, `versionName` e o selo do `README.md` mostram o mesmo número
4. `curl -s http://localhost:32000/api/server-info` mostra a versão nova (ajuste a porta se mudou)

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| `ModuleNotFoundError` ao rodar | Dependências não instaladas | Passo 1 |
| `Address already in use` | A porta já está em uso (talvez pelo serviço real) | Pare o outro processo ou troque a porta em Configurações → Servidor |
| O teste de fumaça falha em verificações de mídia | Falta o `ffmpeg` no `PATH` | Instale o `ffmpeg` ([Requisitos](Requisitos)) |
| Mudança em Python não aparece | O `run.py` não recarrega sozinho | Reinicie o processo |
| O banco de teste tem dados antigos | `STARFLIX_DATA` aponta para uma pasta reutilizada | Apague a pasta ou use outra |

## Próximos passos

- [Contribuindo](Contribuindo)
- [Traduzir o StarFlix](Traduzir-o-StarFlix)
- [Estrutura do Projeto](Estrutura-do-Projeto)
