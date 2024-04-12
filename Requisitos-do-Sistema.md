# Requisitos Funcionais
* **RF01:** O sistema deve solicitar informações pessoais do usuário para cadastro (Nome completo, telefone, E-mail, senha).
* **RF02:** O sistema deve solicitar informações de login ao usuário (E-mail, senha).
* **RF03:** O sistema deve solicitar informações ao usuário para edição do perfil(Nome completo, telefone, E-mail, senha).
* **RF04:** O sistema deve solicitar informações ao usuário do veículo para cadastro.(Placa do veículo, Modelo, Consumo médio)
* **RF05:** O sistema pode cadastrar mais de um veículo. 
* **RF06:** O sistema deve mostrar ao usuário a lista de veículos já cadastrados.
* **RF07:** O sistema deve permitir que o usuário selecione um veículo para a rota. 
* **RF08:** O sistema deve solicitar ao usuário informações da rota.(Endereço)
* **RF09:** O sistema pode mostrar endereços semelhantes ao endereço de destino informado pelo usuário.
* **RF10:** O sistema deve calcular a rota mais sustentável até o endereço de destino informado pelo usuário.
* **RF11:** O sistema deve verificar qual o combustível mais econômico para o veículo selecionado pelo usuário.
* **RF12:** O sistema deve calcular uma estimativa de consumo de combustível até o endereço de destino.
* **RF13:** O sistema deve mostrar relatório da rota solicitada pelo usuário.(Combustível mais econômico recomendado, distância total, consumo estimado).  
* **RF14:** O sistema deve mostrar toda rota até o endereço de destino ao usuário.

***

# Requisitos Não Funcionais

### Restrições de Qualidade
* **RNF01:** O sistema deve ter um tempo de resposta de no máximo 2 segundos para o carregamento das páginas.
* **RNF02:** O sistema deve permanecer em funcionamento 95% do tempo estabelecido (24 horas por dia, 7 dias por semana) para garantir que os motoristas possam acessá-lo sempre que necessário.
* **RNF03:** O sistema deve ter no mínimo, uma cobertura de 75% de testes automatizados e manuais em suas funcionalidades, de modo a garantir a qualidade do software e identificar rapidamente possíveis problemas.
* **RNF04:** O sistema deve cumprir os padrões de segurança de dados, como o LGPD (Lei Geral de Proteção de Dados) para proteger as informações pessoais dos usuários, gerando melhor confiança pelo usuário.

### Restrições Técnicas
* **RNF05:** O sistema deve ser desenvolvido utilizando a linguagem Javascript.
* **RNF06:** O sistema deve ser compatível para sistemas operacionais iOS (versão mínima 12) e Android (versão mínima 9), garantindo uma experiência consistente em diferentes dispositivos.
* **RNF07:** O sistema deve ser protegido à ataques DDoS, de modo a identificar e bloquear tráfego malicioso de forma proativa, mantendo a disponibilidade e a integridade do sistema durante potenciais ataques.

***

# StakeHolders
* **SH01:** Motoristas de veículos automotivos
* **SH02:** Empresas de transporte (transportadoras)
* **SH03:** Equipe de Desenvolvimento e Manutenção do Software

