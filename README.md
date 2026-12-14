# RogueDeck

RogueDeck é um aplicativo para tocar sets de DJ com a DDJ-FLX4 e um pendrive exportado pelo rekordbox. Navegue pelas playlists, carregue faixas em dois decks, use hot cues, loops e efeitos, prepare a próxima faixa no fone e grave seu set em WAV.

## Baixar e instalar

Abra [Releases](https://github.com/RogueDeck/releases/releases) e procure o instalador em **Assets**. Os ZIPs e tarballs automáticos chamados **Source code** não são instaladores.

- **Windows (Intel/AMD de 64 bits):** baixe o ZIP 1.0.11, clique em **Extrair Tudo** e abra **RogueDeck.exe** na pasta extraída. Mantenha os outros arquivos junto do executável.
- **Mac com chip Apple:** baixe o ZIP 2.0.0 no macOS 26 ou superior. No macOS 14.4 a 15, use o ZIP 1.0.11. Descompacte no Finder e arraste o app para **Aplicativos**. Se a FLX4 não aparecer, verifique **44.100 Hz / 4 canais** em **Configuração de Áudio e MIDI**.
- **Raspberry Pi 4:** use Raspberry Pi OS Desktop de 64 bits. Rode `grep VERSION_CODENAME /etc/os-release` e baixe o DEB 2.0.2 correspondente a **Bookworm** ou **Trixie**. Na pasta do download, rode `sudo apt install ./NOME-DO-ARQUIVO.deb` com o nome do pacote. Abra pelo menu; se a janela não abrir, verifique se a sessão é X11.
- **Tablet Android (Android 10 ou superior, ARM64):** baixe o APK e abra em **Arquivos → Downloads**. Se solicitado, permita a instalação para o app de arquivos e revogue a permissão depois. Conecte o pendrive e o cabo de dados da FLX4 a um hub USB-C; alimente a FLX4 pela outra porta se necessário. Autorize a controladora e selecione o pendrive. Se forem pedidas as pastas da exportação, escolha **PIONEER** e **Contents** conforme indicado. Atualizar uma instalação existente exige a mesma assinatura.

## Tocar a primeira faixa

1. Exporte suas playlists pelo rekordbox para o pendrive. Ligue as caixas na saída **MASTER** e os fones na **PHONES** da FLX4.
2. Abra o RogueDeck com a FLX4 e o pendrive conectados. Vá a **SOURCE → USB1 → PLAYLIST**, escolha a faixa e aperte **LOAD 1**.
3. Aperte **PLAY**, suba o fader do canal 1 e ajuste **MASTER LEVEL**. Para preparar a próxima faixa no fone, carregue no deck 2 com o fader do canal 2 abaixado. Aperte **CUE** no canal 2 e ajuste **HEADPHONES MIX** e **HEADPHONES LEVEL**.
4. Ao terminar, feche o RogueDeck e ejete o pendrive pelo sistema antes de retirá-lo.

## Usar stems

Nas versões 2.x que incluem o recurso, carregue a faixa, deixe **M. TEMPO** ativo e abra **STEMS** no deck. Toque em **VOCAL**, **INST**, **BASS** ou **DRUMS** para cortar ou trazer de volta cada parte. O indicador âmbar mostra que o corte está sendo preparado. O tempo varia por aparelho e versão.

## Verificar o download

Compare o SHA-256 do instalador com o `SHA256SUMS.txt` da mesma release. Se não coincidir, não instale. Para relatar um problema, informe a versão do app, o sistema e em que passo aconteceu. Não envie músicas, credenciais ou dados pessoais.
