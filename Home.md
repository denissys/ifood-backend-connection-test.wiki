# Realtime State Events

## Objetivo
A solução de **realtime state events** tem como objetivo capturar a disponibilidade de aplicações e dispositivos, podendo ser um Mobile App, sensores de IoT, aplicações em geral.

## Arquitetura

### Big Pigture

![](https://lh4.googleusercontent.com/GxMM_guKdDxWnGrzKDMwDChWKsHk-z22tPB-NqO8H3urdcResVtZIxq0XSNEqT9RveL0bwGAcoTYktqta_f5=w2560-h1398-rw)

### Componentes

* **V1**
  * **Client Emulator**
    * _Microservice que emula dispositivos / aplicações que necessitam publicar o estado de Keep-Alive em uma solução de Pub/Sub_
  * **Client State Manager**
    * _Microservice que recebe o estado de Keep-Alive dos clients, escutando as mensagens do servidor MQTT (Subscribe channel), persistindo os eventos em uma base de dados in-memory (Redis)_
  * **Client Metrics Manager**
    * _Microservice responsável por consolidar os dados de Keep-Alive dos clients gerando métricas, como disponibilidade dos clients, qualidade do tempo de conexão, gerar score dos sellers, etc_
  * **Schedule API**
    * _Rest API (microservice) responsável pela geração e consulta de eventos de agendamento dos sellers, onde eles podem programar períodos onde estarão offline de forma programada_

### Conclusão

O foco desse projeto foi criar uma solução que possa atender uma grande volumetria de clients fornecendo dados de Keep-Alive em tempo real de maneira simples e leve. No caso de dispositivos mobile / IoT, foi pensado em algo que consuma pouca banda de dados e pouca bateria, além de uma solução segura e que possa garantir a qualidade do serviço.

A arquitetura escolhido foi a de microservices e Pub/Sub, além de banco de dados In-Memory e NoSQL, para que a solução seja escalável em uma solução de Infraestrutura em Cloud. Todos os microservices podem ser conteinerizados e ter um processo de CI/CD simples que não gere indisponibilidade dos dispositivos ou que gerem perda de dados durante o processo deploy.

### Planejamento/Pendências

Alguns requisitos precisam ser continuados tanto para melhoria quanto para dar continuidade no MVP desse produto de **Realtime State Events**.

* **V1**
  * **Client State Manager**
    * _Gravar lista de timestamp de cada minuto do client_
  * **Client Metrics Manager**
    * _Persistir métricas no Banco de Dados ou por uma API (V2)_
    * _Implementar o conceito de Pub/Sub Channel do Redis_
  * **Schedule API**
    * _Implementar regras de validação de negócio mais fortes_