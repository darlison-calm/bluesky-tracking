# Roteiro: Radar do Bluesky

## Parte 1 - Ouvir (Python)

- [ ] **1. Conhecer a fonte**

  *WebSocket: conexão que fica aberta, e o servidor manda dados sem parar.*
  - Como isso muda seu programa, comparado a pedir uma página e receber uma resposta só?
  - O que você já sabe sobre as mensagens, e o que só verá conectando?

- [ ] **2. Receber as primeiras mensagens**
  - Qual é o menor programa que prova que a conexão funciona?
  - Como ele vai parar depois de poucas mensagens?

- [ ] **3. Entender uma mensagem**

  *JSON: texto organizado em pares de nome e valor.*
  - Onde estão o texto, o autor, a data e o idioma?
  - Toda mensagem é um post novo? Que outras ações podem chegar?
  - Quais campos às vezes faltam?

- [ ] **4. Escolher o que guardar**
  - De quais campos você precisa para alertar e para analisar depois?
  - O que identifica um post sem confundi-lo com outro?
  - Há várias datas na mensagem? O que cada uma significa?

## Parte 2 - Filtrar

- [ ] **5. Encontrar os termos**
  - Como tratar maiúsculas, acentos, plurais e hashtags?
  - Em que textos "dbt" ou "airflow" podem aparecer com outro sentido?
  - Um post com dois termos conta como um ou dois?

- [ ] **6. Reconhecer uma conversa**
  - O que "junto" significa: no mesmo post, na mesma frase ou perto?
  - Que post contém "airflow" e um termo, mas não é a conversa que você procura?

- [ ] **7. Conferir o filtro**
  - Que exemplos devem passar, e quais devem ser barrados?
  - Como testar sem depender da internet?
  - Como descobrir posts bons que o filtro deixou escapar?

## Parte 3 - Alertar

- [ ] **8. Enviar ao Telegram**
  - O que a mensagem precisa ter para você decidir em 5 segundos se vale abrir?
  - Onde guardar a senha do bot para ela nunca ir para o Git?

- [ ] **9. Evitar excesso e repetição**
  - Como saber que um post já foi avisado, mesmo após reiniciar?
  - O que fazer se surgirem 50 alertas em um minuto?

- [ ] **10. Tratar falhas do Telegram**
  - Se o Telegram demorar, o que acontece com os posts que chegam?
  - Quais erros merecem nova tentativa, e quantas vezes?

## Parte 4 - Não parar

- [ ] **11. Sobreviver a mensagens ruins**
  - Uma mensagem estranha deve derrubar o programa?
  - Se você ignorar o erro, como saberá que ele aconteceu?

- [ ] **12. Reconectar**
  - Como perceber que a conexão morreu se nenhum erro apareceu?
  - Quanto esperar antes de tentar de novo? E se falhar outra vez?
  - Como recuperar o que foi publicado durante a queda?

  *Dica: procure "cursor" na documentação do Jetstream.*

- [ ] **13. Saber se está saudável**

  *Log: diário do que o programa fez.*
  - Que números mostram que tudo vai bem?
  - Como diferenciar "ninguém falou de dbt" de "meu programa parou"?

## Parte 5 - Guardar (MinIO e Parquet)

- [ ] **14. Conhecer o MinIO**

  *MinIO: programa que imita o S3 no seu computador.*

  *Bucket: o espaço principal onde os arquivos ficam.*
  - Em que guardar ali difere de guardar em uma pasta comum?
  - O que precisa continuar existindo se o MinIO for reiniciado?

- [ ] **15. Entender o Parquet**

  *Parquet: arquivo que guarda os dados por coluna.*
  - Por que isso ajuda a contar termos por dia?
  - Que tipo terá cada coluna? E se um campo vier vazio?

- [ ] **16. Definir o que gravar**
  - Você vai gravar todos os posts ou só os filtrados?
  - Se mudar os termos daqui a um mês, o que terá perdido?

- [ ] **17. Juntar em micro-lotes**

  *Micro-lote: grupo pequeno de posts gravado de uma vez.*
  - O que há de ruim em um arquivo por post? E em um só por dia?
  - O que decide a hora de gravar? E se chegarem poucos posts?

- [ ] **18. Organizar os arquivos**
  - Como achar os dados de um dia sem abrir todos os arquivos?
  - O dia é o da publicação ou o da chegada? Em qual fuso horário?
  - Como impedir que um arquivo apague outro?

- [ ] **19. Tratar falhas na gravação**
  - Se o MinIO cair, onde os posts esperam, e até que limite?
  - O que acontece com o lote em memória quando o programa é encerrado?
  - Se gravar duas vezes o mesmo lote, como perceber?

- [ ] **20. Conferir o que foi gravado**
  - Quantos posts passaram no filtro, e quantos estão nos arquivos?
  - Se os números diferirem, como achar onde o post sumiu?

## Parte 6 - Analisar (dbt e Airflow)

- [ ] **21. Ler os arquivos com SQL**
  - O MinIO guarda arquivos. Quem vai executar o SQL sobre eles?
  - Que pergunta simples prova que a leitura está certa?

- [ ] **22. Transformar com dbt**

  *dbt: organiza consultas SQL em passos que dependem uns dos outros.*
  - Quais passos levam do post bruto à contagem por dia?
  - Em qual passo os repetidos devem sair?
  - "Mais citado" conta posts, autores ou aparições da palavra?

- [ ] **23. Testar com dbt**
  - Que regras os dados nunca podem quebrar?
  - Se um teste falhar, o resultado ainda deve ser publicado?

- [ ] **24. Agendar com Airflow**

  *Airflow: executa tarefas na hora e na ordem combinadas.*
  - Quais tarefas cabem nele? Por que o script que ouve não cabe?
  - Como saber que o dia terminou e os arquivos já chegaram?
  - Rodar o mesmo dia duas vezes dá o mesmo resultado?

- [ ] **25. Tratar falhas na análise**
  - Se um dia falhar, como refazer só ele?
  - Como você ficará sabendo que falhou?

## Parte 7 - Conferir tudo

- [ ] **26. Seguir um post do começo ao fim**
  - Publicando um post de teste, em quantos lugares ele deve aparecer?
  - Quanto tempo leva da publicação até o alerta?

- [ ] **27. Quebrar de propósito**
  - O que se perde se você desligar a internet, o MinIO e o script, um de cada vez?
  - O que se repete quando tudo volta?

- [ ] **28. Avaliar se o radar é útil**
  - Em uma semana, quantos alertas foram úteis?
  - Um termo subiu por interesse real ou porque um autor repetiu muito?
  - Que decisão de estudo você tomaria com esses dados?
