# SO Simples — MIPS-Lite

Sistema operacional simples escrito em C-, compilado pelo compilador C- do projeto e executado no processador MIPS-Lite (FPGA DE2-115).

## Arquitetura

```
┌──────────────────────────────────────────────┐
│                  Shell/Menu                   │
│     (LCD = menu / 7-seg = OUT / input = SW)  │
├──────────────────────────────────────────────┤
│  Processos  │  Memória  │  I/O  │  Arquivos  │
│  (PCB, RR)  │ (mapa)    │(IN/OUT)│ (CRUD/HD) │
├──────────────────────────────────────────────┤
│              Kernel (so.cms)                  │
├──────────────────────────────────────────────┤
│         Hardware (Verilog)                    │
│ inst_mem_rw │ hd_sim │ lcd │ timer (fase 2)  │
├──────────────────────────────────────────────┤
│         Processador MIPS-Lite                 │
└──────────────────────────────────────────────┘
```

## Estrutura do repositório

```
so/
├── docs/
│   ├── notes.md            # Notas originais do projeto
│   └── CONTEXT.md          # Contexto local (fora do git)
├── relatorio/
│   └── relatorio_so.tex
└── src/
    ├── so.cms              # Kernel em C-
    └── so.txt              # Kernel compilado (gerado, fora do git)
```

Os testes desta etapa ficam no repositório do processador: `tb_lcd`,
`tb_hd_map`, `tb_hd_stall`, `tb_menu`, `tb_trap`, `tb_exec`, `tb_borda`,
`tb_dez`, `tb_fase3`, `tb_uso` e `tb_falta`. Todos passam no
Icarus. O `tb_menu` carrega `processador/so.txt`, a imagem de reset, então
`src/so.txt` e essa imagem precisam ser regenerados depois de qualquer
mudança em `so.cms`.

O hardware permanece no repositório [`../processador`](../processador). O
compilador e as fontes ficam em [`../compilador`](../compilador).
`compilador/exemplos/` é a ROM solta: `reset_tests.sh` sem flag a regenera.
Os binários que o SO executa estão no processador, em trios de setores a
partir de `1 + 3×posição` em `hd_image.txt`. Com `--target=os-user` o script
grava esses trios, zera as janelas `31 + 3×PID` e não mexe em `exemplos/`.
O repositório do SO contém o kernel e a documentação.

## Fases do projeto

A gestão de processos pesa mais na nota, então a execução e o escalonamento vêm antes do CRUD. Os dez programas já estão na imagem do HD; criar, renomear e apagar não desbloqueiam nem a execução individual nem a multitarefa.

### Base (concluída)
- [x] Mapa de memória definido (4096 palavras; kernel e folha da vez co-residentes)
- [x] Atualizar a estrutura do processador para esse mapa: IMEM e RAM de 4096 palavras; kernel em 0–3071, folha da vez em 3072–3839, 3840–4095 reservado; RAM com dados do kernel, janela do programa, mailbox e MMIO em 4088–4095
- [x] HD simulado em Verilog (`hd_sim.v`), integrado no top-level
- [x] Memória de instrução gravável (`inst_mem_rw.v`), integrada no top-level
- [x] LCD com mensagens fixas (`display_ctx` no endereço 4091)
- [x] Sem BIOS: o reset busca `so.txt` na IMEM (kernel nas palavras 0–3016, NOP em 3017–3070 e `J 3071` na palavra 3071; 3072–4095 em zero)
- [x] Remontar `hd_image.txt` (catálogo no setor 0, executáveis em trios a partir de `1 + 3×posição`, janelas a partir de `31 + 3×PID`)

### Fase 1 — Execução individual
O usuário seleciona um programa pelo LCD, executa só esse programa e, ao terminar, volta ao menu para escolher outro. Os IDs são os já gravados na imagem.

- [x] Menu no LCD: boas-vindas, três opções, lista dos dez programas, quantidade e a tela de arquivos. A opção 1 carrega a janela e o trio do programa e mostra RUN
- [x] Carregar o programa escolhido do HD para a folha da vez e desviar o PC
- [x] Executar 1 programa (sem preempção) e voltar ao menu após o término (validado em simulação pelo `tb_menu`)
- [x] Gravar e restaurar `$hi` e `$lo` na volta da opção 1
- [x] Realocar os dez executáveis no HD, 3 setores cada, a partir de `1 + 3×posição`
- [x] Realocar as dez janelas no HD, 3 setores cada, a partir de `31 + 3×PID`
- [x] Crescer a janela de dados do programa para 1536–2303
- [x] Subir o limite do alvo `os-user` para 768 palavras
- [x] Ler o diretório do setor 0 no arranque
- [x] Atualizar testes e imagem para o mapa novo
- [x] Alinhar a documentação com a imagem nova
- [x] Remover do kernel o PCB, a BIOS, o CRUD preliminar e `show_run`
- [ ] Sintetizar o mapa de 4096 no Quartus e executar os dez programas na placa

### Fase 2 — Multitarefa com preempção
O usuário escolhe N programas e o SO os executa com interrupção por quantum. A lista segue a ordem de implementação: compilador, corte do `runat` (processador, compilador e kernel juntos) e multitarefa.

- [x] Salvar em volta de `jal` só os `$t` vivos depois da chamada; o rascunho de `a[i]` não reutiliza um `$t` vivo
- [x] `input()` e `output()` passam por `$v0`; `mem_write(addr, valor)` no alvo padrão; margem fixa de 128 palavras de pilha no `os-user`
- [x] Modo privilegiado: o reset entra privilegiado e o `SW` em 4088 com destino na folha desce para usuário na mesma borda
- [x] Traps de usuário: HLT (2), IN (3), OUT (4) e timer (5) gravam a causa em 4089, o PC de retomada em 4088 e levam o PC à palavra 3 do kernel; duas causas nunca chegam no mesmo ciclo
- [x] Rotina de trap no kernel, emitida pelo compilador logo depois de `j main`: `_trap` salva o contexto em 1024–1041 antes de qualquer código C-, `_resume` restaura e desce para usuário. Não há supervisor separado em 3840–4095
- [x] `dispatch()` substitui `runat`: grava o kernel em 1043–1059 e entra em `_resume`; saem `kret`, `armed` e a escrita do hardware em 1042
- [x] Modo usuário só acessa a janela 1536–2303: fora dela a escrita é descartada e a leitura devolve 0, inclusive no MMIO
- [x] ctrl em 4090: bit 0 liga o timer na próxima descida, bit 1 recarrega o saldo de 50
- [x] Timer de 50 instruções de usuário concluídas, congelado fora do modo usuário; a volta de IN/OUT mantém o saldo
- [x] Desligar o timer quando só há um processo pronto
- [x] O HD só copia para a IMEM com base entre 3072 e 3584
- [x] Tabela de 10 processos na RAM do kernel: estado, programa, trio de código, se já rodou e contexto de 18 palavras
- [x] Copiar o contexto de 1024–1041 para o PCB antes de reutilizar o mailbox
- [x] Na troca de PID, o kernel grava a janela de quem sai em `31 + 3×PID`, carrega o código e a janela de quem entra e recarrega o saldo pelo `ctrl`; com a folha vazia (sentinela 15) só carrega
- [x] A troca roda inteira em modo privilegiado, com o timer parado; KEY[0] continua sendo reset
- [x] IN e OUT de usuário: o kernel executa a operação sobre a posição 1 do contexto (`$v0`) e retoma o mesmo PID sem mexer no disco
- [x] HLT libera o PID e marca a folha vazia; quem terminou não volta a pronto; com a fila vazia o menu volta, sem despacho
- [x] Opção 1 como fila de um processo, com o timer desligado
- [x] Opção 2 grava os IDs escolhidos e roda round-robin a partir do PID seguinte
- [x] Duas instâncias do mesmo executável compartilham o trio de código e preservam dados e registradores distintos

### Fase 3 — CRUD de arquivos
- [x] Contrato fechado: sem criar binário na placa; opções 1 e 2 só caminham; a opção 3 grava o setor 0
- [x] Telas novas no LCD: ações 9–11, palavras 12–13, pastas 20–29 e programas 40–50
- [x] O arranque publica ativo, slot, ID, palavra e as oito pastas
- [x] Opções 1, 2 e 3 caminham
- [x] Apagar programa: SIM zera o ativo, o trio e o ID ficam, a linha some
- [x] Mover programa, renomear programa e pasta, criar e apagar pasta

## Como compilar

`processador/so.txt` é a imagem de reset, com 4096 palavras. O Quartus a lê,
junto com `hd_image.txt`, do diretório do processador (`MISC_FILE` no
`.qsf`). O kernel compilado ocupa as palavras 0–3069. A palavra 3070
é NOP, a palavra 3071 é `J 3071` e 3072–4095 continuam zero. Não há
supervisor separado: na fase 2, a rotina de trap fica no início do kernel. Os padrões de síntese são `CPU_DIV` 5000, `BTN_STABLE`
1000000 e os tempos reais do LCD. O `tb_menu` encurta isso só na simulação.

O alvo `os-kernel` ainda não existe na linha de comando. O kernel de
`so.txt` saiu do alvo padrão, com o NOP de tamanho e o `HLT` que o encoder
põe em todo binário. Nenhum script monta `processador/so.txt`; a receita
que gera o arquivo atual está em `docs/CONTEXT.md`, na construção das
imagens iniciais. Os programas canônicos ocupam trios a partir do LBA `1 + 3×posição`. As janelas dos PIDs 0–9 começam em `31 + 3×PID` e estão zeradas.

## Dependências

- **Compilador C-**: `../compilador/` (gera binários `.txt`)
- **Processador MIPS-Lite e hardware**: `../processador/`
- **Intel Quartus**: Síntese dos módulos Verilog de hardware
- **Icarus Verilog**: Simulação dos testbenches

## LCD

O kernel grava uma palavra em `display_ctx`, no endereço 4091. O Verilog desenha o texto. O programa não envia caracteres.

A escrita leva o modo nos bits 7 a 0, o identificador nos bits 17 a 8 e o PID nos bits 21 a 18. A escrita zera o bit 27, que é a confirmação. Se o modo mudar, o índice e a confirmação voltam a zero. O mesmo modo conserva o índice e só zera a confirmação que uma leitura já viu em 1; um KEY[1] ainda não lido continua valendo para a tela redesenhada. A leitura devolve também o índice, nos bits 26 a 22. Os bits 31 a 28 ficam em zero.

KEY[2] avança e KEY[3] recua, com volta, só quando a tela tem mais de um item e a CPU não está parada em `IN` ou `OUT`. Na placa KEY[3] fica à direita de KEY[2]. KEY[1] liga a confirmação e não muda o índice. O aperto que solta um `IN` ou um `OUT` não confirma o menu. KEY[0] é o reset da placa, ativo em nível baixo.

| Modo | Itens | Linha 1 | Linha 2 |
|------|-------|---------|---------|
| 1 | 3 | `MENU` | `>1 RUN`, `>2 MLT` ou `>3 ARQ` |
| 2 | 1 | `Bem vindo ao` | `Guindows` |
| 3 | 1 | `RUN` | nome do programa (AREA … SORT) e PID; PID acima de 9 vira traço |
| 14 | 1 | `RUN` e `I` na coluna 15 | o mesmo nome e o mesmo PID do modo 3, enquanto `input()` espera KEY[1] |
| 15 | 1 | `RUN` e `O` na coluna 15 | o mesmo nome e o mesmo PID do modo 3, enquanto `output()` espera KEY[1] |
| 4 | 1 | `OK` | em branco |
| 5 | 1 | `ERR` | em branco |
| 6 | 10 | `PROG` | `>`, quatro dígitos do identificador e o nome do índice |
| 7 | 10 | `QUANTOS` | `>01` a `>10`, iguais ao índice mais um |
| 8 | 1 | `ARQUIVOS` | `FASE 3` |
| 9 | 3 | `PROG` | `>MOVER`, `>RENOME` ou `>APAGA`; a seta é a escolha |
| 10 | 3 | `PASTA` | `>ENTRA`, `>RENOME` ou `>APAGA`; a seta é a escolha |
| 11 | 2 | `CONFIRMA` | `>SIM` ou `>NAO`; a seta é a escolha |
| 12 | 10 | `NOME` | `>` e a palavra AREA…SORT do índice da seta; o ID da escrita é ignorado |
| 13 | 8 | `NOME` | `>` e a palavra LAB…EXTRA do índice da seta; o ID da escrita é ignorado |
| 20–29 | modo − 19 | `PASTA` | a linha vem do tipo e do ID da última escrita, não da seta |
| 40–50 | modo − 39 | `PROG` | a linha vem do tipo e do ID da última escrita, não da seta |

No modo 3 o campo de 10 bits é o índice da palavra, não o ID numérico. A linha 2 desenha essa palavra e o PID. A rodada continua achando o programa pelo ID. Os modos 14 e 15 repetem esse desenho. O kernel grava o 14 antes de `input()` e o 15 antes de `output()`, com `I` ou `O` na coluna 15 da linha 1. Quando a instrução volta, grava o modo 3 de novo.

Nos modos 20–29 e 40–50 o terceiro campo é o tipo da linha: 0 VOLTA, 1 RAIZ, 2 pasta, 3 programa, 4 CRIAR. No tipo 2 o ID é o índice da palavra da pasta. No tipo 3 o ID é o índice da palavra do programa, não o ID numérico. A quantidade de itens é o modo menos 19 ou menos 39, então duas telas com a mesma quantidade de linhas usam modos diferentes e a seta zera na troca. Reescrever o mesmo modo conserva a seta.

As palavras de programa, na ordem do índice, são AREA, BUSCA, FAT, FIB, GCD, MEDIA, PRIMO, POT, DIG e SORT. As de pasta são LAB, AULA, PROVA, NOTA, DISCO, TEMP, GRUPO e EXTRA. O índice 0 de pasta desenha LAB; a raiz não usa esse índice: o tipo 1 desenha RAIZ. O modo 6 continua no Verilog e o kernel não o chama.

No `so.cms`, o arranque lê o setor 0 para o buffer 1280 e publica ativo, slot, ID, palavra do programa e as oito pastas. A primeira opção entra na raiz, confirma o programa e segue a mesma rodada da segunda, com N = 1. A segunda pergunta quantos programas. Cada escolha abre de novo a tela das pastas. VOLTA, na lista de programas, só sobe e não entra na contagem. Os IDs ficam guardados e só então o kernel chama `find_program`: se algum ID não existe, a tela é ERR e nenhum PCB é criado. No sucesso, `begin_round` zera a tabela, cria os PIDs 0 a N−1 e despacha em round-robin. A troca grava a janela de quem sai em `31 + 3×PID` quando a folha não está vazia, carrega o trio de quem entra e, no primeiro despacho daquele PID, a janela zerada dos setores 61–63. `ctrl` vale 3 com mais de um pronto e 2 com um só; a fila vazia escreve 0 e volta ao menu, sem `SW` em 4088. IN e OUT gravam ou leem `pctx[pid × 18 + 1]` e retomam o mesmo PID sem disco. A terceira opção caminha pelas mesmas telas, com VOLTA na primeira linha e CRIAR no fim das pastas. Confirmar VOLTA volta ao menu. RUN, MLT e mover programa não têm essa linha. Apagar um programa pede SIM, relê o setor 0, zera só o ativo, grava e só então publica. NAO não grava. Mover troca só o slot. Renomear troca só o índice da palavra. Criar pasta grava o ativo e a palavra no mesmo setor. Apagar pasta vazia zera o ativo; pasta com programa mostra ERR e não grava. O menu não chama `input()` nem `output()`: as duas instruções também esperam KEY[1], e o aperto que solta um `IN` não confirma o menu.

O sete segmentos mostra o `OUT` do PID que está na tela. Cada PID de 0 a 9 guarda o próprio valor, e uma marca separa “nunca imprimiu” do zero. Nos modos 3, 14 e 15, com a marca ligada, HEX0–HEX6 mostram esse valor em decimal, com HEX0 na unidade. Sem marca, ou fora desses três modos, os segmentos ficam apagados (`7'b1111111`). Entrar no modo 1 zera as dez marcas e não altera `out_reg`, que continua com o último `OUT` privilegiado. Um `OUT` com PID fora de 0–9 grava só `out_reg`. O `tb_menu` executa a área, com dois `IN` e o `OUT` de base×altura/2, volta ao menu com `$gp` 0 e carrega um segundo setor na folha. Os códigos 10, 11, 41, 42, 51, 111, 800 e 900 eram o menu antigo, feito com switches. O menu do LCD não os mostra.

O compilador expõe `lcdshow(modo, id, pid)`, `lcdack()` e `lcdsel()`. `loadHD`, `storeHD` e `loadROM` usam 4092 a 4095 e devolvem 0 quando `hd_status` é done e 1 quando é erro ou idle. 1020 a 1023 não é o disco. `mem_read(addr)` e `mem_write(addr, valor)` leem e escrevem uma palavra com o endereço no registrador. `void dispatch()` grava os 17 registradores do kernel em 1043–1059 e entra em `_resume`, que carrega o contexto de 1024–1041 e desce para usuário; a próxima trap passa por `_trap`, que salva o contexto no mesmo lugar e volta para depois do `dispatch()`. O alvo `os-user` recusa HD, LCD, `dispatch`, `mem_read` e `mem_write`. Os dez PCBs e o round-robin da opção 2 estão no kernel. A opção 3 grava mover, renomear, criar e apagar pasta. Em `processador/output_files/` há `Processador_GUI_MIPS.sof` de 2 dez 2026, sem `.rpt`. A execução na placa continua pendente.

## FAQ para apresentação

Este FAQ separa o que o código e a simulação já fazem da execução na placa, que não foi feita:

- **IMPLEMENTADO**: há código integrado e teste em simulação. A fase 2 e a fase 3 estão nesse caso. A execução na placa não foi feita;
- **PARCIAL**: o kernel é monolítico em um arquivo, com separação lógica de serviços (item 27). O gerenciador correspondente existe.

### Visão geral e integração

#### 1. Qual é o objetivo do projeto e qual é o fluxo completo de execução? — IMPLEMENTADO

O objetivo é executar programas C- sobre um processador próprio, tendo um
kernel também escrito em C- entre os programas e o hardware. O caminho
completo é:

```text
programa.cms
  -> compilador C-
  -> quádruplas
  -> assembly MIPS-Lite
  -> binário de 32 bits
  -> setor do HD simulado
  -> IMEM 3072–3839
  -> execução pelo processador
  -> HLT
  -> retorno ao kernel e ao menu
```

O kernel inicia na IMEM, mostra o menu no LCD, copia do HD a janela de dados e
o código do programa escolhido e chama `dispatch()`, que desce para modo
usuário em 3072. Cada `IN`, `OUT` e o `HLT` final do programa são traps que
voltam ao kernel; no `HLT`, o kernel retorna ao menu. Esse caminho está em
`src/so.cms`, função `menu`, e é exercitado por
`../processador/tb_menu.v`.

#### 2. O projeto possui BIOS? Como ocorre o boot? — IMPLEMENTADO, sem BIOS

Não há BIOS na arquitetura atual. `docs/notes.md` ainda menciona uma BIOS;
essa ideia foi descartada por priorização. A configuração da FPGA já
inicializa a IMEM com `processador/so.txt`; o PC volta a zero no reset e
começa diretamente no prólogo do kernel.

```text
reset -> PC = 0 -> kernel residente -> main -> load_catalog -> menu
```

KEY[0] reinicia PC, registradores e CSRs, mas não recarrega IMEM, RAM ou HD.
Portanto, o termo correto na banca é **imagem de reset com o SO residente**, e
não BIOS. O `so.cms` não contém funções de BIOS.

#### 3. Por que a arquitetura de memória é Harvard e como o SO divide a memória? — IMPLEMENTADO

Ela é Harvard porque código e dados ficam em memórias diferentes: a IMEM é
endereçada pelo PC e a RAM por `LW`/`SW`. Ambas possuem 4096 palavras de 32
bits e endereçamento por palavra, por isso o PC avança de 1, não de 4.

```text
IMEM 0–3071       kernel residente
IMEM 3072–3839    folha do programa atual
IMEM 3840–4095    livre (a rotina de trap da fase 2 fica no kernel)

RAM  0–1023       dados e pilha do kernel
RAM  1024–1279    mailbox/contextos
RAM  1280–1535    buffer de um setor
RAM  1536–2303    dados e pilha do programa atual
RAM  4088–4095    MMIO
```

Kernel e programa coexistem: uma troca de programa substitui somente a folha
e a janela de dados. Isso evita recarregar o SO a cada troca de contexto.

### Mudanças no compilador

#### 4. Que mudanças no compilador foram necessárias para executar programas sob o SO? — IMPLEMENTADO

Foi criado o alvo `--target=os-user`. Ele altera a base dos dados, a pilha e
os saltos absolutos, além de impor limites e impedir acesso de usuário aos
intrínsecos do kernel.

```c
/* compilador/asmgen.c */
if (targetOsUser) {
    fprintf(o, "    addi $gp,$zero,%d\n", USER_GP);
    fprintf(o, "    addi $sp,$zero,%d\n", USER_SP);
}
```

O alvo também limita o binário a 768 palavras, pois cada executável ocupa
três setores do HD. Em `analyze.c`, chamadas a HD, LCD, `dispatch`,
`mem_read` e `mem_write` são recusadas para `os-user`. O alvo padrão continua sendo usado para o
kernel e para execução isolada durante o desenvolvimento.

#### 5. Por que `J` e `JAL` recebem 3072, mas `BEQ` e `BNE` não? — IMPLEMENTADO

`J` e `JAL` usam endereço absoluto. Como o programa é compilado como se
começasse na palavra zero, o encoder soma a base da folha:

```c
/* compilador/encoder.c */
if (targetOsUser)
    *address += 3072;
```

Branches são relativos a `PC + 1`. Se a origem e o destino forem deslocados
pela mesma base, a diferença entre eles não muda:

```text
offset = destino - PC_do_branch - 1
```

Somar 3072 ao branch seria um erro, pois transformaria uma distância pequena
em um salto muito maior.

#### 6. Para que servem o NOP inicial e o HLT final dos binários? — IMPLEMENTADO

O encoder insere na palavra zero um `NOP` cujo campo de 26 bits guarda o
tamanho total do binário. Esse metadado permite ao catálogo conhecer o
tamanho sem executar uma instrução especial. O encoder também garante um
`HLT` no fim.

```c
words[0] = makeF3(OP_NOP, (long)programSize);
```

Num programa isolado, que roda em modo privilegiado, `HLT` congela o PC.
Quando o kernel despacha o programa com `dispatch()`, ele roda em modo
usuário e o mesmo `HLT` vira trap com causa 2. Assim, a instrução possui dois
comportamentos conforme o modo.

#### 7. Como o compilador oferece serviços de hardware sem adicionar opcodes à ISA? — IMPLEMENTADO

HD e LCD são acessados por **intrínsecos** que o compilador expande para
`LW`/`SW` em endereços MMIO. Exemplos:

```c
st = loadHD(31, 1536);                 /* HD -> RAM, janela do PID 0 */
st = loadROM(cat_sector[idx], 3072);   /* HD -> IMEM */
lcdshow(3, id, 0);                     /* tela RUN */
dispatch();                            /* roda até a próxima trap */
```

`loadHD`, por exemplo, grava setor em 4093, endereço em 4094 e comando em
4092, depois consulta o status em 4095. A vantagem é reutilizar a ISA
existente. A análise semântica restringe esses intrínsecos ao kernel.

#### 8. Qual convenção de chamadas precisa ser preservada numa troca de contexto? — IMPLEMENTADO

O compilador usa `$gp` para globais, `$sp` para a pilha, `$fp` para o frame,
`$ra` para retorno, `$v0` para resultado, `$t0`–`$t9` para temporários e
`$hi/$lo` para multiplicação e divisão. O frame implementado é:

```text
0($fp)   = $fp anterior
1($fp)   = $ra
2($fp)+  = parâmetros
-1($fp)- = variáveis locais
```

Logo, salvar apenas o PC não basta: o processo voltaria à instrução correta
com variáveis e retornos corrompidos. A trap preserva PC mais 17
registradores, inclusive `$hi` e `$lo`: `_trap` grava os do usuário em
1024–1041 e `dispatch()` guarda os do kernel em 1043–1059. Na volta, o kernel
copia essas 18 palavras para `pctx` do PID antes de reutilizar o mailbox.

#### 9. Como o compilador evita que uma chamada apague um temporário? — IMPLEMENTADO

Cada temporário `tN` das quádruplas recebe um `$t` livre quando é definido e
o devolve no último uso. Numa chamada, os `$t` ainda vivos depois do `jal`
vão para slots fixos do frame e voltam em seguida:

```c
return n * fat(n - 1);   /* n fica num slot do frame durante o jal */
```

O `CALL` só desempilha os próprios argumentos, então `soma(fat(3), fat(4))`
não perde o primeiro argumento de `soma`. Os rascunhos de vetor, HD e LCD só
usam `$t` livres. `../compilador/testes/` tem as provas (fat(5) = 120,
chamadas aninhadas, `a[i] + a[j]`), rodadas pelo `tb_rom`. No `os-user`, as
globais podem ocupar 640 das 768 palavras da janela; as 128 restantes ficam
para a pilha.

### Mudanças no processador e no hardware do SO

#### 10. Quais foram as principais mudanças no processador para contemplar o SO? — IMPLEMENTADO

As mudanças centrais foram:

- IMEM e RAM ampliadas para 4096 palavras;
- substituição da ROM fixa por `inst_mem_rw`, gravável pelo HD;
- HD setorizado em `hd_sim.v`, com DMA;
- LCD controlado por `display_ctx`;
- MMIO em 4088–4095;
- modo usuário: `SW` em 4088 desce, e `HLT`, `IN`, `OUT` e o timer de 50
  instruções sobem para a palavra 3 com a causa em 4089;
- proteção da janela 1536–2303 e do MMIO em modo usuário;
- `ctrl` em 4090 para ligar o timer e recarregar o saldo;
- sinais de stall/freeze durante HD e durante `IN`/`OUT` do kernel.

#### 11. Como funciona o HD simulado e por que ele não é apenas outra RAM? — IMPLEMENTADO

O HD representa persistência setorizada: 8 trilhas, 8 setores por trilha e
256 palavras por setor. O software enxerga apenas o LBA de 0 a 63. A
geometria equivale a:

```text
trilha          = LBA / 8
setor_na_trilha = LBA % 8
endereço_linear = LBA * 256 + deslocamento
```

O Verilog não precisa guardar trilha e setor separadamente: ele calcula
diretamente `LBA * 256 + deslocamento`. O array `storage` é inicializado por
`hd_image.txt` e marcado para uso de blocos M9K. Diferentemente de uma RAM
comum, cada comando transfere um setor inteiro e possui estados `idle`,
`busy`, `done` e `error`.

#### 12. Como o DMA do HD se comunica com a CPU e por que ela é congelada? — IMPLEMENTADO

O HD usa a porta B da RAM ou da IMEM para mover 256 palavras sem executar 256
pares de `LW`/`SW`. Enquanto a transferência está ativa, `cpu_stall` segura o
PC e `cpu_freeze` impede que uma instrução congelada repita uma escrita.

```verilog
assign cpu_freeze = (state != STATE_IDLE);
assign cpu_stall  = (cpu_freeze && !retire) || accept;
```

No último ciclo a operação é aposentada e o PC avança exatamente uma vez.
Os testbenches `tb_hd_map` e `tb_hd_stall` verificam limites, cópia e esse
comportamento.

#### 13. Como o kernel executa um programa e retoma o controle? — IMPLEMENTADO

`dispatch()` grava os registradores do kernel em 1043–1059 e faz
`jal _resume`. `_resume` guarda o ponto de volta em 1042, carrega os 17
registradores do usuário de 1025–1041 e escreve o PC de 1024 em `pc_load`
(4088). O hardware aceita o destino apenas entre 3072 e 3839 e, na mesma
borda, põe o PC nele e desce para modo usuário.

Quando o programa executa `HLT`, `IN` ou `OUT`, ou completa 50 instruções com
o timer ligado, o processador:

```text
cause     <- 2, 3, 4 ou 5
epc       <- PC do HLT, PC+1 do IN/OUT ou o próximo PC no timer
user_mode <- 0
PC        <- 3
```

Na palavra 3 está `_trap`, que grava os registradores do usuário em
1025–1041 e o `epc` em 1024 e salta para o endereço de 1042. O kernel
restaura seus registradores, lê a causa em 4089 e decide: atender E/S e
despachar de novo, ou encerrar. `tb_trap` testa o mecanismo com proteção e
timer, e `tb_menu` testa o caminho integrado.

#### 14. Como o menu usa o LCD sem enviar strings caractere por caractere? — IMPLEMENTADO

O kernel grava em `display_ctx` (4091) apenas modo, ID e PID:

```text
bits  7:0  = modo
bits 17:8  = ID
bits 21:18 = PID
```

O controlador Verilog possui as mensagens fixas (`MENU`, `RUN`, `PROG`,
etc.). Na leitura, o kernel recebe a seleção nos bits 26:22 e o ack de
KEY[1] no bit 27. `lcdshow`, `lcdsel` e `lcdack` encapsulam esse protocolo.
Isso contorna a ausência de strings no C- e reduz o trabalho do processador.

Para não perder nem reaproveitar um Enter, o hardware mantém `disp_ack` até
um `LW` observá-lo e marca essa leitura em `disp_seen`. Um `SW` no mesmo modo
só limpa um ack já observado e preserva a seleção; uma troca de modo limpa
ack e seleção. O Enter que libera um `IN`/`OUT` também não confirma o menu.
Esses casos de corrida são verificados em `tb_lcd` e `tb_menu`.

### Gerenciador de processos

#### 15. O que o gerenciador de processos faz atualmente? — IMPLEMENTADO

Há dez PCBs em arrays paralelos: estado, trio de código, se aquele PID já rodou e 18 palavras de contexto. O PID é o índice. `leaf_pid` vale 15 quando a folha está vazia e `cur_pid` guarda o último despachado. A opção 1 e a opção 2 usam o mesmo laço. A busca começa no PID seguinte e, com a fila vazia, o menu volta sem escrever em 4088.

#### 16. Como é o escalonamento round-robin? — IMPLEMENTADO

Round-robin dá a cada processo pronto um quantum fixo e percorre os PIDs
circularmente. A busca olha as dez entradas a partir de `cur_pid + 1`, com
volta ao 0 quando passa de 9. O C- não tem resto; o wrap é uma comparação
com 10.

```c
candidate = cur_pid + 1
if (candidate == 10) candidate = 0
if (pstate[candidate] == 1) return candidate
```

Ao fim de 50 instruções de usuário, o timer causa a trap 5. O kernel
mantém o PID pronto, escolhe o próximo e o despacha com `dispatch()`.
Se houver somente um processo pronto, o `ctrl` fica em 2 e o timer desliga.

#### 17. O que é um PCB e quais dados precisam ser salvos neste projeto? — IMPLEMENTADO

PCB é o bloco de controle do processo. O kernel guarda dez posições
com estado, trio de código, se já rodou e um contexto de 18 palavras:

```text
PC, $v0, $t0–$t9, $gp, $sp, $fp, $ra, $hi, $lo
```

O PID é o próprio índice do PCB, portanto não precisa ser armazenado dentro
dele. `$zero` também não é salvo porque sempre lê zero. Bases de IMEM e RAM
não precisam ficar por processo: todos usam as mesmas janelas 3072 e 1536;
as cópias inativas ficam no HD.

#### 18. Qual é a diferença entre escalonamento, troca de contexto e preempção? — IMPLEMENTADO

- **Escalonamento** é a política que escolhe o próximo PID; aqui,
  round-robin.
- **Troca de contexto** é o mecanismo que salva o estado do atual e restaura
  o do próximo.
- **Preempção** é retirar a CPU de um processo sem ele terminar,
  normalmente por interrupção de timer.

Na opção 1, com um processo só, o timer fica desligado e a volta ao menu é o `HLT`. Com mais de um pronto, o timer conta instruções concluídas em modo usuário. Ele não corre no kernel, na rotina de trap nem durante uma transferência do HD.

#### 19. Por que a trap começa em Assembly e não em C-? — IMPLEMENTADO

Uma interrupção pode ocorrer entre quaisquer instruções. Antes de executar
código C-, é preciso preservar registradores sem usar esses mesmos
registradores para montar um prólogo. O hardware leva o PC à palavra 3 do
kernel, onde o compilador emite a rotina `_trap`: 17 `SW` com base `$zero`
gravam o programa em 1025–1041, o PC de retomada vai para 1024 e um `JR`
volta para o `dispatch()` do kernel. A rotina `_resume` faz o caminho
inverso e desce para usuário pelo `SW` em 4088. O único rascunho é o `$1`,
que o compilador nunca emite.

Não há supervisor separado em 3840–4095. A rotina não decide políticas:
escolher PID, atualizar PCB, atender E/S e mover setores do HD são funções
do kernel em C-.

### Gerenciador de memória

#### 20. O projeto usa paginação ou segmentação? Como a memória é gerenciada? — IMPLEMENTADO

A gestão é particionamento fixo com swapping explícito da janela:

- uma folha fixa de código em 3072–3839;
- uma janela fixa de dados em 1536–2303;
- três setores de dados no HD para cada PID, a partir de `31 + 3×PID`;
- kernel e mailbox em regiões residentes.

Na troca, quando o PID difere da folha, o kernel grava as 768 palavras de
1536–2303 no trio `31 + 3×PID` de quem sai, se a folha não está vazia, e
carrega nessa mesma janela o trio de quem entra. No primeiro despacho do PID
a janela vem dos setores 61–63, sempre zerados. Todos os programas enxergam
os mesmos endereços e recebem conteúdos diferentes.

#### 21. Como duas instâncias do mesmo programa têm dados independentes? — IMPLEMENTADO

Elas compartilham o mesmo trio de código, porque código é somente
leitura, e cada instância recebe PID, contexto e janela próprios.
Por exemplo, dois fatoriais:

```text
PID 2: código a partir do LBA 7, janela a partir do LBA 37 (31 + 3×2)
PID 7: código a partir do LBA 7, janela a partir do LBA 52 (31 + 3×7)
```

Ambas executam o código carregado em 3072–3839. A troca grava e recarrega
1536–2303 a partir de `31 + 3×PID`. Pilha (`$sp` inicial 2303), globais
(`$gp` 1536) e registradores ficam em janelas distintas.

#### 22. Quais são as limitações de proteção de memória atuais? — IMPLEMENTADO

Em modo usuário, `LW` e `SW` só alcançam a janela 1536–2303. Fora dela a escrita é descartada e a leitura devolve 0, inclusive no MMIO. A IMEM não é gravável por instrução, e o HD só copia para a folha, com base entre 3072 e 3584. Não há paginação nem MMU. O alvo `os-user` também recusa os intrínsecos privilegiados. Proteção contra todo binário malformado não é objetivo: um programa montado à mão ainda pode executar qualquer opcode que não seja acesso fora da janela.

### Gerenciador de E/S e drivers

#### 23. `input()` e `output()` já são syscalls? — IMPLEMENTADO

O compilador continua emitindo os opcodes `IN` e `OUT`, sempre com o valor em `$v0`. Em modo usuário eles não tocam o periférico: viram trap (causas 3 e 4) e o kernel, em modo privilegiado, executa `input()` ou `output()`. KEY[1] é pedido uma vez só, pelo kernel.

```text
modo usuário       -> IN/OUT gera trap (causa 3 ou 4) sem tocar o periférico
modo privilegiado  -> IN/OUT acessa diretamente o periférico
```

No IN, o kernel lê os switches e grava o valor em `pctx[pid × 18 + 1]`. No OUT, mostra o valor dessa posição. O mesmo PID volta sem disco e sem reescrever `ctrl`, então o saldo do quantum permanece. Não há estado `BLOQUEADO`: a espera do KEY[1] para o kernel, o timer fica parado e os outros processos esperam essa rodada terminar o atendimento.

#### 24. Qual é a diferença entre interrupção, trap e syscall neste projeto? — IMPLEMENTADO

Interrupção é um evento externo/assíncrono, como o fim do quantum. Trap é a
transferência controlada para código privilegiado causada por um evento da
execução, como `HLT`, `IN` ou `OUT`. Syscall é uma solicitação intencional de
serviço do SO; aqui, `IN` e `OUT` de usuário são syscalls por meio de traps.

O hardware grava a causa em 4089: 2 (`HLT`), 3 (`IN`), 4 (`OUT`) e 5 (timer). A causa 1 fica reservada. O kernel termina o processo, atende a E/S ou segue a busca, conforme esse número. A opção 1, com um processo só, deixa o timer desligado e por isso só vê as causas 2, 3 e 4.

### Gerenciador de arquivos

#### 25. Qual é a estrutura do sistema de arquivos? — IMPLEMENTADO

É um catálogo simples e plano no setor 0 do HD:

```text
palavras 0–3    assinatura, versão e capacidades
palavras 4–19   8 diretórios: ativo e índice da palavra (0–7)
palavras 20–83  16 arquivos: ativo, slot, ID e tamanho
palavras 84–93  índice da palavra de cada programa nas posições 0–9
palavras 94–255 zero; as posições 10–15 não têm palavra
```

Cada arquivo guarda ativo, diretório, ID e tamanho. Sua posição determina o
primeiro setor do executável: `1 + 3×posição`. Não há subdiretórios. Cada
executável ocupa três setores, no máximo 768 palavras. O kernel só publica
as posições 0–9; uma entrada ativa em 10–15 faz o arranque recusar o
diretório, porque esse trio colidiria com a janela do PID 0.

A imagem nasce com as palavras 84–93 valendo 0 a 9, AREA até SORT. O
`reset_tests.sh` regrava esses dez valores. O nome guardado da raiz é 0 e
não é a palavra LAB: a tela da raiz é o tipo RAIZ. Zero no nome guardado
não significa cancelar.

O setor 0 existe em `hd_image.txt` e o arranque o lê para o buffer 1280.
`load_catalog` confere a assinatura `20261013` e a versão 1 e copia o ID e
o LBA calculado. Também publica o slot, o tamanho, a palavra do programa
e as oito pastas. Apagar programa grava só o ativo desse lugar. Mover grava só o slot, renomear grava só o índice da palavra, e criar pasta grava o ativo e a palavra juntos.

#### 26. Como funcionam criar, renomear, mover e excluir? — IMPLEMENTADO

A placa não cria programa e não copia setores de código. Binário novo só
entra pelo `hd_image.txt` no computador. As opções 1 e 2 só escolhem.
A opção 3 grava o setor 0.

- **Criar pasta**: um slot livre de 1 a 7 e uma das oito palavras. A oitava pasta ativa além da raiz é ERR, sem gravar.
- **Renomear**: troca o índice da palavra. O ID do programa e o slot não mudam. A raiz não se renomeia.
- **Mover**: troca só o slot do programa. A posição e o LBA ficam.
- **Excluir programa**: zera o ativo, esconde a linha e deixa o trio no disco. Não há menu de restaurar. KEY[0] não recarrega o HD; a imagem original volta ao reconfigurar a FPGA.
- **Excluir pasta**: se houver programa ativo nela, a tela é ERR e o disco não muda. A raiz não se exclui.

SIM e NAO só aparecem antes de excluir. Criar, renomear e mover confirmam na seta. A tela de palavra abre na primeira, porque a troca de modo zera a seta; confirmar sem andar grava o índice 0.

Antes de gravar, o kernel lê o setor 0 inteiro para 1280, altera só as palavras mudadas e chama `storeHD(0, 1280)`. Com status 0, republica os vetores. Sem a leitura prévia, a gravação apaga o resto do setor. NAO e ERR não chamam `storeHD`. As palavras 0–83 não mudam de lugar e a versão continua 1. Apagar programa zera o ativo. Mover escreve o slot, renomear o índice da palavra, criar pasta o ativo e a palavra, e apagar pasta vazia o ativo dela.

### Decisões de arquitetura

#### 27. Como existe modularização se o kernel está em um único arquivo? — PARCIAL

O selo fica parcial porque o kernel é monolítico em um único arquivo, com
separação lógica de serviços. O gerenciador existe; o que não existe é
compilação em vários arquivos C-.

O C- não possui `#include`, linker, strings, `struct` ou compilação
multi-arquivo. Por isso o kernel é monolítico fisicamente, mas separado
logicamente em shell, processos, memória, E/S, arquivos e abstrações de
hardware.

No projeto completo também há separação por responsabilidade:

```text
compilador/  -> linguagem, ABI e geração dos binários
processador/ -> CPU, memórias e periféricos Verilog
so/          -> kernel e documentação
```

Não se deve duplicar Verilog dentro de `so/`; o kernel usa contratos MMIO
oferecidos pelo processador.

#### 28. Como é feita uma troca de contexto completa? — IMPLEMENTADO

A troca começa quando um processo de usuário termina, esgota o quantum ou
executa `IN`/`OUT`. O fluxo é:

```text
1. hardware grava a causa em 4089 e o PC de retomada em 4088,
   sobe para privilegiado e leva o PC à palavra 3 (_trap)
2. _trap salva os 17 registradores em 1025–1041 e o PC em 1024
3. _trap salta para 1042, e o dispatch() restaura o kernel de 1043–1059
4. kernel copia 1024–1041 para o PCB do PID atual e lê a causa
5. kernel atende IN/OUT, libera o PID no HLT ou o devolve a pronto no timer
6. kernel escolhe o próximo PID por round-robin
7. se o PID muda: grava a janela de quem sai e carrega código e janela
   de quem entra; escreve o ctrl (timer e recarga)
8. kernel escreve o contexto do próximo em 1024–1041 e chama dispatch()
9. _resume restaura os registradores e o SW em 4088 desce para usuário
```

O contexto temporário fica no mailbox; a cópia permanente fica no PCB. A
janela de dados do PID começa no setor `31 + 3×PID`, enquanto o código vem
do trio associado ao programa. O kernel decide **quem** executar e move os
setores; a rotina de trap só salva e restaura registradores.

#### 29. Por que o timer conta apenas instruções de usuário? — IMPLEMENTADO

O quantum mede quanto tempo de CPU cada processo recebeu. Contar instruções
do kernel cobraria do processo o custo interno do SO e
poderia interromper a própria rotina que está tentando salvar um contexto.

Por isso, o timer só conta em modo usuário. Ele fica congelado
durante:

- execução do kernel, inclusive da rotina de trap;
- transferência atômica de setor pelo HD;
- atendimento bloqueante de `IN` ou `OUT`;
- troca de contexto.

Ao retornar de uma syscall, o mesmo PID continua com o saldo anterior, porque
o kernel não reescreve `ctrl`. Na volta do quantum, o despacho que troca de
PID recarrega o saldo em 50. Isso separa a política de justiça do round-robin
do custo de manutenção do sistema.

#### 30. Por que o kernel permanece residente e só existe uma folha de programa? — DECISÃO DE PROJETO

Manter o kernel em 0–3071 permite atender uma trap sem buscá-lo novamente no
HD. A folha 3072–3839 e a janela de dados 1536–2303 funcionam como áreas de
trabalho reutilizáveis: a cada despacho, recebem o código e os dados do PID
escolhido.

Essa decisão reduz a complexidade do hardware:

- não exige várias IMEMs nem relocação dinâmica do kernel;
- todos os programas usam as mesmas bases `$gp = 1536` e código em 3072;
- somente uma região precisa ser conectada ao DMA;
- processos inativos ocupam setores do HD, não grandes regiões simultâneas
  da FPGA.

O custo é que cada troca precisa mover setores inteiros. Para este projeto,
memória simples e endereços previsíveis foram priorizados em relação ao
desempenho de uma cache, paginação ou memória virtual completa.
