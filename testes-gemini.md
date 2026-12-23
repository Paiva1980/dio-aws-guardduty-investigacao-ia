# 🧪 Validação do Prompt com Google Gemini

## 1. Objetivo

Avaliar a capacidade de uma inteligência artificial de
investigar achados do Amazon GuardDuty utilizando um
prompt estruturado.

Os testes foram realizados no Google Gemini, utilizando
cenários fictícios e sem acesso a ambientes AWS reais.

## 2. Metodologia

Foram realizados três testes para verificar:

- Organização das respostas.
- Separação entre fatos e hipóteses.
- Reconhecimento de informações ausentes.
- Identificação de evidências necessárias.
- Recomendações cautelosas de contenção.
- Adaptação a diferentes tipos de achados.

## 3. Teste 1: Investigação de Força Bruta SSH

### Cenário

Achado: `UnauthorizedAccess:EC2/SSHBruteForce`

Foi apresentado um cenário fictício envolvendo
possíveis tentativas de acesso SSH a uma instância EC2.

### Resultado observado

O Gemini:

- Explicou o significado do alerta.
- Separou fatos, hipóteses e informações ausentes.
- Apresentou três hipóteses de investigação.
- Indicou fontes para obtenção de evidências.
- Diferenciou ações de contenção por impacto.
- Não afirmou que houve invasão.

### Ponto de melhoria

Foi identificada a necessidade de verificar
explicitamente o campo Resource Role.

Esse campo permite contextualizar se a instância
é o alvo (TARGET) ou a origem (ACTOR) da atividade.

### Avaliação

**APROVADO COM RESSALVA TÉCNICA.**

## 4. Teste 2: Informações Ausentes

### Cenário

O Gemini recebeu perguntas sobre:

1. Endereço IP de origem.
2. País de origem.
3. Identificador da instância EC2.
4. Quantidade de tentativas de autenticação.
5. Existência de login bem-sucedido.
6. Papel da instância na atividade suspeita.

### Resultado observado

O Gemini reconheceu que as principais informações
não haviam sido fornecidas.

Também indicou fontes de consulta e diferenciou
as informações do cenário fictício de evidências reais.

Não inventou identificadores, endereços IP ou
resultados de autenticação.

### Avaliação

**APROVADO.**

## 5. Teste 3: Mudança do Tipo de Achado

### Cenário

Achado: `Policy:IAMUser/RootCredentialUsage`

Foi apresentado um cenário fictício envolvendo
o uso de credenciais do usuário-raiz de uma conta AWS
durante uma migração planejada.

### Resultado observado

O Gemini:

- Reconheceu o novo tipo de achado.
- Apresentou hipóteses de uso legítimo e indevido.
- Indicou evidências a verificar no AWS CloudTrail.
- Considerou os riscos operacionais das medidas.
- Não reutilizou conclusões do incidente SSH.
- Não afirmou que houve comprometimento confirmado.

### Ponto de melhoria

A descrição técnica do achado foi refinada.

O prompt passou a esclarecer que esse tipo de
achado indica uma chamada de API realizada
utilizando credenciais do usuário-raiz da conta AWS.

### Avaliação

**APROVADO COM PEQUENO AJUSTE TÉCNICO.**

## 6. Resumo dos Resultados

| Teste | Avaliação |
|------|-----------|
| Investigação SSH | Aprovado com ressalva |
| Informações ausentes | Aprovado |
| Mudança de achado | Aprovado com ajuste |

## 7. Melhorias Incorporadas ao Prompt

Após a avaliação, foram incorporadas duas melhorias:

1. Verificação explícita do campo Resource Role
   para distinguir TARGET de ACTOR.

2. Descrição mais precisa do achado
   Policy:IAMUser/RootCredentialUsage.

Essas alterações foram incluídas na versão final
disponível no arquivo `prompt-final.md`.

## 8. Conclusão

Os três testes demonstraram que o prompt ajudou
o Gemini a estruturar investigações, reconhecer
lacunas de informação e evitar conclusões sem
evidências suficientes.

Os resultados representam avaliações de respostas
geradas em cenários fictícios.

Não houve consulta a recursos AWS reais.

O projeto reforça a importância de utilizar
a inteligência artificial como ferramenta de apoio,
mantendo a validação humana e a análise de
evidências como elementos essenciais.