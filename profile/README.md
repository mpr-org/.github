<p align="center">
  <img src="https://raw.githubusercontent.com/mpr-org/.github/main/profile/assets/mpr-ai-platform-labs.jpg"
       alt="MPR · AI &amp; Platform Labs" width="720">
</p>

# IA em produção é um problema de plataforma

Acredito que IA só gera valor quando roda com a disciplina de qualquer sistema de produção: custo, segurança, observabilidade e governança. Este laboratório existe para mostrar isso construindo.

## Como o trabalho é feito aqui

- **Decisão escrita, não lembrada.** 58 decisões de arquitetura registradas e 455 pull requests mesclados desde junho de 2024.
- **Aprender construindo, de ponta a ponta.** Estudo vira código que roda e resultado medido. Os números desta página foram contados nos repositórios em 07/12/2026.

## O que está sendo construído

| Frente | O que é | Em números |
| --- | --- | --- |
| **AI Gateway** | Laboratório do curso "AI Gateway na prática": governança e roteamento de LLMs com LiteLLM | [Repositório aberto](https://github.com/mpr-org/mpr-curso-ai-gateway-na-pratica-publico), 5 aulas publicadas |
| **AWS multi-conta** | Landing zone com OpenTofu e Terragrunt: organização, identidade, contas de log e de segurança | 9 módulos versionados, 82 testes |
| **Kubernetes** | Plugin de troubleshooting com agentes de IA e verificador de saúde de addons em Go | 18 agentes especialistas, 22 skills |
| **Proteção de dados pessoais** | Guarda de PII (LGPD) para agentes de IA e repositórios | 4 camadas: agente, commit, pull request e varredura diária |
| **IA aplicada ao agro** | AgroNúcleo, agente de IA agronômica | 59 arquivos de teste no agente |

> **Um dado do laboratório.** Ligar um guardrail que segura a resposta para inspecionar levou o tempo até o primeiro token de 45 ms para 260 ms, com provedor simulado. Num modelo real, a espera passa a ser a resposta inteira. Vale o custo? [Veja como foi medido](https://github.com/mpr-org/mpr-curso-ai-gateway-na-pratica-publico/blob/main/compartilhado/guardrails/README.md).

## Quer ver por dentro?

33 dos 34 repositórios são privados. Mostro o código, as decisões e os resultados ao vivo: [fale comigo no LinkedIn](https://www.linkedin.com/in/marcio-ribeiro-b4314822/).

---

**In English.** MPR · AI & Platform Labs is a personal engineering lab built on one belief: AI in production is a platform problem. The work covers an AI gateway course lab (LiteLLM), an AWS multi-account landing zone (OpenTofu and Terragrunt), Kubernetes troubleshooting tooling and a personal-data guard for AI agents. Most repositories are private; live walkthroughs on request.

<sub>Mantido por Marcio Ribeiro · números medidos em 07/12/2026</sub>
