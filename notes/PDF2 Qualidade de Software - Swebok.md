# 1. Perspectiva Histórica da Qualidade

- **Antiguidade:** Os egípcios criaram o **cúbito** (medida com base no braço do faraó) há mais de 4000 anos. Quem errasse nas medições ia de vala. Essas medidas extremas fizeram as pirâmides terem precisões de cerca de 0,05%.
- **Revolução Industrial:** Marca o início das grandes produções, onde eficiência virou algo importante para a sobrevivência da indústria.
- **Controle Estatístico:** Estavam tendo muitos B.O. em relação a qualidade na década de 1920, por isso, em 1931, um mano criou os diagramas de controle para monitorar médias e limites de tolerância. 
- **Pós-Guerra e Japão:** Depois do povo se matar, surgiu a **ISO** e a **ABNT** (que infernizam nossas vidas até hoje). O Japão foi um dos maiores contribuidores da época com ferramentas fundamentais. (Compensar o estrago que fizeram).

# 2. A Crise do Software e a Complexidade

Mesma história de todos os semestres, o tempo passou, o hardware evoluiu, os programadores nem tanto, a documentação menos ainda, até que chegou um ponto de chega com a **Conferência de NATO (1968)** onde o termo **Engenharia de Software** começou a existir para tratar de todos esses problemas.

Outro ponto a considerar, é que diferente de outras engenharias, o software possui fatores desconhecidos que podem surgir do nada ou mudar de uma sprint para outra. A volatilidade dos requisitos é o que mais afeta os projetos de forma negativa.

# 3. Qualidade como Função de Requisitos

Pelo que o pdf diz, tem algumas formas de avaliar a qualidade através de modelos matemáticos:

- **Definição de Crosby:** "Qualidade é conformidade aos requisitos".
- **Fórmulas:**
	- Qualidade é uma função dos requisitos: $$qualidade = f(requisitos)$$
	- Pode ser medida pela distância entre o que foi observado e o que foi especificado: $$qualidade = ||observado - especificado||$$
	- Deve-se considerar o erro de medição ($\epsilon$): $$qualidade = ||observado - especificado + \epsilon||$$
# 4. Distinção Técnica: Defeito vs Falha

- **Defeito:** Uma perfeição que está diretamente no produto (tipo uma linha de código incorreta).
- **Falha:** O resultado errado ou comportamento anormal causado por um defeito ou condição inesperada.
- **Isolamento e Estabilização:** Isolar uma imperfeição significar determinar sobre quais condições exatas ela ocorre. Estabilizar significa reduzir a frequência dessas falhas através de correções.

> O resto é coisa de caso de estudo e coisas do Swebok, aqui eu skipei.