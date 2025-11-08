*  1- Como visitante, quero registrar uma conta fornecendo nome, email e senha para poder autenticar-me no sistema.  
*  2- Como usuário, quero fazer login com email e senha para receber um token JWT que me autorize a usar endpoints protegidos. 
* 3- Como operador do sistema, preciso ter um admin padrão criado na inicialização caso não existam usuários, para poder gerenciar o sistema imediatamente.
* 4- Como usuário autenticado, quero visualizar a lista de quartos disponíveis para que eu possa escolher onde reservar.
* 5- Como admin, quero criar quartos (type, price, capacity) para disponibilizá-los no sistema.
* 6- Como usuário autenticado, quero criar uma reserva informando roomId, startDate e endDate para garantir minha estadia; o sistema deve impedir reserva se o quarto não existir ou já estiver ocupado. 
* 7- Como usuário autenticado, quero ver minhas reservas para acompanhar as minhas estadias.
* 8- Como admin, quero listar todas as reservas para auditar e gerenciar o sistema.
* 9- Como usuário que fez uma reserva, quero cancelar minha reserva para liberar o quarto caso meus planos mudem. 
* 10- Como admin, quero poder cancelar qualquer reserva para intervir quando necessário.