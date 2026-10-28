English version: [Translating StarFlix](EN-Translating-StarFlix)

Como corrigir uma tradução existente ou adicionar um idioma novo ao StarFlix V697 (1.0.697): onde ficam os textos, o formato das chaves, os scripts de conferência e a geração dos textos do app Android.

## Antes de começar

- Acesso à pasta do projeto, com o Python 3 do servidor ([Estrutura do Projeto](Estrutura-do-Projeto))
- Um editor que salve em **UTF-8**
- Ter visto como o idioma é escolhido pelo usuário ([Idiomas](Idiomas))

> [!NOTE]
> Os 10 idiomas atuais são `pt-BR` (o idioma-fonte), `en-US`, `es-ES`, `ru-RU`, `fr-FR`, `de-DE`, `it-IT`, `ja-JP`, `zh-CN` e `tr-TR`. As traduções foram feitas por IA e podem precisar de revisão por falantes nativos; correções são bem-vindas ([Contribuindo](Contribuindo)).

## Como os textos funcionam

Todo texto da interface vem de um catálogo em `i18n/<código>.json`: um objeto JSON simples, de chave para texto.

```json
{
  "common.save": "Save",
  "common.items.one": "{n} item",
  "common.items.other": "{n} items"
}
```

| Elemento | Regra |
|-|-|
| **Chave** | Igual em todos os idiomas; só o valor muda. Nunca renomeie uma chave em um idioma só |
| **Variável** | `{nome}`, como `{n}` e `{y}`; mantenha o nome e traduza só o texto ao redor. A ordem pode mudar na tradução |
| **Plural** | A chave ganha o sufixo `.one`, `.few`, `.many` ou `.other`, conforme as categorias do idioma. Quem escolhe é a variável `n` |
| **`fmt.*`** | Datas, meses, duração e separadores decimais e de milhar do idioma (`fmt.date`, `fmt.month.1` a `12`, `fmt.dec_sep`, `fmt.thou_sep`) |
| **`android.*`** | Textos do app Android; o script `i18n_build.py` os converte em recursos do Android |

Quando uma chave falta no idioma pedido, o servidor usa `en-US`, depois `pt-BR` e, por último, mostra a própria chave. Por isso uma tradução incompleta não quebra a tela ([Arquitetura](Arquitetura)).

Categorias de plural por idioma, como o servidor as aplica:

| Idiomas | Categorias usadas |
|-|-|
| `ja`, `zh` | `other` |
| `ru` | `one`, `few`, `many`, `other` |
| `pt`, `fr` | `one` (0 e 1) e `other` |
| `en`, `es`, `de`, `it`, `tr` | `one` (exatamente 1) e `other` |

## Corrigir uma tradução

1. Abra `i18n/<código>.json` e edite o **valor** da chave
2. Se a chave tem variável (`{n}`) ou sufixo de plural, mantenha-os
3. Confira o resultado:

```bash
python3 scripts/i18n_check.py
```

4. Se a chave começa com `android.`, gere de novo os textos do Android:

```bash
python3 scripts/i18n_build.py
```

5. Para o site, recarregue a página com `Ctrl+Shift+R`: o catálogo fica em cache no navegador e é revalidado por `ETag`

> [!TIP]
> O servidor recarrega o catálogo quando o arquivo muda. Não é preciso reiniciar o serviço para ver uma correção no site.

## Adicionar um idioma novo

Exemplo com polonês (`pl-PL`). Troque o código pelo seu.

1. Copie um catálogo existente e traduza os **valores**:

```bash
cp i18n/en-US.json i18n/pl-PL.json
```

2. Em `server/i18n.py`, acrescente o idioma à lista `LANGS`, com o nome **no próprio idioma**:

```python
("pl-PL", "Polski"),
```

3. Se o idioma tem regra de plural diferente das listadas acima, inclua-a em `plural_category()` (`server/i18n.py`) e em `PLURAL` (`scripts/i18n_check.py`)
4. Em `scripts/i18n_build.py`, acrescente o idioma a `FOLDERS`, com o nome da pasta de recursos do Android:

```python
"pl-PL": "pl",
```

5. Ajuste os campos `fmt.*` (meses, formato de data, separadores) no próprio JSON
6. Gere os textos do Android:

```bash
python3 scripts/i18n_build.py
```

7. Para que **títulos, sinopses e legendas** também acompanhem o idioma, acrescente a linha em `MAP` no `server/meta_lang.py`, com os códigos do TMDB, do TheTVDB e do SubDL (confira cada um na documentação do serviço; os do exemplo são ilustrativos):

```python
"pl-PL": ("pl-PL", "pol", "PL"),
```

8. Reinicie o serviço e confira:

```bash
sudo systemctl restart starflix
```

> [!IMPORTANT]
> Sem o passo 7, a **interface** muda para o novo idioma, mas os **metadados** não seguem a troca. O `README.md` do repositório não cita este passo.

## Verificação

O verificador compara todos os idiomas com o `pt-BR`:

```bash
python3 scripts/i18n_check.py
```

Saída esperada, sem pendências (o número de chaves varia):

```text
idiomas: de-DE, en-US, es-ES, fr-FR, it-IT, ja-JP, pl-PL, pt-BR, ru-RU, tr-TR, zh-CN · chaves em pt-BR: 1555
[OK] chaves faltando/sobrando
[OK] placeholders diferentes
[OK] plurais
[OK] chaves sem uso
[OK] literais fixos em português
```

O verificador sai com código 1 se achar qualquer problema. Para rodar só uma parte, use `--only` com `keys`, `vars`, `plural`, `unused` ou `literals`; `-v` mostra os detalhes.

Confira também se os recursos do Android estão em dia:

```bash
python3 scripts/i18n_build.py --check
```

Saída esperada:

```text
i18n_build: 11 arquivos, 0 diferem
```

Depois, entre em **Conf. Pessoais → Configurações → Idioma** e escolha o idioma novo ([Idiomas](Idiomas)).

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| `i18n_check` aponta **chaves faltando/sobrando** | O catálogo novo não tem as mesmas chaves do `pt-BR` | Copie as chaves que faltam e apague as que sobram |
| Aponta **placeholders diferentes** | Uma variável (`{n}`) foi traduzida ou apagada | Restaure o nome da variável como está no `pt-BR` |
| Aponta **plurais** | Faltam categorias do idioma (por exemplo `.few` no russo) | Acrescente os sufixos do idioma |
| Aponta **chaves sem uso** | Chave que nenhum código usa | Apague, ou registre o prefixo em `i18n/allow.txt` com `key` |
| Aponta **literais fixos em português** | Texto escrito direto em template, JavaScript, Python ou Kotlin | Mova o texto para o catálogo; exceções vão em `i18n/allow.txt` ou em um comentário `i18n-ok` na linha |
| O idioma novo não aparece na lista | Falta em `LANGS` (`server/i18n.py`) | Passo 2 |
| O app Android continua em português | Faltam `FOLDERS` ou as chaves `android.*` no idioma novo | Passos 4 e 6; chave ausente cai no `pt-BR` |
| `i18n_build --check` aponta diferenças | Os recursos gerados não batem com os catálogos | Rode `python3 scripts/i18n_build.py` e não edite os `strings.xml` à mão |
| Texto aparece em inglês no site | A chave falta no idioma e o servidor usou `en-US` | Traduza a chave |
| Acentos quebrados | Arquivo salvo fora de UTF-8 | Salve em UTF-8 |

> [!CAUTION]
> Os arquivos `strings.xml` do Android são **gerados**. Edite sempre o JSON em `i18n/` e rode o `i18n_build.py`.

## Próximos passos

- [Desenvolvimento](Desenvolvimento)
- [Contribuindo](Contribuindo)
- [Idiomas](Idiomas)
