# SimulaFácil
O SimulaFácil é um aplicativo voltado a estudantes de vestibular que se propõe a entregar uma rápida e pratica maneira de realizar provas objetivas e discursivas.
## Business Case
No atual sistema educacional brasileiro, o acesso a graduação, bolsas ou colégios especializados está fortemente ligado a “cultura do vestibular”,
que se encontra claramente presente na maior parte da vida dos estudantes, estejam estes próximos a temporada de vestibular ou não.
Assim, o estudo para provas como o ENEM, exames para a UERJ, PUC, IME e entre outros acaba se tornando quase uma obsessão para muitos jovens do país.
Pensando nisso, o SimulaFácil é criado com o propósito de facilitar o acesso a simulados através da praticidade e da gamificação.
## Processo de Negócio Principal
Após o usuário se cadastrar para poder acessar o SimulaFácil, ele é redirecionado para uma tela que o lhe dará as opções de “Acessar Perfil”, “Iniciar Simulado” e “Prova Discursiva”. 
“Acessar Perfil” lhe mostra suas informações de usuário, sua classificação e lhe permite mudar suas configurações de usuário.
 “Iniciar Simulado” redireciona o usuário para uma tela com diversas opções de customização da prova que realizará, nesta tela ele poderá alterar o número de questões do simulado, escolher qual prova usar de modelo, escolher se pretende realizar questões de todas as matérias ou de uma matéria específica e habilitar ou não o cronômetro para verificação do tempo de prova. Ao configurar seu simulado e inicia-lo, o usuário realizará questões de múltipla escolha de acordo a como customizou seu simulado, tendo as opções de marcar uma resposta, avançar e voltar uma questão e terminar simulado. O usuário então pode ver sua pontuação, quais questões acertou ou errou e seu tempo de prova (se tiver habilitado o cronômetro)
A opção “Prova Discursiva é bastante semelhante a opção “Iniciar Simulado”, porém suas customizações são baseadas em modelos de provas discursivas e ao iniciar a prova, ao invés de poder selecionar uma alternativa, o usuário poderá escrever uma resposta. Ao finalizar a prova, o usuário receberá as questões que fez junto de sua resposta e uma resposta oficial, fornecida pelo SimulaFácil, ele então terá de comparar as duas e classificar suas respostas como certas ou erradas. Após isso ele também vera sua pontuação e questões certas e erradas.
## Casos de Uso e Entidades
### Casos de Uso
* Manutenção de Questões Objetivas (CRUD)
* Manutenção de Questões Discursivas (CRUD)
* Manutenção de Notas (CRUD)
* Visualizar Ranking
* Criar Prova Discursiva
* Criar Prova Objetiva
* Relatório de Prova
### Entidades
* Usuário
* Ranking
* Assinatura
* Exame Objetivo
* Exame Discursivo
### Protótipos de Telas
* **Menu**  <br>
[[https://github.com/dsm-cefet-rj/trabalhointegrado2021-2-grupo-6-psw/blob/main/Telas/Menu.png]]
* **Perfil** <br>
[[https://github.com/dsm-cefet-rj/trabalhointegrado2021-2-grupo-6-psw/blob/main/Telas/Perfil.png]]
* **Customizar Simulado** <br>
[[https://github.com/dsm-cefet-rj/trabalhointegrado2021-2-grupo-6-psw/blob/main/Telas/CusSim.png]]
* **Exame Simulado** <br>
[[https://github.com/dsm-cefet-rj/trabalhointegrado2021-2-grupo-6-psw/blob/main/Telas/Sim.png]]
* **Customizar Discursiva** <br>
[[https://github.com/dsm-cefet-rj/trabalhointegrado2021-2-grupo-6-psw/blob/main/Telas/CusDisc.png]]
* **Exame Discursivo** <br>
[[https://github.com/dsm-cefet-rj/trabalhointegrado2021-2-grupo-6-psw/blob/main/Telas/Disc.png]]