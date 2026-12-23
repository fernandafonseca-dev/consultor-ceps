# 📍 ZIP Code Finder (Consultor de CEPs)

Web application that finds Brazilian addresses from a CEP, the Brazilian postal code, using the public [ViaCEP](https://viacep.com.br/) API.

<img src="https://skillicons.dev/icons?i=html,css,js,nodejs,express" height="40" alt="html, css, js, nodejs, express">

## ✨ Features

- Search by CEP, with or without punctuation (`12328070` or `12.328-070`)
- Checks that the CEP has 8 digits before calling the API
- Shows street, neighborhood, city, state, region and area code
- Clear messages for loading, invalid CEP, CEP not found and service failure

## 🛠️ Technologies

- **Front-end:** HTML5, CSS3, JavaScript (`fetch` and `async/await`)
- **Back-end:** Node.js, Express, dotenv
- **External API:** ViaCEP

## 🚀 How to run

You need [Node.js](https://nodejs.org/) 18 or later.

```bash
git clone https://github.com/fernandafonseca-dev/consultor-ceps.git
cd consultor-ceps
npm install
```

The port is set in the `.env` file:

```env
PORT=3002
```

Start the application:

```bash
npm start
```

Open `http://localhost:3002`, type a CEP and press **Enter**.

## 📁 Structure

```text
consultor-ceps/
├── public/
│   ├── assets/      # CSS and JavaScript
│   └── pages/       # HTML page
└── server.js        # Express server
```

## 👩‍💻 Author

**Fernanda Fonseca** · [GitHub](https://github.com/fernandafonseca-dev) · [LinkedIn](https://www.linkedin.com/in/fernanda-fonseca-37b9893b6/) · [Portfolio](https://fatec-jacarei-dsm-portfolio.github.io/ra2581392613004/)
