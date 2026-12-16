# Detecção de Linhas de Cultivo — Processamento Digital de Imagens

Trabalho Final da disciplina de **Processamento Digital de Imagens (PDI)** focado na análise e detecção de linhas de cultivo em imagens agrícolas reais do dataset **CRDLD v3.0** (`JunfengGaolab/CropRowDetection`), contemplando diferentes culturas, estágios de crescimento e condições adversas de campo.

---

## Estrutura de Pastas do Projeto

```text
PDI-TF-DeteccaoLinhasDeCultivo/
├── README.md                            # Documentação geral do projeto
├── .gitignore                           # Arquivos e pastas locais ignorados pelo Git
├── .venv/                               # Ambiente virtual Python (local, não versionado)
├── Dataset/                             # Repositório base do dataset (local, não versionado)
│   └── CropRowDetection/                # Clone do CRDLD v3.0 (JunfengGaolab/CropRowDetection)
├── src/                                 # Código modular do pipeline de PDI
│   ├── __init__.py
│   ├── loader.py                        # Loader BGR/RGB + coordenadas de ground truth
│   ├── export_annotations.py            # Exportador de rastreabilidade (CSV/JSON) e GT padronizado
│   ├── color_histograms.py              # Etapa 3: conversão RGB/HSV/Lab + histogramas por canal
│   ├── vegetation_indices.py            # Etapa 3: ExG (float32), Lab -a*, HSV e normalização uint8
│   └── preprocessing.py                 # Etapa 4: suavização (Gauss/Mediana), contraste (HistEq/CLAHE) e API uint8
└── data/
    ├── rastreabilidade_imagens.md       # Tabela de rastreabilidade das 15 imagens (Markdown)
    ├── annotations/                     # Artefatos estruturados para compartilhamento (Integrante 3)
    │   ├── README.md                    # Especificação do formato de coordenadas do GT
    │   ├── rastreabilidade_imagens.csv  # Rastreabilidade em CSV
    │   ├── rastreabilidade_imagens.json # Rastreabilidade em JSON
    │   └── ground_truth_linhas.json     # Polilinhas (x, y) padronizadas das 15 imagens
    ├── raw/                             # 15 imagens brutas padronizadas (Imagem_0.png a Imagem_14.png)
    └── processed/                       # Saídas visuais dos experimentos da Etapa 1
        ├── histograms/                  # Painéis de histogramas RGB, HSV e Lab por canal
        ├── vegetation_indices/          # Painéis comparativos ExG, Lab -a*, HSV H e S
        └── preprocessing/               # Painéis antes/depois de suavização e realce de contraste
```

---

## Rastreabilidade das Imagens e Anotações (Etapa 2)

A tabela completa está em [`data/rastreabilidade_imagens.md`](data/rastreabilidade_imagens.md) e exportada em formato estruturado em [`data/annotations/rastreabilidade_imagens.csv`](data/annotations/rastreabilidade_imagens.csv) e [`data/annotations/rastreabilidade_imagens.json`](data/annotations/rastreabilidade_imagens.json).

- **Subconjunto de avaliação:** 15 imagens RGB (`.png`, **1280 × 720 px**), sendo **8 de milho** (`maize`) e **7 de beterraba-açucareira** (`sugar_beet`), com **5 linhas anotadas** por imagem.
- **Ground truth para o Integrante 3:** exportado em [`data/annotations/ground_truth_linhas.json`](data/annotations/ground_truth_linhas.json) e documentado em [`data/annotations/README.md`](data/annotations/README.md) (coordenadas `0-based` `[x, y]`, direção base -> horizonte, versão original `points` e recortada `points_clipped`).

| Nível de dificuldade | Quantidade | Imagens | Principais desafios de PDI |
| :--- | :---: | :--- | :--- |
| **Baixa (Referência)** | 4 | `Imagem_2`, `Imagem_4`, `Imagem_7`, `Imagem_10` | Linhas contínuas, bom contraste vegetação/solo e iluminação controlada. |
| **Baixa–Média / Média** | 5 | `Imagem_0`, `Imagem_3`, `Imagem_5`, `Imagem_8`, `Imagem_9` | Estágio inicial com baixa luz, falhas (*discontinuities*), trilha de pneu (*tramline*) e daninha isolada. |
| **Alta** | 4 | `Imagem_1`, `Imagem_6`, `Imagem_11`, `Imagem_13` | Mudas muito pequenas sobre palhada, curvatura/declive, daninhas moderadas, sol forte com sombras e brilho especular. |
| **Muito Alta (Extremos)** | 2 | `Imagem_12`, `Imagem_14` | Infestação densa de ervas daninhas (`Imagem_12`) e sombra frontal intensa com falhas severas (`Imagem_14`). |

---

## Execução do Pipeline (Etapa 1: Etapas 2, 3 e 4)

### 1. Ambiente virtual

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install numpy matplotlib opencv-python
```

### 2. Executar módulos via CLI

```powershell
# Etapa 2 — Exportar rastreabilidade (CSV/JSON) e ground truth padronizado
.\.venv\Scripts\python.exe -m src.export_annotations

# Validar o loader em todas as 15 imagens
.\.venv\Scripts\python.exe -m src.loader --all

# Etapa 3 — Histogramas por canal em RGB, HSV e Lab
.\.venv\Scripts\python.exe -m src.color_histograms

# Etapa 3 — Índices/canais de vegetação (ExG float32, Lab -a*, HSV) normalizados em uint8
.\.venv\Scripts\python.exe -m src.vegetation_indices

# Etapa 4 — Experimentos de suavização (Gauss/Mediana) e contraste (HistEq/CLAHE)
.\.venv\Scripts\python.exe -m src.preprocessing --map exg
.\.venv\Scripts\python.exe -m src.preprocessing --map lab_neg_a 0 2 6 12 13 14
```

### 3. Interface de entrega (`uint8`, `0–255`) para Thresholding e Morfologia

```python
from src.loader import load_sample
from src.preprocessing import PreprocessConfig, preprocess_image

sample = load_sample(2)  # image_bgr, image_rgb, rows (GT)
config = PreprocessConfig(
    source_map="lab_neg_a",   # ou "exg"
    norm_method="percentile", # "minmax", "percentile" ou "fixed"
    smooth_method="gaussian", # "none", "gaussian" ou "median"
    kernel_size=5,
    contrast_method="none",   # "none", "hist_eq" ou "clahe"
)
result = preprocess_image(sample.image_bgr, config)
mapa_u8 = result.processed_u8  # np.ndarray (720, 1280), dtype=uint8, faixa [0, 255]
```
