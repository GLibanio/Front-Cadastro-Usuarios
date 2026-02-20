# Frontend - Tela de Cadastro (React.js + Axios + Vite)

Este repositório contém o frontend do projeto, desenvolvido com **React.js** utilizando **Vite** para criação e execução do ambiente de desenvolvimento.  
A aplicação envia os dados preenchidos pelo usuário para o backend utilizando **Axios**.

---

## 🚀 Tecnologias Utilizadas
- React.js  
- Vite  
- Axios  
- CSS3  

---

## 📂 Estrutura do Projeto

```
/src
  /pages
    /Home
       index.jsx
       style.css
  /services
     api.js
  main.jsx
  index.css
package.json
vite.config.js
```

## 🔧 Instalação

### 1. Instale as dependências:
```bash
npm install
```

### 2. Configure a URL do Backend  
A URL do backend está configurada no arquivo:

```
/src/services/api.js
```

Esse arquivo é responsável por centralizar todas as requisições HTTP.

Exemplo do `api.js`:

```js
import axios from "axios";

const api = axios.create({
  baseURL: "http://localhost:3000"
});

export default api;
```

Se o backend estiver em outra porta ou hospedado online, altere o `baseURL`.

---

No restante do código, você usa o `api` importado, como no seu `/pages/Home/index.jsx`:

```js
api.post("/usuarios", {
  name: inputName.current.value,
  age: inputAge.current.value,
  email: inputEmail.current.value
});
```

E para buscar ou deletar:

```js
api.get("/usuarios");
api.delete(`/usuarios/${id}`);
```

---

## ▶️ Executar o Projeto com Vite
```bash
npm run dev
```

O frontend será executado normalmente em:
```
http://localhost:5173
```

---

## 🖥️ Funcionalidade

A interface contém um formulário com:
- Campo de **Nome**
- Campo de **Idade**
- Campo de **E-mail**
- Botão **Cadastrar**

Ao clicar em **Cadastrar**, o Axios faz uma requisição para o backend.

---

## 📜 Licença

Projeto criado para fins educativos e prática de integração entre frontend e backend.