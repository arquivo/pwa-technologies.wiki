# Como anotar resultados no Arquivo.pt

1. Para as "queries" na lista, seguir as [ligações das Colunas SOLR e Nutch](https://docs.google.com/spreadsheets/d/1aZm9BftLKLOgY_rxq89M-v5axwNI7wn_dqb_Ham2K1g/edit?usp=sharing).
1. Irá chegar a uma página de resultados do Arquivo, com uma interface extra de anotação
![Screenshot 2025-01-23 at 11-01-15 Resultados da pesquisa Lisboa](https://github.com/user-attachments/assets/49010ab4-25e4-4f2b-8f03-e7a3a00c4998)
1. Pressione o botão correspondente à [relevância de cada página](https://github.com/arquivo/pwa-technologies/wiki/Guia-de-anota%C3%A7%C3%A3o-de-resultados-de-pesquisa#graus-de-relev%C3%A2ncia-para-anota%C3%A7%C3%A3o) para a "query". Deve sempre abrir as páginas para visualizar se o seu conteúdo está de acordo com o esperado. Em caso de dúvida entre dois graus de relevância, escolha o mais baixo.
![image](https://github.com/user-attachments/assets/0538d29e-a8c6-4c3a-8edf-8e3f8f8f1629)
1. Repita o processo para cada resultado nas primeira página (total de 20 resultados). Os resultados visíveis deverão ficar com um aspecto semelhante a este:
![Screenshot 2025-01-23 at 11-01-51 Resultados da pesquisa Lisboa](https://github.com/user-attachments/assets/e5db45ed-aebf-4dd9-ac1a-d0278836acfd)
1. No final do processo de anotação das primeiras 5 queries, clicar no botão "Exportar anotações" em qualquer uma das páginas de resultados. Isto vai descarregar um ficheiro com as suas anotações.
1. [Preencher o formulário disponível aqui](https://docs.google.com/forms/d/e/1FAIpQLSeRsCSCbYKtYkCyrj6PLDIea1QerC6V97gcmy1pPh77s70GSQ/viewform?usp=header), anexando o ficheiro que foi descarregado no passo anterior (`annotations.json`)
1. Deve também clicar na "checkbox" para as "queries" que foram anotadas na [lista de "queries".](https://docs.google.com/spreadsheets/d/1aZm9BftLKLOgY_rxq89M-v5axwNI7wn_dqb_Ham2K1g/edit?usp=sharing)

# Graus de relevância para anotação.

* **Resultados altamente relevantes (Highly relevant)** fornecessem informação principal sobre o tópico pesquisado, contendo conceitos específicos e respostas precisas. Por exemplo, uma pesquisa por "Lisboa" retornaria detalhes sobre a capital portuguesa, os seus monumentos e dados da cidade.

![Screenshot 2025-01-23 at 11-02-03 CML - Câmara Municipal de Lisboa - preservada pelo Arquivo pt](https://github.com/user-attachments/assets/e397bb05-6407-4a4a-a527-137b356f9927)

* **Resultados parcialmente relevantes (Partially relevant)** contêm alguma informação relacionada mas podem ser incompletos ou tangenciais. Por exemplo, um artigo sobre cidades portuguesas que menciona Lisboa entre outros tópicos, páginas de universidades em Lisboa.

![Screenshot 2025-01-23 at 11-00-57 Portal da Universidade de Lisboa - preservada pelo Arquivo pt](https://github.com/user-attachments/assets/3e86bccc-a863-4c72-bdbc-1bd014ba605a)

* **Resultados não relevantes (Not relevant)** não têm conexão significativa com a intenção da pesquisa, mesmo que contenham termos similares. Por exemplo, resultados sobre uma pessoa com apelido Lisboa ou um restaurante chamado Lisboa noutro país, que não oferecem valor para responder à consulta original.

![image](https://github.com/user-attachments/assets/27c12a79-f833-45fa-a1e3-979165f21705)

* **Conteúdo inacessível** página de erro/vazia, que não apresente qualquer informação relevante para a pesquisa, ou um "redirect" que aponte para uma página não arquivada. 

![image](https://github.com/user-attachments/assets/a51c766c-2267-4200-b9d4-da0cd986904b)

