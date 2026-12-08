<p align="center">
  <img src="docs/img/logo.png" alt="SUNTX" width="300">
</p>

<p align="center"><b>Gerador RDS e MPX 192 kHz para rádios FM, no Windows</b></p>

<p align="center">
  <a href="https://github.com/suneaterdark/SUNTX/releases/latest"><img alt="Baixar" src="https://img.shields.io/github/v/release/suneaterdark/SUNTX?label=baixar&color=2f86d6&style=for-the-badge"></a>
  <img alt="Windows 10 e 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-22b07d?style=for-the-badge">
  <img alt="Idiomas" src="https://img.shields.io/badge/painel-PT%20%7C%20EN%20%7C%20ES-3fb3c2?style=for-the-badge">
</p>

<p align="center">
  <img src="docs/img/live.webp" alt="Tela Ao vivo do SUNTX" width="900">
</p>

O **SUNTX** gera o sinal composto **MPX a 192 kHz** (áudio estéreo, piloto de 19 kHz e RDS de 57 kHz) e envia para a placa de som, que vai ligada na entrada MPX do transmissor. Ele pega o áudio de um streaming (Icecast/Shoutcast) ou de uma entrada da placa, lê o nome da música e coloca no **RadioText** e no **RT+** sozinho. Se você quiser, o áudio ainda passa por um **processador multibanda** com presets prontos.

É um programa normal do Windows, com janela própria, que fica na bandeja ao lado do relógio e não sai do ar quando a janela é fechada.

## Download

**[⬇ Baixar a versão mais recente](https://github.com/suneaterdark/SUNTX/releases/latest)**: abra a Release e baixe o `SUNTX-Setup-3.12.0.exe`. Conheça o programa na [página do SUNTX](https://suneaterdark.github.io/SUNTX/).

- Instala só para o seu usuário, sem pedir administrador, e já traz o FFmpeg junto.
- Rodar o instalador de novo atualiza o programa e mantém as configurações.
- O instalador não tem assinatura digital, então o Windows pode mostrar *“O Windows protegeu o computador”*. Clique em **Mais informações → Executar assim mesmo**.

## Recursos

| | |
|---|---|
| **MPX estéreo completo** | L+R, L−R, piloto de 19 kHz e RDS de 57 kHz a 192 kHz, com pré-ênfase, limitador e controle de overshoot. Modos estéreo, mono e somente RDS (SCA). |
| **RDS** | PI, PS fixo ou dinâmico, PTY, TA/TP, música/fala, AF, hora certa (CT), ECC e PTYN, com repetição reforçada quando a música troca. |
| **RadioText automático** | Nome da música vindo do streaming, de um arquivo de texto ou de um texto fixo, no RadioText e no RT+, sincronizado com o áudio. |
| **Rodízio** | Música, slogan, clima e trânsito no RadioText; nome da emissora, hora, clima e trânsito no PS. |
| **Clima, trânsito e hora** | Previsão da hora atual (Open-Meteo) e trânsito da cidade por raio (HERE, Waze for Cities ou Google). |
| **Processador de áudio** | AGC de 2 bandas, equalizador, compressor de 5 bandas, controle de agudos, limitador look-ahead e clipper final sobreamostrado. |
| **Streaming com reservas** | Buffer que se ajusta sozinho e links reserva com troca sem silêncio e volta automática ao principal. |
| **Placa de som a 192 kHz** | Saída WASAPI exclusiva, gerada 200 ms à frente numa thread de áudio protegida. A placa também pode ser a entrada de áudio. |
| **Para ficar no ar** | Inicia com o Windows já transmitindo, impede a suspensão do PC e tranca o painel com senha sem interromper o sinal. |
| **Painel** | Em português, inglês ou espanhol, e acessível pelo celular ou outro PC da rede local. |

## Telas

| Processamento | RadioText e PS |
|---|---|
| <img src="docs/img/proc.webp" alt="Processamento"> | <img src="docs/img/rt.webp" alt="RadioText e PS"> |
| **Clima, trânsito e hora** | **Sinal e força** |
| <img src="docs/img/info.webp" alt="Clima, trânsito e hora"> | <img src="docs/img/signal.webp" alt="Sinal e força"> |

## Presets do processador

| Preset | Para quê |
|---|---|
| **The Light v1** | Equilibrado e limpo, grave firme e agudo aberto. |
| **The POP v1** | Grave profundo em 40–63 Hz, médio-grave limpo e agudo com ar em 8 kHz. |
| **The Dance v1** | Grave bem cheio em 50–63 Hz e muita densidade. |
| **The News v1** | Talk, News e Sports: voz nítida, sem “boom” de microfone, com expansor que abaixa o ruído nas pausas. |

## Requisitos

- Windows 10 ou 11, 64 bits.
- Placa de som que trabalhe a **192 kHz** para gerar o MPX com estéreo e RDS.
- Microsoft Edge WebView2 (já vem no Windows 10 e 11 atualizados; se faltar, o programa avisa).
- Internet para o streaming, o clima e o trânsito.

## Começar

1. Instale com o `SUNTX-Setup-3.12.0.exe`.
2. Em **Entrada**, cole o link do streaming ou escolha uma entrada da placa de som.
3. Em **Identificação RDS**, preencha PI, PS e PTY; em **Placa de som**, escolha a saída a 192 kHz.
4. Ligue a placa na entrada MPX do excitador e clique em **Salvar e aplicar**.

O manual completo (`LEIAME.md`) é instalado junto com o programa.

## Página do projeto

**[https://suneaterdark.github.io/SUNTX/](https://suneaterdark.github.io/SUNTX/)**

---

O instalador inclui o [FFmpeg](https://ffmpeg.org), distribuído sob a licença GPL.
