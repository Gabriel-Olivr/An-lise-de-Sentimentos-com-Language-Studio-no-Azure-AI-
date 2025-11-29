# Laboratório de IA: Azure Speech & Language Studio

Este repositório contém o resumo dos testes práticos realizados durante o desafio de projeto da **DIO** sobre serviços de Inteligência Artificial no **Microsoft Azure**.

O objetivo foi explorar os recursos de **Fala (Speech)** e **Linguagem (Language)** sem a necessidade de escrever códigos complexos, utilizando as ferramentas do Azure.

---

## Procedimentos:

### 1. Azure Speech Studio (Conversão de Texto em Fala)
Nesta etapa, meu foco foi entender como a IA consegue sintetizar voz humana com naturalidade.

* **Serviço:** Text-to-Speec.
* **Configuração de Voz:** Utilizei a voz neural *pt-BR-FranciscaNeural* (Português Brasileiro).
* **Texto de Teste:** Inseri um breve parágrafo sobre a importância da tecnologia nuvem.
* **Resultado:** O áudio gerado apresentou entonação muito natural, respeitando pontuações como vírgulas e pontos finais. A ferramenta permitiu ajustar a velocidade da fala, o que é útil para criar conteúdos acessíveis.

### 2. Azure Language Studio (Análise de Sentimento)
Aqui, o objetivo foi testar a capacidade da IA de "ler" emoções em textos escritos.

* **Serviço:** Analyze sentiment and mine opinions (Mineração de opinião).
* **Teste 1 (Frase Positiva):** *"O atendimento foi excelente e resolveram meu problema rapidamente."*
    * **Resultado:** 99% Positivo.
* **Teste 2 (Frase Negativa):** *"Estou muito frustrado com a demora na entrega, não recomendo."*
    * **Resultado:** 96% Negativo.
* **Teste 3 (Frase Neutra):** *"O pedido foi realizado no dia 15 de outubro."*
    * **Resultado:** Predominantemente Neutro.

---

## 💡 Principais Insights e Aprendizados

Durante a execução dos testes, pude observar alguns pontos interessantes:

1.  **Nuances da Linguagem:** A IA de análise de sentimentos é surpreendentemente precisa, mas percebi que ela funciona melhor com frases diretas. O uso de sarcasmo ainda parece ser um desafio para a classificação automática.
2.  **Acessibilidade:** As ferramentas de *Text-to-Speech* do Azure são extremamente poderosas para criar aplicações inclusivas para pessoas com deficiência visual, com um custo de implementação muito baixo.
3.  **Facilidade de Uso:** Não foi necessário instalar bibliotecas complexas no computador; todo o processo foi feito via navegador, demonstrando o poder da computação em nuvem.

---

## 🛠️ Ferramentas Utilizadas
* [Azure Portal](https://portal.azure.com)
* [Azure Speech Studio](https://speech.microsoft.com/)
* [Azure Language Studio](https://language.cognitive.azure.com/)
* [GitHub](https://github.com/) *para versionamento*

---
*Projeto desenvolvido para o Bootcamp da DIO - Microsoft Azure AI Fundamentals.*

[![Github](https://img.shields.io/badge/GitHub-000?style=for-the-badge&logo=github&logoColor=30A3DC)](https://github.com/Gabriel-Olivr)
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-000?style=for-the-badge&logo=linkedin&logoColor=30A3DC)](https://www.linkedin.com/in/gabriel-oliveira-773743346/)