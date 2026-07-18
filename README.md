# Vultr Teste Grátis: Como Pegar $300 em Crédito, Quais Planos Experimentar e Vale a Pena para Brasileiros? (Com Guia Passo a Passo e Comparação Completa de Planos)

Você chegou até aqui porque digitou algo como "Vultr teste grátis" no Google, certo? Talvez esteja montando seu primeiro projeto na nuvem, talvez esteja fugindo dos preços salgados da AWS, ou talvez só queira colocar aquele bot de Telegram, blog em WordPress ou servidor de jogo para rodar sem gastar nada no primeiro mês. Qualquer que seja o motivo, a boa notícia é que a Vultr realmente tem caminhos para você testar a plataforma de graça — e o caminho mais generoso agora entrega até **$300 em crédito promocional** para novos usuários.

Neste artigo eu vou contar, do meu jeito, como funcionam essas opções de teste grátis da Vultr, o passo a passo para resgatar o crédito, o que esperar do programa Free Tier permanente, e — importante — quais planos você consegue "experimentar" com esse crédito antes de decidir investir de verdade. No final tem uma tabela completa com todos os planos disponíveis no site oficial, para você comparar sem ter que pular de página em página.

## O que é o "teste grátis" da Vultr, na prática

Quando a gente fala em Vultr teste grátis, estamos misturando três coisas diferentes que a plataforma oferece. Vale a pena separar elas antes de seguir, porque confundir os três é a causa número um de frustração na hora de tentar usar.

**Crédito promocional para novos usuários** — É o que a maioria das pessoas procura. A Vultr entrega um valor em dólar (costuma ser $100, $200, $250 ou $300 dependendo do canal de indicação e do código) que você pode usar para testar qualquer serviço da plataforma. Esse crédito tem validade — na maioria das ofertas atuais, expira **30 dias após o cadastro**. Não é dinheiro para sempre, é uma "janela de teste" grátis.

**Programa Free Tier** — É uma instância de verdade, de graça, sem cobrança. Configuração modesta: 1 vCPU, 512 MB de RAM, 10 GB de SSD e um IPv4. Disponível em Miami, Seattle e Frankfurt, com quantidade limitada e acesso liberado por sorteio ponderado entre os inscritos.

**Código VULTRMATCH** — A Vultr dobra o seu primeiro depósito, dólar por dólar, até $100. Ou seja, se você depositar $100, fica com $200 para usar. Não é exatamente "grátis" como o crédito promocional, mas para quem já decidiu que vai usar a plataforma mesmo, é o melhor custo-benefício a longo prazo porque o crédito extra costuma ter validade maior.

Existem também os códigos `FLYTWOHUNDRED` ($200), `FLY300VULTR` ($300) e `250VULTRFLY` ($250), todos listados na própria página de cupons da Vultr, todos restritos a novos clientes, e todos com a mesma regra de não cumulatividade — você só pode usar um por conta.

## Como resgatar o crédito de $300 em 5 passos

A parte chata dessas ofertas de teste grátis quase sempre é o cadastro. A Vultr não te dá crédito só por criar conta com e-mail, ela quer confirmar que você é uma pessoa real e que tem um meio de pagamento válido. Faz sentido, considerando que a plataforma já foi alvo de fraudes massivas. O fluxo é mais ou menos assim:

1. **Acesse a Vultr pelo link promocional.** Esse é o passo que mais confunde. Se você entrar direto no site e digitar o código depois, às vezes o bônus não é aplicado. O ideal é usar o link de afiliado/promoção já com o código embutido, como 👉 [este link oficial de cadastro com $300](https://www.vultr.com/promo/try300/?ref=9738262-9J).
2. **Crie a conta com e-mail válido ou use GitHub/Google.** A senha precisa ter pelo menos 10 caracteres, com maiúscula, minúscula e número.
3. **Adicione um método de pagamento.** Aqui está o filtro: a Vultr pede cartão (Visa, Mastercard, Amex, Discover, JCB), PayPal, Alipay, UnionPay ou BitPay. Vai aparecer uma pequena pré-autorização no cartão (alguns centavos) que cai sozinha em poucos dias — não é cobrança.
4. **Resgate o código promocional, se ainda não foi aplicado automaticamente.** Vá em Billing → Gift Code e cole o código. Para o link de $300 já vem embutido, mas vale conferir se o crédito apareceu na sua conta.
5. **Ative a 2FA e comece a deployar.** A autenticação em dois fatores não é obrigatória para o crédito promocional, mas é exigida para o Free Tier. Como você já vai estar mexendo com servidores, vale ligar — Google Authenticator ou Yubikey funcionam.

Pronto. Com o crédito na conta, é só ir em **Products → Deploy Server** e escolher a configuração, a região e o sistema operacional. Em menos de um minuto a instância está no ar.

## Free Tier: a instância grátis de verdade (com ressalvas)

O Free Tier é a proposta mais "limpa" de teste grátis: você não precisa de cartão para usar a instância depois de aprovado, não é cobrado, e a instância fica disponível enquanto o programa existir. O hardware é modesto — 1 vCPU, 512 MB de RAM, 10 GB de SSD, IPv4 — mas dá para rodar um blog pequeno, um webhook, um bot, um site estático servido por Nginx, coisas assim.

A parte chata é o acesso. A Vultr deixa claro que o programa é em fases, com quantidade limitada, e que a seleção é por **sorteio ponderado** baseado em um "score" calculado a partir das informações que você fornece na inscrição. Quanto mais detalhado você for sobre quem é você e o que pretende fazer com a instância, maior a chance. Eles não revelam os critérios exatos justamente para evitar abuso.

Você se inscreve pelo painel em **Settings → Free Tier**. Se for aprovado, recebe um e-mail e a instância aparece na página de deploy, em **Cloud Compute → Regular → Free Instance**. Por enquanto só está disponível em três regiões: Miami, Seattle e Frankfurt. Para o público brasileiro, Miami costuma ter a melhor latência entre as três.

## Comparando as três formas de teste grátis

Antes de sair usando, vale a pena olhar lado a lado o que cada uma entrega:

| Forma de teste | Valor/tipo | Validade | Exige cartão? | Restrições |
|---|---|---|---|---|
| Crédito promocional ($300) | $300 em crédito | 30 dias após o cadastro | Sim | Novos clientes; um código por conta; produtos selecionados |
| Crédito promocional ($200) | $200 em crédito | 30 dias | Sim | Mesmas regras acima |
| Código VULTRMATCH | Dobra seu depósito até +$100 | Maior validade que o crédito promocional | Sim (precisa depositar) | Um código por conta |
| Free Tier | 1 instância: 1 vCPU / 512 MB / 10 GB | Enquanto o programa existir | Sim para inscrição; não para uso | Acesso por sorteio; regiões limitadas |

A escolha depende do seu objetivo. Se você quer só testar a plataforma por um mês sem compromisso, o 👉 [link de $300 em crédito](https://www.vultr.com/promo/try300/?ref=9738262-9J) é a melhor porta de entrada. Se você já sabe que vai usar a Vultr para valer e pretende depositar, o VULTRMATCH te dá mais "vida" para o crédito. Se você quer rodar algo pequeno por tempo indeterminado sem pagar nada, tente o Free Tier — mas tenha um plano B caso não seja aprovado logo.

## Tabela completa de planos da Vultr (todos os níveis)

Aqui está a parte que mais interessa para quem está decidindo onde gastar o crédito do teste grátis. A Vultr divide as instâncias em duas grandes famílias: **Cloud Compute** (vCPU compartilhada) e **Optimized Cloud Compute** (vCPU dedicada). Dentro delas, há subcategorias por perfil de hardware e tipo de uso. Todos os preços abaixo vêm da página de pricing oficial e são cobrados por hora até o teto mensal (calculado sobre 672 horas, ou 28 dias).

### Cloud Compute — Regular Performance (Intel anterior, SSD comum)

Ideal para blog pessoal, site de baixo tráfego, ambiente de dev/test.

| vCPU | RAM | BW | SSD | Preço/mês | Preço/hora | Link |
|---|---|---|---|---|---|---|
| 1 | 0.5 GB | 0.5 TB | 10 GB | $2.50 (só IPv6) | $0.004 |  [Testar este plano](https://www.vultr.com/products/regular-performance-compute/?ref=9738262-9J) |
| 1 | 0.5 GB | 0.5 TB | 10 GB | $3.50 | $0.005 |  [Testar este plano](https://www.vultr.com/products/regular-performance-compute/?ref=9738262-9J) |
| 1 | 1 GB | 1 TB | 25 GB | $5 | $0.007 |  [Testar este plano](https://www.vultr.com/products/regular-performance-compute/?ref=9738262-9J) |
| 1 | 2 GB | 2 TB | 55 GB | $10 | $0.015 |  [Testar este plano](https://www.vultr.com/products/regular-performance-compute/?ref=9738262-9J) |
| 2 | 2 GB | 3 TB | 65 GB | $15 | $0.022 |  [Testar este plano](https://www.vultr.com/products/regular-performance-compute/?ref=9738262-9J) |
| 2 | 4 GB | 3 TB | 80 GB | $20 | $0.030 |  [Testar este plano](https://www.vultr.com/products/regular-performance-compute/?ref=9738262-9J) |
| 4 | 8 GB | 4 TB | 160 GB | $40 | $0.060 |  [Testar este plano](https://www.vultr.com/products/regular-performance-compute/?ref=9738262-9J) |
| 6 | 16 GB | 5 TB | 320 GB | $80 | $0.119 |  [Testar este plano](https://www.vultr.com/products/regular-performance-compute/?ref=9738262-9J) |
| 8 | 32 GB | 6 TB | 640 GB | $160 | $0.238 |  [Testar este plano](https://www.vultr.com/products/regular-performance-compute/?ref=9738262-9J) |
| 16 | 64 GB | 10 TB | 1280 GB | $320 | $0.476 |  [Testar este plano](https://www.vultr.com/products/regular-performance-compute/?ref=9738262-9J) |
| 24 | 96 GB | 15 TB | 1600 GB | $640 | $0.952 |  [Testar este plano](https://www.vultr.com/products/regular-performance-compute/?ref=9738262-9J) |

### Cloud Compute — High Performance (AMD EPYC ou Intel Xeon, NVMe)

Para dev/test, pequenos bancos, servidores web com algum tráfego. Mesmas especificações para AMD e Intel.

| vCPU | RAM | BW | NVMe | Preço/mês | Preço/hora | Link |
|---|---|---|---|---|---|---|
| 1 | 1 GB | 2 TB | 25 GB | $6 | $0.009 |  [Testar este plano](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 1 | 2 GB | 3 TB | 50 GB | $12 | $0.018 |  [Testar este plano](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 2 | 2 GB | 4 TB | 60 GB | $18 | $0.027 |  [Testar este plano](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 2 | 4 GB | 5 TB | 100 GB | $24 | $0.036 |  [Testar este plano](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 4 | 8 GB | 6 TB | 180 GB | $48 | $0.071 |  [Testar este plano](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 4 | 12 GB | 7 TB | 260 GB | $72 | $0.107 |  [Testar este plano](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 8 | 16 GB | 8 TB | 350 GB | $96 | $0.143 |  [Testar este plano](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 12 | 24 GB | 12 TB | 500 GB | $144 | $0.214 |  [Testar este plano](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

### Cloud Compute — High Frequency (Intel Xeon 3GHz+, NVMe)

Bom para CMS, jogos pequenos, workloads que precisam de clock alto.

| vCPU | RAM | BW | NVMe | Preço/mês | Preço/hora | Link |
|---|---|---|---|---|---|---|
| 1 | 1 GB | 1 TB | 32 GB | $6 | $0.009 |  [Testar este plano](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 1 | 2 GB | 2 TB | 64 GB | $12 | $0.018 |  [Testar este plano](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 2 | 2 GB | 3 TB | 80 GB | $18 | $0.027 |  [Testar este plano](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 2 | 4 GB | 3 TB | 128 GB | $24 | $0.036 |  [Testar este plano](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 3 | 8 GB | 4 TB | 256 GB | $48 | $0.071 |  [Testar este plano](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 4 | 16 GB | 5 TB | 384 GB | $96 | $0.143 |  [Testar este plano](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 6 | 24 GB | 6 TB | 448 GB | $144 | $0.214 |  [Testar este plano](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 8 | 32 GB | 7 TB | 512 GB | $192 | $0.286 |  [Testar este plano](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 12 | 48 GB | 8 TB | 768 GB | $256 | $0.381 |  [Testar este plano](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |

### Optimized Cloud Compute — General Purpose (vCPU dedicada, AMD EPYC)

Para servidores web/app, e-commerce, jogos, streaming, APIs, bancos relacionais.

| vCPU | RAM | BW | NVMe | Preço/mês | Preço/hora | Link |
|---|---|---|---|---|---|---|
| 1 | 4 GB | 4 TB | 30 GB | $30 | $0.045 |  [Testar este plano](https://www.vultr.com/products/general-purpose-compute/?ref=9738262-9J) |
| 2 | 8 GB | 5 TB | 50 GB | $60 | $0.089 |  [Testar este plano](https://www.vultr.com/products/general-purpose-compute/?ref=9738262-9J) |
| 4 | 16 GB | 6 TB | 80 GB | $120 | $0.179 |  [Testar este plano](https://www.vultr.com/products/general-purpose-compute/?ref=9738262-9J) |
| 8 | 32 GB | 7 TB | 160 GB | $240 | $0.357 |  [Testar este plano](https://www.vultr.com/products/general-purpose-compute/?ref=9738262-9J) |
| 16 | 64 GB | 8 TB | 320 GB | $480 | $0.714 |  [Testar este plano](https://www.vultr.com/products/general-purpose-compute/?ref=9738262-9J) |
| 24 | 96 GB | 9 TB | 480 GB | $720 | $1.071 |  [Testar este plano](https://www.vultr.com/products/general-purpose-compute/?ref=9738262-9J) |
| 32 | 128 GB | 9 TB | 640 GB | $960 | $1.429 |  [Testar este plano](https://www.vultr.com/products/general-purpose-compute/?ref=9738262-9J) |
| 40 | 160 GB | 10 TB | 768 GB | $1.200 | $1.786 |  [Testar este plano](https://www.vultr.com/products/general-purpose-compute/?ref=9738262-9J) |
| 64 | 192 GB | 11 TB | 960 GB | $1.920 | $2.857 |  [Testar este plano](https://www.vultr.com/products/general-purpose-compute/?ref=9738262-9J) |
| 96 | 256 GB | 12 TB | 1280 GB | $3.840 | $5.714 |  [Testar este plano](https://www.vultr.com/products/general-purpose-compute/?ref=9738262-9J) |

### Optimized Cloud Compute — CPU Optimized

Para encoding de vídeo, batch, CI/CD, HPC, ad serving, analytics.

| vCPU | RAM | BW | NVMe | Preço/mês | Preço/hora | Link |
|---|---|---|---|---|---|---|
| 1 | 2 GB | 4 TB | 25 GB | $28 | $0.042 |  [Testar este plano](https://www.vultr.com/products/cpu-optimized-compute/?ref=9738262-9J) |
| 2 | 4 GB | 5 TB | 50 GB | $40 | $0.060 |  [Testar este plano](https://www.vultr.com/products/cpu-optimized-compute/?ref=9738262-9J) |
| 2 | 4 GB | 5 TB | 75 GB | $45 | $0.067 |  [Testar este plano](https://www.vultr.com/products/cpu-optimized-compute/?ref=9738262-9J) |
| 4 | 8 GB | 6 TB | 75 GB | $80 | $0.119 |  [Testar este plano](https://www.vultr.com/products/cpu-optimized-compute/?ref=9738262-9J) |
| 4 | 8 GB | 6 TB | 150 GB | $90 | $0.134 |  [Testar este plano](https://www.vultr.com/products/cpu-optimized-compute/?ref=9738262-9J) |
| 8 | 16 GB | 7 TB | 150 GB | $160 | $0.238 |  [Testar este plano](https://www.vultr.com/products/cpu-optimized-compute/?ref=9738262-9J) |
| 8 | 16 GB | 7 TB | 300 GB | $180 | $0.268 |  [Testar este plano](https://www.vultr.com/products/cpu-optimized-compute/?ref=9738262-9J) |
| 16 | 32 GB | 8 TB | 300 GB | $320 | $0.476 |  [Testar este plano](https://www.vultr.com/products/cpu-optimized-compute/?ref=9738262-9J) |
| 16 | 32 GB | 8 TB | 500 GB | $360 | $0.536 |  [Testar este plano](https://www.vultr.com/products/cpu-optimized-compute/?ref=9738262-9J) |
| 32 | 64 GB | 9 TB | 500 GB | $640 | $0.952 |  [Testar este plano](https://www.vultr.com/products/cpu-optimized-compute/?ref=9738262-9J) |
| 32 | 64 GB | 10 TB | 1000 GB | $720 | $1.071 |  [Testar este plano](https://www.vultr.com/products/cpu-optimized-compute/?ref=9738262-9J) |

### Optimized Cloud Compute — Memory Optimized

Para bancos em memória (Memcached, Redis grandes), analytics em tempo real, MySQL pesado.

| vCPU | RAM | BW | NVMe | Preço/mês | Link |
|---|---|---|---|---|---|
| 1 | 8 GB | 5 TB | 50 GB | $40 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 2 | 16 GB | 6 TB | 100 GB | $80 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 2 | 16 GB | 6 TB | 200 GB | $100 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 2 | 16 GB | 6 TB | 400 GB | $125 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 4 | 32 GB | 8 TB | 200 GB | $160 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 4 | 32 GB | 8 TB | 400 GB | $195 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 4 | 32 GB | 8 TB | 800 GB | $250 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 8 | 64 GB | 9 TB | 400 GB | $320 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 8 | 64 GB | 9 TB | 800 GB | $390 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 8 | 64 GB | 9 TB | 1600 GB | $500 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 16 | 128 GB | 10 TB | 800 GB | $640 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 16 | 128 GB | 10 TB | 1600 GB | $785 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 16 | 128 GB | 10 TB | 3200 GB | $1.000 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 24 | 192 GB | 11 TB | 1200 GB | $960 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 24 | 192 GB | 11 TB | 2400 GB | $1.175 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 24 | 192 GB | 11 TB | 4800 GB | $1.500 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 32 | 256 GB | 12 TB | 1600 GB | $1.280 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |
| 32 | 256 GB | 12 TB | 3200 GB | $1.565 |  [Testar este plano](https://www.vultr.com/products/memory-optimized-compute/?ref=9738262-9J) |

### Optimized Cloud Compute — Storage Optimized

Para bancos não relacionais (Cassandra, MongoDB), OLTP de alta frequência.

| vCPU | RAM | BW | NVMe | Preço/mês | Link |
|---|---|---|---|---|---|
| 1 | 8 GB | 4 TB | 150 GB | $75 |  [Testar este plano](https://www.vultr.com/products/storage-optimized-compute/?ref=9738262-9J) |
| 2 | 16 GB | 6 TB | 320 GB | $125 |  [Testar este plano](https://www.vultr.com/products/storage-optimized-compute/?ref=9738262-9J) |
| 2 | 16 GB | 6 TB | 480 GB | $155 |  [Testar este plano](https://www.vultr.com/products/storage-optimized-compute/?ref=9738262-9J) |
| 4 | 32 GB | 7 TB | 640 GB | $250 |  [Testar este plano](https://www.vultr.com/products/storage-optimized-compute/?ref=9738262-9J) |
| 4 | 32 GB | 7 TB | 960 GB | $310 |  [Testar este plano](https://www.vultr.com/products/storage-optimized-compute/?ref=9738262-9J) |
| 8 | 64 GB | 8 TB | 1280 GB | $500 |  [Testar este plano](https://www.vultr.com/products/storage-optimized-compute/?ref=9738262-9J) |
| 8 | 64 GB | 8 TB | 1920 GB | $620 |  [Testar este plano](https://www.vultr.com/products/storage-optimized-compute/?ref=9738262-9J) |
| 16 | 128 GB | 9 TB | 2560 GB | $1.000 |  [Testar este plano](https://www.vultr.com/products/storage-optimized-compute/?ref=9738262-9J) |
| 16 | 128 GB | 9 TB | 3840 GB | $1.240 |  [Testar este plano](https://www.vultr.com/products/storage-optimized-compute/?ref=9738262-9J) |
| 24 | 192 GB | 10 TB | 3840 GB | $1.500 |  [Testar este plano](https://www.vultr.com/products/storage-optimized-compute/?ref=9738262-9J) |
| 24 | 192 GB | 10 TB | 5760 GB | $1.850 |  [Testar este plano](https://www.vultr.com/products/storage-optimized-compute/?ref=9738262-9J) |
| 32 | 256 GB | 12 TB | 5760 GB | $2.000 |  [Testar este plano](https://www.vultr.com/products/storage-optimized-compute/?ref=9738262-9J) |

### Cloud GPU — para IA e HPC

| GPU | Modelo | vCPU | RAM | NVMe | Preço/mês | Link |
|---|---|---|---|---|---|---|
| 1 | NVIDIA GH200 | 72 | 480 GB | 4800 GB | $2.913 |  [Testar GPU](https://www.vultr.com/products/cloud-gpu/?ref=9738262-9J) |
| 8 | NVIDIA H100 | 224 | 2048 GB | 32640 GB | $13.432 |  [Testar GPU](https://www.vultr.com/products/cloud-gpu/?ref=9738262-9J) |

> Os preços de GPU GH200 e H100 acima referem-se a contratos reservados de 36 meses, 100% pré-pagos. Para uso horário sob demanda, é preciso consultar o painel. A Vultr também oferece GPUs fracionadas (partes de uma GPU) e outras placas como A100 e L40 — explore todas no 👉 [link de Cloud GPU](https://www.vultr.com/products/cloud-gpu/?ref=9738262-9J).

## E o brasileiro: dá para usar com baixa latência?

Aí entra um ponto que muita gente esquece de checar antes de cair no teste grátis: onde estão os datacenters. A Vultr tem 33 regiões ao redor do mundo, e para o público brasileiro a boa notícia é que existe **datacenter em São Paulo**. Em 2023 a Vultr expandiu a capacidade de São Paulo em 200%, justamente para acompanhar o crescimento da demanda na América Latina.

Na prática, isso significa que se você hospedar seu site, app ou bot em São Paulo, a latência para usuários no Brasil costuma ficar abaixo de 40 ms na maioria dos provedores. Para projetos com público no Brasil, faz muita diferença comparado a hospedar em Miami ou no Texas. Vale sempre rodar o teste de velocidade no 👉 [Looking Glass de São Paulo](https://sao-br-ping.vultr.com/) antes de escolher a região.

Sobre impostos: o Brasil não aparece na lista de países em que a Vultr coleta VAT/imposto local na tabela oficial, então a cobrança no cartão tende a sair pelo valor cheio em dólar, sem adicional de imposto por parte da Vultr. Fique atento ao IOF do seu cartão, que é por conta do banco emissor.

## O que dá para testar de verdade com $300 em 30 dias

É muito crédito, mas também passa rápido. Vale fazer as contas para não desperdiçar. Com $300 em 30 dias, você consegue rodar sem parar:

- **Uma instância High Performance de 8 vCPU / 16 GB / 350 GB NVMe** ($96/mês) o mês inteiro — sobram $204 para brincar com outras coisas.
- **Uma General Purpose dedicada de 4 vCPU / 16 GB** ($120/mês) com bastante folga.
- **Várias instâncias menores em paralelo**, simulando um ambiente de produção: uma web, um banco, um cache, um load balancer. Ótimo para testar arquitetura.
- **Uma GPU fracionada para um experimento de IA** — não dá para rodar H100 o mês inteiro com $300 (são quase $20/hora), mas dá para testar inferência com GPUs menores por algumas horas.

O que **não** dá para fazer com o crédito promocional:

- Esperar o crédito durar para sempre. Em 30 dias ele expira, ponto. O que não foi usado, perde.
- Combinar com outros códigos. A Vultr é clara: um código por conta, não cumulativo.
- Usar em todos os produtos sem exceção. O crédito se aplica "a produtos selecionados", segundo a própria página de cupons. Na prática, Cloud Compute, Bare Metal, Object Storage, Block Storage, Kubernetes e GPU costumam estar liberados, mas vale conferir no painel se há alguma restrição para o produto que você quer testar.

## Dicas para aproveitar o teste grátis ao máximo

Pensa nessas dicas como quem já passou pelo caminho e aprendeu do jeito difícil:

**Teste a região antes de commitar.** Use o Looking Glass para medir a latência do seu provedor de internet até cada datacenter. A diferença entre São Paulo e Miami para um usuário no Sul do Brasil pode ser grande.

**Ative snapshots desde o início.** Snapshot custa $0.05/GB por mês, mas salva sua vida se você quebrar a instância configurando algo. Com crédito de teste, esse custo é irrisório.

**Configure firewall nativa da Vultr.** Ela intercepta o tráfego antes mesmo de chegar no sistema operacional. É grátis e evita que sua instância de teste vire alvo de bot scanning em minutos.

**Não deixe instâncias paradas acumulando custo.** Diferente do que muita gente acha, instância parada na Vultr continua cobrando, porque os recursos (RAM, IP, SSD) ficam reservados. Se não vai usar, **destrua** (DESTROY), não apenas desligue.

**Aproveite os 2 TB de banda grátis por conta.** Todo mês a Vultr dá 2 TB de tráfego de saída gratuito no nível da conta, além do que vem com cada instância. Tráfego de entrada é sempre grátis. Acima disso, cobra $0.01/GB.

**Para projetos sérios, considere o VULTRMATCH.** Se você já sabe que vai usar a Vultr para valer, deposita $100 e usa o código VULTRMATCH, você dobra para $200 com validade maior que a do crédito promocional. É a melhor relação custo-benefício para quem está migrando de outra nuvem.

## Perguntas frequentes sobre o Vultr teste grátis

**O crédito de $300 é mesmo grátis ou tem pegadinha?**
É crédito de verdade, mas tem regras: só para novos clientes, exige método de pagamento válido (cartão ou PayPal), expira em 30 dias e não é cumulativo com outros códigos. A "pegadinha" é que a Vultr quer confirmar que você é real, então pede cartão.

**Vou ser cobrado se eu usar só o crédito?**
Não, enquanto você tiver saldo de crédito promocional ativo, ele é consumido primeiro. Só é cobrado quando o crédito acaba ou expira e você tem instâncias rodando.

**Posso usar o Free Tier mesmo sem ser aprovado no sorteio?**
Não. O Free Tier é por seleção, com quantidade limitada. Se não for aprovado, você não tem acesso à instância grátis permanente — mas pode usar o crédito promocional normalmente.

**Dá para pagar com Pix ou boleto?**
Não diretamente. A Vultr aceita cartão (Visa, Mastercard, Amex, Discover, JCB), PayPal, Alipay, UnionPay e BitPay (cripto). Via PayPal, dependendo da região, dá para usar Pix/boleto indiretamente, mas é mais trabalhoso.

**O preço é o mesmo em todos os datacenters?**
Na maioria sim, mas a Vultr avisa que algumas regiões podem ter preços diferentes por causa de custos locais. O painel sempre mostra o preço atualizado da região escolhida antes de você confirmar o deploy.

**Instância parada cobra?**
Cobra. Recursos ficam reservados. Para parar de pagar, use DESTROY no painel.

**Tem IPv6?**
Sim, em todos os 32 datacenters. Inclusive o plano mais barato ($2.50/mês) é IPv6-only, sem IPv4 — uma forma econômica de rodar algo que não precise de IPv4 público.

## Vale a pena o teste grátis da Vultr?

Resumindo: vale, especialmente se você está avaliando sair de uma nuvem maior (AWS, Azure, GCP) ou se quer começar um projeto novo sem comprometer cartão de crédito logo de cara. O crédito de $300 dá espaço real para testar arquiteturas completas por um mês, e a presença do datacenter em São Paulo torna a experiência boa para usuários brasileiros.

O que você precisa ter claro é que **teste grátis não é plano gratuito para sempre**. O crédito expira em 30 dias, o Free Tier é por sorteio e tem hardware modesto, e o VULTRMATCH exige depósito. Para uso contínuo depois do teste, a entrada mais barata é o plano Regular Performance de $3.50/mês (com IPv4) ou o de $2.50/mês (só IPv6) — suficiente para um blog, um webhook, um bot pequeno.

Se você quer dar o primeiro passo agora sem pensar muito, o caminho mais direto é o 👉 [link de cadastro com $300 em crédito](https://www.vultr.com/promo/try300/?ref=9738262-9J). Em menos de cinco minutos você está com a conta no ar, o crédito na carteira e a primeira instância deployando. O resto é com você.

> Lembre: o crédito expira em 30 dias depois do cadastro. Se for só explorar, faça isso logo no começo do mês, para ter tempo de testar com calma.
