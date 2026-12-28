# LPPC Tools

O pacote completo de Faro para o EuroScope.

[English](README.md) · **Português** · [Descarregar](download) · [Manual em PDF](manual/LPPC-Tools-Manual-PT.pdf)

![LPPC Tools](images/screen-ground.png)

## Instalar e usar, em resumo

1. Instala primeiro o EuroScope e o pacote LPPC oficial da vACC, e confirma que funcionam.
2. Descarrega [`LPPC-Tools-Quick.exe`](download/LPPC-Tools-Quick.exe?raw=true), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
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

Está tudo na página do projeto, na pasta [`download`](download). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`LPPC-Tools-Quick.exe`](download/LPPC-Tools-Quick.exe?raw=true) | Rápido. Dois cliques e fica pronto: encontra o EuroScope e instala, sem perguntar nada. |
| [`LPPC-Tools-Setup.exe`](download/LPPC-Tools-Setup.exe?raw=true) | Normal. Instalador em que escolhes a pasta. |
| [`LPPC-Tools.zip`](download/LPPC-Tools.zip?raw=true) | Tudo numa pasta, com este manual e as licenças. |
| [`LPPC-Tools-with-bat.zip`](download/LPPC-Tools-with-bat.zip?raw=true) | O mesmo, com programas .bat que fazem alguns passos. |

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

| Ferramenta | O que faz |
|---|---|
| [Departure List](https://github.com/pmlgdfp/Departure-List) | A lista de partidas do teu aeroporto |
| [ETWR List](https://github.com/pmlgdfp/ETWR-List) | Voos que vão entrar no teu setor |
| [Sector List](https://github.com/pmlgdfp/Sector-List) | Todos os voos do teu setor numa lista |
| [Traffic Management List](https://github.com/pmlgdfp/Traffic-Management-List) | Sequência das chegadas, com hora e espera |
| [Uncontrolled List](https://github.com/pmlgdfp/Uncontrolled-List) | Voos que não são de ninguém |
| [Lost List](https://github.com/pmlgdfp/Lost-List) | Voos que perderam o sinal de radar |

### Aviões e etiquetas

| Ferramenta | O que faz |
|---|---|
| [Radar Labels](https://github.com/pmlgdfp/Radar-Labels) | As etiquetas dos aviões com uma letra fácil de ler |
| [Extended Label](https://github.com/pmlgdfp/Extended-Label) | Tudo sobre um voo numa caixa preta |
| [CPDLC Labels](https://github.com/pmlgdfp/CPDLC-Labels) | Ver no indicativo quem está ligado por CPDLC |
| [Always Callsign](https://github.com/pmlgdfp/Always-Callsign) | O indicativo sempre à vista na etiqueta |
| [Aircraft Symbols](https://github.com/pmlgdfp/Aircraft-Symbols) | Os aviões em bolinha, no radar e no radar de solo |
| [Ground Traffic Filter](https://github.com/pmlgdfp/Ground-Traffic-Filter) | Os aviões no chão não aparecem no radar |
| [Traffic Beyond Range](https://github.com/pmlgdfp/Traffic-Beyond-Range) | Ver aviões para lá do alcance do EuroScope |
| [Conflict Alert](https://github.com/pmlgdfp/Conflict-Alert) | Aviso de conflito entre dois aviões |
| [Altitude Alert](https://github.com/pmlgdfp/Altitude-Alert) | Aviso quando um avião está baixo demais |

### Mapas, rotas, cores e letra

| Ferramenta | O que faz |
|---|---|
| [LPFR Radar Map](https://github.com/pmlgdfp/LPFR-Radar-Map) | O mapa do radar do sul de Portugal para o TopSky |
| [LPFR Airport Map](https://github.com/pmlgdfp/LPFR-Airport-Map) | O chão do aeroporto de Faro para o Ground Radar |
| [Second Radar](https://github.com/pmlgdfp/Second-Radar) | Um segundo mapa dentro do radar |
| [Routes and Vectors](https://github.com/pmlgdfp/Routes-and-Vectors) | Rota com horas, vetores e diretos no mapa |
| [VFR Routes](https://github.com/pmlgdfp/VFR-Routes) | A rota dos voos VFR, com horas |
| [LPPC Airspace Plan](https://github.com/pmlgdfp/LPPC-Airspace-Plan) | As áreas militares do dia ligam-se sozinhas |
| [LPPC Map Updates](https://github.com/pmlgdfp/LPPC-Map-Updates) | Aviso quando a vACC muda os mapas do chão |
| [Radar Colours](https://github.com/pmlgdfp/Radar-Colours) | As cores de um radar moderno para o TopSky e o Ground Radar |
| [Radar Font](https://github.com/pmlgdfp/Radar-Font) | Uma letra de radar para o EuroScope |
| [TopSky Fonts](https://github.com/pmlgdfp/TopSky-Fonts) | Os números das áreas crescem com o zoom |

### Janelas, barra, rato e teclado

| Ferramenta | O que faz |
|---|---|
| [Message Window](https://github.com/pmlgdfp/Message-Window) | As mensagens todas numa janela com separadores |
| [METAR Bar](https://github.com/pmlgdfp/METAR-Bar) | METAR, TAF e letra do ATIS na barra de cima |
| [NOTAM Window](https://github.com/pmlgdfp/NOTAM-Window) | Os NOTAM dos aeroportos dentro do radar |
| [Airport ATIS](https://github.com/pmlgdfp/Airport-ATIS) | O ATIS de qualquer aeroporto, feito e atualizado sozinho |
| [Radar Clock](https://github.com/pmlgdfp/Radar-Clock) | O relógio do radar, em UTC |
| [Active Positions](https://github.com/pmlgdfp/Active-Positions) | Posições ligadas e as frequências delas |
| [Sensor Status](https://github.com/pmlgdfp/Sensor-Status) | Estado dos radares e dos outros sensores |
| [Full Screen](https://github.com/pmlgdfp/Full-Screen) | O EuroScope em ecrã inteiro com a tecla F11 |
| [Radar Mouse](https://github.com/pmlgdfp/Radar-Mouse) | O rato como num sistema de radar |
| [Radar Keys](https://github.com/pmlgdfp/Radar-Keys) | As teclas F como num teclado de radar |
| [Airline Callsigns](https://github.com/pmlgdfp/Airline-Callsigns) | O nome de rádio das companhias que faltam |

### Torre e solo

| Ferramenta | O que faz |
|---|---|
| [Runway Sequence](https://github.com/pmlgdfp/Runway-Sequence) | Fitas eletrónicas da pista, para a torre |
| [DEP ARR List](https://github.com/pmlgdfp/DEP-ARR-List) | Partidas e chegadas no radar de solo |
| [DEP ARR Timer](https://github.com/pmlgdfp/DEP-ARR-Timer) | Segundos até cada chegada e desde cada partida |
| [LPFR APP Window](https://github.com/pmlgdfp/LPFR-APP-Window) | O mapa da aproximação de Faro no radar de solo |
| [LPFR Slots](https://github.com/pmlgdfp/LPFR-Slots) | Slots de descolagem (CTOT) para Faro |
| [LPFR Auto Clearance](https://github.com/pmlgdfp/LPFR-Auto-Clearance) | Squawk e nível já dados às partidas de Faro |
| [LPFR TMA](https://github.com/pmlgdfp/LPFR-TMA) | Mais uma posição em Faro: LPFR_TMA, 119.130 |

### Aplicações

| Ferramenta | O que faz |
|---|---|
| [Airport Wind](https://github.com/pmlgdfp/Airport-Wind) | O vento da pista em ecrã inteiro |
| [Runway Manager](https://github.com/pmlgdfp/Runway-Manager) | A linha do tempo da pista |
| [Arrivals Departures](https://github.com/pmlgdfp/Arrivals-Departures) | As listas CDM de chegadas e partidas |

## Passo a passo

### Começar na torre

1. Abre o ecrã do radar de solo: as fitas, a lista, o temporizador e a janela APP já estão no sítio.
2. Assume o voo e segue-o na fita, do **On Ground** até ao **Airborne**.

### Começar na aproximação

1. Abre o ecrã do radar e usa **Shortcut...** para abrir as janelas.
2. Clica num avião para ver a Extended Label e escrever-lhe.

### Ligar como LPFR_TMA

1. Só na primeira vez: abre o EuroScope com o botão direito > **Executar como administrador**, espera por **Ready** no separador **INFO**, fecha e abre normalmente.
2. Em **CONNECT**, escolhe o perfil **LPFR_TMA**. A frequência é **119.130**.
3. A zona fica escura no mapa. Trabalha como o **LPFR_APP**, mas do FL110 ao FL240.
4. Um voo assumido por ti mostra **ASSU FRTMA**. Com o **LPFR_APP** ligado, ele fica até ao FL100.

### Trabalhar com outro controlador

1. Com o pacote nos dois, o que um muda nas fitas, nas stands e no ATIS aparece no outro em 1 a 3 segundos.

> [!NOTE]
> Se a vACC lançar um pacote LPPC novo, instala-o e abre o EuroScope duas vezes: o plugin volta a pôr o que falta.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRDEP` | Departure List. |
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
| `.LFRSEQ` | Fitas da pista. |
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

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
