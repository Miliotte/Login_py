# 🔐 Py Login Screen

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

Tela de **login e cadastro** de usuários feita com Python e Tkinter, com os dados salvos em SQLite.

<p align="center">
  <img src="https://user-images.githubusercontent.com/62629414/197660783-ab2280e5-fdb2-4ac0-8a88-dd48f0f3ab36.gif" alt="Demonstração" width="70%">
</p>

## 📌 Funcionalidades

- Cadastro de usuário (nome, e-mail, usuário e senha com confirmação)
- Bloqueio de usuário duplicado
- Login com verificação de senha

## 🔒 Segurança

- As senhas **não são salvas em texto puro**: cada uma recebe um *salt* aleatório e é armazenada como hash **PBKDF2-SHA256** (600 mil iterações).
- A comparação do hash é feita em tempo constante (`hmac.compare_digest`).
- Todas as consultas ao banco são parametrizadas, sem risco de SQL injection.
- O arquivo `Users.db` é criado localmente na primeira execução e não vai para o repositório.

## ▶️ Como executar

Precisa apenas do **Python 3** (Tkinter e SQLite já vêm com ele).

```bash
git clone https://github.com/Miliotte/Login_py.git
cd Login_py
python index.py
```

---

Feito com :black_heart: por [Ricardo Miliotte](https://www.linkedin.com/in/ricardo-miliotte/)
