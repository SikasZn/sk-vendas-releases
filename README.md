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

Ele também guarda a ordem de venda, a data, a instalação agendada, o e-mail, os valores e o endereço. Você pode corrigir qualquer campo antes de salvar. Se o protocolo ou o CPF já estiverem cadastrados, o app avisa, e não deixa salvar o mesmo protocolo duas vezes.

<p align="center">
  <img src="imagens/nova-venda.png" alt="Tela de nova venda" width="900">
</p>

### 📑 Todas as vendas em uma lista

- Mostra o **dia e a hora** em que cada venda foi cadastrada.
- Você troca o **status** direto na lista:

| Status | Quando usar |
|---|---|
| 🟡 Aguardando biometria | A venda acabou de entrar |
| 🔵 Aguardando ativação | Biometria feita, falta ativar |
| 🟢 Ativado | Instalada |
| 🔴 Cancelado | Cancelada |
| 🟣 Desistência | O cliente desistiu |
| 🟥 Canc. 30 dias | Cancelada dentro de 30 dias |

- O campo **Cadastrado no CRM** muda entre **Sim** e **Não** com um clique.
- A busca encontra por nome, CPF, telefone, protocolo ou plano.
- Os filtros separam por período (hoje, 7 dias, este mês), por status e por CRM.
- Um clique no protocolo copia o número.

<p align="center">
  <img src="imagens/vendas.png" alt="Lista de vendas" width="900">
</p>

### 🔎 Detalhes de cada venda

Clique numa venda para ver tudo o que foi registrado: quando foi cadastrada, quando o status mudou pela última vez, os valores e o endereço. Ali também dá para editar os dados, **reagendar a instalação** (dia e horário), deixar uma observação ou excluir a venda.

<p align="center">
  <img src="imagens/detalhes.png" alt="Detalhes de uma venda" width="900">
</p>

### 📊 Dashboard

| Indicador | O que mostra |
|---|---|
| **Vendas cadastradas** | Total de vendas |
| **Cadastradas hoje** | Vendas que entraram hoje |
| **Instaladas** | Vendas com status Ativado |
| **Canceladas / desistência** | Cancelamentos, desistências e canc. 30 dias |

Também mostra:

- A lista das **vendas de hoje**.
- A divisão por **status**.
- Quantas vendas **ainda não foram cadastradas no CRM**.

Cada número abre a lista já filtrada.

### 📅 Instalações

Uma página só para as datas de instalação, logo abaixo do Dashboard no menu.

- **Instalações de hoje:** as vendas com instalação marcada para o dia, em ordem de horário, com o endereço. Dá para mudar o status e o CRM direto na tabela. A lista vira sozinha à meia-noite.
- **Todas as instalações:** cada venda com o dia da semana e uma etiqueta como **Hoje**, **Amanhã**, **Em 2 dias** ou **Há 3 dias**.
  - Filtros por próximas, passadas ou todas, por status, e busca por nome, CPF, telefone, protocolo ou endereço.
  - Se a data passou e a venda ainda não foi ativada, a etiqueta fica amarela.
- A data vem sozinha do pedido colado. Se a instalação for remarcada, é só trocar nos detalhes da venda.

<p align="center">
  <img src="imagens/instalacoes.png" alt="Página de instalações" width="900">
</p>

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
