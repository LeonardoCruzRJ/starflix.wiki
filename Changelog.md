English version: [Changelog](EN-Changelog)

Histórico das mudanças do StarFlix a partir da V665 até a V697 (1.0.697), da mais nova para a mais antiga.

## Antes de começar

- O histórico do repositório começa na **V665**; as etapas anteriores estão no TODO do `create.md`
- Cada entrega sobe a versão em uma unidade; servidor e app compartilham o número ([Desenvolvimento](Desenvolvimento))
- O app não avisa que existe versão nova: compare a sua com esta página ([Atualização](Atualização), [Atualizar o App](Atualizar-o-App))

> [!NOTE]
> Algumas mensagens do repositório registram várias versões juntas (por exemplo, V693 a V696). As faixas marcadas como *pela ordem do histórico* foram deduzidas da sequência dos *commits*, sem número exato por mudança.

## Como ver a sua versão

```bash
curl -s http://localhost:32000/api/server-info
```

O campo `version` traz o número do servidor ([API](API)). Ajuste a porta se você a mudou em Configurações → Servidor. No app, o `versionName` é o mesmo número.

Para ver o histórico completo no servidor instalado:

```bash
git -C /data/starflix log --format='%ad %s' --date=short
```

## 1.0.697

- **Correção:** em bibliotecas do tipo *Outros Vídeos*, o botão Stop do player volta para a biblioteca (antes abria uma página inexistente) e *Remover de Continuar Assistindo* e *Marcar como assistido* passam a funcionar
- **Instalador:** o `install.sh` deixa a pasta `imagens/` (figuras do README) fora da máquina ([Instalação](Instalação))

## 1.0.693 a 1.0.696

- **Perfis:** excluir perfil pela lixeira na tela *Gerenciar perfis*, com a mesma confirmação da edição
- O **perfil-chave** (o primeiro perfil criado da conta) nunca é excluído
- Logado num perfil da família, a lixeira aparece só nele mesmo; logado no perfil-chave, aparece em todos
- A exclusão existe só na web: no app do celular e na TV a rota devolve 403 ([Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso))

## 1.0.688 a 1.0.692 (pela ordem do histórico)

- **Site:** ícones do cabeçalho e logo legíveis sobre fundo claro, com a barra transparente sobre a arte; só CSS

## 1.0.686 e 1.0.687

- **Backup:** botão **Restaurar** em cada backup, em Painel → Backup, sem parar o serviço à mão
- Antes de restaurar, o servidor faz uma cópia do banco atual e um zip novo; se qualquer passo falhar, volta ao estado anterior
- O `/health` passa a devolver também o campo `boot`
- Tela de espera durante a restauração ([Backup e Restauração](Backup-e-Restauração))

## 1.0.683 a 1.0.685 (pela ordem do histórico)

- **Android:** corrige o build do APK (comentário aninhado em `Txt.kt`) e remove os avisos do Kotlin ([Gerar o APK](Gerar-o-APK))
- **Continuar assistindo:** sincroniza entre site, celular e TV; o progresso é por perfil, então os aparelhos precisam estar no mesmo perfil
- O player grava também ao pausar, e as telas esperam 1,5 s antes de recarregar ao voltar do player
- A fileira *Continuar assistindo* se refaz ao voltar à aba ou ao app

## 1.0.680 a 1.0.682

- **Servidor:** a **porta** passa a ser configurável em Configurações → Servidor (padrão 32000, de 1024 a 65535)
- O celular reencontra o servidor pelo mDNS, pelo mesmo `id`, quando nenhum endereço guardado responde após a troca de porta ([Servidor e Rede](Servidor-e-Rede), [Pareamento e Aparelhos](Pareamento-e-Aparelhos))
- O idioma padrão do servidor deixa de existir: o site usa o idioma escolhido pelo usuário ([Idiomas](Idiomas))

## 1.0.676 a 1.0.679 (pela ordem do histórico)

- **Metadados:** os dados de idiomas anteriores deixam de ser descartados; ficam guardados e o item registra o idioma em que foi gravado ([Agentes de Metadados](Agentes-de-Metadados))

## 1.0.674 e 1.0.675

- **Metadados:** o idioma dos agentes (TMDB, TheTVDB e SubDL) passa a ser o do usuário, pelo mapa dos 10 idiomas
- O seletor de idioma sai da tela de Agentes e das bibliotecas

## 1.0.665 a 1.0.673 (pela ordem do histórico)

- **Pareamento:** corrige o erro 500 nos pareamentos da TV e do celular
- **App:** datas, durações e separador decimal seguem o idioma do aparelho
- **App:** os textos do celular e da TV estão traduzidos nos 10 idiomas
- **App:** o idioma do app segue sempre o do aparelho; o idioma do site continua independente ([Traduzir o StarFlix](Traduzir-o-StarFlix))

## Verificação

1. O `version` de `/api/server-info` bate com a última entrada que você espera
2. O `versionName` do app bate com o do servidor

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| A versão do servidor não mudou depois de atualizar | O serviço não reiniciou ou a atualização falhou | `sudo systemctl restart starflix` e confira a [Atualização](Atualização) |
| O app e o servidor têm números diferentes | Só um dos dois foi atualizado | [Atualizar o App](Atualizar-o-App) |
| Não acho uma mudança antiga | O histórico começa na V665 | Veja as etapas no `create.md` do projeto |

## Próximos passos

- [Atualização](Atualização)
- [Roteiro](Roteiro)
- [Contribuindo](Contribuindo)
