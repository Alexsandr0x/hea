---
title: "HyDE: buscar por um documento hipotético"
date: 2026-12-29
tags: ["rag", "busca", "llm", "hyde"]
---

Montando a busca de um agente de regras de Magic, bati num problema fácil de descrever: a pessoa pergunta "minha criatura sobrevive?" e a regra que responde fala em "dano letal" e "destruída". Como a pergunta e a regra usam palavras diferentes, a busca deixava a regra certa de fora em muitas perguntas.

O HyDE (Hypothetical Document Embeddings) põe um passo antes da busca. Em vez de buscar pela pergunta, eu peço pro modelo escrever um documento hipotético que responderia a ela, no meu caso um parágrafo com cara de regra, e busco os textos reais mais parecidos com esse parágrafo. O texto gerado pode até estar errado; o que importa é que ele usa o vocabulário dos documentos, então fica mais perto deles do que a pergunta original.

Nos meus testes com 140 perguntas, a regra certa entre os cinco primeiros resultados foi de 61% pra 69% só com esse passo, ao custo de uma chamada a mais de modelo por pergunta. Contei o resto da história no post [Um agente que resolve regras de Magic, parte 1](https://alexsandro.dev/posts/agente-regras-magic-parte-1/).

A técnica vem deste artigo:

> Gao, L., Ma, X., Lin, J., & Callan, J. (2022). *Precise Zero-Shot Dense Retrieval without Relevance Labels*. arXiv:2212.10496. https://arxiv.org/abs/2212.10496
