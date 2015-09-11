## Processo de preparação dos dados usando QGis (versão 10.1):
Obs. : Usado como exemplo dado de desmatamento 

* **Etapa 1** - Recortar os polígonos de desmatamento (dado original) com base no limite municipal;
 * Usar ferramenta "Cortar" (Vetor - Geoprocessamento - Cortar). Definir como camada de entrada o limite municipal.

* **Etapa 2** - Calcular área de desmatamento (Km²);
 * Passo 1 - separar os polígonos de desmatamento dentro de cada município, utilizando a ferramenta "Multiparte para partes simples", (Vetor - Geometrias). 
 * Passo 2 - abrir novo projeto com projeção adequada ao cálculo de área. Clicar em "Propriedades do Projeto - SRC - Habilitar". Definir o SRC "South Albers Equal Area". Após esse passo, adicionar o dado (camada) de desmatamento.
 * Passo 3 - abrir tabela de atributos do dado, clicar em 'Abrir Calculadora de Campo". Ir em "Criar um novo campo", nomear como DESMAT_KM2, tipo do campo "Decimal", precisão "2". Em "Funções", clicar em "Geometria - $area". Na expressão criada, complementar dividindo por 1.000.000.

Obs. : Após finalizado a etapa 2, lembrar de abrir novo projeto para etapa 3, em função da projeção (ao adicionar novamente o dado, permanecerá a projeção original do dado)

* **Etapa 3** - Fazer a junção do dado de desmatamento com o limite municipal;
 * Usar ferramenta "Unir atributos por localização" (Vetor - Gerenciar dados). Definir como "Camada Alvo" o limite municipal, como "Sumário de atributo" a opção "Tomar sumário de feições intersectantes (Soma). Na "Tabela de Saída", marcar a opção "Manter todos os registros".

* **Etapa 4** - Finalizando com edição da tabela de atributos;
 * Caso haja informações "Null" na coluna da área de desmatamento, usar o plugin "MultiEdit" (Vetor - Peinocampo) para substituir a informação por "0".
 * Para renomear a tabela e os fields (colunas), usar o plugin "Table Manager" (Vetor - Table Manager).

