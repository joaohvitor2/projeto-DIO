descrição do que foi feito no projeto :
uso do metasexploitable para um ambiente autorizado
nmap para descobrir as portas abertas
descobri varias portas abertas, entre elas a 21-ftp, 25-smtp e 80-http
para entrar na porta 21, tive que ultilizar brute force, para isso ultilizei o medusa
ultilizei wordlists ja criadas no medusa e descobri q o nome e a senha é msfadmin
para entrar na porta 25, ultilizei enum4linux para enumerar informações
com essas informações, ultilizei o password spraying para descobrir o user e a senha sem chamar muita atenção
a porta 80 me leva a um site, escrevi "login" na url para ver se achava algo, descobri a pagina de login
ultilizando o medusa para tentar logar, ultilizei o comando
└─$ medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http -m http://192.168.56.101/dvwa/login.php -m AUTH:BASIC -t 4
descobri que o user é admin e a senha é password
