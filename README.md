# Sudoku por coloração de grafos
 
Atividade 4: Sudoku. Aluno(a): Luis Fernando Comparini de Abreu Data: 17/12/2026
 
Aplicativo web em um único arquivo (`index.html`, JavaScript puro, sem dependências). Funciona no computador e no celular.
 
## Como usar
1. Escolha a quantidade de pistas (17 a 81) e clique em **Gerar tabuleiro**.
2. Clique em **Resolver** para colorir o grafo. A página mostra tentativas, tempo e validação.
3. Outros recursos: jogo manual (toque numa célula e digite), **Animar** (passo a passo com retrocessos), **Verificar unicidade**, **Ver como cores**, comparação entre DSATUR e sequencial, e a aba **Grafo** com os 81 vértices e 810 arestas.
 
## Relatório resumido
**Representação.** O tabuleiro é um grafo G = (V, E) com 81 vértices (células). Dois vértices são adjacentes quando as células estão na mesma linha, coluna ou bloco 3×3. Cada vértice tem grau 20, logo |E| = 81·20/2 = 810. Os números 1 a 9 são as cores e as pistas são vértices já coloridos.
 
**Geração.** O grafo vazio é colorido com DSATUR e ordem aleatória de cores, gerando uma solução completa. Depois as posições das pistas são sorteadas e o resto vira zero. Assim o tabuleiro sempre tem pelo menos uma solução. A unicidade não é garantida, e o botão Verificar unicidade conta soluções até achar a segunda.
 
**Algoritmo.** DSATUR com backtracking: escolhe o vértice com menos cores disponíveis (desempate pelo maior número de vizinhos sem cor), testa as cores livres e volta atrás quando algum vértice fica sem opção. A versão sequencial, sem heurística, serve de comparação. Há um limite de 3 milhões de tentativas para não travar a página.
 
**Validação.** Ao final, confere-se que nenhuma das 810 arestas liga cores iguais e que todas as pistas mantêm a cor original. O tempo é medido com `performance.now()`.
