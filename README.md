Dashboard de Vendas do Xbox (Excel)
Este projeto entrega um dashboard de vendas no Excel que transforma dados brutos de assinaturas em indicadores visuais e respostas rápidas para perguntas de negócio, facilitando a análise do desempenho e a tomada de decisão baseada em dados. 

🧭 Objetivo do Desafio
Criar um dashboard de vendas no Microsoft Excel, com foco em organização e visualização de dados, partindo de uma base de assinaturas e agregando KPIs, segmentações e análises por tipo de plano e add-ons (EA Play e Minecraft). 

🗂️ Estrutura do Arquivo
O workbook possui as seguintes abas:

Assets: paleta de cores e elementos de UI usados no dashboard (hexadecimais e ícones). 
Bases: tabela de assinaturas (dados brutos) — fonte única da verdade para as análises. 
Cálculos: tabelas dinâmicas/agrupamentos que respondem às perguntas de negócio (ex.: faturamento por tipo, auto-renovação, vendas de add-ons). 
Dashboard: página final com KPIs e cartões (EA Play, Minecraft, período de cálculo e data de atualização). 


🧾 Dicionário de Dados (aba Bases)
Campos principais:

Subscriber ID: identificador do assinante
Name: nome do cliente
Plan: plano (Core, Standard, Ultimate)
Start Date: data de início da assinatura
Auto Renewal: Yes/No para renovação automática
Subscription Price: preço do plano
Subscription Type: recorrência (Monthly, Quarterly, Annual)
EA Play Season Pass / Price: flag e preço do add-on EA Play
Minecraft Season Pass / Price: flag e preço do add-on Minecraft
Coupon Value: desconto aplicado
Total Value: valor consolidado por assinatura (plano + add-ons – cupom)
Tudo isso é carregado como dados tabulares prontos para uso em Tabelas Dinâmicas. 

❓ Perguntas de Negócio Respondidas


Qual o faturamento total de vendas de planos anuais (agregado)?
Respondido via agregação em Cálculos por Subscription Type = Annual. 


Qual o faturamento total de planos anuais, por auto-renovação (Yes/No)?
Tabela que cruza Subscription Type (Annual) × Auto Renewal, somando Total Value. 


Qual o total de vendas de assinaturas do EA Play Season Pass por plano?
Pivot por Plan somando EA Play Season Pass Price (ex.: Ultimate = 1350). 


Qual o total de vendas do Minecraft Season Pass por plano?
Pivot por Plan somando Minecraft Season Pass Price (ex.: Standard = 900; Ultimate = 900; Total = 1800). 


No Dashboard, estes valores aparecem em cartões/indicadores com o período de cálculo e a data da última atualização. 

📊 KPIs e Visualizações

Cartões de KPI para EA Play e Minecraft (totais de receita). 
Segmentadores (Slicers) para filtrar o período e outras dimensões (compatível a partir do Excel 2010). 
Informações de contexto no topo do dashboard: Calculation period e Update date. 


🔁 Lógica de Cálculo (visão geral)

Total Value: soma do Subscription Price + add-ons (EA Play e Minecraft) − Coupon Value. A consolidação é feita via Tabelas Dinâmicas na aba Cálculos para cada pergunta de negócio. 
Cortes por periodicidade: filtro/segmentação em Subscription Type (Monthly, Quarterly, Annual). 
Auto‑Renew: particionamento por Auto Renewal (Yes/No) para entender retenção e receita projetada. 


▶️ Como Reproduzir

Abrir DASHBOARD FINALIZADO.xlsx no Microsoft Excel (2010 ou superior). Segmentações exigem versão moderna. 
Na aba Bases, substituir ou acrescentar seus dados mantendo os mesmos cabeçalhos.
Ir à aba Cálculos e Atualizar Tudo (Dados → Atualizar Tudo) para recalcular as Tabelas Dinâmicas. 
Abrir a aba Dashboard para ver os KPIs e aplicar segmentações conforme necessário. 


Dica: mantenha a nomenclatura das colunas exatamente igual à da aba Bases para evitar quebras nas Tabelas Dinâmicas e cartões do dashboard.


🗂️ Organização do Repositório
/ (raiz do repositório)
├── DASHBOARD FINALIZADO.xlsx     # Arquivo Excel com o dashboard
└── README.md                     # Este documento


