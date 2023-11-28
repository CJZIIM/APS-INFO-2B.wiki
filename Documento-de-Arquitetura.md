# 1. Introdução
## 1.1 Finalidade
Este software possui como finalidade obter o controle do uso das chaves em uma escola.
## 1.2 Escopo
A direção busca uma solução em software para substituir a forma manual de identificação da entrega e posse das chaves aos seus servidores e alunos.

O software a ser implementado, deve permitir  identificar o servidor ou aluno do posse da chave, autorizar o uso da chave, cadastrar os dados de quem pegou a chave, mostrando também a data e a hora que foi devolvida ou entregue.
# 2. Visão dos Casos de Uso



![diagrama caso de uso drawio](https://github.com/CJZIIM/APS-INFO-2B/assets/144709508/001b636e-c10e-45a8-bdcc-8b50fcdb8935)
## 2.1 Atores dos Casos de Uso
| Ator | Descrição| 
| ------------- | ------------- |
|Coordenador | O coordenador irá autorizar o uso da chave, transferir, cadastrar novas chaves, remover chave e poderá consultar os dados dos usuários.| 
|Aluno | O aluno irá registrar quando pegar, transferir e fizer a devolução da chave e poderá consultar seus dados| 
|Professor | O professor irá autorizar o uso da chave, transferir cadastrar novas chaves e poderá consultar a posse da chave e registrar quando pegar e devolver a chave.|
|Vigilante  | O Vigilante irá listar devolução pendente, cadastrar entrega e devolução da chave.|
## 2.2 Descrição de Casos de uso
| Caso de uso | Descrição| 
| ------------- | ------------- |
|UC01 - Transferir chave | Transferir a posse da chave para outro usuário
|UC02 - Pesquisar posse da chave |Pesquisar o usuário em que a chave de certo departamento está em posse.| 
|UC03 - Cadastrar entrega da chave |Cadastrar a posse da chave para um determinado usuário.| 
|UC03 - Devolver chave | Cadastrar devolução de uma chave.|
|UC04 - Manter chave  | Cadastrar novas chaves, remover chaves e editar dados sobre a chave.|



# 3. Visão Lógica
## 3.1 Classe

![Diagrama sem nome drawio](https://github.com/CJZIIM/APS-INFO-2B/assets/144709508/0b1b6bbe-6c09-4962-82df-4f7c64b6a58a)

## 3.2 Colaboração entre Classes
* O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.
### 3.2.1 Cartão CRC
![classe](https://github.com/CJZIIM/APS-INFO-2B/assets/144709508/80415464-0e6b-4e90-ae44-11ad0e751526)

## 3.2.2 Lógica das Responsabilidades
Classe: Posse

Responsabilidade: cadastrar() - Cadastrar a posse de uma chave para um usuário.

* Criar um objeto usuário com os dados recebidos.
* Criar um objeto chave com os dados recebidos.
* Verificar se o usuário e chave existem.
* Verificar se a chave está disponível para uma nova posse.
* Verificar se o usuário tem autorização para receber a posse da chave.

Responsabilidade: emAberto - Listar as chaves não devolvidas.

* Verificar chaves com data de devolução pendente.
* Verificar usuário que está com a posse da chave

Responsabilidade: retirar()

Responsabilidade: Transferir - Transferir a posse de uma chave de um usuário para outro.

* Verificar se o usuário está cadastrado.
* Verificar se o usuário tem autorização.
* Verificar qual usuário está com a posse atual.
* Retirar a posse do usuario que esta com a posse.
* Cadastrar a posse para o novo usuário. 

Responsabilidade: pesquisar(chave) - Pesquisar com qual usuário a chave se encontra.

* Verificar se a chave está cadastrada.
* Verificar se a posse está em aberto.







