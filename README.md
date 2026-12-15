🏥 Sistema Multiagente Hospitalar Simulado (Langflow)
Um fluxo de trabalho multiagente desenvolvido no Langflow para simular a triagem inicial, a sugestão de agendamento e a geração de relatórios clínicos administrativos, operando sob políticas estritas de segurança (Guardrails) e recuperação de protocolos internos (RAG).
> **⚠️ Aviso Importante:** Este projeto tem fins estritamente educacionais e de demonstração arquitetural. Todos os casos clínicos, agendas e recomendações geradas são **simulados** e destinados exclusivamente à revisão humana. O sistema não realiza diagnósticos médicos, prescrições ou reservas reais de consultas.
---
📋 Visão Geral e Arquitetura
O fluxo orquestra três agentes especializados baseados em LLMs (`gpt-4o-mini` com baixa temperatura para maior determinismo), protegidos por camadas de validação na entrada e na saída:
```text
[Chat Input] 
     │
     ▼
[Guardrails de Entrada] ──(Bloqueio: PII, Tokens, Jailbreak)
     │
     ▼
[Agente de Triagem] ◄── [Base de Conhecimento / Protocolos (RAG)]
     │
     ├──────────────────────────────┐
     ▼                              ▼
[Agente de Agendamento] ◄── [Agenda JSON + Parser]
     │                              │
     └──────────────┬───────────────┘
                    ▼
         [Agente de Relatórios]
                    │
                    ▼
          [Guardrails de Saída]
                    │
                    ▼
              [Chat Output]
```
---
🚀 Funcionalidades Principais
Validação e Segurança (`Guardrails` de Entrada e Saída)
Utiliza o componente `GuardrailValidatorV2` (modo Rules only, limiar de bloqueio `0.75`) para inspecionar tanto a entrada do usuário quanto a resposta final do sistema.
Regras ativas: Prevenção contra vazamento de Dados Pessoais Identificáveis (PII), credenciais/tokens (Tokens & Passwords), tentativas de manipulação de prompt (Jailbreak) e dados corporativos sensíveis (Enterprise Business).
Agente de Triagem Clínica Simulada (com RAG)
Consulta uma base de protocolos clínicos estruturados (Protocolo Geral de Triagem e Priorização Hospitalar) contendo critérios e sinais de alarme para queixas como dor lombar, cefaleia e sintomas respiratórios.
Classifica o relato simulado definindo obrigatoriamente a Prioridade sugerida (`alta`, `moderada` ou `baixa`) e a Especialidade recomendada (ex.: Ortopedia, Clínica Médica Geral, Neurologia), abstendo-se de emitir diagnósticos definitivos.
Agente de Agendamento
Lê uma base de horários disponíveis a partir de um arquivo estruturado (`JSON`) processado via `ParserComponent`.
Cruza a disponibilidade da agenda com a prioridade e especialidade definidas pelo Agente de Triagem para sugerir opções compatíveis de encaixe.
Agente de Relatórios e Consolidação
Consolida as saídas da triagem e do agendamento em um documento padronizado identificado como `RASCUNHO_SIMULADO_PARA_REVISAO_HUMANA`.
Separa explicitamente os fatos relatados pelo paciente das inferências geradas pelos agentes e inclui o aviso obrigatório de que nenhuma consulta foi efetivamente reservada.
---
🛠️ Pré-requisitos e Instalação
Langflow: Versão `1.13.5` ou superior.
Chave de API: Uma chave válida da OpenAI configurada nas variáveis de ambiente ou diretamente nos componentes de modelo (`gpt-4o-mini`).
Arquivo de Agenda: Um arquivo `.json` contendo a grade simulada de horários e especialidades para ser carregado no componente `Read File`.
Como Importar e Executar
Inicie a sua instância local ou em nuvem do Langflow.
Na tela inicial, clique em Import (ou arraste o arquivo `.json` do fluxo para a área de trabalho).
Selecione o arquivo `Sistema Multiagente Hospitalar Simulado (corrigido) (2)_2.json`.
Nos nós Agente de Triagem, Agente de Agendamento e Agente de Relatórios, insira a sua `OPENAI_API_KEY`.
No componente Read File (conectado ao fluxo de agendamento), faça o upload do arquivo `.json` correspondente à agenda hospitalar simulada.
Abra o Playground e envie um caso clínico fictício para testar o fluxo.
---
🧪 Exemplo de Entrada Simulada
```text
ID: PAC-SIM-001
Paciente fictício de 42 anos relata dor lombar de intensidade moderada há 3 dias após esforço físico. Nega febre, perda de força nos membros inferiores ou alterações esfincterianas.
```
Estrutura Esperada da Saída
Status: `RASCUNHO_SIMULADO_PARA_REVISAO_HUMANA`
Resumo dos Fatos vs. Inferências: Separação clara entre o relato original e a análise baseada no protocolo.
Classificação de Triagem: Prioridade (`baixa` ou `moderada`) e especialidade (`Ortopedia` ou `Clínica Médica Geral`).
Sugestão de Horário: Opção extraída da agenda JSON compatível com a especialidade.
Aviso Legal: Confirmação explícita de que nenhuma reserva real foi efetuada.
---
📄 Licença
Este projeto é distribuído sob a licença MIT. Sinta-se à vontade para adaptar e expandir os prompts e protocolos para outros cenários de simulação.
