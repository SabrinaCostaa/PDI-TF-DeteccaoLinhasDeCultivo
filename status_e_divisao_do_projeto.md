# Status do Projeto e Divisão de Tarefas — Detecção de Linhas de Cultivo (PDI)

Este documento consolida o progresso atual do trabalho final da disciplina de **Processamento Digital de Imagens (PDI)**, utilizando o dataset **CRDLD v3.0** (`JunfengGaolab/CropRowDetection`), e organiza as entregas e responsabilidades entre os **três integrantes** do grupo.

---

## 1. Visão Geral do Progresso Atual

- **Dataset definido e padronizado:** 15 imagens RGB (`1280 × 720 px`, `Imagem_0.png` a `Imagem_14.png`), abrangendo culturas de milho (`maize`, 8 amostras) e beterraba-açucareira (`sugar_beet`, 7 amostras), cada uma com **5 linhas anotadas** no *ground truth*.
- **Critérios de avaliação estabelecidos:**
  - Qualidade e consistência da segmentação vegetação/solo sem ajuste manual por imagem.
  - Justificativa técnica das escolhas de PDI (espaços de cor, índices de vegetação, filtragem, thresholding e morfologia).
  - Métricas quantitativas frente ao *ground truth* (erro angular $\Delta\theta$, deslocamento transversal em pixels e taxa de detecção/precisão de linhas) e estudos de ablação.
- **Pipeline base (Frente 1) implementado e documentado:** carregamento, exportação de anotações, análise de histogramas em múltiplos espaços de cor, geração de mapas de vegetação e pré-processamento entregues com interface padronizada (`uint8`, faixa `[0, 255]`).

---

## 2. Divisão de Responsabilidades e Status por Integrante

### Integrante 1 — Dados, Análise de Espaços de Cor, Índices de Vegetação e Pré-processamento
*Status: **Concluído (base experimental e interface de entrega prontas)***

- **Curadoria e Rastreabilidade (`Etapa 2`):**
  - Organização do subconjunto estratificado de 15 imagens categorizadas em 4 níveis de dificuldade (Baixa, Baixa–Média/Média, Alta e Muito Alta), cobrindo cenários com baixa iluminação, falhas nas fileiras, trilhas de pneu, curvatura, brilho especular, sombras frontais e infestação de ervas daninhas.
  - Implementação do loader `src/loader.py` e do exportador `src/export_annotations.py`, gerando a tabela de rastreabilidade (`rastreabilidade_imagens.md`, `.csv` e `.json`) e convertendo as anotações originais para o formato padronizado `ground_truth_linhas.json` (coordenadas `0-based` `[x, y]`, direção base $\rightarrow$ horizonte).
- **Análise de Espaços de Cor e Índices de Vegetação (`Etapa 3`):**
  - Implementação do módulo `src/color_histograms.py` para análise comparativa dos canais em **RGB**, **HSV** e **CIE Lab**, avaliando o impacto de sombras e a separabilidade estatística (critério de Fisher) entre a faixa das fileiras e o fundo.
  - Implementação do módulo `src/vegetation_indices.py` para cálculo em ponto flutuante (`float32`) do índice **ExG** (*Excess Green*, $\text{ExG} = 2g - r - b$) e extração do canal **`Lab -a*`** (e componentes HSV), com funções explícitas de normalização (`minmax`, `percentile`, `fixed`) para `uint8` (`[0, 255]`).
- **Pré-processamento e Interface de Integração (`Etapa 4`):**
  - Implementação do módulo `src/preprocessing.py` comparando filtros espaciais de suavização (**Gaussiano** e **Mediana**) e técnicas de realce de contraste (**Equalização de Histograma** e **CLAHE**).
  - Entrega da função padronizada `preprocess_image(image_bgr, config)` retornando a matriz `processed_u8` (`720 × 1280`, `uint8`, `[0, 255]`) para consumo direto da etapa de segmentação.

---

### Integrante 2 — Segmentação (Thresholding) e Morfologia Matemática
*Status: **Em andamento / Próxima etapa do pipeline***

- **Consumo da Entrada Padronizada:**
  - Receber os mapas pré-processados (`processed_u8`, `uint8` `[0, 255]`) gerados pela pipeline do Integrante 1 (testando principalmente as variantes baseadas em `lab_neg_a` e `exg`).
- **Segmentação Binária (Limiarização Global vs. Local):**
  - Implementar e comparar **limiarização global automática pelo método de Otsu** (maximização da variância entre classes) e **limiarização adaptativa local** (variando tamanho de janela `block_size` e constante `C`).
  - Avaliar o comportamento de cada método nos cenários críticos do subconjunto (sombras projetadas e brilho especular na `Imagem_13`, sombra frontal na `Imagem_14`, baixa luz/palhada na `Imagem_0` e `Imagem_1` e ervas daninhas na `Imagem_12`).
- **Refinamento com Morfologia Matemática:**
  - Aplicar operações morfológicas (**abertura** para remover ruídos isolados de solo/daninhas esparsas e **fechamento** para conectar falhas dentro da mesma fileira de cultivo), testando diferentes formatos e tamanhos de elementos estruturantes.
- **Entrega para o Integrante 3:**
  - Fornecer as máscaras binárias limpas (`0` e `255`, `uint8`) e os painéis visuais de ablação (Otsu vs. Adaptativo; com vs. sem Morfologia) para extração das retas e composição do relatório.

---

### Integrante 3 — Extração Geométrica das Linhas, Avaliação contra Ground Truth e Consolidação
*Status: **Em andamento / Integração final***

- **Extração das Linhas de Cultivo:**
  - Receber a máscara binária refinada pelo Integrante 2 e extrair as linhas de cultivo por meio de técnicas geométricas (como Transformada de Hough, fatiamento horizontal com centroides de componentes conexas ou ajuste de retas/regressão robusta considerando a convergência em perspectiva).
  - Gerar visualizações finais sobrepondo as linhas detectadas e o *ground truth* sobre as imagens originais.
- **Avaliação Quantitativa contra o Ground Truth:**
  - Utilizar o arquivo `data/annotations/ground_truth_linhas.json` exportado pelo Integrante 1 para calcular as métricas objetivas nas 15 imagens:
    - Erro angular médio ($\Delta\theta$) entre linhas estimadas e anotadas.
    - Deslocamento transversal em pixels ao longo da altura da imagem.
    - Taxa de acerto / precisão e recall das 5 fileiras por imagem.
- **Integração End-to-End e Documentação Final:**
  - Consolidar o script/notebook unificado rodando o fluxo completo de ponta a ponta sem ajuste manual por imagem.
  - Organizar o relatório técnico final e estruturar a apresentação com os resultados comparativos, estudos de ablação e análise de falhas.

---

## 3. Pontos de Sincronização Entre as Frentes

1. **Integrante 1 $\rightarrow$ Integrante 2:** Entrega de `result.processed_u8` (`np.ndarray`, `shape=(720, 1280)`, `dtype=uint8`, valores em `[0, 255]`) via `src.preprocessing.preprocess_image`.
2. **Integrante 1 $\rightarrow$ Integrante 3:** Entrega de `data/annotations/ground_truth_linhas.json` (5 polilinhas por imagem em coordenadas `0-based` `[x, y]`, base $\rightarrow$ horizonte) e da tabela `rastreabilidade_imagens.csv/.json`.
3. **Integrante 2 $\rightarrow$ Integrante 3:** Entrega das máscaras binárias segmentadas (`shape=(720, 1280)`, `dtype=uint8`, valores `{0, 255}`) para extração das retas e cálculo das métricas finais.