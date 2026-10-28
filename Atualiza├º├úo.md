English version: [Updating](EN-Updating)

Atualize o StarFlix para a versão mais recente rodando **o mesmo comando da instalação**. O código é atualizado, as dependências são conferidas e o serviço reinicia; seus dados ficam intactos.

## Antes de começar

- Anote a versão atual (veja [Verificar a versão](#3-verificar-a-versão))
- Faça um **backup** (veja abaixo)
- Escolha um horário sem ninguém assistindo: o serviço **reinicia** e as reproduções em andamento são interrompidas

> [!NOTE]
> O StarFlix **não avisa** sozinho que há versão nova. Acompanhe os lançamentos no [repositório](https://github.com/LeonardoCruzRJ/starflix) e no [Changelog](Changelog).

## 1. Fazer um backup

O StarFlix faz backup automático do banco a cada **7 dias** e guarda os **4** mais recentes (ambos configuráveis no **Painel**). Para ter um backup de agora:

1. Abra **Configurações → Painel** como administrador.
2. Na área de backup, gere um backup agora.

O arquivo vai para `data/backups/starflix-AAAAMMDD-HHMMSS.zip` e contém o **banco de dados** e as **fotos de perfil**. Copie-o para fora do servidor se os dados forem importantes. Mais detalhes em [Backup e Restauração](Backup-e-Restauração).

## 2. Atualizar

```bash
curl -fsSL https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/install.sh | sudo bash
```

Se você instalou em outra pasta, repita a variável usada na instalação:

```bash
curl -fsSL https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/install.sh | sudo STARFLIX_DIR=/opt/starflix bash
```

> [!WARNING]
> **Informe a mesma pasta da instalação.** Com a pasta padrão diferente da que você usou, o instalador não encontra a instalação existente e tenta criar outra (ou para com o erro de pasta já existente).

### O que acontece

| Etapa | Efeito |
|-|-|
| `git fetch` + `git pull --ff-only` | Traz o código novo da branch (`main`, ou `STARFLIX_BRANCH`) |
| `pip install -r requirements.txt` | Instala dependências novas ou atualizadas |
| Pastas de `data/` e `scripts/.env` | Criadas só se faltarem; **nada é apagado** |
| Serviço | O arquivo `starflix.service` é **regravado** e o serviço é reiniciado |
| Banco de dados | Atualizado automaticamente na partida: colunas novas são adicionadas sem perder dados |
| `/health` | O instalador espera o servidor responder e mostra a versão |

### O que é preservado

| Preservado | Por quê |
|-|-|
| `data/` (banco, capas, legendas, avatares, backups, versões otimizadas) | Não é versionado (`.gitignore`) |
| `scripts/.env` | Não é versionado |
| `data/secret.key` | Mantém as sessões válidas |

> [!IMPORTANT]
> Alterações feitas **à mão** em `/etc/systemd/system/starflix.service` são **perdidas**, porque o instalador regrava o arquivo. Para personalizar o serviço de forma durável, use um *drop-in*:
> ```bash
> sudo systemctl edit starflix
> ```

## 3. Verificar a versão

Versão instalada, direto da API:

```bash
curl -s http://127.0.0.1:32000/api/server-info
```

Ou pelo código:

```bash
git -C /data/starflix log -1 --oneline
```

Confirme também que o serviço está ativo:

```bash
systemctl status starflix
```

Teste o servidor abrindo o site, entrando e tocando um vídeo.

## 4. Atualizar os apps

O servidor e o app Android têm a mesma numeração (`1.0.697` no servidor = `versionName` do app). O APK **não** é atualizado pelo instalador do servidor: veja [Atualizar o App](Atualizar-o-App).

O site no navegador não precisa de nada: o StarFlix versiona os arquivos estáticos e o navegador nunca fica com JS ou CSS antigo.

## Problemas comuns

| Sintoma | Causa | O que fazer |
|-|-|-|
| O instalador para em `git pull` ou `git checkout` com erro | Você editou arquivos do projeto à mão (ou há commits locais) | Veja a seção abaixo |
| `Erro: <pasta> já existe e não é um repositório do StarFlix.` | Pasta errada informada | Use a mesma `STARFLIX_DIR` da instalação |
| `Erro: o serviço não respondeu.` | O serviço não subiu depois da atualização | `journalctl -u starflix -n 50`; se preciso, [volte a versão](#voltar-a-uma-versão-anterior) |
| Interface com aparência quebrada | Cache muito antigo do navegador | Recarregue com `Ctrl+Shift+R` |

### Arquivos alterados localmente

O instalador usa `git pull --ff-only`, que **não** mescla: se você modificou arquivos versionados, o `git` recusa a atualização. Veja o que mudou:

```bash
git -C /data/starflix status --short
```

Guarde suas alterações de lado e repita a atualização:

```bash
git -C /data/starflix stash
```

Depois da atualização, reaplique com `git -C /data/starflix stash pop` e resolva conflitos, se houver. Se as alterações eram só experimentos, descarte-as com `git -C /data/starflix checkout -- .` (**apaga** as mudanças locais).

### Voltar a uma versão anterior

> [!WARNING]
> Versões novas podem alterar o banco de dados. Voltar o código **sem** voltar o banco pode não funcionar. O caminho seguro é parar o serviço, voltar o código **e** restaurar o backup feito antes da atualização.

```bash
sudo systemctl stop starflix
```

```bash
git -C /data/starflix log --oneline
```

```bash
git -C /data/starflix checkout NUMERO-DO-COMMIT
```

Restaure o backup anterior com o `restore_backup.py` ([Backup e Restauração](Backup-e-Restauração)) e inicie:

```bash
sudo systemctl start starflix
```

> [!NOTE]
> Rodar o instalador de novo volta para o fim da branch `main`.

## Próximos passos

[Atualizar o App](Atualizar-o-App) · [Backup e Restauração](Backup-e-Restauração) · [Changelog](Changelog)
