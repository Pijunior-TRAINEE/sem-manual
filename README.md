# Sem Manual

Desafios práticos do Programa de Trainee da diretoria de Projetos da **Pi Júnior UFMG**.

Em uma tarde, uma equipe de 3 a 5 pessoas recebe uma **pergunta real**, sem tutorial e sem solução pronta, e precisa respondê-la com tecnologia. No fim, cada equipe apresenta o que construiu e como chegou lá.

> **O nome é a regra.** Não há passo a passo, ferramenta obrigatória nem solução esperada. Quem decide o que construir, como dividir o trabalho e quando parar é a equipe. A organização valoriza **autonomia** e **criatividade** acima de tudo.

---

## Os desafios

| Desafio | A pergunta | O que a equipe constrói |
|---|---|---|
| [Desafio 1](desafio-01-votos-mineiros/) | **Como votam os deputados mineiros?** | Uma análise interativa das votações da Câmara, por tema e por deputado |
| [Desafio 2](desafio-02-briefing-diario/) | **Como se manter informado com tantas fontes diferentes?** | Um briefing diário gerado por IA a partir de notícias, e um bot no Telegram que responde perguntas sobre o dia |

Cada desafio tem uma **proposta** curta em `proposta.pdf`: a dinâmica, o problema e alguns pontos de partida. Ela não diz como resolver: isso é com a equipe.

---

## O que se espera: um MVP

MVP (*produto mínimo viável*) é a menor versão que **mostra que a ideia funciona** e **responde à pergunta**. Em uma tarde, não dá para fazer um produto completo, e ninguém espera isso.

| É MVP | Não é MVP |
|---|---|
| Um script que roda de ponta a ponta com dados reais | Uma interface bonita com dados inventados |
| Uma resposta à pergunta, mesmo parcial, com os limites explicados | Uma lista de tudo que daria para fazer, sem nada funcionando |
| Uma escolha simples que a equipe entende e explica | Uma arquitetura sofisticada que ninguém consegue rodar |
| "Funciona para MG em 2025; com mais tempo, faríamos X" | "Quase funcionou" |

**Regra de bolso:** primeiro, faça a resposta mais simples funcionar de ponta a ponta. Só depois melhore o que já existe.

---

## Como é a tarde

O tempo total varia de 3 a 6 horas. A proporção é a mesma:

| Etapa | Tarde de 4 h | Tarde de 6 h | O que acontece |
|---|---|---|---|
| Abertura | 15 min | 15 min | A organização apresenta o desafio e tira dúvidas. As equipes já estão formadas. |
| Planejamento | 25 min | 40 min | A equipe lê a proposta, define a resposta que quer mostrar, escolhe o caminho e divide os papéis. |
| Construção | 2 h 20 min | 3 h 45 min | Mão na massa. Uma conversa rápida da equipe no meio do tempo ajuda a corrigir o rumo. |
| Congelamento | 20 min | 20 min | Nada de funcionalidade nova. A equipe termina o README e o `arquitetura.md`, abre o PR e ensaia. |
| Apresentações | 40 min | 1 h | Cerca de 8 minutos por equipe, mais perguntas. |

> Na construção, **mentores circulam, mas não resolvem**. Eles fazem perguntas e lembram do tempo. Se a equipe travar de verdade, podem dar uma pista.

### Papéis sugeridos

Equipes de 3 a 5 pessoas funcionam melhor quando cada pessoa sabe pelo que responde. Os papéis são sugestões e uma pessoa pode acumular mais de um:

| Papel | Responde por |
|---|---|
| **Dados** | Obter, limpar e guardar os dados. |
| **Lógica** | A análise, a IA ou as regras que transformam dados em resposta. |
| **Interface** | O que o usuário vê: painel, gráfico, bot. |
| **Coordenação** | O tempo, o escopo do MVP, o README e a apresentação. Também programa. |

---

## Como entregar (Fork + Pull Request)

O modelo é o mesmo das trilhas do trainee. Cada **equipe** entrega **um Pull Request** por desafio.

### Padrão de entregas

| Item | Padrão |
|---|---|
| Pasta | `<desafio>/entregas/equipe-XX/` (número da equipe com dois dígitos: `equipe-01`, `equipe-02`…) |
| Branch | `feat/desafio-0X-equipe-XX` |
| Commits e título do PR | `feat(desafio-0X): descrição curta` (Conventional Commits) |
| Ambiente Python | `uv`, Python `>=3.12` (se usar Python) |

### Passo a passo

1. **Uma pessoa da equipe faz o Fork** deste repositório e adiciona as outras como colaboradoras do fork (*Settings > Collaborators*).
2. **Todos clonam o fork** e trabalham na mesma branch, ou em branches próprias que se juntam na branch da equipe:

   ```bash
   git clone https://github.com/<usuario-do-fork>/sem-manual.git
   cd sem-manual
   git switch -c feat/desafio-01-equipe-03
   ```

3. **Copie os modelos** para a pasta da equipe:

   ```bash
   mkdir -p desafio-01-votos-mineiros/entregas/equipe-03/scripts
   cp modelos/README-equipe.md desafio-01-votos-mineiros/entregas/equipe-03/README.md
   cp modelos/arquitetura.md   desafio-01-votos-mineiros/entregas/equipe-03/arquitetura.md
   ```

4. **Commits pequenos e frequentes**, durante a tarde, não só no fim:

   ```bash
   git add desafio-01-votos-mineiros/entregas/equipe-03/
   git commit -m "feat(desafio-01): baixa votações de 2025 e filtra deputados de MG"
   git push -u origin feat/desafio-01-equipe-03
   ```

5. **No congelamento, abra o Pull Request** da branch da equipe para a `main` deste repositório, preenchendo o template.

### Estrutura da entrega

```text
<desafio>/entregas/equipe-XX/
├── scripts/            # Todo o código: coleta, análise, painel, bot...
├── arquitetura.md      # Como a solução funciona, com diagrama, e as decisões da equipe
├── README.md           # A resposta à pergunta, como rodar, quem fez o quê e o que faltou
├── pyproject.toml      # Dependências com uv (se usar Python)
├── uv.lock
└── .env.exemplo        # Os nomes das variáveis secretas, sem os valores (se houver)
```

Os modelos de `README.md` e `arquitetura.md` estão em [`modelos/`](modelos/). Slides não são obrigatórios. Se a equipe usar, coloque o link no README.

> **Nunca** altere arquivos fora da pasta da sua equipe. **Nunca** crie uma pasta `.git` dentro da entrega. **Nunca** commite tokens, chaves ou o `.env`: se acontecer, avise a organização e troque o token na hora.

---

## Regras

1. **Sem serviço pago.** Tudo precisa funcionar com ferramentas gratuitas: APIs públicas, camadas gratuitas, modelos locais.
2. **Segredos fora do Git.** Tokens e chaves ficam no `.env`, que está no `.gitignore`. O repositório leva só o `.env.exemplo`.
3. **IA pode e deve ser usada** como ferramenta de trabalho, desde que a equipe consiga explicar o que entregou. Registre no README como usou.
4. **Regra de parada.** Se uma fonte pedir login, mostrar captcha, bloquear o acesso ou expor dados pessoais, **pare** e chame um mentor. Na Pi Júnior, não contornamos bloqueios.
5. **Respeite as fontes.** Pausas entre requisições, nada de copiar conteúdo protegido na íntegra, link para a origem sempre que mostrar um dado ou uma notícia.
6. **Neutralidade.** A Pi Júnior é apartidária. Mostre dados, não opiniões: nada de rankings de "bons" e "maus" políticos ou de veículos.
7. **Dados grandes fora do Git.** Arquivos baixados ficam em `dados-brutos/` (ignorada pelo Git). O README explica como baixá-los de novo.

---

## Avaliação

**Não há nota.** A organização observa a tarde e a apresentação e devolve **comentários** a cada equipe. Não existe solução certa: duas equipes podem responder à mesma pergunta de jeitos muito diferentes, e as duas podem estar ótimas.

| O que observamos | Perguntas que guiam a observação |
|---|---|
| **Resolução do problema** | A pergunta foi respondida, com dados reais e limites claros? |
| **Autonomia** | A equipe encontrou o próprio caminho, tomou decisões e cortou escopo na hora certa? |
| **Criatividade** | Que ângulo, formato ou ideia só essa equipe trouxe? |
| **Trabalho em equipe** | Todos participaram? Todos sabem explicar a solução inteira? |
| **Comunicação** | A apresentação mostra a resposta, e não só o código? |

### A apresentação

Cerca de **8 minutos** por equipe, mais perguntas. Roteiro sugerido:

1. **A pergunta e a resposta** (1 min): o que vocês descobriram ou construíram, em uma frase.
2. **Demonstração** (3 min): funcionando, ao vivo ou gravado.
3. **Como chegaram lá** (2 min): o caminho escolhido, o diagrama da arquitetura e o que deu errado no meio.
4. **Limites e próximos passos** (1 min): o que o MVP não faz e o que fariam com mais uma semana.
5. **A equipe** (1 min): como dividiram o trabalho.

Todos da equipe devem conseguir responder a perguntas sobre qualquer parte da solução.

---

## Estrutura do repositório

```text
sem-manual/
├── desafio-01-votos-mineiros/
│   ├── entregas/            # Uma pasta por equipe (equipe-01, equipe-02...)
│   ├── proposta.pdf         # A proposta do desafio (gerada a partir do proposta.tex)
│   ├── proposta.tex
│   ├── avaliacao.md         # Guia da organização (ignorado pelo Git; vai só para o drive interno)
│   └── README.md
├── desafio-02-briefing-diario/
│   └── ...
├── modelos/                 # Modelos de README.md e arquitetura.md para as equipes
├── assets/                  # Logo usado nas propostas
├── .github/                 # Template de Pull Request
└── README.md
```

---

## Para a organização

### Antes da tarde

- [ ] Formar as equipes, misturando perfis e experiência.
- [ ] Conferir se as fontes de dados da proposta continuam no ar e gratuitas.
- [ ] Imprimir ou compartilhar o `proposta.pdf` e o `avaliacao.md` com os mentores (o `avaliacao.md` vem do drive interno).
- [ ] Testar a projeção para as apresentações.

### Depois da tarde

- [ ] Revisar os PRs, deixar comentários e fazer o merge na `main`. O merge registra a entrega, não é uma aprovação.
- [ ] Preencher a ficha de cada equipe no `avaliacao.md` e guardar no drive interno.
- [ ] Anotar o que mudar na proposta para a próxima turma.

### Criar um novo desafio

1. Crie a pasta `desafio-0X-<nome-curto>/` com `entregas/.gitkeep`, `README.md`, `proposta.tex` e `avaliacao.md`.
2. Escreva a proposta com o modelo LaTeX das propostas existentes, que usa a identidade visual da Pi Júnior.
3. Gere o PDF dentro da pasta do desafio e commite o `.tex` e o `.pdf`:

   ```bash
   cd desafio-0X-<nome-curto>
   pdflatex proposta.tex && pdflatex proposta.tex
   ```

4. Resolva o desafio antes, cronometrando, para confirmar que um MVP cabe em uma tarde, sem serviço pago.
5. Adicione o desafio à tabela "Os desafios" deste README.

### Material de apoio

O conteúdo de base (Python, `uv`, Git, GitHub, HTML, JavaScript, DevTools…) fica na [**Pi lib**](https://pijunior-ufmg.github.io/pi-lib/). As trilhas de [Dados](https://pijunior-trainee.github.io/trainee-dados/), [IA](https://pijunior-trainee.github.io/trainee-ia/) e Web (`trainee-web`, em publicação) cobrem o que os desafios usam.
