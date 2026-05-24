## Diagrama de Casos de Uso
<br>

<img width="1042" height="1581" alt="diagrama_casos_uso_mobilidade" src="https://github.com/user-attachments/assets/7f9fb93f-4782-4232-92ca-a03bd22b6ca7" />


<br><br><br>

## Descrição dos Casos de Uso 

### UC 01 – Cadastrar novos veículos
| Identificação | UC 01 – Cadastrar novos veículos |
|---------------|-----------------------|
| Função | Permitir que o administrador registre um novo veículo (bicicleta ou patinete elétrico) no sistema para disponibilização na frota. |
| Atores | Administrador, API de Geolocalização e API do Veículo |
| Pré-condição | O sistema deve estar disponível para uso. |
| Pós-condição | O sistema deve disponibilizar os veículos cadastrados. |
| Fluxo principal | 1. O administrador acessa a funcionalidade “Cadastrar Veículo”.<br>2. O sistema exibe um formulário solicitando o modelo (patinete ou bicicleta), QR Code, velocidade máxima e o munícipio de operação.<br>3. O administrador preenche as informações obrigatórias.<br>4. O administrador confirma o envio.<br>5. O sistema valida as informações.<br>6. O sistema consulta a API de Geolocalização para obter os dados de localização do veículo.<br>7. O sistema consulta a API do Veículo para obter os dados do firmware do veículo.<br>8. O sistema registra o veículo no banco de dados com status “Disponível”.<br>9. O sistema envia confirmação para o administrador. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 5a. Se o administrador não preencher os campos obrigatórios, o sistema exibe mensagem de erro destacando os campos faltantes. O fluxo retorna ao passo 2 do fluxo principal. |

---

### UC 02 – Gerenciar zonas de estacionamento
| Identificação | UC 02 – Gerenciar zonas de estacionamento |
|---------------|-------------------------|
| Função | Permite que os administradores gerenciem as zonas de estacionamento. |
| Atores | Administrador e API de Geolocalização |
| Pré-condição | O sistema deve estar disponível para uso. |
| Pós-condição | O sistema deve disponibilizar as zonas de estacionamento atualizadas. |
| Fluxo principal | 1. O administrador acessa a funcionalidade “Gerenciar Zonas de Estacionamento”.<br>2. O sistema exibe a lista de zonas já cadastradas.<br>3. O administrador seleciona a ação desejada: “Cadastrar Zona”, “Editar Zona” ou “Remover Zona”.<br>3a. Se o administrador selecionar a opção “Cadastrar Zona”, o sistema exibe um formulário solicitando o tipo de zona (permitida, proibida, alta demanda, zona silenciosa), velocidade permitida, localização (cep, estado, cidade, bairro, rua, número), o administrador preenche os dados solicitados, e o sistema consulta a API de Geolocalização para obter as coordenadas da zona (latitude, longitude).<br>3b. Se o administrador selecionar a opção “Editar Zona”, o administrador escolhe a zona desejada, o sistema exibe os dados atuais da zona, e o administrador altera os dados.<br>3c. Se o administrador selecionar a opção “Remover Zona”, o administrador escolhe a zona desejada para a remoção.<br>4. O sistema solicita a confirmação da ação desejada.<br>5. O administrador confirma.<br>6. O sistema valida as informações.<br>7. O sistema executa a ação solicitada.<br>8. O sistema exibe a confirmação da ação realizada. |
| Fluxo Alternativo | |
| Fluxo Exceção | 6a. Se o administrador não preencher os campos obrigatórios, o sistema exibe mensagem de erro destacando os campos faltantes. O fluxo retorna ao passo 2 do fluxo principal. |

---

### UC 03 – Cadastrar-se
| Identificação | UC 03 – Cadastrar-se |
|---------------|--------------------------------|
| Função | Permite que novos usuários realizem cadastro no sistema. |
| Atores | Usuário |
| Pré-condição | O usuário não deve possuir cadastro no sistema. |
| Pós-condição | O usuário é cadastrado e pode acessar o sistema. |
| Fluxo principal | 1. O usuário acessa a funcionalidade “Cadastrar-se”.<br>2. O sistema exibe um formulário solicitando nome, e-mail, CPF, senha, tipo de usuário (Comum, Estudante, Professor) e tipo de pacote (Ouro, Prata, Bronze).<br>2a. Caso o tipo de usuário seja “Estudante” ou “Professor”, o sistema solicita um comprovante de vínculo acadêmico, o usuário envia o comprovante, e o sistema valida o vínculo acadêmico.<br>3. O usuário preenche as informações obrigatórias.<br>4. O usuário confirma o envio.<br>5. O sistema valida os dados informados.<br>6. O sistema registra o usuário no banco de dados.<br>7. O sistema envia confirmação para o usuário. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 5a. Se algum dado estiver inválido ou incompleto, o sistema exibe uma mensagem de erro solicitando correção.<br><br>5b. Se o usuário já estiver cadastrado, o sistema exibe a opção de “Login”.<br><br>5c. Se o comprovante acadêmico for inválido, o sistema exibe uma mensagem de erro solicitando correção. |

---

### UC 04 – Logar-se
| Identificação | UC 04 – Logar-se |
|---------------|-------------------------------|
| Função | Permite que o usuário acesse o sistema, possibilitando que reserve e desbloqueie veículos. |
| Atores | Usuário |
| Pré-condição | O usuário deve estar cadastrado no sistema. |
| Pós-condição | O usuário pode acessar as funcionalidades de reserva e desbloqueio de veículos.. |
| Fluxo principal | 1. O usuário acessa a funcionalidade "Logar-se".<br>2. O sistema apresenta um formulário solicitando e-mail e senha.<br>3. O usuário preenche os campos obrigatórios.<br>4. O usuário confirma o envio.<br>5. O sistema valida os dados.<br>6. O sistema libera acesso às funcionalidades do sistema para o usuário |
| Fluxo Alternativo |  |
| Fluxo Exceção | 5a. Se algum campo obrigatório não for preenchido, o sistema exibe mensagem de erro solicitando o preenchimento correto dos dados.<br><br>5b. Se o e-mail ou senha estiver incorreto, o sistema exibe uma mensagem de erro informando falha no login.<br><br>5c. Se o usuário não possuir cadastro no sistema, o sistema exibe a opção “Cadastrar-se”. |

---

### UC 05 – Consultar Veículos Disponíveis
| Identificação | UC 05 – Consultar Veículos Disponíveis |
|---------------|-------------------------------------------|
| Função | Permite que os usuários consultem as informações dos veículos disponíveis no sistema. |
| Atores | Usuário |
| Pré-condição | O sistema deve estar disponível para uso.<br>O sistema deve ter veículos cadastrados. |
| Pós-condição | O sistema deve disponibilizar as informações dos veículos disponíveis. |
| Fluxo principal | 1. O usuário acessa a funcionalidade “Consultar Veículos Disponíveis”.<br>2. O sistema consulta os veículos com status “Disponível”.<br>3. O sistema exibe uma lista com a localização, nível de bateria e o modelo dos veículos disponíveis.<br>4. O usuário visualiza as informações. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 2a. Se não houver veículos disponíveis, o sistema exibe uma mensagem informando indisponibilidade de veículos no momento. |

---

### UC 06 – Reservar um veículo
| Identificação | UC 06 – Reservar um veículo |
|---------------|----------------------------------------|
| Função | Permite que o usuário reserve um veículo disponível. |
| Atores | Usuário |
| Pré-condição | O usuário deve estar autenticado e deve existir veículo disponível para reserva. |
| Pós-condição | O sistema reserva um veículo para o usuário. |
| Fluxo principal | 1. O usuário acessa a funcionalidade “Reservar Veículo”.<br>2. O sistema consulta os veículos com status “Disponível”.<br>3. O sistema exibe os veículos disponíveis.<br>4. O usuário seleciona um veículo.<br>5. O sistema define o tempo limite da reserva para 5 minutos.<br>6. O sistema exibe os dados da reserva.<br>7. O usuário confirma os dados da reserva.<br>8. O sistema altera o status da reserva para “Ativo”, altera o status do veículo para “Reservado” e registra a reserva.<br>9. O sistema envia confirmação para o usuário. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 3a. Se não tiver nenhum veículo disponível, o sistema exibe uma mensagem indicando que não há veículos. |

---

### UC 07 – Realizar o desbloqueio do veículo
| Identificação | UC 07 – Realizar o desbloqueio do veículo |
|---------------|----------------------------------------|
| Função | Permite que o usuário desbloqueie um veículo reservado ou realize o desbloqueio imediato via QR Code. |
| Atores | Usuário e API de Geolocalização |
| Pré-condição | O usuário deve estar autenticado no sistema. |
| Pós-condição | O veículo é desbloqueado para utilização. |
| Fluxo principal | 1. O usuário acessa a funcionalidade “Desbloquear veículo”.<br>2. O usuário lê o QR Code do veículo.<br>3. O sistema verifica o status do veículo.<br>3a. Se o veículo estiver disponível, o sistema oferece a opção de desbloqueio imediato via QR Code, o usuário confirma o desbloqueio imediato.<br>3b. Se o veículo estiver reservado, o sistema verifica se a reserva pertence ao usuário autenticado.<br>4. O sistema desbloqueia o veículo e altera seu status para “Em Uso”.<br>5. O usuário inicia o uso do veículo.<br>6. O sistema monitora e registra a localização do veículo a cada minuto via API de Geolocalização.<br>7. O sistema aplica restrições de velocidade em zonas de grande circulação de pedestres. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 3c. Se o veículo possuir uma reserva ativa vinculada a outro usuário, o sistema exibe mensagem informando que o veículo já está reservado e impede o desbloqueio.<br><br>3d. Se o tempo limite da reserva exceder 5 minutos sem que o desbloqueio seja realizado, o sistema cancela a reserva, altera o status da reserva para “Expirado”, altera o status do veículo para “Disponível” e oferece a opção de desbloqueio imediato. |

---

### UC 08 – Encerrar Viagem
| Identificação | UC 08 – Encerrar Viagem  |
|---------------|-----------------------------|
| Função | Permite que o usuário finalize a utilização do veículo. |
| Atores | Usuário e API de Pagamento |
| Pré-condição | O veículo deve estar desbloqueado e em uso. |
| Pós-condição | A viagem é finalizada e o veículo retorna ao status “Disponível". |
| Fluxo principal | 1. O usuário acessa a funcionalidade “Encerrar Viagem”.<br>2. O sistema verifica a localização do veículo.<br>3. O sistema calcula o valor total da viagem e exibe o valor ao usuário.<br>4. O sistema exibe as opções de pagamento.<br>5. O usuário seleciona a forma de pagamento “Cartão de Crédito”.<br>6. O usuário informa os dados do cartão de crédito.<br>7. O usuário confirma o pagamento.<br>8. A API de pagamento processa a transação.<br>9. O sistema confirma o pagamento<br>10. O sistema finaliza a viagem e altera o status do veículo para “Disponível”. |
| Fluxo Alternativo | 2a. Se o veículo for estacionado em uma estação de alta demanda, o sistema concede créditos para a próxima viagem do usuário. O fluxo retorna para o passo 3 do fluxo principal.<br><br>5a. Se o usuário selecionar “Pix”, o sistema exibe um QR Code e um código de transação. O fluxo retorna para o passo 8 do fluxo principal. |
| Fluxo Exceção | 2b. Se o veículo estiver fora da zona permitida, o sistema exibe mensagem de erro, impede o encerramento da viagem e indica a área permitida mais próxima.<br><br>8a. Se o pagamento do cliente falhar ou não for autorizado, o sistema exibe mensagem de erro informando que o pagamento não foi concluído. O fluxo retorna ao passo 4 do fluxo principal. |

---

### UC 09 – Monitorar frota
| Identificação | UC 09 – Monitorar frota |
|---------------|-------------------------------|
| Função | Permite que os administradores acompanhem os veículos da frota. |
| Atores | Administrador |
| Pré-condição | O administrador deve estar autenticado no sistema. |
| Pós-condição | O administrador visualiza o status atualizado da frota. |
| Fluxo principal | 1. O administrador acessa a funcionalidade “Monitorar frota”.<br>2. O sistema consulta os veículos cadastrados na frota.<br>3. O sistema exibe a localização, status e nível de bateria dos veículos em tempo real.<br>4. O administrador visualiza as informações da frota. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 2a. Se não houver veículos cadastrados, o sistema exibe mensagem informativa. |

---

### UC 10 – Identificar Veículos para Manutenção e Recarga
| Identificação | UC 10 – Identificar Veículos para Manutenção e Recarga |
|---------------|-------------------------------|
| Função | Permite que o sistema identifique automaticamente veículos que necessitam de recarga ou manutenção e gere alertas para a equipe de rua. |
| Atores | Equipe de Rua e API do Veículo |
| Pré-condição | Os veículos devem estar cadastrados no sistema. |
| Pós-condição | Os veículos são sinalizados para manutenção ou recarga e as ordens de serviço são geradas. |
| Fluxo principal | 1. Em intervalos programados, o sistema consulta as informações dos veículos via API do Veículo.<br>2. O sistema verifica os níveis de bateria e as condições de manutenção dos veículos.<br>3. Se a bateria do veículo estiver abaixo de 10%, o sistema altera seu status para “Bateria Crítica”.<br>4. Se houver falha na comunicação com as APIs integradas ao veículo ou inconsistência nos dados de monitoramento, o sistema altera o status do veículo para “Manutenção”.<br>5. O sistema gera ordens de serviço e alertas para a equipe de rua.<br>6. A equipe de rua recolhe os veículos necessários e altera seu status para “Recolhido”. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 2a. Se não houver veículos com necessidade de manutenção ou recarga, o sistema informa que não existem ordens de serviço pendentes. |

---

### UC 11 – Acompanhar o histórico de viagens
| Identificação | UC 11 – Acompanhar o histórico de viagens |
|---------------|-------------------------------|
| Função | Permite que o administrador consulte o histórico de viagens realizadas no sistema. |
| Atores | Administrador |
| Pré-condição | O administrador deve estar autenticado e o sistema deve possuir viagens registradas. |
| Pós-condição | O histórico de viagens é exibido para consulta e análise. |
| Fluxo principal | 1. O administrador acessa a funcionalidade “Histórico de viagens”.<br>2. O sistema consulta as viagens registradas no sistema.<br>3. O sistema exibe informações como usuário, veículo utilizado, data, duração e valor das viagens.<br>4. O administrador visualiza o histórico das viagens. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 2a. Se não houver viagens registradas, o sistema exibe uma mensagem informando que não existem viagens cadastradas. |

---

### UC 12 – Gerar Relatórios
| Identificação | UC 12 – Gerar Relatórios |
|---------------|-------------------------------|
| Função | Permite que o administrador gere relatórios do sistema. |
| Atores | Administrador |
| Pré-condição | O sistema deve possuir dados cadastrados. |
| Pós-condição | Os relatórios são gerados para análise. |
| Fluxo principal | 1. O administrador acessa a funcionalidade “Gerar relatórios”.<br>2. O sistema apresenta opções de relatórios de utilização por região, faturamento diário e alertas de veículos parados há mais de 24h.<br>3. O administrador seleciona o tipo de relatório desejado.<br>4. O sistema consulta os dados necessários e gera o relatório solicitado.<br>5. O sistema exibe o relatório para o administrador. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 4a. Se não houver dados suficientes, o sistema informa impossibilidade de gerar o relatório. |