---
title: "Agilizza — Plataforma de Inteligência Fiscal"
date: 2024-06-01
description: "Plataforma SaaS para monitoramento e automação de obrigações fiscais. Automatiza a consulta de certidões negativas, situação fiscal, DTE, DET e DJE de forma contínua e auditável."
type_label: "Plataforma Web / SaaS"
tags: ["RPA", "PHP", "Laravel", "MySQL", "Python"]
emoji: "💻"

automations:
  - group: "Certidões negativas"
    items:
      - name: "CND Federal"
        source: "Receita Federal / PGFN"
        description: "Emissão e renovação automática da certidão de débitos federais e da dívida ativa da União, com controle de validade de cada CNPJ."
      - name: "Certidões estaduais"
        source: "SEFAZ de cada UF"
        description: "Consulta e emissão das certidões de regularidade fiscal estadual, tratando as particularidades de cada portal."
      - name: "Certidões municipais"
        source: "Prefeituras"
        description: "Emissão das certidões negativas municipais em portais que mudam de sistema de uma cidade para outra."
  - group: "Situação fiscal"
    items:
      - name: "Situação fiscal federal"
        source: "Receita Federal / e-CAC"
        description: "Consulta periódica da situação fiscal com download do relatório, sinalizando pendências e débitos em aberto."
      - name: "Situação fiscal estadual"
        source: "SEFAZ estaduais"
        description: "Acompanhamento da situação fiscal e cadastral nos estados, com notificação sempre que algo muda."
  - group: "Domicílios eletrônicos"
    items:
      - name: "DTE — Domicílio Tributário Eletrônico"
        source: "e-CAC e SEFAZ estaduais"
        description: "Captura das mensagens das caixas postais tributárias, consolidadas em um único ambiente e com alerta de novas comunicações."
      - name: "DET — Domicílio Eletrônico Trabalhista"
        source: "Caixa postal da Auditoria-Fiscal do Trabalho"
        description: "Monitoramento da caixa postal trabalhista de várias empresas ao mesmo tempo, com notificação de novas mensagens."
      - name: "DJE — Domicílio Judicial Eletrônico"
        source: "Tribunais"
        description: "Coleta centralizada das comunicações processuais enviadas pelos tribunais, separando mensagens lidas e não lidas."
---

A **Agilizza** surgiu da AGILIZZA TECNOLOGIA (ex-BPO INNOVA) como uma plataforma SaaS voltada para escritórios contábeis e departamentos fiscais que precisam monitorar a situação tributária de múltiplos CNPJs de forma contínua e sem intervenção manual.

## O que o sistema faz

- Dashboard com visão consolidada da saúde fiscal da carteira de clientes
- Alertas proativos para vencimentos, inconsistências e novas notificações fiscais
- Histórico auditável de todas as consultas e documentos capturados

## Automações que desenvolvi

Cada consulta que antes exigia entrar em um portal de cada vez, CNPJ por CNPJ, virou um robô executado de forma recorrente para toda a carteira.

{{< automacoes >}}

## Contexto e impacto

Desenvolvido do MVP à versão em produção, o projeto envolveu tanto o backend quanto a camada de automação responsável pelas interações com portais governamentais. A plataforma passou a ser usada por escritórios contábeis para monitorar carteiras de centenas de CNPJs, garantindo conformidade fiscal e evitando surpresas com certidões vencidas ou notificações não monitoradas.
