# Processamento de Arquivos de Remessa de Boletos

Este projeto é um programa escrito em C que:

1. lê um arquivo de remessa;
2. valida o cabeçalho e todos os registros de boleto;
3. organiza os boletos por cliente;
4. gera um arquivo de retorno para cada cliente;
5. registra erros no arquivo `ERRO.TXT`.

Arquivo principal: [`projeto dividido.c`](./projeto%20dividido.c)

## Compilação e execução

Compile o programa com o GCC:

```bash
gcc "projeto dividido.c" -o projeto_final
```

Execute informando o arquivo de remessa:

```bash
./projeto_final remessa.txt
```

No Windows, o executável pode ser chamado assim:

```bat
projeto_final.exe remessa.txt
```

## Formato do arquivo de remessa

### Cabeçalho

O cabeçalho deve possuir exatamente 9 caracteres:

```text
1AAAAMMDD
```

Exemplo:

```text
120241120
```

- `1`: identificador do cabeçalho;
- `AAAAMMDD`: data de geração válida.

### Registro de boleto

Cada registro de boleto deve possuir exatamente 44 caracteres:

```text
2 + CLIENTE + CONTA + NUM_BOLETO + DATA_VENCIMENTO + DATA_PAGAMENTO + VALOR_PAGO
```

Exemplo de campos:

| Campo | Quantidade de caracteres |
|---|---:|
| Identificador | 1 |
| Cliente | 5 |
| Conta | 6 |
| Número do boleto | 8 |
| Data de vencimento | 8 |
| Data de pagamento | 8 |
| Valor pago | 8 |

Exemplo completo:

```text
2000150001000000202411202024112000001234
```

Somente linhas numéricas são aceitas nos campos numéricos.

## Arquivos de retorno

O programa gera arquivos no formato:

```text
AAAAMMDD_CLIENTE.txt
```

Exemplo:

```text
20261120_00015.txt
```

Estrutura do arquivo de retorno:

```text
1 + data de geração
2 + conta + número do boleto + data de pagamento + valor pago
3 + quantidade de boletos + soma dos valores
```

Exemplo:

```text
120241120
200010000123452024112000001234
3000001000001234
```

Os erros encontrados são registrados em `ERRO.TXT`.

---

# Explicação do código por linha

## 1. Inclusão das bibliotecas

**Linha 1**

```c
#include <stdio.h>
```

Inclui funções básicas de entrada e saída, como `printf`, `fopen`, `fprintf` e `fgets`.

**Linha 2**

```c
#include <stdlib.h>
```

Inclui funções gerais, como `malloc`, `free`, `atoi`, `atoll` e `exit`.

**Linha 3**

```c
#include <string.h>
```

Inclui funções para trabalhar com texto, como `strlen`, `strncpy`, `strcmp` e `memset`.

**Linha 4**

```c
#include <ctype.h>
```

Inclui `isdigit`, utilizada para verificar se um caractere é numérico.

**Linha 5**

```c
#include <time.h>
```

Inclui funções relacionadas à data e hora do sistema.

## 2. Limite máximo e estrutura Boleto

**Linha 7**

```c
#define MAX_BOLETOS 5000
```

Define uma constante com o limite máximo de 5.000 boletos.

**Linhas 9–18**

```c
typedef struct {
    char cliente[6];
    char conta[7];
    char num_boleto[9];
    char data_vencimento[9];
    char data_pagamento[9];
    char valor_pago_str[9];
    long long valor_pago;
    int processado;
} Boleto;
```

- `typedef struct`: cria um novo tipo chamado `Boleto`.
- `cliente[6]`: reserva espaço para 5 caracteres mais o terminador `\0`.
- `conta[7]`: reserva espaço para 6 caracteres mais o terminador `\0`.
- `num_boleto[9]`: reserva espaço para 8 caracteres mais o terminador `\0`.
- `data_vencimento[9]`: reserva espaço para uma data de 8 caracteres.
- `data_pagamento[9]`: reserva espaço para uma data de 8 caracteres.
- `valor_pago_str[9]`: guarda o valor como texto.
- `valor_pago`: guarda o valor convertido para número inteiro grande.
- `processado`: indica se o boleto já foi escrito em um arquivo de retorno.

## 3. Remoção da quebra de linha

**Linhas 20–30**

```c
// Remove \r e \n do final e retorna 1 se havia quebra de linha, ou 0 se não havia
int limpar_quebra_linha(char *str) {
    int tinha_quebra = 0;
    size_t len = strlen(str);
    while (len > 0 && (str[len - 1] == '\n' || str[len - 1] == '\r')) {
        str[len - 1] = '\0';
        len--;
        tinha_quebra = 1;
    }
    return tinha_quebra;
}
```

- A função recebe uma string.
- `tinha_quebra` começa em `0`.
- `strlen` calcula o tamanho da string.
- O `while` examina o último caractere.
- `\n` representa nova linha e `\r` representa retorno de carro.
- `str[len - 1] = '\0'` remove a quebra substituindo-a pelo fim da string.
- `len--` diminui o tamanho atual.
- `tinha_quebra = 1` informa que uma quebra foi encontrada.
- `return` envia `1` ou `0` para quem chamou a função.

## 4. Registro e classificação de erros

**Linhas 34–43**

```c
// Registra falhas no ERRO.TXT distinguindo erro de remessa/layout de erro operacional
void registrar_erro(const char *tipo_erro, const char *mensagem) {
    FILE *f_erro = fopen("ERRO.TXT", "w");
    if (f_erro) {
        fprintf(f_erro, "%s:\n%s\n", tipo_erro, mensagem);
        fclose(f_erro);
    }
    printf("Falha registrada em ERRO.TXT (%s).\n", tipo_erro);
    exit(1);
}
```

- `void` significa que a função não retorna um valor.
- `tipo_erro` e `mensagem` são textos recebidos pela função.
- `fopen("ERRO.TXT", "w")` abre o arquivo em modo escrita.
- O modo `"w"` cria o arquivo ou substitui o conteúdo existente.
- `fprintf` escreve a categoria e a mensagem.
- `fclose` fecha o arquivo.
- `printf` mostra uma mensagem no terminal.
- `exit(1)` encerra o programa com código de erro.

**Linhas 45–51**

```c
void erro_remessa(const char *mensagem) {
    registrar_erro("ERRO NO ARQUIVO DE REMESSA", mensagem);
}

void erro_operacional(const char *mensagem) {
    registrar_erro("ERRO NA GERACAO / SISTEMA", mensagem);
}
```

- `erro_remessa` registra problemas no formato ou conteúdo da remessa.
- `erro_operacional` registra problemas do sistema, memória ou arquivos.

## 5. Verificação de caracteres numéricos

**Linhas 53–62**

```c
// Verifica se toda a string contém apenas dígitos numéricos
int apenas_digitos(const char *str) {
    if (str == NULL || str[0] == '\0') return 0;
    for (size_t i = 0; str[i] != '\0'; i++) {
        if (!isdigit((unsigned char)str[i])) {
            return 0;
        }
    }
    return 1;
}
```

- `int` indica que a função retorna `1` ou `0`.
- `str == NULL` verifica se não existe endereço de texto.
- `str[0] == '\0'` verifica uma string vazia.
- `for` percorre cada caractere.
- `isdigit` verifica se o caractere é numérico.
- `!isdigit(...)` é verdadeiro quando não é numérico.
- `return 0` indica falha na validação.
- `return 1` indica que todos os caracteres são numéricos.

**Linhas 64–66**

```c
int eh_bissexto(int ano) {
    return (ano % 4 == 0 && ano % 100 != 0) || (ano % 400 == 0);
}
```

- `%` calcula o resto da divisão.
- O ano é bissexto quando é divisível por 4 e não por 100.
- Uma exceção permite anos divisíveis por 400.

## 6. Validação completa de data

**Linhas 70–98**

```c
// Valida data no formato AAAAMMDD
int data_valida(const char *data) {
    if (strlen(data) != 8 || !apenas_digitos(data)) {
        return 0;
    }

    char ano_str[5], mes_str[3], dia_str[3];
    strncpy(ano_str, data, 4);
    ano_str[4] = '\0';
    strncpy(mes_str, data + 4, 2);
    mes_str[2] = '\0';
    strncpy(dia_str, data + 6, 2);
    dia_str[2] = '\0';

    int ano = atoi(ano_str);
    int mes = atoi(mes_str);
    int dia = atoi(dia_str);

    if (ano < 1900 || ano > 9999) return 0;
    if (mes < 1 || mes > 12) return 0;

    int dias_no_mes[] = {0, 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
    int max_dia = dias_no_mes[mes];
    if (mes == 2 && eh_bissexto(ano)) {
        max_dia = 29;
    }

    return (dia >= 1 && dia <= max_dia);
}
```

- Exige uma string com 8 caracteres e somente números.
- `ano_str`, `mes_str` e `dia_str` recebem partes da data.
- `data + 4` começa a leitura no caracteto do mês.
- `data + 6` começa a leitura no caractere do dia.
- `\0` termina cada string separada.
- `atoi` converte texto em inteiro.
- O ano precisa estar entre 1900 e 9999.
- O mês precisa estar entre 1 e 12.
- A tabela informa a quantidade de dias de cada mês.
- Fevereiro pode ter 29 dias em ano bissexto.
- O retorno é verdadeiro somente se o dia existir no mês informado.

## 7. Função principal e abertura da remessa

**Linhas 100–112**

```c
int main(int argc, char *argv[]) {
    if (argc != 2) {
        printf("Uso obrigatorio: %s <arquivo_de_remessa.txt>\n", argv[0]);
        return 1;
    }

    FILE *f_in = fopen(argv[1], "r");
    if (!f_in) {
        erro_operacional("Nao foi possivel abrir o arquivo de remessa especificado.");
    }

    // Buffer amplo para detectar cabeçalhos excessivamente longos
    char linha[1024];
```

- `argc` informa quantos argumentos foram recebidos.
- `argv[0]` contém o nome do programa.
- `argv[1]` contém o nome do arquivo informado.
- Exatamente um arquivo de remessa deve ser informado.
- `fopen(..., "r")` abre o arquivo em modo leitura.
- `FILE *` representa o arquivo aberto.
- `!f_in` verifica se a abertura falhou.
- `linha[1024]` cria um buffer para ler uma linha por vez.

## 8. Validação do cabeçalho

**Linhas 117–147**

```c
if (!fgets(linha, sizeof(linha), f_in)) {
    fclose(f_in);
    erro_remessa("Arquivo de remessa encontra-se vazio.");
}

int tinha_quebra_cabecalho = limpar_quebra_linha(linha);

if (!tinha_quebra_cabecalho && strlen(linha) == sizeof(linha) - 1) {
    fclose(f_in);
    erro_remessa("Cabecalho excessivamente longo...");
}

if (strlen(linha) != 9 || linha[0] != '1') {
    fclose(f_in);
    erro_remessa("Cabecalho fora do padrao...");
}

if (!data_valida(linha + 1)) {
    fclose(f_in);
    char msg[120];
    sprintf(msg, "Cabecalho invalido: DATA_GERACAO ('%s') nao e uma data valida.",
            linha + 1);
    erro_remessa(msg);
}

Boleto *boletos = malloc((size_t)MAX_BOLETOS * sizeof(Boleto));
if (!boletos) {
    fclose(f_in);
    erro_operacional("Falha de alocacao de memoria...");
}
```

- `fgets` tenta ler o cabeçalho.
- `!fgets(...)` indica arquivo vazio.
- `limpar_quebra_linha` remove `\n` ou `\r`.
- O cabeçalho longo é detectado pelo preenchimento completo do buffer.
- `strlen(linha) != 9` exige exatamente nove caracteres.
- `linha[0] != '1'` exige o identificador `1`.
- `linha + 1` aponta para a data, que começa no segundo caractere.
- `sprintf` monta uma mensagem contendo a data encontrada.
- `malloc` reserva espaço para o vetor de boletos.
- `sizeof(Boleto)` calcula o tamanho de uma estrutura.
- `!boletos` verifica falha na alocação.
- O arquivo de entrada é fechado antes de tratar o erro.

## 9. Percurso dos registros de boleto

**Linhas 151–196**

```c
int total_boletos = 0;
int num_linha = 2;

while (fgets(linha, sizeof(linha), f_in)) {
    int tinha_quebra = limpar_quebra_linha(linha);

    if (strlen(linha) == 0 && tinha_quebra) {
        num_linha++;
        continue;
    }

    if (!tinha_quebra && strlen(linha) == sizeof(linha) - 1) {
        char msg[160];
        sprintf(msg, "Linha %d excede o tamanho permitido.", num_linha);
        free(boletos);
        fclose(f_in);
        erro_remessa(msg);
    }

    if (linha[0] != '2') {
        char msg[120];
        sprintf(msg, "Linha %d invalida: o ID do registro deve ser 2.", num_linha);
        free(boletos);
        fclose(f_in);
        erro_remessa(msg);
    }

    if (strlen(linha) != 44) {
        char msg[140];
        sprintf(msg, "Linha %d com tamanho incorreto. Esperado 44 caracteres, lido %zu.",
                num_linha, strlen(linha));
        free(boletos);
        fclose(f_in);
        erro_remessa(msg);
    }

    if (total_boletos >= MAX_BOLETOS) {
        char msg[140];
        sprintf(msg, "Limite maximo de %d boletos excedido na linha %d.",
                MAX_BOLETOS, num_linha);
        free(boletos);
        fclose(f_in);
        erro_remessa(msg);
    }
```

- `total_boletos` conta quantos boletos já foram armazenados.
- `num_linha` inicia em `2`, pois a primeira linha é o cabeçalho.
- `while (fgets(...))` repete enquanto houver linhas.
- Linhas vazias com quebra de linha são ignoradas.
- `continue` volta imediatamente ao início do `while`.
- A linha é considerada excessivamente longa se o buffer terminar cheio sem quebra.
- `linha[0]` deve ser o caractere `'2'`.
- `strlen(linha) != 44` exige o tamanho completo do registro.
- `%zu` mostra o tamanho como `size_t`.
- O limite é conferido antes de salvar um novo boleto.
- `free` libera a memória e `fclose` fecha o arquivo em caso de erro.

## 10. Separação dos campos do boleto

**Linhas 200–219**

```c
Boleto atual;
memset(&atual, 0, sizeof(Boleto));

strncpy(atual.cliente, linha + 1, 5);
atual.cliente[5] = '\0';

strncpy(atual.conta, linha + 6, 6);
atual.conta[6] = '\0';

strncpy(atual.num_boleto, linha + 12, 8);
atual.num_boleto[8] = '\0';

strncpy(atual.data_vencimento, linha + 20, 8);
atual.data_vencimento[8] = '\0';

strncpy(atual.data_pagamento, linha + 28, 8);
atual.data_pagamento[8] = '\0';

strncpy(atual.valor_pago_str, linha + 36, 8);
atual.valor_pago_str[8] = '\0';
```

- `Boleto atual` declara uma estrutura temporária.
- `memset` inicializa todos os bytes dela com zero.
- `strncpy` copia uma quantidade limitada de caracteres.
- `linha + 1` começa no campo cliente.
- `linha + 6` começa no campo conta.
- `linha + 12` começa no número do boleto.
- `linha + 20` começa na data de vencimento.
- `linha + 28` começa na data de pagamento.
- `linha + 36` começa no valor pago.
- Os caracteres `'\0'` são terminadores das strings.

## 11. Validação dos campos do boleto

**Linhas 222–270**

```c
if (!apenas_digitos(atual.cliente)) {
    char msg[120];
    sprintf(msg, "Linha %d invalida: campo CLIENTE deve conter apenas numeros.", num_linha);
    free(boletos);
    fclose(f_in);
    erro_remessa(msg);
}

if (!apenas_digitos(atual.conta)) {
    char msg[120];
    sprintf(msg, "Linha %d invalida: campo CONTA deve conter apenas numeros.", num_linha);
    free(boletos);
    fclose(f_in);
    erro_remessa(msg);
}

if (!apenas_digitos(atual.num_boleto)) {
    char msg[120];
    sprintf(msg, "Linha %d invalida: campo NUM_BOLETO deve conter apenas numeros.", num_linha);
    free(boletos);
    fclose(f_in);
    erro_remessa(msg);
}

if (!data_valida(atual.data_vencimento)) {
    char msg[120];
    sprintf(msg, "Linha %d invalida: DATA_VENCIMENTO ('%s') nao e uma data valida.",
            num_linha, atual.data_vencimento);
    free(boletos);
    fclose(f_in);
    erro_remessa(msg);
}

if (!data_valida(atual.data_pagamento)) {
    char msg[120];
    sprintf(msg, "Linha %d invalida: DATA_PAGAMENTO ('%s') nao e uma data valida.",
            num_linha, atual.data_pagamento);
    free(boletos);
    fclose(f_in);
    erro_remessa(msg);
}

if (!apenas_digitos(atual.valor_pago_str)) {
    char msg[120];
    sprintf(msg, "Linha %d invalida: VALOR_PAGO deve conter apenas numeros.", num_linha);
    free(boletos);
    fclose(f_in);
    erro_remessa(msg);
}
```

- Cada bloco usa `!` para identificar uma validação inválida.
- Cliente, conta, boleto e valor devem conter somente dígitos.
- Vencimento e pagamento devem ser datas válidas no formato `AAAAMMDD`.
- As mensagens incluem o número da linha atual.
- Em caso de falha, a memória e o arquivo são liberados antes do encerramento.

**Linhas 272–278**

```c
atual.valor_pago = atoll(atual.valor_pago_str);
atual.processado = 0;

boletos[total_boletos] = atual;
total_boletos++;
num_linha++;
```

- `atoll` converte o valor textual em `long long`.
- `processado = 0` indica que o boleto ainda não foi escrito.
- `boletos[total_boletos]` guarda o boleto na próxima posição disponível.
- `total_boletos++` aumenta a quantidade armazenada.
- `num_linha++` passa para a próxima linha física.

## 12. Obtenção da data atual

**Linhas 282–295**

```c
fclose(f_in);

time_t t = time(NULL);
struct tm *tm_info = localtime(&t);
if (!tm_info) {
    free(boletos);
    erro_operacional("Falha ao obter a data atual do sistema.");
}

char data_geracao[9];
sprintf(data_geracao, "%04d%02d%02d",
        tm_info->tm_year + 1900,
        tm_info->tm_mon + 1,
        tm_info->tm_mday);
```

- `fclose(f_in)` fecha o arquivo de remessa.
- `time(NULL)` obtém o horário atual.
- `localtime` converte o horário para data local.
- `tm_year + 1900` transforma o ano no formato completo.
- `tm_mon + 1` transforma o mês de 0–11 para 1–12.
- `tm_mday` contém o dia do mês.
- `%04d` usa pelo menos 4 dígitos para o ano.
- `%02d` usa pelo menos 2 dígitos para mês e dia.

## 13. Criação dos arquivos por cliente

**Linhas 297–316**

```c
for (int i = 0; i < total_boletos; i++) {
    if (boletos[i].processado) continue;

    char cliente_atual[6];
    strcpy(cliente_atual, boletos[i].cliente);

    char nome_arquivo[64];
    sprintf(nome_arquivo, "%s_%s.txt", data_geracao, cliente_atual);

    FILE *f_out = fopen(nome_arquivo, "w");
    if (!f_out) {
        free(boletos);
        erro_operacional("Falha ao criar arquivo de retorno.");
    }

    if (fprintf(f_out, "1%s\n", data_geracao) < 0) {
        fclose(f_out);
        free(boletos);
        erro_operacional("Falha ao escrever cabecalho no arquivo de retorno.");
    }
```

- O primeiro `for` percorre todos os boletos.
- Boletos já processados são ignorados.
- `cliente_atual` guarda o cliente que está sendo tratado.
- `strcpy` copia o código do cliente.
- `sprintf` monta o nome do arquivo.
- `fopen(..., "w")` cria ou substitui o arquivo.
- `fprintf(..., "1%s\n", ...)` escreve o cabeçalho do arquivo de retorno.
- `< 0` indica erro de escrita.

**Linhas 318–347**

```c
int cont_boletos_cliente = 0;
long long soma_valor_cliente = 0;

for (int j = i; j < total_boletos; j++) {
    if (!boletos[j].processado &&
        strcmp(boletos[j].cliente, cliente_atual) == 0) {
        if (soma_valor_cliente > 9999999999LL - boletos[j].valor_pago) {
            fclose(f_out);
            free(boletos);
            char msg[150];
            sprintf(msg,
                    "Soma do VALOR_TOTAL para o cliente %s ultrapassa 10 digitos.",
                    cliente_atual);
            erro_remessa(msg);
        }

        if (fprintf(f_out, "2%s%s%s%s\n",
                    boletos[j].conta,
                    boletos[j].num_boleto,
                    boletos[j].data_pagamento,
                    boletos[j].valor_pago_str) < 0) {
            fclose(f_out);
            free(boletos);
            erro_operacional("Falha ao escrever registro de boleto no arquivo de retorno.");
        }

        cont_boletos_cliente++;
        soma_valor_cliente += boletos[j].valor_pago;
        boletos[j].processado = 1;
    }
}
```

- `cont_boletos_cliente` conta os boletos de um cliente.
- `soma_valor_cliente` guarda a soma dos valores pagos.
- O segundo `for` procura outros boletos do mesmo cliente.
- `strcmp` retorna `0` quando os códigos de cliente são iguais.
- `9999999999LL` define o limite máximo do valor total.
- Se a soma ultrapassar esse limite, o programa registra erro de remessa.
- `fprintf` escreve o identificador `2` e os quatro campos de retorno.
- `cont_boletos_cliente++` aumenta a quantidade.
- `+=` adiciona o valor à soma.
- `processado = 1` impede que o boleto seja colocado novamente.

## 14. Rodapé e finalização

**Linhas 349–363**

```c
if (fprintf(f_out, "3%06d%010lld\n",
            cont_boletos_cliente, soma_valor_cliente) < 0) {
    fclose(f_out);
    free(boletos);
    erro_operacional("Falha ao escrever rodape no arquivo de retorno.");
}

if (fclose(f_out) != 0) {
    free(boletos);
    erro_operacional("Falha ao fechar arquivo de retorno.");
}
```

- `fprintf` escreve o registro de rodapé identificado por `3`.
- `%06d` garante 6 dígitos para a quantidade.
- `%010lld` garante 10 dígitos para o valor total.
- `fclose(f_out) != 0` verifica falha ao fechar o arquivo.
- A memória é liberada se ocorrer algum erro.

**Linhas 361–364**

```c
    free(boletos);
    printf("Processamento concluido! Arquivos de retorno gerados com sucesso.\n");
    return 0;
}
```

- `free(boletos)` devolve ao sistema a memória usada pelo vetor.
- `printf` informa que o processamento terminou.
- `return 0` indica execução concluída com sucesso.
- `}` encerra a função `main`.
