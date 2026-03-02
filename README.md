Olá rede, esse foi o desafio de análise de dados do TelecomX, proposto nos cursos da Alura com a Oracle, busquei fazer as análises da maneira mais crítica possível e o código de forma prática e que me desse as visões necessárias para a análise.

Foi proposto o desafio de analisar a evasão de clientes da Telecom X, o objetivo da análise é basicamente entender o porque do número significativo de cancelamento dos clientes, a análise passou por diversas colunas da base de dados e foi feita uma análise crítica dos dados disponíveis, onde foram plotados gráficos para auxiliar na análise e facilitar a visualização e compreendimento dos dados, o que ajuda a trazer insights e facilita a tomada de decisões.

Iniciamos o projeto importando a base de dados, que estava no formato json. Na primeira tentativa vimos que existiam colunas importantes faltando, visto que tínhamos dicionários aninhados dentro do arquivo, o que fez com que todas as colunas não fossem exibidas, sendo assim, precisamos normalizar essas colunas para obter todas as informações corretamente. Na fase de limpeza e tratamento de dados, removemos dados nulos para facilitar na análise.

Na parte de EDA, fizemos uma análise rebuscada sobre os dados numéricos e categórios da base de dados, todos ligados ao churn, em que podemos ver como esses dados se relacionavam e identificamos alguns comportamentos que podem nos mostrar caminhos para diminuição do cancelamento de assinaturas.

Por fim, trago minhas conclusões baseadas na análise dos dados da Telecom X.

A partir desse gráfico que  mostra a desidade entre o tempo de contrato e o cancelamento de assinaturas, podemos perceber que a maioria dos cancelamentos são feitos por clientes com pouco tempo de contrato, 50% do cancelamento é feito por clientes que tem até 10 meses de contrato, isso mostra que precisamos tomar novas iniciativas que prendam o cliente no período inicial do seu contrato com a empresa, sejam essas iniciativas, descontos para contratos semestrais e desconto progressivo para contratos maiores, como anuais ou bi-anuais, descontos nos primeiros 3 meses de contrato, entre outras possíveis medidas.

<img width="1304" height="542" alt="image" src="https://github.com/user-attachments/assets/618efa02-6fcc-4951-a520-dc049d3e9953" />


Esse gráfico mostra a relação do churn com o tipo de contrato do cliente, o que reforça o que foi falado anteriormente, de que clientes com contratos mensais tendem a cancelar o contrato com maior facilidade, por isso, temos um churn maior nos primeiros meses, logo, contratos anuais ou de dois anos, podem ser mais efetivos. 

<img width="640" height="542" alt="image" src="https://github.com/user-attachments/assets/7180f244-a583-480e-acc0-fa022e88b2d9" />


Outro fator importante que eu analisei foi a relação do churn com o tipo de serviço de internet contratado, a partir do gráfico abaixo podemos observar que clientes que contratam o serviço de internet por fibra óptica tem índices maiores de cancelamento, o que pode ser ocasionado por um mal funcionamento deste serviço ou por constantes instabilidades, então deve ser debatido com o setor responsável para entender se o serviço de fato está passando por problemas e a partir disso quais medidas podem ser tomadas para melhorá-lo e assimm, diminuir o cancelamento de clientes.

<img width="640" height="542" alt="image" src="https://github.com/user-attachments/assets/378c0278-bc47-4731-80e2-4d4021ee3483" />


Ao analisar o gráfico de evasão de clientes por meio de pagamento, podemos observar que a maioria dos clientes que fazem o cancelamento são os que pagam por meio de 'eletronic check' ou cheque eletrônico, isso pode ser um indicativo da dificuldade de realizar os pagamentos por esse meio, o que gera um incômodo ao cliente, com isso, o setor comercial pode tentar retirar esse meio de pagamento ou, no período de compra, indicar outro meio de pagamento ao cliente afim de diminuir esse transtorno e tornar a experiência de compra mais simplificada, aumentando a adesão do cliente.

<img width="652" height="543" alt="image" src="https://github.com/user-attachments/assets/ddfbfa30-8790-4996-8feb-2296092589ed" />

