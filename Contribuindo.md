English version: [Contributing](EN-Contributing)

Como sugerir uma correção, relatar um problema ou enviar uma alteração ao StarFlix V697 (1.0.697).

## Antes de começar

- Uma conta no GitHub e o repositório `LeonardoCruzRJ/starflix`
- O ambiente de desenvolvimento pronto ([Desenvolvimento](Desenvolvimento))
- Conhecer o mapa de pastas ([Estrutura do Projeto](Estrutura-do-Projeto))

> [!NOTE]
> Sugestões e correções são bem-vindas: abra uma *issue* descrevendo o problema ou a ideia, ou envie um *pull request*.

## Relatar um problema

Antes de abrir a *issue*, procure a causa em [Solução de Problemas](Solução-de-Problemas) e no [FAQ](FAQ). Inclua na *issue*:

1. A versão do StarFlix, que aparece em `/api/server-info` ([API](API))
2. A distribuição Linux e a versão do Python
3. Os passos para reproduzir e o que você esperava ver
4. O trecho do log em volta do erro ([Monitoramento e Logs](Monitoramento-e-Logs))

```bash
journalctl -u starflix -n 100 --no-pager
```

> [!WARNING]
> Antes de colar logs, capturas ou arquivos, remova chaves de API, senhas e endereços privados. Nunca publique `scripts/.env`, o banco `data/starflix.db`, backups, `keystore.properties` ou arquivos `.jks`.

## Enviar uma alteração

1. Faça um *fork* do repositório e clone o seu *fork*
2. Crie uma ramificação para a alteração:

```bash
git checkout -b fix/descricao-curta
```

3. Faça a mudança, com o mínimo de código necessário
4. Rode as conferências ([Desenvolvimento](Desenvolvimento)):

```bash
python3 scripts/smoke_test.py
```

```bash
python3 scripts/i18n_check.py
```

5. Faça o *commit* com mensagem no estilo do histórico (`feat(área):`, `fix(área):`, `docs:`, `test:`, `chore:`)
6. Envie a ramificação e abra o *pull request* descrevendo o que mudou e como testou

## O que o projeto espera

| Tema | Regra |
|-|-|
| **Textos** | Nada de português fixo no código; use o catálogo `i18n/` ([Traduzir o StarFlix](Traduzir-o-StarFlix)) |
| **Arquivos gerados** | Não edite à mão os `strings.xml` do Android; rode `scripts/i18n_build.py` |
| **Segredos** | Chaves e senhas nunca entram no Git; `data/` e `scripts/.env` já estão no `.gitignore` |
| **Escopo** | Uma mudança por *pull request*, sem reformatar arquivos que você não alterou |
| **Android** | Não há teste automático; diga no *pull request* se validou no celular ou na TV |

> [!NOTE]
> A versão (`VERSION` em `config.py`, `versionName` e `versionCode` do app) é subida pelo mantenedor a cada entrega. Não a altere no seu *pull request*, salvo se pedirem.

## Contribuir com traduções

As traduções dos 10 idiomas foram feitas por IA e aceitam revisão por falantes nativos. Corrija o valor da chave em `i18n/<código>.json`, rode `i18n_check.py` e abra o *pull request*. Para um idioma novo, siga [Traduzir o StarFlix](Traduzir-o-StarFlix).

## Contribuir com a documentação

Esta wiki segue o código: todo valor (porta, variável, caminho, padrão) deve vir do código do projeto, nunca de memória. Ao corrigir uma página, indique o arquivo e a linha que comprovam a mudança.

## Licença

> [!IMPORTANT]
> O repositório não tem arquivo `LICENSE` na V697. Sem uma licença declarada, o código permanece com todos os direitos reservados ao autor. Em caso de dúvida sobre uso ou redistribuição, pergunte ao mantenedor numa *issue*. As fontes Open Sans e Space Grotesk em `web/static/fonts/` trazem as próprias licenças.

## Verificação

1. O `smoke_test.py` e o `i18n_check.py` rodam sem novas falhas
2. A mensagem do *commit* segue o estilo do histórico
3. Nenhum segredo aparece no `git diff`

```bash
git diff --stat
```

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| `i18n_check.py` aponta literal fixo | Texto em português no código | Mova o texto para `i18n/pt-BR.json` e os outros idiomas |
| `i18n_build.py --check` sai com `1` | `strings.xml` não bate com os catálogos | Rode `python3 scripts/i18n_build.py` |
| O *pull request* traz arquivos de dados | `data/` ou `.env` adicionados à força | Remova do *commit* e confira o `.gitignore` |

## Próximos passos

- [Desenvolvimento](Desenvolvimento)
- [Traduzir o StarFlix](Traduzir-o-StarFlix)
- [Changelog](Changelog)
