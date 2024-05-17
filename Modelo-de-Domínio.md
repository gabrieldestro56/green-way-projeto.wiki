![image](https://github.com/httpDerpyy/green-way-projeto/assets/103201200/bcf0e08f-416e-4813-94e7-c43b5d0fce91)

<table>
  <tr>
    <th>Classe</th>
    <th>Descrição</th>
  </tr>
  <tr>
    <td>Usuário</td>
    <td> A Classe Usuário se refere aos dados de cadastro do usuário, os atributos são utilizados para o login e edição de perfil. O Usuário possui Veículo; o Usuário solicita a Rota.</td>
  </tr>
  <tr>
    <td>Rota</td>
    <td>A classe Rota é responsável por armazenar a distância total e o endereço de destino, CPF e email de cada usuário. O Usuário solicita (1) Rota; A Rota pertence a (1) Usuário;</td>
  </tr>
  <tr>
    <td>Veículo</td>
    <td>A classe Veículo se refere aos dados de cadastro do veículo, os atributos são utilizados para gerar o relatório de rota. O Veículo é de posse do Usuário. O Veículo é usado pelo Relatório de Rota.</td>
  </tr>
  <tr>
    <td>Relatório de Rota</td>
    <td>A classe Relatório de Rota é responsável por armazenar o consumo médio estimado, combustível recomendado e distância total. (1) Relatório de Rota pertence a (1) Rota; (1) Relatório de Rota utiliza (1) Veículo.</td>
  </tr>
</table>
