# Repositório de Configurações - Router CNC para PCBs

## Sobre este Repositório
Este repositório documenta as configurações, parâmetros de corte e o fluxo de trabalho ideal para a usinagem de Placas de Circuito Impresso (PCBs) utilizando uma Router CNC. O foco principal é a integração entre o **FlatCAM** (para conversão dos arquivos GERBER em G-Code) e o **Autoleveller** (para calibração e mapeamento da superfície).

---

## Fluxo de Trabalho (Workflow)

A usinagem de PCBs exige precisão milimétrica. O processo adotado segue estas etapas:

1. **Design da PCB:** Criação do esquemático e layout em softwares de EDA (KiCad, Eagle, Proteus, EasyEDA, etc.) e exportação das camadas em arquivos `GERBER` e `EXCELLON` (para furos).
2. **Processamento CAM (FlatCAM):** * Importação dos arquivos GERBER.
   * **Isolation Routing:** Geração das rotas para isolamento das trilhas.
   * **Drilling:** Conversão dos arquivos de furação.
   * **Board Cutout / Edge Cuts:** Geração do percurso para recortar a placa da matriz.
   * *Exportação do G-Code bruto para cada uma dessas etapas.*
3. **Nivelamento (Autoleveller):** * Importação do G-Code de gravação de trilhas (gerado no FlatCAM) para o Autoleveller.
   * O software insere comandos de sondagem (probing) no código para criar uma malha de nivelamento (Heightmap) baseada na superfície real da placa de cobre.
4. **Usinagem CNC:** Envio do G-Code (com a malha de nivelamento aplicada) para o software controlador da máquina (Candle, bCNC, Mach3, etc.) para realizar o corte exato, compensando qualquer empenamento do fenolite ou FR4.

---

## Parâmetros de Ferramentas e Corte (FlatCAM)

> **Nota:** Estes valores são um ponto de partida. Eles devem ser ajustados conforme a rigidez da sua máquina e a vida útil das fresas.

| Processo | Ferramenta Recomendada | Diâmetro / Ângulo | Profundidade (Z Cut) | Avanço (Feed X/Y) | Mergulho (Plunge Z) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Isolamento de Trilhas** | V-Bit (Buril de Gravação) | 0.1mm a 0.2mm - 30° a 45° | -0.05 mm a -0.1 mm | 100 - 150 mm/min | 50 mm/min |
| **Limpeza (Clearance)** | Endmill (Fresa Topo Reto) | 0.8mm a 1.0mm | -0.05 mm a -0.1 mm | 150 - 200 mm/min | 50 mm/min |
| **Furação (Drilling)** | Broca (Carbide Drill Bit) | 0.8mm a 1.2mm | -1.8 mm *(atravessa placa)* | N/A | 50 - 80 mm/min |
| **Corte de Contorno** | Endmill (Fresa Topo Reto) | 1.5mm a 2.0mm | -1.8 mm *(passes de 0.4mm)* | 100 - 150 mm/min | 50 mm/min |

---

## Procedimento de Calibração (Autoleveller / Probe)

O nivelamento é a etapa mais crítica para garantir que as trilhas finas não sejam arrancadas ou fiquem curtas.

1. **Preparação Física:** Desligue o motor da fresa, isso evita que ela gire e acabe marcando a peça. Prenda firmemente a placa virgem na mesa de sacrifício. O uso de fita dupla face de boa qualidade é recomendado para evitar que o centro da placa estufe para cima. Limpe a superfície do cobre com álcool isopropílico.
2. **Conexão da Sonda (Z-Probe):** * Conecte o cabo do `GND` (terra) à fresa (no eixo do Spindle).
   * Conecte o cabo do `Sinal/Probe` diretamente fixado à borda de cobre da placa.
3. **Teste de Segurança:** Antes de descer o eixo Z pelo software, encoste manualmente o cabo do GND na placa de cobre e verifique se o software da CNC acusa o fechamento do contato. **Isso evita a quebra da fresa.**
4. **Definição da Origem (Zero Peça):** Posicione a fresa no local correspondente à origem da sua peça (normalmente o canto inferior esquerdo: `X0, Y0`). Desça o eixo Z devagar e faça a zeragem (`Z=0`) utilizando o Probe na superfície.
5. **Mapeamento da Malha:** Inicie o G-Code de sondagem. A máquina tocará a superfície repetidas vezes formando um *Grid* (ex: 10x10mm). 
6. **Aplicação:** Ao finalizar, o mapa de distorção é aplicado ao código de corte. O eixo Z agora fará microajustes de altura em tempo real enquanto usina.

---

## Configuração Especial para Placas Mach3 USB (Chinesas)

Placas controladoras Mach3 USB de fabricação chinesa apresentam problemas conhecidos com o comando `G31` (probing)[cite: 395, 396, 397]:
1. O comando `G31` trava quando executado num ficheiro de G-code[cite: 398].
2. Não atualiza as variáveis de sistema `#2000`, `#2001` e `#2002` (coordenadas de X, Y e Z no momento em que a sonda é acionada)[cite: 399].
3. Não escreve o ficheiro de coordenadas (triplet file) necessário para o Autoleveller.

Para contornar isto, é necessário utilizar macros personalizados e confirmação manual.

### 1. Instalação dos Macros no Mach3
[cite_start]Crie os seguintes ficheiros na pasta `C:\Mach3\macros\Mach3Mill\`:

**M2001.M1S (Pre-Probe Routine):** 
```vbscript
'Espera estabilização e pede confirmação antes do G31
Const DELAY_START = 500
Const DELAY_WAIT = 200
Sleep(DELAY_START)
While IsMoving()
 Sleep(DELAY_WAIT)
Wend
StartG31 = Question("Start G31 probing now?")
```

**M2003.M1S (Initialize Heightmap File):**
```vbscript
'Inicializa um novo ficheiro de heightmap
Const DELAY_START = 500
Const DELAY_WAIT = 200
Const HEIGHTMAP_FILE = "C:\heightmap.txt"
Sleep(DELAY_START)
While IsMoving()
 Sleep(DELAY_WAIT)
Wend
FinishG31 = Question("Initialize new heightmap file?")
SetVar(2000, GetDro(0))
SetVar(2001, GetDro(1))
SetVar(2002, GetDro(2))
Open HEIGHTMAP_FILE For Output As #1
Close #1
```

## 2. Configuração no Autoleveller

Estas configurações são feitas apenas uma vez:

* Custom Controller Options:
    * ir a ```Options``` -> ```Custom Controller Options```.
    * Pre-probe Command: **M2001**
    * Post-probe Command: **M2002**
    * Probe Word: **G31**
    * Zero Word: **G92**
    * Current Z Parameter:**#2002**
* Z Initialisation Routine:
    * Ir a ```Options``` -> ```Z initialisation routine```.
    * Ativar "Use custom block" e copiar o código do bloco padrão.
    * Importante: Substituir M2002 por M2003 no código copiado.
    * Fazer isto tanto no separador "PFG File" como no "AL File".

### 3. Fluxo de Trabalho (Operação com Mach3 USB)
1. Carregar G-code Original: Abra o ficheiro exportado pelo FlatCAM (Load OGF no AutoLeveller).  
2. Gerar Ficheiro de Probe (PFG): Clique em Generate PFG e guarde o ficheiro (ex: PFG~100x80.nc).  
3. Executar o Probe no Mach3:
    * Carregue o ficheiro PFG no Mach3 e faça o Cycle Start.  
    * O Mach3 irá pedir confirmação manual antes e depois de cada movimento de sondagem (comandos G31). Confirme pacientemente.  
    * No final, será criado o ficheiro C:\heightmap.txt.
4. Gerar o Código Corrigido:
    * Volte ao AutoLeveller, vá a File -> Raw Probe File e selecione o C:\heightmap.txt.
    * Clique em AutoLevel para gerar o G-Code final corrigido, pronto a ser maquinado!

## ✅ Checklist Pré-Operação

- [ ] Verificar se as unidades exportadas no FlatCAM estão em **Milímetros (mm)**.
- [ ] Checar se a ferramenta montada no Spindle corresponde à etapa correta do G-code (Não tentar furar com o V-bit!).
- [ ] Conferir o aperto da pinça (collet) e a fixação da placa na mesa.
- [ ] Ligar o Spindle e certificar-se de que a rotação (RPM) está adequada (geralmente máxima para PCBs).
- [ ] **EPIs:** Colocar óculos de proteção (fresas de carbide quebram facilmente e voam lascas) e máscara (o pó da fibra de vidro do FR4 é tóxico para os pulmões).