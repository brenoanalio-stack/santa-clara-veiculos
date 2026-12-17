# B Motors: resumo para continuar o trabalho

Este arquivo resume o que já foi feito para a loja B Motors, para que outra conta do Claude possa continuar daqui.

## A loja
- B Motors: loja de carros **seminovos**. Compra carro de cliente à vista e revende. **Não é concessionária** (não usar essa palavra).
- O dono não é programador e fala português. Explicar tudo de forma simples.
- Ainda **sem CNPJ** (dez/2026): por isso o sistema está com imposto desligado.

## Marca (aprovada)
- Arquivos em `b-motors/logos/` (versão 4, aprovada).
- Fonte Archivo, peso 800. "B" azul `#1C8CF0`, "MOTORS" branco, fundo grafite `#2B3035`, uma linha curva azul de teto de carro. Sem sombras, sem carro desenhado com rodinhas (o dono acha com cara de IA).
- O dono gostou principalmente do `banner-site.png`. Esse é o estilo padrão.
- Instagram criado (perfil sugerido @bmotors_seminovos, não confirmado). Foto de perfil: `foto-perfil-instagram.png`.

## Site
- `index.html` na raiz deste repositório: site da Santa Clara Veículos (vitrine, estoque, painel do vendedor). Está pausado e vai servir de base para o site da B Motors.

## Sistema de gestão
- Arquivo único: `b-motors/gestao/index.html` (HTML + JavaScript, sem build). Foi publicado como Artifact do Claude.
- Telas: Painel, Estoque, Financeiro (resumo do mês, contas a pagar e receber, custos de venda e imposto), Agenda e Assistente com IA.
- Estoque: valor pago, custo de transferência, preparação (lavagem, mecânica...), preço de anúncio e margem.
- Venda: custos da venda, comissão, carro na troca (entra sozinho no estoque), forma de pagamento (à vista, financiado ou parcelado com N parcelas). O que falta receber vira conta a receber.
- Contas a pagar e receber com vencimento, repetição mensal e botões "Recebi"/"Paguei".
- Imposto: desligado. Existe a opção Simples Nacional (Anexo I, sobre o valor total da venda) ou uma porcentagem informada pelo contador.
- Os dados ficam no banco do Artifact (`claude.use("db")`), na área privada de cada usuário. Sem banco, salva no navegador (localStorage).
- Para usar em outra conta: publicar esse arquivo como Artifact novo e declarar as capacidades `db` (regra de leitura e escrita só do dono), `user` e `sample`.

## Ideias combinadas para o futuro
- Lista de clientes interessados (WhatsApp/Instagram).
- Ligar o estoque ao site da B Motors.
- Ligar o imposto quando abrir o CNPJ (confirmar regime e alíquota com o contador).
