# Diagrama de Dominio

![](https://raw.githubusercontent.com/WebisD/Teste-do-Sistema-de-Judocas/master/documentos/Diagrama%20de%20Dominio/Diagrama%20de%20Dominio.png)

## Observações

1. No Sistema haverá cadastro de alunos e profesores. As duas entidades possuem atributos em comum que foram colocados na classe Filiado.

1. Foi preferido agregação ao invés de herança devido às associações das classes. Um aluno pode ser “promovido” a professor, e nesse caso ele deverá continuar com o mesmo número de filiado. No sistema deverá ser cadastrado um professor, relacionando-o a um filiado (aluno) já cadastrado no sistema. Um professor poderá se associar com várias entidades, enquanto um aluno só pode se associar com uma.
