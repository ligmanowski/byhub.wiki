2.1 Analisar GMOD Cloud
	Realizamos o levantamento dos componentes do GMOD Cloud. Por componente consideremos cada software da suíte e suas respectivas versões, depois selecionamos aqueles necessários para a criação de um banco de dados biológicos com capacidade de visualização e anotação de genomas, além de servir como ferramenta de divulgação dos trabalhos da comunidade de pesquisadores. Para o cálculo da complexidade de manutenção da infraestrutura do GMOD Cloud foi realizado o mapeamento de todas as dependências de cada um dos seus componentes. Os resultados foram compilados na forma de um quadro.
2.2 Tabelar as dependências
Para listar os pacotes de dependências usamos a ferramenta apt da distribuição linux Ubuntu e exportamos os resultados para arquivos de texto. Após criadas as listas de pacotes para todos os componentes do passo 1 criamos uma aplicação C# que iterava por todos os arquivos gerados e listava as relações no formato CSV (comma separated values). Esse mesmo sistema C# atribuí um peso a cada relação considerando o número de vezes que o pacote aparece relacionado, ou seja, um pacote que é usado por mais componentes tem peso maior que outro usado menos vezes.

2.3 Gerar grafo
Para o presente trabalho, usamos a ferramenta online e gratuita Google Fusion Tables (“Google Fusion Tables,” n.d.). Cada biblioteca de software foi representada como um nó dentro da rede e a dependência entre duas bibliotecas era simbolizada por uma aresta direcional (a origem é quem depende em direção à dependência). O arquivo CSV gerado após o passo 2 foi importado no Google Fusion Tables e os pacotes foram agrupados na forma de um grafo usando a ferramenta. 
2.4 Selecionar
Há dois tipos de nós no grafo gerado: aplicações e pacotes. Os primeiros representam softwares em si, enquanto que os demais são bibliotecas das quais as aplicações dependem e usam funcionalidades. Por essa distinção entre os nós, há três tipos de arestas no grafo de dependência: aplicação-aplicação, aplicação-biblioteca e por fim biblioteca-biblioteca. A combinação de uma aplicação qualquer com uma aplicação de banco de dados não foi tratada como dependência e sim como integração, por isso não se vê nos grafos uma aresta representando essa relação.
O número de arestas conectadas a um mesmo nó foi considerado fator que define a importância desse elemento dentro da rede. Se uma biblioteca de software falha, o componente que depende dela fica comprometido. Essa análise é importante, pois sistemas que usam um mesmo pacote podem exigir versões diferentes desse. 
2.5 Propor solução
Após avaliar os nós e arestas selecionados pelo passo 4, desenhamos arquiteturas que possuíssem os mesmos componentes, ou que executassem a mesma funcionalidade. Para isso, cada um dos elementos analisados no passo 1 e considerados indispensáveis para o funcionamento do portal foram revisados e comparados com alternativas. Os critérios de avaliação seguiram a tabela abaixo.
 

Critério	Descrição	Score
1.	Ferramentas para desenvolvimento integrado (IDE)	Programa de computador que reúne características e ferramentas de apoio ao desenvolvimento de software.	10
2.	Integração com outras ferramentas	Capacidade de interagir com outras ferramentas. Foram consideradas com score 10 todos que possuem integração embarcada ou que salvam suas informações em banco de dados e 0 as que não possuíam ou integravam via arquivo.	10
3.	Atualização para novas versões	Possibilidade de atualizar para versão mais recente	10
4.	Escalável e distribuído	Facilidade de expansão e distribuição, ferramentas. Aplicações e APIs web receberam 5 as demais 0. Se dependentes de uma versão de servidor web que tenha encerrado seu suporte também recebem 0.	5
5.	Fácil de replicar	Facilidade na instalação e disponibilização. Aplicações e APIs web receberam 5 as demais 0. Se dependentes de uma versão de servidor web que tenha encerrado seu suporte também recebem 0.	5
6.	Baixo consumo computacional	O custo computacional foi avaliado a partir da documentação do próprio produto. Quando a informação estava indisponível o score era considerado 0.	5
7.	Custo para manter (tempo x dinheiro)	Informações conseguidas no site da comunidade que mantém o componente. Quando a informação estava indisponível o score era considerado 0.	2
8.	Documentação	Medido pela quantidade de documentos disponíveis no site do aplicativo.	2
9.	Tamanho da comunidade	Informações conseguidas no site da comunidade que mantém o componente. Quando a informação estava indisponível o score era considerado 0.	2

Os componentes receberam scores seguindo os critérios de seleção e as soluções que apresentassem resultados inferiores eram descartadas (a pontuação seguiu a seguinte métrica muito importante = 10, importante = 5, pouco importante = 2 e caso não apresentasse a característica recebia score = 0). A soma dos resultados das nove características avaliadas gerava o score do componente.
Os aspectos analisados compõem três categorias: tempo de desenvolvimento, escalabilidade (ou capacidade de replicação) e manutenção. Para o primeiro foram consideradas as características de ferramentas de desenvolvimento integradas às tecnologias, a capacidade de integração com outros aplicativos e a possibilidade de atualizar para novas versões. No segundo capacidade de ser escalável e distribuído, fácil de replicar e de baixo consumo computacional. Por fim, o custo para realizar a manutenção – tempo, mão de obra e custos financeiros – a qualidade e a disponibilidade de documentação sobre a tecnologia e o tamanho da comunidade que a suporta. Como todas as tecnologias consideradas são livres e com código aberto, o tamanho da comunidade é importante, pois ajuda a estimar a capacidade da ferramenta ser mantida e melhorada. 
2.6 Comparar
A cada iteração de design de arquitetura repetimos os passos entre 2.2 e 2.5, gerando um novo grafo e analisando a complexidade da nova proposição. Descartamos aqueles que apresentavam grafos mais complexos e as arquiteturas que contivessem scores totais (soma dos scores de cada componente da proposição) baixos.

2.7 Implementar
Por fim implementamos a solução que apresentou o grafo com o menor número de arestas entre os principais nós da solução, mas que manteve as funcionalidades de um MOD - banco de dados biológico, visualização e anotação de genomas – e ainda possuísse um score alto.
