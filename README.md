 MatchJobAI

Sistema de recomendação de candidatos para vagas utilizando Machine Learning, com foco no algoritmo K-Nearest Neighbors (KNN).

Sobre o projeto
O MatchJobAI utiliza KNN para identificar candidatos mais semelhantes a uma vaga com base em skills, área e experiência.  
A ideia central é aplicar similaridade entre perfis para gerar um ranking de compatibilidade.

## ⚙️ Como funciona
- Transformação de texto (skills) em vetores numéricos com TF-IDF  
- Aplicação do KNN com similaridade cosseno  
- Identificação dos candidatos mais próximos da vaga  
- Geração de score de compatibilidade  
- Explicação do match com base nas skills em comum  

Diferencial
O KNN é utilizado como motor de recomendação, permitindo:
- Comparação direta entre candidatos e vagas  
- Modelo interpretável  
- Aplicação prática em recrutamento e seleção  

Status
Projeto inicial desenvolvido e funcional.

 Tecnologias
- Python  
- Pandas  
- Scikit-learn  
- TF-IDF  
- KNN  

Autor
Natan Marcon
