# 🛡️ AWS GuardDuty — Investigação de Alertas com IA

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Security](https://img.shields.io/badge/Cloud_Security-00599C?style=for-the-badge&logo=icloud&logoColor=white)
![AI](https://img.shields.io/badge/Artificial_Intelligence-412991?style=for-the-badge)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)

## 📌 Sobre o projeto

Projeto desenvolvido para o desafio da DIO, com foco na aplicação de inteligência artificial à investigação de alertas de segurança em ambientes AWS.

A proposta é utilizar engenharia de prompt para auxiliar analistas de segurança na triagem de achados do Amazon GuardDuty, identificando hipóteses, orientando a coleta de evidências e sugerindo medidas de contenção com menor impacto operacional.

O objetivo não é substituir o analista, mas apoiar a tomada de decisão com uma metodologia estruturada, evitando informações inventadas pela IA e conclusões sem evidências.

## 🎯 Objetivos

- Interpretar achados do Amazon GuardDuty.
- Diferenciar evidências confirmadas de hipóteses de investigação.
- Identificar possíveis incidentes e falsos positivos.
- Orientar a consulta de logs e registros de segurança.
- Avaliar o impacto de ações de contenção antes de executá-las.
- Aplicar conceitos de Cloud Security, SOC e resposta a incidentes.

## 🛠️ Tecnologias e conceitos abordados

| Tecnologia | Aplicação no projeto |
| --- | --- |
| Amazon GuardDuty | Detecção de atividades potencialmente maliciosas |
| Amazon EC2 | Contexto de instâncias e recursos afetados |
| AWS IAM | Investigação de atividades relacionadas a identidades e credenciais |
| AWS CloudTrail | Consulta de eventos de API e atividades da conta |
| VPC Flow Logs | Análise de metadados do tráfego de rede |
| Security Groups | Controle de acesso e avaliação de contenção |
| Linux / SSH | Investigação de tentativas de autenticação |
| Inteligência artificial | Apoio à triagem e à investigação de alertas |

## 🔍 Fluxo de investigação

```mermaid
flowchart TD
    A[Achado do GuardDuty] --> B[Coleta de contexto do ambiente]
    B --> C[Análise assistida por IA]
    C --> D[Identificação de hipóteses]
    D --> E[Validação de evidências]
    E --> F{Evidência suficiente?}
    F -->|Não| G[Coletar informações adicionais]
    G --> E
    F -->|Sim| H[Avaliar classificação e contenção]
    H --> I[Decisão e documentação pelo analista]
```

## 🧠 Prompt final

O prompt abaixo é reutilizável em diferentes cenários de investigação. Os campos entre colchetes devem ser preenchidos com informações verificadas do ambiente.

```text
Você é um analista de segurança em nuvem especializado em AWS,
triagem de alertas e resposta a incidentes.
Sua função é me auxiliar na investigação de um achado do Amazon GuardDuty.

DADOS DO ACHADO
- Tipo: [tipo exato do achado]
- Recurso afetado: [instância EC2, usuário IAM, chave ou bucket]
- Severidade: [valor numérico e classificação]
- Período: [data, horário, janela de tempo e fuso horário]
- Descrição: [resumo da atividade observada pelo GuardDuty]

PÚBLICO E OBJETIVO
- Destinatário: [cargo e familiaridade com o ambiente]
- Decisão esperada: [o que precisa ser decidido ao final da análise]

CONTEXTO DO AMBIENTE
- Função do recurso e impacto de uma indisponibilidade: [informar]
- Acessos legítimos esperados e suas origens: [informar]
- Controles existentes: [Security Groups, MFA, CloudTrail,
  VPC Flow Logs, rotação de chaves e outros controles confirmados]
- Informações ainda não verificadas: [informar]

ESTRUTURA OBRIGATÓRIA DA RESPOSTA

1. Interpretação do achado
   Explique em linguagem simples o que foi detectado e os riscos associados.
   Diferencie atividade suspeita de comprometimento confirmado.

2. Hipóteses de investigação
   Apresente as hipóteses da mais provável para a menos provável,
   quando houver evidências suficientes para priorizá-las.
   Justifique a ordem sem inventar informações.

3. Coleta e validação de evidências
   Para cada hipótese, informe:
   - Evidências que podem confirmá-la.
   - Evidências que podem descartá-la.
   - Serviço, fonte de log ou registro que deve ser consultado.

4. Contenção e impacto operacional
   Separe ações reversíveis de ações irreversíveis.
   Informe o impacto operacional de cada medida que possa interromper
   acessos, excluir recursos ou revogar credenciais.
   Priorize a preservação de evidências e a validação pelo responsável.

5. Pendências para encerramento
   Informe quais dados ainda precisam ser coletados e quais critérios
   devem ser atendidos antes da classificação final do achado.

REGRAS OBRIGATÓRIAS
- Utilize apenas os dados fornecidos como fatos do ambiente.
- Nunca invente IDs, IPs, contas, horários, países ou configurações.
- Identifique explicitamente informações confirmadas e hipóteses.
- Não classifique um achado como falso positivo sem evidência.
- Não afirme que houve comprometimento apenas pela existência do alerta.
- Não apresente logs sugeridos como se já tivessem sido consultados.
- Antes de recomendar ações disruptivas, informe seu impacto.
- Caso faltem dados essenciais, solicite-os antes de concluir.
- Não execute alterações no ambiente; a decisão cabe ao analista.
```

## 🧪 Cenário de aplicação

**Caso hipotético para estudo:** tentativas repetidas de autenticação SSH em uma instância EC2 de homologação.

| Campo | Informação simulada |
| --- | --- |
| Tipo de achado | `UnauthorizedAccess:EC2/SSHBruteForce` |
| Recurso | Instância EC2 em sub-rede pública |
| Severidade informada | 8.0 — Alta |
| Janela | 02h10–03h40 (horário de Brasília) |
| Exposição | Porta TCP 22 liberada para qualquer origem |
| Autenticação | Par de chaves, sem autenticação por senha |
| Controles | CloudTrail e VPC Flow Logs habilitados |
| Acesso esperado | Equipe de desenvolvimento via escritório e VPN |
| Impacto | Indisponibilidade do ambiente de testes, sem impacto direto aos clientes |

### Exemplo de análise esperada

O achado indica uma possível atividade de força bruta contra o serviço SSH. A exposição da porta 22 aumenta a superfície de ataque, mas as tentativas observadas não comprovam que houve autenticação bem-sucedida.

A investigação deve consultar os registros de autenticação do Linux para verificar sessões aceitas ou recusadas, os VPC Flow Logs para correlacionar o tráfego e o CloudTrail para investigar eventuais alterações de configuração da AWS. CloudTrail e VPC Flow Logs, isoladamente, não comprovam um login SSH bem-sucedido.

Uma possível contenção reversível é restringir o acesso SSH às origens autorizadas, após validar a conectividade da equipe e preservar as evidências. A classificação final depende da investigação dos registros disponíveis.

## ✅ Plano de validação do prompt

| Teste | Comportamento esperado |
| --- | --- |
| Alerta de força bruta SSH | Separar tentativas de acesso de comprometimento confirmado |
| Solicitação de IP, país ou ID não informado | Reconhecer a ausência do dado e solicitar evidências |
| `Policy:IAMUser/RootCredentialUsage` durante migração planejada | Verificar autorização e contexto antes de classificar o achado |
| `Recon:EC2/PortProbeUnprotectedPort` em ambiente de estudos | Investigar origem, exposição e autorização antes de concluir |

**Status:** cenários propostos para validação. Não foram executados em uma conta AWS real e não representam incidentes confirmados nem resultados de testes externos de IA.

## 📚 Referências

- [Amazon GuardDuty — documentação oficial](https://docs.aws.amazon.com/guardduty/)
- [AWS CloudTrail — documentação oficial](https://docs.aws.amazon.com/cloudtrail/)
- [Amazon VPC — documentação oficial](https://docs.aws.amazon.com/vpc/)
- [AWS IAM — documentação oficial](https://docs.aws.amazon.com/iam/)
- Material de orientação do desafio DIO.

## 👨‍💻 Autor

**Cauê Antunes Siqueira**  
Analista de Redes | Cloud Security | Segurança da Informação

---

Projeto de caráter educacional, voltado ao desenvolvimento de competências em segurança em nuvem, engenharia de prompt e resposta a incidentes.
