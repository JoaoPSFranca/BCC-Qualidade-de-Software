# 1.  Garantia de Qualidade vs Controle de Qualidade

Existe uma distinção entre gestão organizacional e execução técnica:

- **Garantia de Qualidade (SQA):** Tem o objetivo de garantir que o produto final vai ficar como o planejado. Avalia a eficácia e a completitude das atividades de controle.
- **Controle de Qualidade:** Faz basicamente a mesma coisa que o outro, só que durante o desenvolvimento precisa garantir que cada artefato vai satisfazer os requisitos específicos. 

# 2. Verificação e Validação (V&V)

- **Verificação:** "Estamos construindo o produto corretamente?". Literalmente fica *verificando* os requisitos de qualidade a cada fase e vê se estão sendo cumpridos. Garante consistência. Foca no processo.
- **Validação:** "Estamos construindo o produto certo?". Garante que atenda as necessidades reais que serão usadas pelo cliente. Foca no produto final.

# 3. Revisões e Inspeções (Técnica Estática)

Apontam melhorias e confirma a qualidade de um artefato sem executar o código. 

- **Tipos de Revisão:** Podem ser informais, com discussões rápidas, ou formais, através de inspeções seguidas por procedimentos rígidos.
- **Revisão Técnica Formal (RTF):** Reunião planejada de 3 a 5 pessoas, com duração inferior a 2 horas, focada em uma pequena parte do software para maximizar a detecção de erros.
- **Diretrizes da RTF:** deve-se revisar o produto, limitar debates excessivos e utilizar checklists específicas.
- **Checklists:** Ferramentas que guiam o revisor na busca por omissões de funcionalidade, inconsistências, ambiguidades e fatos incorretos no domínio.

# 4. Teste de Software (Técnica Dinâmica)

Se trata de um teste que roda o programa e procura por defeitos, porém, passar no teste não significa que não há erros.

Para mitigar o conflito, recomenda-se uma equipe independente que se envolva desde a especificação para planejar os procedimentos de teste.

Após os testes, caso seja revelado um erro, abrem-se as portas para o **Debug**, que serve para encontrar o motivo do erro. Entre as abordagens do debug, podemos citar:
- **Força-Bruta:** listagens de memória e instruções de `print`, não muito eficiente.
- **Backtracking:** rastrear o código do ponto de quebra até o início, bom em alguns casos. 
- **Eliminação de Causa:** formula hipóteses e tenta refutá-las.

# 5. Estratégia e Fases de Teste

Existe um hierarquia entre os testes para acompanhar o ciclo de vida do desenvolvimento, sendo ela:

1. **Teste de Unidade:** Foca em módulos individuais. 
2. **Teste de Integração:** Verifica a interação entre módulos. Podendo ser incremental ou não (testando tudo de uma vez).
3. **Teste de Validação:** Verifica se o software atende os requisitos funcionais e de desempenho. Inclui testes **Alfas** e **Betas**.
4. **Teste de Sistema:** Testa o software integrado ao hardware e outros elementos.

# 6. Técnicas e Critérios de Teste

O projeto de casos de teste é o método preguiçoso, maior chance de encontrar erro com o mínimo de esforço.

## 6.1. Técnica Funcional (Caixa Preta)

Foca na especificação e não no código, analisa as entradas e as saídas para ver se estão realmente certas.

- **Particionamento em classes de equivalência:** divide o domínio de entrada em classes válidas e inválidas para reduzir o número de testes.
- **Análise de valor limite:** Seleciona os valores nas fronteiras das classes, onde a probabilidade de erro é maior. Usa o limite superior e inferior.

## 6.2. Técnica Estrutural (Caixa Branca)

Deriva requisitos a partir da implementação do código, busca entender o fluxo de ações para achar incongruências.

- **Fluxo de Controle:** Utiliza Grafos de Fluxo para entender o programa, onde cada nó representa uma sequência de instruções e cada arco representa uma ligação entre as instruções. Critérios: 
	- **Todos-Nós:** Faz vários testes para testar todos os nós.
	- **Todos-Arcos:** Mesma coisa mas para testar todos os arcos.
- **Fluxo de Dados:** Analisa associações entre onde uma variável é definida (atribuição) e onde ela é usada (**c-uso** para cálculos ou **p-uso** para controle).

# 7. Análise de Mutantes (Técnica baseada em Erros)

1. **Geração de Mutantes:** Criam-se versões ligeiramente modificadas do programa original (ex: trocar `>` por `>=`) usando operadores de mutação que simulam erros típicos. (Isso gera muita coisa, impossível fazer na mão).
2. **Execução:** O programa original e os mutantes são executados com os mesmos casos de teste.
3. **Status do Mutante:**
	- **Morto:** O teste revelou a diferença entre o mutante e o original (o teste é bom).
	- **Vivo:** o teste não conseguiu distinguir as versões.
	- **Equivalente:** O mutante tem o mesmo comportamento do original para qualquer entrada (deve ser excluído do cálculo).
4. **Escore de Mutação ($ms$):** É a métrica de eficácia dos testes, variando de 0 a 1: $$ms(P,T) = \frac {DM(P,T)} {M(P) - EM(P)}$$
	- Onde $DM$ são os mutantes mortos, $M$ o total gerado, $EM$ os equivalentes, $P$ o programa original e $T$ o conjunto de testes que está sendo aplicado. Quanto mais próximo de 1, melhor o conjunto de testes. Ferramentas como o Proteum apoiam essa atividade para programas em linguagem C.

# 8. Critério de McCabe (Caixa Branca)

O Critério de McCabe visa mensurar a complexidade de um software a partir da contagem do número de caminhos independentes que ele pode executar. 

O **caminho independente** é definido como qualquer caminho ou fluxo de execução que apresenta, pelo menos, uma nova condição (desvio de fluxo) ou um novo conjunto de comandos que ainda não foram exercitados por outros caminhos.

## 8.1. Complexidade Ciclomática $V(G)$

A **Complexidade Ciclomática** é a métrica central do critério. Existem 3 formas matemáticas de calculá-la a partir de um Grafo de Fluxo de Controle (GFC):

1. Pelas Regiões do Grafo: $$V(G) = R$$
	*Onde R é o número de regiões delimitadas no grafo (incluindo região externa)*

2. Pelas arestas e nós: $$V(G) = E - N + 2$$
	*Onde $E$ é o número de arestas e $N$ é o número de nós.*

3. Pelos Nós Predicados:  $$V(G) = P + 1$$
	*Onde $P$ é o número de **nós-predicados** (nós que possuem condições de desvio). Só é válido se os nós-predicados tiverem, no máximo, duas arestas saindo.*

> Regiões são "áreas fechadas", por exemplo, no grafo do exercício do Enade, o "espaço fechado" que os nós 1, 2 e 3 fazem, é definido como uma região.
> 
> ![[Pasted image 20260408012514.png]]

> Nós-predicados são nós que causam uma divisão no código, ou seja, nós que fazem o código tomar mais de 1 caminho diferente (como ifs, fors e por ai vai). No caso do exercício, temos a exemplo os nós 1, 3 e 5.
>
> Em casos como o Switch-Case que gera mais de duas arestas saindo do mesmo nó, ele ainda sim é um nó predicado, mas não funciona para a fórmula de $V(G) = P + 1$.
