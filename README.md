# Relatório Analítico: Análise de Feedbacks de Clientes Bancários

### Resumo Executivo
A análise consolidada dos feedbacks aponta que a **estabilidade das plataformas digitais (Pix e App)** é o principal detrator da experiência atual, acumulando volumetria crítica de menções negativas e risco operacional imediato. Por outro lado, as **mecânicas de segurança preventiva** e a nova **jornada de investimentos** foram altamente elogiadas, consolidando-se como promotores de fidelização. Recomenda-se ação emergencial das equipes de TI e Produtos para correção imediata de crashes e timeouts nas transações corporativas e de varejo.

---

### Tabela de Diagnóstico e Planos de Ação

| Tema | Sentimento | Frequência Observada | Evidência Encontrada | Impacto para o Cliente | Ação Recomendada |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Instabilidade Pix** | Negativo | Alta | *"Pix dando erro de timeout toda vez que tento transferir em horário de pico..."*, *"Pix fora do ar justo no final do dia..."* | Impossibilidade de transacionar em momentos críticos, gerando quebra de confiança e migração para concorrentes. | Otimizar o gateway de mensageria do Pix e ajustar regras de timeout nas APIs de liquidação junto ao BACEN. |
| **Instabilidade App** | Negativo | Crítica | *"O aplicativo fecha sozinho depois da última atualização no iOS. Não consigo passar da tela de login."* | Bloqueio total de acesso aos serviços financeiros móveis, gerando fricção extrema e sobrecarga em canais alternativos. | Desenvolver e homologar hotfix urgente para sanar o crash na inicialização da versão iOS. |
| **Canais de Atendimento** | Negativo | Média | *"Fiquei mais de 30 minutos na linha esperando para renegociar minha parcela de crédito e a ligação caiu."* | Frustração severa com o tempo de espera e interrupção forçada na jornada de regularização de crédito/acordo. | Redimensionar a escala da equipe de retenção/crédito no Call Center e revisar a árvore de atendimento eletrônico (URA). |
| **Análise de Crédito** | Negativo | Média | *"Não consigo aumentar meu limite do cartão pelo app, mesmo enviando os comprovantes atualizados."* | Sensação de falta de autonomia, rigidez burocrática e atrito na concessão de crédito direto ao cliente qualificado. | Ajustar e flexibilizar os critérios do motor de crédito automático integrado ao upload de documentos via app. |
| **Performance App** | Neutro | Média | *"O app demora muito para carregar o saldo da conta corrente usando o 4G."* | Percepção de lentidão sistêmica que prejudica a usabilidade rápida no cotidiano. | Implementar estratégias de cache local para dados estáticos e otimizar o payload das APIs de consulta de saldo. |
| **Plataforma Digital** | Positivo | Alta | *"A nova interface de investimentos ficou excelente, consigo ver a rentabilidade..."*, *"Gostei muito dos novos fundos de renda fixa..."* | Aumento do engajamento com produtos de investimento, fidelização e elevação do Net Promoter Score (NPS). | Manter o roadmap de melhorias visuais e expandir o catálogo de produtos de investimentos com base no sucesso da interface. |
| **Segurança Digital** | Positivo | Média | *"Recebi um SMS suspeito e o agente financeiro do banco bloqueou preventivamente antes que eu caísse no golpe."* | Sentimento marcante de proteção, mitigação de perdas financeiras e alta percepção de valor devido à segurança ativa. | Promover institucionalmente a eficiência do agente inteligente de segurança e expandir notificações preventivas in-app. |
| **Atendimento Humano** | Positivo | Baixa | *"O atendimento na agência física foi rápido e o gerente resolveu meu problema com a assinatura digital."* | Fortalecimento do relacionamento tradicional e resolução ágil de problemas complexos na ponta física. | Disseminar as melhores práticas operacionais e de treinamento dessa agência de sucesso para as demais unidades da rede. |

---

### As 3 Principais Prioridades de Melhoria

1. **Correção do Crash do Aplicativo iOS (Urgência Crítica):** Sanar imediatamente a quebra do aplicativo na tela de login provocada pela última atualização, liberando o fluxo de acesso essencial para a base afetada.
2. **Estabilização do Gateway de Mensageria Pix (Urgência Alta):** Eliminar os erros de *timeout* em horários de pico, garantindo a resiliência operacional da funcionalidade mais utilizada do ecossistema bancário.
3. **Otimização do Escalonamento do Call Center para Crédito (Urgência Média):** Reduzir o tempo de espera nas filas de renegociação/crédito para conter a evasão de clientes e viabilizar a recuperação de ativos de forma fluida.

---

### Conclusão e Recomendações Estratégicas

**Curto Prazo (Próximos 30 dias):**
* Mobilizar uma força-tarefa composta por times de Engenharia de Software e QA para deploy urgente de patch corretivo no app móvel.
* Implementar rotinas extras de monitoramento de infraestrutura nas janelas de alta volumetria financeira (horários de almoço e final de tarde) para evitar gargalos nas requisições do Pix.

**Médio Prazo (De 2 a 6 meses):**
* Integrar o motor de inteligência de crédito ao aplicativo de forma mais transparente, permitindo que revisões de limites baseadas em novos comprovantes tenham retorno automatizado e ágil.
* Alavancar o feedback altamente positivo de Segurança Digital e Investimentos em campanhas de marketing de produto, utilizando a robustez do agente inteligente de proteção patrimonial e a clareza da nova carteira como diferenciais competitivos na aquisição de novos clientes.
