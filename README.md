# 🏥 Controle de Almoxarifado

> **🔗 Deploy:** [https://SEU-USUARIO.github.io/almoxarifado](https://SEU-USUARIO.github.io/almoxarifado)
> *(substitua pelo link gerado após ativar o GitHub Pages em Settings → Pages → Branch: main)*

Sistema web para cadastro e gerenciamento de materiais de enfermagem em um almoxarifado hospitalar, com integração à MockAPI para persistência dos dados.

---

## ✨ Funcionalidades

| Sprint | Funcionalidade | Método HTTP |
|--------|---------------|-------------|
| 2 | Cadastrar material | `POST` |
| 2 | Listar materiais | `GET` |
| 3 | Retirar estoque (com validação) | `PUT` |
| 3 | Excluir material | `DELETE` |
| 4 | Pesquisar materiais por nome | — (filtro local) |
| 4 | Dashboard: total de itens e críticos | — |
| 4 | Alerta visual para estoque baixo (< 10) | — |
| 4 | Tratamento de erros de rede | — |

---

## 🛠️ Tecnologias

- **HTML5** — estrutura semântica da página
- **CSS3** — estilização, responsividade e feedback visual
- **JavaScript ES6+** — lógica, manipulação do DOM, `fetch` / `async-await`
- **MockAPI** — backend REST simulado (GET, POST, PUT, DELETE)
- **Jest + jest-environment-jsdom** — testes unitários da lógica de validação

---

## 📁 Estrutura do Projeto

```
almoxarifado/
├── index.html              # Estrutura da página
├── style.css               # Estilos e feedback visual
├── main.js                 # Lógica CRUD, filtro, dashboard e validação
├── package.json            # Dependências e scripts de teste
├── __tests__/
│   └── sprint3.test.js     # Testes unitários de validarRetirada()
└── README.md
```

---

## ▶️ Como Executar Localmente

**Pré-requisito:** um navegador moderno (Chrome, Firefox, Edge…).

1. Clone o repositório:
   ```bash
   git clone https://github.com/SEU-USUARIO/almoxarifado.git
   cd almoxarifado
   ```
2. Abra `index.html` diretamente no navegador, ou use a extensão **Live Server** no VS Code.

> A aplicação já está conectada a uma instância pública do MockAPI — nenhuma configuração de backend é necessária.

---

## 🧪 Testes Automatizados

```bash
npm install
npm run test:sprint3
```

Os testes validam a função `validarRetirada`, garantindo que retiradas inválidas (negativas, zero, acima do estoque, tipo errado) sejam bloqueadas.

---

## 🌐 Deploy no GitHub Pages

1. Faça push do projeto para a branch `main`.
2. Acesse **Settings → Pages** no repositório.
3. Em **Branch**, selecione `main` e clique em **Save**.
4. Aguarde alguns minutos e copie o link gerado.
5. Cole o link no topo deste README substituindo o placeholder.

---

## 📐 Contrato Técnico

| Elemento | Seletor | Uso |
|---|---|---|
| Input do nome | `#input-nome` | Cadastro |
| Input da quantidade | `#input-quantidade` | Cadastro |
| Botão cadastrar | `#btn-cadastrar` | POST |
| Tabela de materiais | `#lista-materiais` | GET / render |
| Input de busca | `#input-busca` | Filtro local |
| Total de itens | `#total-itens` | Dashboard |
| Total críticos | `#total-criticos` | Dashboard |
| Linha de estoque baixo | `.estoque-critico` | Visual (qty < 10) |
| Input de retirada | `.input-retirada` (id dinâmico) | PUT |
| Botão baixar | `.btn-baixar` | PUT |
| Botão excluir | `.btn-excluir` | DELETE |

---

## 📋 Regras de Validação da Retirada

A função `validarRetirada(estoqueAtual, quantidadeRetirada)` bloqueia a operação quando:

- a quantidade é **≤ 0** (negativa ou zero)
- a quantidade é **maior que o estoque atual**
- o valor informado **não é um número** válido

---

## 👤 Autor

Desenvolvido para fins acadêmicos — disciplina de Engenharia de Software.
