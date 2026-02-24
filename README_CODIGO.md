# Resumo do Design do Projeto

O projeto está organizado em diferentes pastas, cada uma com uma função específica para facilitar a modularidade e manutenção do código:

## Estrutura das Pastas

- **assets/**  
	Contém imagens, gráficos e diagramas utilizados na documentação e apresentação do projeto.

- **baseline_rec/**  
	Implementa modelos de recomendação colaborativa clássicos (BPR, WMF, LightGCN, SGL) usando o framework RecBole.  
	- `main.py`: Script principal para treinar e avaliar modelos de recomendação.
	- `evaluation.py`: Avaliação dos modelos.
	- `hyper/`: Arquivos de configuração de hiperparâmetros para cada modelo.

- **baseline_stock_rec/**  
	Implementa modelos de recomendação de ações considerando preferências individuais e diversificação de portfólio (MVECF, Two-phase).  
	- `script_mvecf_wmf.py`, `script_twophase.py`, `script_wmf.py`: Scripts para rodar diferentes abordagens.
	- `lib/`: Funções auxiliares, modelos e utilitários específicos para recomendação de ações.

- **model/**  
	Implementa modelos baseados em grafos temporais (TGN, TGAT, DyRep, Jodie) e módulos auxiliares como codificadores de tempo e atenção temporal.

- **modules/**  
	Componentes modulares reutilizáveis, como módulos de embedding, memória, agregadores de mensagens, etc.

- **run/**  
	Scripts de execução para rodar experimentos completos ou benchmarks, facilitando a reprodutibilidade.

- **utils/**  
	Funções utilitárias para manipulação de dados, pré-processamento e funções auxiliares gerais.

- **evaluation.py, main.py**  
	Scripts principais para execução e avaliação do modelo proposto.

---

# Parte Prática

## Onde alterar o dataset

- **Para modelos baseados em grafos temporais (main.py):**
	- O dataset é carregado na função `get_data` em `utils/data.py`.
	- Os arquivos de dados devem estar na pasta `./data/period_{period}/` (exemplo: `./data/period_30/`).
	- Para trocar o dataset, altere o parâmetro `dataset_name` ao chamar o script principal (`main.py`) usando o argumento `--dataset_name` (se disponível) ou ajuste diretamente na chamada da função `get_data`.

- **Para modelos baseline de recomendação (baseline_rec):**
	- O dataset é definido pelo argumento `--dataset` ao rodar o `main.py` da pasta `baseline_rec`.
	- Os arquivos de configuração de hiperparâmetros ficam em `baseline_rec/hyper/`.

- **Para modelos baseline de recomendação de ações (baseline_stock_rec):**
	- O dataset é definido pelo argumento `--data_type` nos scripts como `script_mvecf_wmf.py`.
	- O período/ano alvo pode ser alterado pelo argumento `--target_year`.

## Parâmetros importantes para ajuste de precisão

Ao trocar o dataset, é recomendável ajustar alguns hiperparâmetros para obter a melhor precisão possível:

- **main.py (modelo principal):**
	- `--n_head`: Número de cabeças de atenção.
	- `--memory_dim`: Dimensão da memória.
	- `--model_name`: Modelo a ser utilizado.
	- `--lr`: Taxa de aprendizado.
	- `--epoch`: Número de épocas.
	- `--bs`: Tamanho do batch.
	- `--drop_out`: Dropout.
	- `--period`: Período de avaliação (7, 15, 30).
	- `--num_negatives`, `--num_neg_eval`: Negativos para treino/avaliação.
	- `--gamma`, `--lambda_mv`: Parâmetros específicos do modelo MVECF.

- **baseline_rec:**
	- `--model`: Modelo de recomendação.
	- `--period`: Período do dataset.
	- `--dataset`: Nome do dataset.
	- Arquivos `.hyper` em `baseline_rec/hyper/` para hiperparâmetros detalhados.

- **baseline_stock_rec:**
	- `--data_type`: Tipo de dataset.
	- `--epochs`: Número de épocas.
	- `--target_year`: Período/ano alvo.
	- `--gamma`, `--latent_dim`, `--lr`, `--reg_param`, `--reg_param_mv`: Hiperparâmetros do modelo.

## Resumo dos passos para alterar dataset e hiperparâmetros

1. **Coloque o novo dataset na pasta apropriada (ex: `./data/period_30/`).**
2. **Altere o nome do dataset e período nos argumentos dos scripts principais.**
3. **Ajuste os hiperparâmetros nos argumentos de linha de comando ou nos arquivos de configuração para otimizar a precisão.**
4. **Execute o script desejado para treinar/avaliar o modelo.**

---
