# 🚀 Projeto IoT M2M - Migração Claro Connect

## 📋 Visão Geral

Projeto de migração de serviços IoT/M2M de uma plataforma legada para a nova base **Claro Connect**, voltada para clientes corporativos de grande porte (a partir de **300 mil linhas**).

A estratégia de Quality Assurance (QA) tem como objetivo assegurar a continuidade operacional dos serviços e a integridade das informações, validando regras de elegibilidade, mapeamentos DE-PARA, parametrizações de rede e estabilidade do tráfego em todas as etapas da virada.

---

## 🎯 Objetivo

Garantir a integridade dos dados, regras de negócio e conectividade ponta a ponta durante a transição da base legada para a **Claro Connect**, minimizando riscos operacionais e assegurando critérios objetivos de validação e rollback.

---

## 📌 Escopo dos Testes e Atividades

* **Saneamento de Base e Cadastro:** Identificação e higienização de linhas suspensas, canceladas e planos não elegíveis à migração, além da criação da conta na nova base e input das informações.
* **Mapeamento DE-PARA:** Conferência e validação de valores, planos, **APN**, **SMS Broker**, **SCHAR** e **SMS** para manter a integridade na migração.
* **Janela de Freezing:** Bloqueio operacional de alterações no cadastro do cliente por **7 dias antes** e **2 dias depois** da virada.
* **Execução na Madrugada:** Migração realizada em janela de madrugada com acompanhamento técnico da squad e abertura de sala dedicada para o cliente monitorar o tráfego em tempo real.
* **Pós-Migração (24h), Rollback e Corte:** Acompanhamento intensivo do tráfego no dia seguinte para decisão de eventual *rollback*; após **24 horas** com validação de sucesso, cancelamento das linhas na base antiga.
* **Validação e Ferramentas:** Conferência massiva em **planilhas**, validações estruturais via **mobile** e gestão/abertura de chamados no **Jira**.

---

## 📂 Estrutura do Repositório

* `README.md` — Documentação principal e plano de testes da migração.
* `evidencias` — Registros e evidências das validações executadas.
* `SGIoT_NovosClientes_LOCALIZA_FICTICIO.xlsx` — Planilha fictícia de apoio para cadastro e saneamento de clientes.
* `validacao_janela2_FICTICIO.xlsx` — Planilha fictícia de conferência e validação de janela de migração.
