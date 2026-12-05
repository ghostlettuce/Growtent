# Growtent Controller

Placa de expansão (estilo HAT) para Raspberry Pi 2, feita para automatizar o
controlo de uma estufa/growtent: rega, monitorização de humidade do solo,
temperatura/humidade interior e exterior, nível de água e alertas.

> Projeto pessoal, open hardware. Desenhado em [KiCad](https://www.kicad.org/) 10.0.8.

![Growtent Controller](docs/board_top.png)
<!-- substitui pela tua própria imagem do render 3D ou da placa montada -->

## Funcionalidades

- **8 relés** (fora da placa), driver direto por transístor 2N2222 com díodo
  de roda livre e LED indicador no próprio relé.
- **8 entradas analógicas** para sensores capacitivos de humidade do solo
  (v1.2), via 2× ADS1115 (I2C), com filtro RC por canal.
- **2× SHT31** (temperatura/humidade) — um interior, um exterior (cabo de 2m),
  em endereços I2C distintos (0x44 / 0x45).
- **Sensor de boia** (nível de água) e **deteção de UPS** (tensão pré-UPS via
  divisor resistivo).
- **Buck converter 24V→5V integrado** (LM2576T-5.0) — fonte única de
  alimentação, sem necessitar de duas fontes externas.
- **LEDs de estado**: rail 5V, rail 24V, e heartbeat de atividade do RPi
  (controlado por software).
- **Buzzer de alerta**, com o mesmo driver dos relés.
- **Proteções**: fusíveis PTC (polyfuse) com isolamento seletivo por ramo,
  TVS nos rails de 5V e 24V, díodo de proteção de polaridade inversa.
- Pontos de teste (test points) para alimentação e sinais principais.
- Headers de expansão livres: I2C, UART, SPI e GPIO genérico.

## Hardware

| | |
|---|---|
| MCU/host | Raspberry Pi 2 (conector HAT de 40 pinos) |
| Alimentação | 24V DC externa, único rail de entrada |
| Dimensões da PCB | ~131mm × 102mm |
| Fabricação | JLCPCB (THT, 1oz cobre, 2 camadas) |
| CAD | KiCad 10.0.8 |

## Estrutura do repositório

```
Growtent.kicad_pro      -> projeto KiCad
Growtent.kicad_sch       -> esquemático
Growtent.kicad_pcb       -> layout da PCB
Growtent.kicad_prl       -> preferências locais do projeto (não essencial)
fp-info-cache            -> cache de footprints (gerado automaticamente)
docs/                    -> renders, fotos, diagramas
bom/                     -> lista de materiais (BOM) exportada
gerbers/                 -> ficheiros de fabrico exportados (quando gerados)
```

> O software de controlo (Python, corre no RPi) vive num repositório
> separado: [`growtent-controller`](../growtent-controller) — HAL com
> suporte a hardware simulado para desenvolvimento sem a placa física.

## Histórico de revisões

| Versão | Data | Alterações principais |
|---|---|---|
| v1.0 | 2026 | Versão inicial: 8 relés, 8 entradas analógicas (2× ADS1115), 1× SHT31, boia, deteção de UPS, proteções de alimentação. |
| v1.1 | 2026-11 | Buck converter 24V→5V integrado (fonte única), 2º SHT31 (exterior), LEDs de estado (5V/24V/heartbeat), buzzer de alerta, TVS adicional no rail de 24V. |
| v1.2 | 2026-12 | Correção e adição de proteção do circuito de deteção de UPS |

## Fabricar a placa

1. Abre o projeto no KiCad 10.0.8.
2. Corre ERC e DRC e confirma que estão limpos.
3. `Ficheiro → Fabricação → Gerbers` (e `Furos`) com as definições do JLCPCB.
4. `Ficheiro → Fabricação → Posições dos Componentes` e `BOM` se fores pedir
   montagem automática (não aplicável nesta versão — ver nota abaixo).
5. Envia o `.zip` de gerbers para o JLCPCB.

> Esta placa foi pensada para soldadura manual (THT), incluindo pelo
> utilizador. Ver notas no histórico do projeto sobre porque não compensa
> montagem SMD/automática para uma unidade só.

## Lista de materiais (BOM)

Ver [`bom/`](bom/) para a lista completa com referências, valores e
fornecedores sugeridos (Mouser / LCSC / AliExpress).

## Licença

Hardware licenciado sob **CERN-OHL-S-2.0** (open hardware, strongly
reciprocal) — ver [`LICENSE`](LICENSE).
<!-- confirma se é esta a licença que queres antes do primeiro commit -->

## Autor

Rafael Anunciada
