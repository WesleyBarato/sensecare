# 🏥 SenseCare

> Plataforma de monitoramento de sinais vitais e gestão de alertas para enfermagem.

## 🎯 Visão do Produto

> **PARA** enfermeiros de plantão
> **QUE** precisam monitorar múltiplos pacientes simultaneamente sem estar no quarto.
> **O** SenseCare
> **É UMA** plataforma de monitoramento integrado (Wearable + Web)
> **QUE** envia alertas vibratórios diretos no pulso em caso de anomalias vitais ou horários de remédios.
> **DIFERENTEMENTE DE** campainhas de quarto sonoras ou checagens manuais periódicas,
> **O NOSSO PRODUTO** garante tempo de resposta imediato e direcionado, reduzindo o risco de óbito ou atraso na medicação.

---

## 👥 Persona e Contexto

**Perfil:** Enfermeiro (Usuário do Smartwatch/Central)

### 🔴 A Dor (O Problema)
> "Estou dando banho no paciente do quarto 3 e toca uma campainha no corredor. Não sei se é grave (quarto 5 infartando) ou simples (quarto 2 quer água). Tenho que parar o banho para ver."

### 🟢 Solução SenseCare
O sistema identifica a criticidade e notifica: **"Quarto 5 - Pressão 18/10 - Crítico"**. O enfermeiro sabe imediatamente que precisa correr.

---

## 🛠 Funcionalidades do Sistema

### 1. Gestão de Pacientes
* **Admissão:** Cadastrar paciente (Nome, Leito).
* **Edição:** Editar dados do paciente.
* **Vínculo IoT:** Vincular ID da pulseira ao paciente.
* **Listagem:** Visualizar todos os pacientes internados.

### 2. Gestão de Enfermagem
* **Cadastro:** Cadastrar enfermeiros.
* **Edição:** Editar dados do enfermeiro.
* **Atribuição:** Vincular quais pacientes estão sob responsabilidade de qual enfermeiro.
* **Login:** Acesso via CPF e Senha.

### 3. Monitoramento e Alertas (Core)
* **Cadastrar dados de saúde:** Histórico básico.
* **Definir parâmetros vitais individuais:**
    * *Exemplo:* "Para o Seu José, alertar se a pressão passar de 14/9".
    * *Exemplo:* "Para a Dona Maria, alertar se passar de 16/10".
* **Agendamento de Medicação:** O "despertador" do remédio.

### 4. Simulador (Ambiente de Teste)
* **Simular disparo de alerta:** Botão de pânico na interface web para testar o fluxo de notificação (ex: Simular Pressão Alta).

### 5. Dashboard de Monitoramento (Central de Comando)
* **Visualização em Cards:** Exibição de todos os pacientes internados (Ideal para TV no posto de enfermagem).
* **Alerta Visual:** Mudança de cor no card em caso de anomalia (Verde = OK, Vermelho = Crítico).
* **Ação de Resposta:** Botão no alerta para "Dar baixa" (indica que o enfermeiro está indo atender).

---

## 🚀 Priorização (MVP)

O foco do desenvolvimento segue a seguinte ordem de prioridade (Lean Inception):

### 🔥 Alta Prioridade (Obrigatório para o MVP)
* Cadastro de Paciente (Admissão).
* **Dashboard de Monitoramento:** Cards coloridos reagindo ao estado do paciente.
* **Simulador:** Botão para simular Pressão Alta e disparar o alerta visual.

### ⚠️ Média Prioridade
* Tela de Login (Pode ser simplificada inicialmente).
* Cadastro de Enfermeiro (Pode iniciar com usuário único/fixo).

### 🧊 Baixa Prioridade (Futuro/Corte)
* Editar dados completos do paciente.
* Histórico de alertas passados.
* Gráficos de evolução clínica.

---

## 💻 Como Rodar o Projeto

*(Preencher esta seção com os comandos de instalação)*

1. Clone o repositório
2. Instale as dependências: `npm install`
3. Configure o banco de dados...
4. Rode o projeto: `npm start`
