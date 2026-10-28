English version: [Uninstalling](EN-Uninstalling)

Remova o StarFlix do servidor com segurança, decidindo o que fazer com os dados (banco, capas, legendas, perfis, progresso).

> [!CAUTION]
> Apagar a pasta do projeto remove também `data/`: **usuários, perfis, progresso de reprodução, bibliotecas, chaves de API e backups**. Não há como recuperar sem uma cópia. Faça o passo 1 antes.

Suas pastas de vídeos **não** fazem parte da instalação e os passos abaixo não mexem nelas.

## 1. (Recomendado) Guardar uma cópia dos dados

Se pretende reinstalar ou migrar depois, copie o backup mais recente para fora do servidor:

```bash
ls -lh /data/starflix/data/backups/
```

```bash
cp /data/starflix/data/backups/starflix-AAAAMMDD-HHMMSS.zip ~/
```

Para uma cópia fiel de tudo (banco, capas, legendas, avatares), pare o serviço (passo 2) e copie a pasta inteira:

```bash
sudo cp -a /data/starflix/data ~/starflix-data-backup
```

O backup `.zip` do Painel guarda o banco e as fotos de perfil; capas, legendas e versões otimizadas **não** entram nele. Veja [Backup e Restauração](Backup-e-Restauração) e [Migração para Outro Servidor](Migração-para-Outro-Servidor).

## 2. Parar e desativar o serviço

```bash
sudo systemctl stop starflix
```

```bash
sudo systemctl disable starflix
```

## 3. Remover a unidade do systemd

```bash
sudo rm /etc/systemd/system/starflix.service
```

```bash
sudo systemctl daemon-reload
```

Se você criou ajustes com `systemctl edit`, remova também a pasta deles:

```bash
sudo rm -rf /etc/systemd/system/starflix.service.d
```

## 4. Remover o projeto

Pasta padrão do instalador:

```bash
sudo rm -rf /data/starflix
```

Se instalou em outro lugar, use a pasta que você definiu em `STARFLIX_DIR`.

> [!WARNING]
> Confira o caminho antes de executar `rm -rf`. Para manter os dados, **não** rode este passo; remova apenas o código e preserve `data/` e `scripts/.env`.

## 5. (Opcional) Remover dependências

O instalador instalou `git`, `python3`, `python3-pip`, `ffmpeg`, `curl` e `ca-certificates`, e as bibliotecas Python de `requirements.txt` no Python do sistema. Outros programas podem depender deles, por isso **o StarFlix não os remove**. Se tiver certeza de que nada mais os usa, remova o que quiser pelo gerenciador de pacotes.

As bibliotecas Python do StarFlix (se o seu `pip` não reconhecer `--break-system-packages`, rode sem ela):

```bash
sudo pip3 uninstall --break-system-packages flask waitress requests zeroconf segno
```

> [!NOTE]
> `flask`, `requests` e suas dependências podem ser usadas por outros programas do sistema. Em caso de dúvida, deixe instalados.

## 6. (Opcional) Limpar rede e apps

- **Firewall:** se você liberou a porta, remova a regra (ex.: `sudo ufw delete allow 32000/tcp`)
- **Roteador:** remova redirecionamentos de porta e entradas de DNS que apontavam para o servidor
- **Apps Android:** desinstale o **StarFlix** do celular e da TV pelo menu de aplicativos do Android. Se você pretende reinstalar o app, **guarde** o `android/starflix.jks` e o `android/keystore.properties`: sem a mesma chave de assinatura não é possível atualizar um app já instalado ([Gerar o APK](Gerar-o-APK))

## Verificação

```bash
systemctl status starflix
```

O esperado é `Unit starflix.service could not be found.`

```bash
ss -ltn | grep 32000
```

Sem saída: a porta está livre.

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| `systemctl status starflix` ainda mostra o serviço | A unidade não foi removida ou o `daemon-reload` não foi rodado | Refaça os passos 2 e 3 |
| A porta 32000 continua em uso | O serviço ainda está ativo ou outro programa usa a porta | Confirme o passo 2 e veja qual processo a usa com `ss -ltnp \| grep 32000` |

## Reinstalar depois

Instale de novo ([Instalação](Instalação)) e, se guardou o backup, restaure-o ([Backup e Restauração](Backup-e-Restauração)).

## Próximos passos

[Instalação](Instalação) · [Migração para Outro Servidor](Migração-para-Outro-Servidor)
