Este wiki é usado para registros menos voláteis, mesmo que sejam questões em aberto. Por exemplo, ele poderá registrar pesquisas para soluções ou novos desenvolvimentos.

Questões que são mais "de momento", ou que são "tarefas", estarão como [_issues_](/alexandre-mbm/my-bad-blocks/issues).

Arquivos de dados são versionados juntamente com os programas que fazem uso deles.

# O problema

Um HD Maxtor de 80 GB estava particionado entre Windows e Ubuntu. Começou a apresentar setores defeituosos. O Windows estava em NTFS e o Linux usava EXT3 para `/`e EXT4 para `/home`. Registros de varreduras foram guardados neste wiki. O disco foi reformatado. Limpo. Agora é só Ubuntu: EXT4 para para `/` e BTRFS para `/home`.

EXT4 permitirá mais manutenção no `/`.

BTRFS está sendo aprendido pelo usuário, sua administração. O `/home` será espelhado num disco sem defeitos.

Nada de muito importante será fiado nesse disco rígido. Meus objetivos são:

- Aprender a administrar _bad blocks_
- Criar utilitários de linhas comando para a "manutenção"
- Observar como o dispositivo vai degradar-se até não prestar mais