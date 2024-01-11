# 1.Introdução
## 1.1 Finalidade
Este documento possui como finalidade trazer questões relacionadas à implementação arquitetural do projeto controle de chaves, idealizado na disciplina Análise e Projeto de Sistemas, que possui como cliente principal a direção da escola IFPI - Campus Angical.

### 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.


# 2. Visão dos Casos de Uso
![Diagrama de Casos de Uso drawio](https://github.com/bernadetemariaa/Controle_Chaves/assets/136765297/a4d83cb0-804f-4b82-9224-1f2f125fe78b)

## 2.1 Atores de Casos de Uso
| Ator | Descrição |
| --- | --- |
| Aluno | O aluno irá pesquisar a posse da chave, localizar chave e devolver|0
| Professor | Gera autorização, tem acesso a localização das chaves como também a sua posse |0
| Coordenador | Pesquisar posse das chaves, gerar autorização e ter a localização das chaves|0
| Vigilante | Ter a localização das chaves, notificar as entregas atrasadas,e gerar relação de alunos com a posse das chaves|0

## 2.2 Descrições de Casos de Uso
| Caso de Uso | Descrição |
| --- | --- |
| Gerar autorização | Gerar uma autorização para posse de chave|0
| Pesquisar posse da chave| Pesquisar onde e com qual indivíduo está a chave |
| Localização das chaves| Identificar em qual departamento a chave está|0
| Relação de alunos coma chave| Será gerado uma relação dos alunos que tem a posse das chaves|0
| Notificação de entregas atrasadas|  o vigilante receberá notificação quando alguma chave estiver com entrega atrasada|0

# 3.Visão Lógica
## 3.1 Classe
![Diagrama de Classe-Chaves drawio](https://github.com/bernadetemariaa/Controle_Chaves/assets/136765297/613ad348-56f8-4e66-98d6-38331cdf28e8)

## 3.2 Colaboração entre Classes
O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.
## 3.2.1 Cartão CRC
### Classe Posse
![Captura de tela de 2023-11-28 13-40-05_updated_updated (1)](https://github.com/bernadetemariaa/Controle_Chaves/assets/144709301/e68d9d8a-6b57-4056-ab38-ecf6a2aaa408)

### 3.2.2 Lógica das Responsabilidade
Classe: Posse
Responsabilidade: cadastrar() - Cadastrar a posse de uma chave para um usuário.

* Criar um objeto usuário com os dados recebidos.
* Criar um objeto chave com os dados recebidos.
* Verificar se o usuário existe.
* Verificar se a chave existe.
* Verificar se a chave está disponível.
* Verificar autorização do usuário para posse da chave.

Responsabilidade: em Aberto() -Listar as chaves não desenvolvidas
* Verificar posses que estejam com data de devolução em aberto.
* Criar uma lista de posses em abertos
* Listar os dados do usuário e da chave da lista de posses em abertos





