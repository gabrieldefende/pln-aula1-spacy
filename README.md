# Aula 1 — Introdução ao spaCy

## Objetivo da aula

Apresentar o ecossistema **spaCy** como ferramenta de Processamento de Linguagem Natural (PLN), instalando a biblioteca e o modelo de português `pt_core_news_sm`, e realizando o primeiro processamento de texto com criação de objetos `Doc`.

## Conteúdo do repositório

| Arquivo | Descrição |
|---------|-----------|
| `arquivo.ipynb` | Instalação do spaCy, download do modelo em português e processamento inicial de texto |

## O que foi aprendido

- Instalação de bibliotecas PLN com `%pip install`
- Download de modelos linguísticos com `python -m spacy download pt_core_news_sm`
- Carregamento de modelos com `spacy.load()`
- Criação e manipulação do objeto `Doc` do spaCy
- Primeiros passos na estrutura de pipeline do spaCy

## Dependências

```bash
pip install spacy
python -m spacy download pt_core_news_sm
```

## Como executar

1. Clone o repositório e abra `arquivo.ipynb` no Jupyter Notebook ou VS Code.
2. Execute as células em ordem, começando pela instalação do spaCy e do modelo.
3. Reinicie o kernel após instalar novas dependências, se necessário.
