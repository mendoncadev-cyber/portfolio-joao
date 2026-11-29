# João Gabriel — Portfólio

Portfólio pessoal em React + Vite, com navegação responsiva, modo claro/escuro, seção de projetos/insights, GitHub dinâmico e área de estudos em cibersegurança.

## Rodar localmente

```bash
npm install
npm run dev
```

## Verificar antes de publicar

```bash
npm run lint
npm run build
```

## Publicar mantendo o domínio Vercel atual

Se este projeto já está conectado ao GitHub e Vercel, atualize o mesmo repositório (não crie outro):

```bash
git status
git remote -v
git add .
git commit -m "feat: atualiza portfolio com github e cyber"
git push
```

O Vercel normalmente inicia um novo deploy automaticamente após o push e mantém o mesmo domínio associado ao projeto. Não apague nem recrie o projeto na Vercel.

## GitHub

Perfil: https://github.com/mendoncadev-cyber

A seção GitHub do site consulta a API pública do GitHub para mostrar os repositórios recentes. Se a API estiver indisponível ou atingir limite, aparece uma mensagem e o link para o perfil continua funcionando.
