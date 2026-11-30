# Instruções de slides — adaptações de hardware para o SO

Este roteiro descreve a fronteira anterior à multitarefa: um programa na opção 1, com timer e troca de contexto ainda no contrato. O kernel atual já despacha até dez processos, com trap na palavra 3 e round-robin. A referência do que executa está no README e em `docs/CONTEXT.md`. Os selos abaixo não foram refeitos.

Instruções para construir os slides. Cada bloco abaixo define um slide: o que entra nele, o contexto que o texto precisa carregar, a adaptação e a estratégia. O que está marcado como implementado inclui o trecho de código que comprova. Não completar lacuna com mecanismo que não está neste arquivo.

Assunto dos slides, e só esse:

1. BIOS, HD emulado e comunicação entre os componentes.
2. Interrupções, temporizadores, pilhas e troca de contexto.

Os quatro gerenciadores (processos, memória, E/S, arquivos) entram como o motivo de cada adaptação, no slide em que ela aparece. Não criar slides de paginação, CRUD ou syscall.

## 1. Regras de construção

Um mecanismo por slide. No corpo do slide: mapa, tabela curta ou trecho de código. A nota de contexto é a fonte do texto; ela não vai inteira para o slide. O título nomeia o mecanismo. O selo fica visível.

O primeiro slide junta o pedido e o que o código já executa: um programa sai do HD, roda na folha e o `HLT` devolve o menu. O último slide repete a fronteira: Fase 1 em simulação; timer, interrupção e troca preemptiva são o contrato da Fase 2.

Três selos, no canto de cada slide:

- **Implementado** — há código integrado e teste.
- **Parcial** — o pedaço existe, o gerenciador ainda não fecha.
- **Planejado** — decisão já tomada, sem módulo nem chamada no caminho do menu.

Texto no presente só com o selo Implementado. Planejado entra como “o desenho da Fase 2 é…”.

Proibido escrever no slide, mesmo como “já está quase”:

- que existe BIOS, autoteste ou carga do kernel a partir do HD no reset;
- que `interrupt_timer`, modo privilegiado, supervisor em 3840 ou `ctrl` (4090) existem;
- que `IN` e `OUT` são syscall;
- que round-robin, `context_switch`, `save_context` ou `restore_context` participam da execução;
- que há 10 PCBs ativos (o fonte tem 4, e o menu não os usa);
- que a Fase 1 já rodou na placa (os testes `tb_menu`, `tb_retorno`, `tb_hd_map`, `tb_hd_stall` e `tb_lcd` passam no Icarus).

`create_process` grava bases do mapa antigo (`512 + pid * 256` e `128 + pid * 512`). Não citar essas contas. A estratégia vigente é folha fixa em 3072 e janela fixa em 1536.

## 2. Sequência

| # | Slide | Selo | Gerenciador que essa adaptação serve |
|---|--------|------|--------------------------------------|
| 1 | O que foi pedido e o que já roda | Implementado | visão |
| 2 | Mapa que todas as adaptações compartilham | Implementado | memória |
| 3 | Boot sem BIOS | Implementado | todos |
| 4 | HD setorizado, não uma segunda RAM | Implementado | arquivos e memória |
| 5 | Comunicação: MMIO, duas portas e DMA | Implementado | E/S e memória |
| 6 | Caminho da opção 1 | Implementado | arquivos, memória, E/S |
| 7 | Pilha e frame, já no compilador | Implementado | processos e memória |
| 8 | Duas pilhas e a janela do programa | Implementado | memória e processos |
| 9 | Volta ao kernel: `runat`, `pc_load` e `HLT` | Implementado | processos |
| 10 | O que essa volta salva e o que falta | Parcial | processos |
| 11 | Interrupção e timer | Planejado | processos |
| 12 | Troca preemptiva e o supervisor | Planejado | processos e memória |
| 13 | Fecho: implementado e Fase 2 | — | fecho |

---

### Slide 1 — O que foi pedido e o que já roda

**Contexto.** O processador é um MIPS-Lite de ciclo único, Harvard, na DE2-115. O kernel também é C- (`so/src/so.cms`), compilado pelo compilador do projeto. Para esse SO caber na plataforma, o hardware deixou de ser uma ROM fixa com `HLT` final: a memória de instrução passou a ser gravável, apareceu um disco de setores e o `HLT` ganhou um retorno armado. Isso já executa um programa e volta ao menu. Interrupção por quantum, timer e troca de contexto preemptiva estão especificados e ainda não estão no núcleo.

**No slide.** Três linhas: plataforma antes (ROM + `HLT` que congela) → plataforma agora (IMEM gravável, HD, retorno ao kernel) → ainda fora (timer, interrupção, supervisor).

**(a) Adaptação.** ROM de instrução somente leitura não recebe programa em tempo de execução. `HLT` que só congela o PC não devolve o controle ao kernel.

**(b) Estratégia em uso.** Imagem de reset `processador/so.txt` com o kernel nas palavras 0–1334. Programa escolhido copiado para a folha 3072. `runat(3072)` arma a volta; o `HLT` do programa devolve o PC ao kernel.

---

### Slide 2 — Mapa que todas as adaptações compartilham

**Contexto.** IMEM e RAM têm 4096 palavras de 32 bits. O endereço é de palavra: o PC soma 1, não 4. Código e dados nunca dividem o mesmo array. O kernel fica residente em 0–3071 para uma troca não precisar buscá-lo de novo. A folha 3072–3839 é a única região de código substituída. 3840–4095 está reservada ao supervisor e hoje está em zero. Na RAM, 0–1023 é do kernel, 1024–1279 é o mailbox (contexto), 1280–1535 é buffer de um setor, 1536–1791 é a janela de dados do programa, 4088–4095 é MMIO e não entra na RAM.

**No slide.** O diagrama abaixo, sem tabela de registradores.

```text
IMEM 0–3071 kernel | 3072–3839 folha | 3840–4095 supervisor (vazia)
RAM  0–1023 kernel | 1024–1279 mailbox | 1280–1535 buffer
     1536–1791 janela | 4088–4095 MMIO
HD   64 setores × 256 palavras
```

**(a) Adaptação.** O núcleo antigo não tinha três regiões co-residentes nem faixa de periférico no topo da RAM.

**(b) Estratégia em uso.** Particionamento fixo. Todo programa enxerga `$gp = 1536` e código em 3072. Cópias inativas ficam no HD, não em várias janelas simultâneas. Não há MMU nem paginação.

---

### Slide 3 — Boot sem BIOS

**Selo.** Implementado, pela ausência deliberada de BIOS.

**Contexto.** O requisito original pedia BIOS: autoteste, achar o disco e copiar o SO para a memória. Em 21/09/2026 isso foi descartado por priorização. A configuração da FPGA já grava `so.txt` na IMEM. O reset põe o PC em 0 e o prólogo do kernel começa. `main` chama `seed_catalog`, `init_procs` e `menu`. KEY[0] zera PC, banco e CSRs; não relê IMEM, RAM nem HD. As funções `bios_selftest` e `bios_load_catalog` continuam no arquivo e não são chamadas. `bios_selftest` ainda tem um `output(111)`, que roubaria o KEY[1] do menu se alguém a ligasse. O catálogo que o menu usa é a tabela fixa `seed_catalog` (IDs 1–10, setores 20–29). O setor 0 do HD já tem o diretório (assinatura `20261013`), e o kernel ainda não o lê.

**(a) Adaptação.** Não houve módulo de BIOS. Houve imagem de reset no lugar do carregador.

**(b) Estratégia em uso.** SO residente a partir do endereço 0. A carga de programa é por demanda, dentro da opção 1, não no boot.

```c
/* so/src/so.cms — main não chama bios_* */
void main(void)
{
    seed_catalog();
    init_procs();
    menu();
}
```

```verilog
/* processador/inst_mem_rw.v — a IMEM nasce com so.txt */
initial begin
    for (i = 0; i < (1<<ADDR_W); i = i + 1)
        mem[i] = {DATA_W{1'b0}};
    $readmemb(FILENAME, mem);
end
```

`FILENAME` padrão é `so.txt`. Palavra 3071 da imagem é `J 3071` (salto de guarda). 3072–4095 ficam em zero.

---

### Slide 4 — HD setorizado, não uma segunda RAM

**Selo.** Implementado. Módulo `processador/hd_sim.v`, integrado no top-level.

**Contexto.** O gerenciador de arquivos e o swapping precisam de persistência com geometria de disco. O módulo declara 8 trilhas, 8 setores por trilha, 256 palavras por setor: 64 setores, 16.384 palavras. O software só vê o LBA, de 0 a 63. O endereço interno é `LBA * 256 + deslocamento`; trilha e setor na trilha não viram registradores. Cada comando move o setor inteiro. Estado em `hd_status`: 0 idle, 1 busy, 2 done, 3 erro. Setor, base ou comando inválidos vão a erro e não transferem. A imagem `hd_image.txt` entra por `$readmemb` na configuração. Setor 0 é o diretório. Setores 20–29 são os dez programas (`area_triangulo` até `sort`). Setores 36–45 são as janelas dos PIDs 0–9, hoje zeradas. Setores 1–12, cópia do kernel, ainda estão em NOP: o kernel que executa é o de `so.txt`, não uma carga do disco. Não existe comando IMEM→HD; código de programa não é gravado de volta.

**(a) Adaptação.** A plataforma não tinha disco. A RAM não serve: não tem setor, não sobrevive como imagem própria e não distingue comando, ocupado e erro.

**(b) Estratégia em uso.** Quatro registradores MMIO, sem opcode novo na ISA.

| Endereço | Nome | Valores |
|----------|------|---------|
| 4092 | `hd_cmd` | 1 HD→RAM, 2 HD→IMEM, 3 RAM→HD |
| 4093 | `hd_sector` | LBA 0–63 |
| 4094 | `hd_addr` | base na RAM ou na IMEM |
| 4095 | `hd_status` | 0 idle, 1 busy, 2 done, 3 erro |

```verilog
/* processador/hd_sim.v */
parameter TRACKS       = 8,
parameter SPT          = 8,
parameter SECTOR_SZ    = 256,
...
(* ramstyle = "M9K" *) reg [DATA_W-1:0] storage [0:TOTAL_WORDS-1];
```

Estratégia da Fase 3, ainda sem leitura no kernel: o catálogo candidato é montado no buffer 1280–1535, `storeHD(0, 1280)` grava o setor 0 inteiro, e só então os vetores da RAM são publicados. Excluir zera o campo ativo; a posição da entrada é o setor `20 + posição`, então compactar o vetor mudaria o setor.

---

### Slide 5 — Comunicação entre CPU, memórias, HD e LCD

**Selo.** Implementado.

**Contexto.** “Sistema de comunicação” aqui é o contrato por onde os componentes se enxergam. A CPU busca instrução na porta A da IMEM e faz `LW`/`SW` na porta A da RAM, só até 4087. O HD usa a porta B das duas memórias e copia 256 palavras sem 256 pares de `LW`/`SW`. Enquanto a transferência não está idle, `cpu_freeze` corta a escrita da CPU e `cpu_stall` segura o PC; no ciclo da última palavra o PC avança uma vez. O top-level desvia os endereços 4088–4095 para registradores de periférico: 4088 `pc_load`, 4089 `cause`, 4090 `ctrl` (leitura 0, escrita descartada), 4091 LCD, 4092–4095 HD. O LCD não recebe string. O kernel grava modo, ID e PID em 4091; o `lcd_controller` desenha o texto fixo. A leitura devolve o índice do menu e o ack do KEY[1]. `IN` e `OUT` continuam opcodes: switches e sete segmentos, CPU parada até KEY[1]. Eles ainda não passam pelo kernel.

**(a) Adaptação.** Uma memória de uma porta só não deixa o disco escrever instrução enquanto a CPU busca. Sem MMIO, disco e LCD exigiriam instrução nova. Sem stall, a CPU e o DMA escreveriam juntos.

**(b) Estratégia em uso.** Harvard com porta B de DMA, mais MMIO no topo do mapa. O compilador transforma `loadHD`, `loadROM`, `storeHD`, `lcdshow`, `lcdack` e `lcdsel` em `SW`/`LW`. O alvo `os-user` recusa essas chamadas, então o programa de usuário não emite esse protocolo.

```verilog
/* processador/hd_sim.v */
assign cpu_freeze = (state != STATE_IDLE);
assign cpu_stall  = (cpu_freeze && !retire) || accept;
```

```verilog
/* processador/inst_mem_rw.v — porta A busca, porta B recebe o setor */
assign rdata_a = mem[addr_a];
always @(posedge clk) begin
    if (we_b)
        mem[addr_b] <= wdata_b;
end
```

```c
/* compilador/asmgen.c — emitHdTransfer: setor, base, comando, espera busy */
fprintf(o, "    sw   %s,%d($zero)\n", sectorReg, HD_SECTOR); /* 4093 */
fprintf(o, "    sw   %s,%d($zero)\n", addrReg, HD_ADDR);     /* 4094 */
fprintf(o, "    sw   %s,%d($zero)\n", cmdReg, HD_CMD);       /* 4092 */
```

`HD_CMD` é 4092, `HD_SECTOR` 4093, `HD_ADDR` 4094, `HD_STATUS` 4095. Comando 1, 2 ou 3 conforme `loadHD`, `loadROM` ou `storeHD`.

---

### Slide 6 — Caminho da opção 1

**Selo.** Implementado. Teste integrado: `processador/tb_menu.v`, que carrega a imagem de reset.

**Contexto.** O menu mostra boas-vindas e três opções no LCD. A opção 1 pede o programa, acha o setor na tabela e faz três passos: `loadHD(36, 1536)` traz a janela de dados do PID 0; `loadROM(cat_sector[idx], 3072)` traz o executável para a folha; `lcdshow(3, id, 0)` marca RUN; `runat(3072)` entra no programa. Se o HD não devolve done, a tela é ERR. A opção 2 deixa escolher quantidade e programas e em seguida mostra ERR, porque a preempção não existe. A opção 3 avisa que arquivos são a Fase 3. Esse fluxo é o gerenciador de arquivos só na leitura da imagem pronta, o de memória na troca da folha e da janela, e o de E/S no LCD. Não é multitarefa.

**(a) Adaptação.** O processador precisava aceitar escrita na IMEM a partir de 3072 e um desvio para esse endereço com volta marcada.

**(b) Estratégia em uso.** Carga explícita de um setor de código e um de dados, depois desvio. Sem preempção no meio.

```c
/* so/src/so.cms — menu, opção 1 */
st = loadHD(36, 1536);
if (st == 0) {
    st = loadROM(cat_sector[idx], 3072);
    if (st == 0) {
        lcdshow(3, id, 0);
        runat(3072);
    }
}
```

O encoder soma 3072 a cada `J` e `JAL` do alvo `os-user`, porque o salto é absoluto e o programa foi compilado como se começasse em zero. `BEQ` e `BNE` são relativos a `PC + 1` e não recebem essa base.

```c
/* compilador/encoder.c — applyUserBase */
*address += 3072;
```

---

### Slide 7 — Pilhas e frames

**Selo.** Implementado no compilador e no banco. Não é a pilha de interrupção.

**Contexto.** A pilha cresce para baixo com `addi $sp,$sp,-1`. Cada função abre um frame: guarda `$ra`, guarda `$fp`, faz `$fp = $sp` e reserva os locais. `0($fp)` é o `$fp` anterior, `1($fp)` é o `$ra`, parâmetros ficam em offsets positivos e locais em offsets negativos. O epílogo desfaz nessa ordem e termina em `jr $ra`. `main` não faz epílogo: termina em `hlt`. Sem esse frame, uma chamada recursiva (o `gcd` do setor 24 usa `JAL`) perderia o endereço de retorno e os locais. Isso é convenção de compilador, já na ISA atual. A pilha de contexto da interrupção, no mailbox, é outra estrutura e ainda não é preenchida pelo supervisor.

**(a) Adaptação.** O hardware já tinha `$sp` (29), `$fp` (30) e `$ra` (31). O que faltava era o prólogo e o epílogo estáveis, com `$fp` fixo durante a chamada. O reset do banco põe `$sp` em 1023.

**(b) Estratégia em uso.** Frame clássico emitido por `emitPrologue` / `emitEpilogue`. Argumentos empilhados pelo chamador antes do `jal`.

```c
/* compilador/asmgen.c */
fprintf(o, "    addi $sp,$sp,-1\n");
fprintf(o, "    sw   $ra,0($sp)\n");
fprintf(o, "    addi $sp,$sp,-1\n");
fprintf(o, "    sw   $fp,0($sp)\n");
fprintf(o, "    add  $fp,$sp,$zero\n");
```

```verilog
/* processador/regfile64.v */
rf[29] <= 32'd1023;  // $sp no reset
```

Limite para constar no slide: nada salva `$t0`–`$t9` em volta de `jal`. `return n * fat(n - 1)` leria o temporário sobrescrito. Os dez programas atuais e o `so.cms` não têm temporário vivo através de chamada. Corrigir isso é pré-requisito da Fase 2, não uma pilha já pronta para preempção.

---

### Slide 8 — Duas pilhas e a janela de dados

**Selo.** Implementado para a execução de um programa. A gravação da janela no setor do PID, a cada troca, é a estratégia da Fase 2 e o `storeHD` já existe no compilador; o menu da opção 1 só faz `loadHD`.

**Contexto.** Kernel e programa não compartilham pilha. O prólogo do kernel executa `addi $sp,$zero,1015` (alvo padrão; o reset tinha deixado 1023). O prólogo `os-user` executa `addi $gp,$zero,1536` e `addi $sp,$zero,1791`. Globais do programa ficam em `$gp + offset`, dentro de 1536–1791. A pilha desse programa desce a partir de 1791, na mesma janela. Na opção 1 a janela carregada é sempre o setor 36, o do PID 0. No desenho de dez processos, o setor de dados é `36 + PID`: duas instâncias do mesmo executável compartilham o setor de código e têm janelas diferentes. O código cabe em um setor; o maior binário atual é o `sort`, 162 palavras.

**(a) Adaptação.** Um único `$sp` de reset, no topo da RAM inteira, invadiria o mailbox e o MMIO. O programa precisava de base de globais diferente da do kernel.

**(b) Estratégia em uso.** Duas bases fixas, escolhidas no prólogo conforme o alvo. Sobreposição: um só par de janelas na FPGA; o HD guarda as outras.

```c
/* compilador/asmgen.c */
#define STACK_TOP 1015
#define USER_GP   1536
#define USER_SP   1791
if (targetOsUser) {
    fprintf(o, "    addi $gp,$zero,%d\n", USER_GP);
    fprintf(o, "    addi $sp,$zero,%d\n", USER_SP);
} else {
    fprintf(o, "    addi $sp,$zero,%d\n", STACK_TOP);
}
```

---

### Slide 9 — Volta ao kernel depois do programa

**Selo.** Implementado. Não chamar isso de troca de contexto preemptiva nem de interrupção. Teste isolado: `tb_retorno`. Teste no menu: `tb_menu` (área do triângulo, dois `IN`, `OUT` 12, volta com `$gp` 0).

**Contexto.** `runat` não é `jal`. Um `jal` gravaria `$ra` e o prólogo em C estragaria os registradores antes de salvar qualquer coisa. O compilador emite, em linha reta, quinze `SW` no mailbox e um `SW` do endereço em 4088. O hardware só aceita esse `SW` se o destino está entre 3072 e 3839 e o HD não está congelado. Aí grava `PC + 1` em `kret` e também na RAM 1042, liga `armed` e põe o PC no endereço escrito (a folha). Quando a instrução é `HLT` e `armed` está ligado, o próximo PC volta a ser `kret`, `epc` recebe o PC do `HLT`, `cause` recebe 2 e `armed` cai. Os quinze `LW` que o compilador colocou depois do `SW` são exatamente o `PC + 1`, então o kernel recupera `$v0`, `$t0`–`$t9`, `$gp`, `$sp`, `$fp` e `$ra`. `HLT` sem arma continua congelando o PC e acendendo LEDR[16]. Leitura de 4088 devolve `epc`. Escrita em 4089 é ignorada: a causa 2 fica até o reset.

**(a) Adaptação.** `HLT` tinha um único comportamento (parar). Foi preciso um disparo pela escrita em 4088 e um desvio condicional no mux do PC.

**(b) Estratégia em uso.** Chamada controlada de uma folha, com retorno no término. O processo não é interrompido no meio. O quantum não entra.

```c
/* compilador/asmgen.c — emitRunat */
static const char *saved[] = {
    "$v0",
    "$t0", "$t1", "$t2", "$t3", "$t4",
    "$t5", "$t6", "$t7", "$t8", "$t9",
    "$gp", "$sp", "$fp", "$ra"
};
for (i = 0; i < 15; i++)
    fprintf(o, "    sw   %s,%d($zero)\n", saved[i], KCTX_V0 + i); /* 1043 */
fprintf(o, "    sw   %s,%d($zero)\n", addrReg, PC_LOAD);          /* 4088 */
```

```verilog
/* processador/Processador_GUI_MIPS.v */
wire pc_load_we = memWrite && (alu_y == 32'd4088) && !hd_freeze &&
                  !load_pending && pc_load_leaf;
/* pc_load_leaf: destino entre 3072 e 3839 */
kret  <= pc_plus4;
armed <= 1'b1;
/* no HLT armado: */
cause_reg <= 32'd2;
wire [31:0] pc_next = armed_return ? kret :
                      (halt | stall_io | hd_stall) ? pc :
                      pc_load_we ? rf_b : /* ... salto normal ... */ pc_plus4;
```

Durante o `SW` em 4088 a porta A da RAM é forçada ao endereço 1042 para gravar o mesmo `PC + 1`. Por isso o mailbox e o `kret` batem no `tb_retorno`.

---

### Slide 10 — Contexto salvo hoje e contexto combinado

**Selo.** Parcial.

**Contexto.** O contrato da troca guarda 18 palavras por processo, nesta ordem: PC, `$v0`, `$t0`–`$t9`, `$gp`, `$sp`, `$fp`, `$ra`, `$hi`, `$lo`. `$zero` fica de fora porque a leitura é 0. `$hi` e `$lo` importam porque `MULT` e `DIV` deixam o resultado neles (`area_triangulo`, `fatorial`, `gcd`, `media` e outros usam essas instruções). Hoje o hardware grava só o PC de retorno em 1042, e o `runat` grava 15 registradores em 1043–1057. `$hi` e `$lo` não entram. 1024–1041, o contexto de usuário, não é escrito por esse caminho. No `so.cms`, `save_context` e `restore_context` estão vazias; `context_switch` as chama e não é alcançada pelo `menu`. O array `ctx[64]` é 4 × 16, não 10 × 18. `init_procs` zera quatro posições e é o que o `main` realmente chama.

**(a) Adaptação já feita.** Mailbox com espaço de contexto e o salvamento dos 15 registradores mais o PC de retorno, o bastante para voltar ao kernel depois de um programa.

**(b) Estratégia da Fase 2.** Dez PCBs. O PID é o índice. Cada um guarda estado, ID do programa, setor do executável e as 18 palavras. As bases 3072 e 1536 são únicas e não vão no PCB. O supervisor em Assembly, residente em 3840–4095, salva e restaura; o kernel só copia do mailbox para o PCB e decide o próximo PID. O supervisor não escolhe processo, não mexe em arquivo e não atende `IN`/`OUT`.

```c
/* so/src/so.cms — esqueleto, fora do menu */
void save_context(int pid)
{
    /* TODO Fase 2 */
}
void restore_context(int pid)
{
    /* TODO Fase 2 */
}
```

Não projetar essas funções como se já salvassem registrador. O C- não lê `$t0` nem `$hi`. Quem salva contexto no desenho final é o Assembly do supervisor, que ainda não foi escrito.

---

### Slide 11 — Interrupções e temporizador

**Selo.** Planejado. Não existe `interrupt_timer.v`. Busca no repositório não acha o módulo.

**Contexto.** O requisito é um contador de quantum que, depois de X instruções de usuário, desvia o PC para o SO, e que não dispara enquanto o próprio SO executa. A decisão fixa X em 50 instruções concluídas de modo usuário. Contar instrução de kernel cobraria do processo o tempo do próprio salvamento e poderia cortar a rotina no meio. O timer fica parado também durante transferência de setor e durante `IN`/`OUT`. Com um único processo executável, o timer é desligado, para não trocar um processo com ele mesmo. Causas previstas, para o kernel distinguir o caso: timer, `HLT`, `IN`, `OUT` e cancelamento por KEY[0]. A única causa que o hardware produz hoje é a 2, do `HLT` armado, no endereço 4089. O registrador `ctrl` em 4090 foi reservado para modo, habilitar o timer, o comando `DISPATCH` e o reconhecimento da causa. A escrita nesse endereço hoje é descartada e a leitura devolve 0.

**(a) Adaptação ainda necessária.** Um contador no núcleo, um bit de modo usuário/privilegiado, e o decode de 4090. Sem o modo, o timer não sabe o que é “instrução do SO”.

**(b) Estratégia.** Quantum fixo de 50. Trap com prioridade, em modo usuário: KEY[0], depois `HLT`, depois `IN`/`OUT`, depois timer. Em modo privilegiado o timer não conta e `IN`/`OUT` acessam o periférico direto, sem trap. `IN`/`OUT` de usuário passam a ser a syscall: mesma opcode, comportamento conforme o modo. O saldo restante do quantum fica na palavra 1068 do mailbox; na volta de uma syscall o mesmo PID continua com esse saldo, em vez de ganhar 50 de novo.

Não desenhar flanco, IRQ nem vetor de interrupção: nada disso foi escolhido além do que está neste parágrafo.

---

### Slide 12 — Troca preemptiva

**Selo.** Planejado. A política circular já está escrita em `next_process` para 4 posições e estado `1` = pronto. O menu não a chama. A opção 2 termina em `show_error`.

**Contexto.** Escalonar é escolher o PID. Trocar contexto é salvar o estado de um e restaurar o do outro. Preempção é tirar a CPU antes do `HLT`, pelo timer. A Fase 1 só tem a volta cooperativa do slide 9. A Fase 2 amarra as três coisas assim: o hardware entra em modo privilegiado e salta para o supervisor; o supervisor salva as 18 palavras no mailbox e restaura o contexto do kernel; o kernel grava isso no PCB, marca o estado e chama a busca circular; o kernel preenche contexto, próximo PID, setor de código, setor de dados (`36 + PID`) e saldo do quantum; escreve `DISPATCH` em `ctrl`; o supervisor grava a janela 1536–1791 no HD, carrega a folha em 3072 e a janela nova, restaura registradores, volta a modo usuário e solta o PC. O kernel decide quem. O supervisor executa o como, porque uma interrupção pode cair entre duas instruções quaisquer e o prólogo em C- usaria os registradores que ainda precisam ser salvos.

**(a) Adaptação ainda necessária.** Supervisor na IMEM 3840–4095, hoje zerada. Caminho de escrita privilegiada em `$hi` e `$lo`. `ctrl` com pulso de `DISPATCH`.

**(b) Estratégia.** Round-robin sobre no máximo 10 PIDs. Estado livre, pronto e executando; `HLT` libera a entrada. PID novo é o primeiro slot livre. A busca começa no PID seguinte ao atual.

```c
/* so/src/so.cms — a política, ainda com 4 e sem ligação com o menu */
candidate = modulo(current_pid + i, 4);
if (proc_state[candidate] == 1) return candidate;
```

No slide, o `modulo(..., 4)` fica como o código atual; a estratégia da Fase 2 usa 10. `context_switch` fica de fora: ela marca o processo corrente como pronto mesmo se ele já tiver terminado, e as funções de salvar e restaurar não fazem nada.

---

### Slide 13 — Fecho

**Contexto.** Coluna Implementado: boot pelo `so.txt` sem BIOS; HD de 64 setores com DMA e stall; LCD por `display_ctx`; um programa carregado na folha, executado e devolvido ao menu por `pc_load` e `HLT` armado; pilha e frame no compilador, com bases separadas para kernel e usuário. Coluna Fase 2: timer de 50 instruções de usuário, modo privilegiado, supervisor, contexto de 18 palavras com `$hi` e `$lo`, round-robin ligado ao menu e leitura do setor 0. A Fase 1 está validada em simulação. A síntese do mapa de 4096 na placa fica fora deste slide.

**No slide.** As duas colunas acima. Sem mecanismo novo.
