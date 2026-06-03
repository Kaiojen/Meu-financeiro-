# Como funciona e como cuidar do app

App de finanças da Angélica. É um site estático (um `index.html` só) que guarda os dados no **Supabase** (banco grátis). Não tem build, não tem servidor, não tem custo.

A Angélica entra **só com um PIN de 4 números** — sem e-mail, sem senha complicada.

-----

## O que já está configurado

- **Banco de dados (Supabase):** tabelas criadas com segurança (RLS) — cada usuário só vê os próprios dados.
- **Login por PIN:** por baixo dos panos existe uma conta fixa (`angelica@meufinanceiro.app`) cuja senha é o próprio PIN. Na tela, ela só digita os 4 números.
- **Hospedagem (Vercel):** o site fica no ar num link público.
- **App no celular:** dá pra "Adicionar à tela de início" e usar como se fosse um aplicativo.

## As 3 chaves de configuração (no topo do `index.html`)

```
window.SUPABASE_URL = "https://SEU-PROJETO.supabase.co";
window.SUPABASE_ANON_KEY = "a-chave-anon-public";
window.ACCESS_EMAIL = "angelica@meufinanceiro.app";
```

> A chave `anon` é pública de propósito — a segurança real está no RLS, já ativado pelo `schema.sql`.

-----

## Tarefas do dia a dia

### Trocar o PIN da Angélica
No painel do Supabase → **Authentication → Users** → nos três pontinhos do usuário `angelica@meufinanceiro.app` → **Reset password** (ou Send recovery). Coloque o novo PIN de 4 números como senha. Pronto.

### Primeiro uso (deixar pronto pra ela)
1. Abra o link no **celular** e no **computador** dela e entre com o PIN. A sessão fica salva, ela não digita o PIN toda hora.
2. No celular, mande ela "Adicionar à tela de início" no navegador. Vira quase um app.
3. No **Painel**, toque no nome de cada banco pra colocar o saldo atual. Ajuste o **limite do cartão** na aba Cartão. Depois é só ir lançando.

### Backup (recomendado de vez em quando)
Supabase → **Table Editor** → exporta as tabelas (`accounts`, `transactions`, `card_purchases`, `investments`) em CSV. É o histórico financeiro dela, vale guardar.

-----

## Coisas importantes pra não esquecer

- **Supabase free pausa o projeto após ~7 dias sem ninguém abrir.** Se ela usar pelo menos uma vez por semana, fica de pé. Se pausar, entre no painel do Supabase e clique em **Restore** (1 clique).
- **Segurança do PIN:** PIN de 4 números é prático, mas simples. Pra um app pessoal está ótimo. Se um dia quiser mais segurança, dá pra aumentar o número de dígitos (mexer no `index.html` onde diz `length<4` / `length===4` e no PIN salvo no Supabase).

-----

## Recriar o banco do zero (se precisar)

Cole TODO o conteúdo de `schema.sql` no **SQL Editor** do Supabase e clique em **Run**. Depois crie/recrie a conta da Angélica em **Authentication → Users → Add user** (marque "Auto Confirm User") com o e-mail `angelica@meufinanceiro.app` e a senha sendo o PIN de 4 números.
