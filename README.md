# REVERSE — jogo de áudio invertido

Jogo em que um participante grava uma frase, o áudio é invertido e os outros tentam imitar o que ouviram. Pode ser jogado no mesmo aparelho ou online, cada um no seu.

**Jogar:** https://davvi0.github.io/reverse/

## Funcionalidades

- Modo local e modo online com salas por código
- Até 8 jogadores, com lobby e atualização em tempo real
- Gravação pelo microfone e reprodução do áudio invertido
- Partidas de 3, 5 ou 8 rodadas, com votação e placar
- Reações ao vivo e tela com os melhores momentos

## Tecnologias

React, Vite, Tailwind CSS e Supabase (autenticação anônima, PostgreSQL com RLS, Realtime e Storage).

## Como rodar localmente

1. Instale as dependências:

```
npm install
```

2. No Supabase, ative o login anônimo (Authentication → Sign In / Providers) e execute no SQL Editor, nesta ordem, os arquivos da pasta `supabase/`: `schema.sql`, `ETAPA-2-ONLINE.sql`, `ETAPA-3-COMPETITIVO.sql`, `ETAPA-4-VOTOS-RODADAS.sql` e `ETAPA-5-AVALIACAO-INVERTIDA.sql`.

3. Copie `.env.example` para `.env` e preencha a URL e a chave pública do seu projeto. Nunca use a chave `service_role` no frontend.

4. Inicie:

```
npm run dev
```

Abra o endereço mostrado no terminal. O microfone precisa de `localhost` ou HTTPS.
