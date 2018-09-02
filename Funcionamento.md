Esta página tem como objetivo descrever o comportamento criado para a aplicação de acordo com os requisitos passados. 

Foi definido que a aplicação teria 3 diferentes visões:

* Administrador: responsável por inserir, atualizar, remover e visualizar usuários.
* Triador: responsável por incluir e visualizar processos, bem como atribuir um ou mais usuários para realizar um parecer algum processo.
* Finalizador: visualizar os processos sem parecer e incluir o parecer sobre o processo. 

Tendo em vista estes requisitos, foram criados 3 menus na aplicação (usuários, processos e pareceres), onde cada usuário pode acessar somente o menu no qual o mesmo possui acesso. Os demais menus não ficarão disponíveis, caso o usuário não possua acesso. Para entender o comportamento específico para cada menu, consulte os itens abaixo.

## Administador

O perfil de administrador pode acessar somente o menu de usuários. Ao logar na aplicação, o usuário já será redirecionado para a página de usuários. Nesta página é possível:

### Visualizar usuários
Todos os usuários inseridos ficam disponíveis na listagem.

### Inserir usuários

Clicando no botão ➕ Usuário, é possível abrir o cadastro de usuários. Todos os campos do cadastro são obrigatórios para inserir um funcionário. 

### Atualizar usuário

Clicando no lápis, na linha do usuário que precisa ser editado, é possível abrir a edição do usuário. É possível notar que, ao editar um usuário, a senha do mesmo não está preenchida. Este comportamento foi implementado para que a senha do usuário não seja exposta. Porém, ainda é possível criar uma nova senha, ou caso necessite, apenas editar o usuário, sem precisar informar a senha. Para este último caso, a senha do usuário não é alterada. 

Não é possível editar o usuário que está logado na aplicação.

### Remover usuários

Clicando no botão de lixeira, na linha do usuário que precisa ser removido, será aberta uma modal de confirmação. Ao confirmar, o usuário será excluído. 

Não é possível excluir o usuário que está logado na aplicação.

## Triador

O perfil de triador pode acessar somente o menu de processos. Neste menu é possível:

### Inserir processos

Clicando no botão ➕ Processo, será aberto o cadastro de processo. Todos campos são obrigatórios para cadastrar um processo.

### Atribuir usuários

Clicando no ícone de mais usuários, será aberto o cadastro de vínculo. Neste cadastro, basta selecionar os usuários que deseja vincular e clicar em salvar. Caso tenha esquecido de algum usuário, não tem problema, basta voltar na tela de vínculo e adicionar mais usuários. São exibidos somente os usuários não vinculados e que possuem perfil de finalizador.

## Finalizador

O perfil de finalizador tem acesso somente à tela de Pareceres. Neste menu é possível:

### Visualizar processos

É possível visualizar todos os processos vinculados ao usuário logado. Todos os processos são exibidos, independente de status, porém, os processos pendentes são exibidor com o ícone de documento no final da linha, para que o usuário possa identificar o que ainda está pendente.

### Inserir um parecer sobre o processo

Clicando no ícone de documento, na linha do processo, é possível inserir um parecer sobre o processo. Todos os campos são obrigatórios. Ao salvar o parecer, não possível editá-lo, logo, o ícone de documento não estará mais disponível.

*** 

## Login e logout

Para logar na aplicação, basta acessar a tela de login, colocar usuário e senha e clicar em "Entrar" (ou apertar a tecla Enter). Para sair da aplicação, basta clicar no ícone de logout, disponível no canto superior direito da tela durante a sessão do usuário.