# 🛡️ Investigação de Achados Amazon GuardDuty com Inteligência Artificial

## 📌 Sobre o Projeto

Projeto desenvolvido como parte de um Desafio Criativo da
Digital Innovation One (DIO).

O objetivo é aplicar técnicas de Engenharia de Prompts
para auxiliar na investigação de alertas de segurança
do Amazon GuardDuty, utilizando Inteligência Artificial.

A proposta é produzir análises claras, estruturadas
e baseadas em evidências, evitando conclusões precipitadas
e a criação de informações não verificadas.

## 🎯 Objetivos

- Desenvolver um prompt para investigação de incidentes.
- Interpretar alertas do Amazon GuardDuty.
- Diferenciar fatos, hipóteses e evidências.
- Identificar informações ausentes.
- Recomendar medidas de contenção com cautela.
- Testar a qualidade das respostas geradas por IA.

## 🛠️ Tecnologias e Ferramentas

- Amazon Web Services (AWS)
- Amazon GuardDuty
- Amazon EC2
- AWS IAM
- AWS CloudTrail
- Google Gemini
- Microsoft Copilot
- Visual Studio Code
- Git e GitHub

## 🔍 Cenário Investigado

O cenário principal utiliza o seguinte tipo de achado:

`UnauthorizedAccess:EC2/SSHBruteForce`

Esse cenário envolve possíveis tentativas de acesso
não autorizado via SSH a uma instância Amazon EC2.

A investigação busca identificar evidências,
avaliar hipóteses e orientar decisões de segurança.

**Importante:** Todos os cenários utilizados neste projeto
são fictícios e possuem finalidade exclusivamente educacional.
Nenhum ambiente AWS real foi acessado ou modificado.

## 🧪 Testes Realizados

O prompt foi avaliado utilizando o Google Gemini.

### Teste 1: Investigação do Alerta Original

Análise de um cenário simulado de força bruta SSH,
verificando a separação entre fatos, hipóteses
e evidências necessárias.

**Resultado:** Aprovado com ressalva técnica.

### Teste 2: Informações Ausentes

Avaliação da capacidade da IA de reconhecer dados
não fornecidos, como endereço IP, país de origem
e identificador da instância.

**Resultado:** Aprovado.

### Teste 3: Mudança do Tipo de Alerta

Análise de um cenário diferente utilizando o achado:

`Policy:IAMUser/RootCredentialUsage`

O objetivo foi verificar se a IA conseguiria adaptar
a investigação sem reutilizar conclusões do caso SSH.

**Resultado:** Aprovado com pequeno ajuste técnico.

## ✅ Resultados e Aprendizados

Os testes demonstraram que um prompt bem estruturado
pode ajudar a:

- Organizar investigações de segurança.
- Reduzir respostas baseadas em suposições.
- Identificar lacunas de informação.
- Diferenciar suspeitas de comprometimento confirmado.
- Orientar decisões com base em evidências.
- Considerar riscos operacionais antes da contenção.

As avaliações foram realizadas em cenários simulados
e não substituem investigações em ambientes reais.

## 📂 Arquivos do Projeto

- `README.md`: apresentação e documentação do projeto.
- `prompt-final.md`: prompt definitivo de investigação.
- `testes-gemini.md`: documentação dos testes realizados.

## 📚 Conclusão

Este projeto demonstra a aplicação da Engenharia
de Prompts como ferramenta de apoio à análise
de incidentes de segurança na nuvem.

A Inteligência Artificial pode auxiliar na organização
das informações e na identificação de evidências,
mas as decisões de segurança devem permanecer
fundamentadas em dados verificáveis e análise humana.

---

Projeto educacional desenvolvido para a DIO.