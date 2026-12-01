# 02_construccion_codebooks/

Las etapas computacionales que forman parte de la construcción e integración del codebook maestro:

Embeddings_ChatGPT.ipynb: generación de embeddings para los tópicos del codebook de ChatGPT.
Embeddings_Claude_V2.ipynb: generación de embeddings para los tópicos del codebook final de Claude.
matriz_simi_cruzada_v2.ipynb: cálculo de la matriz cruzada ChatGPT–Claude y correspondencia recíproca con umbral mínimo de 0,65. 
codebook_master.ipynb: construcción/consolidación del codebook maestro a partir de las correspondencias y categorías no fusionadas.
embeddings_md.ipynb: generación de la representación Markdown de los 23 tópicos maestros usada después en el flujo de embeddings/Judge 3.
