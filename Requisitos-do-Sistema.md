# Requisitos Funcionais

<table>
<tr>
<td><b>RF01</b></td> <td>O sistema deve solicitar informações pessoais do usuário para cadastro (Nome completo, telefone, E-mail, senha).</td>
</tr>
<tr>
<td><b>RF02</b></td> <td>O sistema deve solicitar informações de login ao usuário (E-mail, senha).</td>
</tr>
<tr>
<td><b>RF03</b></td> <td>O sistema deve solicitar informações ao usuário para edição do perfil(Nome completo, telefone, E-mail, senha).</td>
</tr>
<tr>
<td><b>RF04</b></td> <td>O sistema deve solicitar informações ao usuário do veículo para cadastro.(Placa do veículo, Modelo, Consumo médio)</td>
</tr>
<tr>
<td><b>RF05</b></td> <td>O sistema pode cadastrar mais de um veículo.</td>
</tr>
<tr>
<td><b>RF06</b></td> <td>O sistema deve mostrar ao usuário a lista de veículos já cadastrados.</td>
</tr>
<tr>
<td><b>RF07</b></td> <td>O sistema deve permitir que o usuário selecione um veículo para a rota.</td>
</tr>
<tr>
<td><b>RF08</b></td> <td>O sistema deve solicitar ao usuário informações da rota.(Endereço)</td>
</tr>
<tr>
<td><b>RF09</b></td> <td>O sistema pode mostrar endereços semelhantes ao endereço de destino informado pelo usuário.</td>
</tr>
<tr>
<td><b>RF10</b></td> <td>O sistema deve calcular a rota mais sustentável até o endereço de destino informado pelo usuário.</td>
</tr>
<tr>
<td><b>RF11</b></td> <td>O sistema deve verificar qual o combustível mais econômico para o veículo selecionado pelo usuário.</td>
</tr>
<tr>
<td><b>RF12</b></td> <td>O sistema deve calcular uma estimativa de consumo de combustível até o endereço de destino.</td>
</tr>
<tr>
<td><b>RF13</b></td> <td>O sistema deve mostrar relatório da rota solicitada pelo usuário.(Combustível mais econômico recomendado, distância total, consumo estimado).</td>
</tr>
<tr>
<td><b>RF14</b></td> <td>O sistema deve mostrar toda rota até o endereço de destino ao usuário.</td>
</tr>
<table>



***

# Requisitos Não Funcionais

### Restrições de Qualidade
<table>
<tr>
<td><b>RNF01</td><b> <td> O sistema deve ter um tempo de resposta de no máximo 2 segundos para o carregamento das páginas. </td>
</tr>
<tr>

<td><b>RNF02</td><b> <td> O sistema deve permanecer em funcionamento 95% do tempo estabelecido (24 horas por dia, 7 dias por semana) para garantir que os motoristas possam acessá-lo sempre que necessário. </td>
</tr>
<tr>

<td><b>RNF03</td><b> <td> O sistema deve ter no mínimo, uma cobertura de 75% de testes automatizados e manuais em suas funcionalidades, de modo a garantir a qualidade do software e identificar rapidamente possíveis problemas. </td>
</tr>
<tr>

<td><b>RNF04</td><b> <td> O sistema deve cumprir os padrões de segurança de dados, como o LGPD (Lei Geral de Proteção de Dados) para proteger as informações pessoais dos usuários, gerando uma melhor confiabilidade. </td>
</tr>
</table>

### Restrições Técnicas

<table>
<tr>
<td><b>RNF05</b></td> <td> O sistema deve ser desenvolvido utilizando a linguagem Javascript.</td>
</tr>
<tr>
<td><b>RNF06</b></td> <td> O sistema deve ser compatível para sistemas operacionais iOS (versão mínima 12) e Android (versão mínima 9), garantindo uma experiência consistente em diferentes dispositivos.</td>
</tr>
<tr>
<td><b>RNF07</b></td> <td> O sistema deve ser protegido à ataques DDoS, de modo a identificar e bloquear tráfego malicioso de forma proativa, mantendo a disponibilidade e a integridade do sistema durante potenciais ataques.</td>
</tr>
</table>

***

# StakeHolders
<table>
<tr>
<td><b>SH01</b></td> <td> Motoristas de veículos automotivos </td> <td> Os motoristas usarão o aplicativo no dia a dia</td>
</tr>
<tr>
<td><b>SH02</b></td> <td> Empresas de transporte (transportadoras) </td> <td> Usarão o aplicativo para otimizar as rotas de entrega e economizar combustível</td>
</tr>
<tr>
<td><b>SH03</b></td> <td> Equipe de Desenvolvimento e Manutenção do Software </td> <td> Serão os responsáveis por manter o sistema funcionando e atualizando</td>
</tr>
</table>

