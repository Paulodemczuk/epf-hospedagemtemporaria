# UnBnB — Sistema de Hospedagem Temporária

O **UnBnB** é uma aplicação web de hospedagem temporária que permite aos usuários anunciar estadias (*stays*), buscar imóveis com filtros, realizar reservas com validação de datas, avaliar hospedagens e gerenciar a plataforma via painel administrativo.

---

## Stack e Arquitetura

* **Linguagem & Framework:** Python 3 com [Bottle](https://bottlepy.org/)
* **Arquitetura:** MVC com camada de serviços (`models/`, `views/`, `controllers/`, `services/`)
* **Frontend:** Templates HTML (`.tpl`), CSS e JavaScript
* **Persistência:** Armazenamento estruturado em arquivos JSON (`UnBnB/data/`)

---

## Funcionalidades

### Usuários
* **Cadastro e login:** autenticação com hashing de senhas.
* **Plano Premium:** assinatura de plano VIP para receber descontos nas reservas.

### Stays (Hospedagens)
* **Anúncios:** criação, edição, listagem e exclusão de estadias.
* **Imagens:** upload de imagem para ilustrar o anúncio (com imagem padrão caso nenhuma seja enviada).
* **Filtros e favoritos:** busca por cidade, comodidades (*features* como Wi-Fi, Piscina etc.), nota de avaliação e lista de favoritos.
* **Reviews:** sistema de avaliação de 1 a 5 estrelas com comentários e média calculada automaticamente.

### Reservas (Bookings)
* **Validação:** impede conflito de datas e excesso de hóspedes.
* **Preço:** cálculo automático do valor da estadia com base nas diárias e eventuais descontos do plano Premium.

### Painel Administrativo
* Acesso exclusivo para administradores com visão geral e gerenciamento de usuários, reservas e estadias.
* Credenciais padrão de demonstração:
  * **E-mail:** `admin@admin.com`
  * **Senha:** `ADMIN`

---

## Diagrama de Classes

![Diagrama de Classes](UnBnB/static/img/diagrama.png)

---

## Como Executar Localmente

1. Clone o repositório e entre na pasta da aplicação:
```bash
git clone https://github.com/Paulodemczuk/epf-hospedagemtemporaria.git
cd epf-hospedagemtemporaria/UnBnB
```

2. Crie e ative um ambiente virtual:
```bash
python -m venv .venv
```
* **Windows (PowerShell):** `.venv\Scripts\Activate.ps1`
* **Linux / macOS:** `source .venv/bin/activate`

3. Instale as dependências:
```bash
pip install -r requirements.txt
```

4. Execute a aplicação:
```bash
python main.py
```

5. Acesse no navegador em [http://localhost:8080](http://localhost:8080).

---

## Licença

Este projeto está licenciado sob a licença [MIT](LICENSE).
