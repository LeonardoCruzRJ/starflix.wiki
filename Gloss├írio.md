English version: [Glossary](EN-Glossary)

Definições curtas dos termos usados na wiki e na interface do StarFlix, em ordem alfabética, com link para a página que trata de cada um. Para dúvidas práticas, veja a [FAQ](FAQ).

## Termos

| Termo | O que significa |
|-|-|
| **ADB** | Ferramenta do Android (`adb`) para instalar APK e falar com aparelhos pelo computador ([Atualizar o App](Atualizar-o-App)) |
| **Acesso (à biblioteca)** | Regra que define quais bibliotecas cada conta enxerga ([Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)) |
| **Agente** | Serviço externo (TMDB, TheTVDB, OMDb, SubDL) que o StarFlix consulta com uma chave de API para trazer capas, sinopses, notas e legendas ([Agentes de Metadados](Agentes-de-Metadados)) |
| **APK** | Arquivo de instalação do app Android; um único APK serve ao celular e à TV ([Gerar o APK](Gerar-o-APK)) |
| **Backup** | `.zip` com o banco (`starflix.db`) e os avatares; capas, legendas e versões otimizadas ficam fora ([Backup e Restauração](Backup-e-Restauração)) |
| **Biblioteca** | Pasta do servidor registrada no StarFlix, de um tipo (Filmes, Séries ou Outros Vídeos) ([Bibliotecas](Bibliotecas)) |
| **Bind mount** | Montagem de uma pasta em outro caminho, usada para manter o caminho dos vídeos ao migrar ([Migração para Outro Servidor](Migração-para-Outro-Servidor)) |
| **Chromaprint (`fpcalc`)** | Ferramenta que cria a impressão digital do áudio, usada para detectar aberturas ([Pular Abertura e Créditos](Pular-Abertura-e-Créditos)) |
| **Coleção** | Agrupamento de títulos criado pelo administrador, igual para todos, dentro de uma biblioteca ([Coleções e Listas](Coleções-e-Listas)) |
| **Conta** | Login e senha; pode ser administradora e tem vários perfis ([Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)) |
| **`data/`** | Pasta onde o StarFlix guarda banco, capas, legendas, transcode, backups e versões otimizadas ([Configuração](Configuração)) |
| **Direct play** | Modo em que o arquivo original é enviado sem alteração ([Reprodução](Reprodução)) |
| **Dolby Vision** | Formato HDR; o perfil 5 não tem conversão garantida para SDR ([Reprodução](Reprodução#hdr-e-dolby-vision)) |
| **Endereço externo** | Endereço pelo qual o servidor é alcançado de fora da rede local ([Servidor e Rede](Servidor-e-Rede)) |
| **Exame** | Varredura que acha arquivos novos, analisa, identifica e baixa capas; botão **Examinar arquivos** ([Bibliotecas](Bibliotecas)) |
| **FFmpeg / ffprobe** | Programas que convertem e analisam vídeo; o StarFlix exige os dois no `PATH` ([Requisitos](Requisitos)) |
| **HDR / SDR** | Imagem de alto alcance dinâmico e imagem padrão; HDR em tela SDR exige conversão (*tone-map*) ([Reprodução](Reprodução#hdr-e-dolby-vision)) |
| **HLS / DASH** | Formatos de transmissão em trechos que o servidor gera ao remuxar ou transcodificar ([Reprodução](Reprodução)) |
| **Início** | Tela inicial de cada perfil, com fileiras como **Continuar assistindo** ([Personalização](Personalização)) |
| **Journal / `journalctl`** | Registro do systemd, onde o serviço escreve o log ([Monitoramento e Logs](Monitoramento-e-Logs)) |
| **Keystore (`starflix.jks`)** | Arquivo com a chave que assina o APK; guarde-o junto de `keystore.properties` ([Gerar o APK](Gerar-o-APK)) |
| **Lista de reprodução** | Lista privada da conta, dentro de uma biblioteca ([Coleções e Listas](Coleções-e-Listas)) |
| **Lista inteligente** | Coleção ou lista calculada por regras, em vez de montada à mão ([Coleções e Listas](Coleções-e-Listas)) |
| **Marcador** | Ponto no episódio onde a abertura ou os créditos começam e terminam ([Pular Abertura e Créditos](Pular-Abertura-e-Créditos)) |
| **mDNS** | Anúncio automático do servidor na rede local, para os apps o acharem ([Servidor e Rede](Servidor-e-Rede)) |
| **Metadados** | Título, capa, sinopse, elenco e notas de um item ([Agentes de Metadados](Agentes-de-Metadados)) |
| **Minha Lista** | Lista de cada perfil ([Coleções e Listas](Coleções-e-Listas)) |
| **Painel** | Tela de administração em **Configurações → Painel**, com totais, avisos e cartões ([Monitoramento e Logs](Monitoramento-e-Logs)) |
| **Pareamento** | Ligação de um celular ou TV à sua conta, por QR, link ou código ([Pareamento e Aparelhos](Pareamento-e-Aparelhos)) |
| **Perfil** | Uma "pessoa" dentro da conta, com progresso e listas próprios ([Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)) |
| **Perfil-chave** | Primeiro perfil criado da conta; nunca é excluído ([Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)) |
| **Proxy reverso** | Programa na frente do StarFlix que adiciona HTTPS e atende de fora ([Servidor e Rede](Servidor-e-Rede)) |
| **Remux** | Modo que copia o vídeo sem recodificar e o entrega por HLS ([Reprodução](Reprodução)) |
| **Reproduzir a seguir** | Linha do launcher do Android TV com o que continuar assistindo ([App da TV](App-TV)) |
| **Sideload** | Instalar um APK direto no aparelho, fora da loja ([App da TV](App-TV)) |
| **`STARFLIX_*`** | Variáveis de ambiente que ajustam o servidor, em `scripts/.env` ([Configuração](Configuração)) |
| **systemd** | Gerenciador de serviços do Linux; o serviço do StarFlix se chama `starflix` ([Instalação](Instalação)) |
| **Transcode** | Modo que recodifica vídeo e áudio, por CPU ([Reprodução](Reprodução)) |
| **Trickplay (miniaturas na barra)** | Prévias de cena ao passar pela barra de progresso ([Miniaturas na Barra](Miniaturas-na-Barra)) |
| **Versão otimizada** | Cópia gerada pelo StarFlix em formato que quase todo aparelho toca direto ([Versões Otimizadas](Versões-Otimizadas)) |

## Próximos passos

- [FAQ](FAQ)
- [Solução de Problemas](Solução-de-Problemas)
