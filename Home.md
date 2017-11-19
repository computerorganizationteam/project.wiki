| 指令        | IF    |  ID  | EXE  | MEM | WB |
| --------   | ----- | ---- | ---- | ---- | :----: |
| ADDIU  |   取指    |  A = R[x] | Res = A+Sign_extend(imm) | |R[x] = Res |
| ADDIU3 |   取指    |  A = R[x] | Res = A+Sign_extend(imm) | |R[y] = Res |
| ADDSP  |   取指    |  A = SP   | Res = A+Sign_extend(imm) | | SP = Res |
| ADDU   |   取指    |  A = R[x] <br> B = R[y]   | Res = A+B | | R[z] = Res |
| AND   |   取指    |  A = R[x] <br> B = R[y]   | Res = A&B | | R[x] = Res |
| B   |  取指    |  PC = PC + Sign_extend(imm)   |  | | |
| BEQZ  |  取指    |  A = R[x] <br> if(A == 0) then <br> PC = PC + Sign_extend(imm)   |  | | |
| BNEZ  |  取指    |  A = R[x] <br> if(A != 0) then <br> PC = PC + Sign_extend(imm)   |  | | |
| BTEQZ  |  取指    | if(T == 0) then <br> PC = PC + Sign_extend(imm)   |  | | |
| CMP  |  取指    |  A = R[x] <br> B = R[y] | T =  (A!=B) | | |
| JR  |  取指    |  PC = R[x] |  | | |
| LI  |  取指    |  |  | | R[x] = Zero_extend(imm) |
| LW  |  取指    |  A = R[x] | Res = A + Sign_extend(imm) | Mem=Ram[Res] | R[y] = Mem |
| LW_SP  |  取指    |  A = SP | Res = A + Sign_extend(imm) | Mem=Ram[Res] | R[x] = Mem |
| MFIH  |  取指    |  A = IH |  |  | R[x] = A |
| MFPC  |  取指    |  A = PC |  |  | R[x] = A |
| MTIH  |  取指    |  A = R[x] |  |  | IH = A |
| MTSP  |  取指    |  A = R[x] |  |  | SP = A |
| NOP  |  取指    |  译码 |  |  | |
| OR  |  取指    |  A = R[x] <br> B = R[y]|  Res = A\|B |  | SP = A |
| SLL  |  取指    |  A = R[y] |  Res = A sll imm(unsigned) |  | R[x] = Res |
| SRA  |  取指    |  A = R[y] |  Res = A sra imm(arithmetic) |  | R[x] = Res |
| SUBU  |  取指    |  A = R[x] <br> B = R[y] |  Res = A -B |  | R[z] = Res |
| SW  |  取指    |  A = R[x] <br> B = R[y] |  Res = A + Sign_extend(imm) | Ram[Res] = B | |
| SW_SP  |  取指    |  A = SP <br> B = R[x] |  Res = A + Sign_extend(imm) | Ram[Res] = B | |
| NEG  |  取指    |  A = R[y] |  Res = 0 - A |  | R[x] = Res |
| SLTI  |  取指    |  A = R[x] |  T = (A < Sign_extend(imm)) |  | R[x] = Res |
| SW_RS  |  取指    |  A = SP <br> B = RA |  Res = A + Sign_extend(imm) | Ram[Res] = B | |
| SRLV  |  取指    |  A = R[x] <br> B = R[y] |  Res = B >> A(logical) |  | R[y] = Res |
| NOT  |  取指    |  A = R[y] |  Res = ~A |  | R[x] = Res |





