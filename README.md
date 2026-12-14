# RogueDeck

RogueDeck é um aplicativo para tocar sets de DJ com a DDJ-FLX4 e um pendrive exportado pelo rekordbox. Navegue pelas playlists, carregue faixas em dois decks, use hot cues, loops e efeitos, prepare a próxima faixa no fone e grave o set em WAV.

## Baixar e instalar

Na área de [Releases]([https://github.com/RogueDeck/releases/releases](https://github.com/RogueDeck/RogueDeck/releases)), abra a versão do seu sistema e baixe o instalador na seção **Assets**. Os arquivos automáticos **Source code** do GitHub não são instaladores.

| Plataforma | Versão | Stems |
| --- | --- | --- |
| Windows x64 (Intel/AMD) | 1.0.11 | Não |
| Apple Silicon, macOS 26 ou superior | 2.0.0 | Sim |
| Apple Silicon, macOS 14.4 a 15 | 1.0.11 | Não |
| Raspberry Pi 4, Pi OS Desktop ARM64, Bookworm ou Trixie | 2.0.2 | Sim |
| Ubuntu Desktop 24.04 x64 | 2.0.2 | Sim |
| Android 10 ou superior, ARM64 | 2.0.48 | Sim |

- **Windows:** extraia o ZIP inteiro e abra **RogueDeck.exe**. Deixe o executável junto aos demais arquivos da pasta.
- **Mac:** descompacte o ZIP no Finder e arraste RogueDeck para **Aplicativos**. Se a FLX4 não for detectada, confira **44.100 Hz / 4 canais** em **Configuração de Áudio e MIDI**.
- **Raspberry Pi:** rode `grep VERSION_CODENAME /etc/os-release` e escolha o DEB correspondente a **Bookworm** ou **Trixie**. No terminal, dentro da pasta do download, use `sudo apt install ./NOME-DO-ARQUIVO.deb` com o nome do pacote. Abra pelo menu de aplicativos. Se a janela não abrir, verifique a sessão X11.
- **Ubuntu:** abra o DEB no gerenciador de aplicativos ou rode `sudo apt install ./RogueDeck-2.0.2-Linux-x64.deb`. Use uma sessão gráfica X11 e abra o RogueDeck pelo menu.
- **Android:** abra o APK em **Arquivos → Downloads**. Se solicitado, permita instalar a partir desse app e revogue a permissão depois. Use um hub USB-C para o pendrive e a FLX4; se necessário, alimente a controladora separadamente. Autorize o acesso à FLX4 e escolha o pendrive. Se forem pedidas pastas da exportação, selecione **PIONEER** e **Contents** conforme indicado. Atualizar uma instalação existente exige a mesma assinatura.

## Tocar a primeira faixa

1. Exporte suas playlists pelo rekordbox. Ligue as caixas na saída **MASTER** e os fones na **PHONES** da FLX4.
2. Abra o RogueDeck com a controladora e o pendrive conectados. Vá a **SOURCE** e escolha **USB1**. Abra **PLAYLIST**, escolha uma faixa e aperte **LOAD 1**.
3. Aperte **PLAY**, suba o fader do canal 1 e ajuste **MASTER LEVEL**. Para preparar a próxima faixa no fone, carregue no deck 2 com o fader abaixado, aperte **CUE** no canal 2 e ajuste **HEADPHONES MIX** e **HEADPHONES LEVEL**.
4. Ao terminar, feche o app e ejete o pendrive pelo sistema antes de retirá-lo.

## Usar Stems

Nas versões com o recurso ativado, carregue uma faixa, deixe **M. TEMPO** ligado e abra **STEMS** no deck. Use **VOCAL**, **INST**, **BASS** e **DRUMS** para cortar ou trazer de volta cada parte.

## Verificar o download

Compare o SHA-256 com o arquivo `SHA256SUMS.txt` da release. Se não coincidir, não instale.

[Avisos de terceiros](THIRD-PARTY-NOTICES.md)
