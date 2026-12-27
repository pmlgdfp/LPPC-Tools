# LPPC Tools

O pacote completo de Faro para o EuroScope.

[English](README.md) · **Português** · [Descarregar](download) · [Manual em PDF](manual/LPPC-Tools-Manual-PT.pdf)

![LPPC Tools](images/screen-ground.png)

## Instalar e usar, em resumo

1. Instala primeiro o EuroScope e o pacote LPPC oficial da vACC, e confirma que funcionam.
2. Fecha o EuroScope e extrai o zip.
3. Copia o que está na pasta **EuroScope** do zip para `C:\Program Files (x86)\EuroScope` e aceita substituir.
4. Em `LPPC\Letra`, botão direito em **EuroScope.ttf** > **Instalar para todos os utilizadores**.
5. Abre o EuroScope com o perfil **LPPC APS**, espera pelo **Ready** no separador **INFO**, fecha e volta a abrir.
6. Ao ligar, escreve outra vez o teu nome, CID e palavra-passe. O pacote não traz os dados de ninguém.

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
| [`LPPC-Tools-Setup.exe`](download/LPPC-Tools-Setup.exe?raw=true) | Instalador. É a maneira mais fácil. |
| [`LPPC-Tools.zip`](download/LPPC-Tools.zip?raw=true) | Tudo numa pasta, com este manual e as licenças. |
| [`LPPC-Tools-with-bat.zip`](download/LPPC-Tools-with-bat.zip?raw=true) | O mesmo, com programas .bat que fazem alguns passos. |

### Passo a passo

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
| `.LFRAPP` | Janela APP do radar de solo. |
| `.LFRATIS` | Janela do ATIS. |
| `.LFRHELP` | Mostra os comandos todos. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| O Windows não deixa abrir o ficheiro. | Botão direito no ficheiro > **Propriedades** > visto em **Desbloquear** > **OK**. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/LPPC-Tools/issues).

## Código

O pacote está em [`EuroScope`](EuroScope), com as pastas como ficam no computador e sem os programas, que vêm no zip. O código do plugin está em [`src`](src).

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
