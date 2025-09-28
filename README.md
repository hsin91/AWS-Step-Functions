# AWS-Step-Functions
Anotações e insights adquiridos durante a prática
AWS Step Functions Study
Este repositório foi criado como material de apoio e referência prática para o estudo e implementação do AWS Step Functions. Ele aborda os conceitos fundamentais, benefícios, modelos de projeto e exemplos práticos de validações e integração com AWS Lambda.

1. AWS Step Functions? (Conceitos)
O AWS Step Functions é um serviço de orquestração serverless que permite coordenar os componentes de aplicações distribuídas usando fluxos de trabalho visuais, chamados de Máquinas de Estado (State Machines).

Em vez de escrever código complexo para gerenciar a lógica da aplicação, a passagem de dados, o tratamento de erros e as tentativas (retries), você define seu fluxo como uma série de estados em uma linguagem baseada em JSON, a Amazon States Language (ASL).
Benefícios Chave do Step Functions
O Step Functions se destaca em casos de uso que exigem gerenciamento de processos complexos, distribuição e resiliência.

3. Projeto Modelo: Orquestração de Processos de Negócio
Um modelo comum de projeto com Step Functions é a Orquestração de um Processo de Negócio de ponta a ponta.

4. Realizando Validações no Step Functions
A validação do fluxo e da entrada é crucial. Podemos realizar validações de duas formas principais:

A. Validação Estrutural (Choice State)
O estado Choice é usado para adicionar lógica de if/else (ramificação) ao fluxo de trabalho, com base nos dados de entrada (Input) ou no resultado de um estado anterior.
