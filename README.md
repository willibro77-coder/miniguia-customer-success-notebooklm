# 📊 BI na Análise de Métricas de Customer Success em SaaS

Este repositório reúne um guia prático focado na gestão de dados e no sucesso do cliente dentro do modelo de negócios SaaS (Software as a Service). O objetivo é demonstrar como utilizar Business Intelligence (BI) para acompanhar indicadores operacionais, prever a rentabilidade a longo prazo e evitar a evasão de clientes de forma proativa.

---

## 📈 As Principais Métricas de Customer Success

### 1. Churn Rate (Taxa de Evasão ou Cancelamento)
*   **Como funciona:** É o percentual de clientes que cancelaram a assinatura do serviço em um determinado período de tempo. O cálculo é feito dividindo a quantidade de clientes perdidos no período pelo total de clientes ativos no início desse mesmo período, multiplicando o resultado por 100.
*   **Para que serve:** Funciona como o principal indicador de saúde da retenção de uma empresa SaaS. Se o churn estiver elevado, significa que os clientes não estão percebendo valor no produto ou que existem problemas graves de experiência.
*   **Exemplo no dia a dia:** Se sua plataforma de software iniciou o mês com 1.000 clientes e, ao longo desse mês, 50 clientes cancelaram o serviço, seu Churn Rate mensal foi de 5%. No cotidiano de um *Customer Success Manager* (CSM), quando a taxa acumulada está alta (como níveis críticos de 21,48%), o time deve usar sistemas de pontuação de saúde (*health score*) para disparar contatos proativos e planos de recuperação individualizados para salvar os clientes em risco de cancelamento.

### 2. Net Promoter Score (NPS / Taxa de Satisfação e Lealdade)
*   **Como funciona:** É um indicador de lealdade medido a partir da resposta dos clientes à pergunta: *"Em uma escala de 0 a 10, qual a probabilidade de você recomendar nossa empresa a um amigo ou colega?"*. Os clientes são classificados em: Promotores (notas 9 e 10), Neutros (7 e 8) e Detratores (notas de 0 a 6). O NPS final é obtido subtraindo o percentual de detratores do percentual de promotores.
*   **Para que serve:** Avaliar a satisfação geral, identificar clientes insatisfeitos com risco de cancelamento e recolher feedbacks qualitativos para guiar melhorias no produto.
*   **Exemplo no dia a dia:** O time de CS envia pesquisas automáticas de NPS em momentos estratégicos (como 30 dias após a contratação ou logo após o treinamento inicial). Se o painel indicar um NPS negativo (como -45,08%), o gestor de CS deve acionar imediatamente um programa estruturado de Voz do Cliente. Na prática, seleciona-se os clientes detratores para ligar de forma dedicada, ouvindo feedbacks para corrigir problemas no software ou no atendimento.

### 3. Customer Lifetime Value (LTV ou CLV / Valor da Vida do Cliente)
*   **Como funciona:** Representa o valor financeiro e econômico futuro gerado por um cliente ao longo de todo o seu relacionamento com a marca. O cálculo considera as receitas recorrentes, o tempo estimado de permanência (vida útil) e os custos envolvidos no atendimento (*cost-to-serve*), descontando-se também o investimento inicial feito para adquirir o cliente (CAC).
*   **Para que serve:** Direcionar os esforços comerciais e de CS para os clientes e segmentos mais lucrativos no longo prazo, além de identificar ineficiências financeiras na aquisição de novos perfis de clientes.
*   **Exemplo no dia a dia:** Ao cruzar dados de custos e tempo de relacionamento, descobre-se que os clientes do "Plano D" do Segmento 1 trazem mensalidades altas (R\$ 1.636), ficam ativos por mais tempo (17,9 meses de média) e geram um LTV positivo e lucrativo estimado em R\$ 12.267. Em contrapartida, clientes do "Plano A" têm contratos muito curtos e geram LTV negativo. A gestão de CS utiliza essa métrica para instruir o time a realizar campanhas de *upsell*, incentivando a migração para planos melhores.

### 4. Custo de Aquisição do Cliente (CAC)
*   **Como funciona:** Representa a média financeira investida para conquistar cada novo cliente. Ele é calculado somando-se todos os custos de marketing, publicidade e vendas de um determinado período e dividindo esse total pelo número de novos clientes adquiridos nesse mesmo intervalo de tempo.
*   **Para que serve:** Medir a eficiência financeira das estratégias comerciais e avaliar em quantos meses o cliente precisará pagar mensalidades para cobrir o custo de sua aquisição (*CAC Payback*).
*   **Exemplo no dia a dia:** Ao analisar campanhas de vendas, nota-se que a captação passiva de clientes (*inbound* / anúncios digitais) custa, em média, R\$ 3.902 por cliente. Já a captação ativa (*outbound* / ligações e prospecção direta) custa R\$ 16.330 por cliente no mesmo segmento. O time comercial utiliza esse dado diariamente para calibrar as campanhas, mapeando se a receita de mensalidade de cada cliente é alta o bastante para cobrir o alto custo de aquisição.

### 5. Receita Mensal Recorrente Média (RMRR / MRR Média)
*   **Como funciona:** É o valor médio faturado mensalmente por cliente ativo, fornecendo uma visão clara sobre a estabilidade do fluxo de caixa e o ticket médio da base de clientes ativos.
*   **Para que serve:** Acompanhar se o faturamento por cliente está crescendo ao longo do tempo ou se a empresa está dependendo de um ticket médio excessivamente baixo para se manter sustentável.
*   **Exemplo no dia a dia:** Se uma empresa SaaS possui 3.428 clientes ativos que geram uma receita mensal recorrente média de R\$ 273,63 por cliente, o CSM percebe que o ticket da base é baixo. No dia a dia, o time de sucesso de clientes cria campanhas de expansão de contas (*upsell* ou venda de módulos adicionais como Analytics, CRM ou canais de chat) para elevar esse ticket médio de forma sustentável.

### 6. Engajamento por Uso (Nível de Atividade)
*   **Como funciona:** É a categorização dos clientes ativos em diferentes níveis (Alto, Médio, Baixo e Inativo) de acordo com o volume de interações, logins e uso das ferramentas essenciais do software.
*   **Para que serve:** Funciona como um sinalizador antecipado (*health score*). Um cliente com engajamento baixo ou inativo indica altíssima probabilidade de cancelamento (*churn*).
*   **Exemplo no dia a dia:** Se o seu dashboard de BI aponta que 40% dos clientes estão na faixa de uso "baixo" e 9,6% estão "inativos", criam-se alertas inteligentes na planilha. Na rotina diária, a equipe de CS filtra a lista de clientes "inativos" e inicia contatos proativos, oferecendo trilhas de capacitação, materiais educacionais ou consultorias rápidas para incentivar o uso.

### 7. Time-to-Value (TTV)
*   **Como funciona:** É a métrica de tempo que indica o quão rápido o cliente experimenta o seu primeiro resultado de valor tangível (o chamado *"Aha Moment"*) após assinar o contrato ou criar uma conta.
*   **Para que serve:** Garantir uma primeira experiência de sucesso para engajar o usuário desde os primeiros dias, reduzindo a frustração e mitigando o risco de cancelamento precoce.
*   **Exemplo no dia a dia:** Em um software de contratação de profissionais (HRTech), o primeiro valor não é fazer o cadastro ou o primeiro login, mas sim publicar a primeira vaga de emprego de forma bem-sucedida. Para reduzir o TTV, em vez de deixar o usuário com uma tela em branco do zero, o time de CS e produto oferece um template de vaga pré-configurado que pode ser ativado em menos de 10 minutos. Quanto menor esse tempo até a primeira conquista, maior será a fidelização.

---

## 🛠 As Principais Ferramentas de Business Intelligence (BI)

Além das métricas, a estrutura de dados depende de ferramentas de análise e visualização para transformar registros brutos em decisões estratégicas.

### Looker Studio (antigo Google Data Studio)
*   **Como funciona:** É uma ferramenta gratuita e colaborativa do Google operada de forma 100% online, que permite criar relatórios visuais por meio de uma interface simples de arrastar e soltar.
*   **Para que serve:** Integra dados dispersos (como planilhas e dados de CRM) em dashboards dinâmicos e fáceis de interpretar, agilizando as decisões executivas.
*   **Exemplo no dia a dia:** No cotidiano operacional, você conecta sua planilha de faturamento ao Looker Studio. Nele, configura gráficos de pizza para exibir a divisão de serviços contratados e adiciona um "controle de período" (filtro de datas) para que os gestores possam ver as vendas diárias, semanais ou mensais com um único clique.

### Power BI
*   **Como funciona:** Solução de BI desenvolvida pela Microsoft que possui alta capacidade de processamento técnico, ampla integração com o ecossistema Office e recursos avançados de modelagem de dados.
*   **Para que serve:** Construir relatórios complexos, realizar análises de dados profundas e integrar bases de dados robustas e corporativas.
*   **Exemplo no dia a dia:** Em grandes corporações SaaS, o analista de BI integra o banco de dados SQL do produto com as informações financeiras do ERP e de atendimento no Power BI. Essa integração permite cruzar, por exemplo, o aumento do número de reclamações no suporte com a probabilidade automática de perda financeira por cliente.

### Planilhas Google (Google Sheets)
*   **Como funciona:** Software de edição de planilhas eletrônicas colaborativo em nuvem, ideal para manipulação, limpeza e organização ágil de dados.
*   **Para que serve:** Serve para armazenar tabelas de dados brutos (abas de dados de uso, faturamento e suporte) que servirão de fonte de dados para alimentar os dashboards visuais.
*   **Exemplo no dia a dia:** O time de CS exporta relatórios semanais de suporte do helpdesk e uso do sistema de maneira automatizada e cola esses dados em abas brutas na planilha. Utilizando funções como `VLOOKUP` ou `XLOOKUP` vinculadas pelo ID do cliente, cria-se uma planilha de pontuação que unifica os sinais de suporte, NPS e acessos para gerar um painel rápido de saúde operacional para as reuniões semanais.
