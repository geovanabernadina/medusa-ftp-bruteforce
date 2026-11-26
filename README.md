Brute Force em FTP com Medusa (Kali Linux)
1. Apresentação
Este repositório documenta um exercício prático de segurança da informação feito para um desafio da DIO. O tema é a execução de um ataque de força bruta contra um serviço FTP, usando a ferramenta Medusa no Kali Linux, dentro de um ambiente de laboratório controlado (máquina vulnerável Metasploitable 2, rodando em rede isolada via VirtualBox).
A ideia aqui não é mostrar um "hack" sofisticado, mas entender, na prática, como funciona um ataque de credenciais e, principalmente, por que ele funciona quando as senhas são fracas ou padrão.
2. Objetivo
Demonstrar o funcionamento de um ataque de força bruta contra a autenticação FTP de uma máquina vulnerável, utilizando o Medusa, e documentar:
o que é um ataque de força bruta;
o que é o Medusa e como ele usa listas de usuários e senhas;
como identificar o serviço FTP com o Nmap antes de atacar;
como montar e interpretar o comando do Medusa;
como interpretar os resultados;
quais medidas evitam que esse tipo de ataque funcione.
3. Ferramentas utilizadas
Kali Linux — distribuição com as ferramentas de teste de invasão já instaladas;
Medusa — ferramenta de brute force para múltiplos protocolos (usada aqui só para FTP);
Nmap — usado para confirmar que a porta 21 está aberta e identificar o serviço FTP;
Metasploitable 2 — máquina virtual propositalmente vulnerável, usada como alvo;
Oracle VirtualBox — hipervisor usado para isolar o laboratório em rede interna.
4. Estrutura dos arquivos
```
projeto-medusa-bruteforce/
├── README.md
├── listas/
│   ├── logins/
│   │   └── logins.txt
│   └── senhas/
│       └── senhas.txt
└── documentacao/
    └── como-funciona.md
```
`listas/logins/logins.txt` — nomes de usuário testados;
`listas/senhas/senhas.txt` — senhas testadas;
`documentacao/como-funciona.md` — explicação mais detalhada do funcionamento do ataque.
As listas foram criadas manualmente, em pequena escala (entre 10 e 15 entradas), inspiradas no estilo de wordlists conhecidas como o SecLists. Não são cópias de listas reais nem contêm credenciais vazadas — são só exemplos comuns de senhas fracas, para fins didáticos.
5. Explicação resumida do funcionamento
Um ataque de força bruta consiste em testar várias combinações de usuário e senha contra um serviço de autenticação, até encontrar uma que funcione (ou esgotar as tentativas). O Medusa automatiza isso: ele lê um arquivo de usuários e um arquivo de senhas e vai combinando os dois, enviando tentativas de login ao serviço alvo (no caso, o FTP) até achar uma combinação válida ou terminar as listas.
Antes de atacar, é preciso confirmar que o serviço FTP está realmente ativo no alvo. É aí que entra o Nmap.
Verificando o serviço FTP com Nmap
```bash
nmap -p 21 -sV 192.168.56.102
```
`-p 21` limita a varredura à porta usada pelo FTP;
`-sV` tenta identificar a versão do serviço rodando naquela porta.
Se a porta aparecer como `open` e o serviço identificado for `ftp`, o alvo está pronto para o próximo passo.
6. Exemplo de comando
```bash
medusa -h 192.168.56.102 -U listas/logins/logins.txt -P listas/senhas/senhas.txt -M ftp -t 4 -f
```
> O IP acima é apenas um exemplo de endereço de uma máquina dentro de uma rede interna de laboratório (VirtualBox), substitua pelo IP real do seu Metasploitable 2.
7. Explicação dos parâmetros
Parâmetro	Significado
`-h`	Endereço IP (host) da máquina alvo.
`-U`	Caminho do arquivo com a lista de usuários a testar.
`-P`	Caminho do arquivo com a lista de senhas a testar.
`-M`	Módulo do Medusa a ser usado; `ftp` indica que o alvo é um serviço FTP.
`-t`	Número de logins em paralelo (tentativas simultâneas) durante o ataque.
`-f`	Interrompe a execução assim que uma combinação válida de usuário/senha é encontrada no host.
8. Medidas de prevenção
Usar senhas fortes e únicas, evitando senhas padrão de fábrica ou óbvias;
Limitar o número de tentativas de login (bloqueio temporário após X tentativas falhas);
Usar autenticação em duas etapas quando o protocolo permitir;
Preferir protocolos de transferência de arquivos mais seguros, como SFTP/FTPS, no lugar do FTP tradicional (que trafega credenciais em texto claro);
Restringir o acesso ao serviço por firewall, liberando apenas IPs confiáveis;
Monitorar e registrar tentativas de autenticação para identificar padrões de ataque.
9. Conclusão
Esse exercício mostrou, de forma prática, como a fragilidade de credenciais (usuários e senhas previsíveis) pode comprometer um serviço exposto na rede. O Medusa só "funciona" porque há senhas fracas para serem encontradas — e isso reforça, mais do que qualquer teoria, por que boas práticas de senha e de configuração de serviços são tão importantes. O laboratório foi montado em ambiente isolado e controlado, exclusivamente para fins de estudo.
10. Referências
Kali Linux — documentação oficial
Kali Linux — imagens oficiais e verificação
Medusa — documentação no Kali Linux
DVWA — repositório oficial
Nmap — manual oficial
Oracle VirtualBox — documentação
SecLists — repositório público de wordlists
---
Autoria: Geovana Silva Bernadina  
Finalidade: estudo e portfólio — segurança da informação.
