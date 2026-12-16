# Detecção de Linhas de Cultivo — Processamento Digital de Imagens

Trabalho Final da disciplina de **Processamento Digital de Imagens (PDI)** focado na análise e detecção de linhas de cultivo em imagens agrícolas reais, contemplando diferentes culturas, estágios de crescimento e condições adversas de campo.

---

## Estrutura de Pastas do Projeto

Até o momento, o repositório está organizado da seguinte forma:

```text
PDI-TF-DeteccaoLinhasDeCultivo/
├── README.md                        # Documentação geral do projeto
├── .gitignore                       # Arquivos e pastas locais ignorados pelo Git
├── .venv/                           # Ambiente virtual Python (local, não versionado)
├── Dataset/                         # Repositório base do dataset (local, não versionado)
│   └── CropRowDetection/            # Clone do CRDLD v3.0 (JunfengGaolab/CropRowDetection)
└── data/
    ├── rastreabilidade_imagens.md   # Tabela completa de rastreabilidade das 15 imagens
    ├── raw/                         # 15 imagens brutas padronizadas (Imagem_0.png a Imagem_14.png)
    └── processed/                   # Saídas processadas dos experimentos (em preparação)
```

### O que cada pasta contém

- **`data/raw/`**: armazena as **15 imagens RGB selecionadas** (`Imagem_0.png` até `Imagem_14.png`), em formato `.png` e resolução **1280 × 720 px**, sendo **8 imagens de milho** (`maize`) e **7 imagens de beterraba-açucareira** (`sugar_beet`). Os arquivos foram renomeados para um padrão sequencial simples para facilitar o carregamento em scripts e a referência direta no relatório.
- **`data/processed/`**: diretório reservado para salvar os resultados gerados pelas etapas do pipeline de PDI (como índices de vegetação, máscaras binárias, operações morfológicas e sobreposições de linhas detectadas). Ainda não possui resultados gerados (mantido no controle de versão via `.gitkeep`).
- **`data/rastreabilidade_imagens.md`**: registra em tabela a origem, classificação de dificuldade e características relevantes de PDI de cada uma das 15 imagens de `data/raw/`.
- **`Dataset/CropRowDetection/`** *(local / ignorado pelo Git)*: contém o clone completo do repositório [CRDLD v3.0 — CropRow Detection Lincoln Dataset](https://github.com/JunfengGaolab/CropRowDetection.git), incluindo anotações de *ground truth* (`labels/`), metadados e taxonomia de cenários (`metadata/`), scripts auxiliares (`codes/`) e testes (`tests/`).
- **`.venv/`** *(local / ignorado pelo Git)*: ambiente virtual Python configurado com as bibliotecas de processamento de imagens utilizadas no projeto (`numpy`, `matplotlib` e `opencv-python`).

---

## Tabela de Rastreabilidade das Imagens

A tabela completa está disponível em [`data/rastreabilidade_imagens.md`](data/rastreabilidade_imagens.md) e tem como objetivo garantir **rastreabilidade, reprodutibilidade e análise crítica** nos experimentos e no relatório final.

Para cada imagem selecionada, a tabela registra:

1. **ID e Arquivo (`Imagem_0.png` a `Imagem_14.png`)**: identificador curto adotado no código e no relatório.
2. **Arquivo original (CRDLD v3.0)**: nome original e subconjunto de origem (`test/...`) no dataset base, permitindo cruzar qualquer resultado diretamente com o *ground truth* de 5 linhas anotadas do CRDLD v3.0.
3. **Cultura**: diferenciação entre **Milho** e **Beterraba**, que apresentam arquitetura foliar, espaçamento e textura de solo distintos (palhada seca vs. solo pedregoso).
4. **Cenário / Dificuldade**: classificação em níveis (**Baixa**, **Baixa–Média / Média**, **Alta** e **Muito Alta**) com base nos desafios presentes na cena.
5. **Principal característica (foco em PDI)** e **Observações**: descrição técnica dos fatores que afetam diretamente etapas clássicas de PDI — como segmentação de vegetação por cor (ExG/HSV), filtragem morfológica, recorte de horizonte (ROI), normalização de iluminação e ajuste geométrico de retas (Hough/RANSAC).

### Resumo dos cenários cobertos

| Nível de dificuldade | Quantidade | Imagens | Principais desafios de PDI |
| :--- | :---: | :--- | :--- |
| **Baixa (Referência)** | 4 | `Imagem_2`, `Imagem_4`, `Imagem_7`, `Imagem_10` | Linhas contínuas, bom contraste vegetação/solo e iluminação controlada (casos base para calibração). |
| **Baixa–Média / Média** | 5 | `Imagem_0`, `Imagem_3`, `Imagem_5`, `Imagem_8`, `Imagem_9` | Estágio inicial com baixa luz, falhas em linhas (*discontinuities*), trilha de pneu (*tramline*) e erva daninha isolada na entrelinha. |
| **Alta** | 4 | `Imagem_1`, `Imagem_6`, `Imagem_11`, `Imagem_13` | Mudas muito pequenas sobre palhada densa, curvatura/declive com vegetação de fundo, infestação moderada de daninhas, sol forte com sombras e brilho especular. |
| **Muito Alta (Extremos)** | 2 | `Imagem_12`, `Imagem_14` | Infestação densa de ervas daninhas cobrindo o solo (`Imagem_12`) e sombra frontal intensa do robô/operador somada a falhas severas (`Imagem_14`). |

---

## Configuração Local

### 1. Criar ambiente virtual e instalar dependências

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install numpy matplotlib opencv-python
```

### 2. Clonar o repositório de referência do dataset (opcional)

```powershell
git clone https://github.com/JunfengGaolab/CropRowDetection.git Dataset/CropRowDetection
```
