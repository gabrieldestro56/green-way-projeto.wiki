# UC-01 Realizar Cadastro	
<table border="1">	
<tr>	
    <td><b>Caso de Uso</b></td>	
    <td><b>Descrição</b></td>	
</tr>	
<tr>	
    <td>Identificador</td>	
    <td>UC_01 Realizar Cadastro</td>	
</tr>	
<tr>	
    <td>Função</td>	
    <td>Fazer o cadastro</td>	
</tr>	
<tr>	
    <td>Atores</td>	
    <td>Cliente</td>	
</tr>	
<tr>	
    <td>Pré-Condição</td>	
    <td>Ter o aplicativo instalado</td>	
</tr>	
<tr>	
    <td>Pós-Condição</td>	
    <td>Cadastro realizado</td>	
</tr>	
<tr>	
    <td>Fluxo Principal</td>	
    <td>	
        1. O cliente inicia o aplicativo<br>	
        2. O sistema solicita informações para cadastro<br>	
        3. O cliente preenche as informações de Nome completo, Número de telefone, E-mail e senha<br>	
        4. O cliente clica no botão de cadastrar<br>	
        5. O sistema registra o cliente	
    </td>	
</tr>	
<tr>	
    <td>Fluxo Alternativo</td>	
    <td>Não há fluxos alternativos para esse caso de uso.</td>	
</tr>	
<tr>	
    <td>Fluxo de Exceção</td>	
    <td>	
        Repetir passos 1 ao 4 do fluxo principal<br>	
        5. O sistema identifica que o usuário possui cadastro<br>	
        6. O sistema redireciona para o usuário para a página de login (UC_02 - Logar)	
    </td>	
</tr>	
</table>	

# UC-02 Logar	
<table border="1">	
<tr>	
    <td><b>Caso de Uso</b></td>	
    <td><b>Descrição</b></td>	
</tr>	
<tr>	
    <td>Identificador</td>	
    <td>UC_02 Logar</td>	
</tr>	
<tr>	
    <td>Função</td>	
    <td>Realizar o login do cliente cadastrado</td>	
</tr>	
<tr>	
    <td>Atores</td>	
    <td>Cliente</td>	
</tr>	
<tr>	
    <td>Pré-Condição</td>	
    <td>O cliente precisa possuir cadastro</td>	
</tr>	
<tr>	
    <td>Pós-Condição</td>	
    <td>O cliente poderá ter acesso a todas as funcionalidades do aplicativo</td>	
</tr>	
<tr>	
    <td>Fluxo Principal</td>	
    <td>	
        1. O cliente seleciona a opção "Logar" na tela inicial do aplicativo<br>	
        2. O sistema solicita informações para cadastro<br>	
        3. O cliente preenche as informações de E-mail e senha<br>	
        4. O cliente clica no botão "Logar"<br>	
        5. O sistema redireciona o cliente para o menu de funcionalidade	
    </td>	
</tr>	
<tr>	
    <td>Fluxo Alternativo</td>	
    <td>Não há fluxos alternativos para esse caso de uso.</td>	
</tr>	
<tr>	
    <td>Fluxo de Exceção</td>	
    <td>	
        Repetir passos 1 ao 3 do fluxo principal<br>	
        4. O sistema identifica que o usuário não possui cadastro<br>	
        5. O sistema redireciona para o usuário para a página de cadastro (UC_01 - Realizar Cadastro)	
    </td>	
</tr>	
</table>	

# UC-03 Edição do Perfil	
<table border="1">	
<tr>	
    <td><b>Caso de Uso</b></td>	
    <td><b>Descrição</b></td>	
</tr>	
<tr>	
    <td>Identificador</td>	
    <td>UC_03 Edição do Perfil</td>	
</tr>	
<tr>	
    <td>Função</td>	
    <td>Editar perfil do usuário na plataforma</td>	
</tr>	
<tr>	
    <td>Atores</td>	
    <td>Cliente</td>	
</tr>	
<tr>	
    <td>Pré-Condição</td>	
    <td>O usuário deverá estar logado na plataforma</td>	
</tr>	
<tr>	
    <td>Pós-Condição</td>	
    <td>O usuário deverá ser capaz de logar-se na plataforma utilizando as informações que foram editadas.</td>	
</tr>	
<tr>	
    <td>Fluxo Principal</td>	
    <td>	
        1. O cliente seleciona a opção de Editar Perfil.<br>	
        2. O sistema solicita informações para edição de perfil.<br>	
        3. O cliente preenche as informações solicitadas (Nome Completo, E-mail, Telefone, Senha).<br>	
        4. O cliente clica em "Editar".<br>	
        5. O sistema edita o perfil do usuário.	
    </td>	
</tr>	
<tr>	
    <td>Fluxo Alternativo</td>	
    <td>Não há fluxos alternativos para esse caso de uso.</td>	
</tr>	
<tr>	
    <td>Fluxo de Exceção</td>	
    <td>	
        Repetir passos 1 e 4 do fluxo principal<br>	
        5. O sistema identifica que a senha é inválida<br>	
        6. O sistema emite uma mensagem de erro e o perfil não é atualizado	
    </td>	
</tr>	
</table>	

# UC-04 Cadastrar Veículo	
<table border="1">	
<tr>	
    <td><b>Caso de Uso</b></td>	
    <td><b>Descrição</b></td>	
</tr>	
<tr>	
    <td>Identificador</td>	
    <td>UC_04 Cadastrar Veículo</td>	
</tr>	
<tr>	
    <td>Função</td>	
    <td>Cadastrar um veículo do cliente no sistema.</td>	
</tr>	
<tr>	
    <td>Atores</td>	
    <td>Cliente</td>	
</tr>	
<tr>	
    <td>Pré-Condição</td>	
    <td>Cliente precisa estar logado no sistema.</td>	
</tr>	
<tr>	
    <td>Pós-Condição</td>	
    <td>Veículo será cadastrado e poderá ser usado para outras funcionalidades do sistema.</td>	
</tr>	
<tr>	
    <td>Fluxo Principal</td>	
    <td>	
        1. O cliente deve acessar a opção "rotas" no menu principal;<br>	
        2. O sistema irá mostrar para o cliente todos os veículos já cadastrados anteriormente no sistema;<br>	
        3. O cliente irá clicar na opção "Cadastro de veículo";<br>	
        4. O sistema irá mostrar uma tela para o cliente preencher as informações de modelo, de consumo médio de combustível e de placa do veículo;<br>	
        5. O cliente irá preencher todas as informações do veículo que será cadastrado;<br>	
        6. O cliente clicará novamente na opção "cadastrar" para finalizar o cadastro;<br>	
        7. O veículo será cadastrado no sistema.	
    </td>	
</tr>	
<tr>	
    <td>Fluxo Alternativo</td>	
    <td>Não há fluxos alternativos para esse caso de uso.</td>	
</tr>	
<tr>	
    <td>Fluxo de Exceção</td>	
    <td>	
        Refazer passos 1 ao 5;<br>	
        6. O cliente irá fornecer os dados de um veículo já cadastrado;<br>	
        7. O cliente clicará novamente na opção "cadastrar" para finalizar o cadastro;<br>	
        8. O sistema irá mostrar um pop-up alertando o cliente de que o veículo que ele está tentando cadastrar já foi cadastrado;<br>	
        9. O veículo não será cadastrado novamente.	
    </td>	
</tr>	
</table>	

# UC-05 Solicitar Rota	
<table border="1">	
<tr>	
    <td><b>Caso de Uso</b></td>	
    <td><b>Descrição</b></td>	
</tr>	
<tr>	
    <td>Identificador</td>	
    <td>UC_05 Solicitar Rota</td>	
</tr>	
<tr>	
    <td>Função</td>	
    <td>Direcionar, da forma mais sustentável possível, o cliente até um endereço de destino de uma rota.</td>	
</tr>	
<tr>	
    <td>Atores</td>	
    <td>Cliente; API GPS.</td>	
</tr>	
<tr>	
    <td>Pré-Condição</td>	
    <td>Cliente deve estar logado; Cliente deve ter veículos cadastrados</td>	
</tr>	
<tr>	
    <td>Pós-Condição</td>	
    <td>Atualizar a lista de rotas do cliente.</td>	
</tr>	
<tr>	
    <td>Fluxo Principal</td>	
    <td>	
        1. Cliente deve acessar a opção “rotas” no menu principal;<br>	
        2. O sistema irá mostrar a lista de veículos cadastrados;<br>	
        3. O sistema irá mostrar um pop-up solicitando o endereço de destino da rota;<br>	
        4. O Cliente irá preencher o pop-up com o endereço que desejar;<br>	
        5. O sistema irá mostrar todos os endereços que mais se parecem com o que foi fornecido pelo cliente;<br>	
        6. O Cliente irá escolher o endereço que deseja dentre os mostrados pelo sistema;<br>	
        7. O sistema irá iniciar a API do GPS;<br>	
        8. A API do GPS irá calcular o melhor trajeto e a distância total entre a posição do cliente e o endereço de destino da rota;<br>	
        9. O sistema irá calcular o consumo médio estimado de combustível a partir do veículo selecionado e os dados coletados pela API do GPS;<br>	
        10. O sistema irá escolher uma recomendação de combustível mais sustentável para o veículo selecionado;<br>	
        11. O sistema irá gerar um relatório com os dados de combustível mais sustentável recomendado, distância total até endereço de destino e consumo médio estimado de combustível para essa rota escolhida pelo cliente;<br>	
        12. O sistema irá mostrar para o cliente o relatório gerado;<br>	
        13. O sistema irá guiar o cliente até o endereço de destino da rota a partir das instruções de direção fornecidas pela API do GPS;	
    </td>	
</tr>	
<tr>	
    <td>Fluxo Alternativo</td>	
    <td>	
        Refazer passos 1 ao 14;<br>	
        15. O cliente não seguiu corretamente alguma instrução de direção até o endereço de destino;<br>	
        16. API do GPS irá perceber que Cliente não seguiu alguma instrução de direção de forma correta;<br>	
        Refazer passos 9 ao 15;	
    </td>	
</tr>	
<tr>	
    <td>Fluxo de Exceção</td>	
    <td>	
        Refazer passos 1 ao 8;<br>	
        9. Sistema não conseguiu iniciar a API do GPS;<br>	
        10. API do GPS não irá informar a distância e as instruções de direção até endereço de destino;<br>	
        11. Sistema não poderá utilizar dados coletados pela API do GPS;<br>	
        12. Sistema irá mostrar um pop-up para o cliente informando que o sistema está fora do ar;	
    </td>	
</tr>	
</table>