# Leadboss Hub — Contexto do Projeto

## Onde fica e como trabalhar

- Pasta no Mac: `~/Projetos/leadboss/leadboss-hub`
- GitHub: `Maquinapro/leadboss-hub` (privado)
- Vercel: `leadboss-crm` e `leadboss-hub` (equipe maquinapros-projects). Os dois estão ligados ao GitHub: cada envio para a `main` publica sozinho.
- Cópia temporária (worktree) para ajuste ou deploy: crie dentro de `~/Projetos/.temporario/` e remova com `git worktree remove` assim que o código estiver no GitHub e o deploy terminar. Nunca crie pastas soltas na pasta pessoal.
- Antes de procurar outro projeto, leia `~/Projetos/MAPA.md`.

## Stack
- Next.js 16.2.6 + TypeScript + Supabase + Vercel
- Repositório: https://github.com/Maquinapro/leadboss-hub
- Local: /Users/gustavoteixeira/Projetos/leadboss-crm

## URLs
- Site público: leadboss.com.br
- Sistema: leadboss.com.br/sistema/login
- Vercel: leadboss-hub.vercel.app

## Supabase
- URL: https://qlxqerlvnrfvucatxzju.supabase.co
- Anon Key: sb_publishable_-s4nSh3PriUjiirufiJAoA_S-iVJIXp

## Estrutura de pastas
app/
  page.tsx                    → Site público
  layout.tsx                  → GTM (GTM-N2R38654) + Meta Pixel (853098353836873)
  sistema/
    page.tsx                  → Dashboard
    login/page.tsx
    clientes/
      page.tsx                → Listagem
      novo/page.tsx           → Cadastro (com CPF/CNPJ e endereço completo)
      [id]/page.tsx           → Detalhe (4 abas: Dados, Pagamentos, Campanhas, Histórico)
    campanhas/page.tsx
    pagamentos/page.tsx       → Módulo de Recebimentos
    despesas/page.tsx         → Módulo de Despesas (com valor pago no modal de baixa)
    configuracoes/page.tsx
components/
  ClientePagamentos.tsx
  ClienteCampanhas.tsx
  ClienteHistorico.tsx
  ReciboPDF.ts                → Gera recibo PDF com logo Leadboss Ads
  FaturaPDF.ts                → Gera fatura de cobrança numerada (começa em 550)
  Header.tsx

## Banco de dados (Supabase)
Tabelas: planos, clientes, pagamentos, campanhas, atividades, configuracoes, contratos, despesas
- configuracoes: campo ultimo_numero_fatura (integer, default 549)
- clientes: campos cpf_cnpj, endereco, numero, complemento, bairro, cidade, estado, cep
- despesas: campo valor_pago (numeric)

## Status atual
- Site institucional: ✅ completo (plano Essencial R$949)
- Sistema /sistema: ✅ funcionando
- Deploy em produção: ✅
- GTM + Meta Pixel: ✅ (GTM configurado externamente)
- Recibo PDF: ✅ logo Leadboss Ads, nome fantasia, chave PIX
- Fatura de cobrança: ✅ numerada sequencialmente a partir de 550
- Módulo Recebimentos: ✅
- Módulo Despesas: ✅ com valor pago no modal de baixa
- Cadastro clientes: ✅ CPF/CNPJ e endereço completo

## Pendências
- Página /obrigado para conversões
- Email de cobrança (Resend)

## Dados de teste
Cliente: Marry Helen Domingues de Matos Vitale
- Odontologia, Plano Parceria, R$500/mês, dia vencimento: 5
- Google + Meta, verba R$1.500
- Data entrada: 16/05/2026
