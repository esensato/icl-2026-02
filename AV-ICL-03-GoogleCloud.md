### AV-ICL-03-Google Cloud

Desenvolver uma API REST para gerenciamento de receitas e despesas pessoais, utilizando serviços de computação em nuvem da Google e recursos de inteligência artificial generativa.

A aplicação deverá permitir o registro e a consulta de movimentações financeiras, além de oferecer funcionalidades inteligentes por meio da integração com o Google Gemini.

O projeto deverá utilizar:

- **Node.js:** desenvolvimento do backend e dos endpoints REST.
- **Google Cloud Run:** publicação e execução da aplicação.
- **Firebase Firestore:** armazenamento persistente das informações financeiras.
- **Google Gemini:** processamento de informações e geração de análises utilizando inteligência artificial.

Não é necessário desenvolver uma interface gráfica. Todas as funcionalidades deverão ser disponibilizadas por meio de endpoints REST, que poderão ser testados utilizando Postman, Insomnia ou ferramentas equivalentes.

## 2. Cenário proposto

Imagine que você foi contratado para desenvolver um serviço de gerenciamento financeiro pessoal.

O serviço deverá permitir que seus usuários registrem receitas e despesas, consultem suas movimentações e obtenham informações sobre sua situação financeira.

Como diferencial, o sistema deverá utilizar inteligência artificial para interpretar descrições de despesas e produzir análises sobre os hábitos financeiros dos usuários.

Por exemplo, um usuário poderá informar:

"Paguei R$ 150,00 em um restaurante ontem."

O sistema deverá utilizar o Gemini para interpretar essa informação e identificar que se trata de uma despesa, cujo valor é R$ 150,00 e cuja categoria é alimentação.

Além disso, deverá ser possível solicitar análises inteligentes sobre as movimentações financeiras cadastradas.

## 3. Requisitos funcionais

### 3.1. Gerenciamento de movimentações

Desenvolver os seguintes endpoints:

- POST /api/movimentacoes: Cadastrar movimentação
- GET /api/movimentacoes: Consultar movimentações
- GET /api/movimentacoes/:id: Consultar movimentação específica
- PUT /api/movimentacoes/:id: Atualizar movimentação
- DELETE /api/movimentacoes/:id: Excluir movimentação

Cada movimentação deverá possuir, no mínimo:

- Identificador.
- Descrição.
- Tipo (RECEITA ou DESPESA).
- Valor.
- Categoria.
- Data.

Os dados deverão ser armazenados no Firebase Firestore.

### 3.2. Consultas financeiras

Desenvolver os seguintes endpoints:

- GET /api/financeiro/saldo: Consultar saldo
- GET /api/financeiro/resumo: Consultar total de receitas e despesas
- GET /api/financeiro/categorias: Consultar despesas agrupadas por categoria

Os endpoints deverão consultar os dados armazenados no Firestore e realizar os cálculos necessários.

### 3.3. Integração com inteligência artificial

Esta é a principal parte do exercício.

Utilizando o Google Gemini, desenvolver pelo menos os dois endpoints abaixo:

**Endpoint 1 – Classificação inteligente de movimentações**

POST /api/ia/classificar

Recebe uma descrição em linguagem natural e utiliza o Gemini para identificar as informações financeiras correspondentes.

Exemplo de requisição:

```json
{
  "descricao": "Paguei 120 reais em uma pizzaria"
}
```

Exemplo de resposta esperada:

```json
{
  "tipo": "DESPESA",
  "valor": 120.00,
  "categoria": "ALIMENTACAO",
  "descricao": "Pagamento em pizzaria"
}
```

O endpoint deverá retornar os dados identificados, sem necessariamente cadastrar a movimentação.

**Endpoint 2 – Análise inteligente das movimentações**

GET /api/ia/analisar?mes=12&ano=2026

O endpoint deverá consultar as movimentações do período no Firestore e enviar os dados consolidados ao Gemini.

A inteligência artificial deverá produzir uma análise textual contendo:

- Principais categorias de despesas.
- Identificação de gastos relevantes.
- Comparação entre receitas e despesas.
- Sugestões de organização financeira.

Exemplo de resposta:

```json
{
  "analise": "As despesas com alimentação representam uma parcela significativa dos seus gastos neste mês.",
  "recomendacoes": [
    "Avalie reduzir gastos com alimentação fora de casa.",
    "Estabeleça um limite mensal para lazer."
  ]
}
```

Os exemplos acima são ilustrativos. As respostas deverão ser produzidas com base nos dados efetivamente enviados ao modelo.

## 4. Instruções para integração com o Google Gemini

A integração com o Gemini deverá ser realizada no backend Node.js.

### Etapa 1 – Criar uma chave de API

1. Acesse o Google AI Studio: https://aistudio.google.com/
2. Entre utilizando sua conta Google.
3. Acesse a opção de criação de API Keys: https://aistudio.google.com/apikey
4. Crie uma chave de API associada a um projeto Google.
5. Guarde a chave para utilizá-la na aplicação.

### Etapa 2 – Instalar o SDK do Gemini

No projeto Node.js, instale o SDK oficial:

```bash
npm install @google/genai
```

O SDK oficial permite realizar chamadas aos modelos Gemini diretamente pelo Node.js.

Utilize Node.js 22 ou superior.

### Etapa 3 – Configurar a chave de API

Crie uma variável de ambiente chamada:

```bash
GEMINI_API_KEY
```

Durante o desenvolvimento local, ela poderá ser configurada por meio de um arquivo `.env` (utilizando o pacote dotenv).

Exemplo:

```env
GEMINI_API_KEY=sua_chave_de_api
GEMINI_MODEL=modelo_disponivel
```

Substitua `modelo_disponivel` pelo identificador de um modelo Gemini disponível na sua conta.

Não envie o arquivo `.env` para o repositório Git.

### Etapa 4 – Criar o módulo de integração

Crie um arquivo chamado `gemini.js` para centralizar a comunicação com a inteligência artificial.

Exemplo de implementação:

```javascript
const { GoogleGenAI } = require('@google/genai');

const ai = new GoogleGenAI({
    apiKey: process.env.GEMINI_API_KEY
});

async function gerarConteudo(prompt) {

    const response = await ai.models.generateContent({
        model: process.env.GEMINI_MODEL,
        contents: prompt
    });

    return response.text;
}

module.exports = { gerarConteudo };
```

Esse módulo recebe um texto, envia a solicitação ao Gemini e retorna o conteúdo produzido pelo modelo.

### Etapa 5 – Realizar o primeiro teste

Antes de implementar os endpoints, faça um teste simples de integração.

Crie uma rota temporária:

```javascript
const { gerarConteudo } = require('./gemini');

app.get('/api/ia/teste', async (req, res) => {

    try {

        const resposta = await gerarConteudo(
            'Explique em poucas palavras o que é educação financeira.'
        );

        res.json({ resposta });

    } catch (erro) {

        console.error(erro);

        res.status(500).json({
            erro: 'Falha ao consultar o Gemini'
        });
    }
});
```

Execute a aplicação e teste:

GET /api/ia/teste

Se a integração estiver funcionando, a API deverá retornar um texto produzido pelo Gemini.

### Etapa 6 – Implementar a classificação de despesas

Utilize o módulo `gemini.js` para desenvolver a classificação automática.

Uma possibilidade de prompt:

```text
Você é um assistente especializado em
organização financeira pessoal.

Analise a descrição fornecida e identifique:

- Tipo: RECEITA ou DESPESA.
- Valor numérico.
- Categoria financeira.
- Descrição resumida.

Categorias permitidas:
ALIMENTACAO, TRANSPORTE, MORADIA,
SAUDE, EDUCACAO, LAZER, SALARIO,
INVESTIMENTOS e OUTROS.

Retorne exclusivamente um JSON válido,
sem utilizar Markdown ou explicações.

Descrição:
Paguei 120 reais em uma pizzaria.
```

O resultado deverá ser processado pelo backend e retornado como JSON.

A aplicação deverá validar a resposta antes de utilizá-la, verificando se o tipo, o valor e a categoria são válidos.

### Etapa 7 – Implementar a análise financeira

Neste caso, a aplicação deverá:

1. Consultar o Firestore.
2. Recuperar as movimentações do período solicitado.
3. Calcular os totais de receitas e despesas.
4. Agrupar as despesas por categoria.
5. Preparar um resumo dos dados.
6. Enviar o resumo ao Gemini.
7. Retornar a análise produzida pela inteligência artificial.

**Atenção:** os cálculos financeiros deverão ser realizados pelo backend. O Gemini deverá interpretar os resultados e produzir recomendações, não ser responsável por calcular o saldo ou inventar valores.

## 5. Publicação no Google Cloud Run

Após implementar e testar a aplicação localmente:

1. Publique a aplicação no Google Cloud Run, utilizando os procedimentos apresentados nas aulas.
2. Configure as variáveis necessárias para a execução.
3. Disponibilize a chave do Gemini utilizando o Google Cloud Secret Manager.
4. Configure as permissões necessárias para o acesso ao Firebase.
5. Teste os endpoints utilizando a URL pública do serviço.
