# Sistema de Recomendação por Imagens de Alimentos

Este repositório contém o código de um sistema de recomendação visual desenvolvido em Python, utilizando Deep Learning e a técnica de Transfer Learning. O objetivo do projeto é, a partir de uma imagem de um prato, encontrar e recomendar outros pratos visualmente similares em um catálogo.

## Visão Geral

O projeto utiliza uma rede neural convolucional (CNN) pré-treinada para extrair características visuais (vetores) de imagens de alimentos. Em seguida, esses vetores são indexados com a biblioteca `Annoy` para permitir uma busca por similaridade de alta performance. O resultado é um sistema capaz de realizar "buscas visuais" de forma rápida e eficiente.

### Principais Características e Requisitos Atendidos

- **Similaridade Visual**: As recomendações são baseadas puramente na aparência física das imagens (formato, cor, textura).

- **Transfer Learning**: Utiliza o modelo `MobileNetV2` pré-treinado no dataset *ImageNet* e o especializa para classificar 101 tipos de pratos do dataset `Food-101`.

- **Obtenção Automática de Dados**: O dataset `Food-101` é baixado e preparado automaticamente através da biblioteca `TensorFlow Datasets`.

- **Busca Rápida por Similaridade**: A indexação dos vetores de características com Annoy garante que as buscas por "vizinhos mais próximos" sejam realizadas em tempo real.

- **Ambiente de Desenvolvimento**: O projeto foi construído para ser totalmente executável no Google Colab, facilitando a replicação e o estudo.

### Tecnologias Utilizadas

- Python 3

- Google Colab (com acelerador de GPU)

- TensorFlow / Keras: Para a construção e treinamento do modelo de Deep Learning.

- TensorFlow Datasets: Para o carregamento automático do dataset Food-101.

- Annoy: Para a criação do índice de busca por similaridade.

- NumPy: Para manipulação eficiente dos vetores de características.

- Matplotlib: Para a visualização dos resultados.

### Como o Sistema Funciona (Metodologia)

O fluxo de trabalho do projeto é dividido nas seguintes etapas:

1. **Carregamento dos Dados**: O dataset  `Food-101` é baixado e pré-processado (imagens redimensionadas e normalizadas).

2. **Transfer Learning (Fine-Tuning)**: Um modelo `MobileNetV2` (com pesos da ImageNet) é carregado. Suas camadas base são "congeladas", e uma nova camada de classificação é adicionada e treinada com as imagens de alimentos.

3. **Extração de Características**: O modelo treinado é usado como um extrator de vetores. Cada imagem do nosso catálogo (conjunto de validação) é convertida em um vetor numérico de 1280 dimensões.

4. **Indexação**: Todos os vetores extraídos são adicionados a um índice `Annoy`, que é construído para otimizar as buscas por distância angular.

5. **Recomendação**: Para uma nova imagem, seu vetor de características é extraído e usado para consultar o índice `Annoy`, que retorna os vetores (e, consequentemente, as imagens) mais próximos.

## Como Executar o Projeto

O projeto está contido em um único notebook Jupyter e é muito simples de executar.

1. Clone este repositório ou baixe o arquivo `Buscando_Pratos_Similares.ipynb`.

2. Abra o arquivo no [Google Colab](https://colab.research.google.com/).

3. Certifique-se de que o ambiente de execução está utilizando um acelerador de GPU para acelerar o treinamento do modelo (`Ambiente de execução` > `Alterar o tipo de ambiente de execução` > `GPUs:T4`).

4. Execute as células do notebook em ordem, de cima para baixo.

    - O notebook cuidará da instalação de dependências e do download do dataset automaticamente.

    - A primeira execução da célula de carregamento de dados (Passo 2) pode levar alguns minutos para baixar o dataset.

Ao final, a última célula executará um teste, exibindo uma imagem de referência e suas 5 recomendações mais similares.

## Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.
