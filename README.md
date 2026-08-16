# Transcrevendo uma Imagem em Texto com AWS Textract

## 📝 Descrição do Projeto
Este projeto prático faz parte do bootcamp da [DIO](https://web.dio.me) e tem como objetivo explorar as capacidades do **Amazon Textract**, um serviço de aprendizado de máquina da AWS que extrai automaticamente texto impresso, caligrafia e dados estruturados de documentos digitalizados.

Diferente de um OCR tradicional, o Textract vai além e consegue identificar o contexto e a estrutura do documento, como tabelas e formulários em pares de chave-valor.

## 🚀 O Processo
Para realizar este laboratório, os seguintes passos foram executados no console da AWS:
1. Acesso ao serviço **Amazon Textract**.
2. Utilização do recurso de análise de documentos (Analyze Document).
3. Upload de uma imagem contendo dados textuais, formulários e tabelas.
4. Análise dos resultados gerados nas abas *Raw Text*, *Forms* e *Tables*.

### 📸 Demonstração
*(Adicione seus prints aqui)*
- ![Upload do Documento](./imagens/print1.png)
- ![Extração de Texto Bruto](./imagens/print2.png)
- ![Reconhecimento de Tabelas e Formulários](./imagens/print3.png)

## 💡 Insights e Possibilidades
Durante a execução deste projeto, ficou clara a robustez do Textract para fluxos de Processamento Inteligente de Documentos (IDP). Algumas possibilidades reais de aplicação que percebi:

* **Automação em Engenharia e Segurança do Trabalho:** É perfeitamente viável utilizar o Textract para ler e digitalizar automaticamente grandes volumes de laudos técnicos de inspeção, planilhas de cálculos de exposição ao calor (adequação à NR-15) e análises ergonômicas (NR-17), convertendo arquivos PDF de plantas e relatórios físicos em bancos de dados estruturados para análise rápida.
* **Agilidade em Orçamentos:** Automação na extração de termos comerciais e itens de planilhas de propostas técnicas ou editais, agilizando a formatação e a estruturação de orçamentos corporativos.
* **Redução de Erros Manuais:** Eliminação do processo de digitação manual (data entry) na triagem de documentos densos, o que acelera auditorias e análises de conformidade.

## 🛠️ Tecnologias Utilizadas
* Cloud Computing (AWS)
* Amazon Textract (Machine Learning / OCR / IDP)# dio-aws-textract-project
