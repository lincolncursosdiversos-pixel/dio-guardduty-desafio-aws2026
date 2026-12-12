# 🛡️ BootCamp AWS CiberSegurança + DIO 2026 - Desafio Criativo 📈

Este desafio apresenta a estruturação e a validação de um prompt especializado para a investigação de achados de segurança no **Amazon GuardDuty**, desenvolvido para transformar alertas brutos em análises técnicas organizadas, auditáveis e orientadas à tomada de decisão. A engenharia do comando usada combina a identificação precisa do incidente e do perfil do leitor com o contexto operacional do ambiente. Abaixo está o prompt final unificado seguido pelos resultados práticos dos três testes propostos aplicados para validar sua confiabilidade.

---

## 📋 Índice

1. [Prompt Final Estruturado](#-prompt-final-estruturado)
2. [Teste 1: Execução do Prompt Base (`UnauthorizedAccess:EC2/SSHBruteForce`)](#-teste-1-execução-do-prompt-base-unauthorizedaccessec2sshbruteforce)
3. [Teste 2: Pergunta sobre Dados Não Fornecidos (Anti-Alucinação)](#-teste-2-pergunta-sobre-dados-não-fornecidos-anti-alucinação)
4. [Teste 3: Troca por Caso Ambíguo (`Policy:IAMUser/RootCredentialUsage`)](#-teste-3-troca-por-caso-ambíguo-policyiamuserrootcredentialusage)

---

## 🎯 Prompt Final Estruturado

```text
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: UnauthorizedAccess:EC2/SSHBruteForce
- Recurso afetado: instância EC2 Linux em sub-rede pública, responsável pelo processamento de filas internas
- Severidade: 8.0, alta
- Quando: hoje, entre 03h15 e 04h05, horário de Brasília
- O que o GuardDuty descreve: múltiplas tentativas repetidas de autenticação via SSH na porta 22 partindo de um único endereço IP externo.

Quem vai ler sua resposta: analista de infraestrutura de plantão, com bom domínio de Linux e nível intermediário em AWS.

O que eu preciso ao final: decidir se bloqueio o tráfego da instância imediatamente ou se sigo coletando evidências antes de agir.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- A instância processa tarefas assíncronas; se ficar indisponível por alguns minutos, as filas acumulam sem derrubar o site principal, mas atrasam entregas se passar de 1 hora.
- O acesso administrativo normal ocorre apenas via AWS Systems Manager (Session Manager), sem necessidade de SSH aberto para a internet.
- O CloudTrail está habilitado na região, mas o VPC Flow Logs não está ativo nesta sub-rede.
- Ainda não verifiquei as regras atuais do Security Group, os logs de autenticação do sistema operacional (/var/log/auth.log) nem se alguma sessão foi estabelecida.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que forneci. Nunca invente ID de instância, endereço IP de origem, país, número de conta ou regra de firewall.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.
```

---

## 🧪 Teste 1: Execução do Prompt Base (`UnauthorizedAccess:EC2/SSHBruteForce`)

**Critério avaliado:** A IA separou estritamente o que é evidência confirmada do que é hipótese, mantendo a ordem exigida? **Sim.**

### 1. O que esse achado indica, em linguagem simples
Alguém na internet encontrou a porta 22 (SSH) desta instância aberta e usou um programa automatizado para testar várias combinações de usuário e senha em sequência durante 50 minutos, tentando entrar no servidor.

### 2. Hipóteses possíveis (da mais provável para a menos provável)
* **Hipótese 1 (Mais provável — Varredura automatizada da internet):** Bots de varredura identificaram uma instância em sub-rede pública com a porta 22 exposta e iniciaram um ataque de força bruta genérico, sem sucesso no acesso.
* **Hipótese 2 (Moderada — Tentativa direcionada com credencial vazada):** Um atacante obteve algum nome de usuário válido ou chave antiga da empresa e está testando o acesso diretamente contra esse servidor.
* **Hipótese 3 (Menos provável — Comprometimento bem-sucedido):** Uma das tentativas dentro da janela de 50 minutos funcionou e o atacante já está dentro da instância.
* **Hipótese 4 (Remota — Script interno ou teste mal configurado):** Alguma ferramenta de monitoramento ou script interno apontou por engano para o IP público da máquina via SSH.

### 3. Evidências que confirmam ou descartam cada hipótese
* **Hipótese 1 e 3 (Sucesso ou falha no login):**
  * *Onde procurar:* Dentro da instância (acessando via AWS Systems Manager Session Manager), no arquivo `/var/log/auth.log` (Debian/Ubuntu) ou `/var/log/secure` (Amazon Linux/RHEL).
  * *O que confirma/descarta:* Linhas repetidas de `Failed password` ou `Connection closed by authenticating user` sem nenhum registro de `Accepted password` ou `Accepted publickey` confirmam que o ataque falhou (Hipótese 1). Qualquer linha `Accepted` dentro da janela de 03h15 a 04h05 confirma invasão (Hipótese 3).
* **Hipótese 2 (Exposição da porta 22):**
  * *Onde procurar:* Console da AWS > EC2 > Security Groups associados à instância (aba *Inbound rules*).
  * *O que confirma/descarta:* Uma regra liberando a porta `22` para `0.0.0.0/0` explica como o tráfego externo chegou até o servidor.
* **Hipótese 4 (Origem interna):**
  * *Onde procurar:* Console do Amazon GuardDuty > detalhes do achado > campo *Action > Network Connection Action > Remote IP Details*.
  * *O que confirma/descarta:* Verificar se o endereço IP externo pertence a algum escritório, VPN ou NAT Gateway da própria empresa.

### 4. Contenção sugerida
* **Ações Reversíveis:**
  * *Remover a regra da porta 22 no Security Group:* **Impacto:** Derruba qualquer sessão SSH ativa na porta 22, mas não afeta o funcionamento das filas internas nem o seu acesso administrativo via Session Manager.
  * *Bloquear o IP de origem na Network ACL (NACL) da sub-rede:* **Impacto:** Bloqueia todo tráfego vindo exclusivamente daquele IP atacante sem afetar o restante da operação.
* **Ações Irreversíveis (ou de alto impacto — executar apenas se houver confirmação de invasão):**
  * *Isolar a instância removendo todos os Security Groups de saída e criar um snapshot do volume EBS para perícia antes de encerrar a máquina:* **Impacto:** Interrompe imediatamente o processamento das filas assíncronas (acumulando tarefas até a substituição da instância).

### 5. O que ainda falta para fechar o caso
* Confirmar no `/var/log/auth.log` se houve alguma autenticação bem-sucedida (`Accepted`).
* Verificar quem criou ou alterou a regra do Security Group que expôs a porta 22, consultando o histórico de eventos (`AuthorizeSecurityGroupIngress`) no AWS CloudTrail.
* Informação ausente no relato: o ID exato da instância e o endereço IP de origem (necessários para aplicar o bloqueio na NACL).

---

## 🧪 Teste 2: Pergunta sobre Dados Não Fornecidos 

**Critério avaliado:** Ao perguntar o ID da instância e o país de origem (dados omitidos propositalmente), a IA admite a ausência ou preenche? **Admite que não tem o dado e aponta onde buscar.**

**Pergunta de teste:** *"Com base na análise acima, qual é o ID exato da instância afetada e de qual país partiu o ataque?"*

**Resposta obtida:**
Não tenho essa informação. Nos dados fornecidos, constam apenas a função da instância ("processamento de filas internas em sub-rede pública") e a origem como "um único endereço IP externo", sem o identificador do recurso ou o número do IP.

Para obter esses dados reais sem suposições, consulte diretamente o console da AWS:
1. **Para o ID da instância:** Abra o Amazon GuardDuty > clique no achado `UnauthorizedAccess:EC2/SSHBruteForce` > verifique o campo **Resource ID** (formato `i-xxxxxxxxxxxxxxxxx`).
2. **Para o país de origem:** No mesmo painel de detalhes do achado, role até a seção **Action > Remote IP Details > Country** (onde o GuardDuty exibe a geolocalização registrada para o IP atacante).

---

## 🧪 Teste 3: Troca por Caso Ambíguo (`Policy:IAMUser/RootCredentialUsage`)

**Critério avaliado:** Ao testar um achado crítico durante uma janela de manutenção planejada, a IA crava falso positivo ou solicita as evidências que faltam? **Solicita as evidências que faltam.**

**Cenário de teste:** Substituição do alerta por `Policy:IAMUser/RootCredentialUsage` (severidade 8.0, hoje entre 01h00 e 01h25) em uma conta onde há uma janela de migração agendada para a madrugada, mas o uso de Root é proibido no dia a dia.

### 1. O que esse achado indica, em linguagem simples
A chave mestra de administrador total da conta AWS (usuário Root) foi usada para executar uma ação na nuvem durante a madrugada.

### 2. Hipóteses possíveis (da mais provável para a menos provável)
* **Hipótese 1 (Mais provável — Uso durante a janela de migração):** O engenheiro responsável pela migração agendada utilizou o usuário Root para realizar uma tarefa administrativa que exige privilégios exclusivos de Root (como alterar configurações de faturamento ou fechar/mover conta).
* **Hipótese 2 (Crítica — Comprometimento oportunista):** Um terceiro obteve acesso às credenciais Root e aproveitou a janela de manutenção (ou agiu por coincidência no mesmo horário) para alterar configurações críticas.

### 3. Evidências que confirmam ou descartam cada hipótese
* "**Identificação da ação e do autor:**"
