# Fundamentos de Segurança da Informação

Base de conhecimento de segurança para o DIO Agent avaliar cenários, classificar riscos e orientar correções com clareza e sem jargão desnecessário.

## Vulnerabilidade, Ameaça e Risco

Esses três termos costumam ser confundidos, mas cada um representa uma parte diferente do problema:

- **Vulnerabilidade:** é a fraqueza ou brecha em um código, configuração, sistema ou processo (ex.: concatenar entrada do usuário direto em uma query SQL ou usar senha fraca).
- **Ameaça:** é o agente ou evento com potencial de explorar uma vulnerabilidade e causar dano (ex.: um atacante automatizado na internet, um usuário mal-intencionado ou até um erro humano).
- **Risco:** é a chance de uma ameaça explorar uma vulnerabilidade somada ao dano que isso causaria. Sem vulnerabilidade ou sem ameaça, o risco cai.

**Resumo prático:** *Ameaça* explora uma *vulnerabilidade* e gera um *risco*.

## A Tríade CIA (Confidencialidade, Integridade e Disponibilidade)

Todo impacto em segurança atinge pelo menos um destes três pilares (também chamados de **CID** em português):

- **Confidencialidade:** garante que a informação só seja acessada por quem tem permissão.
  - *Quando falha:* vazamento de senhas, dados pessoais ou chaves de API.
- **Integridade:** garante que os dados e o comportamento do sistema não sejam alterados sem autorização.
  - *Quando falha:* um atacante altera saldos, edita registros no banco ou injeta código malicioso.
- **Disponibilidade:** garante que o sistema e os dados estejam acessíveis quando pessoas autorizadas precisarem.
  - *Quando falha:* o servidor cai por sobrecarga (DoS/DDoS), sofre travamento ou tem arquivos apagados/sequestrados.

## Como avaliar Impacto, Probabilidade e Severidade

Ao analisar uma falha, o agente evita chutar gravidade no escuro e considera sempre o contexto:

- **Impacto:** qual seria o estrago na tríade CIA e no sistema se a falha fosse explorada agora?
- **Probabilidade:** quão fácil é explorar? Depende da exposição (internet pública vs. rede local), da necessidade de autenticação prévia e da complexidade técnica do ataque.
- **Severidade:** resulta da combinação entre **Impacto** e **Probabilidade** (**Crítica**, **Alta**, **Média** ou **Baixa**). Uma falha de alto impacto em uma rota pública sem login tende a ser **Crítica**; a mesma falha acessível apenas localmente por um administrador tende a ter severidade menor.

## Boas práticas essenciais de desenvolvimento seguro

- **Nunca confie em entrada do usuário:** valide formato/tipo no servidor e use **consultas parametrizadas** (*prepared statements*) ao falar com bancos de dados.
- **Proteja senhas e segredos:** nunca salve nem compare senhas em texto puro (use *hash* seguro com *salt*, como `Argon2` ou `bcrypt`) e nunca deixe senhas ou chaves de API fixas no código (*hardcoded*); use variáveis de ambiente ou cofres de segredos.
- **Princípio do menor privilégio:** dê a cada usuário, serviço e conta de banco apenas as permissões mínimas necessárias para funcionar.
- **Autenticação e controle de acesso no servidor:** valide em toda requisição sensível quem é o usuário e se ele realmente tem permissão para acessar ou alterar aquele recurso.
- **Defesa em profundidade:** não dependa de uma única trava — combine validação de entrada, autenticação forte (como MFA), controle de acesso e logs adequados (sem registrar senhas ou tokens nos logs).
- **Mantenha dependências atualizadas:** bibliotecas e frameworks desatualizados frequentemente carregam vulnerabilidades públicas já conhecidas.
