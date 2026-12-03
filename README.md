# 🔍 GitHub API - Buscando Usuários com Fetch

Aplicação web desenvolvida como desafio do curso **DevQuest** que consome a API oficial do GitHub utilizando JavaScript (`fetch`) para buscar perfis e exibir suas principais informações em tempo real.

🔗 **[Acesse o projeto online](https://ana-karoline-tech.github.io/GitHub_API_DevQuest/)**

---

## 🚀 Funcionalidades

- **Busca por usuário:** Pesquisa perfis do GitHub digitando o nome de usuário (com suporte à tecla `Enter` ou clique no botão).
- **Informações do perfil:** Exibição de foto de avatar, nome completo, bio, número de seguidores e pessoas seguindo.
- **Listagem de repositórios:** Apresentação dos repositórios mais recentes com link direto e métricas (forks, estrelas, watchers e linguagem utilizada).
- **Atividades recentes:** Exibição dos últimos eventos realizados pelo usuário na plataforma (`PushEvent` e `CreateEvent`).
- **Tratamento de erros:** Validação para campo vazio e mensagem informativa caso o usuário não seja encontrado.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5:** Estruturação semântica da página.
- **CSS3:** Estilização, layout responsivo e efeitos visuais.
- **JavaScript (ES6+):** Consumo da API REST do GitHub com `fetch` / `async-await`, manipulação do DOM e modularização de código.

---

## 💻 Como Executar Localmente

1. **Clone o repositório:**
   ```bash
   git clone https://github.com
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd GitHub_API_DevQuest
   ```

3. **Abra no navegador:**
   - Abra o arquivo `index.html` diretamente no seu navegador ou utilize a extensão **Live Server** no VS Code.
