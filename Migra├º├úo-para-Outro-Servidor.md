English version: [Moving to Another Server](EN-Moving-to-Another-Server)

Esta página explica como levar o StarFlix para outra máquina (um servidor novo, um disco novo, uma VM ou um contêiner) **mantendo usuários, perfis, progresso, listas, bibliotecas e aparelhos pareados**. O segredo está em um ponto: os vídeos precisam ficar no **mesmo caminho** que tinham antes.

## Antes de começar

- Acesso `sudo` ao servidor **antigo** e ao **novo**
- Os requisitos do servidor novo ([Requisitos](Requisitos))
- Um backup recente do servidor antigo ([Backup e Restauração](Backup-e-Restauração))
- Os vídeos acessíveis no servidor novo **no mesmo caminho** em que estão hoje (veja a seção [O caminho dos vídeos](#o-caminho-dos-vídeos))
- Janela para o servidor ficar fora do ar enquanto copia

## O que acompanha e o que não acompanha

O backup `.zip` leva o **banco** e as **fotos de perfil**. O resto você copia à mão, se quiser:

| Item | Onde | Vai no backup | O que fazer |
|-|-|-|-|
| Usuários, perfis, progresso, listas, coleções, avaliações, bibliotecas, chaves de API, configurações, pareamentos de TV e celular, identificador do servidor | `data/starflix.db` | **Sim** | Restaurar o backup |
| Fotos de perfil | `data/avatars/` | **Sim** | Restaurar o backup |
| Capas, fundos, logos, fotos do elenco e imagens enviadas por você | `data/posters/` | Não | **Copiar** a pasta (ou baixar de novo, veja abaixo) |
| Logo e animação personalizados | `data/branding/` | Não | **Copiar** a pasta |
| Variáveis de ambiente | `scripts/.env` | Não | **Copiar** o arquivo |
| Chave das sessões de login | `data/secret.key` | Não | Copiar para manter os usuários logados; sem ela, todos entram de novo |
| Versões otimizadas | `data/optimized/` | Não | São geradas de novo ([Versões Otimizadas](Versões-Otimizadas)) |
| Miniaturas da barra | `data/trickplay/` | Não | Voltam com **Gerar miniaturas** ([Miniaturas na Barra](Miniaturas-na-Barra)) |
| Cache de transcode e legendas convertidas | `data/transcode/`, `data/subs/` | Não | Não copie: são refeitos sozinhos |
| Vídeos | As pastas das bibliotecas | Não | Mova ou monte no novo servidor |

> [!NOTE]
> O banco carrega o **identificador do servidor**. Os apps de celular e de TV reconhecem o servidor novo pelo mesmo identificador, mesmo em outro endereço ([App Android](App-Android)).

## O caminho dos vídeos

O banco guarda o **caminho completo** de cada filme e episódio (por exemplo, `/mnt/filmes/Matrix (1999)/Matrix (1999).mkv`). No servidor novo, esse caminho precisa existir e ter os mesmos arquivos.

> [!WARNING]
> **Não resolva um caminho diferente trocando a pasta da biblioteca na tela de edição.** O StarFlix trata isso como **remover** a pasta antiga: os itens dela saem do banco, **com capas e progresso de exibição**, e o próximo exame cria tudo do zero ([Bibliotecas](Bibliotecas#editar-pastas-e-apagar)). Faça o caminho antigo existir no servidor novo.

Escolha como:

| Situação | Como |
|-|-|
| Disco ou compartilhamento de rede | Monte-o no mesmo ponto de montagem do servidor antigo (`/etc/fstab`) |
| Os vídeos estão em outro caminho no servidor novo | Faça um `bind mount` do caminho novo no caminho antigo |
| Contêiner ou VM | Monte a pasta de mídia dentro dele no mesmo caminho |

Exemplo de `bind mount`, se no servidor novo os vídeos estão em `/dados/filmes` e antes ficavam em `/mnt/filmes`:

```bash
sudo mkdir -p /mnt/filmes
```

```bash
sudo mount --bind /dados/filmes /mnt/filmes
```

Para o `bind mount` valer depois de reiniciar, acrescente em `/etc/fstab`:

```text
/dados/filmes  /mnt/filmes  none  bind  0  0
```

Confira que **todos** os vídeos aparecem:

```bash
ls /mnt/filmes | head
```

### A trava contra a limpeza

Todo exame começa removendo os itens cujos arquivos sumiram. O StarFlix tem uma trava: se **nenhuma** pasta da biblioteca está disponível (não existe ou está sem vídeo), **nada é removido**. Mas se a pasta existe e falta **parte** dos vídeos, os itens dos arquivos ausentes saem do banco, com o progresso. Por isso:

- Monte os vídeos **antes** de iniciar o serviço
- Só inicie o StarFlix quando todas as pastas estiverem completas

## Passo a passo

### 1. No servidor antigo

1. Em **Configurações → Painel**, clique em **Fazer backup agora** e espere o backup aparecer na lista
2. Clique em **Baixar** e guarde o `.zip` fora do servidor ([Backup e Restauração](Backup-e-Restauração#copiar-para-fora-do-servidor))
3. Copie também, para um lugar seguro, as pastas e os arquivos que não vão no backup:

```bash
cd /data/starflix
sudo tar -czf ~/starflix-extras.tar.gz data/posters data/branding scripts/.env data/secret.key
```

Se algum desses itens não existir (por exemplo, nunca criou `scripts/.env` ou `data/branding/`), o `tar` avisa: tire o item da lista e rode de novo.

4. **Pare o serviço** para que ninguém mais registre progresso:

```bash
sudo systemctl stop starflix
```

> [!IMPORTANT]
> O que foi feito depois do backup não vai para o servidor novo. Pare o serviço antigo logo após o backup. Também deixe-o **desligado** até o fim: dois servidores com o mesmo identificador na mesma rede confundem os apps.

### 2. No servidor novo

1. Instale o StarFlix ([Instalação](Instalação))
2. **Não abra o site nem crie administrador.** O instalador deixa o serviço rodando, e sem usuários a primeira pessoa que abrir `/setup` vira administradora ([Segurança](Segurança)). Pare o serviço logo (passo 4) e mantenha a porta fechada até restaurar
3. Monte os vídeos no caminho original
4. Pare o serviço:

```bash
sudo systemctl stop starflix
```

5. Copie o `.zip` do backup e o `starflix-extras.tar.gz` para o servidor novo e restaure:

```bash
cd /data/starflix
sudo python3 scripts/restore_backup.py /caminho/do/starflix-AAAAMMDD-HHMMSS.zip
```

6. Devolva as pastas e os arquivos que não vão no backup:

```bash
sudo tar -xzf ~/starflix-extras.tar.gz -C /data/starflix
```

```bash
sudo chmod 600 /data/starflix/data/secret.key /data/starflix/scripts/.env
```

7. Inicie o serviço:

```bash
sudo systemctl start starflix
```

```bash
sudo journalctl -u starflix -n 30
```

### 3. Conferir

1. Abra o site no endereço novo e entre com a sua conta de sempre
2. Confira o **Início**, a **Minha Lista** e o progresso de um item que você estava assistindo
3. Em **Configurações → Bibliotecas**, confirme as pastas e a quantidade de itens
4. Em **Configurações → Servidor**, atualize o **Endereço externo**, se o domínio ou o IP público mudou ([Servidor e Rede](Servidor-e-Rede))
5. Abra a TV e o celular: eles procuram o mesmo servidor por mDNS e gravam o endereço novo sozinhos ([App da TV](App-TV), [App do Celular](App-Celular))

### 4. Depois de conferir

- Libere a porta no firewall do servidor novo ([Instalação](Instalação#liberar-a-porta-no-firewall))
- Reaponte o proxy reverso e o DNS, se usar domínio ([Servidor e Rede](Servidor-e-Rede#proxy-reverso-e-https))
- Se não copiou `data/posters/`, rode **Atualizar todas as Informações** nas bibliotecas para baixar as capas de novo ([Backup e Restauração](Backup-e-Restauração#restaurar-sem-as-capas))
- Só desinstale o servidor antigo quando o novo estiver validado ([Desinstalação](Desinstalação))

## A porta e o endereço vêm no banco

A porta, o nome, o endereço externo e o mDNS ficam salvos no banco: o servidor novo sobe com os **mesmos valores** do antigo. Se a porta salva já estiver ocupada por outro serviço no servidor novo, o StarFlix não inicia. Com o serviço parado, volte à porta padrão:

```bash
cd /data/starflix
sudo python3 - <<'E'
import sqlite3
c = sqlite3.connect("data/starflix.db")
c.execute("UPDATE settings SET value = '32000' WHERE key = 'server_port'")
c.commit()
E
sudo systemctl start starflix
```

## Mudar só de disco ou de pasta de dados

Se o servidor é o mesmo e só o `data/` muda de lugar, copie a pasta inteira (`cp -a`, com o serviço parado) e aponte `STARFLIX_DATA` para o novo lugar em `scripts/.env` ([Configuração](Configuração#mudar-a-pasta-de-dados)). Não é preciso restaurar backup.

## Verificação

- [ ] O servidor novo responde em `/health` com `"status":"ok"`
- [ ] Você entra com a mesma conta, sem passar por `/setup`
- [ ] A Minha Lista e o progresso de reprodução estão iguais aos do servidor antigo
- [ ] Os itens abrem e tocam (os vídeos estão no caminho certo)
- [ ] A TV e o celular se conectam ao servidor novo
- [ ] O cartão **Backup** do Painel mostra o backup de segurança criado pela restauração

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| Aparece `/setup` em vez do login | O banco não foi restaurado, ou o serviço subiu antes da restauração | Pare o serviço, restaure o backup e inicie de novo |
| Os itens aparecem, mas não tocam | O caminho dos vídeos não existe no servidor novo | Monte os vídeos no caminho original (veja [O caminho dos vídeos](#o-caminho-dos-vídeos)) |
| Os itens sumiram depois do primeiro exame | Parte dos vídeos não estava montada no exame | Monte tudo, examine de novo; itens novos criados terão progresso zerado |
| O progresso zerou depois de trocar a pasta da biblioteca | Trocar a pasta equivale a remover a antiga | Restaure o backup e use o `bind mount` |
| As capas estão em branco | `data/posters/` não foi copiada | Copie a pasta, ou use **Atualizar todas as Informações** |
| O logo e a animação voltaram ao padrão | `data/branding/` não foi copiada | Copie a pasta, ou envie de novo em **Configurações → Servidor** ([Personalização](Personalização)) |
| Todos precisam entrar de novo | `data/secret.key` (ou `STARFLIX_SECRET`) não foi copiada | Esperado; entre de novo. Para evitar, copie a chave |
| O StarFlix não inicia depois de restaurar | A porta salva está ocupada | Veja [A porta e o endereço vêm no banco](#a-porta-e-o-endereço-vêm-no-banco) |
| A TV ou o celular não acham o servidor | Outra rede, mDNS bloqueado, ou endereço externo antigo | Use o endereço digitado ou o QR ([Servidor e Rede](Servidor-e-Rede)) |
| Dois servidores aparecem para os apps | O antigo continua ligado com o mesmo identificador | Desligue o servidor antigo |
| O restaurar recusa o arquivo | `.zip` danificado ou de outra origem | Use um backup feito pelo StarFlix ([Backup e Restauração](Backup-e-Restauração#problemas-comuns)) |
| O backup é de uma versão mais nova que o código instalado | O código do servidor novo é mais antigo | Instale a versão atual do StarFlix antes de restaurar ([Atualização](Atualização)) |

## Próximos passos

[Backup e Restauração](Backup-e-Restauração) · [Instalação](Instalação) · [Bibliotecas](Bibliotecas) · [Servidor e Rede](Servidor-e-Rede) · [Segurança](Segurança) · [Desinstalação](Desinstalação) · [Solução de Problemas](Solução-de-Problemas)
