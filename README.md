<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imagens/logo-escuro.svg">
    <img src="imagens/logo-claro.svg" alt="SK VENDAS" width="360">
  </picture>
</p>

<p align="center">
  <b>Controle das suas vendas do dia a dia, do pedido colado até a instalação.</b>
</p>

<p align="center">
  <a href="https://github.com/SikasZn/sk-vendas-releases/releases/latest"><img src="https://img.shields.io/github/v/release/SikasZn/sk-vendas-releases?label=vers%C3%A3o&color=059669" alt="Versão"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-047857" alt="Windows">
  <img src="https://img.shields.io/badge/atualiza%C3%A7%C3%A3o-autom%C3%A1tica-4ade80" alt="Atualização automática">
  <img src="https://img.shields.io/badge/linha-SK-06140E" alt="Linha SK">
</p>

<p align="center">
  <a href="https://github.com/SikasZn/sk-vendas-releases/releases/latest"><b>⬇ Baixar a versão mais recente</b></a>
</p>

---

<p align="center">
  <img src="imagens/dashboard.png" alt="Dashboard do SK VENDAS" width="900">
</p>

## O que o SK VENDAS faz

O SK VENDAS faz parte da linha SK, junto com o SK Fire Starter e o SK Task Starter. Ele organiza as vendas do dia: você cola o pedido, o app puxa os dados sozinho e você acompanha cada venda até a instalação.

### 📋 Cadastro em um colar

Copie o pedido inteiro do sistema e cole no app, com **Ctrl+V** ou com o botão **Colar**. O SK VENDAS lê o texto e preenche sozinho:

- **Nome completo** do cliente
- **CPF**, com conferência dos dígitos
- **Telefone**, dando preferência ao celular
- **Plano** selecionado
- **Protocolo**
- **Mensalidade com desconto:** o app calcula o valor do plano menos o desconto do plano. Por exemplo, *R$ 189,99 − R$ 80,00 = R$ 109,99 por 12 meses*. O desconto da taxa de habilitação não entra nessa conta.

Ele também guarda a ordem de venda, a data, a instalação agendada, o e-mail, o total da ordem e o endereço. Você pode corrigir qualquer campo antes de salvar. Se o protocolo ou o CPF já estiverem cadastrados, o app avisa, e não deixa salvar o mesmo protocolo duas vezes.

<p align="center">
  <img src="imagens/nova-venda.png" alt="Tela de nova venda" width="900">
</p>

### 🎨 Cores dos status

Cada status tem a sua cor, que aparece na caixa do status. As linhas ficam neutras, para a tela não ficar poluída. O status e o CRM (**Sim** / **Não**) mudam direto na linha.

| Status | Cor |
|---|---|
| Aguardando biometria | 🔵 Azul |
| Aguardando ativação | 🟡 Amarelo |
| Executando | 🩷 Rosa |
| Ativada | 🟢 Verde |
| Cancelada | ⚪ Cinza |
| Desistência | 🔴 Vermelho |
| Canc. 30 dias | ⚫ Cinza-escuro |

### 🗓️ Vendas do dia e todas as vendas

- **Vendas do dia:** as vendas de hoje. Muda sozinho para o dia seguinte à meia-noite, e as setas ‹ › ou o calendário mostram qualquer outro dia.
- **Vendas:** todas as vendas, separadas automaticamente pelo dia em que foram feitas (por exemplo, *SEGUNDA - FEIRA - 07/12/2026*), com busca e filtros por período, status e CRM.
- Colunas: nome (com telefone e plano), CPF, mensalidade com desconto, instalação, CRM, status e **observações**, que você escreve direto na linha. A busca também procura nas observações.

<p align="center">
  <img src="imagens/vendas-do-dia.png" alt="Vendas do dia" width="900">
</p>

<p align="center">
  <img src="imagens/vendas.png" alt="Todas as vendas, separadas por dia" width="900">
</p>

### 📅 Instalações do dia e todas as instalações

- **Instalações do dia:** as instalações de hoje, em ordem de horário, com uma coluna de **observações** para escrever direto na linha.
- **Instalações:** todas as instalações, separadas automaticamente por data (*INSTALAÇÕES - 10/12/2026*), com etiquetas como **Hoje**, **Amanhã** ou **Em 2 dias**. Os filtros mostram as próximas, as passadas ou todas, e dá para filtrar por status e buscar.
- **Canceladas saem das instalações:** vendas com status Cancelada ou Canc. 30 dias deixam de aparecer aqui e continuam em Vendas. Se o status mudar de novo, elas voltam.
- Se a data passou e a venda ainda não foi ativada, a linha ganha a etiqueta **Atrasada**.

**Reagendamento automático:** escreva na observação, por exemplo, *"Reagendar para dia 12/12"*. A instalação sai do dia atual e vai sozinha para 12/12, mantendo o horário. Também funciona só com o dia (*"Reagendar para dia 19"*), com **manhã** ou **tarde** (*"Reagendar 16/12 - Manhã"*) ou com o horário novo (*"reagendar p/ 18/12 13:00 - 18:00"*). Vale tanto em Instalações quanto em Vendas.

**A data da venda não muda:** reagendar altera só a data da instalação. A data da venda aparece nas instalações, embaixo do CPF, e só muda se você a corrigir nos detalhes.

<p align="center">
  <img src="imagens/instalacoes-do-dia.png" alt="Instalações do dia com observações" width="900">
</p>

<p align="center">
  <img src="imagens/instalacoes.png" alt="Todas as instalações, separadas por data" width="900">
</p>

### 🔎 Detalhes de cada venda

Clique numa venda para ver tudo o que foi registrado: quando foi cadastrada, quando o status mudou pela última vez, o valor do plano, o desconto e o endereço. Ali também dá para editar os dados, reagendar a instalação (dia e horário), deixar uma observação ou excluir a venda.

<p align="center">
  <img src="imagens/detalhes.png" alt="Detalhes de uma venda" width="900">
</p>

### 📊 Dashboard

| Indicador | O que mostra |
|---|---|
| **Vendas cadastradas** | Total de vendas |
| **Vendas de hoje** | Vendas feitas hoje |
| **Instaladas** | Vendas com status Ativada |
| **Canceladas / desistência** | Cancelamentos, desistências e canc. 30 dias |

Também mostra:

- A lista das vendas de hoje.
- A divisão por status.
- Quantas vendas ainda não foram cadastradas no CRM.

Cada número abre a lista já filtrada.

### 🌗 Tema claro e escuro

O visual da linha SK, agora em verde, com tema escuro e tema claro.

<p align="center">
  <img src="imagens/tema-claro.png" alt="Dashboard no tema claro" width="900">
</p>

## Segurança e conta

- Para entrar, você usa a **mesma conta da linha SK**.
- Cada usuário **só vê as próprias vendas**. Isso é garantido pelo banco de dados, não só pelo app.
- A sessão fica salva protegida pelo Windows, então você não precisa entrar de novo a cada vez que abre o app.

## Instalação

1. Abra a **[página da última versão](https://github.com/SikasZn/sk-vendas-releases/releases/latest)**.
2. Baixe o arquivo `SK-VENDAS-Setup-x.y.z.exe`.
3. Execute o instalador e entre com a sua conta.

> O Windows pode mostrar o aviso "O Windows protegeu o computador", porque o instalador não tem assinatura digital. Clique em **Mais informações → Executar assim mesmo**.

## Atualizações

O SK VENDAS procura versões novas sozinho. Quando sai uma atualização, ele baixa em segundo plano e instala ao fechar o app. Se preferir, dá para reiniciar e atualizar na hora. Não é preciso baixar o instalador de novo.

---

<p align="center">
  <sub>Os dados que aparecem nas imagens são fictícios.</sub>
</p>
