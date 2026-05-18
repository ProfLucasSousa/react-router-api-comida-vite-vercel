# Aula: React Router + Componentes + Páginas consumindo API de Comidas

## Tema da aula

Nesta aula, vamos criar uma aplicação React bem simples usando:

- React com Vite
- React Router DOM
- Componentes
- Páginas
- Consumo de API com `fetch`
- Deploy na Vercel

A aplicação vai consumir uma API de comidas disponível em:

```txt
https://raw.githubusercontent.com/proflucassousa/api-comida/main/apicomida.json
```

Essa API retorna uma lista de comidas com informações como nome, descrição, preço, categoria, ingredientes e imagem.

---

## Objetivo da aula

Ao final da aula, o aluno será capaz de:

- Criar um projeto React com Vite
- Instalar e configurar o React Router
- Criar páginas diferentes no projeto
- Criar componentes reutilizáveis
- Buscar dados de uma API usando `fetch`
- Exibir os dados na tela
- Criar uma página de detalhes usando parâmetro de rota
- Fazer deploy do projeto na Vercel

---

## Pré-requisitos

Antes de começar, o aluno precisa ter instalado:

- Node.js
- VS Code
- Git
- Conta no GitHub
- Conta na Vercel

---

# 1. Criando o projeto com Vite

Abra o terminal e execute:

```bash
npm create vite@latest app-comidas
```

Depois escolha:

```txt
React
JavaScript
```

Entre na pasta do projeto:

```bash
cd app-comidas
```

---

# 2. Limpando o projeto

Dentro da pasta `src`, deixe apenas os arquivos principais:

```txt
src/
├── App.jsx
├── main.jsx
├── index.css
```

Você pode apagar:

```txt
App.css
assets/
```

No arquivo `index.css`, coloque um CSS inicial:

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background-color: #f4f4f4;
  color: #222;
}

a {
  color: inherit;
  text-decoration: none;
}

button {
  cursor: pointer;
}
```

---

# 3. Instalando o React Router DOM

No terminal, instale o React Router:

```bash
npm install react-router-dom
```

O React Router vai permitir criar páginas dentro da aplicação React.

---

# 4. Criando as pastas do projeto

Dentro da pasta `src`, crie esta estrutura:

```txt
src/
├── components/
│   ├── Header.jsx
│   └── CardComida.jsx
├── pages/
│   ├── Home.jsx
│   ├── Comidas.jsx
│   ├── Detalhes.jsx
│   └── Sobre.jsx
├── App.jsx
├── main.jsx
└── index.css
```

Organizar o projeto em pastas ajuda muito. Código jogado igual meia no guarda-roupa até funciona, mas ninguém merece procurar depois.

---

# 5. Configurando as rotas

Abra o arquivo `main.jsx` e coloque:

```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import App from './App.jsx'
import './index.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>
)
```

Aqui usamos o `BrowserRouter`, que permite trabalhar com rotas no navegador.

Agora abra o `App.jsx`:

```jsx
import { Routes, Route } from 'react-router-dom'
import Header from './components/Header'
import Home from './pages/Home'
import Comidas from './pages/Comidas'
import Detalhes from './pages/Detalhes'
import Sobre from './pages/Sobre'

function App() {
  return (
    <>
      <Header />

      <main className="container">
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/comidas" element={<Comidas />} />
          <Route path="/comidas/:id" element={<Detalhes />} />
          <Route path="/sobre" element={<Sobre />} />
        </Routes>
      </main>
    </>
  )
}

export default App
```

As rotas criadas foram:

| Rota | Página |
|---|---|
| `/` | Home |
| `/comidas` | Lista de comidas |
| `/comidas/:id` | Detalhes de uma comida |
| `/sobre` | Sobre o projeto |

---

# 6. Criando o componente Header

Crie o arquivo `src/components/Header.jsx`:

```jsx
import { Link } from 'react-router-dom'

function Header() {
  return (
    <header className="header">
      <h1>App Comidas</h1>

      <nav>
        <Link to="/">Home</Link>
        <Link to="/comidas">Comidas</Link>
        <Link to="/sobre">Sobre</Link>
      </nav>
    </header>
  )
}

export default Header
```

O componente `Header` aparece em todas as páginas.

Usamos `Link` no lugar de `<a>` para navegar sem recarregar a página.

---

# 7. Criando a página Home

Crie o arquivo `src/pages/Home.jsx`:

```jsx
import { Link } from 'react-router-dom'

function Home() {
  return (
    <section className="page home">
      <h2>Bem-vindo ao App Comidas</h2>
      <p>
        Nesta aplicação, vamos consumir uma API de comidas usando React,
        React Router e Vite.
      </p>

      <Link className="btn" to="/comidas">
        Ver comidas
      </Link>
    </section>
  )
}

export default Home
```

Essa é uma página simples de apresentação.

---

# 8. Criando o componente CardComida

Crie o arquivo `src/components/CardComida.jsx`:

```jsx
import { Link } from 'react-router-dom'

function CardComida({ comida }) {
  return (
    <article className="card">
      <div className="card-img">
        <span>{comida.categoria}</span>
      </div>

      <div className="card-content">
        <h3>{comida.nome}</h3>
        <p>{comida.descricao}</p>
        <strong>R$ {comida.preco.toFixed(2)}</strong>

        <Link className="btn" to={`/comidas/${comida.id}`}>
          Ver detalhes
        </Link>
      </div>
    </article>
  )
}

export default CardComida
```

Esse componente recebe uma comida por `props` e exibe seus dados.

Exemplo:

```jsx
<CardComida comida={item} />
```

---

# 9. Criando a página Comidas

Crie o arquivo `src/pages/Comidas.jsx`:

```jsx
import { useEffect, useState } from 'react'
import CardComida from '../components/CardComida'

const API_URL = 'https://raw.githubusercontent.com/proflucassousa/api-comida/main/apicomida.json'

function Comidas() {
  const [comidas, setComidas] = useState([])
  const [carregando, setCarregando] = useState(true)
  const [erro, setErro] = useState('')

  useEffect(() => {
    async function buscarComidas() {
      try {
        const resposta = await fetch(API_URL)
        const dados = await resposta.json()

        setComidas(dados)
      } catch (error) {
        setErro('Não foi possível carregar as comidas.')
      } finally {
        setCarregando(false)
      }
    }

    buscarComidas()
  }, [])

  if (carregando) {
    return <p>Carregando comidas...</p>
  }

  if (erro) {
    return <p>{erro}</p>
  }

  return (
    <section className="page">
      <h2>Lista de comidas</h2>
      <p>Veja algumas opções retornadas pela API.</p>

      <div className="grid">
        {comidas.map((comida) => (
          <CardComida key={comida.id} comida={comida} />
        ))}
      </div>
    </section>
  )
}

export default Comidas
```

Aqui temos alguns pontos importantes:

- `useState` guarda os dados da API
- `useEffect` executa a busca quando a página carrega
- `fetch` faz a requisição para a API
- `map` percorre o array de comidas
- `CardComida` monta um card para cada item

---

# 10. Criando a página de detalhes

Agora vamos criar uma página para mostrar os detalhes de uma comida específica.

A rota será:

```txt
/comidas/:id
```

Exemplo:

```txt
/comidas/1
```

Crie o arquivo `src/pages/Detalhes.jsx`:

```jsx
import { useEffect, useState } from 'react'
import { Link, useParams } from 'react-router-dom'

const API_URL = 'https://raw.githubusercontent.com/proflucassousa/api-comida/main/apicomida.json'

function Detalhes() {
  const { id } = useParams()

  const [comida, setComida] = useState(null)
  const [carregando, setCarregando] = useState(true)
  const [erro, setErro] = useState('')

  useEffect(() => {
    async function buscarComida() {
      try {
        const resposta = await fetch(API_URL)
        const dados = await resposta.json()

        const comidaEncontrada = dados.find((item) => item.id === Number(id))

        if (!comidaEncontrada) {
          setErro('Comida não encontrada.')
          return
        }

        setComida(comidaEncontrada)
      } catch (error) {
        setErro('Erro ao carregar os detalhes.')
      } finally {
        setCarregando(false)
      }
    }

    buscarComida()
  }, [id])

  if (carregando) {
    return <p>Carregando detalhes...</p>
  }

  if (erro) {
    return <p>{erro}</p>
  }

  return (
    <section className="page detalhes">
      <Link className="voltar" to="/comidas">
        Voltar
      </Link>

      <h2>{comida.nome}</h2>
      <p>{comida.descricao}</p>

      <div className="info">
        <p><strong>Categoria:</strong> {comida.categoria}</p>
        <p><strong>Preço:</strong> R$ {comida.preco.toFixed(2)}</p>
      </div>

      {comida.ingredientes && (
        <div>
          <h3>Ingredientes</h3>

          <ul>
            {comida.ingredientes.map((ingrediente, index) => (
              <li key={index}>{ingrediente}</li>
            ))}
          </ul>
        </div>
      )}

      {comida.adicionais && (
        <div>
          <h3>Adicionais</h3>

          <ul>
            {comida.adicionais.map((adicional, index) => (
              <li key={index}>{adicional}</li>
            ))}
          </ul>
        </div>
      )}
    </section>
  )
}

export default Detalhes
```

Aqui usamos:

- `useParams` para pegar o `id` da URL
- `find` para procurar a comida pelo `id`
- `Number(id)` porque o valor da URL vem como texto
- renderização condicional com `if`
- `map` para listar ingredientes e adicionais

---

# 11. Criando a página Sobre

Crie o arquivo `src/pages/Sobre.jsx`:

```jsx
function Sobre() {
  return (
    <section className="page">
      <h2>Sobre o projeto</h2>

      <p>
        Este projeto foi criado para praticar React, rotas, componentes,
        páginas e consumo de API.
      </p>

      <p>
        A ideia é manter tudo simples para entender primeiro a lógica.
        Depois dá para melhorar layout, filtros, carrinho e busca.
      </p>
    </section>
  )
}

export default Sobre
```

---

# 12. Criando o CSS da aplicação

Abra o arquivo `src/index.css` e deixe assim:

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background-color: #f4f4f4;
  color: #222;
}

a {
  color: inherit;
  text-decoration: none;
}

.header {
  background-color: #222;
  color: white;
  padding: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
}

.header h1 {
  margin: 0;
  font-size: 24px;
}

.header nav {
  display: flex;
  gap: 16px;
}

.header nav a {
  font-weight: bold;
}

.header nav a:hover {
  color: #ffcc00;
}

.container {
  width: min(1100px, 90%);
  margin: 0 auto;
  padding: 30px 0;
}

.page {
  background-color: white;
  padding: 24px;
  border-radius: 12px;
}

.home {
  text-align: center;
}

.btn {
  display: inline-block;
  margin-top: 16px;
  padding: 10px 16px;
  background-color: #222;
  color: white;
  border-radius: 8px;
  font-weight: bold;
}

.btn:hover {
  background-color: #444;
}

.grid {
  margin-top: 24px;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
}

.card {
  background-color: #fafafa;
  border: 1px solid #ddd;
  border-radius: 12px;
  overflow: hidden;
}

.card-img {
  height: 120px;
  background-color: #ffcc00;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
}

.card-content {
  padding: 16px;
}

.card-content h3 {
  margin-top: 0;
}

.card-content p {
  min-height: 70px;
}

.detalhes h2 {
  margin-top: 20px;
}

.info {
  background-color: #f4f4f4;
  padding: 16px;
  border-radius: 8px;
  margin: 20px 0;
}

.voltar {
  display: inline-block;
  color: #333;
  font-weight: bold;
}

.voltar:hover {
  text-decoration: underline;
}

@media (max-width: 600px) {
  .header {
    flex-direction: column;
    align-items: flex-start;
  }

  .header nav {
    flex-direction: column;
    gap: 8px;
  }
}
```

---

# 13. Testando a aplicação

No terminal, rode:

```bash
npm run dev
```

Teste as páginas:

```txt
/
/comidas
/comidas/1
/sobre
```

Veja se:

- A página Home aparece
- A lista de comidas carrega
- O botão “Ver detalhes” funciona
- A página de detalhes mostra os ingredientes
- O menu navega entre as páginas

---

# 14. Explicação rápida do fluxo

A aplicação funciona assim:

1. O usuário abre a página `/comidas`
2. O React executa o `useEffect`
3. O `fetch` busca os dados da API
4. Os dados são guardados no estado `comidas`
5. O `map` percorre a lista
6. Cada comida vira um componente `CardComida`
7. Ao clicar em “Ver detalhes”, o usuário vai para `/comidas/id`
8. A página `Detalhes` pega o `id` da URL
9. O React procura a comida correspondente
10. Os dados aparecem na tela

---

# 15. Melhorando com desestruturação

No componente `CardComida`, podemos usar desestruturação para deixar o código mais limpo.

Antes:

```jsx
function CardComida({ comida }) {
  return (
    <article className="card">
      <h3>{comida.nome}</h3>
      <p>{comida.descricao}</p>
      <strong>R$ {comida.preco.toFixed(2)}</strong>
    </article>
  )
}
```

Depois:

```jsx
function CardComida({ comida }) {
  const { id, nome, descricao, preco, categoria } = comida

  return (
    <article className="card">
      <div className="card-img">
        <span>{categoria}</span>
      </div>

      <div className="card-content">
        <h3>{nome}</h3>
        <p>{descricao}</p>
        <strong>R$ {preco.toFixed(2)}</strong>

        <Link className="btn" to={`/comidas/${id}`}>
          Ver detalhes
        </Link>
      </div>
    </article>
  )
}
```

A desestruturação evita repetir `comida.nome`, `comida.preco`, `comida.categoria` o tempo todo.

Menos repetição. Menos chance de errar. Menos vontade de tomar café pela quarta vez.

---

# 16. Atividade prática

## Proposta

Crie uma aplicação React chamada:

```txt
app-comidas
```

A aplicação deve consumir a API:

```txt
https://raw.githubusercontent.com/proflucassousa/api-comida/main/apicomida.json
```

E deve ter as seguintes páginas:

| Página | Rota | O que deve mostrar |
|---|---|---|
| Home | `/` | Apresentação do projeto |
| Comidas | `/comidas` | Lista de comidas da API |
| Detalhes | `/comidas/:id` | Detalhes da comida escolhida |
| Sobre | `/sobre` | Explicação simples do projeto |

---

## Requisitos obrigatórios

O projeto deve ter:

- React com Vite
- React Router DOM
- Pelo menos 4 páginas
- Pelo menos 2 componentes
- Consumo da API com `fetch`
- Uso de `useState`
- Uso de `useEffect`
- Uso de `map`
- Uso de `useParams`
- CSS próprio
- Deploy na Vercel

---

## Desafio extra

Adicione uma busca por nome na página `Comidas`.

Exemplo:

```jsx
const [busca, setBusca] = useState('')

const comidasFiltradas = comidas.filter((comida) =>
  comida.nome.toLowerCase().includes(busca.toLowerCase())
)
```

Depois, no JSX:

```jsx
<input
  type="text"
  placeholder="Buscar comida..."
  value={busca}
  onChange={(event) => setBusca(event.target.value)}
/>
```

E no `map`, use:

```jsx
{comidasFiltradas.map((comida) => (
  <CardComida key={comida.id} comida={comida} />
))}
```

---

# 17. Preparando para o deploy na Vercel

Antes do deploy, teste se o projeto gera o build corretamente:

```bash
npm run build
```

Se não aparecer erro, o projeto está pronto para publicar.

Depois, envie o projeto para o GitHub.

---

# 18. Enviando para o GitHub

No terminal, dentro da pasta do projeto:

```bash
git init
git add .
git commit -m "projeto react comidas"
```

Crie um repositório no GitHub e conecte com o projeto local:

```bash
git branch -M main
git remote add origin https://github.com/seu-usuario/app-comidas.git
git push -u origin main
```

Troque `seu-usuario` pelo seu usuário do GitHub.

---

# 19. Fazendo deploy na Vercel

Acesse:

```txt
https://vercel.com
```

Depois siga os passos:

1. Faça login com GitHub
2. Clique em “Add New Project”
3. Escolha o repositório `app-comidas`
4. Confira se a Vercel identificou como Vite
5. Clique em “Deploy”

Configurações esperadas:

| Campo | Valor |
|---|---|
| Framework | Vite |
| Build Command | `npm run build` |
| Output Directory | `dist` |

Depois do deploy, a Vercel vai gerar um link público para o projeto.

---

# 20. Problema comum no deploy com React Router

Às vezes, ao acessar diretamente uma rota como:

```txt
/comidas/1
```

A Vercel pode mostrar erro 404.

Para evitar isso, crie um arquivo chamado `vercel.json` na raiz do projeto:

```txt
app-comidas/
├── src/
├── package.json
├── vite.config.js
└── vercel.json
```

Dentro do `vercel.json`, coloque:

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/"
    }
  ]
}
```

Esse arquivo faz a Vercel redirecionar as rotas para o React Router controlar.

---

# 21. Código final resumido

## Dependências usadas

```bash
npm install react-router-dom
```

## Arquivos principais

```txt
src/
├── components/
│   ├── Header.jsx
│   └── CardComida.jsx
├── pages/
│   ├── Home.jsx
│   ├── Comidas.jsx
│   ├── Detalhes.jsx
│   └── Sobre.jsx
├── App.jsx
├── main.jsx
└── index.css
```

## API usada

```txt
https://raw.githubusercontent.com/proflucassousa/api-comida/main/apicomida.json
```

---

# 22. Critérios de avaliação

| Critério | Pontuação |
|---|---:|
| Criou projeto com Vite | 1,0 |
| Configurou React Router | 1,5 |
| Criou páginas corretamente | 1,5 |
| Criou componentes reutilizáveis | 1,0 |
| Consumiu a API com `fetch` | 2,0 |
| Exibiu lista de comidas | 1,0 |
| Criou página de detalhes | 1,0 |
| Fez deploy na Vercel | 1,0 |
| **Total** | **10,0** |

---

# 23. Conclusão

Nesta aula, criamos uma aplicação React simples usando Vite, React Router, componentes, páginas e consumo de API.

O projeto ainda pode evoluir com:

- Campo de busca
- Filtro por categoria
- Carrinho de pedidos
- Página de favoritos
- Melhor uso das imagens
- Layout mais caprichado

Mas a base já está pronta: rotas, componentes e API funcionando. O famoso “agora vai”.
