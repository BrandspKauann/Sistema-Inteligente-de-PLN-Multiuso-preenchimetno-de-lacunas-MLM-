# 🧠 Sistema Inteligente de PLN Multiuso: Preenchimento de Lacunas (MLM)

## 🎯 Visão Geral: O Poder do Masked Language Modeling (MLM)

Este projeto demonstra a versatilidade de um único motor de **Processamento de Linguagem Natural (PLN)**, baseado na lógica do **Masked Language Modeling (MLM)**, utilizado por arquiteturas como o **BERT (Transformer)**.

O motor central identifica a palavra mais provável para preencher uma lacuna (`[MASK]`) em uma frase, e essa capacidade é expandida para diversas aplicações do dia a dia:

| Aplicação | Descrição | Exemplo de Saída |
| :--- | :--- | :--- |
| **Autocompletar de Texto** | Sugere a próxima palavra mais provável para agilizar a escrita. | *A nova estratégia era muito **eficaz***. |
| **Correção Gramatical/Texto** | Identifica erros de vocabulário e sugere a palavra mais coerente com a sintaxe. | *O aluno **estudou** toda a matéria*. |
| **Ensino de Idiomas** | Preenche termos em diferentes línguas, incluindo **Chinês (Mandarim)**, para avaliar vocabulário. | *我们 去 **餐厅** 吃 饭 (Nós vamos ao **restaurante** comer)*. |

---

## ⚙️ Arquitetura e Lógica Central

A funcionalidade é simulada por uma função de alta probabilidade que mapeia o contexto gramatical da lacuna para a palavra mais adequada em nosso vocabulário:

### Probabilidades de Previsão Simulada

| Contexto | Palavra Prevista | Score de Confiança |
| :---: | :---: | :---: |
| Substantivo (Português) | `ideia` | 0.96 |
| Verbo (Português) | `estudou` | 0.93 |
| Vocabulário (Chinês) | `餐厅 (cāntīng - restaurante)` | 0.99 |

---

## 🚨 Desafio Didático: O Limite da Concordância Sintática

O maior aprendizado deste projeto está em diferenciar a **Simulação** do **Modelo Real (BERT)**, especialmente em regras complexas como **Concordância Gramatical (Gênero e Número)**.

### Cenário de Teste Crítico:

* **Frase:** `A [MASK] eram de extrema importância para o time.`
* **Previsão Simulada:** `A **ideia** eram de extrema importância...` (Corrigiu o Gênero, mas falhou no Número).

| Característica | Modelo Real (BERT Treinado) | Simulação (Nosso Dicionário) |
| :---: | :---: | :--- |
| **Gênero ('A' + ...)** | Vê o determinante `A` e penaliza `'professor'` (masculino). | Foi corrigido na simulação ajustando o score de `'ideia'` (feminino). |
| **Número ('...eram')** | Vê o verbo no plural (`eram`) e **morfologicamente** gera o plural do substantivo: **`ideias`**. | **FALHA.** Nossa simulação usa *strings* estáticas (`'ideia'`). Ela não possui um tokenizador/morfologia para adicionar o "s" e gerar o plural **`ideias`**. |

**Conclusão Didática:** Modelos de PLN modernos são poderosos porque eles compreendem as regras de **Sintaxe** e **Morfologia** do idioma, ajustando o gênero, número e tempo verbal em tempo real. Nossa simulação ilustra a importância do *contexto* para a previsão, mas é limitada pela ausência de um *algoritmo de flexão* real.
