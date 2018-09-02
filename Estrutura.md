Esta página descreve como foi criada a estrutura do projeto.

O back-end e front-end foram criados totalmente separados. O back-end encontra-se na pasta `api` do projeto, enquanto o front-end encontra-se na pasta `app`.

## Back-end
A estrutura do back-end do projeto foi dividida visando melhor organização. Esta divisão dos pacotes pode ser observada abaixo:

* api: endpoints da aplicação.
* configuration: parte de configuração web da aplicação, bem como configuração do OAuth2.
* core: agrupa algumas classes genéricas que são utilizadas em diversos pontos da aplicação.
* model: as entidades da aplicação.
* repository: os repositories da aplicação.
* representation: onde ficam localizados os Dtos da aplicação.
* service: onde ficam as services da aplicação.
* validators: onde ficam os validators responsáveis por executar regras específicas para cada entidade

## Front-end:

O front-end foi dividido buscando melhor organização e buscando facilitar a localização das funcionalidades. Veja a seguir a divisão de pastas:

* app: todo o código da aplicação fica localizado nesta pasta.
  * core: pasta que agrupa alguns modulos base necessários para executar a aplicação, como por exemplo, configuração do tema, integração com o OAuth2, etc. Também agrupa algumas diretivas básicas.
  * login: pasta que possui o modulo de login/logout da aplicação.
  * main-app: pasta que possui o código da aplicação em si, como o cadastro e listagem de usuários, etc.
  * toolbar-app: pasta onde fica o html da toolbar externa da aplicação.
* public: onde ficam as imagens, icones e o index.html da aplicação.
* style: onde ficam localizados os arquivos .css da própria aplicação.
