# Segundo Cérebro — Cibersegurança Defensiva

Um caderno de anotações com IA que estuda comigo, a partir de fontes que eu mesmo selecionei, usando o Gemini Notebook (antigo NotebookLM), do Google.

## Tema e objetivo

**Tema:** Cibersegurança defensiva para quem está começando na área de tecnologia.

**Objetivo:** montar um especialista que me ajude a entender os riscos mais comuns, as camadas de defesa e o que estudar primeiro em segurança, respondendo apenas com base em fontes confiáveis e mostrando de onde tirou cada resposta.

## Fontes que entraram (e por que confio nelas)

| Fonte | Por que entrou |
|---|---|
| [OWASP Top 10](https://owasp.org/www-project-top-ten/) | Referência mundial, mantida pela OWASP Foundation, dos riscos mais críticos em aplicações web. |
| [Segurança na nuvem — AWS](https://aws.amazon.com/pt/security/) | Documentação oficial da AWS sobre como proteger cargas de trabalho na nuvem: identificar, prevenir, detectar e responder. |
| [MITRE ATT&CK](https://attack.mitre.org/) | Base de conhecimento pública e gratuita das táticas e técnicas reais usadas por adversários, mantida pela MITRE. |

A fonte da CISA (https://www.cisa.gov/cybersecurity) foi tentada, mas o Gemini Notebook recusou a importação por restrições da página. Preferi seguir com três fontes bem escolhidas a encher o notebook sem critério. Nenhuma fonte tem dado pessoal.

## Diretriz de comportamento

> Comporte-se como um especialista em cibersegurança defensiva que ensina quem está começando na área de tecnologia. Responda apenas com base nas fontes, cite de onde veio cada afirmação, use linguagem simples e foque em defesa, boas práticas e carreira, nunca em ataque a terceiros.

## Perguntas que fiz (e de quais fontes vieram as respostas)

### 1. Quais são os riscos mais comuns para quem está começando a proteger sistemas e por quê?

Vulnerabilidades em aplicações web por falta de cultura de desenvolvimento seguro (OWASP Top 10); erros humanos e falhas de gestão de acessos e permissões, agravados por processos manuais (AWS); e exposição a táticas e técnicas reais de adversários, cuja falta de conhecimento dificulta montar defesas (MITRE ATT&CK). A resposta fechou com o ciclo de boas práticas da AWS: identificar, prevenir, detectar e responder/corrigir.

### 2. Como funciona a defesa em profundidade e quais camadas devo priorizar?

Estruturar a proteção em várias etapas — identificar, prevenir, detectar, responder/corrigir — em vez de depender de um único ponto (AWS). Camadas a priorizar: aplicação e código seguro (OWASP Top 10), identidade, permissões e infraestrutura com automação (AWS) e modelo de ameaças com mitigações (MITRE ATT&CK), mantendo visibilidade contínua.

### 3. O que um profissional júnior de segurança deve estudar primeiro, segundo as fontes?

Começar por segurança em aplicações web e pelo OWASP Top 10 (OWASP), depois comportamento dos atacantes e modelos de ameaças com o MITRE ATT&CK (MITRE) e fundamentos de segurança em infraestrutura e nuvem nas fases identificar, prevenir, detectar e responder (AWS), apostando em automação e nos recursos abertos e gratuitos da OWASP e da MITRE.

## Material gerado

No Estúdio do notebook, gerei um mapa mental ("Cibersegurança Mapa Mental") a partir das três fontes, para revisar o tema visualmente.

## Link do notebook

https://notebook.google.com/notebook/80e2e4f3-9b07-44d2-b3a6-8fd2a0c3f8e4

Qualquer pessoa com o link pode ver o notebook (somente leitura).

## O que aprendi

Escolher bem as fontes vale mais que quantidade: três referências sólidas já rendem respostas citadas e um roteiro de estudos. O mesmo jeito de estudar serve para qualquer tema — selecionar as fontes com critério e usar a IA para organizar o que elas dizem.
