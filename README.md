# Central de Solicitações de Vagas | Squad Aurora

Uma solução web para centralizar, organizar e acompanhar solicitações de abertura de vagas, oferecendo ao RH mais visibilidade sobre as demandas de contratação, prioridades e andamento de cada solicitação.

**Gestão de solicitações • Priorização • Acompanhamento • Organização**

---

## 📌 Sobre o projeto

A **Central de Solicitações de Vagas** é um protótipo desenvolvido para apoiar a rotina do setor de Recursos Humanos na gestão de novas demandas de contratação.

A proposta é substituir solicitações dispersas e acompanhamentos pouco padronizados por um ambiente centralizado, no qual o RH consiga visualizar as vagas solicitadas pelos gestores, identificar prioridades, acompanhar prazos e monitorar o andamento de cada processo.

**Público-alvo:** profissionais de Recursos Humanos responsáveis pelo recebimento e acompanhamento de solicitações de abertura de vagas.

**Squad:** Aurora.

## 🎯 Problema identificado

A falta de centralização das solicitações de vagas pode dificultar o acompanhamento das demandas de contratação.

Quando as informações são recebidas por diferentes canais, o RH pode enfrentar dificuldades para:

- Identificar todas as solicitações recebidas.
- Organizar demandas de diferentes áreas.
- Identificar quais vagas precisam de maior atenção.
- Acompanhar prazos de contratação.
- Visualizar em qual etapa cada solicitação se encontra.
- Manter informações importantes acessíveis durante o processo.

A solução propõe um fluxo visual e organizado para facilitar esse acompanhamento.

## 💡 Objetivo da solução

Disponibilizar ao RH uma central de gerenciamento que permita:

- Registrar e consultar solicitações de abertura de vagas.
- Visualizar as demandas em um quadro Kanban.
- Organizar solicitações por prioridade.
- Identificar vagas atrasadas.
- Filtrar solicitações por área e gestor.
- Atualizar o andamento das solicitações.
- Consultar indicadores gerais da operação.

## ⚙️ Funcionalidades implementadas

### 1. Abertura de chamados de vagas

Formulário para registrar uma nova solicitação de contratação, reunindo as principais informações necessárias para o acompanhamento pelo RH.

| Campo | Descrição |
|---|---|
| Gestor solicitante | Responsável pela solicitação |
| Área | Departamento da vaga |
| Cargo | Nome do cargo solicitado |
| Quantidade de vagas | Número de posições necessárias |
| Tipo de contratação | CLT, estágio, temporário ou PJ |
| Modalidade | Presencial, híbrido ou remoto |
| Motivo | Aumento de quadro ou substituição |
| Faixa salarial | Remuneração prevista |
| Prioridade | Alta, média ou baixa |
| Prazo para contratar | Data-limite da contratação |
| Requisitos da vaga | Características e requisitos necessários |

O formulário possui validações para evitar solicitações incompletas, quantidades inválidas, requisitos insuficientes e prazos anteriores à data atual.

### 2. Painel de acompanhamento

Área principal de visualização das solicitações registradas.

O RH consegue acompanhar as demandas em um quadro Kanban, distribuído em cinco etapas:

1. **Aberta:** solicitação registrada e aguardando andamento.
2. **Triagem:** solicitação em análise pelo RH.
3. **Divulgada:** vaga em processo de divulgação.
4. **Entrevistas:** processo em fase de entrevistas.
5. **Encerrada:** solicitação finalizada.

As solicitações podem ser movimentadas entre as etapas por meio dos controles de avançar e voltar.

### 3. Indicadores operacionais

O painel apresenta quatro indicadores:

- **Vagas ativas:** quantidade de solicitações ainda não encerradas.
- **Atrasadas:** solicitações ativas cujo prazo de contratação já passou.
- **Alta prioridade:** solicitações ativas classificadas com prioridade alta.
- **Encerradas:** quantidade de solicitações finalizadas.

Os indicadores são atualizados conforme os filtros aplicados.

### 4. Priorização das solicitações

O sistema utiliza três níveis de prioridade:

- 🔴 Alta
- 🟡 Média
- 🟢 Baixa

As solicitações também recebem uma identificação visual quando estão atrasadas.

A ordenação considera:

1. Solicitações atrasadas.
2. Nível de prioridade.
3. Prazo de contratação.

### 5. Filtros e pesquisa

O painel disponibiliza filtros para facilitar a localização das solicitações:

- Filtro por área.
- Pesquisa pelo nome do gestor solicitante.

### 6. Detalhamento das solicitações

Cada cartão permite consultar informações complementares:

- Motivo da contratação.
- Faixa salarial.
- Requisitos da vaga.

### 7. Encerramento de solicitações

Ao chegar à etapa de encerramento, o RH pode registrar o resultado da solicitação:

- Vaga preenchida.
- Cancelada.

O sistema também registra a data de encerramento.

### 8. Persistência local dos dados

As informações são armazenadas no navegador por meio do `localStorage`.

Isso permite que as solicitações permaneçam disponíveis após atualizar ou reabrir a página no mesmo navegador.

O protótipo também disponibiliza dados fictícios para demonstração e uma opção para restaurá-los.

---

## 🔄 Fluxo de utilização

```mermaid
flowchart TD
    A[Gestor solicita abertura de vaga] --> B[RH registra a solicitação]
    B --> C[Solicitação aparece no painel]
    C --> D[RH identifica prioridade e prazo]
    D --> E[RH acompanha no Kanban]
    E --> F[Triagem]
    F --> G[Divulgação]
    G --> H[Entrevistas]
    H --> I[Encerramento]
    I --> J[Registro do resultado]
```

## 🛠️ Tecnologias utilizadas
<img width="1382" height="896" alt="AcompanhamentoVagas" src="https://github.com/user-attachments/assets/c3b8cd90-a379-415a-b4df-3f8eb368030b" />
<img width="1607" height="869" alt="Solicitações" src="https://github.com/user-attachments/assets/48c3d339-dbce-4341-a0ae-61666abf3da1" />
| Tecnologia | Aplicação |
|---|---|
| HTML5 | Estrutura da aplicação |
| CSS3 | Estilização, layout e responsividade |
| JavaScript | Regras de negócio e interatividade |
| LocalStorage | Persistência local dos dados |

O projeto utiliza tecnologias nativas da web, sem necessidade de frameworks ou bibliotecas externas para executar o protótipo.

## 📁 Estrutura do projeto

```text
central-de-solicitacoes-vagas/
│
├── index.html
└── README.md
```

Atualmente, a estrutura está concentrada em um único arquivo HTML, que contém a marcação, os estilos CSS e a lógica JavaScript.

## 🚀 Como executar

Não é necessário instalar dependências ou configurar um servidor.

**1. Clone o repositório:**

```bash
git clone URL_DO_REPOSITORIO
```

**2. Entre na pasta do projeto:**

```bash
cd central-de-solicitacoes-vagas
```

**3. Abra o arquivo `index.html` diretamente no navegador.**

Também é possível utilizar a extensão Live Server do Visual Studio Code para executar o projeto durante o desenvolvimento.

## 🧪 Dados de demonstração

A aplicação possui solicitações fictícias previamente cadastradas para demonstrar:

- Diferentes áreas e cargos.
- Diferentes níveis de prioridade.
- Solicitações em etapas distintas.
- Vagas atrasadas.
- Solicitações encerradas.

Esses dados permitem explorar o painel sem precisar cadastrar todas as solicitações manualmente.

**Importante:** os dados são armazenados localmente no navegador. O protótipo não possui banco de dados compartilhado ou sincronização entre usuários.

## 🔮 Próximas evoluções

As funcionalidades abaixo representam possibilidades de evolução e não estão implementadas nesta versão.

- [ ] Integração com banco de dados.
- [ ] Autenticação e controle de acesso para usuários do RH.
- [ ] Histórico detalhado de alterações das solicitações.
- [ ] Notificações sobre prazos próximos e solicitações atrasadas.
- [ ] Relatórios gerenciais e indicadores mais completos.
- [ ] Integração com ferramentas de comunicação.
- [ ] Apoio de Inteligência Artificial para organizar informações e identificar padrões nas demandas.
- [ ] Exportação de relatórios.

## 📝 Considerações sobre o protótipo

Esta versão tem como foco demonstrar o fluxo de gerenciamento das solicitações de abertura de vagas pelo RH.

É um protótipo funcional de interface, com dados locais e informações fictícias. Ainda não representa um sistema corporativo integrado, com autenticação, infraestrutura de backend ou banco de dados centralizado.

## 👥 Squad Aurora

Projeto desenvolvido no contexto de um desafio colaborativo, com foco em tecnologia, organização de processos e construção de soluções para necessidades reais de negócio.

---

**Central de Solicitações de Vagas | Squad Aurora**
