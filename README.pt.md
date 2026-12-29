# LPPC Tools

O pacote completo de Faro para o EuroScope.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/LPPC-Tools/releases/latest) · [Manual em PDF](manual/LPPC-Tools-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/LPPC-Tools/total?label=downloads)

![LPPC Tools](images/screen-ground.png)

## Instalar e usar, em resumo

1. Instala primeiro o EuroScope e o pacote LPPC oficial da vACC, e confirma que funcionam.
2. Descarrega [`LPPC-Tools-Quick.exe`](https://github.com/pmlgdfp/LPPC-Tools/releases/latest/download/LPPC-Tools-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
3. Quando disser **Feito**, abre o EuroScope com o perfil **LPPC APS**, espera pelo **Ready** no separador **INFO**, fecha e volta a abrir.
4. Ao ligar, escreve outra vez o teu nome, CID e palavra-passe. O pacote não traz os dados de ninguém.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **LPPC Tools** traz tudo o que é preciso para controlar em Faro: mapas, plugin, letra, perfis e aplicações.

### Para que serve

- Instalar tudo de uma vez.
- Ter a mesma versão em todos os controladores de Faro.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/LPPC-Tools/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`LPPC-Tools-Quick.exe`](https://github.com/pmlgdfp/LPPC-Tools/releases/latest/download/LPPC-Tools-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope e instala, sem perguntar nada. |
| [`LPPC-Tools-Setup.exe`](https://github.com/pmlgdfp/LPPC-Tools/releases/latest/download/LPPC-Tools-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`LPPC-Tools.zip`](https://github.com/pmlgdfp/LPPC-Tools/releases/latest/download/LPPC-Tools.zip) | Tudo numa pasta, com este manual e as licenças. |
| [`LPPC-Tools-with-bat.zip`](https://github.com/pmlgdfp/LPPC-Tools/releases/latest/download/LPPC-Tools-with-bat.zip) | O mesmo, com programas .bat que fazem alguns passos. |

### Rápido

1. Instala primeiro o EuroScope e o pacote LPPC oficial da vACC, e confirma que funcionam.
2. Fecha o EuroScope.
3. Dá dois cliques em **LPPC-Tools-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
4. Quando disser **Feito**, abre o EuroScope com o perfil **LPPC APS**, espera pelo **Ready** no separador **INFO**, fecha e volta a abrir.
5. Ao ligar, escreve outra vez o teu nome, CID e palavra-passe. O pacote não traz os dados de ninguém.

### Normal e à mão

1. Instala primeiro o EuroScope e o pacote LPPC oficial da vACC, e confirma que funcionam.
2. Fecha o EuroScope e extrai o zip.
3. Copia o que está na pasta **EuroScope** do zip para `C:\Program Files (x86)\EuroScope` e aceita substituir.
4. Em `LPPC\Letra`, botão direito em **EuroScope.ttf** > **Instalar para todos os utilizadores**.
5. Abre o EuroScope com o perfil **LPPC APS**, espera pelo **Ready** no separador **INFO**, fecha e volta a abrir.
6. Ao ligar, escreve outra vez o teu nome, CID e palavra-passe. O pacote não traz os dados de ninguém.

### Tirar

Instala outra vez o pacote LPPC oficial da vACC por cima.

## No radar

### O radar de solo

![O radar de solo](images/screen-ground-numbered.png)

### O radar da aproximação

![O radar da aproximação](images/screen-radar-numbered.png)

## Tudo o que traz

O pacote traz estas ferramentas todas, já ligadas. Cada uma também tem um projeto só dela, com manual e instalador.

### Listas

| Ferramenta | O que faz | Descargas |
|---|---|---|
| [Departure List](https://github.com/pmlgdfp/Departure-List) | A lista de partidas do teu aeroporto | ![Departure-List](https://img.shields.io/github/downloads/pmlgdfp/Departure-List/total?label=) |
| [ETWR List](https://github.com/pmlgdfp/ETWR-List) | Voos que vão entrar no teu setor | ![ETWR-List](https://img.shields.io/github/downloads/pmlgdfp/ETWR-List/total?label=) |
| [Sector List](https://github.com/pmlgdfp/Sector-List) | Todos os voos do teu setor numa lista | ![Sector-List](https://img.shields.io/github/downloads/pmlgdfp/Sector-List/total?label=) |
| [Traffic Management List](https://github.com/pmlgdfp/Traffic-Management-List) | Sequência das chegadas, com hora e espera | ![Traffic-Management-List](https://img.shields.io/github/downloads/pmlgdfp/Traffic-Management-List/total?label=) |
| [Uncontrolled List](https://github.com/pmlgdfp/Uncontrolled-List) | Voos que não são de ninguém | ![Uncontrolled-List](https://img.shields.io/github/downloads/pmlgdfp/Uncontrolled-List/total?label=) |
| [Lost List](https://github.com/pmlgdfp/Lost-List) | Voos que perderam o sinal de radar | ![Lost-List](https://img.shields.io/github/downloads/pmlgdfp/Lost-List/total?label=) |

### Aviões e etiquetas

| Ferramenta | O que faz | Descargas |
|---|---|---|
| [Radar Labels](https://github.com/pmlgdfp/Radar-Labels) | As etiquetas dos aviões com uma letra fácil de ler | ![Radar-Labels](https://img.shields.io/github/downloads/pmlgdfp/Radar-Labels/total?label=) |
| [Extended Label](https://github.com/pmlgdfp/Extended-Label) | Tudo sobre um voo numa caixa preta | ![Extended-Label](https://img.shields.io/github/downloads/pmlgdfp/Extended-Label/total?label=) |
| [CPDLC Labels](https://github.com/pmlgdfp/CPDLC-Labels) | Ver no indicativo quem está ligado por CPDLC | ![CPDLC-Labels](https://img.shields.io/github/downloads/pmlgdfp/CPDLC-Labels/total?label=) |
| Always Callsign | O indicativo sempre à vista na etiqueta |  |
| [Aircraft Symbols](https://github.com/pmlgdfp/Aircraft-Symbols) | Os aviões em bolinha, no radar e no radar de solo | ![Aircraft-Symbols](https://img.shields.io/github/downloads/pmlgdfp/Aircraft-Symbols/total?label=) |
| [Ground Traffic Filter](https://github.com/pmlgdfp/Ground-Traffic-Filter) | Os aviões no chão não aparecem no radar | ![Ground-Traffic-Filter](https://img.shields.io/github/downloads/pmlgdfp/Ground-Traffic-Filter/total?label=) |
| [Traffic Beyond Range](https://github.com/pmlgdfp/Traffic-Beyond-Range) | Ver aviões para lá do alcance do EuroScope | ![Traffic-Beyond-Range](https://img.shields.io/github/downloads/pmlgdfp/Traffic-Beyond-Range/total?label=) |
| [Conflict Alert](https://github.com/pmlgdfp/Conflict-Alert) | Aviso de conflito entre dois aviões | ![Conflict-Alert](https://img.shields.io/github/downloads/pmlgdfp/Conflict-Alert/total?label=) |
| [Altitude Alert](https://github.com/pmlgdfp/Altitude-Alert) | Aviso quando um avião está baixo demais | ![Altitude-Alert](https://img.shields.io/github/downloads/pmlgdfp/Altitude-Alert/total?label=) |

### Mapas, rotas, cores e letra

| Ferramenta | O que faz | Descargas |
|---|---|---|
| LPFR Radar Map | O mapa do radar do sul de Portugal para o TopSky |  |
| [LPFR Airport Map](https://github.com/pmlgdfp/LPFR-Airport-Map) | O chão do aeroporto de Faro para o Ground Radar | ![LPFR-Airport-Map](https://img.shields.io/github/downloads/pmlgdfp/LPFR-Airport-Map/total?label=) |
| [Second Radar](https://github.com/pmlgdfp/Second-Radar) | Um segundo mapa dentro do radar | ![Second-Radar](https://img.shields.io/github/downloads/pmlgdfp/Second-Radar/total?label=) |
| [Routes and Vectors](https://github.com/pmlgdfp/Routes-and-Vectors) | Rota com horas, vetores e diretos no mapa | ![Routes-and-Vectors](https://img.shields.io/github/downloads/pmlgdfp/Routes-and-Vectors/total?label=) |
| VFR Routes | A rota dos voos VFR, com horas |  |
| LPPC Airspace Plan | As áreas militares do dia ligam-se sozinhas |  |
| LPPC Map Updates | Aviso quando a vACC muda os mapas do chão |  |
| Radar Colours | As cores de um radar moderno para o TopSky e o Ground Radar |  |
| [Radar Font](https://github.com/pmlgdfp/Radar-Font) | Uma letra de radar para o EuroScope | ![Radar-Font](https://img.shields.io/github/downloads/pmlgdfp/Radar-Font/total?label=) |
| [TopSky Fonts](https://github.com/pmlgdfp/TopSky-Fonts) | Os números das áreas crescem com o zoom | ![TopSky-Fonts](https://img.shields.io/github/downloads/pmlgdfp/TopSky-Fonts/total?label=) |

### Janelas, barra, rato e teclado

| Ferramenta | O que faz | Descargas |
|---|---|---|
| [Message Window](https://github.com/pmlgdfp/Message-Window) | As mensagens todas numa janela com separadores | ![Message-Window](https://img.shields.io/github/downloads/pmlgdfp/Message-Window/total?label=) |
| METAR Bar | METAR, TAF e letra do ATIS na barra de cima |  |
| NOTAM Window | Os NOTAM dos aeroportos dentro do radar |  |
| [Airport ATIS](https://github.com/pmlgdfp/Airport-ATIS) | O ATIS de qualquer aeroporto, feito e atualizado sozinho | ![Airport-ATIS](https://img.shields.io/github/downloads/pmlgdfp/Airport-ATIS/total?label=) |
| [Radar Clock](https://github.com/pmlgdfp/Radar-Clock) | O relógio do radar, em UTC | ![Radar-Clock](https://img.shields.io/github/downloads/pmlgdfp/Radar-Clock/total?label=) |
| [Active Positions](https://github.com/pmlgdfp/Active-Positions) | Posições ligadas e as frequências delas | ![Active-Positions](https://img.shields.io/github/downloads/pmlgdfp/Active-Positions/total?label=) |
| [Sensor Status](https://github.com/pmlgdfp/Sensor-Status) | Estado dos radares e dos outros sensores | ![Sensor-Status](https://img.shields.io/github/downloads/pmlgdfp/Sensor-Status/total?label=) |
| [Full Screen](https://github.com/pmlgdfp/Full-Screen) | O EuroScope em ecrã inteiro com a tecla F11 | ![Full-Screen](https://img.shields.io/github/downloads/pmlgdfp/Full-Screen/total?label=) |
| [Radar Mouse](https://github.com/pmlgdfp/Radar-Mouse) | O rato como num sistema de radar | ![Radar-Mouse](https://img.shields.io/github/downloads/pmlgdfp/Radar-Mouse/total?label=) |
| Radar Keys | As teclas F como num teclado de radar |  |
| Airline Callsigns | O nome de rádio das companhias que faltam |  |

### Torre e solo

| Ferramenta | O que faz | Descargas |
|---|---|---|
| [Runway Sequence](https://github.com/pmlgdfp/Runway-Sequence) | Fitas eletrónicas para a torre: os parados numa lista, os que mexem na outra | ![Runway-Sequence](https://img.shields.io/github/downloads/pmlgdfp/Runway-Sequence/total?label=) |
| [DEP ARR List](https://github.com/pmlgdfp/DEP-ARR-List) | Partidas e chegadas no radar de solo | ![DEP-ARR-List](https://img.shields.io/github/downloads/pmlgdfp/DEP-ARR-List/total?label=) |
| [DEP ARR Timer](https://github.com/pmlgdfp/DEP-ARR-Timer) | Segundos até cada chegada e desde cada partida | ![DEP-ARR-Timer](https://img.shields.io/github/downloads/pmlgdfp/DEP-ARR-Timer/total?label=) |
| [LPFR APP Window](https://github.com/pmlgdfp/LPFR-APP-Window) | O mapa da aproximação de Faro no radar de solo | ![LPFR-APP-Window](https://img.shields.io/github/downloads/pmlgdfp/LPFR-APP-Window/total?label=) |
| [LPFR Slots](https://github.com/pmlgdfp/LPFR-Slots) | Slots de descolagem (CTOT) para Faro | ![LPFR-Slots](https://img.shields.io/github/downloads/pmlgdfp/LPFR-Slots/total?label=) |
| LPFR Auto Clearance | Squawk e nível já dados às partidas de Faro |  |
| [LPFR TMA](https://github.com/pmlgdfp/LPFR-TMA) | Mais uma posição em Faro: LPFR_U_APP, 119.130 | ![LPFR-TMA](https://img.shields.io/github/downloads/pmlgdfp/LPFR-TMA/total?label=) |

### Aplicações

| Ferramenta | O que faz | Descargas |
|---|---|---|
| [Airport Wind](https://github.com/pmlgdfp/Airport-Wind) | O vento da pista em ecrã inteiro | ![Airport-Wind](https://img.shields.io/github/downloads/pmlgdfp/Airport-Wind/total?label=) |
| [Runway Manager](https://github.com/pmlgdfp/Runway-Manager) | A linha do tempo da pista | ![Runway-Manager](https://img.shields.io/github/downloads/pmlgdfp/Runway-Manager/total?label=) |
| [Arrivals Departures](https://github.com/pmlgdfp/Arrivals-Departures) | As listas CDM de chegadas e partidas | ![Arrivals-Departures](https://img.shields.io/github/downloads/pmlgdfp/Arrivals-Departures/total?label=) |

## Passo a passo

### Começar na torre

1. Abre o ecrã do radar de solo: as fitas, a lista, o temporizador e a janela APP já estão no sítio.
2. Dá a autorização com **CLR**, na **DEP Sequence**. Com o **PUSH**, a fita passa para a **RWY Sequence**.

### Começar na aproximação

1. Abre o ecrã do radar e usa **Shortcut...** para abrir as janelas.
2. Clica num avião para ver a Extended Label e escrever-lhe.
3. As listas de espera do TopSky já trazem os pontos de Faro: **GEBTI**, **KOPAV** e **GIMAL**.

### Avisos de pista

1. O Ground Radar avisa quando um avião entra na pista sem autorização (**RWY INCURSION**) ou descola sem ela (**NO TOF CLR**).
2. Para ele saber quem está autorizado, arrasta a partida para cima da fita vermelha quando a mandas alinhar e clica em **T/O** quando autorizas a descolagem.
3. Os botões **RIM** e **CBM**, na barra do radar de solo, desligam e voltam a ligar os avisos.

### Ligar como LPFR_U_APP

1. Só na primeira vez: abre o EuroScope com o botão direito > **Executar como administrador**, espera por **Ready** no separador **INFO**, fecha e abre normalmente.
2. Em **CONNECT**, escolhe o perfil **LPFR_U_APP**. A frequência é **119.130**.
3. A zona fica escura no mapa. Trabalha como o **LPFR_APP**, mas do FL110 ao FL240.
4. Um voo assumido por ti mostra **ASSU FRTMA**. Com o **LPFR_APP** ligado, ele fica até ao FL100.

### Trabalhar com outro controlador

1. Com o pacote nos dois, o que um muda nas fitas, nas stands e no ATIS aparece no outro em 1 a 3 segundos. Com GND e TWR ligadas, cada uma só mexe nas suas fitas.

> [!NOTE]
> Se a vACC lançar um pacote LPPC novo, instala-o e abre o EuroScope duas vezes: o plugin volta a pôr o que falta.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRDEP` | Departure List. |
| `.LFRGDL` | Global Departure List: partidas de aeródromos sem torre. |
| `.LFRSECT` | Sector List. |
| `.LFRETWR` | ETWR List. |
| `.LFRTML` | Traffic Management List. |
| `.LFRUNC` | Uncontrolled List. |
| `.LFRLOST` | Lost List. |
| `.LFRCLOCK` | Relógio. |
| `.LFREXT` | Extended Label. |
| `.LFRSENSOR` | Sensor Status. |
| `.LFRPOS` | Posições ligadas. |
| `.LFR2ND` | Segundo radar. |
| `.LFRMSG` | Message Window. |
| `.LFRMET` | METAR e TAF. |
| `.LFRNOTAM` | Botão dos NOTAM. |
| `.LFRSEQ` | RWY Sequence: fitas dos aviões a mexer. |
| `.LFRDSEQ` | DEP Sequence: fitas das partidas paradas. |
| `.LFRVL` | Botões V e L nas chegadas e T/O nas partidas da RWY Sequence. |
| `.LFRARR` | DEP / ARR List. |
| `.LFRTIMER` | Temporizador. |
| `.LFRTRF 315` | Aviões fora do alcance, até FL315. |
| `.LFRSTCA` | Aviso de conflito dos VFR. |
| `.LFRAIRPORT XXXX` | Escolhe o aeroporto. |
| `.LFRTIDY` | Arruma as janelas do radar de solo. |
| `.LFRSYNC` | Liga ou desliga a partilha com os outros controladores. |
| `.LFRAPP` | Janela APP do radar de solo. |
| `.LFRATIS` | Janela do ATIS. |
| `.LFRSYNC` | Liga ou desliga a partilha com os outros controladores. |
| `.LFRHELP` | Mostra os comandos todos. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| O Windows não deixa abrir o ficheiro. | Botão direito no ficheiro > **Propriedades** > visto em **Desbloquear** > **OK**. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/LPPC-Tools/issues).

## Código

O pacote está em [`EuroScope`](EuroScope), com as pastas como ficam no computador e sem os programas, que vêm no zip. O código do plugin está em [`src`](src).

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

O [`fontset.cpp`](installer/fontset.cpp) é o que instala a letra e confirma que é a que o Windows usa.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
