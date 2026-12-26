<picture>
  <source media="(max-width: 640px)" srcset="./assets/backend-mobile.svg">
  <img src="./assets/backend-node.svg" width="100%" alt="Vitor Guilherme, desenvolvedor backend com foco em Node.js, Express e APIs REST">
</picture>

<p align="center">
  <a href="https://portifolio-vitor-dev.online/"><strong>Portfólio ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/vitor-devfc/"><strong>LinkedIn ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://www.instagram.com/_vitorkr/"><strong>Instagram ↗</strong></a>
</p>

Sou **Vitor Guilherme**. Desenvolvo APIs com **Node.js e Express** e busco um **estágio em backend**. Estudo Engenharia de Software e Análise e Desenvolvimento de Sistemas.

<p align="center">
  <img src="./assets/stack-node.svg" width="120" alt="Node.js">
  <img src="./assets/stack-express.svg" width="120" alt="Express">
  <img src="./assets/stack-javascript.svg" width="120" alt="JavaScript">
  <img src="./assets/stack-mysql.svg" width="120" alt="MySQL">
  <img src="./assets/stack-mongodb.svg" width="120" alt="MongoDB">
  <img src="./assets/stack-react.svg" width="120" alt="React">
</p>

## [CriaOS](https://github.com/Vitorkr1/finpilot-ai) · Gestão de ordens de serviço

O técnico e o financeiro abrem a mesma ordem de serviço. O técnico registra o trabalho e salva. **Como evitar que o financeiro apague essa atualização ao salvar a tela antiga?**

A API verifica se a ordem mudou desde que a pessoa abriu a tela. Se a versão estiver desatualizada, devolve **`409 Conflict`** e preserva a alteração mais recente. Esse mecanismo se chama **controle de concorrência otimista**.

<details>
<summary><strong>Ver a animação das duas edições e o teste de integração</strong></summary>

<br>

<img src="./assets/criaos.svg" width="100%" alt="O técnico salva a versão B e recebe 200 OK. O financeiro ainda envia a versão A e recebe 409 Conflict. A versão B permanece no banco.">

O desafio é que a ordem pode mudar até no intervalo entre a leitura e a gravação. Por isso, a API verifica a versão em dois momentos.

1. Ao receber a requisição, compara `expectedUpdatedAt` com a data da última alteração no banco.
2. Ao gravar, inclui `updatedAt` e `__v` no filtro do `findOneAndUpdate`. Se a versão mudou nesse intervalo, a operação não encontra o registro esperado e a API responde com `409`.

O teste simula os dois cenários e consulta a ordem novamente para confirmar que o texto mais recente ficou salvo.

[Ver a implementação](https://github.com/Vitorkr1/finpilot-ai/blob/main/server/controllers/serviceOrderController.js#L84-L133) · [Ver o teste de integração](https://github.com/Vitorkr1/finpilot-ai/blob/main/server/tests/system.integration.test.js#L105-L119)

</details>

Também usei **transações no MongoDB** na conversão de orçamentos em ordens de serviço. Assim, se uma etapa falhar, o sistema desfaz as alterações da operação.

`Node.js` `Express` `MongoDB` `Mongoose` `React` `TypeScript`

## Outras APIs em Node.js

### [Serviços Técnicos](https://github.com/Vitorkr1/api-servicos-tecnicos) · Filtros dinâmicos

Para encontrar os serviços pendentes de um cliente, combinei dois filtros na mesma rota. A consulta SQL só inclui as condições recebidas e envia os valores como parâmetros.

```http
GET /servicos?cliente=Vitor&status=pendente
```

[Ver a consulta com mysql2](https://github.com/Vitorkr1/api-servicos-tecnicos/blob/master/src/models/model.js#L3-L22) · `Express` `MySQL` `MVC`

### [Achados e Perdidos](https://github.com/Vitorkr1/achados-e-perdidos) · Busca por nome

Quem perdeu um objeto pode lembrar só de parte do nome. Com o operador `LIKE` do MySQL, uma busca por “chave” também encontra “chaveiro”.

```http
GET /objetos/busca/chave
```

[Ver a rota de busca](https://github.com/Vitorkr1/achados-e-perdidos/blob/main/src/index.js#L29-L42) · `Express` `MySQL` `JavaScript`

## Tecnologias e ferramentas

| Área | O que uso nos projetos |
| --- | --- |
| **Backend** | **Node.js**, JavaScript, Express, APIs REST, JWT e Zod |
| **Dados** | MySQL, PostgreSQL, MongoDB, mysql2 e Mongoose |
| **Frontend** | HTML, CSS, React, TypeScript, Tailwind CSS e Vite |
| **Testes** | Jest, `node:test` e Postman |
| **Ambiente** | Git, GitHub, VS Code, Ubuntu e Render |

Também estudo **Java**. Em **Node.js**, estou me aprofundando em testes de integração, tratamento de erros e autenticação de APIs.

[Conheça meus outros projetos ↗](https://portifolio-vitor-dev.online/) · [Vamos conversar no LinkedIn ↗](https://www.linkedin.com/in/vitor-devfc/)
