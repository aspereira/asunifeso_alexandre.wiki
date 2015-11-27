###Manutenibilidade

**Fonte do estímulo:** desenvolvedor  
**Estímulo:** modificações em diferentes partes do sistema provindas de solicitações de usuários  
**Ambiente:** desenvolvimento  
**Artefato:** várias classes  
**Resposta:** o desenvolvedor consegue realizar as modificações em tempo viável  
**Medição da resposta:** as modificações realizadas nas classes não determinam a recompilação de todo o sistema para implantação  


###Segurança

**Fonte do estímulo:** Programador com o objetivo de validar registro de usuário maior de 18 anos.  
**Estímulo:** Inclusão da data de nascimento do usuário.  
**Artefatos:** Função que valida a data de nascimento do usuário.  
**Ambiente:** Tempo de execução.  
**Resposta:** Registro efetuado com sucesso.  
**Medida da resposta:** Capacidade de identificar a validação do registro em menos de 2 segundos.  


###Tática de abordagem
***Identify Actors:*** identify the source of any external input to the system.  
***Objetivo:*** Identificar, por meio da data de nascimento, se o usuário registrado possui maior idade.  
