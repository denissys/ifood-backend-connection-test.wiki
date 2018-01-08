# Realtime state events

## Objetivo
A solução de **realtime state events** tem como objetivo capturar a disponibilidade de aplicações e dispositivos, podendo ser um Mobile App, sensores de IoT, aplicações em geral.

## Arquitetura

### Big Pigture

![](https://lh4.googleusercontent.com/GxMM_guKdDxWnGrzKDMwDChWKsHk-z22tPB-NqO8H3urdcResVtZIxq0XSNEqT9RveL0bwGAcoTYktqta_f5=w2560-h1398-rw)

### Componentes

* Client Emulator
  * Microservice que emula dispositivos / aplicações que necessitam publicar o estado de Keep-Alive em uma solução de Pub/Sub
* Client State Manager
  * Microservice que recebe o estado de Keep-Alive dos clients, escutando as mensagens do servidor MQTT (Subscribe channel), persistindo os eventos em uma base de dados in-memory (Redis)
* Client Metrics Manager
  * Microservice responsável por consolidar os dados de Keep-Alive dos clients gerando métricas, como disponibilidade dos clients, qualidade do tempo de conexão, gerar score dos sellers, etc.
* Schedule API
  * Rest API (microservice) responsável pela geração e consulta de eventos de agendamento dos sellers, onde eles podem programar períodos onde estarão offline de forma programada
