# Instruções de slides — adaptações de hardware para o SO

Roteiro do sistema atual. O kernel despacha até dez processos, com trap na palavra 3, quantum de 50 e round-robin. A fase 2 está no Verilog e em `so/src/so.cms`. A opção 3 do catálogo grava o setor 0. A referência do que executa está no README e em `docs/CONTEXT.md`.

Os mecanismos marcados como implementados estão no código e passam em simulação. A execução na placa não foi feita. Em `processador/output_files/` há só `Processador_GUI_MIPS.sof` (2 dez 2026, 19:19:03, 3541771 bytes) e não há `.rpt`. Não afirmar que o fit inferiu M9K.

Instruções para construir os slides. Cada bloco abaixo define um slide: o que entra nele, o contexto que o texto precisa carregar, a adaptação e a estratégia. Trecho de código só entra se estiver neste roteiro, copiado do comportamento atual. Não completar lacuna com mecanismo que o código não tem.

Assunto dos slides, e só esse:

1. Boot, HD emulado e comunicação entre os componentes.
2. Interrupções, temporizadores, pilhas e troca de contexto.

Os quatro gerenciadores (processos, memória, E/S, arquivos) entram como o motivo de cada adaptação, no slide em que ela aparece. Não criar slide de paginação. O catálogo cabe só no fecho, em três linhas, sem virar manual de CRUD.

## 1. Regras de construção

Um mecanismo por slide. No corpo do slide: mapa, tabela curta ou trecho de código deste roteiro. A nota de contexto é a fonte do texto; ela não vai inteira para o slide. O título nomeia o mecanismo. O selo fica visível.

O primeiro slide junta o pedido e o que o código executa em simulação. O último separa isso da placa.

Dois selos:

- **Implementado** — o mecanismo está no código e na simulação.
- A execução na placa não foi feita. Esse aviso fica no primeiro slide e no fecho. Não rebaixa um mecanismo que já está no Verilog e no kernel.

Texto no presente para o que está implementado. A placa entra como “a execução na FPGA não foi feita”.

Ainda é falso, e não entra no slide:

- que existe BIOS, autoteste ou carga do kernel a partir do HD no reset;
- que o relatório do Quartus mostrou M9K, ou que a placa já rodou este mapa;
- que a placa cria um binário de programa.

## 2. Sequência

| # | Slide | Selo | Gerenciador que essa adaptação serve |
|---|--------|------|--------------------------------------|
| 1 | O que foi pedido e o que o código executa | Implementado | visão |
| 2 | Mapa que todas as adaptações compartilham | Implementado | memória |
| 3 | Boot sem BIOS | Implementado | todos |
| 4 | HD setorizado, não uma segunda RAM | Implementado | arquivos e memória |
| 5 | Comunicação: MMIO, duas portas e DMA | Implementado | E/S e memória |
| 6 | Caminho de um programa até o `dispatch` | Implementado | arquivos, memória, E/S |
| 7 | Pilha e frame, já no compilador | Implementado | processos e memória |
| 8 | Duas pilhas e a janela do programa | Implementado | memória e processos |
| 9 | Trap na palavra 3 e `dispatch` | Implementado | processos e E/S |
| 10 | Contexto de 18 palavras e dez PCBs | Implementado | processos |
| 11 | Interrupção, timer e `ctrl` | Implementado | processos |
| 12 | Troca preemptiva e a janela no HD | Implementado | processos e memória |
| 13 | Fecho: simulação, placa e o setor 0 | — | fecho |

---

### Slide 1 — O que foi pedido e o que o código executa

**Selo.** Implementado na simulação. A placa não foi executada.

**Contexto.** O processador é um MIPS-Lite de ciclo único, Harvard, na DE2-115. O kernel também é C- (`so/src/so.cms`), compilado pelo compilador do projeto. A memória de instrução é gravável, o disco é setorizado e, em modo usuário, `HLT`, `IN`, `OUT` e o fim do quantum levam o PC à palavra 3. O menu dispara uma rodada de até dez processos. Isso está no Verilog e no kernel e é exercitado em simulação. A FPGA não foi executada com este mapa.

**No slide.** Três linhas: plataforma antes (ROM + `HLT` que congela em privilegiado) → plataforma no código (IMEM gravável, HD, trap na palavra 3, timer, dez PCBs) → fora deste roteiro (execução na placa; `.sof` de 2 dez 2026 sem `.rpt`).

**(a) Adaptação.** ROM de instrução somente leitura não recebe programa em tempo de execução. `HLT` que só congela o PC não devolve o controle ao kernel quando o programa está em modo usuário.

**(b) Estratégia em uso.** Imagem de reset `processador/so.txt`, 4096 palavras. O kernel compilado ocupa 0–3016 (3017 palavras). 3017–3070 são NOP, a palavra 3071 é `J 3071` e 3072–4095 ficam em zero. O programa escolhido entra na folha 3072. `dispatch()` desce para modo usuário; a trap devolve o PC à palavra 3.

---

### Slide 2 — Mapa que todas as adaptações compartilham

**Selo.** Implementado.

**Contexto.** IMEM e RAM têm 4096 palavras de 32 bits. O endereço é de palavra: o PC soma 1, não 4. Código e dados não dividem o mesmo array. O kernel fica residente para uma trap não precisar buscá-lo de novo. A folha 3072–3839 é a única região de código substituída. 3840–4095 fica em zero: não há supervisor separado, e a rotina de trap está no início do kernel. Na RAM, 0–1023 é do kernel, 1024–1279 é o mailbox, 1280–1535 é o buffer de um setor, 1536–2303 é a janela de dados, 2304–4087 está reservado e 4088–4095 é MMIO.

**No slide.** O diagrama abaixo, sem tabela de registradores.

```text
IMEM 0–3016 kernel | 3017–3070 NOP | 3071 J 3071
     3072–3839 folha | 3840–4095 zero
RAM  0–1023 kernel | 1024–1279 mailbox | 1280–1535 buffer
     1536–2303 janela | 4088–4095 MMIO
HD   64 setores × 256 palavras
```

**(a) Adaptação.** O núcleo antigo não tinha três regiões co-residentes nem faixa de periférico no topo do mapa.

**(b) Estratégia em uso.** Particionamento fixo. Todo programa enxerga `$gp = 1536`, `$sp` inicial 2303 e código em 3072. Cópias inativas ficam no HD. Não há MMU nem paginação.

---

### Slide 3 — Boot sem BIOS

**Selo.** Implementado, pela ausência deliberada de BIOS.

**Contexto.** O requisito original pedia BIOS: autoteste, achar o disco e copiar o SO para a memória. Em 21/09/2026 isso foi descartado por priorização. A configuração da FPGA grava `so.txt` na IMEM. O reset põe o PC em 0 e o prólogo do kernel começa. `main` zera a tabela de processos e chama `load_catalog`. Se o setor 0 não passa na assinatura, na versão ou nas capacidades, `show_error` e o `main` retorna sem entrar no menu. KEY[0] zera PC, banco e CSRs; não relê IMEM, RAM nem HD.

**(a) Adaptação.** Não houve módulo de BIOS. Houve imagem de reset no lugar do carregador.

**(b) Estratégia em uso.** SO residente a partir do endereço 0. A carga de programa é por demanda, dentro da rodada, não no boot.

```c
/* so/src/so.cms */
void main(void)
{
    int st;

    init_procs();
    st = load_catalog();
    if (st != 0) {
        show_error();
        return;
    }
    menu();
}
```

```verilog
/* processador/inst_mem_rw.v — a IMEM nasce com so.txt e lê na borda */
initial begin
    for (i = 0; i < (1<<ADDR_W); i = i + 1)
        mem[i] = {DATA_W{1'b0}};
    $readmemb(FILENAME, mem);
end

always @(posedge clk)
    rdata_a <= mem[addr_a];
```

`FILENAME` padrão é `so.txt`. A palavra 3071 da imagem de 4096 palavras é `J 3071`. 3072–4095 ficam em zero até a carga de um programa.

---

### Slide 4 — HD setorizado, não uma segunda RAM

**Selo.** Implementado. Módulo `processador/hd_sim.v`, integrado no top-level.

**Contexto.** O gerenciador de arquivos e o swapping precisam de persistência com geometria de disco. O módulo declara 8 trilhas, 8 setores por trilha, 256 palavras por setor: 64 setores, 16.384 palavras. O software só vê o LBA, de 0 a 63. O endereço interno é `LBA * 256 + deslocamento`. Cada comando move o setor inteiro. Estado em `hd_status`: 0 idle, 1 busy, 2 done, 3 erro. A imagem `hd_image.txt` entra por `$readmemb`. O setor 0 é o diretório. Os executáveis ocupam os LBAs 1–30, primeiro LBA `1 + 3×posição`. As janelas dos PIDs 0–9 ocupam 31–60, primeiro LBA `31 + 3×PID`. Os setores 61–63 são a janela limpa, sempre zero. O kernel que executa é o de `so.txt`, não uma carga do disco. Não existe comando IMEM→HD. O fonte declara `ramstyle = "M9K"` e lê o `storage` na borda. Sem `.rpt`, o slide não diz que a síntese inferiu M9K.

**(a) Adaptação.** A plataforma não tinha disco. A RAM não serve: não tem setor, não é a imagem `hd_image.txt` e não distingue comando, ocupado e erro.

**(b) Estratégia em uso.** Quatro registradores MMIO, sem opcode novo na ISA.

| Endereço | Nome | Valores |
|----------|------|---------|
| 4092 | `hd_cmd` | 1 HD→RAM, 2 HD→IMEM, 3 RAM→HD |
| 4093 | `hd_sector` | LBA 0–63 |
| 4094 | `hd_addr` | base na RAM ou na IMEM |
| 4095 | `hd_status` | 0 idle, 1 busy, 2 done, 3 erro |

O kernel, numa alteração aceita do catálogo, lê o setor 0 para 1280, muda só as palavras da operação, grava com `storeHD(0, 1280)` e só então republica os vetores. A placa não cria binário nem copia setores de código.

---

### Slide 5 — Comunicação entre CPU, memórias, HD e LCD

**Selo.** Implementado.

**Contexto.** “Sistema de comunicação” aqui é o contrato por onde os componentes se enxergam. A CPU busca instrução na porta A da IMEM e faz `LW`/`SW` na porta A da RAM, só até 4087. As duas memórias e o HD leem na borda do clock, com `ramstyle = "M9K"` declarado em `inst_mem_rw.v`, `data_ram.v` e `hd_sim.v`. O HD usa a porta B e copia 256 palavras sem 256 pares de `LW`/`SW`. Enquanto a transferência não está idle, `cpu_freeze` corta a escrita da CPU e `cpu_stall` segura o PC; no ciclo da última palavra o PC avança uma vez. O top-level desvia 4088–4095 para periférico: 4088 `pc_load`, 4089 `cause`, 4090 `ctrl`, 4091 LCD, 4092–4095 HD. A escrita privilegiada em 4090 liga o timer no bit 0 e recarrega o saldo em 50 no bit 1. A leitura de 4090 devolve 0. Em modo usuário, `LW`/`SW` fora de 1536–2303 não alcançam o MMIO: a escrita é descartada e a leitura devolve 0. O LCD não recebe string. O kernel grava modo, ID e PID em 4091. Em modo usuário, `IN` e `OUT` não tocam o periférico: viram trap.

**(a) Adaptação.** Uma memória de uma porta só não deixa o disco escrever instrução enquanto a CPU busca. Sem MMIO, disco e LCD exigiriam instrução nova. Sem stall, a CPU e o DMA escreveriam juntos.

**(b) Estratégia em uso.** Harvard com porta B de DMA, leitura síncrona e MMIO no topo do mapa. O compilador transforma `loadHD`, `loadROM`, `storeHD`, `lcdshow`, `lcdack` e `lcdsel` em `SW`/`LW`. O alvo `os-user` recusa essas chamadas.

```verilog
/* processador/hd_sim.v */
assign cpu_freeze = (state != STATE_IDLE);
assign cpu_stall  = (cpu_freeze && !retire) || accept;
```

```verilog
/* processador/data_ram.v — leitura síncrona da porta A */
always @(posedge clk) begin
    if (we_a)
        mem[addr_a] <= wdata_a;
    rdata_a <= mem[addr_a];
end
```

`HD_CMD` é 4092, `HD_SECTOR` 4093, `HD_ADDR` 4094, `HD_STATUS` 4095. Comando 1, 2 ou 3 conforme `loadHD`, `loadROM` ou `storeHD`. O HD só aceita base de IMEM entre 3072 e 3584, então um setor não alcança o kernel.

---

### Slide 6 — Caminho de um programa até o `dispatch`

**Selo.** Implementado. O `tb_menu` carrega a imagem de reset.

**Contexto.** O menu mostra boas-vindas e três opções. A opção 1 é a rodada com N = 1. A opção 2 guarda os IDs e chama `find_program` em todos antes de criar qualquer PCB; um ID ausente mostra ERR e não cria nada. ID repetido é permitido. No sucesso, `begin_round` cria os PIDs e `switch_to` troca a folha quando o PID difere do ocupante. O primeiro despacho daquele PID carrega a janela dos setores 61–63. O LBA de código publicado por `load_catalog` é `1 + 3×posição`. A opção 3 grava o setor 0; o detalhe fica no fecho. Se o HD falha na troca, a rodada aborta, a tela é ERR e o menu volta.

**(a) Adaptação.** O processador precisava aceitar escrita na IMEM a partir de 3072 e um desvio para a folha que voltasse por trap.

**(b) Estratégia em uso.** Carga de três setores de código e três de dados, depois `dispatch()`. Com um processo só, o kernel escreve `ctrl` 2 e o timer fica desligado.

```c
/* so/src/so.cms — load_catalog */
cat_sector[pos] = 1 + (3 * pos);
```

```c
/* so/src/so.cms — load_code */
st = loadROM(sector, 3072);
st = loadROM(sector + 1, 3328);
st = loadROM(sector + 2, 3584);
```

O encoder soma 3072 a cada `J` e `JAL` do alvo `os-user`, porque o salto é absoluto e o programa foi compilado como se começasse em zero. `BEQ` e `BNE` são relativos a `PC + 1` e não recebem essa base.

---

### Slide 7 — Pilhas e frames

**Selo.** Implementado no compilador e no banco. Esta é a pilha de chamada, distinta do mailbox da trap.

**Contexto.** A pilha cresce para baixo. Cada função abre um frame: guarda `$ra`, guarda `$fp`, faz `$fp = $sp` e reserva os locais. `0($fp)` é o `$fp` anterior e `1($fp)` é o `$ra`. Parâmetros ficam em offsets positivos e locais em offsets negativos. O epílogo restaura `$sp`, `$fp` e `$ra` e termina em `jr $ra`. Sem esse frame, uma chamada recursiva perderia o retorno e os locais. O reset do banco põe `$sp` em 1023; o prólogo do kernel corrige para 1015. Temporários `$t` ainda vivos depois de um `jal` vão para slots do frame e voltam em seguida.

**(a) Adaptação.** O hardware já tinha `$sp` (29), `$fp` (30) e `$ra` (31). O que o compilador acrescenta é o prólogo e o epílogo estáveis.

**(b) Estratégia em uso.** Frame emitido por `emitPrologue` / `emitEpilogue`. Argumentos empilhados pelo chamador antes do `jal`.

```c
/* compilador/asmgen.c — emitPrologue */
fprintf(o, "    addi $sp,$sp,-1\n");
fprintf(o, "    sw   $ra,0($sp)\n");
fprintf(o, "    addi $sp,$sp,-1\n");
fprintf(o, "    sw   $fp,0($sp)\n");
fprintf(o, "    add  $fp,$sp,$zero\n");
```

---

### Slide 8 — Duas pilhas e a janela de dados

**Selo.** Implementado. A gravação da janela no trio do PID acontece em `switch_to`, quando o PID que entra difere do ocupante da folha.

**Contexto.** Kernel e programa não compartilham pilha. O prólogo do kernel executa `addi $sp,$zero,1015`. O prólogo `os-user` executa `addi $gp,$zero,1536` e `addi $sp,$zero,2303`. Globais do programa ficam em `$gp + offset`, dentro de 1536–2303. A pilha desse programa desce a partir de 2303, na mesma janela. `load_window` e `store_window` movem três setores, nas bases 1536, 1792 e 2048. O primeiro LBA é `31 + 3×PID`. Duas instâncias do mesmo executável compartilham o trio de código e têm janelas diferentes. No primeiro despacho o PID recebe os setores 61–63, sempre zerados.

**(a) Adaptação.** Um único `$sp` de reset, no topo da RAM do kernel, não serve de pilha para o programa. O programa precisava de base de globais diferente da do kernel.

**(b) Estratégia em uso.** Duas bases fixas, escolhidas no prólogo conforme o alvo. Uma só janela na FPGA; o HD guarda as outras.

```c
/* compilador/asmgen.c */
#define STACK_TOP 1015
#define USER_GP   1536
#define USER_SP   2303
```

```c
/* so/src/so.cms — três setores cobrem 1536–2303 */
st = loadHD(sector, 1536);
st = loadHD(sector + 1, 1792);
st = loadHD(sector + 2, 2048);
```

---

### Slide 9 — Trap na palavra 3 e `dispatch`

**Selo.** Implementado. Testes de mecanismo e de menu: `tb_trap` e `tb_menu`.

**Contexto.** O reset entra em modo privilegiado. Em modo usuário, `HLT` (causa 2), `IN` (3), `OUT` (4) e o fim da 50ª instrução concluída (5) gravam a causa em 4089 e o PC de retomada em `epc` (lido em 4088): o próprio PC no `HLT`, PC + 1 no `IN` e no `OUT`, o próximo PC no timer. O hardware sobe para privilegiado e põe o PC em 3. `IN` e `OUT` de usuário não esperam KEY[1] e não tocam o periférico. Em privilegiado, os mesmos opcodes acessam switches e sete segmentos, e o `HLT` congela o PC e acende LEDR[16]. O `SW` privilegiado em 4088, com destino em 3072–3839 e o HD descongelado, põe o PC nesse valor e desce para usuário na mesma borda. Fora da folha a escrita é ignorada.

**(a) Adaptação.** `HLT`, `IN` e `OUT` tinham um único comportamento. Foi preciso um bit de modo e um desvio fixo para a palavra 3.

**(b) Estratégia em uso.** O compilador emite `_trap` e `_resume` logo depois de `j main` quando o programa chama `dispatch()`. O NOP de tamanho fica na palavra 0, o `addi $sp` na 1 e o `j main` na 2, então `_trap` começa na palavra 3. `$1` é o único rascunho. A rotina não usa `MULT` nem `DIV`.

```c
/* compilador/asmgen.c — emitTrapRoutine */
fprintf(o, "_trap:\n");
fprintf(o, "    sw   %s,%d($zero)\n", ctxRegs[i], UCTX_V0 + i);
fprintf(o, "    lw   $1,%d($zero)\n", PC_LOAD);
fprintf(o, "    sw   $1,%d($zero)\n", UCTX_PC);
fprintf(o, "    lw   $1,%d($zero)\n", KRET);
fprintf(o, "    jr   $1\n");
fprintf(o, "_resume:\n");
fprintf(o, "    sw   $ra,%d($zero)\n", KRET);
fprintf(o, "    sw   $1,%d($zero)\n", PC_LOAD);
fprintf(o, "    hlt\n");
```

`UCTX_PC` é 1024, `UCTX_V0` é 1025, `KRET` é 1042 e `PC_LOAD` é 4088. O `sw` do `_trap` e o `lw` do `_resume` repetem os 17 registradores. `emitDispatch` grava esses 17 em `KCTX_V0` (1043), faz `jal _resume` e os recupera com `lw`.

O kernel, depois da volta, lê a causa em 4089. Causa 3 grava `input()` em `pctx[pid × 18 + 1]`. Causa 4 faz `output()` dessa posição. As duas retomam o mesmo PID sem disco. Causa 2 libera o PID e marca a folha vazia. Causa 5 deixa o PID pronto e a busca segue.

---

### Slide 10 — Contexto de 18 palavras e dez PCBs

**Selo.** Implementado.

**Contexto.** Cada PCB guarda estado (livre ou pronto), trio de código, se aquele PID já rodou e 18 palavras: PC, `$v0`, `$t0`–`$t9`, `$gp`, `$sp`, `$fp`, `$ra`, `$hi`, `$lo`. O PID é o índice, de 0 a 9. `$zero` fica de fora. `$hi` e `$lo` importam porque `MULT` e `DIV` deixam o resultado neles. `_trap` grava o processo em 1024–1041. `dispatch()` grava o kernel em 1043–1059 antes do `jal _resume` e restaura esses 17 na volta. O endereço de volta do kernel fica em 1042. `init_procs` zera as dez posições, põe `leaf_pid` em 15 (folha vazia) e `cur_pid` em 9, porque KEY[0] não limpa a RAM. As bases 3072 e 1536 são únicas e não vão no PCB.

**(a) Adaptação.** Voltar só com o PC deixaria variáveis, frame e o resultado de `MULT`/`DIV` do processo para trás. O mailbox separa o contexto do processo do contexto do kernel, que a trap também sobrescreve.

**(b) Estratégia em uso.** Dez posições em arrays paralelos. Antes de reutilizar o mailbox, `run_round` copia 1024–1041 para `pctx` do PID. Quem escolhe o próximo PID é o C- do kernel. A rotina de trap só salva e restaura registradores.

---

### Slide 11 — Interrupções e temporizador

**Selo.** Implementado no top-level. Não há módulo `interrupt_timer` separado: o contador está em `Processador_GUI_MIPS.v`.

**Contexto.** O requisito é um contador de quantum que, depois de 50 instruções concluídas de usuário, desvia o PC para o SO, e que não dispara enquanto o próprio SO executa. O timer conta `user_commit` só com `user_mode` ligado e o HD fora de freeze e stall. Kernel, rotina de trap e transferência de setor não decrementam o saldo. `HLT`, `IN` e `OUT` não contam como concluídas, então duas causas não chegam no mesmo ciclo. A causa 1 fica reservada. KEY[0] é o reset da placa, não uma causa de trap.

**(a) Adaptação.** Um contador no núcleo, o bit de modo e o decode de 4090. Sem o modo, o timer não distingue instrução de usuário e instrução do kernel.

**(b) Estratégia em uso.** Quantum fixo de 50. A escrita privilegiada em `ctrl` (4090) copia o bit 0 para o habilita do timer e, se o bit 1 está ligado, recarrega o saldo em 50. A leitura devolve 0. Com mais de um processo pronto, `switch_to` escreve 3 (liga e recarrega). Com um só, escreve 2 (recarrega e deixa o timer desligado). Com a fila vazia, `run_round` escreve 0. A volta de `IN`/`OUT` é o mesmo PID: `switch_to` retorna sem escrever `ctrl`, e o saldo permanece.

```verilog
/* processador/Processador_GUI_MIPS.v */
localparam [31:0] TRAP_VEC = 32'd3;
localparam [5:0]  QUANTUM  = 6'd50;
wire ctrl_write = memWrite && priv && (alu_y == 32'd4090) &&
                  !hd_freeze && !load_pending;
if (ctrl_write) begin
    timer_en <= rf_b[0];
    if (rf_b[1])
        quantum <= QUANTUM;
end
```

---

### Slide 12 — Troca preemptiva

**Selo.** Implementado. A opção 2 usa o mesmo laço da opção 1, com N processos.

**Contexto.** Escalonar é escolher o PID. Trocar contexto é salvar o estado de um e restaurar o do outro. Preempção é tirar a CPU antes do `HLT`, pelo timer. O hardware entra em privilegiado e salta para a palavra 3. `_trap` salva as 18 palavras no mailbox e volta ao `dispatch()`, que restaura o kernel. O kernel copia o mailbox para o PCB, lê a causa e chama `next_ready`, a partir de `cur_pid + 1`, com volta a 0 quando passa de 9. Se o PID escolhido difere de `leaf_pid`, e a folha não está vazia, a janela de quem sai vai para `31 + 3×PID`. O trio de quem entra vai para 3072 e a janela dele volta para 1536–2303, dos setores 61–63 se aquele PID ainda não rodou. O kernel escreve o contexto em 1024–1041 e chama `dispatch()`. `_resume` restaura os registradores e o `SW` em 4088 desce para usuário.

**(a) Adaptação.** A trap pode cair entre duas instruções quaisquer. O prólogo em C- usaria os registradores que ainda precisam ser salvos, então o salvamento fica no Assembly emitido na palavra 3. Não há supervisor em 3840–4095.

**(b) Estratégia em uso.** Round-robin sobre no máximo 10 PIDs. Estado livre ou pronto. PID novo é o índice da vaga na rodada, 0 a N−1. A busca começa no PID seguinte.

```c
/* so/src/so.cms — next_ready */
pid = pid + 1;
if (pid == 10) pid = 0;
if (pstate[pid] == 1) return pid;
```

```c
/* so/src/so.cms — switch_to, quando o PID difere da folha */
if (leaf_pid != 15) {
    sec = 31 + 3 * leaf_pid;
    st = store_window(sec);
    if (st != 0) return st;
}
st = load_code(pcode[pid]);
if (st != 0) return st;
if (pseen[pid] == 0) sec = 61;
else sec = 31 + 3 * pid;
st = load_window(sec);
```

---

### Slide 13 — Fecho

**Contexto.** Coluna Implementado, em simulação: boot pelo `so.txt` sem BIOS; HD de 64 setores com DMA e stall; LCD por `display_ctx`; leitura síncrona das memórias no fonte; trap na palavra 3 para `HLT`, `IN`, `OUT` e timer; `ctrl` com efeito; dez PCBs; round-robin; janela 1536–2303 gravada em `31 + 3×PID`. Coluna ainda não feita: execução na placa. O `.sof` de 2 dez 2026 está na pasta, sem relatório de fit.

**No slide.** As duas colunas. Por baixo, três linhas de catálogo, sem o passo a passo das telas: as opções 1 e 2 só escolhem; a opção 3 grava o setor 0 (mover, renomear programa e pasta, criar pasta, apagar programa, apagar pasta vazia); a placa não cria binário. Criar executável continua sendo pelo `hd_image.txt` no computador.
