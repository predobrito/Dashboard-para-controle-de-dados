# Dashboard-para-controle-de-dados
Dashboard e Controle de Chamada para o Centro Santa Marta Solução em Excel do Centro Santa Marta. Desenvolvido como Projeto de Extensão (Ciência da Computação).
# 📊 Dashboard de Controle de Dados - Centro Santa Marta

Este repositório contém a solução tecnológica desenvolvida como **Projeto de Extensão de Ciência da Computação (2026)**. O objetivo principal foi criar uma ferramenta de gestão simples, visual e acessível para o **Centro Santa Marta**, uma instituição tradicional que enfrentava dificuldades na transição do controle em papel para o digital.

## 🎯 O Problema e a Solução
O Centro Santa Marta realiza um bazar beneficente anual com a participação de voluntárias (idosas acima de 60 anos). A gestão da instituição (composta por pessoas com mais de 70 anos) tinha grande resistência e dificuldade com tecnologias complexas. 

Para resolver isso sem introduzir barreiras tecnológicas (como Python, Dash ou bancos de dados complexos), desenvolvemos uma **planilha interativa em Excel**. A ferramenta atua como uma "vitrine" visual, permitindo que a gestora controle a chamada e visualize o perfil das artesãs apenas olhando para gráficos, sem precisar entender fórmulas complexas.

## ⚙️ Funcionalidades da Planilha
A solução foi modelada em 4 camadas lógicas:
1. **Base de Dados:** Cadastro completo das artesãs (Nome, Estado Civil, Nacionalidade, CEP, Moradia).
2. **Controle de Chamada:** Registro de presença (P), falta (F) e falta justificada (J) em até 12 sessões. O sistema calcula automaticamente o percentual de presença e sinaliza artesãs "Em Risco" (abaixo de 75%).
3. **Tabela Dinâmica (Cruzamento de Dados):** Agregação automática via `COUNTIFS` para entender o perfil da comunidade (ex: estado civil x nacionalidade, ou região postal x moradia).
4. **Painel (Dashboard):** Vitrine com os principais KPIs (indicadores), gráficos dinâmicos e textos de destaque gerados automaticamente.

## 🛠️ Tecnologias Utilizadas
* **Microsoft Excel:** Ferramenta central do projeto.
* **Fórmulas Avançadas:** `COUNTIFS`, `INDEX`, `MATCH`, `IF` aninhado, `SUMPRODUCT`.
* **Validação de Dados:** Criação de listas suspensas (filtros) e botões de seleção (P/F/J).
* **Named Ranges:** Para facilitar a leitura e manutenção das fórmulas.
* **Modelagem Relacional Manual:** Estruturação de dados sem o uso de Power BI ou SQL.

## 🚀 Como Utilizar
1. Baixe o arquivo `.xlsx` disponível neste repositório.
2. Abra no Microsoft Excel (versão 2016 ou superior).
3. **Células Amarelas:** São as únicas células editáveis. Utilize-as para alterar as datas das sessões, as metas de presença, e os filtros globais (Estado Civil, Nacionalidade, Moradia).
4. **Aba Painel:** É a tela principal de visualização. Os gráficos e indicadores se atualizam automaticamente ao mudar os filtros.
5. **Aba Chamada:** Onde o usuário deve marcar P, F ou J para cada artesã a cada sessão realizada.

## 🔒 Privacidade e Tratamento de Dados
O projeto lida com dados pessoais (PII) de pessoas idosas. A planilha foi desenhada para **minimização de dados** (coletando apenas o necessário para o bazar). O arquivo é de uso exclusivo da gestão do Centro Santa Marta, não sendo disponibilizado publicamente com os dados reais preenchidos.

## 👥 Integrantes (Ciência da Computação)
* Pedro Augusto Brito Castilho Pereira (Líder) - RA: 100954
* Gustavo Mattos da Silva - RA: 99242
* Ronald Araújo Viana - RA: 102648

## 🤝 Agradecimentos
Ao Centro Santa Marta e à sua gestão, pela receptividade e pela oportunidade de aplicar a tecnologia em prol do impacto social e da inclusão digital.
