#Observação: usei a fonte remota do Google Fonts (Roboto).

1.Que valores de font-family, font-size e line-height o parágrafo .resumo herda nesta prática? Como o tamanho próprio de .apresentacao afeta o cálculo de sua altura de linha?

Resposta: 
O parágrafo de classe .resumo herda font-family: Arial, Helvetica, sans-serif; font-size: 1rem; line-height: 1.6.
O elemento de classe .apresentacao afeta sua altura de linha utilizando font-size: 1.125rem; modificando proporcionalmente em relação ao tamanho da fonte raiz.

2.Por que a abreviação font pode remover um itálico anterior?

Resposta: Porque a abreviação font redefine as subpropriedades omitidas para seus valores iniciais.

3.Qual a diferença entre white-space, overflow-wrap e text-overflow? Cite a amostra em que aplicou cada uma.

Resposta:
white-space: controla como os espaços, quebras de linha e o texto são tratados. Aplicado na amostra de classe .mensagem-pre;
overflow-wrap: controla se uma palavra muito longa pode ser quebrada para evitar ultrapassar o elemento. Aplicado na amostra de classe .codigo-longo;
text-overflow: controla como o texto excedente é indicado quando não cabe na área disponível. Aplicado na amostra de classe .titulo-curto;

4.O que mudou entre inline, block e inline-block nas dimensões das três amostras? Qual a diferença entre display: none e visibility: hidden?

Resposta: No inline os elementos ficaram lado a lado na mesma linha com o widht e o height se ajustando conforme o conteúdo, no block os elementos ocuparam uma linha cada com o widht e o height podendo ser ajustados e no inline-block os elementos ficaram lado a lado na mesma linha com o eidht e o height podendo ser ajustados.
O display:none esconde o elemento e ele não ocupa o espaço, já o visibility: hidden esconde o elemento, mas ele continua ocupando o espaço.


5.Escolha sua sombra de cartão e identifique deslocamentos, desfoque, propagação e cor. Por que essa sombra não substitui a margem nem o foco de teclado?

Resposta: 
- Deslocamento horizontal: 0px;
- Deslocamento vertical: 6px;
- Desfoque: 8px;
- Propagação: 2px;
- Cor: rgb(146, 175, 255).

A sombra não substitui a margem nem o foco do teclado, pois é apenas visual, não acrescenta espaço entre elementos e não interfere no foco do teclado.