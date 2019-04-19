Bem vindo ao Wiki do sgcm!

1O sistema se propõe a gerenciar a Clínica Médica Só Falta Você. Mais especificamente no que diz respeito ao controle do cadastro de pessoal (médicos, atendentes, enfermeiros e pacientes). 
Controla ainda a marcação de consultas, cadastro de medicamentos, exames, assim como fluxo de entrega de resultados desses mesmos exames. Dessa forma, é foi sistematizado as funcionalidades principais da clínica organizando o trabalho dos médicos e atendentes. Utilizado pra isso a plataforma Java, banco de dados MySql, o framework de apresentação Primefaces e o Hibernate como framework no mapeamento de banco de dados (objeto-relacional). 

A característica responsiva do sistema será obtida justamente com o uso do Primefaces, o qual na verdade é uma implementação do padrão JSF (Java Server Pages). O controle de acesso e usuários é feito utilizando o Spring. Obviamente que cada perfil pode ver apenas o que lhe diz respeito e será controlado pelo mapeamento das páginas em xml apropriado. 

Será utilizando o conceito “serveless”, portanto armazenado totalmente em cloud, mais precisamente o Jelastic ou Windows Azure.