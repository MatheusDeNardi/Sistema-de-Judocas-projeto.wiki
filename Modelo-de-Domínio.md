<h1>Modelo de Domínio</h1>

![Captura de tela de 2022-06-02 15-41-20](https://user-images.githubusercontent.com/60018539/171703155-3dd9e81b-aa53-4c6e-a7e5-1953d3128939.png)

<h2>Observações:</h2>
<p>1. No Sistema haverá cadastro de alunos e profesores. As duas entidades possuem atributos em comum que foram colocados na classe Filiado.</p><p>2. Foi preferido agregação ao invés de herança devido às associações das classes. Um aluno pode ser “promovido” a professor, e nesse caso ele deverá continuar com o mesmo número de filiado. No sistema deverá ser cadastrado um professor, relacionando-o a um filiado (aluno) já cadastrado no sistema. Um professor poderá se associar com váriasentidades, enquanto um aluno só pode se associar com uma.</p>