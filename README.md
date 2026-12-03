# Emoções no rosto

Trabalho de faculdade: um modelo que tenta reconhecer cinco emoções em fotos de rosto.

## Como foi feito

- **Dados:** [Human Face Emotions](https://www.kaggle.com/datasets/samithsachidanandan/human-face-emotions), do Kaggle, com licença Apache 2.0 segundo a página. São 47.282 imagens de treino e 11.817 de validação.
- **Modelo:** VGG16 já treinada no ImageNet, congelada, com uma camada nova de 256 neurônios e saída para 5 classes.
- **Treino:** 15 épocas no Google Colab, com imagens de 32 × 32 pixels e pequenas variações (giro, zoom e espelho).

## Resultado na validação

Acurácia de 46%. Escolher sempre a classe mais comum acertaria cerca de 31%.

| Emoção | F1 |
|---|---|
| Feliz | 0,59 |
| Surpresa | 0,53 |
| Triste | 0,39 |
| Raiva | 0,27 |
| Medo | 0,25 |

## Limites

- As imagens têm só 32 × 32 pixels, e a VGG16 ficou congelada.
- A mesma validação serviu para escolher o melhor momento do treino e para medir o resultado. Falta um conjunto de teste separado.
- Não há classe para rosto neutro.

## Notebook

O código está em `emocoes_vgg16.ipynb`. As fotos pessoais do teste final foram removidas, por privacidade.

## Autor

Jefferson Santana Nogueira
