Desafio de Variáveis e Escopos no GitHub Actions

Respostas das perguntas de reflexão

Por que a Secret aparece como *** no log?

A secret aparece como *** porque o GitHub oculta automaticamente informações sensíveis nos logs. Isso é uma medida de segurança para evitar que dados importantes como senhas ou tokens fiquem visíveis para qualquer pessoa que tenha acesso ao repositório.

O Job 2 consegue ler a variável BUILD_VERSION criada no Job 1? Por quê?

Não consegue. Cada job é executado em um ambiente separado, como se fosse outra máquina, então as variáveis criadas dentro de um job não são compartilhadas automaticamente com outros. Para isso acontecer, seria necessário usar outras formas de passar dados entre jobs, o que não foi feito nesse exercício.
