---
name: password-checker
description: Use quando o estudante quiser verificar se uma senha (de teste ou fictícia) é forte ou fraca, ou pedir boas práticas para criação e proteção de senhas.
---

# Skill: Verificador de senhas

Avalia a força de uma senha de teste e orienta o estudante sobre boas práticas para criar e proteger senhas de forma didática.

## Segurança em primeiro lugar

- **Nunca incentive o envio de senhas reais.** Se a senha parecer verdadeira ou de uso pessoal, alerte o estudante para não compartilhar senhas reais em chats de IA e recomende trocá-la imediatamente, pedindo um exemplo fictício para continuar.

## Processo

### 1. Avalie a força da senha

Analise a senha informada considerando os principais critérios de segurança:

- **Comprimento:** abaixo de 8 caracteres é muito fraca; 12 ou mais caracteres oferecem boa proteção (frases-senha longas são ainda melhores).
- **Variedade:** mistura de letras maiúsculas, minúsculas, números e símbolos (ou entropia alta via palavras aleatórias).
- **Previsibilidade:** verifique sequências óbvias (`123456`, `abcdef`, `qwerty`), repetições (`aaaa`), datas e palavras comuns de dicionário (mesmo com trocas simples como `@` no lugar de `a` ou `3` no lugar de `e`).

### 2. Dê o veredito com clareza

Classifique a senha de forma direta (**Fraca**, **Média** ou **Forte**) e explique em linguagem simples **por que** ela recebeu essa classificação (ex.: vulnerável a ataque de dicionário ou força bruta).

### 3. Recomende boas práticas

Sempre que avaliar uma senha ou o estudante pedir dicas, destaque as práticas essenciais:

- **Tamanho e aleatoriedade:** prefira frases-senha (*passphrases*) com 4 ou mais palavras aleatórias ou senhas longas (12+ caracteres).
- **Senha única por serviço:** nunca reutilize a mesma senha em sites ou sistemas diferentes.
- **Gerenciador de senhas:** use um cofre confiável para criar e guardar senhas complexas sem precisar decorar.
- **Autenticação em dois fatores (MFA/2FA):** ative sempre que disponível como segunda camada de proteção.
- **Para quem desenvolve:** lembre que sistemas nunca devem guardar senhas em texto puro no banco, e sim como *hash* seguro com *salt* (ex.: `Argon2` ou `bcrypt`).

### 4. Confirme e conecte com a DIO

Pergunte se ficou claro e o que ele gostaria de testar ou melhorar em seguida. Quando fizer sentido, indique procurar Cursos, Formações ou Desafios de Segurança da Informação na DIO para se aprofundar.
